# 04 — Domínio, dados e integrações

## Entidades conceituais
O modelo é conceitual. Não criar tabelas antes de inspecionar o Supabase existente e decidir isolamento.

### Catálogo
Product, Category, ProductVariant, TechnicalSpecification, PartCompatibility e VehicleModel.

### Estoque
StockLocation, StockBalance, StockMovement e StockReservation. Movimentos incluem entrada, saída, reserva, liberação, ajuste e devolução. Manter trilha auditável; corrigir por movimento compensatório quando apropriado.

### Clientes e veículos
Customer, CustomerAddress, CustomerVehicle e ConsentRecord quando aplicável.

### Serviços e oficina
ServiceOffering, Appointment, WorkOrder, Diagnosis, WorkOrderPart e WorkOrderStatusHistory.

### Vendas e pagamentos
SalesOrder, SalesOrderItem, PaymentAttempt, PaymentRecord, Refund e ProviderWebhookEvent. Evitar guardar payload sensível desnecessário.

### Fornecedores e conteúdo
Supplier, SupplierProduct, SupplierQuote, PurchaseOrder, PageSection, Banner, MediaAsset, FeaturedProduct, FeaturedService e StoreSetting.

## Integridade
- Preço e disponibilidade validados no servidor.
- Total do pedido calculado no servidor.
- Estoque reservado/baixado por operação consistente, protegida contra concorrência.
- Webhook repetido não pode duplicar pagamento ou baixa.
- Um horário não pode ser reservado além da capacidade.
- Mudanças de estado mantêm histórico.
- Compatibilidade de peça precisa de confirmação e fonte.
- Exclusões respeitam histórico e integridade referencial.

## Ports e adapters
Interfaces previstas: ProductRepository, CustomerRepository, InventoryRepository, AppointmentRepository, OrderRepository, PaymentGateway, NotificationProvider e MediaStorage. Implementações Supabase/PostgreSQL, gateway, e-mail/WhatsApp/SMS e storage ficam na infraestrutura.

## Integrações
Pagamento online com Pix e cartão é requisito; provedor ainda não escolhido. Avaliar taxas, liquidação, checkout hospedado/tokenização, webhooks, estorno, conciliação, documentação e operação no Brasil.

Notificações por e-mail e futuramente WhatsApp/SMS. Storage para imagens de produtos e banners com políticas de acesso.

## Supabase escolhido
Projeto CRM Platform Development:
- Ref: dggscdehvumxtaggxmci
- Região: sa-east-1 (São Paulo)
- PostgreSQL 17, conforme consulta anterior.

A restauração foi solicitada e o projeto chegou a reportar COMING_UP. Confirmar estado ACTIVE_HEALTHY antes de operar. Antes de DDL: listar schemas/tabelas/policies, inspecionar objetos, preservar CRM e propor schema isolado ou prefixo dedicado. Não criar tabelas nem migrations antes dessa inspeção e aprovação.


## Comércio, checkout e logística
Entidades conceituais adicionais:
- `ShippingAddress` / endereço de entrega (pode reutilizar endereço do cliente com snapshot no pedido).
- `Package` / dados de embalagem, peso e dimensões.
- `Carrier` e `CarrierService` / transportadora e modalidades/serviços contratados.
- `ShippingQuote` / cotação, origem/destino, custo, prazo estimado, validade, provedor e serviço selecionado.
- `Shipment` / expedição, código de rastreio, eventos e status.
- `PriceRule`, `Promotion` e `InstallmentOption` / regras comerciais e condições de parcelamento, conforme a fonte efetiva.
- `CheckoutSession` / sessão de checkout e snapshot dos valores apresentados.

Portas previstas: `ShippingRateProvider` para cotação; `ShippingLabelProvider` para etiqueta quando suportado; `TrackingProvider` para rastreio; `CarrierRepository` para cadastro; `PricingPolicy` para composição de preços; e `PaymentGateway` para pagamento e consulta de condições de parcelamento. Um adapter por provedor/transportadora, sem importar SDK externo no domínio.

