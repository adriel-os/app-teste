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
