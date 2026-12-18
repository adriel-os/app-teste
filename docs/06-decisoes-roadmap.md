# 06 — Decisões, pendências e roadmap

## Decisões alinhadas
- Repositório permanece app-teste; não renomear.
- GitHub: adriel-os/app-teste.
- Projeto Vercel app-teste foi criado/vinculado; primeiro deploy falhou porque o repositório estava vazio.
- Stack: Next.js, TypeScript, shadcn/ui, Tailwind CSS, Supabase/PostgreSQL e Vercel.
- Monólito modular com princípios DDD e Clean Architecture.
- Repository e Adapter para independência de persistência e integrações.
- Segurança e privacidade desde o início.
- Loja pública, área do cliente e painel administrativo.
- Home personalizável pelo painel.
- Painel administrativo modular por áreas funcionais, com módulos separados para clientes, fornecedores, configurações da plataforma e configurações da loja virtual.
- Configurações da loja virtual incluem home, seções, banners, campanhas e aparência.
- UX administrativa moderna e intuitiva, baseada em shadcn/ui com customizações pontuais.
- Componentes e padrões reutilizáveis para reduzir duplicação e manter consistência, sem abstrações artificiais.
- Cliente pode comprar peças avulsas e agendar assistência.
- Produto da vitrine abre página de detalhes com preço, especificações, disponibilidade, entrega/frete e meios de pagamento.
- Frete, transportadoras, composição de preços/parcelamento, checkout e pagamentos terão domínios separados e adapters para provedores externos.
- O painel terá cadastro e configuração de transportadoras e seus serviços; integrações serão habilitadas por adapter/API ou fluxo manual claramente identificado.
- Checkout apresentará itens, descontos, frete e total final; valores e cotação serão validados no servidor e registrados no pedido.
- Pagamento online Pix/cartão é requisito.
- Agendamento configurável por serviço: automático, manual ou híbrido.
- Escopo: peças, acessórios e assistência para patinetes, bicicletas elétricas e scooters; sem venda de veículos novos, aluguel, bicicletas convencionais ou abertura de células de bateria.

## Pendências
- Gateway de pagamento.
- Escolha de provedores/adapters de frete e transportadoras.
- Frete/entrega e retirada: regras comerciais, embalagem, regiões, cotação, etiquetas e rastreio.
- Regras de parcelamento e apresentação das condições do gateway.
- Cancelamento, troca, devolução e reembolso.
- Provedor de notificações.
- Perfis e permissões administrativas.
- Mapa de navegação, arquitetura de informação e permissões por módulo/ação do painel.
- Direção visual, tokens e padrões do design system.
- Regras de cadastro de clientes e veículos.
- Política de privacidade, termos e retenção.
- Identidade visual e conteúdo inicial.
- Serviços, preços, duração e capacidade.
- Orçamento e aprovação de reparos.
- Domínio próprio e estratégia de publicação.

## Roadmap
### Fase 0 — Fundação e preservação
Confirmar Supabase saudável; inspecionar CRM; definir isolamento; revisar Vercel/repositório; criar aplicação; configurar ambientes, lint, typecheck e testes.

### Fase 1 — Identidade e administração
Autenticação, autorização, perfis, shell do painel, navegação modular, design system reutilizável, permissões por módulo/ação e auditoria.

### Fase 2 — Catálogo e estoque
Produtos, categorias, especificações, compatibilidade, fornecedores, cotações e movimentações.

### Fase 3 — Loja pública
Home configurável, busca, categorias, produtos/serviços, conta e veículos.

### Fase 4 — Pedidos e pagamentos
Carrinho, checkout, gateway, webhooks, conciliação e estoque consistente.

### Fase 5 — Agenda e oficina
Serviços, disponibilidade, regras automáticas/manuais/híbridas, ordens de serviço e diagnóstico.

### Fase 6 — Lançamento
Testes de segurança e ponta a ponta, backup/restauração, monitoramento, proteção de borda, revisão LGPD e deploy após homologação.

## Cautelas
- Não alterar CRM sem inspeção e aprovação.
- Não versionar segredos.
- Não presumir compatibilidade técnica.
- Não publicar painel sem autenticação e autorização.
- Não marcar pagamento como aprovado pelo retorno do navegador.
- Não prometer proteção DDoS absoluta.
- Estimativas de estoque e custos são preliminares, não cotações confirmadas.

## Instruções para continuidade por outro agente
1. Ler README e todos os documentos em docs/.
2. Verificar estado real de GitHub, Vercel e Supabase.
3. Preservar o nome app-teste.
4. Não executar DDL antes de inspecionar CRM e propor isolamento.
5. Separar decisões confirmadas de hipóteses e pendências.
6. Fazer alterações pequenas, testáveis e documentadas.


