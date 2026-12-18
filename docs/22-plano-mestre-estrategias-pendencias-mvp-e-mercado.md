# 22 — Plano Mestre de Estratégias para Fechamento das Pendências

**Status:** Proposta estratégica — não aprovada nem implementada  
**Escopo:** Pendências dos documentos 01–21 e checklist do documento 19  
**Objetivo:** transformar todas as lacunas em frentes de trabalho priorizadas, com decisões, entregáveis, critérios de aceite e dependências, preservando a arquitetura de um único projeto Supabase com três schemas.

> Este documento define estratégia e critérios. Não autoriza criação de schemas, tabelas, roles, grants, secrets, migrations, integrações ou execução de comandos no Supabase/Vercel. Cada mudança operacional continuará exigindo autorização específica.

---

## 1. Premissas imutáveis da arquitetura

### 1.1 Topologia confirmada

Um único projeto Supabase: `app-teste-production`, ref `bndpyabpfpxlrcyjknrv`, região `sa-east-1`.

| Ambiente lógico | Schema PostgreSQL | Finalidade |
|---|---|---|
| DEV | `app_dev` | desenvolvimento e testes de integração |
| STAGING | `app_staging` | homologação e aceite pré-produção |
| PROD | `public` | operação real |

O projeto antigo de CRM permanece independente, intacto e fora do escopo.

### 1.2 Consequência essencial

Schemas diferentes organizam e separam objetos SQL, mas **não equivalem a três projetos Supabase isolados**. Serviços e configurações no nível do projeto podem ser compartilhados. Portanto, cada estratégia deve distinguir:

- **Isolamento por schema:** tabelas, views, funções, sequences, policies, grants e objetos SQL, desde que o acesso e o search path estejam corretamente configurados.
- **Recursos compartilhados do projeto:** Supabase Auth, Storage (buckets e políticas), Edge Functions, configurações de API, provedores OAuth, limites/recursos do projeto, logs, backups e credenciais administrativas. O comportamento exato deve ser verificado na documentação vigente e por PoC.
- **Recursos externos:** Vercel, gateway, transportadoras, ERP/fiscal, e-mail e mensageria; precisam de separação de credenciais, endpoints, contas sandbox/produção e regras de idempotência.

### 1.3 Regras obrigatórias de segurança da topologia

1. Cada aplicação/ambiente deve selecionar explicitamente o schema permitido; nunca depender de `search_path` implícito.
2. O backend deve validar ambiente, schema, projeto Supabase e operação antes de executar SQL.
3. DEV e STAGING não podem escrever em `public`, nem ler dados reais de produção por padrão.
4. Não usar service-role/secret key no navegador. Preferir credenciais de menor privilégio e operações server-side.
5. Não considerar RLS substituto de grants, nem grants substitutos de RLS.
6. Credenciais e variáveis de ambiente devem ser separadas por alvo sempre que o serviço permitir. Se o serviço só oferecer uma configuração global por projeto, documentar o risco e aplicar uma alternativa segura; não fingir isolamento.
7. Dados de DEV/STAGING serão sintéticos ou anonimizados. Não copiar dados pessoais reais para os schemas não produtivos sem avaliação jurídica, base adequada e controles aprovados.
8. Migrations serão arquivos SQL imutáveis no GitHub. O registro de execução será individual por schema.
9. A restauração de backup pode afetar o projeto inteiro, e não apenas um schema. Nenhuma recuperação será executada sem plano de impacto e autorização.
10. Qualquer incerteza sobre isolamento será considerada bloqueadora para liberar o ambiente afetado.

---

## 2. Estratégia de execução geral

Trabalhar em ondas, fechando primeiro os riscos estruturais e depois as jornadas de negócio. Não iniciar desenvolvimento amplo de módulos enquanto os contratos de dados, segurança e regras centrais ainda estiverem indefinidos.

### Onda 0 — Decisões e inventário

- Confirmar formalmente este plano e o documento 21.
- Inventariar configurações atuais do Supabase, Vercel, GitHub e integrações, sem alterar recursos.
- Construir matriz ambiente × aplicação × schema × Auth × Storage × Edge Functions × secrets × integrações.
- Registrar riscos, responsáveis, decisões pendentes e evidências.
- Consultar documentação oficial vigente antes de escolher ferramentas, planos ou limites.

**Saída:** inventário validado, decisões registradas e nenhum recurso remoto alterado.

### Onda 1 — Fundação técnica e governança (P0)

