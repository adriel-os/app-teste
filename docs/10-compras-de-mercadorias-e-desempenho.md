# 10 — Compras de mercadorias, recebimento e desempenho de produtos

## Objetivo e escopo

Criar um fluxo interno de compras de mercadorias para reposição de estoque, integrado ao CRM e ao controle de estoque. Este módulo trata de mercadorias/produtos para revenda ou uso comercial, não de contratação de serviços, despesas gerais ou compras de ativos.

A primeira operação terá uma única loja/unidade cadastrada, mas o modelo deverá permitir que cada loja/unidade cadastrada emita seus próprios pedidos de compra, acompanhe entregas e receba mercadorias no estoque correspondente.

## Fluxo operacional

1. **Criação do pedido de compra:** usuário autorizado seleciona a unidade compradora, fornecedor, produtos/variantes, quantidades, custos negociados, condições e previsão de entrega. O pedido pode ser salvo como rascunho.
2. **Emissão/envio ao fornecedor:** ao emitir o pedido, registrar número interno, data/hora de emissão, usuário responsável e, quando disponível, confirmação de envio/aceite do fornecedor. A emissão não representa entrada de estoque.
3. **Acompanhamento:** manter previsão de entrega por pedido e, quando possível, por item; registrar atualizações, atraso, entrega parcial e observações.
4. **Recebimento físico:** a equipe confere os volumes e quantidades efetivamente recebidos na unidade compradora. Permitir recebimento parcial em mais de uma etapa.
5. **Entrada da nota fiscal de compra:** usuário registra/importa a nota fiscal de entrada correspondente e relaciona seus itens ao pedido de compra e ao recebimento. Conferir fornecedor, estabelecimento destinatário, produtos, quantidades, valores, frete/despesas e tributos conforme dados fiscais disponíveis.
6. **Conciliação:** comparar pedido, recebimento físico e documento fiscal. Destacar divergências de quantidade, produto, custo, unidade destinatária e valores. Não forçar correspondência quando houver divergência; permitir pendência justificada e resolução auditada.
7. **Entrada no estoque:** o saldo da unidade aumenta com base nas quantidades efetivamente conferidas e aceitas no recebimento, segundo a política operacional/fiscal configurada. Cada entrada gera movimento rastreável vinculado ao pedido, recebimento e documento fiscal quando disponível. Não aumentar estoque apenas porque o pedido foi emitido.
8. **Conclusão:** pedido fica recebido/concluído quando os itens forem integralmente recebidos e as pendências obrigatórias resolvidas; caso contrário permanece parcial ou pendente de conferência/documento.

A entrada física e a escrituração fiscal são eventos relacionados, mas distintos. A política para permitir entrada física antes da nota, bloqueios fiscais e tratamento de divergências deverá ser configurada após validação contábil/operacional.

## Estados sugeridos

- draft: rascunho.
- issued: emitido/enviado ao fornecedor.
- acknowledged: confirmado pelo fornecedor, quando houver confirmação.
- partially_received: recebido parcialmente.
- received_pending_invoice: mercadoria recebida, nota de entrada pendente.
- invoice_pending_review: documento recebido, aguardando conferência.
- partially_reconciled: conciliação parcial com pendências.
- completed: recebimento e conferências concluídos.
- cancelled: cancelado, preservando histórico.

Os estados devem ser acompanhados por histórico de eventos com data/hora, usuário, origem e justificativa. Não apagar pedidos emitidos; cancelamentos devem manter trilha de auditoria.

## Dados e entidades conceituais

- PurchaseOrder: cabeçalho, unidade compradora, fornecedor, número, datas, status, condições e totais.
- PurchaseOrderItem: produto/variante, quantidade solicitada, custo unitário negociado, descontos, previsão e vínculo ao catálogo.
- PurchaseOrderStatusHistory: transições e eventos.
- PurchaseReceipt: recebimento físico por unidade e data, responsável e observações.
- PurchaseReceiptItem: quantidade recebida, aceita, recusada/devolvida e vínculo ao item do pedido.
- SupplierInvoice / IncomingFiscalDocument: documento fiscal de entrada, chave/número/série, emitente, destinatário, datas, valores e referência segura ao XML/PDF.
- SupplierInvoiceItem: itens fiscais mapeados aos produtos internos e quantidades/valores.
- PurchaseInvoiceMatch: conciliação entre pedido, recebimento e nota, com divergências e resolução.
- InventoryMovement: movimento de entrada vinculado ao recebimento e à unidade.
- SupplierDeliveryEvent: previsão, atualização, atraso e entrega.

