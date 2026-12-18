# 17 — Bootstrap inicial, dados de demonstração e reinicialização controlada

## Objetivo

Definir o primeiro acesso à plataforma: o responsável informa os dados da loja e cria o primeiro usuário administrativo proprietário; o sistema inicializa as configurações, categorias hierárquicas e produtos de demonstração. Depois de concluído, o assistente de bootstrap não volta a aparecer no acesso normal. Uma nova execução só pode ser iniciada por ação explícita e autorizada no módulo administrativo.

Este documento especifica comportamento e arquitetura. Não contém credenciais reais e não autoriza DDL nem execução no Supabase. Antes da implementação, inspecionar o CRM existente, confirmar o estado do projeto e obter aprovação explícita para alterações de banco.

## Princípios

- Bootstrap é uma operação de primeiro uso, idempotente e transacional sempre que possível.
- A conclusão é persistida no banco; não depende de cookie, local storage ou variável em memória.
- Apenas um processo pode concluir o primeiro bootstrap. Requisições concorrentes não podem criar múltiplos proprietários nem duplicar seeds.
- Após a conclusão, rotas públicas de configuração inicial ficam indisponíveis e redirecionam para login/loja conforme contexto.
- Dados da loja e do administrador podem ser alterados depois nas configurações administrativas sem reiniciar o bootstrap.
- Senhas são tratadas exclusivamente pelo Supabase Auth; nunca armazenar senha em texto puro, em tabela própria, seed, log, documentação ou repositório.
- Segredos de provedores e chaves administrativas permanecem no servidor; nunca em variáveis NEXT_PUBLIC_*.
- Categorias e produtos de demonstração são dados de seed identificáveis, versionados e idempotentes, não registros duplicados em cada deploy.

## Experiência do primeiro acesso

Quando a plataforma ainda não estiver inicializada, encaminhar o visitante para um wizard de configuração inicial protegido no servidor. O wizard terá etapas:

1. **Dados da loja:** nome público/nome fantasia, razão social quando aplicável, CNPJ quando aplicável, e-mail e telefone/WhatsApp de contato, endereço da unidade principal, CEP, cidade/UF, horário de funcionamento e fuso horário. O fuso poderá sugerir America/Fortaleza, mas será editável; não presumir endereço ou dados legais.
2. **Administrador proprietário:** nome completo, e-mail e senha definidos pelo responsável, com confirmação de senha e validações de segurança. Criar o primeiro usuário com papel Owner/PlatformOwner, sem expor cadastro administrativo público.
3. **Revisão:** exibir resumo dos dados da loja e do administrador (mascarar dados sensíveis); permitir voltar e corrigir antes de confirmar.
4. **Inicialização:** criar/configurar a unidade principal, persistir os dados da loja, criar ou vincular o usuário proprietário, aplicar configurações padrão e executar seeds de categorias e produtos demonstrativos.
5. **Conclusão:** marcar bootstrap como concluído, registrar data/hora, versão do seed e ator inicial; invalidar a rota de configuração inicial e encaminhar para login ou painel.

Campos opcionais ou legalmente condicionais (por exemplo, razão social e CNPJ) devem ser tratados conforme a natureza jurídica e validação posterior, sem bloquear indevidamente um ambiente de desenvolvimento. Para operação comercial, os dados legais e fiscais deverão ser revisados antes de emissão fiscal.

## Dados do administrador e proteção da senha

- A senha será digitada somente no formulário HTTPS do primeiro acesso e enviada diretamente ao servidor para criação de usuário via fluxo administrativo suportado pelo Supabase Auth.
- Não enviar senha em conversa, e-mail, issue, arquivo Markdown, SQL seed, log, analytics ou variável de ambiente persistente.
- Não criar hash próprio nem armazenar senha na tabela de perfil. Supabase Auth gerencia credenciais e hash.
- Nunca retornar a senha em resposta, tela de sucesso ou log. Limpar campos de senha após conclusão.
- O perfil administrativo guarda apenas vínculo ao identificador do Auth, nome, e-mail conforme política de sincronização, papel e metadados não secretos.
- Exigir senha forte, limitação de tentativas e proteção contra abuso; recomendar/permitir MFA para a conta proprietária e exigir MFA para operações de reinicialização.
- Se a criação do Auth funcionar e a gravação dos dados falhar, o processo deve ter compensação/retomada segura: detectar a conta parcialmente criada, permitir retomada autenticada e evitar duplicar o usuário. Não deixar um estado ambíguo acessível publicamente.

## Estado persistente e concorrência

Entidade conceitual `PlatformBootstrapState` (ou configuração equivalente já existente):

- `id` singleton/identificador fixo;
- `status`: pending, in_progress, completed ou reset_pending;
- `completed_at`, `completed_by` e `bootstrap_version`;
- `seed_version` e registro de seeds aplicados;
- `store_id`/`primary_unit_id` criados ou vinculados;
- timestamps e metadados de auditoria, sem senha ou segredo.

