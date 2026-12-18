# 02 — Arquitetura e organização técnica

## Stack
- Next.js com React e TypeScript para aplicação web e camada de servidor.
- shadcn/ui para componentes, com Tailwind CSS.
- Supabase com PostgreSQL e Supabase Auth.
- Vercel para hospedagem e deploy.
- GitHub para versionamento.

shadcn/ui é uma coleção de componentes incorporados e customizados no projeto; não substitui Next.js nem é framework de backend.

## Estilo arquitetural
Começar como monólito modular, organizado por domínios. Não iniciar com microserviços. Aplicar DDD, Clean Architecture/arquitetura hexagonal quando útil, SOLID, inversão de dependência, Repository e Adapter/Ports.

A arquitetura deve ser pragmática: evitar abstrações sem necessidade, mas impedir dependências irreversíveis entre domínio, banco e interface.

## Direção das dependências
O domínio não importa Next.js, Supabase SDK, SDK de gateway ou bibliotecas visuais. A apresentação recebe a interação; a aplicação executa casos de uso; o domínio valida regras; portas/interfaces definem persistência e integrações; adaptadores implementam essas portas.

## Estrutura sugerida
src/
  app/                         rotas e composição Next.js
  modules/
    catalog/
      domain/
      application/
      infrastructure/
      presentation/
    inventory/
    customers/
    vehicles/
    suppliers/
    services/
    scheduling/
    work-orders/
    orders/
    payments/
    content/
    identity/
  shared/
    domain/
    application/
    infrastructure/
  config/
  components/ui/

A estrutura concreta será ajustada ao App Router. Não colocar regras de negócio em componentes React ou handlers de rota.

## Repository
Exemplo conceitual:

    export interface ProductRepository {
      findById(id: string): Promise<Product | null>;
      findAll(filter?: ProductFilter): Promise<Product[]>;
      save(product: Product): Promise<void>;
    }

Um adaptador SupabaseProductRepository implementa a interface. Casos de uso dependem da interface, não da implementação Supabase. Trocar o banco exige outro adaptador e tratar migração, consultas, transações e diferenças de persistência; não é automático nem sem custo.

O mesmo princípio vale para pagamentos, notificações, frete, mídia e outras APIs.

## Módulos
Catálogo e especificações; clientes e identidade; veículos; estoque; fornecedores e cotações; serviços e agendamento; ordens de serviço e diagnóstico; pedidos e checkout; pagamentos e reembolsos; conteúdo da home; auditoria e notificações.

## Arquitetura da interface administrativa e design system
O painel administrativo seguirá organização modular tanto no código quanto na navegação. Cada área de negócio terá módulo próprio (clientes, fornecedores, catálogo, estoque, agenda, ordens de serviço, pedidos etc.). Configurações gerais da plataforma e configurações da loja virtual serão módulos distintos. A configuração da loja concentrará edição da home, seções, banners, campanhas e aparência.

A interface utilizará shadcn/ui e Tailwind CSS como base, com primitives compartilhadas em src/components/ui/ e padrões compostos reutilizáveis em camada compartilhada. Componentes específicos de domínio permanecem dentro do módulo correspondente. Customizar componentes shadcn/ui quando houver necessidade real de usabilidade, acessibilidade ou identidade visual. Evitar duplicação e abstrações genéricas prematuras.

A experiência deve priorizar hierarquia visual clara, navegação previsível, feedback de ações, estados de carregamento/vazio/erro, formulários consistentes, acessibilidade e responsividade. O visual deve ser moderno e expressivo sem sacrificar legibilidade. Reutilização não significa forçar um componente único para casos distintos: compartilhar padrões estáveis e manter variações explícitas.

A separação dos módulos não exige microfrontends nem microserviços; será implementada dentro do monólito modular. Ver docs/07-ux-ui-painel-administrativo.md.

## Qualidade
Testes unitários de domínio, testes de aplicação, integração de repositórios/adaptadores e testes ponta a ponta. Lint, typecheck e testes em CI. Fixar versões e versionar lockfile.

## Regras
- Não acoplar domínio ao formato das tabelas.
- Não acessar Supabase diretamente em componentes de apresentação.
- Validar entradas no servidor.
- Usar operações atômicas quando pedido, pagamento e estoque precisarem permanecer consistentes.
- Projetar idempotência para webhooks e operações repetíveis.
- Não criar microserviços sem motivação comprovada.


