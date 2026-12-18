# 28 — Auditoria de requisitos e definição proposta do MVP

**Status:** auditoria documental inicial; decisões comerciais e jurídicas listadas abaixo aguardam confirmação.  
**Base:** documentos 01–27 e estado do repositório verificado em 17/12/2026.  
**Objetivo:** converter a documentação ampla em um backlog executável, com prioridades, dependências, critérios de aceite e decisões que não podem ser presumidas.

## 1. Resultado da auditoria inicial

- O repositório ainda é predominantemente documental; não há evidência de aplicação funcional, estrutura Next.js/Expo, API, migrations de negócio ou CI implementados.
- O README estava desatualizado: não listava corretamente os documentos 25–27 e continha uma sequência literal de caracteres de quebra de linha no final.
- O documento 19 continua sendo o checklist mestre de auditoria, mas seu status geral e alguns itens devem ser reconciliados com decisões posteriores dos documentos 20–27.
- Os documentos 20 e 21 continuam sendo gates obrigatórios para a governança e a PoC de migrations.
- O documento 26 define privacidade, consentimentos, direitos e snapshots transacionais; ainda depende de inventário real de dados, fornecedores, jurisdições e revisão jurídica.
- O documento 27 define deploys controlados; não autoriza alterar Vercel, GitHub, Supabase ou publicar qualquer release.
- A existência de requisitos em documentos não comprova implementação ou conformidade.

## 2. Escopo candidato do MVP

Esta divisão é uma recomendação para organizar o trabalho. Não altera requisitos já aprovados nem transforma pendências em decisões. Itens marcados “confirmar” precisam de aprovação do responsável pelo produto.

### 2.1 Fundação obrigatória antes de funcionalidades comerciais — P0

- Repositório e monorepo com estrutura clara para Web, API e pacotes compartilhados.
- Ambiente local reproduzível, CI sem deploy automático e política de release do doc 27.
- API central versionada, OpenAPI e SDK.
- Configuração segura de ambiente; backend fixa schema e o cliente não escolhe destino.
- PoC de migrations/ledger por schema e controles de isolamento; nenhuma DDL remota antes de autorização específica.
- Autenticação, sessão, autorização, matriz de papéis e testes negativos.
- RLS e grants revisados separadamente; segredo privilegiado apenas no backend.
- Auditoria de ações críticas, logs sanitizados e gestão de erros.
- Backup, restauração, observabilidade e plano de recuperação adequados ao estágio.
- Inventário de dados pessoais, finalidades, bases legais, fornecedores e retenção.

**Gate:** F0 e F1 do documento 27 aprovados; F2 somente após PoC e autorizações.

### 2.2 Jornada mínima de venda — P0

- Catálogo público, categorias, busca e página de produto.
- Especificações técnicas e compatibilidade confirmada; não sugerir compatibilidade não validada.
- Carrinho e checkout de visitante, sem exigir conta.
- Cálculo e apresentação transparentes de preço, descontos, frete e total.
- Pedido com snapshot transacional dos dados necessários no momento da compra.
- Pagamento por um provedor inicial em sandbox; escolha do provedor e meios depende de decisão comercial.
- Estados de pedido/pagamento, idempotência, webhooks e tratamento de falhas.
- Estoque, reserva, baixa, cancelamento e devolução coerentes e auditáveis.
- Comunicação transacional mínima ao cliente.
- Histórico de pedido com dados da aquisição, independente de alterações posteriores no perfil.

**Gate:** jornada ponta a ponta em ambiente de teste, sem pagamento real, com falhas e concorrência testadas.

### 2.3 Operação mínima da equipe — P0/P1

- Admin protegido com papéis e permissões.
- Cadastro e manutenção de produtos, categorias, preços e disponibilidade.
- Gestão de pedidos, pagamento, separação, expedição/retirada e cancelamento.
- Estoque por unidade com razão de movimentos e reservas.
- Cadastro mínimo de clientes e consulta de histórico, com minimização de dados.
- Registro mínimo de solicitação de assistência técnica e agendamento, se essa operação for parte do lançamento.
- Ordem de serviço com etapas essenciais, orçamento/aprovação e consumo de peças, se assistência estiver no lançamento.