### Nova decisão — origem logística
- A origem do cálculo de frete será obtida do cadastro principal da loja no CRM.
- O cadastro central deverá representar matriz e filiais/unidades, com endereço e CEP próprios.
- A unidade que expede o pedido será usada como origem da cotação; não haverá endereço de origem fixo no código nem duplicação do cadastro no módulo de frete.
- A cotação/pedido guardarão snapshot da unidade e endereço de origem utilizados.

### Pendências relacionadas
- Definir regra de seleção da unidade expedidora: matriz padrão, filial com estoque, proximidade/rota ou escolha operacional.
- Confirmar quais unidades estarão habilitadas para expedição e quais modalidades cada uma poderá oferecer.


### Nova decisão — estoque distribuído e frete mais vantajoso
- Cada matriz/filial terá estoque independente por produto/variante.
- Na cotação, o sistema consultará as unidades com estoque disponível e elegível para expedição.
- Se o mesmo produto estiver em mais de uma unidade, comparar as origens e oferecer a opção de frete mais vantajosa ao cliente.
- Critério inicial: menor custo total de entrega; prazo estimado como critério secundário, sujeito a política configurável e restrições operacionais.
- Avaliar envio de uma unidade ou múltiplas remessas; não dividir automaticamente sem comparar custo/prazo e informar o cliente.
- Reservar estoque por unidade e registrar alocações, remessas e snapshots das cotações/endereço no pedido.


### Nova decisão — checkout único e pedidos internos por unidade
- O cliente realizará uma única compra e uma única ação de pagamento no checkout pelo total consolidado.
- O sistema criará um pedido principal para a experiência comercial e acompanhamento do cliente.
- Serão criados pedidos internos filhos separados por unidade que atenderá/expedirá os itens; cada filho terá itens, estoque, separação, expedição e status próprios.
- O pagamento será centralizado no pedido principal, com alocações internas por pedido-filho; não criar uma cobrança independente para cada filial.
- A estrutura suportará documentos fiscais separados por estabelecimento/pedido-filho, sujeitos à validação contábil/fiscal da operação e dos cadastros de cada unidade.
- A visão do cliente continuará unificada, com detalhamento de remessas e documentos fiscais por unidade quando aplicável.

### Nova decisão — compras de mercadorias dentro do CRM

- Criar fluxo interno de pedido de compra de mercadorias para fornecedores, não limitado a serviços ou despesas.
- Cada unidade/loja cadastrada poderá emitir e acompanhar seus próprios pedidos de compra; a operação começa com uma unidade, mas o modelo será multiunidade.
- O pedido emitido fica em acompanhamento até recebimento e conferência; deve registrar datas de emissão, previsão, entregas parciais e recebimento integral.
- A equipe registra/importa e confere a nota fiscal de entrada correspondente ao pedido, conciliando fornecedor, destinatário, produtos, quantidades e custos.
- Entrada no estoque será vinculada ao recebimento físico conferido e à unidade compradora; emissão do pedido por si só não aumenta estoque.
- Manter histórico de custo negociado e custo efetivo documentado, com despesas e regras de rateio auditáveis.
- Criar indicadores por produto, fornecedor e unidade: custos, quantidades, prazo médio de entrega, atrasos, recebimento no prazo, giro e desempenho de vendas.
- O CRM deve suportar o processo mesmo antes de qualquer integração de compras com Bling. A API e os recursos de compra/nota de entrada do Bling precisam ser validados separadamente.

### Decisão complementar — compras manuais e entrada condicionada

- O módulo de compras é 100% manual e serve como controle interno; não envia pedido automaticamente ao fornecedor e não exige aprovação automatizada.
- A equipe registra o pedido, a data de emissão/registro e a previsão de entrega, e atualiza manualmente o acompanhamento.
- No fluxo de compras, só permitir lançar/conferir nota fiscal de compra e atualizar estoque quando houver pedido de compra interno correspondente e nota vinculada/conferida.
- Bloquear entrada avulsa de mercadorias pelo módulo de compras.
- Movimentar apenas quantidades de itens conciliadas com a nota e aceitas na conferência; permitir atendimento parcial, mantendo saldo pendente.
- Divergências de fornecedor, unidade destinatária, produto, quantidade ou valor bloqueiam a efetivação até resolução autorizada e auditada.
- Movimentos legítimos fora de compras (ajustes, devoluções e transferências) permanecem em fluxos separados.

### Nova decisão — dashboard e rastreamento first-party por produto