## Domínios de comércio, frete e pagamento
Separar responsabilidades em módulos: `pricing` (preço vigente, promoções e composição de valores); `shipping` (cotação, regras, seleção e rastreio de entrega); `carriers` (cadastro e configuração das transportadoras e serviços); `checkout` (orquestração da compra e cálculo do total); e `payments` (meios, tentativas, parcelamento oferecido pelo provedor, confirmação e estorno). Cada integração externa será acessada por uma porta/interface e implementada por adapter. Exemplos: `ShippingRateProvider`/`ShippingProvider`, `CarrierServiceAdapter` e `PaymentGateway`. Os casos de uso não dependerão de SDKs específicos.

O módulo de transportadoras manterá cadastro administrativo de parceiros, serviços habilitados, identificadores externos, modalidades, regiões atendidas, regras de despacho, credenciais protegidas e status de integração. Credenciais nunca serão exibidas novamente em texto puro nem armazenadas no frontend. A disponibilidade do cadastro não implica integração automática: cada transportadora exige adapter/API ou operação manual suportada.

O cálculo de frete receberá CEP de origem/destino, dimensões e peso do pacote, valor declarado e demais dados exigidos pelo provedor. Deve retornar opções, custo, prazo estimado, validade da cotação e identificação do serviço. O sistema não deve inventar prazo/preço quando a cotação estiver indisponível. Recalcular ou validar a cotação no servidor no fechamento do pedido; registrar a cotação escolhida no pedido para preservar o histórico.

O domínio de parcelamento deve distinguir condições apresentadas pelo gateway/emissor, quantidade de parcelas, valor por parcela, juros e custo efetivo. Não prometer parcelamento sem confirmação das regras do provedor e da configuração comercial. Preço, descontos, frete e total final são calculados e validados no servidor.


## Cadastro central da loja e origem logística
O cadastro principal da loja no CRM será a fonte de verdade para os dados institucionais e operacionais da empresa. Esse cadastro deverá suportar uma ou mais unidades, distinguindo matriz e filiais. Cada unidade terá endereço completo, CEP, contatos, situação ativa/inativa e dados operacionais de expedição. O módulo de logística consultará essa estrutura por meio de uma porta de aplicação, sem manter endereço de origem fixo em código ou duplicar cadastro de loja.

Na cotação, o caso de uso receberá a unidade de expedição selecionada para o pedido e obterá dela o endereço de origem. A seleção poderá ser automática por regra operacional ou explícita pela equipe; a política de escolha da unidade ainda será configurada. O endereço efetivamente usado será registrado como snapshot no pedido/cotação para preservar histórico mesmo que o cadastro da unidade mude.


## Seleção da origem logística por item e otimização do frete
O estoque será independente por unidade (matriz/filial). Para cada item do carrinho, o sistema deverá identificar as unidades que possuem quantidade disponível e reservável. Quando o mesmo SKU puder ser expedido por mais de uma unidade, o motor de fulfillment/frete deverá comparar as alternativas válidas e priorizar a opção mais vantajosa ao cliente, considerando custo total de entrega e prazo estimado, além de restrições operacionais e comerciais.

A seleção pode resultar em uma única unidade expedidora para todo o pedido ou em múltiplas remessas quando isso for permitido e realmente vantajoso. A possibilidade de dividir o pedido deve considerar custo combinado, prazo por pacote, estoque, disponibilidade das transportadoras e complexidade operacional. Não prometer que dividir sempre reduz o frete. A política de otimização deverá ser configurável e explicável; o checkout mostrará o custo e o prazo finais antes da confirmação.


## Checkout único com pedidos internos por unidade
A compra do cliente será representada por um checkout/pedido principal (pedido-pai), que agrega todos os itens e centraliza a experiência de pagamento. Após a definição do plano de atendimento, o sistema criará pedidos operacionais filhos, um por unidade expedidora responsável pelos itens. Cada pedido-filho terá seus próprios itens/alocações, reserva de estoque, expedição, status operacional e dados fiscais do estabelecimento emissor.