O início e a conclusão devem usar transação/lock ou mecanismo equivalente no servidor para garantir execução única. A aplicação deve validar o estado no servidor em cada acesso protegido; não confiar em sinalização enviada pelo navegador. A operação de seed usa chaves estáveis (`seed_key`/slug) e upsert controlado, nunca inserir novamente cegamente.

## Carga inicial de categorias

A carga inicial cria uma árvore de categorias em uma única tabela `Category`, com `parent_category_id` auto-referenciado, seguindo docs/16-categorias-hierarquicas-e-atributos-herdados.md. Cada nó terá tipo de item aplicável (peça, produto físico ou serviço), nome, slug, ordem e status. A taxonomia inicial proposta:

```text
Peças e componentes
├── Rodas e pneus
│   ├── Pneus para patinetes
│   ├── Câmaras de ar
│   ├── Pneus maciços
│   └── Rolamentos, eixos e espaçadores
├── Freios
│   ├── Pastilhas
│   ├── Discos
│   ├── Pinças
│   ├── Manetes e sensores de freio
│   └── Cabos de freio
├── Comandos e displays
│   ├── Aceleradores de polegar
│   ├── Aceleradores de punho
│   ├── Displays
│   ├── Painéis de comando
│   └── Chaves e interruptores
├── Motores e controladores
│   ├── Motores sem escova (BLDC)
│   ├── Motores com escova
│   ├── Sensores Hall
│   ├── Controladores
│   └── Chicotes de motor
├── Baterias e alimentação
│   ├── Baterias completas
│   ├── Carregadores
│   ├── Conectores de bateria
│   ├── Fusíveis e porta-fusíveis
│   └── Chaves gerais e disjuntores
├── Elétrica e iluminação
│   ├── Faróis
│   ├── Lanternas traseiras
│   ├── Conectores
│   └── Cabos elétricos
└── Estrutura e fixação
    └── Travas de dobragem

Acessórios
├── Proteção e segurança
├── Transporte e suportes
└── Conforto e uso

Serviços
├── Diagnóstico
├── Manutenção mecânica
├── Manutenção elétrica
├── Instalação e substituição de componentes
└── Revisão preventiva
```

A taxonomia é uma base inicial editável pelo administrador; categorias sem produtos não precisam ser publicadas na loja. Serviços ficam em categorias próprias e não herdam campos de estoque/logística de mercadorias.

## Atributos iniciais herdados

A carga inicial cria definições de atributos reutilizáveis e associações `CategoryAttribute`. A categoria filha herda os atributos dos ancestrais e pode acrescentar atributos específicos, sem duplicação.

- Atributos comuns de peças elétricas, quando aplicáveis: tensão nominal (V), corrente (A), tipo de conector, pinagem/polaridade, dimensões e observações de instalação.
- Rodas e pneus: diâmetro, largura, tipo (com câmara/maciço), medida e aplicação confirmada.
- Freios: tipo de freio, formato/modelo da pastilha, diâmetro do disco, dimensões e posição.
- Motores: tipo de motor, potência nominal (W), tensão (V), montagem, diâmetro da roda/eixo, sensores Hall e características BLDC específicas.
- Baterias completas: tensão nominal (V), capacidade (Ah/Wh), dimensões, conector, polaridade, BMS quando documentado e modelos confirmados.
- Carregadores: tensão/corrente de saída, potência, conector e polaridade.
- Displays/comandos: tensão de alimentação, protocolo, conector/pinagem, funções e modelos confirmados.

Não preencher compatibilidade presumida. Tensão ou nome semelhante não comprova compatibilidade; modelos confirmados e fonte/evidência serão registrados separadamente. Atributos obrigatórios e unidades deverão ser revisados antes de publicar a loja.

## Produtos de demonstração

O bootstrap poderá criar registros demonstrativos representativos, por exemplo:

| Código demonstrativo | Produto | Categoria |
|---|---|---|
| DEMO-ROD-001 | Pneu para patinete elétrico | Pneus para patinetes |
| DEMO-ROD-002 | Câmara de ar para patinete | Câmaras de ar |
| DEMO-FRE-001 | Pastilha de freio demonstrativa | Pastilhas |
| DEMO-CMD-001 | Acelerador de polegar demonstrativo | Aceleradores de polegar |
| DEMO-MOT-001 | Controlador BLDC demonstrativo | Controladores |
| DEMO-BAT-001 | Carregador demonstrativo | Carregadores |

Todos os registros serão marcados `is_demo = true`, `status = draft`/não publicado e `available_for_sale = false`, sem preço comercial nem saldo físico fictício. Imagens, compatibilidade, especificações e fornecedores não serão inventados. O administrador poderá editar, completar, publicar ou remover esses exemplos. A plataforma deverá oferecer remoção seletiva dos dados demonstrativos sem afetar produtos reais.