- Concluir PoC de migrations (docs 20 e 21).
- Definir runner, ledger por schema, lock, checksum e allowlist.
- Definir branches, proteção, CI/CD, variáveis e promoção.
- Definir rastreabilidade entre release, commit, migration e schema.
- Definir backup, restauração, RPO/RTO e resposta a incidentes.
- Validar que o isolamento por schema realmente impede acesso cruzado.

**Saída:** pipeline reproduzível em ambiente de teste, com evidências e sem DDL de negócio em `public`.

### Onda 2 — Segurança, privacidade e modelo (P0)

- Aprovar papéis e matriz de permissões.
- Definir RLS e grants por schema/tabela.
- Definir identidade, sessão e MFA de equipe.
- Definir auditoria, retenção e LGPD.
- Aprovar modelo lógico, dicionário e diagrama de dados.
- Revisar riscos dos serviços compartilhados.

**Saída:** modelo e controles de segurança aprovados antes das tabelas de negócio.

### Onda 3 — Operação e regras do MVP (P0)

- Fechar pagamentos, preços, checkout, frete, pedidos e devoluções.
- Fechar regras fiscais com contador/provedor competente.
- Fechar ciclo de assistência, equipamentos, orçamento e garantia.
- Fechar estoque, compras, serialização e unidades.
- Definir integrações essenciais e contingência manual.

**Saída:** jornadas e regras operacionais testáveis, sem ambiguidades críticas.

### Onda 4 — Experiência e validação (P0/P1)

- Aprovar sitemap, protótipos, design system e formulários.
- Executar testes unitários, integração, RLS, contrato e E2E.
- Homologar em STAGING.
- Medir desempenho, acessibilidade, segurança e usabilidade.
- Registrar aceite formal do MVP.

**Saída:** MVP homologado, com defeitos críticos resolvidos.

### Onda 5 — Publicação e operação assistida (P0/P1)

- Confirmar domínio, produção, monitoramento e alertas.
- Fazer checklist de lançamento e plano de reversão de aplicação.
- Fazer teste de restauração e simulado de incidente.
- Publicar com aprovação formal.
- Operar com acompanhamento intensivo e revisão de métricas.

**Saída:** operação controlada, monitorada e com responsáveis definidos.

---

## 3. Estratégias por frente do checklist

## 3.1 Arquitetura, ambientes e migrations — P0

### Estratégia

1. Concluir a PoC do documento 21 antes de criar tabelas de negócio.
2. Validar a CLI Supabase e seu comportamento real com schemas não padrão. Não presumir que o histórico nativo seja independente por schema.
3. Se o histórico nativo não satisfizer o requisito, usar runner complementar com ledger por schema, lock transacional/advisory lock, checksum SHA-256 e allowlist explícita.
4. O runner deve exigir correspondência simultânea de project ref, ambiente lógico e schema permitido. Qualquer divergência encerra a execução (*fail closed*).
5. O artefato SQL promovido deve ser o mesmo entre DEV, STAGING e PROD; não editar migration entre ambientes.
6. Fazer promoção DEV → STAGING → PROD com gates de aprovação. Para PROD, exigir aprovação explícita e janela controlada.
7. Usar estratégia expand-and-contract para mudanças incompatíveis; rollback de aplicação não significa rollback do banco.
8. Manter ledger por schema, mas também um manifesto global de release que relacione commit, migration, checksum, destino, aprovadores e resultado.
9. Proibir DDL manual em produção. Correções emergenciais também devem virar migration versionada e revisada.

### Entregáveis e aceite

- Diagrama de ambientes e matriz de recursos compartilhados.
- PoC aprovada conforme doc 21.
- Runner com testes negativos: schema/ref errados, checksum alterado, concorrência, falha parcial, reexecução e permissão insuficiente.
- Evidência de que DEV/STAGING não alteram `public`.
- Registro auditável de cada execução.

## 3.2 Releases, GitHub, Vercel e CI/CD — P0

### Estratégia

- Manter GitHub como fonte oficial de código, SQL, decisões e histórico.
- Adotar branches protegidas: desenvolvimento em branch de trabalho, integração em `staging` e produção em `main`; formalizar a convenção antes de configurar.
- Pull request obrigatório para branches protegidas; exigir lint, typecheck, testes, análise de dependências, verificações de migrations e revisão humana.
- Usar Vercel Development para desenvolvimento local, Preview para homologação e Production para `main`, respeitando os limites do plano contratado.
- Filtrar variáveis de Preview por branch quando suportado e testar que Preview aponta exclusivamente para `app_staging`.
- Produção deve apontar exclusivamente para `public`.
- Registrar release version, commit SHA, schema, versão do ledger e horário de deploy.
- Nunca incluir valores de secrets em logs, commits, issues ou documentação.
- Definir rotação, revogação e resposta a vazamento de credenciais.
- Antes de depender de um recurso de plano, verificar disponibilidade e custo atual.

