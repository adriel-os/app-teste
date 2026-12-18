# 08 — Produto, checkout, frete e transportadoras

## Objetivo
Descrever a experiência de compra da loja virtual e os limites de domínio para preço, checkout, logística e pagamento, mantendo independência de provedores externos.

## Jornada da vitrine ao pedido
1. Cliente navega pela vitrine, busca ou categoria.
2. Ao selecionar uma oferta, acessa a página de detalhes do produto.
3. Consulta imagens, descrição, especificações, compatibilidade confirmada, preço e disponibilidade.
4. Informa CEP ou seleciona endereço salvo para consultar entrega.
5. O sistema apresenta opções reais de transportadora/serviço, custo e prazo estimado, quando disponíveis.
6. O cliente escolhe a modalidade e segue ao checkout.
7. O checkout apresenta itens, descontos, frete, meios de pagamento, parcelamento e total final.
8. Antes de criar/capturar o pagamento, o servidor valida preço, estoque, promoção, cotação e total.
9. O pedido guarda snapshot dos itens, valores, endereço, frete, transportadora/serviço e condições apresentadas.
10. O pagamento é confirmado por retorno autenticado do provedor/webhook, nunca apenas pelo redirecionamento do navegador.

## Página de detalhes do produto
A página deve apresentar:
- Galeria de imagens e informações claras do produto.
- Preço vigente, disponibilidade e eventuais condições promocionais.
- Descrição, especificações técnicas e compatibilidade confirmada.
- Opções de pagamento e condições de parcelamento que possam ser efetivamente sustentadas pelo gateway/configuração.
- Campo de CEP ou seleção de endereço para simular entrega.
- Ação de adicionar ao carrinho e indicação de itens/variações selecionadas.
A página pode mostrar condições de entrega e pagamento como estimativas informativas; o checkout deve validar e apresentar o valor final vigente.

## Domínios e responsabilidades
### Catálogo (`catalog`)
Identidade e conteúdo do produto, imagens, especificações, variantes e compatibilidade. Não calcula frete nem executa pagamento.

### Precificação (`pricing`)
Preço vigente, regras de preço, promoções, descontos e composição monetária dos itens. Deve fornecer resultados ao checkout sem depender da interface.

### Frete (`shipping`)
Casos de uso de cotação, seleção da modalidade, validação de cotação e acompanhamento logístico. Não deve conhecer SDKs de transportadoras.

### Transportadoras (`carriers`)
Cadastro e administração de parceiros, serviços/modalidades, códigos externos, regiões atendidas, parâmetros e estado da integração. O cadastro administrativo é separado do adapter técnico que conversa com cada API.

### Checkout (`checkout`)
Orquestra a compra: valida carrinho, cliente/endereço, preço, descontos, estoque, cotação de frete, opções de pagamento e total. Coordena módulos por interfaces, sem absorver as regras internas de cada domínio.

### Pagamentos (`payments`)
Meios habilitados, criação de intenção/tentativa, condições de parcelamento suportadas, confirmação, conciliação e estornos. Não guarda dados completos do cartão ou CVV.

## Ports e adapters
Interfaces conceituais:
- `ShippingRateProvider`: consultar tarifas, modalidades e prazo estimado.
- `ShippingLabelProvider`: emitir etiqueta, quando o serviço suportar.
- `TrackingProvider`: consultar eventos e status de rastreio.
- `CarrierRepository`: persistir e consultar transportadoras e serviços cadastrados.
- `PricingPolicy` ou `PriceCalculator`: obter preço e descontos válidos.
- `InstallmentTermsProvider`: obter condições de parcelamento realmente disponíveis.
- `PaymentGateway`: iniciar e consultar pagamentos, confirmar eventos e solicitar estornos.
Cada provedor terá adapter próprio. A aplicação e o domínio dependem das interfaces; SDKs e detalhes HTTP ficam em infrastructure. Trocar provedor exige implementar/configurar outro adapter e validar diferenças operacionais, não é uma troca automática sem ajustes.

