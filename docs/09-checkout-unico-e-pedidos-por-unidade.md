# 09 — Checkout único e pedidos por unidade

## Objetivo
Definir como uma compra com itens atendidos por matriz e/ou filiais será apresentada ao cliente como uma única compra, enquanto a operação interna será dividida por unidade responsável.

## Regra de experiência do cliente
- O cliente monta um único carrinho, informa endereço e escolhe as condições de entrega no mesmo checkout.
- O sistema consolida produtos, descontos, frete e total.
- O cliente realiza uma única ação de pagamento pelo valor consolidado.
- O cliente acompanha a compra em uma única área e recebe uma visão unificada, com detalhamento de pacotes, prazos, unidades e documentos fiscais quando aplicável.
- Não exigir que o cliente repita checkout ou pagamento por filial.

## Estrutura de pedidos
### Pedido principal (pedido-pai)
Representa a compra comercial completa. Consolida cliente, carrinho, valores, endereço, pagamento, aceite, status geral e referências aos pedidos internos.

### Pedidos internos (pedidos-filhos)
Será criado um pedido-filho para cada unidade que efetivamente atender itens da compra. Cada filho contém os itens e quantidades alocados à unidade, reservas de estoque, separação, expedição, rastreio, status operacional e referência ao estabelecimento responsável.

Exemplo: se uma compra tiver itens expedidos pela matriz e por duas filiais, haverá um pedido principal e três pedidos-filhos. Cada unidade trabalha somente os itens que lhe foram atribuídos.

## Pagamento único e alocação interna
- Criar uma única transação/intenção de pagamento para o total do pedido principal, conforme suporte do gateway.
- Pedidos-filhos não criam cobranças independentes.
- Registrar alocações financeiras internas para relacionar valores de itens, descontos e fretes aos pedidos-filhos.
- Processar webhooks de forma autenticada e idempotente; refletir o estado da transação principal nos filhos segundo as regras de negócio.
- Cancelamentos e reembolsos parciais devem apontar para os itens/pedido-filho correspondentes e permanecer vinculados à transação original.
- A capacidade de estorno parcial depende do gateway escolhido; quando não suportada, a limitação deve ser tratada claramente.

## Estoque, frete e expedição
- O fulfillment define a unidade que atenderá cada item/quantidade antes da criação dos pedidos-filhos.
- Reservar estoque por unidade de forma atômica e revalidar antes da confirmação.
- Cada pedido-filho terá sua própria origem logística, obtida do cadastro central do CRM.
- Cotações e remessas podem ser diferentes por filho; o pedido principal consolida o total e apresenta os pacotes/prazos ao cliente.
- Se uma mesma linha de produto for dividida entre unidades, registrar alocação por quantidade, sem perder o vínculo com a linha original do carrinho.
- O plano de atendimento escolhido, as cotações e os snapshots de origem precisam ser preservados para auditoria.

## Documentos fiscais
A estrutura deverá suportar documentos fiscais vinculados aos pedidos-filhos e ao estabelecimento responsável pela venda/expedição, permitindo mais de um documento fiscal associado a uma única compra do cliente. A intenção operacional é que cada unidade responsável emita a documentação correspondente aos itens que atende.

A regra fiscal final precisa ser validada com contador e provedor fiscal considerando cadastro real da matriz/filiais, CNPJ e inscrições estaduais, regime tributário, local de saída, natureza da operação e regras aplicáveis. Não presumir que a emissão por unidade é automaticamente obrigatória ou válida em todos os cenários. A aplicação deve permitir configurar o estabelecimento emitente e armazenar as referências fiscais necessárias (chave, número, série, protocolo, status e referência ao XML/documento), com controles de acesso e retenção apropriados.

## Entidades conceituais
- `ParentOrder` / `CheckoutOrder`: pedido comercial consolidado.
- `ChildOrder` / `StoreOrder`: pedido operacional por unidade.
- `OrderItemAllocation`: alocação de item/quantidade para uma unidade.
- `PaymentTransaction`: transação única vinculada ao pedido principal.
- `PaymentAllocation`: alocação financeira interna entre pedidos-filhos.
- `FiscalDocument`: documento fiscal associado ao pedido-filho e estabelecimento emitente.
- `Shipment` e `FulfillmentPlan`: expedições e plano de atendimento, relacionados aos filhos.

Esses nomes são conceitos de domínio, não autorização para criar tabelas. Antes de qualquer DDL, inspecionar o CRM Supabase existente, preservar estruturas e dados, propor isolamento e obter aprovação.

