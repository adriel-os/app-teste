# 23 — Revisão conceitual e expansão de arquitetura: CMS visual, temas, API e mobile

**Status:** Especificação proposta — aguarda aprovação; não implementada  
**Base da revisão:** documentação disponível no repositório em 17/12/2026  
**Escopo:** consistência arquitetural e novos requisitos para editor visual da loja, temas, API pública/administrativa e clientes móveis.

## 1. Resultado da revisão

O repositório contém documentação de produto e arquitetura, mas, na inspeção realizada, não contém código-fonte da aplicação, `package.json`, diretório `src/` ou `app/`. Portanto, esta é uma auditoria de conceito e documentação, não uma auditoria estática/dinâmica do código.

### Achados prioritários

| Severidade | Achado | Risco | Tratamento proposto |
|---|---|---|---|
| Bloqueador | README aponta para o projeto Supabase antigo do CRM | Agente pode configurar ou alterar o projeto errado | Corrigir README e manter o CRM explicitamente fora do escopo |
| Bloqueador | Um projeto Supabase e três schemas são descritos como ambientes, mas o isolamento dos serviços compartilhados não está totalmente fechado | Acesso cruzado entre ambientes e impacto operacional | Fixar schema no backend, separar credenciais por schema e testar Auth/Storage/Functions; documentar risco residual |
| Bloqueador | Não há contrato de API versionado para aplicações externas | Web e mobile podem implementar regras e formatos diferentes | API REST versionada, OpenAPI e SDK gerado |
| Alto | Edição da home é citada, mas sem especificação de um page builder | Implementações incompatíveis, conteúdo quebrado em mobile e dificuldade de publicar/recuperar versões | Editor por seções tipadas, com rascunho, preview, publicação e revisão |
| Alto | Temas claro/escuro são pendentes, sem modelo de tokens, validação ou persistência | Cores inconsistentes, contraste insuficiente e divergência entre Web e React Native | Tokens semânticos por esquema de cor e fonte única de tema |
| Alto | Não existe especificação de aplicativos nativos nem paridade de funcionalidades | Mobile vira uma segunda aplicação com regras divergentes ou funções administrativas ausentes | Dois aplicativos React Native, cliente e equipe, consumindo a mesma API |
| Alto | Auth e Storage são compartilhados na topologia escolhida | Usuários, sessões, objetos e permissões podem atravessar ambientes | Contas de teste, buckets separados, políticas e allowlists; não copiar dados reais |
| Médio | Alguns documentos repetem decisões e contêm referências antigas/incompletas | Ambiguidade para agentes e manutenção documental difícil | Documentos 23/24 como especificações de referência e links a partir dos documentos-base |
| Médio | "Admin responsivo" não define quais fluxos são realmente executáveis em celular | Painel apenas encolhido, sem boa operação de balcão/oficina | Aplicativo nativo com paridade de casos de uso e fluxos adaptados a toque |

### Correção de conceito mais importante

**Schema é uma separação lógica de objetos do PostgreSQL; não representa uma fronteira equivalente a projetos Supabase independentes.** A documentação do Supabase exige adicionar schemas customizados à configuração global de schemas expostos e conceder privilégios aos papéis usados pela Data API. O cliente REST também seleciona o schema de leitura/escrita por `Accept-Profile` e `Content-Profile`; o cliente JavaScript pode selecionar outro schema por consulta. Assim, um cliente público que recebe permissões sobre os três schemas não pode ser considerado isolado apenas porque a aplicação tem uma variável de ambiente diferente.

Referências oficiais verificadas:
- Supabase — Using Custom Schemas: https://supabase.com/docs/guides/api/using-custom-schemas
- Supabase — Securing your API: https://supabase.com/docs/guides/api/securing-your-api

A topologia aprovada pelo responsável pelo produto permanece: um projeto `app-teste-production`, com `app_dev`, `app_staging` e `public`. Este documento não altera essa decisão. Ele define controles e testes necessários e explicita o risco residual dessa escolha.

---

## 2. Arquitetura de canais e responsabilidades

A plataforma passa a ter quatro superfícies de produto, mas **um único backend de domínio**:

