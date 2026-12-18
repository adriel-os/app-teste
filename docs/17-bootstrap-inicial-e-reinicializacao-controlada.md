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

Disponibilizar em **Configurações administrativas → Plataforma → Reinicializar plataforma** uma escolha explícita entre dois modos:

- **Reabrir bootstrap preservando dados:** mantém clientes, pedidos, pagamentos, estoque, OS, documentos fiscais, usuários e histórico. Reabre somente as etapas de configuração permitidas, sem limpar os dados operacionais.
- **Reinicialização completa (apagar dados):** cria backup completo do banco antes da limpeza, verifica a integridade e a possibilidade de restauração e, somente depois da confirmação final, executa a limpeza do escopo selecionado. Ao terminar, grava o estado como pending e o acesso ao endereço principal da plataforma apresenta novamente o wizard de bootstrap.

A escolha do modo ocorre a cada solicitação de reinicialização; não é uma configuração permanente que possa causar apagamentos futuros automaticamente.

### Controles obrigatórios para os dois modos

1. Somente papel Owner/PlatformOwner pode iniciar; exigir sessão recente, reautenticação e MFA.
2. Exibir resumo claro do impacto, ambiente, modo e escopo; exigir confirmação digitando uma frase de segurança e confirmação final separada.
3. Registrar solicitação, ator, data/hora, motivo, modo, escopo, resultado e identificador do backup em auditoria protegida.
4. Entrar em modo de manutenção e bloquear execuções concorrentes durante a operação.
5. A senha anterior nunca é recuperada nem reapresentada; para trocar credenciais, usar fluxo de redefinição/alteração de senha do Supabase Auth.
6. Não iniciar limpeza se o backup falhar, estiver incompleto ou não passar nas verificações. Exibir erro e manter o sistema sem alterações destrutivas.

### Regras adicionais para reinicialização completa

- O backup deve ser completo para o escopo acordado e armazenado fora do banco/projeto que será apagado, em destino protegido, com criptografia, acesso restrito e retenção definida. Backup no mesmo banco que será limpo não é suficiente.
- Registrar metadados do backup: data/hora, projeto/ambiente, escopo, versão do esquema, tamanho, checksum/integridade, destino lógico e resultado da verificação. Não expor credenciais nem URLs assinadas em logs.
- Verificar integridade e, quando tecnicamente viável, realizar teste de restauração em ambiente isolado antes de autorizar o apagamento. A mera existência de um arquivo de backup não comprova que ele é restaurável.
- Se não houver mecanismo de backup/restauração verificável disponível, bloquear a reinicialização completa e oferecer apenas reabertura preservando dados.
- A limpeza deve afetar somente o ambiente e o escopo exibidos na confirmação. Excluir/limpar dados operacionais, dados de autenticação e arquivos de storage exige plano explícito; não presumir que apagar tabelas também apaga objetos externos.
- Preservar o backup fora do ambiente apagado até o fim do prazo de retenção aprovado. A restauração deve ser uma operação administrativa separada, documentada e auditada.
- Depois de limpar com sucesso, reiniciar o estado persistente do bootstrap para pending, invalidar sessões e credenciais anteriores conforme o escopo, e garantir que uma visita ao domínio/URL principal caia no wizard antes de qualquer rota da loja ou painel.
- O novo bootstrap cria um novo administrador proprietário e reaplica os seeds versionados uma única vez. Não recriar usuários antigos nem dados reais por inferência.
- Se a limpeza falhar parcialmente, manter modo de manutenção, registrar o estado de recuperação e impedir acesso normal até restauração ou conclusão segura; nunca anunciar sucesso parcial como reset concluído.

Se o usuário escolher reabrir apenas o assistente, manter a conta proprietária atual e autenticação ativa; o wizard pode atualizar dados da loja e, se autorizado, cadastrar um novo administrador e revogar o anterior somente após confirmação e teste de acesso do novo usuário. A política de substituição do proprietário deve impedir que a plataforma fique sem administrador.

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

- Definir provedor/destino de backup externo, política de retenção, método de verificação e procedimento de teste de restauração.
- Confirmar os campos legais da loja que serão obrigatórios no primeiro acesso, considerando que CNPJ/razão social podem depender da formalização da empresa.
- Definir se a conta proprietária inicial deverá obrigatoriamente ativar MFA no primeiro login ou antes de operações administrativas críticas.
- Revisar a taxonomia e os seis produtos demonstrativos antes de executar a carga inicial.
## Proteção reforçada contra uso malicioso ou conta comprometida

