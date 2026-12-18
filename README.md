# Plataforma de loja virtual e assistência técnica de mobilidade elétrica

Repositório do projeto app-teste. O nome será mantido.

A plataforma reunirá loja virtual de peças e acessórios, catálogo de serviços, agendamento, área do cliente e painel administrativo para gestão de produtos, estoque, fornecedores, oficina e conteúdo da home.

## Documentação
- docs/01-visao-produto.md
- docs/02-arquitetura.md
- docs/03-seguranca.md
- docs/04-dominio-dados-integracoes.md
- docs/05-loja-e-agendamento.md
- docs/06-decisoes-roadmap.md
- docs/07-ux-ui-painel-administrativo.md
- docs/08-produto-checkout-frete-e-transportadoras.md
- docs/09-checkout-unico-e-pedidos-por-unidade.md
- docs/10-compras-de-mercadorias-e-desempenho.md
- docs/11-analytics-proprios-e-rastreamento-de-produtos.md
- docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md
- docs/13-jornada-navegacao-loja-checkout.md

## Stack proposta
- Next.js, React e TypeScript
- shadcn/ui e Tailwind CSS
- Supabase, PostgreSQL e Supabase Auth
- Vercel para hospedagem
- GitHub para versionamento

## Estado e cautelas
O projeto Supabase escolhido é CRM Platform Development, ref dggscdehvumxtaggxmci, região sa-east-1. Status verificado em 17/12/2026: ACTIVE_HEALTHY. Antes de qualquer alteração, inspecionar tabelas e políticas existentes para preservar o CRM. Inspecionar tabelas e políticas existentes para preservar o CRM antes de criar estruturas da loja.

O projeto Vercel app-teste foi vinculado ao repositório, mas o primeiro deploy falhou porque o repositório estava vazio. A inclusão de código-fonte e configuração ainda é necessária.

## Princípios
1. Monólito modular, sem microserviços prematuros.
2. DDD e Clean Architecture de forma pragmática.
3. Domínio independente de Next.js, Supabase e provedores externos.
4. Segurança, privacidade, autorização e auditoria desde o início.
5. Compatibilidade técnica de peças sempre validada.
6. Não armazenar dados completos de cartão.
7. Nunca versionar chaves secretas ou service-role.


## Regra comercial e seleção de unidade
O cliente compra da empresa em um único checkout e pagamento. Na primeira versão, a escolha automática da unidade de estoque/expedição prioriza o menor custo total de entrega, considerando também prazo e restrições. A escolha manual pelo cliente poderá ser avaliada futuramente. Ver docs/09-checkout-unico-e-pedidos-por-unidade.md.

## Integração inicial de pedidos e documentos fiscais
A primeira integração prevista para envio/sincronização de pedidos e retorno das informações de documentos fiscais será com o Bling, por adapter desacoplado. A confirmação da emissão dependerá de retorno verificável do provedor; detalhes de API e fluxo por estabelecimento serão validados antes da implementação. Consulte docs/04-dominio-dados-integracoes.md e docs/09-checkout-unico-e-pedidos-por-unidade.md.

## Controle manual de compras e entrada de mercadorias
Pedidos de compra são registros internos manuais, sem envio automático ao fornecedor. No fluxo de compras, nota fiscal de compra e entrada de estoque exigem pedido correspondente vinculado e conferido; não há entrada avulsa por esse módulo. Ver docs/10-compras-de-mercadorias-e-desempenho.md.


## Analytics próprio por produto
A listagem de produtos terá ações de edição e dashboard. O dashboard reúne compras, vendas e comportamento na loja virtual; eventos serão registrados no banco próprio, com distinção entre visitantes autenticados e anônimos pseudônimos e cuidados de privacidade. Ver docs/11-analytics-proprios-e-rastreamento-de-produtos.md.


## Cadastro e identidade dos clientes
Cadastro manual no MVP, validação local do CPF, nome completo obrigatório com pelo menos duas palavras e blacklist administrativa de nomes proibidos, além de endereços residencial e de entrega. Google/Facebook ficam como plugins futuros, desabilitados por padrão. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

## Escopo de cadastro no MVP
O MVP terá cadastro manual de clientes na própria plataforma. Google e Facebook serão plugins opcionais futuros, controlados nas configurações gerais do módulo de clientes e desabilitados por padrão. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