A cotação deve ser tratada como dado temporal: registrar valor, prazo informado, serviço, origem/destino e validade no momento da compra. O total final é calculado no servidor e deve incluir itens, descontos, frete e encargos aplicáveis. O cliente confirma o pedido somente após visualizar o resumo. Alterações posteriores precisam de política explícita e trilha de auditoria.

O cadastro de transportadoras no painel pode contemplar transportadora, serviços/modalidades, regiões, parâmetros operacionais e integração. Segredos de API ficam em armazenamento seguro no servidor, com acesso restrito e rotação; não em tabelas públicas nem no navegador. Se não houver API disponível, permitir fluxo manual claramente identificado, sem simular cotação automática.


## Empresa, matriz, filiais e origem de expedição
O cadastro principal da loja/empresa no CRM é a fonte oficial dos dados da operação. Deve contemplar a matriz e permitir cadastrar múltiplas filiais/unidades. Conceitos de domínio: `Store` ou `Company`, `StoreUnit` (matriz/filial), `StoreAddress` e `FulfillmentLocation` (unidade habilitada para expedir pedidos). Uma unidade poderá estar cadastrada sem necessariamente estar habilitada para expedição.

O cálculo de frete não usará CEP/endereço hardcoded nem endereço informado livremente no frontend como origem. O caso de uso identifica a unidade de expedição do pedido, consulta seu endereço ativo no cadastro central do CRM e envia os dados necessários ao `ShippingRateProvider`. Deve validar que a unidade está ativa e habilitada para expedição. Para auditoria, gravar no pedido e na cotação um snapshot do endereço de origem, CEP, unidade, transportadora/serviço, valor, prazo e validade informados naquele momento.

A integração deverá consumir o cadastro por uma interface (por exemplo, `StoreUnitRepository` ou `FulfillmentLocationProvider`), mantendo o módulo de frete desacoplado do formato interno do CRM. Não duplicar cadastro de matriz/filiais no módulo de transportadoras. Antes de criar ou alterar tabelas, inspecionar o CRM existente e preservar seus dados; avaliar reutilização das entidades atuais ou extensão isolada após aprovação.


## Estoque por unidade e seleção de fulfillment
O saldo de estoque será controlado por produto/variante e por unidade (matriz ou filial), e não apenas como um saldo global da empresa. A disponibilidade para venda deverá considerar saldo físico, reservas, itens comprometidos e regras de segurança. O sistema deverá identificar as unidades aptas a atender cada item do carrinho.

Conceitos adicionais: `FulfillmentPlan` (plano de atendimento do pedido), `FulfillmentAllocation` (alocação de item/quantidade a uma unidade), `ShipmentGroup` (grupo de itens expedidos juntos) e `InventoryReservation` vinculada à unidade. Uma mesma compra poderá gerar uma ou mais alocações/remessas, conforme política habilitada.

O caso de uso compara opções elegíveis: uma unidade com todos os itens, combinações de unidades e, quando suportado, serviços de entrega. O critério primário para “mais vantajoso ao cliente” será o menor custo total de entrega para a cesta; prazo estimado será critério secundário/desempate ou poderá compor uma política configurável. A política final deverá considerar também prazo máximo aceitável, disponibilidade real, cobertura, restrições do pacote, custo operacional e se a divisão cria frete adicional. O cliente deve ver o custo e o prazo totais e, quando houver múltiplos pacotes, a informação de que a compra será enviada separadamente.

A alocação e reserva de estoque por unidade devem ser atômicas/consistentes para evitar vender o mesmo saldo duas vezes. Revalidar disponibilidade e cotações no servidor no fechamento. Registrar no pedido o plano escolhido, unidades, itens/quantidades, snapshots dos endereços de origem, cotações, serviços, custos e prazos por remessa. Se o plano deixar de ser válido, recalcular e solicitar confirmação do cliente quando o total ou prazo mudar materialmente.


