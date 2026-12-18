# 05 — Loja virtual, clientes, serviços e agendamento

## Home personalizável
A home será vitrine pública editável pelo painel, sem alterar código:
- Banners e campanhas.
- Categorias de peças e acessórios.
- Produtos em destaque.
- Serviços oferecidos.
- Chamadas para comprar e agendar.
- Endereço, horário e contato.
- Seções ativáveis, reordenáveis e editáveis.
Separar rascunho/publicado, com validação e permissões.

## Catálogo e compra
Busca, filtros, páginas de produto, fotos, preço, disponibilidade e especificações. Exibir compatibilidade somente quando confirmada. Carrinho e checkout. Compra de peças avulsas deve funcionar independentemente de agendamento.

## Pagamentos
Pagamento online com Pix e cartão confirmado como requisito. Provedor ainda não escolhido. Suportar estados pendente, aprovado, recusado, expirado, cancelado e estornado conforme o gateway. Confirmação por webhook verificado no servidor, idempotência e conciliação. Não armazenar dados completos do cartão nem CVV.

## Conta do cliente
Cadastro/login, dados e endereços, veículos, pedidos, pagamentos, solicitações e histórico. Garantir que cada cliente veja apenas seus registros.

## Serviços e agenda
Cada serviço terá descrição, preço fixo ou estimado, duração, requisitos, tipos de veículo aceitos e política de agendamento.

O comportamento será configurável no painel e poderá variar por serviço:
1. Confirmação automática se houver disponibilidade.
2. Aprovação manual pela equipe.
3. Modelo híbrido, combinando os dois.

Configurações: dias/horários, duração, intervalos, capacidade simultânea, antecedência mínima/máxima, bloqueios, feriados, férias e regras de cancelamento/remarcação.

Disponibilidade calculada no servidor e protegida contra reservas concorrentes; não confiar somente no calendário do navegador.

## Fluxo
1. Cliente escolhe serviço.
2. Seleciona/informa veículo.
3. Consulta horários.
4. Escolhe horário e envia solicitação.
5. Sistema confirma ou deixa pendente conforme configuração.
6. Cliente recebe atualização.
7. Equipe acompanha e converte atendimento em ordem de serviço.

## Integração operacional
Pedidos e ordens de serviço compartilham estoque. Peças podem ser reservadas para pedido ou serviço; baixas e devoluções mantêm histórico. Agenda deve respeitar capacidade real da oficina.


## Página de detalhes do produto
Ao clicar em um produto/oferta da vitrine, abrir uma página dedicada de detalhes com imagens, nome, descrição, preço, disponibilidade, especificações técnicas, compatibilidade confirmada, condições comerciais e chamada para compra. A página deve permitir informar CEP ou selecionar endereço salvo para consultar entrega.

## Frete, transportadoras e total do pedido
O cliente consulta opções de entrega com preço e prazo estimado. A cotação considera destino e dados reais do pacote (peso e dimensões), além dos parâmetros exigidos pela transportadora. Exibir transportadora/serviço, custo e prazo; deixar claro quando a informação for estimada. O checkout mostra resumo dos produtos, descontos, frete e total final antes da confirmação. Validar a cotação novamente no servidor e registrar um snapshot no pedido. Se o provedor estiver indisponível, informar a indisponibilidade e oferecer somente alternativas efetivamente configuradas, como retirada ou cotação manual, se habilitadas.

O painel terá cadastro próprio de transportadoras e serviços, com configuração de integração, modalidades e status. A existência do cadastro não garante integração: cada serviço externo exige adapter específico ou operação manual identificada.

## Pagamento e parcelamento na página do produto/checkout
Exibir meios de pagamento habilitados (Pix e cartão, conforme requisito já definido) e condições de parcelamento efetivamente retornadas pelo gateway ou configuradas e validadas para o provedor. Informar número de parcelas, valor por parcela e juros quando houver. A página de produto pode apresentar condições indicativas; o checkout confirma os valores finais. Não inventar parcelamento nem juros. Não armazenar número completo do cartão ou CVV.

## Composição do valor final
O servidor calcula e valida preço dos itens, descontos, frete e total. O navegador apenas apresenta a cotação e o resumo recebidos; nunca é fonte confiável para preço, frete, estoque ou status de pagamento.


## Origem do frete baseada no cadastro da loja no CRM
A origem das cotações será obtida do cadastro principal da loja no CRM, que manterá matriz e filiais. A unidade que efetivamente separa/expede o pedido será a origem logística. O sistema buscará seu endereço e CEP no cadastro, sem exigir que o cliente informe a origem e sem fixar o endereço da loja no código.

A unidade de expedição deverá estar ativa e habilitada para expedir. A política para selecionar a unidade (matriz por padrão, filial mais adequada, disponibilidade de estoque ou escolha operacional) será configurável e ainda precisa ser definida. A cotação e o pedido guardarão snapshot da unidade e endereço de origem usados, para manter o histórico mesmo após alterações cadastrais.


## Estoque em matriz e filiais e escolha do melhor frete
Cada matriz/filial terá estoque independente por produto. Ao consultar o frete ou fechar o pedido, o sistema identificará em quais unidades cada item está realmente disponível e poderá ser expedido.

Se o mesmo produto existir em duas ou mais unidades, o sistema comparará as opções de origem e oferecerá ao cliente a alternativa de entrega mais vantajosa. A regra inicial será priorizar o menor custo total de frete para o carrinho, considerando prazo estimado como critério secundário, sem ignorar cobertura, disponibilidade, dimensões/peso, restrições e viabilidade operacional. A política poderá ser ajustada para equilibrar preço e prazo.

Quando todos os itens puderem sair de uma única unidade, essa opção será comparada com alternativas de atendimento. Se produtos estiverem em unidades diferentes, o sistema poderá avaliar consolidar em uma unidade (quando houver transferência viável) ou dividir em remessas separadas. A divisão só será escolhida se o custo e o prazo combinados forem melhores ou se for necessária por disponibilidade, e deverá ser explicada no checkout. O cliente verá o valor final do frete e o prazo estimado antes de confirmar.

O estoque será reservado por unidade e por item de forma segura no servidor. Se a disponibilidade ou a cotação mudar antes da confirmação, o checkout recalculará e apresentará qualquer diferença ao cliente antes de concluir a compra.

## Jornada de navegação e checkout otimizado
A loja pública seguirá uma jornada contínua: Home → busca/categoria → resultados → detalhe do produto → drawer de carrinho → carrinho/revisão → identificação → entrega → pagamento → confirmação. O cliente poderá navegar, pesquisar, adicionar ao carrinho e concluir a compra como visitante, sem criar conta ou senha. **A compra como visitante está aprovada para o MVP.** Clientes existentes poderão entrar opcionalmente para reutilizar dados e endereços; novos compradores poderão criar uma conta depois da compra, também opcionalmente. Busca e carrinho permanecem acessíveis; voltar preserva consulta, filtros, posição e itens sempre que possível. A página de produto apresenta compatibilidade confirmada, alternativas, complementos e itens vistos recentemente sem bloquear a compra. Após adicionar ao carrinho, abrir painel lateral com ações para continuar comprando ou finalizar. O checkout reutiliza dados quando disponíveis, mantém o estado e apresenta um único pedido/pagamento consolidado. O formulário de visitante coleta os dados necessários à operação e às obrigações aplicáveis, sem impor criação de credenciais. Meta de UX: cerca de 6–7 ações para cliente recorrente com dados salvos e 7–8 para primeiro pedido, além do preenchimento de dados. Detalhamento em docs/13-jornada-navegacao-loja-checkout.md.