## Jornada de navegação e checkout
A loja terá navegação sem login, busca e carrinho persistentes, detalhes de produto com recomendações contextuais, painel lateral ao adicionar ao carrinho e checkout curto. Metas de UX: 6–7 ações para cliente recorrente com dados salvos e 7–8 para primeiro pedido, além do preenchimento dos dados. Compra como visitante aprovada para o MVP, sem conta ou senha obrigatória; criação de conta opcional após a compra. O momento de confirmação de e-mail segue pendente. Ver docs/13-jornada-navegacao-loja-checkout.md.


## Cadastro estruturado de produtos, peças e serviços
O cadastro administrativo começará por um wizard que distingue peça, produto físico e serviço, apresentando formulários próprios e atributos técnicos dinâmicos conforme a categoria (por exemplo, motores e baterias). Produtos e serviços poderão ter galeria de imagens, manuais/PDFs e vídeos, com controle de acesso e publicação. Ver docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Rastreabilidade por número de série
Unidades físicas de categorias relevantes terão controle individual por serial, inicialmente baterias completas e motores quando aplicável. O sistema identificará a unidade recebida e a unidade efetivamente vendida ou usada em ordem de serviço, mantendo histórico. Ver docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Gestão de estoque e rastreabilidade
O estoque será controlado por produto/variante e unidade, com razão de movimentos auditável, reservas atômicas para checkout, transferências com estado em trânsito, baixas por venda e ordem de serviço, inventários, ajustes, devoluções e quarentena. Recebimentos por compra exigem pedido interno e nota vinculada/conferida. Baterias e motores poderão ter rastreabilidade individual por número de série. Ver docs/15-gestao-de-estoque-movimentacoes-e-rastreabilidade.md.


## Categorias hierárquicas e atributos herdados
Categorias e subcategorias serão mantidas em uma única tabela auto-referenciada por `parent_category_id`, com múltiplos níveis, ordenação entre irmãs e proteção contra ciclos. Formulários herdam atributos dos ancestrais e podem acrescentar campos específicos em subcategorias. Ver docs/16-categorias-hierarquicas-e-atributos-herdados.md.


## Bootstrap inicial e reinicialização controlada
No primeiro acesso, um wizard coleta os dados da loja e cria o primeiro administrador proprietário via Supabase Auth; carrega categorias hierárquicas e produtos demonstrativos não publicados, sem preço ou estoque fictício. Concluído o bootstrap, a rota fica bloqueada e não roda novamente em deploys. Somente o proprietário poderá reabrir o assistente pelo painel, com reautenticação, MFA, backup e confirmação. A reinicialização preserva dados operacionais por padrão; limpeza total é separada e fora do MVP. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.

A reinicialização será configurável a cada execução: reabrir o bootstrap preservando dados ou reinicializar completamente. A opção completa exige backup integral armazenado fora do banco/projeto, verificação de integridade e possibilidade de restauração antes de apagar; ao concluir, o estado volta a pending e o endereço principal apresenta o wizard. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.

A reinicialização completa terá proteção reforçada contra ataques: exige solicitante e aprovador distintos, MFA resistente a phishing, reautenticação, janela de espera/cancelamento, backup imutável externo e execução isolada com credenciais segregadas. Falha em qualquer verificação bloqueia o apagamento. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


Quando existir somente uma conta administrativa, haverá um fluxo excepcional com código temporário enviado ao e-mail verificado do proprietário. Esse código será de uso único e não será uma senha; reautenticação, MFA, janela de espera, alertas e backup continuam obrigatórios. A aprovação por duas pessoas permanece preferencial. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


## Prioridade — rastreabilidade de releases e migrations

Cada deploy deverá ser rastreável ao commit Git, à versão do release e à última migration aplicada no schema do ambiente. O controle será registrado em `system_configuration` em cada schema (`app_dev`, `app_staging` e `public`), incluindo data/hora da atualização do código e do banco. Nenhum deploy de produção poderá avançar sem validar a compatibilidade e o estado das migrations. Esta é uma prioridade de fundação; ver `docs/18-versionamento-de-releases-e-migrations.md`.