### Aceite

Deploy Preview e Production reproduzíveis; promoção controlada; secrets não expostos; evidência do destino correto; rollback da aplicação testado sem presumir reversão do banco.

## 3.3 Backup, continuidade e recuperação — P0

### Estratégia

- Definir RPO/RTO por criticidade com base na operação e no custo aceitável.
- Confirmar retenção, escopo e recursos reais de backup do plano Supabase contratado.
- Avaliar backup lógico independente e exportação de dados essenciais.
- Documentar que a recuperação de um projeto compartilhado pode afetar os três schemas.
- Preparar procedimento de restauração em projeto isolado/ambiente de recuperação, sem sobrescrever produção.
- Criar checklist de consistência pós-restauração: ledger, dados, constraints, RLS, integrações, Auth e Storage.
- Testar restauração periodicamente e registrar tempo real, perdas e divergências.
- Não tratar backup como válido sem teste de restauração.

### Aceite

RPO/RTO aprovados, inventário de backups, procedimento testado e evidência de reconciliação.

## 3.4 Segurança, papéis e autorização — P0

### Estratégia

- Definir papéis mínimos do MVP: visitante, cliente, atendente, técnico, gerente e administrador, confirmando se todos são necessários.
- Montar matriz papel × módulo × ação × unidade/escopo.
- Separar autenticação de autorização. Não confiar em campos controláveis pelo usuário para conceder privilégios.
- Manter autorização sensível no servidor e no banco.
- Aplicar menor privilégio em grants por schema e por objeto.
- Ativar RLS em tabelas expostas; criar políticas explícitas para SELECT, INSERT, UPDATE e DELETE conforme o caso.
- Para UPDATE, validar leitura necessária e condições USING/WITH CHECK.
- Revisar views, funções, triggers e SECURITY DEFINER; evitar funções privilegiadas quando não forem indispensáveis.
- Testar visitante, cliente A, cliente B e cada papel interno, incluindo tentativas de acesso cruzado entre schemas.
- Acesso administrativo privilegiado deve exigir MFA quando tecnicamente disponível e aprovado.
- Ações sensíveis (preço, pagamento, estoque, cancelamento, permissões) devem exigir autorização adicional ou dupla aprovação conforme risco.

### Aceite

Matriz aprovada, inventário de grants/RLS, testes automatizados positivos e negativos e nenhuma chave privilegiada no cliente.

## 3.5 Autenticação e clientes — P0/P1

### Estratégia

- Preservar compra como visitante no MVP.
- Cadastro manual será o caminho inicial; login social Google/Facebook permanece desligado até projeto específico de ativação.
- Separar perfil do cliente, credenciais de autenticação e dados de pedidos.
- Definir confirmação de e-mail, recuperação, expiração e revogação de sessão.
- Avaliar MFA obrigatório para equipe e administradores.
- CPF: validar formato/dígitos localmente, sem afirmar validação de titularidade. Qualquer consulta externa requer provedor autorizado e análise de privacidade.
- Login social futuro deve usar adapters, callbacks e credenciais server-side; desligar o provedor deve impedir novos fluxos.
- No projeto compartilhado, testar se usuários e sessões de Auth podem ser distinguidos/segmentados de forma segura por ambiente. Se não houver isolamento comprovável, não permitir autenticação real em DEV/STAGING; usar contas e fluxos de teste controlados.

### Aceite

Compra visitante testada; recuperação e revogação testadas; fronteira de Auth por ambiente documentada; login social não aparece enquanto desabilitado.

## 3.6 Auditoria e LGPD — P0

### Estratégia

- Criar inventário de dados pessoais, finalidade, base legal a validar, compartilhamentos, acesso e retenção.
- Classificar dados por sensibilidade e necessidade operacional.
- Registrar eventos de impacto financeiro, jurídico ou operacional: login administrativo, alteração de permissão, preço, estoque, pedido, pagamento, reembolso, OS, exportação e alteração de configuração.
- Eventos devem conter ator, ação, entidade, identificador, horário UTC, origem, resultado e correlação; evitar payloads com dados pessoais desnecessários.
- Proteger trilhas contra alteração por usuários comuns; restringir leitura e exportação.
- Definir processo de acesso, correção, oposição/eliminação quando aplicável e resposta a incidentes.
- Definir retenção por categoria e compatibilizar obrigações fiscais/consumeristas com solicitações de titulares.
- Validar bases legais, textos e prazos com assessoria jurídica/encarregado quando necessário.
- Analytics deve usar minimização, pseudonimização e consentimento/base legal conforme o caso; não usar fingerprinting invasivo.

