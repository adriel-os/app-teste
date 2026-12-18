# Plataforma de loja virtual e assistência técnica de mobilidade elétrica

Repositório do projeto `app-teste`. O produto reunirá loja virtual de peças e acessórios, assistência técnica, operação interna, painel administrativo, API reutilizável e aplicativos móveis Cliente e Equipe/Admin.

## Estado atual do repositório

**Atenção: o repositório contém documentação, não a aplicação implementada.** Na revisão documental de 17/12/2026, não havia evidência de estrutura funcional Next.js/Expo, API, migrations de negócio ou CI. Não considerar um deployment antigo como prova de que a aplicação está pronta ou funcional.

A implementação deve seguir o plano de fases e os gates dos documentos 27 e 28. Deploys no Vercel serão controlados e agrupados por release candidate; não haverá publicação a cada commit.

## Topologia Supabase aprovada

A aplicação usará **um único projeto Supabase**:
- Projeto: `app-teste-production`
- Ref: `bndpyabpfpxlrcyjknrv`
- Região: `sa-east-1`

Ambientes lógicos por schema PostgreSQL:
- DEV → `app_dev`
- STAGING → `app_staging`
- PROD → `public`

O projeto antigo do CRM (`dggscdehvumxtaggxmci`) permanece separado, intocado e não será reaproveitado.

**Importante:** schemas não isolam automaticamente Auth, Storage, Edge Functions, secrets, configuração da Data API, backups ou outros recursos de projeto. A API deve fixar o schema no backend de cada ambiente; navegador e apps mobile nunca podem selecionar o schema. A PoC deve demonstrar que credenciais operacionais de DEV/STAGING não conseguem acessar produção. Ver docs 20 e 21.

## Canais e stack proposta

- Web: Next.js, React e TypeScript.
- UI Web: shadcn/ui e Tailwind CSS, com tokens Light/Dark configuráveis.
- Backend: monólito modular com casos de uso compartilhados.
- Banco: Supabase/PostgreSQL.
- API: REST versionada, OpenAPI e SDK gerado.
- Mobile: React Native com Expo e Expo Router, em apps separados para Cliente e Equipe/Admin.
- Deploy Web: Vercel.
- Versionamento e governança: GitHub e migrations SQL imutáveis.

Os quatro canais (loja Web, painel Web, App Cliente e App Equipe/Admin) compartilham a mesma lógica de negócio e API. Não duplicar regras de domínio no mobile.

## Funcionalidades estruturais

- Checkout como visitante aprovado para o MVP; conta opcional.
- Checkout único, pagamento central e pedidos operacionais por unidade.
- Estoque por unidade com razão de movimentos, reservas e rastreabilidade por serial onde aplicável.
- Compras internas inicialmente manuais e recebimento vinculado a pedido/documento fiscal conferido.
- Catálogo técnico com categorias, atributos tipados e compatibilidade confirmada.
- CMS visual para montar a home com seções tipadas e responsivas; cabeçalho, topo, menus e rodapé como estruturas globais.
- Temas Light/Dark com tokens semânticos e preferência individual.
- API única para Web e ambos os apps.
- App Cliente para navegação, compra, pedidos, veículos e assistência.
- App Equipe/Admin com paridade das ações administrativas aprovadas na Web.
- Privacidade, consentimentos, cookies, direitos dos titulares e snapshots transacionais conforme doc 26.

## Princípios

1. Monólito modular; não iniciar com microserviços prematuros.
2. Separar domínio, aplicação, infraestrutura e apresentação.
3. Código cliente não consulta diretamente tabelas de negócio.
4. API valida identidade, permissão, propriedade e escopo em cada operação.
5. Nenhum cliente escolhe schema Supabase.
6. RLS e grants são revisados separadamente.
7. Nunca expor service-role/secret key em navegador ou app móvel.
8. Compatibilidade técnica de peças exige confirmação; não inferir.
9. Não armazenar dados completos de cartão.
10. Migrations são versionadas no GitHub e não são editadas depois de aplicadas.
11. Mudanças destrutivas exigem aprovação, backup/restore testado e plano de recuperação.
12. CMS e temas aceitam configurações tipadas e validadas, não código arbitrário.
13. Desenvolvimento e testes rotineiros ocorrem localmente/CI; deploy só após gate de release candidate.

