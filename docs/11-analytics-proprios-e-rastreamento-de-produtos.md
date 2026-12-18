# 11 — Analytics próprios e rastreamento de produtos

## Objetivo
Cada produto na listagem administrativa terá duas ações: **Editar produto** e **Ver dashboard**. O dashboard reunirá compras/aquisição, vendas e comportamento de navegação e carrinho.

O rastreamento será first-party: eventos e agregações serão armazenados e processados no banco de dados próprio da plataforma (PostgreSQL/Supabase), sem depender de analytics externo como fonte principal.

## Indicadores do dashboard
**Compras:** quantidade pedida, recebida e pendente; pedidos e fornecedores; último custo negociado/documentado; custo efetivo conforme política contábil; custo médio e evolução; prazo até primeiro recebimento e recebimento integral; atrasos e entregas no prazo.

**Vendas:** quantidade vendida; receita, descontos, cancelamentos e devoluções; preço médio; margem bruta estimada com metodologia explícita; vendas por período, unidade e canal.

**Comportamento:** visualizações; visitantes únicos estimados e sessões; adições ao carrinho e unidades adicionadas; remoções explícitas e unidades removidas; carrinhos abandonados segundo regra temporal; inícios de checkout e compras concluídas; separação entre visitantes autenticados e anônimos pseudônimos.

O dashboard deve filtrar por período, produto/variante e unidade, comparar períodos quando houver dados suficientes e informar a definição, unidade, origem e período de cada indicador.

## Distinguir ações do carrinho
Remover explicitamente um item, abandonar um carrinho por inatividade e cancelar um pedido após a compra são eventos diferentes. A métrica "cliente cancelou o item do carrinho" será registrada como remoção explícita quando a pessoa acionar remover ou reduzir quantidade. Abandono será uma métrica derivada por regra temporal configurada e identificada como estimativa. Cancelamento de pedido fica nos dados transacionais.

## Eventos first-party
Nomes canônicos:
- product_viewed
- product_added_to_cart
- product_quantity_changed
- product_removed_from_cart
- cart_abandoned (derivado por regra, não clique explícito)
- checkout_started
- checkout_cancelled
- purchase_completed
- order_item_cancelled
- order_item_returned

Cada evento terá, conforme aplicável, event_id/chave de idempotência, tipo, timestamp do servidor, product_id/variant_id, session_id, visitor_id pseudônimo, customer_id/user_id apenas quando autenticado, quantidade e contexto mínimo do carrinho. Origem/campanha e categoria de dispositivo só serão coletadas se necessárias e permitidas.

O servidor validará existência do produto, formato e tamanho do payload, limitará frequência, deduplicará eventos e rejeitará dados malformados. Compra, pagamento, cancelamento de pedido e estoque devem derivar de operações confirmadas no servidor, nunca apenas de eventos enviados pelo navegador.

## Visitantes autenticados e anônimos
- Autenticados: associar eventos à conta interna após validar a sessão no servidor.
- Anônimos: usar identificador aleatório first-party, pseudônimo e limitado à finalidade analítica; não usar fingerprinting invasivo.
- Após login, associar eventos anônimos recentes à conta somente conforme política de privacidade, base legal e consentimentos aplicáveis.
- Não exibir identidade nominal de visitantes anônimos; contar visitantes únicos e contas autenticadas separadamente.
- Distinguir eventos, sessões, visitantes, contas e unidades de produto.

## Modelo e armazenamento
Conceitos: AnalyticsEvent (evento bruto), AnalyticsSession (sessão/visitante pseudônimo), ProductAnalyticsDaily (agregados diários), ProductAnalyticsAttribution (atribuição entre eventos e itens de pedido) e referência a preferências/consentimento quando aplicável.

A ingestão será feita por endpoints próprios e uma porta interna ProductAnalyticsEventRecorder, persistindo no PostgreSQL. O dashboard consultará agregados para evitar varreduras caras nos eventos brutos. Vendas e pagamentos serão conciliados com pedidos e transações oficiais. Analytics não substitui os registros transacionais de estoque, pedidos e pagamentos.

## Privacidade, segurança e LGPD
- Coletar apenas o necessário para finalidades informadas.
- Definir base legal, transparência, consentimento quando exigido, retenção e atendimento aos direitos dos titulares com orientação jurídica/privacidade.
- Usar identificadores first-party pseudônimos; não coletar fingerprinting, senhas, conteúdo de formulários, dados de pagamento ou dados sensíveis para analytics.
- Evitar armazenar IP nos eventos analíticos. Dados necessários à segurança ficam separados, com acesso e retenção restritos.
- Aplicar controle de acesso no dashboard e políticas de banco.
- Separar analytics, auditoria e logs de segurança.
- Prever exclusão, anonimização ou restrição conforme política e obrigações legais.

## Qualidade das métricas
Documentar fórmula, janela temporal, fuso horário, filtros e origem. Para prazos, mostrar média, mediana e número de observações. Deduplicar por event_id. Mostrar abandono como estimativa. Períodos sem dados devem aparecer como "sem dados", não como zero. Compras só serão atribuídas a visualizações conforme modelo e janela de atribuição explicitamente definidos.

## Fora do escopo inicial
Fingerprinting, rastreamento cross-site, venda/compartilhamento de comportamento com terceiros, identificação nominal de visitantes anônimos e modelos preditivos não aprovados.


---

## Expansão: Marketing, atribuição e consolidação

O analytics de produto integra-se ao módulo administrativo Marketing, que também administra campanhas, links curtos, QR Codes, códigos de panfletagem, afiliados, atribuição e relatórios. A especificação normativa está em `docs/25-marketing-campanhas-afiliados-analytics-e-consolidacao.md`.

O rastreamento deve distinguir visitante anônimo pseudônimo, usuário autenticado, sessão, evento e pedido. A identidade autenticada vem da sessão validada pelo backend; nunca aceitar user_id informado pelo navegador/app. Após login, a associação da sessão anônima recente é limitada e depende de finalidade/base legal e política de privacidade. Logout encerra a associação.

A ingestão deve priorizar eventos relevantes em lotes, com deduplicação, rate limit, schema allowlisted e idempotência. Não registrar mousemove, cada scroll/tecla, renders ou estados cosméticos. Compras e eventos financeiros são registrados pelo backend a partir de transações confirmadas.

Criar agregados diários e mensais para produto, categoria, campanha e canal. Dashboards devem consultar agregados e fontes transacionais, não varrer eventos brutos. Eventos brutos terão retenção curta configurável; a proposta inicial de até 90 dias precisa de validação de privacidade/jurídica. Agregados só podem ser retidos como históricos prolongados quando efetivamente não identificáveis.

A consolidação manual terá simulação, execução idempotente, lock, lotes, reconciliação e auditoria. O expurgo é uma ação separada e só pode ocorrer após verificar agregados. Falha ou divergência bloqueia exclusão. Nunca apagar pedidos, pagamentos, estoque, documentos fiscais, auditoria obrigatória ou evidências financeiras/contratuais de afiliados pela rotina de analytics.
