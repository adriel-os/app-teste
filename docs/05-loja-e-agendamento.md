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