### Aceite

Inventário, política, textos revisados, matriz de retenção, trilha de eventos e processo de atendimento testados.

## 3.7 Pagamentos, preços e checkout — P0

### Estratégia comercial

- Levantar volume esperado, ticket médio, perfil de compra, meios preferidos, prazo de recebimento, taxa, chargeback, suporte e cobertura.
- Comparar pelo menos três provedores viáveis quando houver oferta suficiente; pontuar custo total, estabilidade, Pix/cartão, parcelamento, split/alocação, reembolso, webhooks, documentação, suporte e conciliação.
- Escolher um gateway inicial para reduzir complexidade; manter adapter para futura troca.
- Não escolher apenas pela menor taxa: considerar prazo de liquidação, antifraude, suporte e custo operacional.
- Definir meios e parcelamento com base na margem e no comportamento de clientes, sem prometer condições não confirmadas pelo provedor.
- Modelar pagamento único no checkout-pai e alocações internas aos pedidos-filhos por unidade, sem cobranças duplicadas.
- Calcular preço, desconto, frete e total no servidor. Congelar snapshots de preço, descrição, tributos e endereço no pedido.
- Webhooks devem validar assinatura, idempotência, ordem e repetição; conciliar com extrato do provedor.
- Criar processo manual documentado para indisponibilidade, sem marcar pagamento como confirmado por evidência insuficiente.

### Aceite

Matriz comparativa de provedores, decisão comercial, estados de pagamento, sandbox aprovado, reembolso e conciliação testados.

## 3.8 Frete, transportadoras e fulfillment — P0

### Estratégia comercial/operacional

- Mapear CEPs atendidos, origem por unidade, tipos de embalagem, peso/dimensões e restrições de baterias/itens especiais.
- Comparar operadores e agregadores por cobertura, preço, prazo, coleta, rastreamento, logística reversa, suporte e integração.
- Definir retirada, entrega local e envio nacional conforme capacidade real.
- Selecionar unidade expedidora considerando estoque reservável, custo total e prazo; manter política inicial já documentada, com menor custo como prioridade e prazo como desempate.
- Dividir remessa somente quando a economia/benefício superar custo e complexidade; informar múltiplas remessas antes da compra.
- Revalidar cotação no servidor no fechamento e armazenar snapshot do serviço, custo, prazo e origem.
- Criar fallback manual quando cotação/API estiver indisponível; não inventar frete ou prazo.
- Validar restrições regulatórias e operacionais de transporte de baterias com os operadores.

### Aceite

Matriz de operadores, política logística, catálogo com dimensões/pesos, simulações de CEP e remessas múltiplas e contingência aprovada.

## 3.9 Pedidos, cancelamentos, devoluções e fiscal — P0

### Estratégia

- Desenhar estados e transições do pedido-pai e pedidos-filhos por unidade.
- Definir efeitos atômicos/idempotentes em estoque, pagamento, expedição e comunicação.
- Definir cancelamento antes/depois da expedição, devolução, arrependimento, reembolso parcial e total, com validação jurídica.
- Definir responsabilidade e prazo de cada etapa.
- Para fiscal, levantar estabelecimentos, inscrições e operações com contador; validar emissão de documentos por unidade e natureza da operação.
- Avaliar provedor fiscal/ERP com homologação, contingência, rejeições e reconciliação.
- Bling é integração prevista, não pressupor suporte automático a todos os cenários de filiais; validar API e conta antes.
- Não considerar pedido fiscalmente concluído apenas porque foi enviado ao ERP: exigir retorno verificável de autorização/emissão.

### Aceite

Diagramas de estado, política comercial/jurídica, matriz fiscal por estabelecimento e homologação dos cenários do MVP.

## 3.10 Assistência técnica e ordens de serviço — P0

### Estratégia operacional

- Mapear o fluxo real com atendentes e técnicos, desde recepção até entrega.
- Definir estados de OS e transições autorizadas: recebida, em inspeção, aguardando diagnóstico, orçamento enviado, aguardando aprovação, aprovada, em execução, em teste, concluída, entregue, cancelada ou sem reparo (ajustar nomenclatura com operação).
- Registrar equipamento, cliente, marca/modelo, serial quando existente, acessórios, estado de entrada, danos prévios, fotos e aceite.
- Orçamento deve possuir versões imutáveis, validade, itens, mão de obra, peças, prazo estimado e prova de aprovação.
- Serviço adicional exige nova autorização antes da execução, salvo exceção formal e auditada.
- Associar peças consumidas a movimentos de estoque e unidades serializadas quando aplicável.
- Definir agenda por capacidade real; iniciar com fila/janelas se agenda horária gerar complexidade desnecessária.
- Garantia deve distinguir garantia legal, contratual e política comercial; validar com jurídico.
- Criar checklists de qualidade e comprovante de entrega.