- A listagem de produtos terá as ações Editar produto e Ver dashboard.
- O dashboard reunirá dados de compras/aquisição, vendas e comportamento do produto na loja virtual.
- Rastrear visualizações, visitantes/sessões, adições, alterações de quantidade, remoções do carrinho, abandono estimado, checkout e compras concluídas.
- Distinguir visitantes autenticados e visitantes anônimos por identificadores first-party pseudônimos; não identificar nominalmente visitantes anônimos.
- Eventos e agregações serão armazenados no banco próprio da plataforma (PostgreSQL/Supabase), sem dependência de analytics externo como fonte principal.
- Remoção explícita do carrinho, abandono por inatividade e cancelamento de pedido são métricas diferentes.
- Eventos financeiros e transacionais devem vir de confirmação no servidor; eventos de navegação podem ser recebidos por endpoint próprio validado.
- Aplicar minimização, transparência, base legal/consentimento quando exigido, retenção, controle de acesso e direitos LGPD.
- Especificação: docs/11-analytics-proprios-e-rastreamento-de-produtos.

### Nova decisão — cadastro rápido e validação cadastral
- Cadastro direto e acesso/cadastro via Google e Facebook por adapters desacoplados.
- Confirmar e-mail por código de uso único, com expiração e limites de tentativas/reenvios.
- Permitir dados básicos, contatos, CPF, endereço residencial e múltiplos endereços de entrega.
- Validar localmente formato e dígitos do CPF; não realizar consulta oficial de titularidade ou confirmação externa do nome civil.
- Não tratar nome digitado como nome fiscal confirmado sem validação confiável; validar exigências fiscais com contador/provedor.
- Não presumir que login social fornece CPF ou endereço.
- Proteger dados pessoais, tokens e códigos com mascaramento, controle de acesso, auditoria e cuidados LGPD.
- Especificação: docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

### Correção de decisão — validação de nome e CPF sem confirmação oficial
- Não implementar consulta oficial de titularidade do CPF nem confirmação externa do nome civil.
- Campo nome completo obrigatório, não vazio e com pelo menos duas palavras.
- Aplicar blacklist de nomes proibidos, administrável por equipe autorizada no painel e com auditoria.
- Normalizar caixa, acentos e espaços para comparação; inicialmente comparar o nome completo com entradas ativas, evitando bloqueio por palavra isolada sem decisão administrativa explícita.
- CPF terá somente validação local de formato e dígitos verificadores.
- A blacklist não comprova identidade nem garante que o nome digitado corresponda ao nome civil oficial; não apresentar o cadastro como oficialmente verificado.
- Detalhes revisados em docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

### Decisão de escopo — cadastro manual no MVP e plugins sociais futuros
- No MVP, implementar somente cadastro manual de clientes diretamente na plataforma.
- Google e Facebook ficam fora do MVP, sem opções visíveis ao cliente e sem fluxos OAuth ativos.
- Na configuração geral do módulo de clientes haverá uma seção de integrações de cadastro/autenticação com controles individuais para Google e Facebook.
- Ambos os plugins devem iniciar desabilitados por padrão; somente administrador autorizado poderá habilitá-los futuramente após configuração segura de credenciais/callbacks e teste.
- Quando desabilitado, o provedor não pode iniciar autenticação nem aparecer na loja. Desativar impede novos fluxos.
- Manter arquitetura preparada para adapters, sem obrigar a implementação dos provedores sociais no MVP.
- Especificação: docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.


### Nova decisão — wizard de cadastro de catálogo, atributos por categoria e mídia
- A criação de novos itens no painel começará por wizard com escolha explícita: peça, produto físico (objeto) ou serviço.
- Cada tipo terá formulário, validações e campos próprios; serviço não será tratado como mercadoria de estoque.
- A categoria selecionada carrega atributos técnicos padrão; administrador autorizado pode adicionar, configurar, reordenar e desassociar atributos sem apagar valores históricos.
- Campos estruturais como fornecedor, origem, SKU e número de série mantêm modelagem própria; serialização é por unidade física quando aplicável.
- Produtos e serviços poderão ter galeria de imagens, manuais/PDFs e vídeos/tutoriais, com visibilidade pública ou interna e controles de upload.
- Especificação: docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


### Decisão aprovada — rastreabilidade individual por número de série
- Controlar o número de série de cada unidade física nas categorias em que a rastreabilidade for relevante.
- Categorias iniciais contempladas: baterias completas e motores, conforme aplicabilidade e existência de serial do fabricante.
- No recebimento, registrar cada unidade; na venda, transferência ou consumo em ordem de serviço, identificar a unidade exata e manter histórico de origem, localização e destino.
- Número ausente/ilegível será tratado por exceção autorizada e auditada; não inventar serial do fabricante.
- A regra será configurável por categoria, sem exigir serialização de todo o catálogo.
- Especificação: docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