A reinicialização é uma operação de alto risco e deve ser tratada como ação administrativa crítica, não como uma funcionalidade comum do painel. O objetivo é impedir que o roubo de senha, sessão, cookie, token ou mesmo de uma única conta administrativa seja suficiente para apagar a plataforma.

### Separação de funções e aprovação em duas pessoas

- Para **reinicialização completa**, exigir duas contas individuais distintas: um proprietário inicia a solicitação e outro administrador de segurança, previamente autorizado, aprova. O solicitante não pode aprovar a própria operação.
- As duas pessoas devem autenticar-se novamente, cada uma com MFA próprio e sessão independente. Não aceitar duas aprovações da mesma conta, navegador ou sessão.
- A aprovação deve estar vinculada criptograficamente à solicitação, ao ambiente, ao escopo exato, ao modo completo e ao identificador/checksum do backup. Qualquer alteração nesses dados invalida as aprovações.
- Se não houver segundo aprovador cadastrado e validado, aplicar exclusivamente a exceção de administrador único descrita adiante: código temporário por e-mail verificado, reautenticação, MFA, janela de espera e demais controles. Nunca permitir que uma única conta execute a exclusão apenas com senha ou código de e-mail.
- Para reabertura preservando dados, exigir proprietário, reautenticação forte, MFA e confirmação reforçada; a operação também é auditada.

### Autenticação forte e proteção de sessão

- Exigir MFA resistente a phishing, preferencialmente passkeys/WebAuthn ou chave física FIDO2, para proprietário e aprovador. TOTP pode ser alternativa temporária com controles adicionais; SMS não deve ser fator principal para esta ação.
- Exigir reautenticação imediatamente antes de iniciar e novamente antes da aprovação final. Não aceitar apenas uma sessão antiga já autenticada.
- Invalidar ou rotacionar sessões após mudança de credenciais, alteração de papéis, suspeita de comprometimento e conclusão de reset.
- Cookies Secure, HttpOnly e SameSite, proteção CSRF, validação de Origin/Host, proteção contra replay e tokens de uso único com validade curta.
- Aplicar rate limit, detecção de tentativas anormais e bloqueio temporário com alertas; não revelar ao atacante quais verificações internas falharam.
- Não confiar em IP, geolocalização, user-agent ou confirmação por e-mail como fator de autenticação suficiente. Esses sinais podem apoiar detecção, nunca substituir MFA e aprovação separada.

### Janela de segurança e cancelamento

- Depois da segunda aprovação, iniciar uma janela de espera configurável (recomendação inicial: 24 horas) antes do apagamento definitivo.
- Durante a janela, notificar os contatos de segurança cadastrados e exibir a solicitação pendente no painel. Permitir cancelamento por qualquer proprietário autorizado ou pelo responsável de segurança.
- Notificações devem informar ambiente, escopo, solicitante, aprovador, horário previsto e canal seguro para cancelar; nunca incluir segredos ou links que autorizem a operação sem autenticação.
- Qualquer mudança de escopo, backup, credenciais, papéis, risco detectado ou estado do sistema cancela as aprovações e exige novo ciclo.
- Se houver alerta de comprometimento, disputa entre administradores ou indisponibilidade de auditoria/backup, suspender a execução automaticamente.

### Isolamento do mecanismo destrutivo

- A rota de reset não deve ser pública nem acessível por API genérica; implementar caso de uso server-side dedicado, com autorização explícita por ação e escopo.
- Não permitir que o frontend envie SQL, nomes de tabelas, comandos, caminhos de storage ou escopo arbitrário para exclusão. O servidor usa plano fechado e versionado de operações permitidas.
- Credenciais capazes de apagar banco, storage ou backups não devem ficar disponíveis ao processo web normal, navegador, funções comuns ou credenciais de runtime da aplicação.
- A execução destrutiva deve ocorrer em worker/ambiente isolado, com credencial de curta duração, privilégio mínimo, escopo limitado ao ambiente confirmado e liberação somente após validar as duas aprovações, a espera e o backup.
- Separar credenciais de produção, homologação e desenvolvimento. Exibir o ambiente de forma destacada e exigir confirmação literal do identificador do ambiente; bloquear reset de produção por fluxo de teste.
- Backup deve residir em conta/projeto de armazenamento separado, com criptografia, versionamento e retenção imutável/Object Lock quando suportado. A aplicação que executa o reset não pode apagar nem sobrescrever o backup.
- As chaves de backup e destruição devem ser segregadas; nenhuma credencial única pode simultaneamente autorizar a exclusão dos dados originais e do backup.