**Confirmar:** se a primeira homologação precisa cobrir vendas e assistência técnica completas simultaneamente ou se a assistência entra em uma segunda release. A plataforma continuará tendo os dois domínios no roadmap.

### 2.4 Privacidade e documentos legais — P0

- Banner de cookies com aceitar, rejeitar e configurar, com bloqueio real de tecnologias opcionais quando exigido.
- Termos de uso, Política de Privacidade, Aviso de Cookies e políticas comerciais versionados.
- Aceite contratual separado de consentimentos opcionais.
- Registro da versão efetivamente apresentada/aceita.
- Canal e fluxo para solicitações dos titulares.
- Área Privacidade e Dados, incluindo revogação, acesso, correção e exclusão elegível.
- Apagar dados de navegação elegíveis e excluir conta sem apagar registros transacionais que devam ser mantidos.
- Snapshot histórico imutável dos dados necessários da aquisição, com acesso restrito e retenção documentada.
- Revisão jurídica dos textos antes da publicação.

**Gate:** testes de consentimento, revogação, exclusão parcial, retenção e integridade dos snapshots.

### 2.5 Conteúdo, CMS e aparência — P1

- Home administrável com componentes tipados e responsivos.
- Gestão de banners, vitrines, categorias, serviços e conteúdo editorial.
- Cabeçalho, menus, topo e rodapé em configurações globais.
- Rascunho, preview, publicação e histórico.
- Temas Light/Dark com tokens e contraste validado.

Recomendação: começar com componentes de conteúdo essenciais e expandir o editor visual sem introduzir HTML/CSS/JS arbitrário.

### 2.6 Mobile — decisão de fase de lançamento

O objetivo de produto prevê App Cliente e App Equipe/Admin. Para controlar prazo e complexidade, recomenda-se definir se:
- ambos os apps fazem parte da primeira homologação; ou
- primeiro se homologa a jornada Web/API e os apps entram em release posterior, reutilizando os contratos já estabilizados.

Não remover os apps do escopo estratégico. A decisão é apenas sobre a ordem e o gate da primeira versão testável.

### 2.7 Marketing e analytics — P1/P2

Para o primeiro ciclo, limitar a coleta a eventos necessários e autorizados, com transparência, minimização e retenção. Campanhas simples e parâmetros de origem podem entrar quando a base de privacidade estiver pronta.

Afiliados, QR/panfletagem avançados, atribuição multi-touch, dashboards extensos, consolidação histórica e expurgo automatizado devem ser fases posteriores, salvo necessidade comercial confirmada. Nunca antecipar expurgo antes de provar a reconciliação dos agregados.

### 2.8 Funcionalidades que não devem bloquear a primeira versão sem justificativa

- Login social Google/Facebook, desativado por padrão.
- Microserviços.
- Integrações múltiplas de gateway/frete quando um provedor inicial atender.
- Analytics avançado, atribuição complexa e afiliados completos.
- Automação de compras de fornecedores; o fluxo aprovado é manual.
- Aplicar serialização a todo o catálogo; somente categorias justificadas.
- Recursos fiscais automáticos sem definição de contador/provedor e operação.
- Internacionalização comercial antes de definir países atendidos e obrigações correspondentes.

Esses itens não são descartados; devem ser priorizados por valor, risco e dependência.

## 3. Registro de decisões pendentes

Nenhum item abaixo deve ser preenchido por suposição. Cada decisão deverá registrar responsável, data, alternativas, escolha, justificativa e documentos afetados.