### Aceite

Fluxo validado pela equipe, protótipo testado com casos reais, histórico de equipamento íntegro e aprovações rastreáveis.

## 3.11 Dados, catálogo, estoque e compras — P0/P1

### Estratégia

- Aprovar dicionário de dados e diagrama ER a partir de processos, não apenas das telas.
- Definir categorias e atributos com amostra real de peças, bicicletas, patinetes, scooters, baterias, motores e serviços.
- Manter atributos estruturais tipados; atributos dinâmicos só para características variáveis por categoria.
- Estoque por unidade com razão imutável de movimentos; saldo é projeção reconciliável.
- Separar disponível, reservado e comprometido; impedir estoque negativo salvo exceção formal.
- Reservas, baixas e transferências devem ser atômicas, concorrentes e idempotentes.
- Rastrear número de série por unidade física nas categorias definidas, sem confundir serial com SKU.
- Compras no MVP serão manuais: pedido de compra, recebimento conferido, documento fiscal vinculado e movimentação de estoque auditada.
- Não criar entrada avulsa pelo fluxo de compras; divergências precisam de resolução explícita.
- Definir inventário cíclico e reconciliação por unidade.

### Aceite

Dicionário/ERD aprovados, catálogo piloto, simulações de venda concorrente, transferência, OS, recebimento parcial e reconciliação.

## 3.12 Integrações — P0/P1

### Estratégia de mercado e seleção

Criar matriz de fornecedores por categoria (pagamento, frete, fiscal/ERP, e-mail, WhatsApp, mídia), sem escolher marcas por popularidade isolada. Critérios ponderados: cobertura no Brasil, custo total, estabilidade/SLA, documentação, sandbox, segurança, LGPD, suporte, limites, portabilidade, facilidade de conciliação e adequação ao volume previsto.

Para cada integração:
- definir dono interno e finalidade;
- registrar contrato de API, eventos, limites e dependências;
- separar credenciais de teste e produção;
- validar se a conta/provedor permite ambientes separados;
- usar adapter e modelo interno independente do fornecedor;
- implementar timeout, retry com backoff, idempotência, assinatura e dead-letter/reconciliação quando necessário;
- registrar logs sem segredos/dados excessivos;
- criar fallback operacional e procedimento de reconciliação.

**Atenção ao Supabase único:** Edge Functions e secrets podem ser compartilhados no projeto. Se uma função atender mais de um ambiente, exigir seleção de ambiente validada por allowlist e nunca aceitar livremente um schema enviado pelo cliente. Preferir funções/rotas explicitamente separadas por propósito e credenciais distintas; validar as limitações reais da plataforma antes da decisão.

### Aceite

Matriz de integrações aprovada; cada integração essencial testada em sandbox e com cenário de indisponibilidade.

## 3.13 Analytics e estratégia comercial orientada a dados — P1

### Estratégia

- Definir perguntas de negócio: quais produtos atraem interesse, quais convertem, onde o checkout perde vendas, quais serviços geram retorno e quais itens têm ruptura.
- Definir taxonomia mínima de eventos: product_view, add_to_cart, cart_quantity_changed, remove_from_cart, checkout_started, purchase_confirmed, service_quote_created/approved e search_performed.
- Eventos comportamentais não substituem fatos transacionais; receita deve derivar de pagamentos/pedidos confirmados.
- Usar identificador pseudônimo para visitante e vincular a cliente somente quando permitido e necessário.
- Deduplicar por event_id e controlar eventos repetidos.
- Criar agregações diárias e painéis por produto, categoria, unidade e período.
- Acompanhar métricas: conversão, abandono, margem, giro, ruptura, ticket médio, prazo de compra/recebimento e retorno de serviços.
- Não usar métricas para decisões automáticas de preço/estoque sem revisão humana inicial.

### Aceite

Dicionário de eventos, definições de métricas, painel mínimo e testes de deduplicação/privacidade.

## 3.14 UX/UI, conteúdo e acessibilidade — P1

### Estratégia

