# 01 — Visão do produto e regras de negócio

## Objetivo
Construir uma plataforma integrada para uma loja/oficina em Fortaleza, CE, especializada em peças, acessórios e assistência técnica de mobilidade elétrica. A plataforma atenderá a operação interna e o relacionamento/transações com clientes pela internet.

## Escopo comercial
- Venda de peças e acessórios para patinetes elétricos, bicicletas elétricas e scooters elétricas.
- Assistência técnica desses veículos.
- Atendimento a marcas conhecidas e modelos genéricos/importados, inclusive os vendidos em marketplaces.
- Não vender veículos novos na fase inicial.
- Não alugar veículos.
- Não atender bicicletas convencionais.
- Não abrir nem recuperar células de baterias; somente troca de conjunto completo e componentes periféricos, com destinação segura.

Marcas citadas como referências, não como ranking ou lista fechada: Xiaomi, Segway/Ninebot, Two Dogs, Foston, Atrio, Caloi, Oggi, Duos, Sense, Shineray, VMoto e modelos genéricos chineses.

## Catálogo técnico
Organizar por tipo de componente, especificação e compatibilidade, não apenas por marca. Peças padronizadas podem servir a vários modelos quando a compatibilidade for confirmada. Displays, controladores, motores, chicotes e baterias exigem validação específica.

Registrar conforme aplicável: tensão, corrente, potência, conectores, pinagem, polaridade, protocolo, dimensões, montagem, sensores, modelos compatíveis confirmados e fonte da confirmação. Não inferir compatibilidade apenas por tensão nominal, aparência ou nome comercial.

## Áreas da plataforma
### Área pública
Home/loja virtual, catálogo pesquisável, páginas de produtos e serviços, carrinho, checkout, cadastro/login, solicitação de serviço, contato, endereço e horários.

### Área do cliente
Dados e endereços, cadastro de veículos, pedidos, pagamentos, agendamentos e histórico de serviços.

### Área administrativa
A área administrativa será modular, com módulos separados para clientes, fornecedores, catálogo/produtos, estoque, veículos, serviços, agenda, ordens de serviço, pedidos, pagamentos, conteúdo e configurações. As configurações da loja virtual terão módulo próprio, incluindo edição da home, seções, banners, campanhas e aparência. A experiência será moderna, intuitiva e não monótona, com componentes reutilizáveis e customizações pontuais quando agregarem valor. Detalhes em docs/07-ux-ui-painel-administrativo.md.

## Estoque e operação
Vendas online e consumo de peças em ordens de serviço devem compartilhar a mesma fonte de estoque. Controlar reservas, baixas, devoluções e ajustes com histórico. Estoque inicial estimado em R$ 12.000, sujeito a cotações. Baterias e motores completos preferencialmente sob encomenda no início.

## Preços
Foi considerada hipótese inicial de acréscimo de 30% sobre custo: preço = custo × 1,30. Isso equivale a margem bruta de 23,08% sobre a receita, antes de despesas e tributos. A regra deve ser configurável, não fixa.

## Experiência
O cliente deve conseguir explorar produtos, comprar peças avulsas e agendar assistência em uma experiência coerente. A equipe administra tudo em um painel integrado.


## Experiência de compra e logística
Ao selecionar um produto na vitrine, o cliente acessará uma página de detalhes com imagens, descrição, especificações, compatibilidade confirmada, preço, disponibilidade, opções de pagamento e cálculo de frete. O checkout apresentará o resumo dos itens, frete, descontos aplicáveis e total final antes da confirmação. O cliente poderá consultar opções de entrega/transportadora, prazo e custo conforme CEP/endereço e características do pacote. A plataforma terá módulos próprios para frete, transportadoras, cálculo de preços e pagamentos, desacoplados de provedores específicos.

## Compras de mercadorias e reposição de estoque

A área administrativa terá um fluxo de compras de mercadorias dentro do próprio CRM. Cada unidade cadastrada poderá emitir pedidos de compra para fornecedores, acompanhar previsão e prazo de entrega, registrar recebimentos parciais ou totais e lançar/conferir a nota fiscal de entrada correspondente. O estoque só será movimentado conforme recebimento físico conferido e política operacional/fiscal configurada, nunca apenas pela emissão do pedido.