## Cotação de frete
Entradas típicas: CEP de origem e destino, peso, dimensões, quantidade de volumes, valor declarado e dados adicionais exigidos pelo serviço. Saída: transportadora, serviço/modalidade, custo, prazo estimado, identificador externo, validade da cotação e eventuais restrições.

Regras:
- Peso e dimensões devem vir dos dados de embalagem/produto e ser validados; não presumir medidas ausentes.
- Não inventar tarifas, prazos, cobertura ou disponibilidade.
- Cotação é temporal: guardar o valor e o prazo apresentados, provedor, serviço, destino e validade.
- Validar/recalcular no servidor no momento de fechar o pedido.
- Se a integração falhar, informar indisponibilidade e oferecer apenas alternativas configuradas, como retirada ou cotação manual.
- Política para diferença de tarifa após a cotação precisa ser definida antes do lançamento.

## Cadastro administrativo de transportadoras
O módulo administrativo deve permitir cadastrar transportadoras e serviços, habilitar/desabilitar modalidades, definir dados operacionais, regiões/cobertura quando suportado, parâmetros de integração e ambiente de teste/produção. Deve exibir estado da conexão, última sincronização/erro e instruções operacionais sem revelar segredos.

Credenciais e tokens de API ficam em armazenamento seguro no servidor, com acesso restrito, rotação e auditoria. Não enviar segredos ao browser, não incluí-los em logs e não armazená-los em tabelas acessíveis publicamente. Transportadoras sem API podem ser geridas por fluxo manual, explicitamente identificado; não apresentar isso como cálculo automático.

## Parcelamento e meios de pagamento
Pix e cartão são requisitos já definidos, mas o gateway ainda não foi escolhido. As condições de parcelamento podem depender do gateway, adquirente, bandeira, valor mínimo, número de parcelas e política comercial. Exibir número de parcelas, valor por parcela e juros somente quando confirmados pela fonte/configuração válida. Definir se há juros para o cliente, parcela mínima e quem absorve custos é pendência comercial.

Não armazenar número completo do cartão, CVV ou dados de autenticação sensíveis. Preferir checkout hospedado ou tokenização do provedor. Webhooks devem ser autenticados, idempotentes e auditáveis.

## Composição e integridade do total
O total final é calculado no servidor: subtotal dos itens menos descontos aplicáveis, mais frete e demais encargos explicitamente previstos. O navegador não é fonte de verdade para preço, desconto, frete, estoque, parcelas ou estado do pagamento. A confirmação do pedido deve guardar um snapshot para auditoria e atendimento.

## Dados conceituais
Entidades candidatas: `Carrier`, `CarrierService`, `Package`, `ShippingQuote`, `Shipment`, `ShipmentEvent`, `ShippingAddressSnapshot`, `PriceRule`, `Promotion`, `InstallmentOption`, `CheckoutSession` e `OrderTotalsSnapshot`. São conceitos, não autorização para criar tabelas: primeiro inspecionar o Supabase CRM existente e obter aprovação para o isolamento/modelagem.

## Pendências antes da implementação
- Escolher provedor(es) de frete e verificar cobertura/API/contrato.
- Definir origem de expedição, política de embalagem e dimensões/pesos dos produtos.
- Definir entrega, retirada, frete grátis, regiões e regras de cobrança.
- Escolher gateway e confirmar parcelamento, juros, taxas e limites.
- Definir política de validade de cotação e divergência de preço.
- Definir fluxo manual de cotação/expedição para transportadoras sem integração.
- Definir política de cancelamento, devolução, reembolso e logística reversa.

## Origem de expedição: cadastro principal da loja no CRM
A origem do frete será obtida automaticamente do cadastro principal da loja no CRM. Esse cadastro será a fonte de verdade para a empresa e suas unidades, permitindo registrar matriz e filiais com endereços e CEPs próprios. Não cadastrar novamente esses endereços no módulo de transportadoras e não fixar um endereço de origem no código.

O fluxo será:
1. O pedido/checkout identifica a unidade que fará a expedição.
2. O sistema consulta o cadastro central do CRM para obter endereço e CEP da unidade.
3. Valida que a unidade está ativa e habilitada para expedição.
4. Envia origem, destino e dados do pacote ao adapter do serviço de frete.
5. Registra a unidade e um snapshot do endereço de origem junto à cotação e ao pedido.