## Consistência e falhas
- Criação do pedido principal, filhos, alocações e reservas deve ser transacional ou coordenada por fluxo idempotente com compensações claras.
- Não marcar pagamento como aprovado com base apenas no retorno do navegador.
- Evitar pedido-filho órfão ou reserva duplicada em retentativas.
- Se uma unidade não conseguir atender antes da confirmação, recalcular o plano e atualizar o checkout.
- Se houver falha após pagamento, manter estado rastreável para reconciliação e recuperação, sem duplicar cobrança.
- O status do pedido principal deve ser agregado a partir dos filhos, distinguindo processamento parcial, expedição parcial, concluído e problemas.

## Pendências antes de produção
- Escolher gateway e validar cobrança única, webhooks, conciliação e reembolso parcial.
- Definir regra de rateio interno de frete, descontos e valores entre pedidos-filhos.
- Validar emissão fiscal por estabelecimento com contador e provedor fiscal.
- Definir comunicação ao cliente para remessas e notas fiscais múltiplas.
- Definir política para cancelamento parcial de itens/unidades.

## Política inicial de escolha da unidade

Na primeira versão, a escolha da unidade de atendimento será automática e transparente para o cliente. O cliente não precisará selecionar matriz ou filial nem será apresentado a cada unidade como um vendedor diferente. O sistema representa a compra como uma relação comercial única com a empresa lojista; matriz e filiais são unidades internas de estoque, atendimento e expedição.

O motor de fulfillment escolherá automaticamente a combinação elegível de unidades, considerando disponibilidade e reserva de estoque, cobertura logística, custo total de frete e prazo estimado, além de restrições operacionais. A política inicial prioriza o menor custo total de entrega e usa o prazo como critério secundário/desempate, conforme as regras de otimização descritas neste documento. A escolha será reavaliada no servidor antes da confirmação, e o checkout informará claramente se a compra resultar em mais de um pacote ou prazo.

A possibilidade de o cliente escolher uma unidade de preferência fica fora do escopo inicial. Poderá ser avaliada futuramente, sem alterar o princípio de checkout e pagamento únicos.

A expressão "mesmo lojista" descreve a experiência comercial unificada e a marca/empresa apresentada ao cliente. O cadastro fiscal e a identificação do estabelecimento responsável em cada operação devem continuar corretos; a interface única não elimina obrigações fiscais ou cadastrais próprias de matriz e filiais. A configuração final deve ser validada com contador e provedor fiscal.

## Integração inicial com Bling para pedidos e documentos fiscais

A diretriz inicial é utilizar o **Bling** como sistema integrado para receber os dados dos pedidos e realizar o fluxo de emissão fiscal. A plataforma deverá enviar ao Bling os pedidos/dados necessários e receber as informações de retorno dos documentos fiscais emitidos, relacionando cada documento ao pedido-filho e ao estabelecimento emitente correspondente. O pedido principal manterá uma visão consolidada dos documentos fiscais associados à compra.

A integração será implementada por adapter, sem acoplamento do domínio ao fornecedor. Contratos internos candidatos: `OrderErpProvider` para operações de pedido e `FiscalProvider` para emissão/consulta de documentos. O adapter específico será `BlingAdapter`, responsável por autenticação, transformação dos dados, comunicação com a API e conversão das respostas para os modelos internos.

Regras obrigatórias:
- Preservar IDs internos do pedido principal e de cada pedido-filho, além dos identificadores externos retornados pelo Bling.
- Definir explicitamente quais registros serão enviados (pedido principal, pedidos-filhos ou representação consolidada com separação por estabelecimento) após validar o fluxo suportado pelo Bling e o modelo fiscal aprovado. Não presumir que o ERP tratará automaticamente a divisão por filial.
- Evitar duplicidade em retentativas, usando idempotência e referências de correlação.
- Distinguir status de envio/sincronização do status de emissão fiscal. Pedido enviado não é nota emitida.
- Receber/consultar o resultado da emissão e armazenar status, chave, número, série, protocolo e referências seguras ao XML/PDF quando disponíveis e necessários.
- Vincular cada documento ao pedido-filho e estabelecimento corretos; agregar a visualização no pedido principal.
- Tratar rejeições, cancelamentos, falhas de comunicação, retentativas e reconciliação sem marcar emissão como concluída antes da confirmação do provedor.
- Guardar tokens e credenciais exclusivamente no servidor, com acesso restrito, rotação e logs sem segredos.

Os mecanismos concretos de retorno (webhook/callback, consulta de status ou outro recurso) serão definidos conforme a documentação vigente e os recursos disponíveis na conta Bling. Antes de desenvolver, validar autenticação, permissões, limites, operações de pedidos e notas, homologação e compatibilidade do fluxo com matriz/filiais. A regra fiscal final continua dependendo da validação com contador e provedor fiscal.