1. **Web pública:** loja, páginas, home, busca, produto, carrinho, checkout e conteúdo.
2. **Web administrativa:** gestão operacional e configurações.
3. **App Cliente:** navegação de produtos, compra, pedidos, veículos e ordens de serviço.
4. **App Equipe/Admin:** operações administrativas e de oficina, com capacidade de executar pelo app todas as ações administrativas aprovadas para a plataforma.

As quatro superfícies chamam os mesmos casos de uso no backend. Não duplicar regras de preço, autorização, estoque, pagamento, frete, pedido ou OS no frontend ou nos aplicativos.

### Estrutura de repositório recomendada

Adotar monorepo quando a implementação começar:

```text
apps/
  web/                    # Next.js: loja pública, painel admin e API HTTP
  mobile-customer/        # React Native / Expo: cliente
  mobile-admin/           # React Native / Expo: equipe e administração
packages/
  api-client/             # SDK gerado a partir do OpenAPI
  api-contracts/          # OpenAPI, schemas e tipos públicos
  design-tokens/          # tokens semânticos Light/Dark
  domain-contracts/       # enums e DTOs compartilhados, sem lógica server-only
  validation/             # validadores compartilháveis quando seguros
```

A estrutura é uma direção, não autorização para criar código agora. O domínio, os casos de uso, os repositórios e os adapters permanecem no backend da aplicação web, organizado como monólito modular. Não criar microserviços ou uma segunda API só para o mobile.

**Não compartilhar componentes React DOM com React Native.** Compartilhar contratos, tokens, SDK, regras puras compatíveis e nomenclaturas; implementar componentes e padrões de interface próprios para cada plataforma.

---

## 3. API central e reutilizável

### 3.1 Decisão arquitetural

Criar uma API HTTP própria, versionada, documentada e independente da estrutura das tabelas. A implementação inicial pode utilizar Route Handlers do Next.js como adaptadores HTTP, chamando os casos de uso do monólito modular. O código web, o app Cliente e o app Admin consomem o mesmo contrato.

Base proposta: `/api/v1`.

A API é o contrato estável de integração. O schema PostgreSQL, nome de tabela, estrutura de JSONB interna ou fornecedor externo nunca devem fazer parte do contrato público.

### 3.2 OpenAPI como fonte de verdade

- Manter a especificação OpenAPI versionada no GitHub, por exemplo em `docs/api/openapi.yaml`.
- Fixar uma versão da especificação compatível com as ferramentas escolhidas; validar a compatibilidade dos geradores antes de adotar a versão mais recente.
- Documentar autenticação, autorização, papéis, parâmetros, filtros, paginação, erros, idempotência, limites e exemplos.
- Gerar SDK TypeScript para Web e React Native; não copiar interfaces manualmente em múltiplos projetos.
- Publicar documentação navegável e changelog da API.
- Validar os endpoints implementados contra o contrato em CI (contract tests).
- Mudança incompatível exige nova versão principal da API ou período formal de depreciação.

OpenAPI é um formato independente de linguagem para descrever APIs HTTP e permite gerar documentação, clientes e ferramentas de teste: https://spec.openapis.org/oas/latest.html

### 3.3 Autenticação e autorização

- Web: sessão segura em cookie HttpOnly, Secure e SameSite, com proteção CSRF conforme o fluxo adotado.
- Mobile: token de acesso Bearer obtido pelo fluxo de autenticação suportado; armazenamento de credenciais em Keychain/Keystore por biblioteca segura, nunca em armazenamento simples.
- O backend valida identidade, sessão, papel, escopo e propriedade do recurso em toda operação.
- Esconder botão no frontend não é autorização. Toda rota administrativa aplica autorização server-side.
- Testar BOLA/IDOR: trocar IDs de clientes, pedidos, veículos, anexos, OS ou unidades não pode revelar ou alterar dados de terceiros.
- Não usar `user_metadata` editável pelo usuário como fonte de autorização. Papéis e claims confiáveis vêm de fonte server-side.
- Sessões e tokens devem ter política de expiração, renovação, revogação e resposta a perda de dispositivo.
- A autenticação Supabase pertence ao mesmo projeto e é compartilhada pelos três ambientes lógicos; contas de teste e acessos ao endpoint de cada ambiente devem seguir allowlist.

### 3.4 Regra obrigatória para seleção de schema

O aplicativo cliente **nunca envia nem escolhe** `app_dev`, `app_staging` ou `public`.

