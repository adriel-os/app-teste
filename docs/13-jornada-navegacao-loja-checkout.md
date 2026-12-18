# 13 — Jornada de navegação da loja e otimização do checkout

## Objetivo
Definir a experiência pública do cliente desde a entrada na loja até a compra concluída, reduzindo atrito, cliques desnecessários e perda de contexto. O cliente poderá navegar e consultar produtos sem autenticar-se; solicitar autenticação/cadastro apenas quando necessário ao checkout ou a recursos da conta. A jornada deve funcionar em desktop e celular.

## Princípios
- Busca e acesso ao carrinho disponíveis em todas as páginas da loja.
- Navegação sem becos sem saída: voltar preserva filtros, busca, rolagem quando viável e estado do carrinho.
- Produto sempre apresenta alternativas relevantes e caminhos claros para continuar comprando.
- Não exigir cadastro antes de permitir explorar catálogo e preços.
- Não repetir dados já informados; reutilizar endereços e contatos salvos.
- Checkout curto, com resumo persistente e validação no servidor.
- Recomendações úteis e contextuais, sem interromper a tarefa principal nem esconder o botão de compra.
- Compatibilidade técnica só pode ser afirmada quando confirmada no cadastro do produto.

## Mapa de telas e jornada principal

### 1. Home / entrada da loja
Elementos:
- Busca em destaque, acessível no cabeçalho.
- Categorias principais (patinetes, bicicletas elétricas, scooters e componentes).
- Destaques/campanhas e produtos populares/recém-adicionados.
- Acesso ao carrinho com contador de itens.
- Acesso à conta/entrar, sem obrigar login para navegar.
- Conteúdo de serviços/oficina separado da compra de peças.

Ações: pesquisar, abrir categoria, abrir produto, abrir carrinho ou acessar conta.

### 2. Busca ou categoria
Apresentar resultados em grade/lista com:
- Nome, foto, preço e disponibilidade.
- Sinalização objetiva de compatibilidade confirmada, quando houver.
- Filtros por tipo, categoria, faixa de preço, marca, especificações e compatibilidade confirmada, conforme dados existentes.
- Ordenação relevante (relevância, preço, novidades).
- Paginação ou carregamento progressivo sem perder filtros.
- Estado sem resultados com sugestões para remover filtros ou tentar termos relacionados.

Ao retornar de um produto, restaurar consulta, filtros e posição anterior.

### 3. Página de detalhes do produto
Hierarquia:
- Imagens, nome, preço, disponibilidade e resumo.
- Especificações técnicas e compatibilidade confirmada, com ressalvas quando não houver confirmação.
- Seletor de variante/quantidade, quando aplicável.
- Consulta de entrega por CEP ou endereço salvo.
- Ação principal "Adicionar ao carrinho".
- Link secundário para tirar dúvidas/contato quando compatibilidade não estiver clara.
- Breadcrumb e ação de voltar aos resultados.

Recomendações na mesma página, sem bloquear a compra:
- "Compatíveis": somente produtos com compatibilidade tecnicamente confirmada para o modelo/variante selecionado.
- "Compre junto": acessórios/complementos úteis e realmente relacionados (ex.: câmara para pneu quando compatível), sem presumir compatibilidade.
- "Alternativas": outros produtos da mesma função/categoria, especialmente quando o item estiver indisponível.
- "Vistos recentemente": histórico local/pseudônimo ou da conta, conforme consentimento e política de privacidade.

As recomendações não devem inventar compatibilidade nem substituir especificações. Não mostrar produtos indisponíveis como opção de compra sem explicar o estado.

### 4. Adicionado ao carrinho — painel lateral
Após adicionar, abrir um drawer/painel lateral sem abandonar a página:
- Confirmação visual do item, variante, quantidade e subtotal.
- Ações claras: "Continuar comprando" e "Ir para o carrinho/Finalizar compra".
- Recomendações pequenas e contextuais, opcionais e não intrusivas.
- Permitir alterar quantidade ou remover item, recalculando no servidor.
- Fechar drawer retorna ao mesmo ponto da página.

O botão de adicionar deve dar feedback imediato e evitar duplicação acidental por clique repetido.

### 5. Carrinho
Página dedicada para revisar todos os itens:
- Alterar quantidades e remover itens.
- Exibir preço, subtotal, disponibilidade e avisos de compatibilidade relevantes.
- Campo de cupom somente se houver campanhas habilitadas.
- Informar que frete será calculado com CEP/endereço.
- Recomendações complementares discretas e opcionais.
- CTA principal "Continuar para entrega e pagamento".
- Continuar comprando retorna à busca/categoria anterior preservada.

Revalidar preço e disponibilidade no servidor; sinalizar alterações antes de avançar.

### 6. Identificação e cadastro no checkout
O MVP terá cadastro manual. No checkout, oferecer:
- Entrar, para clientes existentes.
- Criar cadastro manual, para novos clientes.
- Definir se compra como visitante será permitida antes do lançamento. Recomendação de UX: permitir checkout como visitante com coleta dos dados necessários e oferecer criação de senha/conta ao final, caso as regras operacionais e fiscais permitam; se a empresa optar por conta obrigatória, manter criação de conta inline sem redirecionar para uma jornada separada.

Não pedir login para navegar, pesquisar, ver produto ou adicionar ao carrinho. Se a autenticação for necessária, preservar o carrinho e retornar o cliente ao mesmo passo após entrar/criar conta.

Dados conforme aplicável: nome completo (obrigatório, mínimo duas palavras e blacklist), CPF com validação local, e-mail, telefone e destinatário. A confirmação de e-mail por código será exigida conforme política de cadastro definida. Não exigir repetição de campos já existentes e verificados.