### Nova especificação — gestão de estoque, movimentações e rastreabilidade
- Estoque independente por unidade, produto e variante; distinguir físico, reservado, bloqueado, disponível e em trânsito.
- Toda alteração será registrada por movimento auditável; não editar saldos diretamente e não permitir saldo negativo no comportamento inicial.
- Recebimentos por compras exigem pedido interno, nota fiscal vinculada/conferida e recebimento físico aceito; parciais e divergências terão controle próprio.
- Reservas de checkout serão temporárias, atômicas e idempotentes; liberações e baixas serão ligadas ao pedido principal e pedidos-filhos.
- Transferências terão expedição, trânsito e conferência no destino; diferenças ficam pendentes e auditadas.
- Vendas e ordens de serviço registrarão baixas vinculadas ao pedido/OS; consumo em OS identifica peças e unidades serializadas utilizadas.
- Ajustes, inventários, devoluções, perdas e quarentena terão fluxos separados, motivos e permissões.
- Especificação: docs/15-gestao-de-estoque-movimentacoes-e-rastreabilidade.md.


### Decisão — árvore de categorias em tabela auto-referenciada
- Categorias e subcategorias usarão uma única tabela Category, com `parent_category_id` apontando para `Category.id`; raiz terá pai nulo.
- Suportar vários níveis, ordenação de irmãs e operações administrativas para criar, mover, reordenar e arquivar categorias.
- Impedir autorreferência e ciclos indiretos no servidor.
- Atributos serão associados por CategoryAttribute e herdados de todos os ancestrais; subcategorias poderão acrescentar atributos específicos e ajustar configurações permitidas sem reinterpretar ou apagar valores históricos.
- Especificação: docs/16-categorias-hierarquicas-e-atributos-herdados.md.


### Decisão — bootstrap de primeiro acesso e reinicialização controlada
- Primeiro acesso executará wizard para dados da loja e criação do primeiro administrador proprietário, com senha gerida exclusivamente pelo Supabase Auth.
- Bootstrap carregará taxonomia inicial hierárquica e produtos demonstrativos identificados, em rascunho, não vendáveis e sem preço/estoque fictício.
- Estado completed persistido no banco bloqueia nova execução em acessos e deploys normais; seeds serão versionados e idempotentes.
- Reabertura será possível somente por ação explícita no painel administrativo, exclusiva do proprietário, com reautenticação, MFA, backup, confirmação reforçada e auditoria.
- Reabrir o assistente preserva dados operacionais por padrão; limpeza total será ação separada, desabilitada no MVP.
- Especificação: docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


### Decisão — modos configuráveis de reinicialização da plataforma
- A cada solicitação, o proprietário escolhe entre reabrir o bootstrap preservando os dados ou reinicialização completa com apagamento do escopo confirmado.
- A reinicialização completa só pode prosseguir após backup integral armazenado fora do banco/projeto a apagar, verificação de integridade e possibilidade de restauração; falha ou ausência de backup bloqueia a limpeza.
- Após limpeza completa bem-sucedida, o estado do bootstrap volta a pending e o acesso ao endereço principal da plataforma apresenta novamente o wizard.
- A operação exige proprietário, reautenticação, MFA, modo de manutenção, confirmação reforçada e auditoria. Backup e limpeza nunca são implícitos.
- Especificação: docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


### Decisão — proteção reforçada contra ataque ao recurso de reinicialização
- Reinicialização completa prefere solicitante e aprovador distintos em contas independentes; quando houver apenas um administrador, aplicar o fluxo excepcional de código temporário por e-mail verificado, com MFA, reautenticação e janela de espera, conforme documentado.
- Exigir MFA resistente a phishing, reautenticação em cada etapa, aprovação vinculada a ambiente/escopo/backup e janela de espera configurável (recomendação inicial de 24 horas) com notificação e cancelamento.
- Execução destrutiva isolada em worker dedicado, credenciais efêmeras e privilégio mínimo; credenciais do reset não podem apagar o backup externo.
- Backup criptografado, separado do ambiente alvo, versionado e imutável quando suportado; auditoria append-only fora do banco alvo e alertas independentes.
- Falha ou incerteza em identidade, MFA, aprovação, espera, backup, auditoria ou ambiente bloqueia a limpeza.
- Especificação: docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