## Pedido principal, pedidos-filhos, pagamento único e documentos fiscais
Separar a visão comercial do cliente da execução por unidade:
- `CheckoutOrder` ou `ParentOrder`: registro principal da compra, com cliente, carrinho consolidado, endereço de entrega, valores totais, pagamento central, aceite e status agregado.
- `StoreOrder` ou `ChildOrder`: pedido operacional associado a uma única unidade/estabelecimento expedidor, contendo apenas os itens e quantidades alocados àquela unidade, reservas, separação, expedição, status e referência fiscal.
- `OrderItemAllocation`: vínculo entre item comercial e unidade, inclusive quando a quantidade de um mesmo SKU for dividida entre unidades.
- `PaymentTransaction`: uma transação de pagamento para o total do checkout, vinculada ao pedido principal.
- `PaymentAllocation`: rateio contábil interno do valor pago entre pedidos-filhos/itens, sem representar novas cobranças no gateway.
- `FiscalDocument`: documento fiscal relacionado ao pedido-filho e ao estabelecimento emissor, com chave, número, série, protocolo e status quando aplicável. Armazenar somente dados necessários e referências seguras ao XML/documento.

O cliente verá um checkout e fará uma única ação de pagamento pelo valor consolidado. Internamente, serão criados tantos pedidos-filhos quantas forem as unidades que efetivamente atenderem a compra. Cada filho terá seu próprio ciclo operacional e poderá ter expedição e documento fiscal separados. O pedido principal apresentará ao cliente o resumo unificado e o acompanhamento consolidado, com detalhamento por pacote/unidade quando necessário.

O pagamento não deve ser duplicado por pedido-filho. O gateway recebe uma única cobrança/intent para o total, se suportado pelo provedor escolhido. O sistema registra alocações internas por filho e trata eventos/webhooks uma única vez. Cancelamentos, devoluções e reembolsos parciais precisam referenciar o pedido-filho e os itens afetados, mantendo o vínculo com a transação principal; executar reembolso parcial depende da capacidade do gateway e da política comercial.

A emissão de nota fiscal deverá ser associada ao estabelecimento responsável pelos itens/pedido-filho. A aplicação suportará múltiplos documentos fiscais vinculados ao pedido principal. A regra fiscal concreta — inclusive se cada unidade deve emitir documento próprio, dados do emitente e tratamento de venda entre estabelecimentos — deverá ser validada com contador e provedor fiscal conforme CNPJ/inscrições e operação real antes de produção. Não assumir que toda filial é contribuinte/emitente independente sem essa validação.

## Integração fiscal e operacional com Bling (diretriz inicial)

A plataforma deverá utilizar o **Bling como sistema inicial de apoio à integração de pedidos e emissão de documentos fiscais**, por meio de um adapter dedicado. A aplicação enviará ao Bling os dados dos pedidos necessários ao fluxo fiscal/operacional e receberá de volta as informações e referências dos documentos fiscais emitidos pelo Bling, vinculando-as ao pedido principal e, principalmente, ao pedido-filho/unidade e estabelecimento emitente correspondentes.

A integração deve ser desacoplada por uma porta de aplicação, por exemplo `FiscalProvider` e/ou `OrderErpProvider`, com implementação `BlingAdapter` em infrastructure. O domínio não deve importar SDK, cliente HTTP, modelos ou códigos específicos do Bling. A solução deve permitir substituir ou acrescentar outro provedor no futuro sem reescrever as regras centrais do domínio.