## Documentação

### Produto, arquitetura e UX
- [01 — Visão do produto](docs/01-visao-produto.md)
- [02 — Arquitetura](docs/02-arquitetura.md)
- [03 — Segurança](docs/03-seguranca.md)
- [04 — Domínio, dados e integrações](docs/04-dominio-dados-integracoes.md)
- [05 — Loja e agendamento](docs/05-loja-e-agendamento.md)
- [06 — Decisões e roadmap](docs/06-decisoes-roadmap.md)
- [07 — UX/UI e painel administrativo](docs/07-ux-ui-painel-administrativo.md)
- [08 — Produto, checkout, frete e transportadoras](docs/08-produto-checkout-frete-e-transportadoras.md)
- [09 — Checkout único e pedidos por unidade](docs/09-checkout-unico-e-pedidos-por-unidade.md)
- [10 — Compras de mercadorias e desempenho](docs/10-compras-de-mercadorias-e-desempenho.md)
- [11 — Analytics próprio e rastreamento de produtos](docs/11-analytics-proprios-e-rastreamento-de-produtos.md)
- [12 — Cadastro de clientes e validação cadastral](docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md)
- [13 — Jornada da loja e checkout](docs/13-jornada-navegacao-loja-checkout.md)
- [14 — Cadastro de produtos, serviços, atributos e mídias](docs/14-cadastro-produtos-servicos-atributos-e-midias.md)
- [15 — Estoque, movimentações e rastreabilidade](docs/15-gestao-de-estoque-movimentacoes-e-rastreabilidade.md)
- [16 — Categorias hierárquicas e atributos herdados](docs/16-categorias-hierarquicas-e-atributos-herdados.md)
- [17 — Bootstrap e reinicialização controlada](docs/17-bootstrap-inicial-e-reinicializacao-controlada.md)
- [18 — Releases e migrations](docs/18-versionamento-de-releases-e-migrations.md)

### Governança, auditoria e implementação
- [19 — Checklist de auditoria e fechamento de requisitos](docs/19-checklist-auditoria-e-fechamento-de-requisitos.md)
- [20 — Governança corporativa do banco e migrations](docs/20-governanca-corporativa-banco-de-dados-e-migrations.md)
- [21 — PoC de migrations do item 1.2](docs/21-plano-implementacao-poc-migrations-item-1-2.md)
- [22 — Plano mestre de estratégias para as pendências](docs/22-plano-mestre-estrategias-pendencias-mvp-e-mercado.md)
- [23 — Auditoria conceitual: CMS, temas, API e mobile](docs/23-auditoria-conceitual-cms-temas-api-e-mobile.md)
- [24 — Especificação de implementação mobile React Native](docs/24-especificacao-implementacao-mobile-react-native.md)
- [25 — Marketing, campanhas, afiliados, analytics e consolidação](docs/25-marketing-campanhas-afiliados-analytics-e-consolidacao.md)
- [26 — Privacidade, consentimentos, cookies, direitos e registros de pedidos](docs/26-privacidade-consentimentos-cookies-direitos-e-registros-de-pedidos.md)
- [27 — Plano mestre de implementação local e deploy controlado](docs/27-plano-mestre-implementacao-local-releases-e-deploy-controlado.md)
- [28 — Auditoria de requisitos e definição proposta do MVP](docs/28-auditoria-requisitos-e-definicao-proposta-do-mvp.md)

## Estado de implementação

Os documentos descrevem decisões e requisitos; não comprovam que tabelas, schemas, policies, APIs, apps ou integrações existam. Não executar alterações remotas no Supabase nem migrations sem autorização específica e evidência de aprovação dos gates aplicáveis. Configurações do Vercel/GitHub e deployments também dependem de autorização específica.

## Estratégia de releases

Desenvolvimento, correções e testes frequentes serão feitos localmente e em CI sem deploy. Uma versão só será publicada em Preview quando estiver integrada, passar os critérios de prontidão e for explicitamente aprovada para homologação. Produção exige aprovação adicional. Ver docs 27 e 28.
