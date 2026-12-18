# 15 — Gestão de estoque, movimentações e rastreabilidade

## Objetivo

O estoque será um módulo próprio do monólito modular, integrado ao catálogo, compras, fornecedores, pedidos, checkout, fulfillment, ordens de serviço e cadastro central de unidades. Cada unidade da empresa terá saldo independente por produto/variante. O módulo deverá manter histórico auditável de todas as entradas, saídas, reservas, liberações e transferências.

Esta especificação é conceitual. Não autoriza criação ou alteração de tabelas no Supabase/CRM: antes de qualquer DDL, verificar a saúde do projeto, inspecionar tabelas, relações e policies existentes, propor isolamento e obter aprovação explícita.

## Princípios e regras gerais

- Estoque é controlado por unidade/filial, produto e variante quando aplicável.
- O saldo não será editado diretamente. Toda alteração decorrerá de um movimento identificado, autorizado e auditado.
- O saldo disponível para venda deve descontar reservas ativas e quantidades bloqueadas.
- Não permitir saldo negativo por padrão. Exceções futuras exigirão decisão explícita, permissão especial e trilha de auditoria; não fazem parte do comportamento inicial.
- Movimentos confirmados são imutáveis. Correções serão feitas por movimento compensatório/reversão, nunca apagando o histórico.
- Operações que reservam, baixam ou transferem estoque devem ser atômicas e protegidas contra concorrência.
- A unidade de estoque deve ser obtida do cadastro central de matriz/filiais, sem duplicar endereços e dados institucionais no módulo.
- Serviço não é mercadoria estocável. Peças e materiais consumidos durante uma ordem de serviço serão baixados por fluxo próprio, vinculados à OS.
- Quantidade física, quantidade reservada, quantidade bloqueada e quantidade disponível devem ser métricas distintas.

## Modelo de quantidades e estados

Por produto/variante/unidade:
- **Físico:** quantidade registrada fisicamente como pertencente à unidade.
- **Reservado:** quantidade comprometida temporariamente para pedidos/checkout ainda não expedidos.
- **Bloqueado:** quantidade indisponível para venda por avaria, quarentena, inspeção, divergência ou outro motivo.
- **Disponível:** físico menos reservado e bloqueado, respeitando unidades serializadas e regras de integridade.
- **Em trânsito:** quantidade enviada por transferência entre unidades e ainda não recebida no destino; não deve ser somada ao disponível de nenhuma das duas unidades.
- **Aguardando conferência:** recebimento físico identificado, mas ainda não liberado para disponibilidade conforme o fluxo aplicável.

O painel deve mostrar a composição do saldo, não apenas um número agregado, e distinguir claramente indisponibilidade por reserva, bloqueio ou trânsito.

## Recebimento de mercadorias

### Recebimento por compra

No fluxo de compras, a entrada exige obrigatoriamente:
1. Pedido de compra interno existente, vinculado à unidade compradora e ao fornecedor.
2. Nota fiscal de compra vinculada ao pedido e conferida.
3. Conferência física dos produtos e quantidades aceitas.
4. Registro de divergências e resolução autorizada quando necessário.
5. Efetivação da entrada apenas das quantidades conciliadas e aceitas.

Recebimentos parciais são permitidos e mantêm saldo pendente no pedido. Quantidades excedentes, produtos substitutos, fornecedor divergente, unidade destinatária incorreta, valores divergentes ou avarias não serão incorporados silenciosamente ao estoque. A divergência deverá ser resolvida por pessoa autorizada, com justificativa e auditoria. Retentativas não podem duplicar a entrada.

O sistema deverá guardar referência do pedido, fornecedor, unidade, documento fiscal, linhas conciliadas, quantidades pedidas/recebidas/aceitas/rejeitadas, custos informados e responsável pela conferência. Critérios de custo médio e rateio de frete/despesas devem ser definidos com contador e responsáveis operacionais antes de cálculos contábeis definitivos.

### Outros recebimentos

Ajustes positivos, devoluções de cliente, retorno de assistência e recebimentos por transferência terão fluxos próprios, com motivo, origem, condição do item e permissões específicas. Não devem ser usados para contornar a exigência de pedido e nota fiscal no fluxo de compras.