O pagamento será iniciado uma única vez no checkout para o total consolidado. O domínio de pagamentos manterá a transação central e suas alocações financeiras aos pedidos-filhos, permitindo conciliação, baixa de recebíveis e eventual cancelamento/reembolso parcial por unidade/item, conforme suporte do gateway. Não criar cobranças duplicadas para cada pedido-filho. A confirmação do pagamento deve atualizar o pedido-pai e propagar estados coerentes aos filhos de forma idempotente.

A emissão fiscal será vinculada ao estabelecimento expedidor/pedido-filho conforme configuração fiscal validada. A estrutura técnica deve suportar documentos fiscais separados por unidade; a obrigatoriedade e os dados do emitente dependem do enquadramento, inscrição e orientação contábil/fiscal aplicáveis. Ver docs/09-checkout-unico-e-pedidos-por-unidade.md.

## Política inicial de seleção automática da unidade

Na primeira versão, a unidade expedidora será selecionada automaticamente pelo motor de fulfillment; o cliente não escolherá matriz ou filial. A experiência será de compra com um único lojista (a empresa), com checkout e pagamento únicos. As unidades são tratadas internamente como locais de estoque, atendimento e expedição, e não como vendedores distintos na interface.

A seleção automática considera estoque reservável, cobertura e restrições logísticas, custo total de entrega e prazo estimado. A política inicial prioriza o menor custo total e usa prazo como critério secundário/desempate. O checkout deve apresentar o resultado consolidado e informar eventuais múltiplas remessas. A escolha manual pelo cliente fica como possibilidade futura, fora do escopo inicial.

A experiência comercial unificada não dispensa a identificação correta do estabelecimento responsável nem a validação das regras fiscais aplicáveis a matriz e filiais.

## Adapter inicial de integração com Bling

Bling será a primeira integração prevista para envio/sincronização de pedidos e retorno das informações de documentos fiscais emitidos. Implementar adapter de infraestrutura (por exemplo, `BlingAdapter`) por trás de portas independentes, como `OrderErpProvider` e `FiscalProvider`. O domínio e os casos de uso não importarão SDKs, modelos nem detalhes HTTP do Bling.

O adapter fará mapeamento de dados, autenticação segura, envio, consulta/recepção de resultados, normalização, correlação de IDs e registro de status. Separar status de envio do pedido e status de emissão fiscal; só considerar nota emitida após confirmação verificável. Projetar idempotência, retentativas controladas e reconciliação. Validar documentação vigente, permissões, limites e o fluxo suportado para matriz/filiais antes de implementar; não presumir que a API realiza automaticamente a divisão fiscal por estabelecimento.

## Módulo de compras de mercadorias

Adicionar o módulo `purchasing` ao monólito modular, responsável por pedidos de compra a fornecedores, acompanhamento de entrega, recebimentos parciais/totais, conciliação de notas fiscais de entrada e histórico de custos. Ele coordena estoque e cadastro de fornecedores por interfaces, sem assumir a responsabilidade interna desses módulos.

O pedido de compra pertence à unidade compradora. O recebimento físico gera movimentos de estoque na unidade correspondente somente para quantidades conferidas/aceitas, com idempotência e auditoria. O documento fiscal de entrada é registrado e conciliado separadamente; a regra para entrada física antes da nota será configurada após validação contábil/operacional.

O dashboard agrega dados de compras e vendas por produto, fornecedor e unidade, preservando datas e custos históricos. Métricas de prazo devem distinguir primeiro recebimento e recebimento integral, apresentar média/mediana e separar pedidos concluídos dos ainda abertos.

A integração Bling definida anteriormente para pedidos de venda e documentos fiscais de saída não deve ser presumida como integração de compras/notas de entrada. O módulo funciona inicialmente dentro do CRM; uma integração futura dependerá de validação específica da API e da conta.

## Regra do módulo de compras — operação manual e entrada condicionada

O módulo purchasing é um controle interno manual: registra pedidos de compra, datas e previsões informadas pela equipe, sem integração para envio automático ao fornecedor nem aprovação automatizada. O caso de uso de entrada de mercadoria deve exigir pedido de compra correspondente e documento fiscal de compra vinculado/conferido. Bloquear entrada avulsa pelo módulo purchasing e limitar movimentos às quantidades conciliadas e aceitas. Suportar atendimento parcial, múltiplas notas vinculadas ao mesmo pedido quando aplicável e resolução auditável de divergências. Outros movimentos de estoque continuam em casos de uso próprios.