O histórico permitirá medir prazo entre emissão do pedido e chegada da mercadoria, acompanhar custos de aquisição, fornecedores e desempenho por produto. O modelo começa com uma unidade, mas deverá suportar múltiplas lojas/unidades. Detalhamento em docs/10-compras-de-mercadorias-e-desempenho.md.

## Regra de controle manual de compras e entrada fiscal

O pedido de compra será um registro de controle interno, preenchido e acompanhado manualmente pela equipe; a plataforma não enviará pedidos automaticamente aos fornecedores nem exigirá um fluxo de aprovação automatizado. No módulo de compras, a entrada da nota fiscal de compra e a atualização do estoque somente poderão ocorrer quando houver um pedido de compra interno correspondente e a nota estiver vinculada e conferida contra ele. Não será permitida entrada avulsa de mercadoria por esse fluxo. Recebimentos parciais e notas que atendam parcialmente o pedido deverão manter o saldo pendente e histórico. Detalhes em docs/10-compras-de-mercadorias-e-desempenho.md.

## Dashboard e rastreamento próprio por produto

Na listagem administrativa de produtos, cada registro terá as ações **Editar produto** e **Ver dashboard**. O dashboard apresentará dados de compras, custos, vendas e comportamento na loja: visualizações, visitantes/sessões, adições e remoções do carrinho, abandono estimado, checkout e compras concluídas. Deve separar visitantes autenticados e anônimos, sem identificar nominalmente visitantes anônimos.

O rastreamento será first-party e armazenado no banco de dados da própria plataforma. Não dependerá de analytics externo como fonte principal. Remoção explícita de item, abandono de carrinho e cancelamento de pedido serão métricas diferentes. A coleta respeitará privacidade, LGPD, minimização de dados, retenção e permissões. Detalhamento em docs/11-analytics-proprios-e-rastreamento-de-produtos.

## Cadastro rápido e identidade do cliente
No MVP, a loja permitirá somente cadastro manual diretamente na plataforma. O cliente poderá informar dados básicos, contatos, CPF, endereço residencial e um ou mais endereços de entrega. Login social por Google e Facebook ficará para etapa posterior e será controlado por plugins individuais nas configurações gerais do módulo de clientes, ambos desabilitados por padrão.

A validação de CPF terá duas etapas distintas: formato/dígitos verificadores e confirmação de titularidade/nome civil por fonte autorizada, quando disponível. Dígitos válidos não comprovam identidade. Nome digitado não será tratado como nome fiscal oficialmente confirmado sem validação confiável. As regras fiscais para CPF em cada operação serão validadas com contador/provedor fiscal. Google/Facebook não serão presumidos como fontes de CPF ou endereço. Detalhes em docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

## Regra de nome completo e CPF no cadastro
O campo de nome completo será obrigatório, não poderá ficar vazio e deverá conter pelo menos duas palavras. O cadastro aplicará uma blacklist administrável de nomes proibidos, com comparação normalizada para evitar contorno por maiúsculas/minúsculas, acentos ou espaços excedentes. A equipe autorizada poderá manter essa lista no painel, com auditoria. O CPF terá validação local de formato e dígitos verificadores; não haverá consulta oficial de titularidade. A blacklist impede apenas os nomes cadastrados como proibidos: não comprova identidade nem garante correspondência com o nome civil oficial. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.
## Escopo de cadastro no MVP e plugins sociais futuros
No MVP, o cliente terá somente cadastro manual diretamente na plataforma. As opções Google e Facebook ficam para uma etapa posterior. A configuração geral do módulo de clientes terá uma área de integrações de cadastro, com plugins individuais Google e Facebook, ambos desabilitados por padrão. Um administrador autorizado poderá habilitá-los futuramente após configurar e testar as credenciais. Enquanto desabilitados, não aparecerão na loja nem aceitarão autenticação. A arquitetura deverá permitir adapters desacoplados sem exigir a implementação dos fluxos sociais no MVP. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

## Jornada de navegação da loja e checkout
A experiência pública será otimizada para que o cliente navegue sem login, encontre produtos por busca/categorias, veja detalhes e recomendações contextuais, adicione ao carrinho por painel lateral e conclua em checkout curto. Busca e carrinho permanecem acessíveis em todas as páginas; voltar preserva contexto e dados. Recomendações incluem itens compatíveis somente quando a compatibilidade estiver confirmada, complementos úteis e alternativas. Metas: 6–7 ações para cliente recorrente com dados salvos e 7–8 para primeiro pedido, além da digitação. **Decisão aprovada para o MVP: permitir checkout como visitante, sem exigir conta ou senha; oferecer criação de conta opcional após a compra.** A política e o momento de confirmação de e-mail permanecem pendentes. Ver docs/13-jornada-navegacao-loja-checkout.md.