- Cada deployment do backend tem um destino fixo e allowlisted.
- O schema é selecionado por configuração server-side validada na inicialização e pelo mecanismo de persistência, nunca por query string, body, header, hostname arbitrário ou campo informado pelo usuário.
- O backend deve falhar ao detectar incompatibilidade entre ambiente, URL, schema permitido, credencial e release.
- Não incluir os três schemas na API pública do Supabase com grants amplos para `anon`/`authenticated`.
- Mobile e navegador não fazem CRUD direto nas tabelas da aplicação pelo Supabase Data API. Acesso aos dados de negócio passa pela API da aplicação.
- A PoC do documento 21 deve demonstrar que o usuário/credencial do backend DEV não consegue consultar nem alterar `app_staging` ou `public`; o mesmo para STAGING.
- Preferência: credenciais de banco/roles restritas por schema e servidor, com privilégios mínimos. Validar tecnicamente a forma compatível com Supabase, RLS, Auth e pooling antes de escolher o mecanismo.
- Se a PoC não conseguir demonstrar restrição real por schema, registrar como bloqueador de segurança e não declarar isolamento forte. Não mascarar a limitação com nomes de variáveis ou checagens apenas na aplicação.

### 3.5 Organização inicial dos recursos HTTP

A lista abaixo orienta o contrato; não exige criar todos os endpoints de uma vez.

**Loja e conteúdo**
- `GET /storefront/home`
- `GET /storefront/navigation`
- `GET /storefront/theme`
- `GET /categories`, `GET /products`, `GET /products/{id}`
- `GET /search`
- `GET /services`

**Carrinho e checkout**
- `POST /carts`, `GET /carts/{id}`, `PATCH /carts/{id}/items/{itemId}`
- `POST /checkout/quotes` para validar preço, estoque, frete e totais
- `POST /orders` para criar pedido com idempotency key
- `GET /orders/{id}` e `GET /me/orders`
- `GET /orders/{id}/shipments`
- `POST /payments/{id}/retry` ou recursos equivalentes conforme gateway

**Conta e assistência**
- `GET/PATCH /me/profile`
- `GET/POST/PATCH /me/addresses`
- `GET/POST/PATCH /me/vehicles`
- `GET /me/work-orders`, `GET /work-orders/{id}`
- `POST /service-bookings`
- `GET /work-orders/{id}/quotes`, `POST /quotes/{id}/decisions`

**Administração**
- recursos administrativos para clientes, fornecedores, produtos, categorias, preços, estoque, compras, pedidos, pagamentos, transportadoras, serviços, agenda, OS, usuários, papéis, relatórios, configurações e auditoria.
- rotas explícitas para aprovar, cancelar, reservar, receber, transferir, estornar ou publicar; evitar endpoints genéricos que aceitem qualquer alteração de estado.
- conteúdo: `GET/PUT /admin/pages/{pageId}/draft`, `POST /admin/pages/{pageId}/preview`, `POST /admin/pages/{pageId}/publish`, `POST /admin/pages/{pageId}/revisions/{revisionId}/restore`.
- tema: `GET/PUT /admin/store-theme`, `POST /admin/store-theme/preview`, `POST /admin/store-theme/publish`.

A nomenclatura final deve ser consistente e refletida no OpenAPI.

### 3.6 Regras transversais da API

- Respostas e parâmetros tipados; validação de entrada no servidor.
- Paginação cursor-based para listas grandes; filtros e ordenação allowlisted.
- Erros estruturados e estáveis, sem stack trace ou dados internos; incluir código de erro, mensagem segura, campos inválidos e request/correlation ID.
- Idempotency key para criação de pedidos, pagamento, reembolso, recebimento de estoque e outras mutações que possam ser repetidas.
- Limites de taxa por IP, usuário, rota e risco; proteção contra brute force e abuso.
- Timeouts, tamanho máximo de payload, validação de anexos e upload por URL assinada e curta duração quando apropriado.
- Auditoria para mutações administrativas e ações financeiras.
- Datas em ISO 8601 com timezone; persistência UTC; moeda e valores monetários com representação decimal/inteiro em unidade mínima, nunca float binário.
- Não vazar dados pessoais em mensagens, logs, notificações ou erros.
- Realtime e push são mecanismos de atualização, não fonte de verdade: cliente sempre pode recarregar o estado canônico pela API.
- Métricas e logs com request ID; nunca registrar tokens, senhas, dados completos de cartão ou payloads pessoais desnecessários.