- Derivar sitemap das jornadas aprovadas: descoberta, produto, carrinho, checkout visitante, pós-compra, agendamento/OS e painel administrativo.
- Priorizar mobile-first para loja e formulários rápidos para balcão/oficina.
- Prototipar páginas de maior risco antes de implementar: produto, checkout, cadastro de OS, orçamento e movimentação de estoque.
- Criar design tokens e componentes consistentes com shadcn/ui/Tailwind; evitar abstrações genéricas prematuras.
- Definir estados loading, vazio, erro, sucesso, offline e permissão negada.
- Formular mensagens objetivas; validar no servidor; preservar dados digitados após erro.
- Testar teclado, contraste, foco, leitores de tela quando aplicável, responsividade e navegadores suportados.
- Conteúdo comercial deve ser claro; termos e políticas devem ser revisados por profissional competente.
- Fazer testes de usabilidade com pessoas que representem clientes e equipe operacional.

### Aceite

Sitemap, protótipos, design system mínimo, revisão de acessibilidade e roteiro de conteúdo aprovados.

## 3.15 Testes, qualidade e aceite — P0/P1

### Estratégia

- Manter matriz requisito → risco → teste → evidência.
- Unitários para regras de domínio e cálculos.
- Integração para repositórios, transações e adapters.
- Testes de banco para constraints, grants, RLS, views e funções.
- Testes de contrato para gateway, frete, fiscal e notificações.
- E2E para compra visitante, pagamento, reserva/baixa de estoque, OS e orçamento.
- Testes negativos entre schemas: DEV tentando acessar STAGING/PROD; STAGING tentando alterar PROD; usuário A tentando acessar dados do usuário B.
- Testes de concorrência para checkout, estoque, agenda e webhooks.
- Testes de acessibilidade, responsividade, desempenho e segurança conforme risco.
- Falhas críticas de segurança, pagamento, integridade de estoque ou perda de dados bloqueiam release.
- Homologação em STAGING com dados sintéticos; evidências e aceite ficam anexados à release.

### Aceite

Pipeline com checks obrigatórios, cobertura dos fluxos críticos, relatório de testes e aprovação formal do MVP.

## 3.16 Publicação, monitoramento, suporte e continuidade — P0/P1

### Estratégia

- Definir domínio, DNS, TLS, política de redirecionamento e e-mails transacionais.
- Criar monitoramento de disponibilidade, erros de aplicação, falhas de integração, filas/retries, pagamentos, webhooks e divergências de estoque.
- Alertas devem ter severidade, responsável, canal e procedimento.
- Definir runbooks para vazamento de credencial, indisponibilidade Supabase/Vercel, falha de gateway, erro fiscal, perda de mídia e inconsistência de estoque.
- Definir canal de suporte, horários, prazo de resposta e escalonamento.
- Planejar lançamento gradual e operação assistida; não ativar tráfego comercial antes de homologação.
- Revisar indicadores semanalmente no início: conversão, erros de checkout, pagamentos pendentes, falhas de integração, ruptura e tempo de atendimento.
- Fazer retrospectiva pós-lançamento e priorizar correções por impacto.

### Aceite

Checklist de lançamento, responsáveis, alertas testados, runbooks, canal de suporte e plano de continuidade aprovados.

---

## 4. Estratégia de mercado e validação comercial

A arquitetura não deve decidir sozinha o que vender, quais fornecedores contratar ou quais campanhas executar. Validar as hipóteses com clientes e operação antes de investir em integrações e automações.

### 4.1 Pesquisa de mercado enxuta

1. Entrevistar clientes atuais e potenciais sobre frequência de uso, problemas, urgência, confiança, preço e preferência de compra.
2. Entrevistar equipe de oficina/balcão sobre gargalos, retrabalho, peças mais procuradas e motivos de perda.
3. Analisar concorrentes locais e lojas online em categorias comparáveis: catálogo, disponibilidade, prazo, garantia, preço total, conteúdo técnico e pós-venda.
4. Analisar dados próprios de vendas/OS quando disponíveis e permitidos.
5. Separar fatos, hipóteses e opiniões; registrar fonte e data.
6. Não copiar preços de concorrentes sem comparar especificação, qualidade, garantia, frete e custo de aquisição.

### 4.2 Posicionamento recomendado para validação

Testar a proposta de valor em torno de:
- especialização em mobilidade elétrica;
- compatibilidade correta de peças e orientação técnica;
- transparência de disponibilidade, prazo e garantia;
- integração entre loja e assistência;
- histórico de manutenção e suporte pós-venda.

Não declarar superioridade ou certificações sem evidência.

### 4.3 Estratégia de catálogo e conteúdo