| ID | Decisão necessária | Impacto | Estado |
|---|---|---|---|
| MVP-01 | Primeira homologação será Web/API ou Web + os dois apps móveis? | Escopo, prazo, testes e distribuição | Aguardando confirmação |
| MVP-02 | Assistência técnica completa entra na primeira versão ou em release posterior? | Agenda, OS, estoque e operação | Aguardando confirmação |
| MVP-03 | Provedor de pagamento inicial e meios aceitos (Pix/cartão etc.) | Checkout, taxas, webhooks e reembolso | Aguardando pesquisa e confirmação |
| MVP-04 | Cobertura de entrega: local, retirada, nacional e transportadoras candidatas | Frete, operação e embalagem | Aguardando confirmação |
| MVP-05 | Política comercial de frete grátis, prazos e restrições | Checkout e margem | Aguardando confirmação |
| MVP-06 | Emissão fiscal de venda/serviço e provedor/contador responsável | Obrigação fiscal e integração | Aguardando orientação contábil |
| MVP-07 | Confirmação de e-mail, recuperação de conta e MFA da equipe | Identidade e segurança | Aguardando confirmação |
| MVP-08 | Papéis iniciais e alçadas de aprovação da equipe | RLS, API e auditoria | Aguardando confirmação |
| MVP-09 | Regras de agenda, duração, capacidade, sinal/pagamento e falta | Assistência técnica | Aguardando confirmação |
| MVP-10 | Mercados atendidos no lançamento: Brasil apenas ou países adicionais? | LGPD, consumo, cookies, idioma e tributos | Aguardando confirmação |
| MVP-11 | Dados obrigatórios no checkout e quando CPF/CNPJ é necessário | Conversão, antifraude e fiscal | Aguardando orientação contábil/jurídica |
| MVP-12 | Canal de suporte, contato de privacidade e responsável pelo atendimento de titulares | Operação e transparência | Aguardando confirmação |
| MVP-13 | Política de retenção por categoria e prazos, com fundamento | Privacidade, banco e expurgo | Aguardando revisão jurídica |
| MVP-14 | Unidades/filiais ativas no lançamento e regras de atendimento por unidade | Estoque, pedido e logística | Aguardando confirmação |
| MVP-15 | Catálogo inicial, SKUs, preços, fotos, compatibilidades e estoque de abertura | Conteúdo e operação | Aguardando preparação de dados |
| MVP-16 | Prazo de reserva, marco da baixa e alçadas de ajuste de estoque | Concorrência e operação | Aguardando confirmação |

## 4. Dependências e ordem recomendada

1. Aprovar fronteira da primeira homologação (MVP-01 e MVP-02).
2. Fechar papéis, fluxos de cliente, segurança e dados pessoais (MVP-07, 08, 11, 12, 13).
3. Definir pagamento, logística e fiscal (MVP-03 a 06).
4. Definir assistência, unidades e estoque (MVP-09, 14, 16).
5. Preparar catálogo e conteúdo real (MVP-15).
6. Finalizar arquitetura/API e PoC de migrations conforme docs 20/21.
7. Construir fatias verticais e testar localmente.
8. Congelar release candidate e seguir gates do doc 27.

Decisões comerciais que dependem de cotações ou contador podem avançar em paralelo à fundação técnica, mas devem estar fechadas antes da implementação final dos fluxos afetados.

## 5. Ajustes documentais necessários

- Atualizar README para indexar docs 25, 26, 27 e este documento 28.
- Atualizar o status geral do documento 19 e reconciliar checklist com decisões posteriores.
- Atualizar documento 22 para apontar a fronteira do MVP e o registro de decisões do documento 28.
- Revisar documentos 01, 05, 08, 09, 12, 15 e 24 quando decisões pendentes forem confirmadas.
- Manter referências cruzadas, sem duplicar a especificação integral em vários documentos.

## 6. Critério de conclusão da Fase 0

A Fase 0 só será considerada concluída quando:
- [ ] Fronteira da primeira homologação aprovada.
- [ ] Itens P0/P1/P2 classificados e rastreáveis.
- [ ] Decisões de negócio que bloqueiam implementação resolvidas ou explicitamente isoladas.
- [ ] Matriz de papéis/permissões aprovada.
- [ ] Jornadas críticas e estados de pedido/pagamento/serviço aprovados.
- [ ] Inventário inicial de dados pessoais e fornecedores documentado.
- [ ] Jurisdições do lançamento confirmadas.
- [ ] Dependências jurídicas, contábeis e de fornecedores identificadas.
- [ ] README e documentos mestres reconciliados.
- [ ] Plano de testes e evidências por gate aprovado.

**Limite:** este documento é planejamento. Não cria aplicação, branches, workflows, deployments, schemas, tabelas, migrations, policies, credenciais ou integrações. Nenhuma ação remota no Supabase ou alteração de configuração do Vercel é autorizada por ele.