### 3.7 Definition of Done da API

- OpenAPI cobre endpoint e cenários autorizados.
- SDK gerado e consumido por pelo menos um fluxo Web e um fluxo Mobile de referência.
- Testes de contrato, autorização, IDOR/BOLA, validação, paginação, idempotência e rate limit.
- Cada endpoint declara papel, escopo, efeito colateral, auditoria e política de erro.
- O endpoint não consegue mudar o schema de destino via input do cliente.
- Logs e documentação não expõem segredos.

---

## 4. Editor visual da home (CMS / Page Builder)

### 4.1 Objetivo e princípio

O administrador poderá montar e reorganizar visualmente a home sem alterar código. O editor será baseado em **seções tipadas e componentes aprovados**, não em HTML, JavaScript ou CSS arbitrário.

O conteúdo deve ser responsivo por padrão. Cada tipo de seção define layouts e comportamentos permitidos para desktop, tablet e mobile, evitando que o administrador crie uma composição que só funciona em desktop.

### 4.2 Zonas de edição

Separar duas áreas do editor:

1. **Estrutura global da loja:** barra de anúncio/topo, cabeçalho, logo, busca, ações de conta/carrinho, menus principal e secundário, navegação mobile e rodapé. Esses elementos são globais, aparecem em páginas conforme sua configuração e não se misturam livremente ao conteúdo da home.
2. **Canvas da página:** seções de conteúdo da home, ordenáveis, ativáveis, duplicáveis, configuráveis e removíveis. A posição do menu e do cabeçalho permanece controlada no shell global para preservar navegação e acessibilidade.

### 4.3 Tipos de seção previstos

A arquitetura deve suportar um registro de tipos extensível. Cada tipo declara schema de configuração, validação, renderer web, renderer mobile, preview, versão do schema e capacidades responsivas.

Tipos iniciais:
- **Hero/banner principal:** imagem ou mídia, texto, CTA, variação de layout e ponto focal/crop.
- **Faixa de anúncio:** mensagem curta, link e período de exibição.
- **Carrossel/grade de banners:** campanhas e destinos.
- **Produtos em destaque:** seleção manual de produtos.
- **Vitrine por categoria:** busca dinâmica por categoria e filtros aprovados.
- **Mais vendidos / novidades / ofertas:** consulta automática, sempre baseada em dados reais.
- **Categorias em destaque:** cards, ícones ou imagens.
- **Marcas atendidas:** marcas cadastradas e autorizadas.
- **Serviços/oficina:** serviços, benefícios e CTA de agendamento/contato.
- **Conteúdo editorial:** texto, imagem, vídeo ou material educativo.
- **Benefícios e confiança:** garantia, suporte, entrega, formas de pagamento — somente afirmações verdadeiras e configuradas.
- **Passo a passo:** como comprar, enviar para assistência ou solicitar orçamento.
- **Depoimentos/avaliações:** apenas conteúdo com origem e política de publicação definidas.
- **FAQ:** perguntas e respostas estruturadas.
- **Conteúdo de artigos/guias:** conteúdos existentes, sem duplicar texto em cada seção.

O editor deve permitir habilitar novos tipos no futuro sem reconstruir todo o sistema, mas tipos publicados precisam permanecer compatíveis com revisões antigas.

### 4.4 Interação do editor

- Lista/canvas de seções com arrastar-e-soltar e controles acessíveis de mover para cima/baixo.
- Adicionar seção por catálogo de tipos e modelos prontos.
- Editar propriedades em painel lateral ou formulário contextual.
- Duplicar, ocultar, excluir, desfazer/refazer e restaurar.
- Preview Desktop, Tablet e Mobile com largura representativa; permitir abrir preview em rota privada.
- Mostrar avisos de configuração incompleta, imagem sem texto alternativo, CTA inválido, seção vazia ou conteúdo indisponível.
- Salvar automaticamente o rascunho, mas exigir ação clara para publicar.
- Mostrar quem alterou, quando e qual revisão está em edição.
- Suportar edição mobile por lista ordenável e formulários adaptados ao toque; não exigir arrastar itens com precisão em tela pequena.

### 4.5 Configuração responsiva