## Analytics first-party e dashboard de produto

Adicionar capacidade de analytics first-party ao monólito, com ingestão de eventos pela própria aplicação e persistência no PostgreSQL/Supabase. O domínio analítico não será acoplado a fornecedor externo. Uma porta como ProductAnalyticsEventRecorder recebe eventos validados; repositórios consultam eventos e agregados para compor o dashboard de produto. Preferir agregações periódicas/diárias para consultas eficientes, sem substituir as fontes transacionais oficiais de vendas, pagamentos e estoque.

Na listagem de produtos, a interface oferecerá as ações de edição e abertura do dashboard daquele produto. O dashboard consolida compras/aquisição, vendas e eventos de comportamento (visualização, adição, alteração de quantidade, remoção, abandono estimado, checkout e compra), com segmentação permitida entre usuário autenticado e visitante anônimo pseudônimo. O servidor valida e persiste eventos; conversões financeiras derivam de eventos transacionais confirmados.

Não usar fingerprinting invasivo nem enviar dados sensíveis para analytics. Aplicar retenção, minimização, autorização, consentimento/base legal quando aplicável e direitos dos titulares. Definições em docs/11-analytics-proprios-e-rastreamento-de-produtos.

## Identidade de clientes e login social
No MVP, o módulo de clientes oferecerá cadastro manual diretamente na plataforma. Google e Facebook ficam como integrações futuras por adapters independentes. Endereços são registros associados ao cliente e pedidos guardam snapshot do endereço utilizado.

CPF terá validação sintática separada de validação de titularidade/nome civil. Definir porta CpfIdentityVerificationProvider e integrar somente fontes autorizadas. Não presumir que Google/Facebook fornecem CPF ou endereço. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

## Validação local do nome completo e blacklist
A validação de nome será regra do domínio de clientes: obrigatório, mínimo de duas palavras e normalização de espaços, caixa e acentos para comparação. Uma porta/repositório de blacklist administrável fornecerá entradas proibidas ativas; a comparação inicial será do nome completo normalizado, evitando bloquear nomes legítimos por coincidência de uma palavra isolada. O painel permitirá manutenção autorizada e auditada da lista. CPF terá validação local de formato/dígitos, sem adapter de consulta oficial de titularidade. Essa validação não comprova identidade civil.
## Cadastro manual no MVP e plugins de identidade
O MVP implementará cadastro manual de clientes na própria plataforma. Google e Facebook serão integrações futuras, não expostas nem habilitadas no MVP. Na configuração geral do módulo customers haverá configurações independentes de plugins/provedores (Google e Facebook), ambos iniciando em estado disabled. A camada de aplicação consultará configuração server-side para decidir quais provedores podem iniciar autenticação; provedor desabilitado não pode aparecer na interface pública nem aceitar callbacks/iniciar novos fluxos.

Manter portas/adapters desacoplados para permitir implementação posterior sem acoplar o domínio aos SDKs. A ativação exigirá administrador autorizado, credenciais e callbacks configurados no servidor e teste de conexão. Segredos nunca ficam no frontend. Desabilitar bloqueia novos fluxos imediatamente; política para sessões sociais já existentes deverá ser aplicada de forma explícita.


## Catálogo configurável, atributos dinâmicos e mídia
O módulo catalog suportará tipos explícitos de item (peça, produto físico e serviço), categorias e atributos tipados configuráveis por categoria. O formulário administrativo poderá ser renderizado a partir das definições de atributos, mas validação e autorização permanecem no servidor. Campos estruturais como fornecedor, SKU, origem e número de série manterão semântica própria; serialização será por unidade física quando aplicável. Mídias e documentos usarão porta MediaStorage e adapters, com validação de arquivos e controle de acesso. Regras operacionais de serviços permanecem no módulo services. Ver docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Rastreabilidade de unidades físicas por número de série
O domínio de estoque deverá suportar entidades de unidade serializada, ligadas ao produto/variante e à unidade de estoque, sem confundir o número de série da unidade com atributos do SKU. O recebimento registra cada unidade serializada; os casos de uso de venda, transferência e consumo em ordem de serviço selecionam e movimentam a unidade exata e preservam histórico e destino. A obrigatoriedade é configurada por categoria (inicialmente baterias completas e motores quando aplicável), não global. Persistência e integridade serão implementadas por portas/adapters e validadas no servidor. Ver docs/04-dominio-dados-integracoes.md e docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Módulo de estoque e razão de movimentações
O módulo inventory manterá saldos por unidade/produto/variante e um razão imutável de movimentos; saldo consultável poderá ser projeção reconciliável com os movimentos confirmados. Reservas, liberações, baixas e transferências devem ser atômicas, idempotentes e validadas no servidor. Compras, pedidos e OS integram-se por casos de uso/portas, sem acoplar domínio a provedores. O modelo suporta unidades serializadas e, opcionalmente, lotes por categoria. Ver docs/15-gestao-de-estoque-movimentacoes-e-rastreabilidade.md.