Os conceitos não autorizam DDL. Antes de criar tabelas ou alterar o CRM Supabase, inspecionar o banco existente, preservar dados e obter aprovação para o desenho.

## Custos de aquisição

Guardar o custo negociado no pedido e o custo efetivamente documentado/recebido conforme nota e conciliação. Preservar histórico: alterações posteriores no custo do produto não podem reescrever compras antigas.

O sistema deve distinguir:
- custo unitário negociado no pedido;
- custo unitário constante do documento fiscal;
- descontos e acréscimos;
- frete e outras despesas de aquisição atribuíveis;
- tributos recuperáveis/não recuperáveis, conforme parametrização contábil;
- custo de aquisição final calculado segundo política validada.

Não presumir tratamento tributário nem calcular custo contábil definitivo sem configuração validada pelo contador. Permitir registrar custos adicionais e a regra de rateio, mantendo os valores de origem auditáveis.

## Indicadores e dashboard por produto

O painel deverá permitir filtrar por período, produto/variante, fornecedor e unidade, e apresentar:
- quantidade comprada e recebida;
- custo médio de compra e evolução do custo ao longo do tempo;
- último custo de aquisição e custo negociado versus custo efetivo;
- prazo entre emissão do pedido e primeiro recebimento;
- prazo entre emissão e recebimento integral;
- prazo entre previsão e recebimento real, com atraso médio;
- taxa de recebimento no prazo;
- frequência de compra e intervalo entre reposições;
- quantidade vendida, receita, margem bruta estimada e giro de estoque;
- saldo disponível, reservado e cobertura estimada, se os dados necessários estiverem confiáveis;
- desempenho por fornecedor e por unidade.

### Métricas de prazo

Registrar timestamps distintos para emissão do pedido, confirmação do fornecedor, despacho quando conhecido, primeiro recebimento e recebimento integral. Calcular:
- lead time até primeiro recebimento = primeiro recebimento − emissão do pedido;
- lead time até recebimento integral = data do recebimento integral − emissão do pedido;
- atraso = data real − data prevista, quando ambas existirem.

Apresentar média, mediana, quantidade de observações e período considerado. Não misturar pedidos ainda abertos com pedidos concluídos ao calcular o prazo realizado; exibi-los separadamente como pendentes/atrasados. Para recebimentos parciais, mostrar prazo do primeiro lote e prazo de conclusão, evitando esconder atrasos.

## Integração com Bling

A integração com Bling para pedidos de compra, documentos fiscais de entrada ou sincronização de dados poderá ser avaliada como etapa posterior. A diretriz já definida para envio de pedidos de venda e retorno de documentos fiscais de saída não significa que a API/conta Bling suporte automaticamente o fluxo de compras e notas de entrada. Validar endpoints, permissões, campos, vínculos e comportamento antes de incluir essa automação.

Na primeira implementação, o fluxo de pedido de compra, recebimento e lançamento/conferência da nota de entrada deverá funcionar dentro do CRM, mesmo que a importação do XML ou integração externa ainda não esteja disponível.

## Regras de integridade e auditoria

- Cada pedido pertence a uma unidade compradora e a um fornecedor.
- Uma unidade não pode receber estoque em nome de outra sem transferência explícita.
- Recebimentos parciais são permitidos e somados sem ultrapassar silenciosamente a quantidade pedida.
- Excesso, falta, substituição ou avaria devem gerar divergência e resolução registrada.
- Não duplicar entradas de estoque em reprocessamentos.
- Documento fiscal de entrada deve ser único por chave/identificação fiscal conforme regras aplicáveis.
- Alterações de custo, quantidades, fornecedor, unidade e status devem ser auditáveis.
- Permissões para criar, emitir, receber, conciliar e cancelar pedidos devem ser distintas e configuráveis.
- Relatórios de compras e vendas devem usar períodos e bases consistentes, sem confundir quantidade pedida, recebida e vendida.

