# 27 — Plano mestre de implementação, validação local e deploys controlados

**Status:** plano de execução proposto.  
**Objetivo:** desenvolver em ciclos completos, validar localmente e publicar no Vercel somente versões candidatas que atinjam critérios objetivos de prontidão para homologação, evitando deployments por pequenas alterações.

## 1. Fluxo padrão

**Planejar → implementar localmente → testar localmente → revisar → congelar release candidate → deploy controlado em Preview/STAGING → homologar → aprovar produção → publicar.**

Não realizar deploy para cada commit, correção, experimento ou alteração documental. Preview será usado para homologação, não para desenvolvimento cotidiano. Produção somente após aprovação específica.

## 2. Política Vercel

1. Manter o projeto Vercel existente; não criar projetos adicionais sem necessidade e autorização.
2. Inspecionar as configurações disponíveis no plano atual e evitar deploy automático de Preview/Production por pushes rotineiros.
3. Não presumir que ignorar build, desabilitar Git integration ou usar CLI tenham comportamento/custo idêntico; validar antes de alterar.
4. Usar ambiente local para desenvolvimento e testes frequentes.
5. Agrupar mudanças em commits coerentes; commits não implicam deploy.
6. Criar release candidate identificada por tag/commit e changelog.
7. Acionar um deploy Preview por release candidate aprovada.
8. Promover o artefato validado para Production quando tecnicamente suportado e após aprovação; evitar rebuild desnecessário. Se houver rebuild por variáveis/configuração, registrar e repetir validações.
9. Deploy emergencial exige justificativa e aprovação.
10. Monitorar uso e limites da conta; não prometer quantidade fixa nem ausência de consumo.

## 3. Ambientes e isolamento

Preservar a topologia aprovada:
- DEV: execução local.
- STAGING: schema app_staging no projeto Supabase único, acessado pelo deployment Preview.
- PROD: schema public no mesmo projeto Supabase, acessado pelo deployment Production.
- app_dev permanece schema reservado ao DEV quando acesso remoto controlado for necessário.

O backend fixa o schema por deployment. Cliente Web/Mobile nunca escolhe schema. Variáveis e credenciais separadas por ambiente e privilégio mínimo. Schemas não isolam Auth, Storage, Edge Functions, secrets ou outros recursos globais; estes exigem controles específicos.

Nenhuma DDL, migration remota, criação de schema/role/grant/secret sem autorização específica e gates aprovados. Migrations seguem docs 20 e 21 e dependem da PoC.

## 4. Fases de implementação

### Fase 0 — Fechamento de requisitos
- Consolidar docs 01–27 e eliminar contradições.
- Classificar requisitos: confirmado, decisão técnica proposta, pendente jurídico, pendente fornecedor ou fora do MVP.
- Fechar escopo do MVP e critérios de aceite por módulo.
- Mapear fluxos críticos e matriz de permissões.
- Fechar arquitetura, API, OpenAPI, erros e idempotência.
- Completar análise de privacidade, retenção, consentimento e jurisdições atendidas.
- Fechar backup, restore, observabilidade e resposta a incidentes.

**Gate F0:** requisitos P0 rastreáveis, decisões críticas registradas e bloqueios identificados.

### Fase 1 — Fundação técnica local
- Preparar monorepo e estrutura de apps/pacotes.
- Configurar TypeScript strict, lint, formatação, testes e convenções.
- Criar Web e estrutura dos apps RN/Expo conforme roadmap.
- Criar API central versionada, OpenAPI e SDK.
- Configurar validação de ambiente/schema no backend.
- Implementar logging e erros padronizados.
- Configurar CI de qualidade sem deploy automático.
- Criar smoke tests locais.

**Gate F1:** apps compilam; contratos passam; nenhuma credencial secreta no cliente.

### Fase 2 — Banco, migrations e segurança
- Concluir PoC de migrations e ledger por schema.
- Implementar runner seguro somente após aprovação da PoC.
- Modelar entidades, constraints, índices e integridade.
- Implementar RLS e grants por papel, com testes negativos.
- Implementar autenticação, sessão, autorização e auditoria.
- Testar isolamento de ambientes e recursos compartilhados.
- Definir backup, recuperação e restore testado.
- Usar expand-and-contract em mudanças incompatíveis.