Cada seção deve usar layouts predefinidos e configuração limitada:
- número permitido de colunas por breakpoint;
- orientação horizontal/vertical;
- proporção de mídia e ponto focal;
- alinhamento e ordem de conteúdo;
- comportamento de carrossel ou grade;
- espaçamento por escala de tokens;
- número máximo de cards por visualização.

Não aceitar posições absolutas arbitrárias, larguras em pixels livres nem scripts. A responsividade base é fornecida pelo renderer; configurações por breakpoint são exceções controladas.

### 4.6 Modelo de conteúdo recomendado

O modelo lógico deve considerar:
- página identificada por slug e tipo;
- revisão imutável de página com estado draft/published/archived;
- lista ordenada de seções na revisão;
- cada seção com ID estável, type key, config JSON validado e config schema version;
- referências a produtos, categorias, coleções, mídia e conteúdo por ID, não cópia de dados transacionais;
- menus e estrutura global de navegação em configurações próprias;
- registro de publicação com autor, data, revisão e motivo opcional.

O formato de configuração pode ser JSONB, mas cada seção é validada no servidor por schema versionado. Não aceitar chaves desconhecidas, URLs não permitidas, HTML arbitrário, estilos livres ou propriedades não reconhecidas.

### 4.7 Publicação, histórico e operação

- Draft nunca é servido à loja pública.
- Publish valida todas as seções, referências, mídia, links e configurações; publicação é atômica.
- Cada publicação cria uma revisão imutável; restaurar uma versão anterior cria uma nova revisão, não apaga o histórico.
- Preview usa token curto e restrito; não indexável nem público.
- Publicação exige permissão específica e auditoria.
- Definir cache e revalidação da home após publicação, sem exigir novo deploy.
- Conteúdo dinâmico de produto deve resolver preço e disponibilidade atuais; o editor salva critérios/IDs, não uma cópia desatualizada do estoque.
- Agendamento de publicação e expiração pode entrar após MVP, mas o modelo de revisões não deve impedir essa evolução.

### 4.8 Critérios de aceite

- Administrador monta a home com tipos aprovados e reordena seções.
- Desktop, tablet e mobile são exibidos e testados no preview.
- A home pública só recebe conteúdo publicado.
- Alterações não publicadas não afetam a loja.
- É possível voltar para uma revisão anterior.
- Seção inválida ou incompatível não pode ser publicada.
- O editor funciona por teclado e em celular.
- Alteração de preço/estoque do produto reflete a fonte transacional, não cópia antiga no CMS.

---

## 5. Temas Light/Dark e personalização de cores

### 5.1 Separar tema da loja e preferência do usuário

Existem duas configurações distintas:

1. **Tema/identidade da loja:** cores da interface pública, configuradas por administrador e publicadas para todos os clientes.
2. **Preferência de aparência do usuário:** escolha entre `light`, `dark` e `system`, armazenada por usuário/dispositivo. A escolha não altera as cores globais da marca; apenas seleciona o conjunto Light ou Dark.

A área administrativa também deve oferecer alternância Light/Dark/System para a própria interface, sem confundir preferência pessoal com a identidade visual da loja.

### 5.2 Tokens semânticos

Adotar CSS variables e tokens semânticos do shadcn/ui, em vez de classes com valores de cor fixos. Manter pares de foreground/background e conjuntos separados para Light e Dark.

Tokens mínimos a avaliar conforme os componentes usados:
- `background`, `foreground`;
- `card`, `card-foreground`;
- `popover`, `popover-foreground`;
- `primary`, `primary-foreground`;
- `secondary`, `secondary-foreground`;
- `muted`, `muted-foreground`;
- `accent`, `accent-foreground`;
- `destructive` e foreground correspondente;
- `border`, `input`, `ring`;
- `chart-1…chart-n` e tokens de sidebar se usados;
- `radius` como token não cromático opcional.

A documentação atual do shadcn recomenda CSS variables e semantic tokens; o modo escuro substitui os mesmos tokens dentro do seletor `.dark`: https://ui.shadcn.com/docs/theming

### 5.3 Editor de tema no admin