- Começar com catálogo curado de itens de maior demanda e serviços com capacidade de execução.
- Para cada item, garantir compatibilidade, especificação, fotos próprias/licenciadas, SKU, peso/dimensões, disponibilidade e política de garantia.
- Criar páginas de conteúdo educativo sobre manutenção, compatibilidade, segurança e cuidados, com revisão técnica.
- Medir busca sem resultado, dúvidas recorrentes, conversão por categoria e devoluções por incompatibilidade.
- Expandir catálogo com base em demanda comprovada, margem e capacidade de abastecimento.

### 4.4 Estratégia de aquisição e retenção

- Priorizar presença local, busca orgânica, conteúdo técnico e relacionamento com clientes existentes.
- Testar campanhas pagas em orçamento limitado, com metas de custo por lead/conversão e rastreamento compatível com privacidade.
- Criar pós-venda útil: status de pedido/OS, lembretes de manutenção quando apropriado e solicitação de avaliação sem incentivos enganosos.
- Testar programas de recorrência/fidelidade apenas após medir frequência e margem.
- Avaliar parcerias com oficinas, grupos e fornecedores mediante contrato e responsabilidade claros.

### 4.5 Indicadores de mercado

Acompanhar por canal, categoria e unidade:
- tráfego qualificado e taxa de conversão;
- busca sem resultado e taxa de visualização de produto;
- abandono de carrinho e checkout;
- ticket médio, margem de contribuição e custo de aquisição;
- disponibilidade, ruptura e prazo de reposição;
- devolução por incompatibilidade/defeito;
- conversão de orçamento em OS aprovada;
- retorno de clientes e satisfação.

Metas numéricas só devem ser fixadas após baseline realista. Não inventar benchmarks como se fossem garantias.

---

## 5. Decisões que precisam de confirmação do responsável pelo produto

As estratégias acima não substituem decisões comerciais ou jurídicas. Confirmar antes de implementar:

1. Papéis exatos do MVP e matriz de permissões.
2. RPO/RTO e custo aceitável de continuidade.
3. Regras de autenticação de equipe e MFA.
4. Gateway, meios de pagamento, parcelamento e política de reembolso.
5. Regiões, operadores, retirada e política de frete.
6. Política de preços, descontos e promoções.
7. Regras fiscais por estabelecimento com contador.
8. Fluxo e estados finais da OS, orçamento e garantia.
9. Política de agenda e capacidade da oficina.
10. Catálogo inicial, categorias e exigência de serialização.
11. Integrações que são realmente obrigatórias no MVP.
12. Métricas comerciais e metas depois do baseline.
13. Política de privacidade, retenção e textos legais com revisão competente.
14. RPO/RTO, retenção de backup e orçamento de ferramentas/planos.

---

## 6. Sequência priorizada de execução

| Ordem | Frente | Prioridade | Dependência / condição de saída |
|---:|---|---|---|
| 1 | Aprovação do plano e inventário | P0 | Escopo e riscos confirmados |
| 2 | PoC de migrations e isolamento por schema | P0 | Documento 21 aprovado e testes concluídos |
| 3 | CI/CD, branches, secrets e rastreabilidade | P0 | Destino de cada deploy comprovado |
| 4 | Backup, restauração e continuidade | P0 | Restore testado sem sobrescrever PROD |
| 5 | Papéis, grants, RLS, Auth e auditoria | P0 | Testes negativos aprovados |
| 6 | LGPD e retenção | P0 | Inventário e revisão jurídica |
| 7 | Modelo de dados e contratos de domínio | P0 | Dicionário/ERD aprovados |
| 8 | Pagamento, preço, checkout, frete e fiscal | P0 | Decisões comerciais e homologação |
| 9 | OS, orçamento, garantia e estoque | P0 | Fluxos operacionais aprovados |
| 10 | Integrações essenciais | P0 | Sandbox, contingência e conciliação |
| 11 | UX/UI e protótipos | P1 | Jornadas e regras estáveis |
| 12 | Testes completos e aceite | P0 | Bloqueadores resolvidos |
| 13 | Publicação e operação assistida | P0 | Go-live aprovado |
| 14 | Analytics e expansão comercial | P1 | Baseline e privacidade aprovados |

A ordem pode ter atividades paralelas de documentação e pesquisa, mas não deve antecipar execução de banco ou produção sem os gates definidos.

---

## 7. Gates de autorização e limites operacionais

### Gate A — Documentação

Pode-se revisar documentos, desenhar diagramas, preparar testes e fazer pesquisa de fornecedores sem alterar recursos remotos.

### Gate B — PoC técnica

Exige autorização específica para qualquer escrita em recurso Supabase. Usar alvo descartável sempre que possível. Não criar tabelas de negócio nem tocar em `public`.