Responsabilidades previstas do adapter:
- Mapear os pedidos internos e seus itens para o formato aceito pelo serviço externo, preservando identificadores internos e referências de correlação.
- Enviar pedidos ao Bling conforme o fluxo definido, evitando duplicidade em retentativas por meio de idempotência/conciliação.
- Consultar ou receber atualizações do processamento e da emissão fiscal, conforme os mecanismos efetivamente disponíveis na API/conta contratada.
- Normalizar o retorno em um modelo interno independente do fornecedor.
- Registrar identificadores externos, situação de sincronização, tentativas, erros recuperáveis e histórico de eventos.
- Associar o documento fiscal retornado ao pedido-filho e à unidade/estabelecimento emitente; manter no pedido principal a visão consolidada dos documentos relacionados.
- Preservar referências seguras ao XML/PDF e metadados fiscais necessários, com controles de acesso e auditoria.

O envio de pedido ao Bling não significa que a nota foi emitida. O estado deve distinguir, no mínimo, pendente de envio, enviado, processamento/aguardando emissão, emitido, rejeitado/cancelado e erro de integração, ajustando os estados finais às respostas reais do provedor. A confirmação de emissão só ocorrerá após retorno verificável do Bling, nunca por inferência a partir do envio.

A integração deverá ser resiliente: processamento assíncrono quando necessário, retentativas controladas, chaves de idempotência/correlação, tratamento de limites e indisponibilidade, logs sem credenciais/dados sensíveis e rotina de reconciliação para localizar pedidos enviados sem retorno ou documentos não vinculados. Credenciais OAuth/tokens e segredos serão mantidos exclusivamente no servidor, com armazenamento seguro, escopo mínimo e rotação.

A escolha do Bling é a diretriz inicial, não uma afirmação de que todos os fluxos, campos, eventos ou requisitos fiscais já foram confirmados. Antes da implementação, validar documentação vigente da API, permissões e plano/conta, homologação, limites, forma de autenticação, operações de pedidos e notas, callbacks/webhooks ou consultas de status, além da configuração fiscal de cada estabelecimento com contador e provedor fiscal.

## Compras de mercadorias, recebimento e notas de entrada

O módulo de compras será interno ao CRM e voltado à aquisição de mercadorias. Cada unidade compradora poderá criar e emitir seus pedidos a fornecedores, mantendo vínculo entre pedido, recebimentos físicos, documento fiscal de entrada e movimentos de estoque.

Entidades conceituais: PurchaseOrder, PurchaseOrderItem, PurchaseOrderStatusHistory, PurchaseReceipt, PurchaseReceiptItem, SupplierInvoice/IncomingFiscalDocument, SupplierInvoiceItem, PurchaseInvoiceMatch e SupplierDeliveryEvent. Um pedido pode ter vários recebimentos e documentos/itens conciliados conforme o processo aprovado; recebimento parcial deve ser suportado.

A emissão do pedido não gera entrada no estoque. A entrada deve refletir quantidades efetivamente recebidas e aceitas, por unidade, com movimentos idempotentes e auditáveis. A nota de entrada deve ser vinculada ao pedido e ao recebimento, com conferência de fornecedor, destinatário, itens, quantidades, valores e divergências. A política para permitir entrada física antes da nota e os tratamentos fiscais/contábeis serão validados antes de produção.

Guardar separadamente custo negociado, custo fiscal/documentado, descontos, frete/despesas e componentes tributários. O custo final de aquisição e rateios dependem de parametrização validada pelo contador. Não reescrever histórico de custos quando o cadastro do produto for atualizado.

O dashboard por produto/unidade/fornecedor deverá medir quantidade comprada/recebida, custos e sua evolução, lead time até primeiro recebimento e recebimento integral, atrasos, compras no prazo, giro, vendas, receita e margem estimada. Calcular métricas de prazo com datas de emissão, previsão e recebimentos reais; mostrar média, mediana e quantidade de observações, separando pedidos abertos dos concluídos.

O fluxo deverá funcionar no CRM sem depender inicialmente de integração externa de compras. A integração Bling já prevista para pedidos de venda e documentos fiscais de saída não implica suporte confirmado a pedido de compra ou nota fiscal de entrada. Avaliar APIs e permissões específicas antes de automatizar esse fluxo.