Itens devolvidos ou retornados não entram automaticamente como disponíveis: podem ficar em inspeção/quarentena até avaliação.

## Reservas para vendas e checkout

- O checkout consulta disponibilidade no servidor e cria reservas temporárias por unidade e item.
- A reserva é atômica: duas compras concorrentes não podem reservar a mesma unidade/quantidade.
- A reserva possui prazo de expiração configurável e estado explícito (ativa, consumida, liberada, expirada ou cancelada).
- Se o pagamento falhar, for cancelado ou expirar, a reserva será liberada conforme regras idempotentes.
- A confirmação de pagamento não deve, isoladamente, duplicar uma baixa. A transição de reserva para alocação/expedição precisa ser idempotente e vinculada ao pedido.
- Na separação/expedição, a quantidade reservada é consumida e o movimento de saída é registrado conforme o marco operacional definido.
- Revalidar estoque e plano de fulfillment antes de confirmar o pedido, sem confiar em valores enviados pelo navegador.
- Pedido principal e pedidos-filhos por unidade compartilham referências de alocação; cada filho consome o estoque da unidade responsável.

A reserva deve apontar para o pedido/checkout, unidade, produto/variante, quantidade e, quando aplicável, unidades serializadas específicas. O sistema não deve prometer disponibilidade apenas com base em cache ou leitura desatualizada.

## Rastreabilidade por número de série

A serialização será configurável por categoria. A decisão inicial contempla baterias completas e motores quando aplicável, podendo abranger outras categorias.

- No recebimento, registrar cada unidade serializada individualmente.
- Guardar serial do fabricante sem alteração; identificador interno poderá existir separadamente quando necessário.
- Relacionar a unidade serializada ao produto/variante, unidade de estoque, recebimento e documento/pedido de origem.
- Registrar estado (disponível, reservada, bloqueada, em trânsito, vendida, instalada/consumida, devolvida, em inspeção ou baixada), localização e histórico de movimentos.
- Na venda, selecionar a unidade efetivamente separada e associá-la ao pedido/linha de pedido e destino.
- Na OS, registrar qual unidade foi instalada/consumida e em qual veículo/cliente/ordem, conforme dados existentes e permissões.
- Em transferências, identificar as unidades exatas que saíram e chegaram.
- Validar duplicidade de serial conforme fabricante/modelo e política definida. Serial ausente/ilegível exige exceção autorizada e auditada; nunca inventar serial do fabricante.
- Não exigir serialização universal de todos os produtos.

Para itens não serializados, controlar quantidade por SKU/variante e unidade, mantendo lotes quando forem necessários por validade, lote de fabricação, recall ou rastreabilidade específica. Controle por lote poderá ser habilitado por categoria, sem exigir para todo catálogo no MVP.

## Transferência entre unidades

A transferência será um processo explícito, nunca uma edição direta de saldos:
1. Usuário autorizado cria transferência com unidade de origem, destino, itens e quantidades.
2. Sistema valida saldo disponível e reserva/bloqueia a quantidade para transferência.
3. Na expedição, registra movimento de saída da origem e estado "em trânsito".
4. Na chegada, a unidade de destino confere quantidades e condição.
5. Efetiva entrada no destino somente do que foi recebido e aceito.
6. Diferenças, perdas ou avarias ficam pendentes de resolução, com responsável e justificativa.

Transferências podem ser parciais. O histórico deve relacionar os movimentos de saída e entrada, usuário, datas, unidades, itens, quantidades, custos de referência quando aplicável e comprovantes. Não somar itens em trânsito ao disponível da origem nem do destino.

## Baixas por vendas e ordens de serviço

### Vendas

A saída comercial será vinculada ao pedido-filho e à unidade expedidora. O sistema deve preservar a ligação com o pedido principal, item, pagamento central e remessa. A baixa não será feita por ação direta no navegador. Cancelamentos antes da expedição liberam reservas; devoluções após saída geram movimento de retorno separado e inspeção da condição do item.

### Ordens de serviço