**Gate F2:** PoC documentada; migrations determinísticas; testes RLS/autorização aprovados; recuperação validada.

### Fase 3 — Núcleo comercial e operacional
Implementar em fatias verticais integradas:
- clientes, cadastro e checkout visitante;
- catálogo, categorias, atributos e compatibilidade;
- preços, estoque, reservas e movimentações;
- carrinho, frete, pagamentos e pedidos;
- compras de mercadorias e recebimentos;
- serviços, agenda, veículos e ordens de serviço;
- snapshots transacionais dos dados necessários do cliente no momento da compra/contratação.

Cada fatia inclui API, UI, validações, permissões, auditoria, testes e documentação. Uma tela isolada não caracteriza módulo concluído.

**Gate F3:** jornadas completas ponta a ponta em ambiente local/teste, incluindo falhas, concorrência e idempotência.

### Fase 4 — Privacidade, documentos legais e direitos
Com base no doc 26:
- central de documentos legais versionados no Admin;
- banner e preferências de cookies;
- bloqueio de tecnologias não essenciais antes do consentimento quando exigido;
- aceite contratual separado de consentimentos opcionais;
- evidência mínima de aceite e versão;
- área Privacidade e Dados;
- acesso, correção, revogação e solicitações de exclusão;
- apagamento de navegação elegível;
- exclusão de conta com retenção transacional justificada;
- proteção e apresentação de snapshots históricos;
- políticas de cancelamento por jurisdição.

**Gate F4:** revisão jurídica dos textos e fluxos; testes de consentimento, revogação, exclusão parcial, retenção e integridade histórica aprovados.

### Fase 5 — Admin, CMS, temas e operação
- painel modular e permissões;
- editor de home e navegação global;
- temas Light/Dark e tokens;
- gestão de equipe, auditoria e relatórios;
- paridade das ações administrativas aprovadas no App Admin;
- acessibilidade e responsividade.

**Gate F5:** fluxos administrativos completos e autorização consistente entre Web e App.

### Fase 6 — Marketing e analytics
Com base no doc 25:
- campanhas, links, QR e códigos offline;
- afiliados e regras versionadas;
- coleta first-party minimizada e compatível com preferências;
- ingestão em lote, deduplicação e rate limit;
- atribuição de pedidos;
- agregados diários/mensais;
- consolidação manual, simulação e reconciliação;
- expurgo separado, bloqueado até comprovar integridade.

**Gate F6:** métricas reconciliadas, preferências respeitadas e expurgo testado sem atingir dados transacionais.

### Fase 7 — Aplicativos móveis
- App Cliente React Native/Expo.
- App Equipe/Admin React Native/Expo.
- API central e SDK compartilhados.
- secure storage, deep links, push, rede e offline limitado.
- builds internos e testes em dispositivos reais.
- nenhuma regra de negócio duplicada no mobile.

**Gate F7:** jornadas móveis críticas, segurança, notificações e paridade administrativa aprovadas.

### Fase 8 — Release candidate e homologação
- congelar escopo e branch/tag da release candidate;
- gerar changelog e inventário de migrations;
- executar suite completa de testes locais;
- executar build de produção local/CI sem publicar;
- revisar dependências, vulnerabilidades e segredos;
- validar variáveis e destino;
- revisar migrations e plano de execução;
- gerar evidências e aprovações;
- somente então solicitar deploy manual Preview/STAGING;
- homologar checkout, pagamentos em sandbox, frete, serviços, privacidade, exclusão, Admin, apps e recuperação;
- corrigir falhas bloqueantes em novo ciclo local.

**Gate F8:** checklist completo, falhas críticas/altas tratadas, migrations aprovadas e homologação assinada.

### Fase 9 — Produção
- aprovação específica e janela de mudança;
- backup e verificação de recuperação;
- confirmar commit, artefato, migrations, schema e variáveis;
- promoção/deploy de produção conforme runbook;
- smoke tests e monitoramento reforçado;
- rollback de código e forward-fix/compensating migration para banco;
- registrar release, executor, aprovadores, horário e evidências.

**Gate F9:** produção estável, sem alertas críticos, com operação e suporte preparados.