## Regra de controle manual e bloqueio de entrada sem pedido e nota

O módulo de compras é um controle interno 100% manual: a equipe registra o pedido e atualiza seu acompanhamento, sem envio automático ao fornecedor ou workflow automatizado de aprovação. Para o fluxo de compras, a entrada de nota fiscal e a atualização do estoque exigem obrigatoriamente um pedido de compra interno correspondente e uma nota fiscal de compra vinculada e conferida.

Não permitir entrada avulsa de mercadoria pelo módulo de compras. A quantidade movimentada para estoque deve corresponder às linhas da nota conciliadas com o pedido e aceitas na conferência. Notas/recebimentos parciais podem atender parte do pedido, mantendo o restante pendente. Divergências devem bloquear a efetivação da entrada até resolução autorizada e auditada. Outros tipos legítimos de movimento (ajuste, devolução, transferência) permanecem em fluxos próprios, com motivo e permissões específicos.

## Analytics próprio e eventos de produto

Conceitos analíticos: AnalyticsEvent, AnalyticsSession, ProductAnalyticsDaily, ProductAnalyticsAttribution e referência a preferências/consentimento quando aplicável. Eventos canônicos incluem product_viewed, product_added_to_cart, product_quantity_changed, product_removed_from_cart, cart_abandoned (derivado), checkout_started, checkout_cancelled, purchase_completed, order_item_cancelled e order_item_returned.

Eventos de navegação e carrinho podem ser recebidos por endpoint próprio, validados e persistidos no PostgreSQL. Eventos de compra, pagamento, cancelamento de pedido e estoque devem derivar das operações transacionais confirmadas no servidor. Identificadores de visitante anônimo devem ser first-party, aleatórios e pseudônimos; não usar fingerprinting. Após login, associação histórica depende da política de privacidade e base legal aplicáveis.

O dashboard do produto combina analytics com fontes oficiais de compras, recebimentos, vendas e estoque. Separar eventos, sessões, visitantes únicos, contas autenticadas e unidades de produto. Remoção explícita do carrinho não é abandono nem cancelamento de pedido. Agregar dados para leitura eficiente e documentar fórmulas e janelas de atribuição. Ver docs/11-analytics-proprios-e-rastreamento-de-produtos.

## Cadastro de clientes e provedores de identidade
Entidades conceituais: CustomerAccount, CustomerProfile, CustomerContact, CustomerAddress, ExternalIdentity, EmailVerificationChallenge, CustomerTaxIdentity e IdentityVerificationAttempt. A conta interna é canônica; ExternalIdentity guarda provedor/issuer e subject estável. Portas/adapters: SocialIdentityProvider (GoogleIdentityAdapter e FacebookIdentityAdapter), serviço de envio de código de e-mail e CpfIdentityVerificationProvider. Separar validação sintática de CPF da confirmação de titularidade/nome civil por fonte autorizada. Endereços residencial e de entrega ficam associados ao cliente; checkout grava snapshot do endereço usado. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.


## Catálogo por tipo, atributos dinâmicos e mídia
O cadastro do catálogo distinguirá explicitamente peça, produto físico e serviço. Conceitos adicionais: AttributeDefinition, CategoryAttribute e ProductAttributeValue para atributos tipados reutilizáveis e configurados por categoria; ProductVariant para variações; SupplierProduct para vínculo com fornecedores; SerializedUnit/InventorySerialNumber para rastreio individual quando aplicável; ProductMedia/ServiceMedia e MediaAsset para imagens, PDFs e vídeos. Fornecedor, origem, SKU e serialização não devem ser modelados como atributos livres quando exigirem integridade, relacionamento ou uso operacional. A categoria determina o conjunto padrão de características do wizard, com possibilidade de personalização autorizada sem apagar dados históricos. Portas incluem CategoryRepository, AttributeDefinitionRepository e MediaStorage. Detalhamento em docs/14-cadastro-produtos-servicos-atributos-e-midias.md. Esta especificação é conceitual e não autoriza DDL: inspecionar o CRM existente e obter aprovação antes de alterações no banco.