## Bootstrap de primeiro acesso e seeds versionados
O módulo de configuração da plataforma terá um caso de uso de bootstrap executado apenas quando o estado persistente estiver pending. Ele configura a loja/unidade principal, cria o primeiro usuário proprietário pelo adapter Supabase Auth, aplica seeds versionados de categorias e produtos de demonstração e grava o estado completed. Execução concorrente deve ser serializada e idempotente. Depois da conclusão, a rota pública é bloqueada; reabertura só ocorre por comando administrativo autorizado, com escopo e auditoria. Não executar DDL antes de inspecionar o CRM e obter aprovação. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


## API de aplicação como contrato único
A aplicação terá uma API HTTP versionada (base proposta: `/api/v1`) como limite entre interfaces e casos de uso. Route Handlers do Next.js podem ser adaptadores HTTP, mas não devem conter regras de negócio. Web pública, painel administrativo e apps React Native consumirão os mesmos casos de uso e DTOs. A especificação OpenAPI será versionada, validada em CI e usada para gerar o SDK TypeScript compartilhado. Nenhum app mobile ou componente de navegador fará CRUD direto nas tabelas de negócio por meio da Data API do Supabase.

O cliente não escolhe o schema. Cada deployment de backend tem destino fixo e allowlisted: DEV → `app_dev`, STAGING → `app_staging`, PROD → `public`. A seleção é exclusivamente server-side; schema enviado em query/body/header é rejeitado. A PoC precisa provar que credenciais operacionais de DEV/STAGING não conseguem ler ou escrever nos outros schemas. Ver docs/21 e docs/23.

## Canais móveis e organização do repositório
Quando a implementação começar, adotar monorepo com `apps/web`, `apps/mobile-customer`, `apps/mobile-admin` e pacotes compartilhados para OpenAPI/SDK, DTOs e design tokens. React Native não reutiliza componentes DOM; compartilha contratos e tokens, não telas Web. O domínio e seus casos de uso permanecem no backend do monólito modular. O aplicativo Cliente e o aplicativo Equipe/Admin terão navegação e distribuição próprias, mas o mesmo backend, autenticação e política de autorização.

## Conteúdo dinâmico e design tokens
A home será renderizada a partir de revisões publicadas de páginas e seções tipadas. Cada tipo de seção terá configuração validada/versionada e renderer responsivo Web e Mobile. O tema visual da loja será armazenado como tokens semânticos Light/Dark allowlisted e validado; Web os converte em CSS variables e React Native em estilos nativos. Não aceitar CSS, JavaScript ou HTML arbitrário vindo do banco.


## Marketing e analytics first-party
O monólito modular terá domínios `marketing` e `analytics`. Marketing gerencia campanhas, tracking links, QR/códigos offline, afiliados e regras de atribuição comercial. Analytics recebe eventos allowlisted em lote, deduplica, mantém sessões pseudônimas, associa sessões elegíveis após autenticação e produz agregados diários/mensais. A API fornece dashboards sobre agregados; não expõe tabelas brutas irrestritamente.

Eventos de navegador/app não são fonte da verdade financeira. Compra, pagamento, cancelamento e devolução derivam dos módulos transacionais. A rotina de consolidação tem execução idempotente, lock, checkpoint, reconciliação e auditoria. Expurgo de eventos brutos é etapa separada, condicionada à verificação do agregado e à política de retenção. Ver docs/25.