- Painel de cores separado em Light e Dark.
- Controles de cor com preview instantâneo na UI real e em componentes exemplares.
- Permitir editar tokens aprovados; não fornecer campo de CSS livre.
- Validar formato, faixa e combinação de cores.
- Calcular contraste de texto/controles e avisar ou bloquear combinações que falhem na meta de acessibilidade aprovada.
- Mostrar preview de loja, produto, botão, formulário, tabela, modal e estados de alerta.
- Presets e opção de restaurar padrão.
- Salvar rascunho, publicar, registrar revisão e permitir restauração.
- Não expor paleta não publicada ao público.
- A aplicação carrega tokens publicados com cache e fallback seguro para o tema padrão.

### 5.4 Persistência e uso no React Native

A fonte canônica dos tokens será um documento JSON validado e versionado, servido por API. O frontend web converte tokens em CSS variables. O React Native aplica os mesmos valores semânticos por seu sistema de estilos nativo; ele não deve tentar depender de CSS variables do navegador.

A preferência `system/light/dark` é independente da paleta da marca. No mobile, respeitar o tema do sistema por padrão e permitir escolha manual. A paleta Light e Dark deve ser testada em telas reais Android/iOS.

### 5.5 Segurança e qualidade

- Aceitar somente tokens allowlisted e valores de cor parseáveis; nunca executar CSS recebido do banco.
- Não permitir injeção de CSS, URL, seletor ou HTML no tema.
- Garantir foreground apropriado para cada superfície.
- Testar estados de foco, hover, disabled, erro, sucesso e gráficos nos dois temas.
- Guardar autor, horário, revisão e aprovação do tema.
- A alteração de tema não pode quebrar contraste, ícones, imagens transparentes ou gráficos.

---

## 6. Supabase compartilhado: controles que precisam ser comprovados

A topologia permanece:
- DEV: `app_dev`
- STAGING: `app_staging`
- PROD: `public`

Mas a segregação deve ser validada separadamente para:

**Data API e banco**
- Não expor os três schemas a clientes públicos com os mesmos grants.
- A API própria fixa o schema por deployment.
- Credenciais/roles do backend com privilégios mínimos e escopo testado.
- RLS e grants revisados independentemente.
- Views usam configuração que respeite RLS (por exemplo, security invoker onde aplicável).
- Migrations e ledger por schema.

**Auth**
- Auth é do projeto, não de um schema de negócio. Usuários, provedores e sessões são compartilhados.
- Usar contas sintéticas de desenvolvimento e homologação.
- Definir allowlist para acesso a endpoints não produtivos.
- Não assumir que usuário de teste ou token de homologação está isolado de produção.
- Testar revogação de sessão, MFA e claims confiáveis.

**Storage**
- Criar buckets/escopos separados por ambiente, com policies explícitas e nomes/prefixos não tratados como controle de segurança por si só.
- Separar arquivos públicos e privados.
- Upload e download via backend/URLs assinadas curtas quando apropriado.
- Testar que credencial de DEV não lista, baixa, substitui ou apaga mídia de PROD.

**Edge Functions e segredos**
- Secrets e funções de projeto podem estar compartilhados no projeto.
- Cada função valida destino e configuração por allowlist; não recebe schema livre de um request.
- Provedores externos devem ter sandbox/produção e credenciais separadas.
- Se não for possível provar isolamento dos recursos compartilhados, registrar limitação e restringir o uso de DEV/STAGING a dados sintéticos e acessos controlados.

**Backup e restauração**
- Validar se o escopo do backup/restauração é o projeto, não um schema isolado.
- Testes de recuperação acontecem fora de produção e não podem sobrescrever os três ambientes por engano.

---

## 7. Plano de revisão e gates adicionais

Adicionar estes gates ao checklist geral:

1. **CMS:** protótipo e modelo de dados do editor aprovados, seções tipadas e revisão/publicação testadas.
2. **Tema:** tokens Light/Dark aprovados, editor validado por contraste e API de tema pronta.
3. **API:** OpenAPI, autenticação, papéis, erros, paginação, idempotência e SDK definidos antes da implementação mobile.
4. **Mobile:** mapa de telas e matriz de paridade Cliente/Admin aprovados; build profiles e ambientes definidos.
5. **Schema isolation:** PoC prova que o backend de cada ambiente não pode alcançar os outros schemas com a credencial operacional.
6. **Storage/Auth:** cenários positivos e negativos documentados; contas e arquivos sintéticos.
7. **Publicação:** revisão do CMS e tema, cache, rollback de conteúdo e auditoria aprovados.

