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