### Auditoria, alertas e resposta a incidentes

- Registrar em trilha append-only fora do banco alvo: solicitação, aprovações, fatores de autenticação (sem segredos), ambiente, escopo, backup, checksum, janela, cancelamentos, início/fim e resultado por etapa.
- Enviar alertas para canais de segurança independentes do login administrativo (por exemplo, e-mail e canal operacional separado), com opção de confirmar ou contestar a solicitação.
- Alertar também sobre alteração de MFA, inclusão/remoção de aprovadores, mudança de papel proprietário, falhas de backup, tentativas de reset, cancelamentos e uso de credenciais de destruição.
- Manter plano documentado de resposta a incidente: revogar sessões e tokens, suspender reset, preservar logs, rotacionar segredos e restaurar backup em ambiente limpo quando necessário.
- Testar periodicamente restauração, controles de aprovação e cancelamento em ambiente não produtivo. Um backup não testado não deve ser considerado garantia de recuperação.

### Regra de falha segura

Qualquer falha ou incerteza em identidade, MFA, aprovação dupla, espera, integridade do backup, auditoria, isolamento de credenciais ou identificação do ambiente deve resultar em **não executar a limpeza**. O sistema deve manter os dados originais intactos e registrar o bloqueio. Não deve existir override por suporte, API, banco de dados ou variável de ambiente sem processo de recuperação separado, controlado e auditado.

Esses controles reduzem substancialmente o risco, mas não constituem garantia absoluta contra comprometimento simultâneo de administradores, infraestrutura, provedor cloud ou credenciais privilegiadas. A segurança depende também da configuração e operação dos provedores, monitoramento e testes de recuperação.

### Exceção controlada quando existe somente uma conta administrativa

O produto deverá oferecer um caminho alternativo quando houver apenas uma conta administrativa ativa e válida, sem exigir a criação fictícia de um segundo usuário. Essa exceção não enviará uma senha permanente por e-mail: enviará um **código temporário, de uso único e vinculado à solicitação específica de reinicialização**.

- O código será enviado exclusivamente ao endereço de e-mail previamente verificado da conta proprietária. Alterar o e-mail de recuperação exige processo separado, reautenticação forte, MFA e período de segurança; não poderá ser feito durante a solicitação de reset.
- O código será aleatório, de alta entropia, válido por no máximo 10 minutos, aceito uma única vez e vinculado ao identificador da solicitação, modo, ambiente, escopo e backup aprovado. Não poderá ser reutilizado em outra operação.
- Armazenar somente hash seguro do código no servidor; nunca persistir ou registrar o código em logs, analytics, banco em texto puro ou URLs. Invalidar após uso, expiração, cancelamento ou alteração da solicitação.
- A digitação do código não substitui a senha da conta, a reautenticação nem o MFA. Todos continuam obrigatórios. O código por e-mail funciona como confirmação adicional de posse da caixa postal cadastrada.
- Após a validação, manter a janela de espera recomendada de 24 horas, enviar notificação de solicitação e de execução prevista e oferecer cancelamento por canal seguro. A confirmação por e-mail não dispara a limpeza imediatamente.
- Aplicar limites estritos de emissão e tentativas, cooldown, detecção de abuso e alertas. Respostas externas não devem revelar se um endereço existe ou se o código está correto. Muitas falhas bloqueiam a operação e exigem revisão.
- Se o e-mail não estiver verificado, o provedor de envio falhar, a conta estiver sob suspeita, o MFA estiver indisponível, houver alteração recente de credenciais ou qualquer verificação não puder ser concluída, bloquear a reinicialização completa.
- A exceção de conta única deve ser registrada como nível de garantia inferior à aprovação por duas pessoas. Exibir aviso claro ao proprietário e manter a aprovação dupla como caminho preferencial assim que houver segundo aprovador cadastrado.
- A reabertura preservando dados pode seguir o mesmo desafio por e-mail quando houver uma única conta, mas deve continuar exigindo reautenticação, MFA e auditoria.

O código enviado por e-mail **não é uma senha de administrador** e não deve ser reutilizável. E-mail sozinho não é fator suficiente para autorizar apagamento: se a caixa postal e a conta administrativa forem comprometidas simultaneamente, o atacante poderá tentar satisfazer ambos os fatores. A janela de espera, alertas independentes, MFA resistente a phishing, backup imutável e bloqueio por risco continuam obrigatórios.
