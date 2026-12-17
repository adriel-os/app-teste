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