A OS poderá reservar peças para um serviço aprovado. No momento definido pela operação (por exemplo, entrega ao técnico/instalação), registrar consumo efetivo por item e quantidade. O sistema deve distinguir:
- peça prevista/orçada;
- peça reservada;
- peça entregue ao técnico;
- peça efetivamente instalada/consumida;
- peça devolvida ao estoque;
- peça descartada ou bloqueada.

A OS deve registrar quem retirou, quem instalou, quando, veículo/equipamento atendido e, se serializada, a unidade exata. Consumo não pode ocorrer sem autorização da OS e disponibilidade na unidade. Diferenças entre previsto e consumido exigem ajuste da OS e justificativa.

## Ajustes, perdas, avarias e inventário

Ajustes positivos/negativos exigem motivo padronizado, comentário, usuário autorizado e auditoria. Exemplos: contagem corrigida, perda, avaria, extravio, erro operacional e descarte. Ajuste não deve ser usado para registrar compra, transferência ou venda.

Inventário físico poderá ser:
- geral por unidade;
- por categoria/localização;
- cíclico por amostragem;
- direcionado a itens serializados.

Durante contagem, registrar quantidade esperada e contada, divergência, responsável e data. A política poderá congelar movimentações da área contada ou usar corte temporal e reconciliação de movimentos ocorridos durante a contagem. A efetivação de ajustes requer revisão/autorização conforme alçada. Para serializados, conferir unidade por unidade e status.

## Devoluções, garantia e quarentena

Devolução de cliente, retorno de OS, garantia e recall terão motivos e referências próprias. O item retornado será classificado (lacrado/sem uso, usado, avariado, incompleto, suspeita de defeito, aguardando diagnóstico). Só volta ao saldo disponível após inspeção e decisão autorizada. Itens em análise ficam bloqueados/quarentena; descarte e envio ao fornecedor geram movimentos próprios e vínculo documental.

A gestão de garantia deverá poder consultar número de série, pedido de origem, data de venda/instalação e histórico, sem presumir prazo ou cobertura: as condições dependem da política comercial, fabricante e legislação aplicável.

## Painel administrativo e relatórios

A visão de estoque deverá permitir:
- saldo por produto, variante e unidade;
- físico, reservado, bloqueado, disponível e em trânsito;
- histórico/razão de movimentos com filtros por período, item, categoria, unidade, tipo e usuário;
- alertas de estoque mínimo e itens sem disponibilidade;
- reservas pendentes e próximas da expiração;
- transferências aguardando expedição, recebimento ou resolução de divergência;
- recebimentos parciais e compras pendentes;
- itens em quarentena, avariados e aguardando inspeção;
- inventários em andamento e divergências;
- rastreamento por número de série e histórico da unidade;
- consumo de peças por OS e saídas por pedido;
- giro, cobertura e avaliação de estoque conforme critérios definidos.

Relatórios devem distinguir quantidade pedida, recebida, disponível, reservada, vendida e consumida em OS. Custos e margens dependem de método de custeio e regras contábeis aprovadas; não apresentar estimativas como valores contábeis oficiais.

## Permissões, auditoria e segurança

Permissões independentes e configuráveis para consultar, receber, conferir, reservar, separar, expedir, transferir, inventariar, ajustar, bloquear/liberar e administrar parâmetros. A pessoa que registra uma divergência não deve necessariamente aprovar a própria resolução, conforme alçadas a definir.

Registrar ator, data/hora, unidade, motivo, referência do documento/pedido/OS, valores antes/depois e correlação da operação. Proteger endpoints com autorização no servidor, RLS nas tabelas expostas, validação de entrada, idempotência e controle de concorrência. Não expor chaves privilegiadas no navegador.

## Modelo conceitual

Entidades candidatas, a adaptar após inspeção do CRM existente:
- InventoryBalance ou projeção de saldo por produto/variante/unidade.
- InventoryMovement e InventoryMovementLine como razão imutável de movimentos.
- InventoryReservation e ReservationLine.
- InventoryLocation, se houver subdivisão física interna além das unidades.
- StockTransfer e StockTransferLine.
- GoodsReceipt e GoodsReceiptLine vinculados a PurchaseOrder e nota fiscal.
- StockCount, StockCountLine e StockCountAdjustment.
- SerializedUnit, associada ao produto/variante e unidade.
- InventoryLot, opcional por categoria.
- StockBlock/QuarantineCase.
- ServiceMaterialConsumption, vinculado à ordem de serviço.
- InventoryPolicy, para mínimos, serialização, lote e parâmetros por categoria/unidade.