### Gate C — DEV/STAGING remoto

Exige autorização explícita para schema, objetos, grants, roles, credenciais e execução. Verificar isolamento dos serviços compartilhados antes de inserir dados.

### Gate D — Produção

Exige migration revisada, evidências de DEV/STAGING, checksum do artefato, aprovação de produção, backup/recuperação verificados, janela, monitoramento e plano de contingência. Nenhuma aprovação genérica substitui a autorização para a execução concreta.

---

## 8. Definição de pronto para iniciar desenvolvimento funcional

O desenvolvimento de módulos de negócio só começa quando:

- a PoC de migrations e seleção segura de schema foi aprovada;
- CI/CD não permite que Preview acesse `public`;
- modelo de dados e regras de segurança estão revisados;
- papéis, RLS e grants têm estratégia testável;
- jornadas essenciais do MVP e regras comerciais não têm ambiguidades bloqueadoras;
- backup e recuperação têm procedimento demonstrado;
- critérios de teste e aceite estão definidos.

É possível desenvolver protótipos visuais e código isolado sem persistência enquanto os gates são concluídos, desde que isso não seja confundido com prontidão para produção.

---

## 9. Registro de execução

Cada frente deve manter:

- responsável;
- decisão e data;
- status (Pendente, Em análise, Aprovado, Bloqueado ou Fora do MVP);
- PR/commit relacionado;
- migration e schema afetados, quando houver;
- evidências de testes;
- riscos aceitos e prazo de revisão;
- aprovação necessária.

**Status inicial deste plano:** todas as frentes permanecem pendentes até que suas evidências e aprovações sejam registradas. A existência deste documento não significa que qualquer item foi implementado ou aprovado.


---

## 10. Complemento da auditoria conceitual: CMS, API, temas e mobile

A revisão conceitual acrescentou frentes obrigatórias que devem ser tratadas dentro da sequência principal, não como projetos independentes:

1. **API central:** OpenAPI versionado, SDK gerado e endpoints comuns para Web, App Cliente e App Admin; backend fixa o schema por deployment.
2. **CMS visual:** home composta por seções tipadas, responsivas e versionadas; topo, header, menus e footer como configuração global; preview, publicação atômica, histórico e restauração.
3. **Temas:** tokens semânticos configuráveis em Light/Dark, editor administrativo, validação de contraste e preferência individual System/Light/Dark; a paleta deve ser compartilhável com React Native.
4. **App Cliente:** navegação, compra como visitante, pedidos, remessas, veículos e assistência.
5. **App Equipe/Admin:** paridade funcional com as ações administrativas aprovadas na Web, com telas móveis adaptadas, mesma API, mesma autorização e auditoria.
6. **Repositório:** planejar monorepo com apps separados e pacotes compartilhados de API/tokens; não compartilhar UI Web com React Native.

O detalhamento normativo está nos documentos 23 e 24. A ordem recomendada é API/segurança do schema → contratos e modelos CMS/tema → SDK compartilhado → app Cliente e app Admin. O mobile não deve começar integração com banco antes do contrato da API.

### Novos gates de aceite

- [ ] Schema não pode ser selecionado pelo cliente.
- [ ] Credenciais de DEV/STAGING comprovadamente sem acesso a PROD.
- [ ] OpenAPI e SDK utilizados por Web e Mobile.
- [ ] CMS publica apenas revisões válidas e responsivas.
- [ ] Tema Light/Dark passa validação de contraste e funciona no RN.
- [ ] Matriz de paridade prova que todas as ações administrativas aprovadas estão disponíveis no App Admin.


---

## 11. Módulo Marketing e analytics eficiente

O documento 25 especifica o módulo de Marketing: campanhas, links rastreáveis, QR Codes, panfletagem, afiliados, atribuição, KPIs e consolidação. A implementação deve começar depois de definir finalidades/privacidade e o contrato da API.

Ordem recomendada:
1. Aprovar taxonomia de eventos, campanhas, KPIs, atribuição e retenção.
2. Implementar ingestão enxuta em lote e identificação pseudônima.
3. Implementar campanhas, redirecionador, QR e códigos offline.
4. Implementar afiliados e atribuição de pedidos baseada em transações confirmadas.
5. Implementar agregados diários/mensais e dashboards.
6. Implementar consolidação manual com simulação, lock, idempotência e reconciliação.
7. Habilitar expurgo separado somente após verificação e aprovação da política de retenção.

Não implementar coleta excessiva nem exclusão automática no primeiro ciclo. Primeiro medir volume real e provar a consistência dos agregados.