### Decisão — fluxo excepcional de e-mail quando houver administrador único
- Se houver apenas uma conta administrativa, permitir confirmação adicional por código temporário enviado ao e-mail previamente verificado do proprietário, em vez de exigir um segundo usuário inexistente.
- O código não será senha: será de uso único, validade máxima de 10 minutos, vinculado à solicitação/ambiente/escopo/backup, armazenado somente como hash e nunca registrado em logs.
- Reautenticação e MFA resistente a phishing continuam obrigatórios; código por e-mail não autoriza sozinho a reinicialização.
- Manter janela de espera recomendada de 24 horas, notificações independentes, cancelamento, rate limit e bloqueio por suspeita/falha.
- Esse fluxo é exceção com garantia inferior à aprovação por duas pessoas; aprovação dupla permanece preferencial quando houver segundo administrador de segurança.
- Especificação: docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


### Decisão aprovada — checkout como visitante no MVP
- Permitir que o cliente conclua uma compra sem criar conta ou senha.
- Login de cliente existente é opcional e serve para recuperar dados/endereço, sem bloquear checkout.
- Oferecer criação de conta após a compra, também opcional.
- Coletar no checkout os dados mínimos necessários à operação, entrega e emissão fiscal, com validações definidas no domínio de clientes.
- Preservar pedido e acesso de acompanhamento por meio seguro (por exemplo, link/token de acompanhamento com expiração e proteção contra enumeração), sem expor dados pessoais.
- Especificação: docs/13-jornada-navegacao-loja-checkout.md.

### Decisão prioritária — versionamento coordenado de código, releases e migrations

- **Prioridade de fundação (P0):** implementar rastreabilidade e compatibilidade entre cada release do código e o estado do banco de dados antes de habilitar deploys automatizados de produção.
- Cada deploy deve registrar versão do aplicativo/release, SHA do commit Git, ambiente/schema de destino e última migration aplicada naquele schema.
- Manter um único projeto Supabase com schemas isolados por ambiente: `app_dev` para Development, `app_staging` para Preview/Staging e `public` para Production. Auth e Storage são recursos compartilhados do projeto; não presumir isolamento entre eles.
- Criar a tabela `system_configuration` em cada schema, com uma linha identificando o ambiente e, no mínimo: `environment`, `release_version`, `git_commit_sha`, `last_migration_version`, `app_updated_at`, `database_updated_at` e `updated_at`.
- `app_updated_at` registra quando a versão do código foi efetivamente publicada naquele ambiente; `database_updated_at` registra quando a última migration daquele schema terminou com sucesso. `updated_at` registra a última atualização da linha de configuração.
- A linha de configuração deve ser atualizada pelo pipeline/runner confiável, nunca pelo navegador ou por usuário comum. Não armazenar segredos nessa tabela.
- A execução e o histórico de migrations devem ser independentes por schema. O pipeline deverá identificar o destino, comparar migrations versionadas no repositório com o histórico daquele schema, aplicar somente as pendentes e validar o resultado.
- Não presumir que o histórico padrão do Supabase CLI, isoladamente, controla três schemas-alvo. Antes da implementação, definir e testar um runner compatível com a estratégia de schemas, mantendo registro por `(schema, migration_version)` e evitando reaplicação ou divergência.
- Toda migration deve ser versionada no Git, imutável após aplicação em qualquer ambiente compartilhado; correções devem ser feitas por nova migration. Cada migration deve ser revisada e testada antes de avançar para staging e produção.
- O deploy deve seguir a ordem segura: validar commit e migrations → aplicar migrations pendentes no schema de destino → verificar sucesso e atualizar metadados de banco → publicar/ativar código compatível → registrar versão e horário do deploy. Quando a estratégia exigir publicação coordenada, usar janela/etapas que impeçam código novo de operar contra schema incompatível.
- Adotar Expand and Contract para alterações incompatíveis: expandir schema mantendo compatibilidade, migrar dados, publicar código compatível, validar e só então remover estruturas antigas em migration posterior.
- Rollback de código não reverte automaticamente o banco. Toda alteração destrutiva exige plano de recuperação/backup, aprovação explícita e procedimento de restauração ou migration compensatória.
- Bloquear promoção para produção quando migration falhar, quando o estado registrado divergir do histórico real, quando a versão do código não for compatível ou quando a identidade do ambiente/schema não puder ser comprovada.
- A tabela de configuração é um resumo operacional da versão atual; o histórico completo e imutável das migrations continua sendo mantido separadamente para auditoria.

**Critério de aceite:** em qualquer ambiente, deve ser possível consultar sem ambiguidade a versão/release implantada, o commit Git, a última migration concluída e as datas/horas independentes da atualização do aplicativo e do banco.

Especificação: `docs/18-versionamento-de-releases-e-migrations.md`.