## Cadastro de produtos, peças e serviços por wizard
A criação de um novo item no painel começará por um wizard no qual o administrador escolherá explicitamente entre peça, produto físico (objeto) e serviço. O tipo selecionado define o formulário e suas validações; serviços terão cadastro próprio, distinto de mercadorias e peças. A categoria carregará atributos técnicos padrão configuráveis e específicos (por exemplo, motores, baterias, carregadores e controladores), permitindo adicionar ou desassociar atributos sem apagar valores históricos. Fornecedores e números de série terão relações/campos estruturados adequados, não serão tratados indiscriminadamente como atributos livres. Produtos e serviços aceitarão galeria de imagens, manuais e PDFs e vídeos/tutoriais, com controle de visibilidade. Especificação em docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Rastreabilidade individual de unidades serializadas
Será mantido controle por número de série para cada unidade física nas categorias em que isso for relevante. A decisão inicial contempla baterias completas e motores, com possibilidade de configurar outras categorias. O recebimento registra cada unidade; venda ou utilização em ordem de serviço identifica a unidade exata, preservando origem, localização, movimentações e destino. Exceções para número ausente/ilegível exigem autorização e auditoria. Não será uma exigência indiscriminada para todo produto. Ver docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Canais digitais: Web e aplicativos nativos
A plataforma terá quatro superfícies de acesso sobre o mesmo backend: loja Web pública, painel Web administrativo, App Cliente e App Equipe/Admin. Os apps nativos serão desenvolvidos em React Native com Expo, em projetos/builds distintos. O App Cliente permitirá navegar no catálogo, comprar, acompanhar pedidos e acompanhar/agendar serviços e ordens de serviço. O App Equipe/Admin deverá permitir executar todas as ações administrativas aprovadas, com interface adaptada ao celular e as mesmas permissões e trilhas de auditoria do painel Web.

As quatro superfícies reutilizam os mesmos casos de uso e contratos HTTP. Nenhum aplicativo móvel implementará regras independentes de estoque, preço, pagamento, frete, pedido ou assistência. Ver docs/23-auditoria-conceitual-cms-temas-api-e-mobile.md e docs/24-especificacao-implementacao-mobile-react-native.md.

## Home visualmente configurável e navegação global
O administrador terá um editor visual da home, com seções tipadas (vitrines de produtos, produtos por categoria, banners, campanhas, categorias, marcas, serviços, conteúdo editorial, benefícios, FAQ e outros componentes aprovados). Poderá adicionar, configurar, duplicar, ocultar, excluir e reordenar seções, visualizar desktop/tablet/mobile, salvar rascunho, publicar e restaurar versões. Topo/barra de anúncio, cabeçalho, menus e rodapé terão configurações globais próprias, não serão blocos arbitrários misturados ao corpo da página.

As seções serão responsivas por padrão, com layouts predefinidos e campos por breakpoint, sem permitir HTML/CSS/JavaScript livre. Ver documento 23.

## Temas e aparência
O administrador poderá configurar os tokens semânticos de cores da loja separadamente para Light e Dark, com preview, validação de contraste, rascunho, publicação e histórico. Clientes e administradores poderão selecionar Light, Dark ou System como preferência individual. Tema visual da marca e preferência do usuário são configurações distintas. A mesma paleta será consumida pelo Web e pelos apps por meio de tokens compartilhados. Ver documento 23.


## Marketing próprio e inteligência comercial
A plataforma terá módulo administrativo de Marketing para campanhas, links rastreáveis, QR Codes, panfletagem, afiliados, atribuição de pedidos, indicadores de produtos/categorias e relatórios. O analytics first-party distinguirá visitantes anônimos pseudônimos e usuários autenticados, com minimização de eventos e respeito às políticas de privacidade.

Dados brutos serão temporários e consolidados em indicadores diários/mensais. O Admin poderá simular e executar consolidações, reprocessar períodos e expurgar logs vencidos em operação separada, somente após verificação dos agregados. Pedidos, pagamentos, estoque e registros legais nunca serão eliminados por rotinas de analytics. Ver docs/11 e docs/25.