## 5. Definição de pronto por funcionalidade

Uma funcionalidade só é concluída quando possui:
- requisito e regra aprovados;
- fluxos de sucesso e falha;
- autorização no servidor e RLS quando aplicável;
- validação de entradas/saídas;
- logs e auditoria proporcionais;
- acessibilidade e responsividade aplicáveis;
- testes unitários, integração, negativos e segurança;
- documentação e critérios de aceite atualizados;
- migrations e compatibilidade avaliadas;
- revisão de código.

## 6. CI sem deploy automático

Pipeline de CI:
1. instalação reproduzível;
2. lint e formatação;
3. typecheck;
4. testes unitários;
5. integração com serviços controlados;
6. contratos OpenAPI/SDK;
7. análise de dependências e segredos;
8. migrations em banco efêmero/local;
9. build dos apps envolvidos;
10. smoke tests.

CI não publica no Vercel. Deploy é workflow separado, manual e protegido por aprovação. Se o plano não oferecer os controles necessários, o gate permanece externo e só aciona o deploy após aprovação.

## 7. Branches e commits

- main: código aprovado para produção.
- staging: integração candidata à homologação, quando criada e protegida.
- branches feature/bugfix: trabalho incremental.
- PRs agrupam unidades funcionais coerentes; revisão e CI obrigatórios.
- merges não devem disparar deploy automático.
- tags identificam releases.
- commits documentais podem ser agrupados e não exigem deploy de aplicação.

Criar branch staging, proteção e alterar configurações do Vercel somente em tarefa operacional autorizada e após inspeção.

## 8. Gate para deploy Preview

Todos os itens devem estar cumpridos:
- [ ] Release candidate identificada por commit/tag.
- [ ] Escopo e changelog fechados.
- [ ] CI aprovado.
- [ ] Build de produção concluído.
- [ ] Testes de segurança e autorização aprovados.
- [ ] Migrations revisadas e destino confirmado.
- [ ] Nenhuma migration de produção executada sem autorização específica.
- [ ] Variáveis e integrações de STAGING verificadas.
- [ ] Dados de teste não contêm dados pessoais reais desnecessários.
- [ ] Plano de homologação definido.
- [ ] Aprovação explícita do responsável pela release.

## 9. Gate adicional para produção

- [ ] Homologação aprovada.
- [ ] Pagamentos em sandbox e fluxos de falha testados.
- [ ] Frete, pedidos, estoque, serviços e cancelamentos aprovados.
- [ ] Privacidade, consentimento e direitos aprovados.
- [ ] Textos jurídicos revisados para mercados atendidos.
- [ ] Backup recente e restore testado.
- [ ] Migrations e ordem de execução aprovadas.
- [ ] Runbook, monitoramento e suporte prontos.
- [ ] Rollback de código e recuperação de banco documentados.
- [ ] Aprovação explícita de produção.

## 10. Gestão de limites e custo

- Medir deployments e uso real no painel Vercel.
- Preferir uma publicação Preview por release candidate completa, não por feature.
- Evitar previews de branches efêmeras e deploys por push.
- Usar execução local, CI e banco de teste controlado para feedback frequente.
- Não usar Production para testes.
- Não presumir que Preview/Production não consomem limites; verificar plano e métricas atuais.
- Validar visualmente features localmente sempre que possível.
- Registrar motivo de qualquer deploy adicional.

## 11. Ações que este plano não autoriza

Não autoriza mudanças nas configurações do Vercel/GitHub, criação de branches/regras/workflows/secrets, DDL ou migrations remotas, alterações no Supabase, publicação de textos jurídicos definitivos, deploy Preview/Production, pagamentos reais ou expurgo de dados reais. Cada ação operacional exige autorização e gates específicos.

## 12. Indicadores de progresso

Acompanhar requisitos P0 concluídos, módulos prontos, testes aprovados/falhos, vulnerabilidades por severidade, migrations pendentes e evidências da PoC, bloqueios jurídicos/fornecedores, release candidates prontas, deployments por release e falhas encontradas na homologação.

**Meta operacional:** maximizar feedback local, agrupar alterações e realizar deploy somente quando uma versão integrada estiver realmente pronta para homologação. Código compilando não equivale a versão pronta para teste.