### 7. Entrega
- Selecionar endereço salvo ou cadastrar novo.
- Consultar opções reais de entrega/retirada habilitadas.
- Exibir custo, prazo estimado, quantidade de pacotes e eventuais remessas por unidade.
- Permitir voltar para corrigir endereço sem perder dados.
- Não mostrar preço/prazo inventado quando cotação falhar.
- Checkout revalida cotação, cobertura e estoque no servidor.

### 8. Pagamento e revisão final
Uma única tela/etapa de revisão deve mostrar:
- Itens e quantidades.
- Endereço/destinatário.
- Entrega, pacotes e prazos.
- Descontos, frete e total consolidado.
- Meio de pagamento e condições efetivamente disponíveis.

Cliente seleciona Pix ou cartão conforme meios habilitados e confirma uma única vez. A confirmação do pagamento vem do gateway/webhook verificado no servidor, não do redirecionamento do navegador.

### 9. Confirmação e acompanhamento
Após a criação do pedido, apresentar número, resumo, status do pagamento e próximos passos. Para Pix, exibir instruções/código conforme retorno do gateway e estado pendente até confirmação. Disponibilizar link para acompanhar pedido; cliente autenticado também o encontra na área da conta. Se houver remessas de unidades diferentes, mostrar pacotes e prazos separadamente sob o mesmo pedido principal.

## Quantidade estimada de ações/cliques

As quantidades abaixo são metas de UX, não garantias técnicas. Contam cliques/toques de navegação e confirmação, não teclas digitadas, rolagem ou preenchimento de formulários.

### Cliente recorrente, com conta e endereço salvos
1. Pesquisar ou abrir categoria.
2. Abrir produto nos resultados.
3. Adicionar ao carrinho.
4. Ir para finalizar compra no drawer.
5. Confirmar/selecionar endereço e entrega (pode ser um único passo).
6. Selecionar meio de pagamento e revisar.
7. Confirmar pedido/pagamento.

Meta: aproximadamente 6–7 ações após iniciar a busca, podendo cair para 5–6 com endereço e preferência de entrega já selecionados. A quantidade depende do provedor de pagamento e das validações necessárias.

### Primeiro pedido, cliente novo
1. Pesquisar/abrir categoria.
2. Abrir produto.
3. Adicionar ao carrinho.
4. Ir para checkout.
5. Selecionar criar cadastro ou continuar como visitante, se permitido.
6. Preencher dados pessoais e endereço.
7. Confirmar e-mail por código, se exigido.
8. Escolher entrega.
9. Selecionar pagamento e revisar.
10. Confirmar pedido/pagamento.

Meta: aproximadamente 8–10 ações de navegação/confirmação, além da digitação e validação do formulário. Reduzir para menos etapas agrupando cadastro, endereço e contato no mesmo formulário, sem retirar validações importantes.

### Cliente que já sabe o produto
Busca direta, produto, adicionar, checkout e confirmação podem reduzir o caminho a aproximadamente 5–6 ações com dados salvos.

## Comportamento de voltar e preservar contexto
- Cabeçalho fixo/consistente com busca, conta e carrinho.
- Breadcrumb em categoria e produto.
- Botão voltar na página de produto retorna aos resultados anteriores com filtros e posição preservados.
- Drawer do carrinho fecha sem navegar para longe.
- No checkout, etapas anteriores ficam acessíveis por "Voltar" e os campos preenchidos permanecem salvos temporariamente com segurança.
- Alterar endereço deve recalcular frete; alterar itens pode recalcular disponibilidade e total.
- Se preço, estoque ou frete mudar materialmente, explicar a mudança e pedir confirmação antes de concluir.
- Após autenticação/cadastro, retornar ao checkout no passo em que estava.
- Nunca apagar carrinho por falha de pagamento; permitir tentar novamente ou trocar meio de pagamento.

## Regras para recomendações e itens sugeridos
- Recomendações no produto devem ser contextuais: compatíveis confirmados, complementares e alternativas.
- No carrinho, sugerir poucos complementos relacionados, com botão de adicionar sem sair do carrinho.
- Após compra, apresentar itens úteis para manutenção/uso futuro sem interferir na confirmação.
- Não repetir item já presente no carrinho, salvo indicação explícita de quantidade/estoque.
- Não sugerir produtos incompatíveis ou afirmar compatibilidade sem evidência cadastrada.
- Priorizar relevância e utilidade; limitar a quantidade para não distrair nem atrasar checkout.
- Medir impressões, cliques e conversões das recomendações por analytics first-party, respeitando LGPD e sem misturar impressão com compra efetiva.

## Decisões ainda necessárias antes de fechar o checkout
- Compra como visitante será permitida ou será obrigatória a criação de conta? Recomendação: visitante permitido, com criação de conta opcional ao final, sujeito a validação fiscal/operacional.
- Em que momento a confirmação de e-mail será exigida: antes do pagamento, após pedido ou somente para conta? Definir política de risco e operação.
- Quais métodos de pagamento e formas de entrega/retirada estarão ativos no lançamento.
- Quais recomendações podem ser automáticas com base em compatibilidade confirmada e quais serão configuradas manualmente.

## Critérios de aceite
- Cliente navega e pesquisa sem login.
- Busca e carrinho acessíveis em todas as telas.
- Voltar preserva busca, filtros, posição e carrinho sempre que possível.
- Produto oferece alternativas/complementos relevantes sem afirmações falsas de compatibilidade.
- Adicionar ao carrinho abre painel lateral com opções de continuar ou finalizar.
- Checkout não repete dados e mantém estado após login/validação.
- Total, estoque, frete e pagamento são revalidados no servidor.
- Cliente conclui uma única compra e um único pagamento consolidado, mesmo com remessas por unidade.
- Área do cliente apresenta pedido e remessas de forma unificada.