O saldo pode ser armazenado como projeção para consulta rápida, mas deve ser reconciliável com a razão de movimentos confirmados. A implementação deve garantir consistência transacional entre razão e projeção.

## Critérios de aceite

- Saldos independentes por unidade, produto e variante.
- Disponível calculado descontando reservas e bloqueios.
- Toda alteração de saldo gera movimento com referência e auditoria; saldo não é editado diretamente.
- Recebimento por compra exige pedido interno, nota vinculada/conferida e recebimento físico aceito.
- Recebimentos parciais e divergências são suportados sem duplicar entradas.
- Reserva concorrente é atômica, expira/libera corretamente e não gera estoque negativo.
- Transferência tem etapas de saída, trânsito e conferência de chegada.
- Venda e OS baixam a unidade/quantidade correta, com vínculos ao pedido ou OS.
- Itens serializados são rastreados individualmente do recebimento ao destino.
- Ajustes, inventários, devoluções e quarentena possuem fluxos separados e auditados.
- Relatórios distinguem saldo físico, reservado, bloqueado, disponível e em trânsito.
- Não executar DDL até inspeção do CRM e aprovação explícita.

## Pendências para parametrização

- Definir unidades físicas internas (prateleiras/depósitos) se necessário, além de matriz/filiais.
- Definir níveis mínimos e alertas por categoria/produto/unidade.
- Definir prazo de expiração de reservas e marco de baixa na expedição.
- Definir matriz inicial de serialização e eventual controle por lote/validade.
- Definir alçadas de aprovação para ajustes, divergências, perdas e inventários.
- Definir método de custeio com contador/responsável financeiro.


## Fluxo operacional detalhado de recebimento

O recebimento de mercadorias por compra começa no pedido interno e não permite entrada avulsa. A sequência operacional é:

1. **Abrir recebimento:** selecionar pedido de compra, unidade destinatária e fornecedor; carregar linhas e quantidades ainda pendentes.
2. **Vincular documento fiscal:** registrar os dados/chave da nota e relacioná-la ao pedido. Impedir reutilização indevida do mesmo documento.
3. **Conferência documental:** comparar fornecedor, estabelecimento/unidade destinatária, produtos/variantes, quantidades e valores com o pedido e a nota. Divergências ficam pendentes.
4. **Conferência física:** informar por linha quantidades recebidas, aceitas, rejeitadas/avariadas e observações; aceitar recebimento parcial.
5. **Identificação:** para categorias serializadas, cadastrar cada unidade e seu serial; para categorias com controle por lote, registrar lote/validade. Não inventar serial ausente.
6. **Inspeção e liberação:** itens que exigem inspeção ou estejam avariados ficam bloqueados/em quarentena. Somente quantidades aceitas e liberadas podem compor o disponível.
7. **Efetivar entrada:** em uma operação transacional e idempotente, criar GoodsReceipt/Lines e InventoryMovement/Lines, vincular pedido, nota, unidade, responsável e unidades serializadas/lotes; atualizar a projeção de saldo.
8. **Atualizar pendências:** marcar pedido como parcialmente atendido ou concluído, preservando saldo a receber e permitindo notas/recebimentos adicionais vinculados ao mesmo pedido.

Excesso, substituição, falta, preço divergente, fornecedor ou unidade incorretos não são aceitos silenciosamente. A resolução exige usuário autorizado, justificativa e auditoria; a quantidade divergente não entra no estoque até decisão. Reprocessamentos não podem gerar movimentos duplicados. O recebimento deve permitir anexar comprovantes e registrar data/hora, operador e conferente.

O fluxo acima trata do recebimento por compras. Devoluções de clientes, retorno de OS, ajustes e transferências continuam sendo movimentos separados, com seus próprios motivos e permissões.