Nenhum gate implica autorização para DDL, criação de buckets, alteração de Auth ou mudança remota no Supabase. Qualquer escrita permanece sujeita a autorização específica.

---

## 8. Fontes técnicas de referência

- Supabase — Custom Schemas: https://supabase.com/docs/guides/api/using-custom-schemas
- Supabase — Securing your API: https://supabase.com/docs/guides/api/securing-your-api
- shadcn/ui — Theming: https://ui.shadcn.com/docs/theming
- React Native — Get Started: https://reactnative.dev/docs/environment-setup
- Expo Router — Introduction: https://docs.expo.dev/router/introduction/
- OpenAPI Specification: https://spec.openapis.org/oas/latest.html

**Estado final:** a arquitetura proposta preserva o monólito modular e o projeto Supabase único decidido pelo responsável, mas acrescenta contratos claros para CMS, temas, API e apps. A implementação continua pendente de aprovação, planejamento de dados, PoCs e critérios de segurança.


---

## 9. Achados adicionais do repositório GitHub

Na inspeção do repositório:
- A raiz contém README e documentação; não foram encontrados arquivos da aplicação, manifesto de dependências, diretórios de código ou workflows de CI.
- A única branch identificada foi `main`, com proteção desativada.
- O README anterior referenciava incorretamente o projeto Supabase antigo do CRM. Essa informação foi substituída pela topologia aprovada do projeto `app-teste-production`.

### Ações necessárias antes do desenvolvimento

1. Criar a estrutura inicial do monorepo e registrar a stack e versões em ADR.
2. Proteger `main`; criar branches de integração e regras de PR conforme governança aprovada.
3. Configurar CI com lint, typecheck, testes, verificações de dependências e análise de migrations.
4. Definir raiz de build da Vercel para `apps/web` quando o monorepo for criado; confirmar que Preview e Production usam APIs/credenciais próprias e schema fixo.
5. Configurar o pipeline Expo/EAS separadamente para apps móveis, com perfis por ambiente.
6. Não considerar o projeto pronto para desenvolvimento funcional antes de concluir a PoC de schema, API e autenticação.

A revisão não alterou branch protection, configurações Vercel, workflows, schemas, credenciais ou recursos Supabase. As ações acima são pendências, não mudanças já realizadas.


---

## 10. Separação entre requisitos confirmados e decisões técnicas propostas

### Requisitos de produto confirmados nesta revisão
- A home pode ser personalizada no Admin por editor visual, com seções e conteúdos reordenáveis.
- Existem diferentes tipos de seção, incluindo vitrines de produtos, banners, topo e navegação/menu.
- O conteúdo publicado deve ser responsivo em desktop, tablet e celular.
- O administrador pode configurar as cores semânticas da interface para Light e Dark.
- O usuário pode alternar entre Light, Dark e preferência do sistema.
- Haverá aplicativo móvel para clientes e aplicativo móvel para administração/equipe.
- O App Admin deve permitir realizar todas as ações administrativas aprovadas, não apenas consultar dados.
- Cliente deve poder navegar por produtos e acompanhar pedidos e ordens de serviço no aplicativo.

### Decisões de implementação que são recomendações e precisam de validação técnica
- Dois aplicativos/builds Expo separados em monorepo.
- Expo Router como navegação.
- OpenAPI como contrato e geração de SDK.
- CMS com seções tipadas, revisões imutáveis e publicação explícita.
- Tokens JSON compartilhados entre CSS variables Web e estilos React Native.
- API própria como única entrada de dados de negócio, sem CRUD direto do mobile/navegador nas tabelas Supabase.
- Credenciais de banco restritas por schema e prova de isolamento no projeto Supabase compartilhado.

As funcionalidades acima são parte do escopo de produto solicitado. As escolhas técnicas são a recomendação desta auditoria; devem ser confirmadas e comprovadas nas PoCs antes de produção.


## Marketing e analytics first-party
O módulo de Marketing e analytics é detalhado em docs/25. A API deve expor recursos versionados para campanhas, links/QR, afiliados, relatórios agregados e execução administrativa de consolidação. Endpoints de ingestão de eventos são públicos apenas no sentido de acessíveis ao cliente; exigem validação, rate limit, deduplicação e regras de privacidade. A API não expõe consulta irrestrita de eventos brutos. Execução e expurgo exigem permissões elevadas e auditoria.