A unidade expedidora poderá ser escolhida por regra operacional ou pela equipe. A regra exata ainda não foi decidida. Opções a avaliar: matriz como padrão, filial que possui o estoque disponível, unidade selecionada manualmente ou regra combinada. O cálculo deve usar a unidade real que vai despachar o pacote, não necessariamente a matriz.

A arquitetura terá uma porta para consultar unidades/locais de expedição no CRM, por exemplo `FulfillmentLocationProvider`. O adapter fará a leitura do cadastro existente sem acoplar o domínio de frete ao esquema específico do CRM. Antes de qualquer alteração no banco, inspecionar tabelas e relacionamentos existentes e propor reaproveitamento/isolamento, preservando os dados atuais.


## Estoque por unidade e seleção da melhor alternativa de entrega
Cada matriz e filial terá seu próprio saldo de estoque por produto/variante. No cálculo do frete, o sistema consultará as unidades com quantidade disponível e reservável para os itens do carrinho. O endereço de origem de cada cotação será obtido do cadastro central do CRM para a unidade considerada.

Quando o mesmo produto existir em duas ou mais lojas, o sistema deverá comparar as alternativas de expedição e oferecer ao cliente a opção mais vantajosa. Regra inicial proposta: minimizar o custo total de entrega do pedido; usar prazo estimado como critério secundário/desempate e respeitar cobertura, restrições, estoque, capacidade e regras comerciais. A política deverá ser configurável para que futuramente seja possível oferecer, por exemplo, menor preço, entrega mais rápida ou equilíbrio entre preço e prazo.

O motor poderá comparar:
- Expedir todos os itens de uma única unidade que tenha estoque completo;
- Expedir itens de unidades diferentes em remessas separadas;
- Outras combinações elegíveis quando o custo combinado e a operação justificarem.

Não dividir o pedido automaticamente só porque há estoque em unidades diferentes. Comparar o frete total e o prazo por remessa; mostrar claramente ao cliente quando a compra será dividida, quantos pacotes haverá e os prazos estimados. A alternativa escolhida deve ser a melhor entre as opções realmente cotadas e disponíveis, não uma promessa de menor preço absoluto em todo o mercado.

O estoque será reservado por unidade, com controle de concorrência. Na confirmação do pedido, revalidar saldos e cotações no servidor. Se a alternativa escolhida deixar de existir ou mudar de preço/prazo, atualizar o resumo e pedir nova confirmação quando houver diferença material. Registrar no pedido as unidades de origem, itens/quantidades alocados, snapshots de endereços, cotações e custos por remessa.

## Checkout único e pedidos internos por unidade
Mesmo quando os itens do carrinho forem atendidos por lojas diferentes, o cliente deverá concluir uma única compra, em um único checkout e com uma única ação de pagamento pelo total consolidado. A experiência pública não deve obrigar o cliente a repetir carrinho, endereço ou pagamento para cada filial.

Após o motor de fulfillment definir as unidades que atenderão os itens, o sistema criará:
- Um **pedido principal** (pedido-pai), que representa a compra comercial do cliente, consolida itens, descontos, fretes, total e pagamento e oferece uma visão unificada do pedido.
- Um **pedido interno filho por unidade expedidora**, contendo somente os itens/quantidades atribuídos àquela loja. Cada filho terá reserva/baixa de estoque local, separação, expedição, rastreamento, status operacional e referência ao estabelecimento emissor.

Se o carrinho for atendido por três unidades, por exemplo, haverá um pedido principal e três pedidos-filhos. O cliente paga uma vez; cada unidade recebe sua tarefa operacional. O pedido principal agrega o andamento dos filhos e informa claramente quando haverá pacotes, prazos ou documentos fiscais diferentes.

## Pagamento centralizado e alocação financeira
Criar uma única transação/intenção de pagamento para o total do checkout, conforme suporte do gateway escolhido. Os pedidos-filhos não devem iniciar cobranças próprias. Internamente, registrar quanto do valor consolidado corresponde a cada filho (itens, descontos e frete atribuídos), para conciliação, relatórios, repasses internos e tratamento de cancelamentos/devoluções.