## Conclusão e bloqueio do bootstrap

Após concluir com sucesso:

- `PlatformBootstrapState.status` passa a completed;
- o seed aplicado fica registrado por versão;
- o endpoint/rota pública de bootstrap não permite nova execução;
- acesso à tela de primeiro acesso redireciona para a loja ou login;
- atualizações normais de software não reabrem nem reaplicam o bootstrap;
- dados da loja e do usuário proprietário passam a ser mantidos nas configurações e gestão administrativa normais.

A conclusão deve ser atômica quanto à mudança de estado e idempotente quanto aos seeds. Falha parcial deve permitir recuperação segura sem duplicar categorias, produtos ou usuários.

## Reinicialização pelo painel administrativo

Disponibilizar uma ação explícita **Configurações administrativas → Plataforma → Reinicializar assistente de configuração**. Ela não deve aparecer para clientes nem para administradores sem permissão de proprietário.

Controles obrigatórios:

1. Somente papel Owner/PlatformOwner pode iniciar; exigir sessão recente, reautenticação e MFA.
2. Exibir resumo claro do impacto, ambiente e escopo; exigir confirmação digitando uma frase de segurança e confirmação final separada.
3. Criar e verificar backup/restauração possível antes de qualquer operação destrutiva.
4. Registrar solicitação, ator, data/hora, motivo, escopo, resultado e identificador do backup em auditoria imutável.
5. Entrar em modo de manutenção durante operações que alterem estado global e bloquear execuções concorrentes.
6. Não apagar dados operacionais silenciosamente. O comportamento padrão da ação deve reabrir o assistente preservando pedidos, clientes, pagamentos, estoque, OS, documentos fiscais e histórico.
7. Reconfiguração da loja, troca de administrador e recarga de categorias/produtos de demonstração devem ser ações separadas e com escopo explícito.
8. Uma limpeza total de dados deve ser uma operação distinta, desabilitada por padrão no MVP, com backup testado, confirmação reforçada e política de retenção/legal validada. Nunca executar como efeito implícito de 'reinicializar bootstrap'.
9. A senha anterior nunca é recuperada nem reapresentada; para trocar credenciais, usar fluxo de redefinição/alteração de senha do Supabase Auth.

Se o usuário escolher reabrir apenas o assistente, manter a conta proprietária atual e autenticação ativa; o wizard pode atualizar dados da loja e, se autorizado, cadastrar um novo administrador e revogar o anterior somente após confirmação e teste de acesso do novo usuário. A política exata de substituição do proprietário deve ser configurada sem risco de deixar a plataforma sem administrador.

## Fora do escopo do bootstrap

- Criar tabelas ou alterar o CRM automaticamente sem inspeção e aprovação.
- Importar dados reais de fornecedores, preços, estoque ou compatibilidade sem fonte.
- Criar senhas padrão, credenciais compartilhadas ou usuários administrativos de demonstração ativos.
- Reexecutar seeds em todo deploy.
- Apagar pedidos, clientes, estoque ou documentos fiscais quando apenas se deseja reabrir o assistente.

## Critérios de aceite

- Primeiro acesso detecta estado pending e apresenta o wizard.
- Wizard coleta dados da loja e cria o primeiro administrador proprietário por Supabase Auth, sem armazenar senha localmente.
- Categorias são carregadas na mesma tabela auto-referenciada, com atributos herdados.
- Produtos demonstrativos são identificáveis, não publicados, sem preço/saldo inventado e removíveis seletivamente.
- Execução repetida ou concorrente não duplica usuários nem seeds.
- Ao concluir, o bootstrap fica bloqueado e não reaparece em visitas ou deploys normais.
- Dados da loja podem ser editados depois sem reiniciar o bootstrap.
- Reinicialização só é iniciada pelo painel por proprietário com reautenticação/MFA, backup e confirmação explícita.
- Reabrir o assistente preserva dados operacionais por padrão; limpeza total é separada e não faz parte do MVP inicial.
- Logs e auditoria nunca contêm senha, tokens ou segredos.

## Decisões pendentes antes da implementação

- Confirmar se a reinicialização desejada deve apenas reabrir o assistente preservando todos os dados (recomendado) ou se também deverá oferecer uma opção separada de limpeza total.
- Confirmar os campos legais da loja que serão obrigatórios no primeiro acesso, considerando que CNPJ/razão social podem depender da formalização da empresa.
- Definir se a conta proprietária inicial deverá obrigatoriamente ativar MFA no primeiro login ou antes de operações administrativas críticas.
- Revisar a taxonomia e os seis produtos demonstrativos antes de executar a carga inicial.