## Decisão — rastreabilidade individual por número de série

Controlar individualmente cada unidade física nas categorias em que a rastreabilidade seja relevante. A decisão inicial inclui baterias completas e motores, podendo ser estendida a outras categorias por configuração. Conceito de domínio: `SerializedUnit` ou `InventorySerialNumber`, associado a produto/variante e unidade de estoque, com número de série do fabricante, identificador interno quando necessário, recebimento/pedido e documento de origem, estado, histórico de movimentos e vínculo à venda ou ordem de serviço que consumiu/entregou aquela unidade.

No recebimento, registrar cada unidade serializada individualmente. Na saída, venda, transferência ou consumo em ordem de serviço, selecionar e movimentar a unidade exata, mantendo trilha de auditoria e vínculo ao destino/cliente quando aplicável. Aplicar validação de duplicidade conforme fabricante/modelo e regras configuradas. Número de série ausente ou ilegível só poderá ser tratado por exceção autorizada e auditada; não fabricar um serial do fabricante. Não exigir serialização universal para todo o catálogo. Esta regra é conceitual e não autoriza DDL antes da inspeção do CRM e aprovação.


## Gestão de estoque e movimentações
O domínio inventory controla quantidades físicas, reservadas, bloqueadas, disponíveis e em trânsito por produto/variante/unidade. Conceitos incluem InventoryMovement/Line como razão de movimentos, InventoryReservation/Line, StockTransfer/Line, GoodsReceipt/Line vinculados à compra e nota fiscal, StockCount/Line, SerializedUnit, InventoryLot opcional, StockBlock/QuarantineCase e ServiceMaterialConsumption. O saldo pode ser projetado para consulta rápida, mas precisa reconciliar com os movimentos confirmados. Recebimento por compra exige pedido interno, nota vinculada e conferida e quantidade fisicamente aceita; ajustes, devoluções e transferências possuem fluxos próprios. Reservas e movimentos são atômicos/idempotentes e não permitem saldo negativo no comportamento inicial. Especificação em docs/15-gestao-de-estoque-movimentacoes-e-rastreabilidade.md. Não executar DDL sem inspeção do CRM e aprovação explícita.


## Categorias auto-referenciadas e atributos herdados
Category será uma única entidade/tabela com `parent_category_id` autorreferenciado e anulável para categorias-raiz, suportando profundidade arbitrária, ordenação entre irmãs e validação contra ciclos. CategoryAttribute associa AttributeDefinition à categoria; ao montar o formulário, combinar atributos locais e herdados de todos os ancestrais, consolidando pela chave estável e preservando valores históricos em mudanças na árvore. Projeções de caminho/closure, se necessárias, serão derivadas da relação canônica. Ver docs/16-categorias-hierarquicas-e-atributos-herdados.md. Não executar DDL antes de inspecionar o CRM e obter aprovação.


## Estado de bootstrap e carga inicial
Conceitos: PlatformBootstrapState (status, completed_at/by, bootstrap_version, seed_version e referências à loja/unidade principal), BootstrapSeedRun/SeedRegistry (chaves estáveis e versão aplicada) e configuração da loja vinculada ao cadastro central da empresa. O primeiro administrador é criado pelo Supabase Auth e associado a um perfil Owner/PlatformOwner; senha não é persistida no domínio. Seeds de categorias usam Category e parent_category_id; produtos demonstrativos usam identificadores estáveis e flag is_demo, draft e indisponível para venda, sem preço ou saldo fictício. Reinicialização administrativa reabre o wizard sem apagar dados operacionais por padrão. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.