## Fora do escopo inicial

- Compra automática sem aprovação humana.
- Integração automática de todos os fornecedores.
- Previsão de demanda por inteligência artificial.
- Emissão de pedido de compra pelo Bling sem validação do fluxo/API.
- Escrituração fiscal/contábil substituída pelo CRM.

## Regra operacional confirmada — controle interno 100% manual

O módulo de compras é exclusivamente um controle interno da empresa. Não haverá envio automático de pedidos a fornecedores, aprovação automatizada, integração de compra externa obrigatória nem automação de aquisição. A equipe registra manualmente o pedido de compra e acompanha seu atendimento.

**Regra obrigatória para entrada de mercadoria:** no fluxo de compras, o sistema só permitirá registrar a entrada da nota fiscal de compra e efetivar a atualização do estoque quando existir um pedido de compra interno correspondente e a nota fiscal de compra estiver vinculada a ele. Não será permitido usar esse fluxo para lançar entrada de estoque avulsa sem pedido de compra correspondente e documento fiscal de compra.

O pedido de compra deve ser relacionado à nota fiscal que o atende. A conferência compara fornecedor, unidade destinatária, produtos, quantidades e valores. A entrada no estoque será limitada às quantidades dos itens da nota efetivamente conciliadas com o pedido e aceitas na conferência. Se a nota atender apenas parte do pedido, registrar recebimento parcial e manter o saldo pendente; notas adicionais poderão atender o restante, sempre vinculadas ao mesmo pedido, conforme a operação permitir. Divergências bloqueiam a efetivação automática da entrada até resolução por usuário autorizado, com justificativa e auditoria.

O pedido é criado e mantido manualmente como registro de controle. Seus estados refletem o acompanhamento interno (rascunho, emitido/registrado, parcialmente atendido, aguardando nota/conferência, concluído ou cancelado); o sistema não envia o pedido ao fornecedor. A data de emissão/registro e a previsão informada manualmente serão usadas nos indicadores de prazo. O lead time será calculado entre a data registrada do pedido e as datas reais de recebimento vinculadas às notas.

Essa regra é específica do fluxo de entrada de mercadorias por compras. Não elimina outros movimentos de estoque legítimos já previstos, como ajustes, devoluções ou transferências, que devem possuir seus próprios motivos, permissões e trilhas de auditoria.


## Etapas operacionais do recebimento de mercadorias
O recebimento será iniciado a partir de um pedido de compra existente e da nota fiscal vinculada, sem fluxo de entrada avulsa por compras:
1. Selecionar pedido de compra, unidade destinatária e fornecedor; carregar itens e saldos ainda não recebidos.
2. Registrar documento fiscal e vinculá-lo ao pedido; validar identificação e impedir duplicidade de documento.
3. Conferir fornecedor, unidade, produtos/variantes, quantidades e valores da nota contra o pedido.
4. Registrar conferência física por item: quantidade recebida, aceita, rejeitada/avariada e observações; permitir recebimento parcial.
5. Se houver divergência, manter a linha/quantidade em pendência e bloquear sua entrada até resolução autorizada e auditada.
6. Para itens serializados, registrar cada unidade individualmente e validar duplicidade; para itens por lote, registrar lote/validade quando a categoria exigir.
7. Confirmar recebimento das quantidades conciliadas e aceitas; o módulo inventory cria movimento de entrada idempotente na unidade destinatária e atualiza o saldo correspondente.
8. Atualizar o pedido como parcialmente atendido ou concluído, mantendo quantidades pendentes e histórico de notas/recebimentos.

O registro deverá guardar responsável e data/hora de cada etapa. A entrada física pode ficar em conferência/quarentena quando houver inspeção pendente; só quantidades liberadas ficam disponíveis para venda ou consumo em OS. Detalhes de estoque em docs/15-gestao-de-estoque-movimentacoes-e-rastreabilidade.md.