Webhooks e confirmações atualizam a transação principal de forma idempotente; o estado de pagamento é refletido nos filhos conforme regra de negócio. Reembolso parcial deve apontar para os itens/pedido-filho correspondentes, mantendo o vínculo com a transação original e respeitando os recursos do gateway. Se o gateway não suportar determinado fluxo parcial, a aplicação deve tratar a limitação explicitamente, sem simular sucesso.

## Emissão fiscal por unidade
A estrutura deverá suportar documentos fiscais vinculados aos pedidos-filhos e ao estabelecimento responsável pela venda/expedição, permitindo mais de um documento fiscal associado a uma única compra do cliente. A intenção operacional é que cada unidade responsável emita a documentação correspondente aos itens que atende.

A regra fiscal final precisa ser validada com o contador e com o provedor fiscal considerando o cadastro real da matriz/filiais, CNPJ e inscrições estaduais, regime tributário, local de saída, natureza da operação e regras aplicáveis. Não presumir que a emissão por unidade é automaticamente obrigatória ou válida em todos os cenários. A implementação deve permitir configurar o estabelecimento emitente e guardar chave, número, série, protocolo, status e referência ao XML/documento fiscal, sem duplicar dados fiscais sensíveis desnecessários.

## Exemplo ilustrativo
Um cliente compra três itens no mesmo checkout. Dois itens são separados pela matriz e um pela filial. O sistema cria um pedido principal, dois pedidos-filhos, uma única transação de pagamento e, conforme validação fiscal, documentos fiscais emitidos pelos estabelecimentos correspondentes. O cliente acompanha tudo em uma única área, mas a equipe da matriz e da filial executa suas respectivas tarefas.

## Experiência unificada e seleção automática da unidade

Na primeira versão, o cliente compra da empresa como um único lojista e não precisa escolher matriz ou filial. A unidade ou combinação de unidades que atenderá os itens será definida automaticamente pelo sistema, considerando estoque reservável, cobertura e restrições logísticas, custo total de frete e prazo estimado. A regra inicial prioriza o menor custo total de entrega e usa o prazo como critério secundário/desempate.

Se a otimização resultar em mais de uma remessa, o checkout deve informar de forma clara a quantidade de pacotes e os respectivos prazos/custos antes da confirmação. A escolha manual de unidade pelo cliente poderá ser considerada futuramente, mas não faz parte da primeira versão.

A apresentação de um único lojista é uma decisão de experiência comercial; não substitui a identificação fiscal correta do estabelecimento responsável por cada operação.

## Integração com ERP/fiscal: Bling como primeira opção

A diretriz inicial é integrar a plataforma ao **Bling** por meio de um adapter de infraestrutura. A plataforma enviará ao Bling os dados dos pedidos que precisarem seguir o fluxo externo e receberá as informações de retorno da emissão fiscal realizada pelo Bling. O cliente continuará vendo uma compra consolidada; os documentos retornados serão relacionados aos pedidos-filhos e aos respectivos estabelecimentos emitentes, compondo também a visão do pedido principal.

O contrato interno deve ser independente do Bling (por exemplo, `OrderErpProvider` e `FiscalProvider`), com um `BlingAdapter` responsável por autenticação, mapeamento, comunicação com a API e normalização das respostas. Não colocar chamadas à API do Bling diretamente no checkout, nos componentes React ou no domínio.

O fluxo deverá distinguir envio do pedido e emissão da nota: enviar o pedido não equivale a nota emitida. Registrar identificadores internos/externos, status de sincronização e emissão, tentativas, erros e referências do documento. Confirmar a emissão somente após retorno verificável do Bling. Projetar retentativas e reconciliação idempotentes para não criar pedidos ou documentos duplicados.

A documentação vigente da API, os recursos habilitados na conta, autenticação, limites, operações disponíveis, eventos/callbacks e o fluxo por matriz/filial precisam ser validados antes da implementação. O enquadramento fiscal e o estabelecimento emitente permanecem sujeitos à validação contábil/fiscal.
