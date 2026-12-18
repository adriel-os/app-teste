# 19 — Checklist de Auditoria e Fechamento de Requisitos

**Status geral:** Em elaboração — DEC-001 confirmada; controles técnicos dos ambientes ainda pendentes  
**Objetivo:** fechar as lacunas dos documentos 01–18 antes do desenvolvimento funcional, com decisões explícitas, critérios de aceite e rastreabilidade.

## Como usar este documento

Cada item tem:
- **Checklist:** atividades que precisam ser concluídas.
- **Estratégia:** sequência recomendada para resolver.
- **Critério de confirmação:** evidência necessária para aprovar.
- **Status:** Pendente, Em análise, Aguardando confirmação, Aprovado, Bloqueado ou Fora do MVP.

Nenhum item será considerado aprovado por inferência. Decisões de negócio e de arquitetura que alterem custo, segurança, operação ou experiência devem ser confirmadas pelo responsável pelo produto. Itens fora do MVP devem continuar registrados, com justificativa e gatilho de revisão.

### Registro de decisão

Para cada decisão relevante, registrar: ID, contexto, opções consideradas, opção escolhida, justificativa, impactos, responsável pela confirmação, data, documentos afetados e evidência. Decisões arquiteturais relevantes devem ter ADR próprio.

### Ordem de trabalho

1. Arquitetura e infraestrutura (P0)
2. Segurança e privacidade (P0)
3. Regras comerciais, financeiras e fiscais (P0)
4. Operação da assistência (P0)
5. Dados e integrações (P0/P1)
6. UX/UI e jornadas (P1)
7. Testes e qualidade (P0/P1)
8. Publicação e operação (P0/P1)

---

# 1. Arquitetura e infraestrutura

## 1.1 Ambientes DEV, STAGING e PROD
**Prioridade:** P0  
**Status:** Decisão de topologia confirmada; controles e validação técnica pendentes

Checklist:
- [ ] Definir onde roda o desenvolvimento local.
- [x] Definir separação por schemas no mesmo projeto Supabase: `app_dev`, `app_staging` e `public`.
- [ ] Definir o isolamento de banco, Auth, Storage, Edge Functions e segredos por ambiente.
- [x] Definir o projeto `app-teste-production` como projeto Supabase que hospeda os três schemas.
- [ ] Definir a associação entre Vercel Development, Preview e Production.
- [ ] Definir branches e regras de promoção entre ambientes.
- [ ] Definir dados fictícios/anonimizados para DEV e STAGING.
- [ ] Proibir uso de dados reais de clientes em ambientes não produtivos sem base e controles aprovados.

Estratégia:
1. Manter a decisão aprovada: um projeto Supabase com schemas `app_dev`, `app_staging` e `public`.
2. Definir explicitamente como cada aplicação/ambiente seleciona seu schema, sem depender de configuração implícita.
3. Tratar Auth, Storage, Edge Functions, credenciais e recursos compartilhados como riscos separados: schemas não garantem isolamento desses serviços.
4. Definir controles para impedir que DEV/STAGING executem operações sobre dados de produção.
5. Documentar a matriz ambiente × aplicação × schema × Auth × Storage × secrets.
6. Validar o isolamento com testes negativos e positivos antes de criar tabelas de negócio.

Critério de confirmação:
- [x] Topologia aprovada: `app_dev`, `app_staging` e `public` no projeto `app-teste-production`.
- [ ] Diagrama e matriz de responsabilidades/isolamento documentados.
- [ ] Testes demonstram que ações de DEV/STAGING não alteram dados de PROD.
- [ ] Riscos de Auth, Storage, Edge Functions e credenciais compartilhados tratados e aceitos.

## 1.2 Estratégia de migrations e banco
**Prioridade:** P0  
**Status:** Plano de implementação e PoC detalhado em `docs/21-plano-implementacao-poc-migrations-item-1-2.md`; aguardando aprovação e execução controlada

Checklist:
- [ ] Aprovar formalmente o plano de implementação/PoC do documento 21.
- [ ] Definir ferramenta e versões do runner de migrations.
- [ ] Confirmar como cada ambiente recebe migrations e como o schema-alvo é selecionado.
- [ ] Definir convenção de nomes, ordenação e imutabilidade dos arquivos SQL.
- [ ] Definir mecanismo de lock para impedir migrations concorrentes.
- [ ] Definir ledger de migrations executadas por ambiente/schema.
- [ ] Definir tratamento de falhas e retomada segura.
- [ ] Definir política de rollback e estratégia expand-and-contract.
- [ ] Validar execução em ambiente descartável e, mediante autorização, em DEV/STAGING remoto.
- [ ] Simular a promoção para PROD sem executar DDL em `public`.
- [ ] Definir processo de revisão de SQL antes de produção.
- [ ] Garantir que alterações estruturais não sejam feitas manualmente no painel de produção.

Estratégia:
1. Seguir as fases, matriz de testes e critérios de aprovação de `docs/21-plano-implementacao-poc-migrations-item-1-2.md`.
2. Aplicar o modelo de governança corporativa do documento 20: segregação de funções, classificação de risco, PRs, revisão técnica/segurança e aprovação de produção.
3. Testar primeiro a CLI e seu histórico por schema; não presumir que o histórico padrão atende à topologia compartilhada.
4. Se necessário, implementar runner complementar com allowlist de projeto/schema, lock, ledger por schema e checksum.
5. Promover o mesmo artefato imutável DEV → STAGING; validar PROD por simulação até haver autorização específica.
6. Simular reexecução, concorrência, checksum divergente, destino incorreto e falha parcial.
7. Validar permissões, evidências, backup/restauração e reconciliação antes de migrations de negócio.

Critério de confirmação:
- [ ] Runner/mecanismo aprovado e testado conforme documentos 20 e 21.
- [ ] Execução repetida não reaplica migration já registrada.
- [ ] Falha é detectada sem marcar migration como concluída.
- [ ] Destino incorreto, checksum divergente e concorrência são bloqueados.
- [ ] Log identifica ambiente, projeto, schema, versão, commit, checksum, aprovadores e resultado.
- [ ] Procedimento de recuperação testado.
- [ ] Nenhuma migration de negócio foi executada em PROD antes da aprovação formal do item.
## 1.3 Rastreabilidade de release e configuração
**Prioridade:** P0  
**Status:** Especificado em parte no documento 18; implementação pendente

Checklist:
- [ ] Confirmar campos de `system_configuration`.
- [ ] Definir como release_version é gerada.
- [ ] Definir como commit SHA é gravado.
- [ ] Definir como last_migration_version é atualizado.
- [ ] Definir diferença entre app_updated_at e database_updated_at.
- [ ] Definir se haverá histórico imutável de deploys/migrations além do estado atual.
- [ ] Definir permissões de leitura e escrita dessa configuração.
- [ ] Definir validação automática de compatibilidade entre versão da aplicação e banco.

Estratégia:
1. Revisar o modelo proposto no doc 18.
2. Separar tabela de estado atual de ledger histórico.
3. Definir qual etapa do pipeline atualiza cada campo.
4. Impedir que a aplicação comum sobrescreva metadados de deploy.
5. Criar teste de consistência entre release, commit e migrations.

Critério de confirmação:
- [ ] Campos e responsabilidades documentados.
- [ ] Atualização automatizada e auditável.
- [ ] É possível identificar a versão do código e do banco em execução.

## 1.4 CI/CD, branches e secrets
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir branches protegidas e fluxo de pull request.
- [ ] Definir checks obrigatórios antes do merge.
- [ ] Definir deploy Preview e Production.
- [ ] Definir aprovação manual para produção.
- [ ] Definir armazenamento e rotação de secrets.
- [ ] Separar credenciais por ambiente.
- [ ] Impedir secrets em código, logs, screenshots e documentação.
- [ ] Definir procedimento de revogação de credenciais comprometidas.

Estratégia:
1. Desenhar fluxo commit → checks → preview → aprovação → produção.
2. Definir variáveis necessárias por ambiente sem publicar seus valores.
3. Implementar primeiro em ambiente não produtivo.
4. Simular falha de build, falha de migration e rollback de aplicação.
5. Habilitar produção somente após validar controles.

Critério de confirmação:
- [ ] Pipeline documentado e testado.
- [ ] Segredos separados e sem exposição.
- [ ] Deploy de produção exige checks e aprovação definidos.

## 1.5 Disponibilidade, backup e recuperação
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir RPO (perda máxima de dados aceitável).
- [ ] Definir RTO (tempo máximo para recuperação).
- [ ] Confirmar recursos de backup disponíveis no plano contratado.
- [ ] Definir retenção e responsabilidade pelos backups.
- [ ] Definir exportação/backup independente quando necessário.
- [ ] Definir procedimento de restauração.
- [ ] Testar recuperação em ambiente isolado.
- [ ] Definir monitoramento de disponibilidade e alertas.

Estratégia:
1. Propor RPO/RTO compatíveis com o estágio do negócio.
2. Conferir limites reais do plano e serviços contratados.
3. Documentar backup, retenção, acesso e restauração.
4. Executar restauração simulada sem tocar na produção.
5. Registrar evidência e periodicidade de novos testes.

Critério de confirmação:
- [ ] RPO/RTO aprovados.
- [ ] Backup verificado.
- [ ] Restauração testada e documentada.

---

# 2. Segurança, acesso e privacidade

## 2.1 Papéis e matriz de permissões
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Listar tipos de usuário: visitante, cliente, atendente, técnico, gerente, administrador e outros necessários.
- [ ] Confirmar quais papéis realmente existirão no MVP.
- [ ] Mapear permissões por módulo e ação: visualizar, criar, editar, aprovar, cancelar, excluir e exportar.
- [ ] Definir escopo por unidade/filial e propriedade dos registros.
- [ ] Definir quem pode acessar dados financeiros, pessoais e operacionais.
- [ ] Definir separação de funções para ações críticas.
- [ ] Definir fluxo de concessão, alteração e revogação de acesso.

Estratégia:
1. Listar operações reais de cada módulo.
2. Montar matriz papel × recurso × ação × escopo.
3. Revisar cada permissão pelo princípio do menor privilégio.
4. Validar cenários positivos e negativos com responsáveis operacionais.
5. Transformar a matriz em testes automatizados.

Critério de confirmação:
- [ ] Matriz aprovada.
- [ ] Não há permissão crítica sem responsável.
- [ ] Testes comprovam bloqueio de ações não autorizadas.

## 2.2 RLS e segurança no banco
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir política RLS para cada tabela exposta à aplicação.
- [ ] Definir acesso de visitante, cliente autenticado e equipe.
- [ ] Garantir isolamento entre clientes e unidades quando aplicável.
- [ ] Revisar views, funções, triggers e operações privilegiadas.
- [ ] Definir uso seguro de service role exclusivamente no backend.
- [ ] Verificar grants de schema e tabelas.
- [ ] Criar testes para leitura e escrita indevidas.
- [ ] Definir revisão de segurança para toda nova tabela.

Estratégia:
1. Criar inventário de tabelas e operações.
2. Especificar política esperada antes de escrever SQL.
3. Implementar RLS com negação por padrão onde aplicável.
4. Testar usuário anônimo, usuário A, usuário B e equipe com diferentes papéis.
5. Automatizar testes de isolamento e incluir no CI.

Critério de confirmação:
- [ ] Toda tabela exposta tem política revisada.
- [ ] Usuário não acessa registros de terceiros sem autorização.
- [ ] Nenhuma chave privilegiada chega ao navegador.

## 2.3 Autenticação, sessão e recuperação de conta
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Confirmar compra como visitante no MVP.
- [ ] Definir quando oferecer criação de conta.
- [ ] Definir confirmação de e-mail e momento em que será exigida.
- [ ] Definir política de senha e recuperação.
- [ ] Definir expiração, renovação e encerramento de sessão.
- [ ] Definir MFA para equipe e administradores.
- [ ] Definir proteção contra abuso de login e recuperação.
- [ ] Confirmar que login social fica desativado até decisão futura.

Estratégia:
1. Desenhar fluxos de visitante, cadastro, login, recuperação e pós-compra.
2. Separar autenticação de cliente e controles de equipe.
3. Avaliar MFA obrigatório para acessos privilegiados.
4. Testar expiração, revogação e recuperação de conta.
5. Documentar mensagens e tratamento de falhas.

Critério de confirmação:
- [ ] Fluxos e políticas aprovados.
- [ ] Compra de visitante testada sem exigir conta.
- [ ] Acessos privilegiados protegidos conforme política aprovada.

## 2.4 Auditoria e trilha de alterações
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Listar ações que exigem auditoria.
- [ ] Definir campos mínimos: ator, ação, entidade, horário, origem e resultado.
- [ ] Definir registro de alterações de preço, estoque, pedido, pagamento e ordem de serviço.
- [ ] Definir proteção contra alteração/exclusão indevida dos logs.
- [ ] Definir acesso e retenção dos registros.
- [ ] Evitar armazenar tokens, senhas ou dados sensíveis desnecessários.

Estratégia:
1. Identificar ações com impacto financeiro, legal ou operacional.
2. Definir eventos e formato padronizado.
3. Implementar trilha append-only quando apropriado.
4. Testar rastreabilidade ponta a ponta.
5. Definir revisão periódica dos eventos críticos.

Critério de confirmação:
- [ ] Eventos críticos registrados.
- [ ] Histórico permite identificar autor e momento.
- [ ] Logs não expõem segredos nem dados excessivos.

## 2.5 LGPD, privacidade e retenção
**Prioridade:** P0  
**Status:** Pendente; requer validação jurídica quando necessário

Checklist:
- [ ] Inventariar dados pessoais coletados e finalidade.
- [ ] Definir base legal aplicável por finalidade com orientação especializada.
- [ ] Definir dados obrigatórios e opcionais.
- [ ] Definir aviso de privacidade e canal de atendimento ao titular.
- [ ] Definir processos de acesso, correção e eliminação quando cabíveis.
- [ ] Definir retenção por categoria de dado e obrigação legal.
- [ ] Definir anonimização/eliminação e tratamento de backups.
- [ ] Definir uso de analytics, cookies e ferramentas de terceiros.
- [ ] Definir compartilhamento com gateway, transportadoras e fornecedores.

Estratégia:
1. Criar inventário de dados e fluxo entre sistemas.
2. Associar finalidade, necessidade, acesso e retenção.
3. Validar bases legais e textos com assessoria apropriada.
4. Implementar controles técnicos e processos operacionais.
5. Testar solicitações de titulares e descarte conforme política.

Critério de confirmação:
- [ ] Inventário e política aprovados.
- [ ] Textos legais revisados por responsável competente.
- [ ] Processos de atendimento e retenção testados.

---

# 3. Regras comerciais, financeiras e fiscais

## 3.1 Pagamentos e gateway
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir provedor(es) candidato(s).
- [ ] Comparar taxas, prazo de recebimento, suporte e disponibilidade.
- [ ] Definir Pix, cartão e outros meios aceitos no MVP.
- [ ] Definir pagamento à vista e parcelamento.
- [ ] Definir juros, responsável pelos juros e regras de exibição.
- [ ] Definir autorização, captura, confirmação e expiração.
- [ ] Definir webhooks, assinatura, idempotência e conciliação.
- [ ] Definir tratamento de pagamento pendente, recusado e duplicado.
- [ ] Definir estorno, reembolso parcial e total.

Estratégia:
1. Definir requisitos operacionais e comerciais antes de escolher fornecedor.
2. Comparar fornecedores com tabela de custos e limitações.
3. Escolher um provedor para MVP, se suficiente.
4. Especificar estados de pagamento e transições.
5. Implementar integração em sandbox e testar webhooks duplicados, atrasados e fora de ordem.
6. Validar conciliação e reembolso antes de produção.

Critério de confirmação:
- [ ] Provedor e meios aprovados.
- [ ] Regras de custo e parcelamento aprovadas.
- [ ] Fluxos críticos testados em sandbox.

## 3.2 Preços, descontos e promoções
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir preço por produto, variação e unidade.
- [ ] Definir regras de preço por unidade/filial, se aplicável.
- [ ] Definir cupons e elegibilidade.
- [ ] Definir acumulação ou exclusividade de descontos.
- [ ] Definir limites de uso, validade e cancelamento.
- [ ] Definir preço exibido e preço final no checkout.
- [ ] Definir tratamento de alteração de preço com carrinho aberto.

Estratégia:
1. Catalogar tipos de desconto necessários no MVP.
2. Criar exemplos de cálculo e casos de borda.
3. Definir fonte de verdade e momento de congelamento do preço no pedido.
4. Validar regras com operação e financeiro.
5. Automatizar testes de cálculo.

Critério de confirmação:
- [ ] Regras e exemplos aprovados.
- [ ] Checkout apresenta composição do preço sem ambiguidades.
- [ ] Cálculos cobertos por testes.

## 3.3 Frete, entrega e retirada
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir regiões atendidas.
- [ ] Definir transportadoras e serviços candidatos.
- [ ] Definir entrega local, retirada e envio nacional, se aplicável.
- [ ] Definir dimensões, peso e embalagem por produto.
- [ ] Definir cálculo de frete e prazo.
- [ ] Definir validade da cotação.
- [ ] Definir frete grátis, limites e exceções.
- [ ] Definir restrições por produto e endereço.
- [ ] Definir fluxo manual quando integração estiver indisponível.
- [ ] Definir rastreamento, extravio, avaria e logística reversa.

Estratégia:
1. Definir cobertura logística e tipos de produto.
2. Levantar dados físicos necessários do catálogo.
3. Comparar provedores e operação manual.
4. Definir cálculo, prazo, validade e revalidação no checkout.
5. Testar CEPs, dimensões, indisponibilidade e divergência de cotação.

Critério de confirmação:
- [ ] Política logística aprovada.
- [ ] Dados de embalagem definidos para produtos do MVP.
- [ ] Cenários de cotação, entrega, retirada e falha testados.

## 3.4 Pedido, cancelamento, devolução e reembolso
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir estados do pedido e transições permitidas.
- [ ] Definir momento de confirmação do pedido.
- [ ] Definir cancelamento antes e depois da expedição.
- [ ] Definir devolução e arrependimento conforme legislação aplicável.
- [ ] Definir reembolso total e parcial.
- [ ] Definir devolução de estoque e reserva.
- [ ] Definir comunicação com cliente.
- [ ] Definir exceções e responsáveis pela aprovação.

Estratégia:
1. Desenhar ciclo de vida do pedido.
2. Associar cada transição a evento, permissão e efeito financeiro/logístico.
3. Validar política com operação e assessoria jurídica quando necessário.
4. Testar concorrência, duplicidade e falha de integração.
5. Criar procedimentos para exceções manuais.

Critério de confirmação:
- [ ] Diagrama de estados aprovado.
- [ ] Políticas e responsabilidades registradas.
- [ ] Casos normais e excepcionais testados.

## 3.5 Regras fiscais e documentos
**Prioridade:** P0  
**Status:** Pendente; requer contador/provedor fiscal

Checklist:
- [ ] Identificar estabelecimentos e respectivos cadastros fiscais.
- [ ] Definir emissão de documentos fiscais por operação.
- [ ] Definir regras aplicáveis a produtos e serviços.
- [ ] Definir integração/provedor fiscal.
- [ ] Definir contingência e tratamento de rejeições.
- [ ] Definir armazenamento e acesso aos documentos.
- [ ] Validar regras por estabelecimento com contador.

Estratégia:
1. Mapear operações reais e estabelecimentos.
2. Preparar perguntas e cenários para o contador.
3. Avaliar provedor fiscal compatível.
4. Documentar regras aprovadas e responsabilidades.
5. Testar emissão em homologação antes de produção.

Critério de confirmação:
- [ ] Regras validadas por contador.
- [ ] Provedor e contingência definidos.
- [ ] Emissão homologada para cenários do MVP.

---

# 4. Operação da assistência técnica

## 4.1 Ciclo da ordem de serviço
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir abertura e identificação da ordem de serviço.
- [ ] Definir recebimento e inspeção inicial.
- [ ] Definir diagnóstico e registro de evidências.
- [ ] Definir orçamento e aprovação do cliente.
- [ ] Definir autorização de serviços adicionais.
- [ ] Definir execução, testes e controle de qualidade.
- [ ] Definir conclusão, retirada e entrega.
- [ ] Definir cancelamento, abandono e casos sem reparo.
- [ ] Definir estados e transições permitidas.

Estratégia:
1. Desenhar o processo real com quem executará o serviço.
2. Criar diagrama de estados e permissões por transição.
3. Definir dados obrigatórios em cada etapa.
4. Definir notificações e comprovantes.
5. Validar com cenários reais antes de implementar.

Critério de confirmação:
- [ ] Fluxo ponta a ponta aprovado pela operação.
- [ ] Estados, responsáveis e dados obrigatórios documentados.
- [ ] Exceções relevantes contempladas.

## 4.2 Equipamentos, inspeção e histórico
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir identificação de bicicleta, patinete ou scooter.
- [ ] Definir marca, modelo, número de série e características relevantes.
- [ ] Definir acessórios entregues junto com o equipamento.
- [ ] Definir fotos, checklist e condição de entrada.
- [ ] Definir danos preexistentes e aceite do cliente.
- [ ] Definir histórico de serviços por equipamento.
- [ ] Definir vínculo entre cliente, equipamento e ordens de serviço.

Estratégia:
1. Criar formulário de recepção baseado no processo físico.
2. Identificar campos obrigatórios e opcionais.
3. Definir evidências e política de armazenamento.
4. Validar pesquisa de equipamento e histórico.
5. Testar equipamentos compartilhados, transferidos ou sem número de série.

Critério de confirmação:
- [ ] Formulário de recepção aprovado.
- [ ] Histórico não mistura equipamentos de clientes diferentes.
- [ ] Evidências ficam vinculadas ao registro correto.

## 4.3 Orçamento, aprovação e serviços adicionais
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir catálogo de serviços e peças.
- [ ] Definir mão de obra, preço e duração estimada.
- [ ] Definir validade do orçamento.
- [ ] Definir canais e prova de aprovação do cliente.
- [ ] Definir recusa parcial e aprovação parcial.
- [ ] Definir autorização antes de serviços extras.
- [ ] Definir revisão do orçamento e histórico de versões.

Estratégia:
1. Mapear como orçamento é feito hoje.
2. Definir itens, quantidades, valores e validade.
3. Definir evidência de consentimento e bloqueio de execução sem autorização.
4. Testar alteração de orçamento após aprovação.
5. Validar comunicação e histórico com a equipe.

Critério de confirmação:
- [ ] Regras de orçamento aprovadas.
- [ ] Não é possível executar extra não autorizado sem fluxo de exceção auditado.
- [ ] Histórico preserva propostas e aprovações.

## 4.4 Técnicos, agenda e capacidade
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir técnicos e especialidades.
- [ ] Definir horários e indisponibilidades.
- [ ] Definir duração estimada por serviço.
- [ ] Definir capacidade por técnico/unidade.
- [ ] Definir agendamento, reagendamento e cancelamento.
- [ ] Definir encaixes e prioridades.
- [ ] Definir alocação e reatribuição de ordens.

Estratégia:
1. Levantar rotina e capacidade real da oficina.
2. Definir se agenda será por horário, janela ou fila.
3. Modelar conflitos e regras de reserva.
4. Testar concorrência de agendamento.
5. Começar com o fluxo mais simples que represente a operação real.

Critério de confirmação:
- [ ] Política de agenda aprovada.
- [ ] Conflitos e limites de capacidade tratados.
- [ ] Equipe valida o fluxo em protótipo.

## 4.5 Garantia e pós-serviço
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir garantia de serviço e peças.
- [ ] Definir início, duração e condições.
- [ ] Definir exclusões e análise de cobertura.
- [ ] Definir retorno em garantia e vínculo com OS original.
- [ ] Definir evidências e decisão de cobertura.
- [ ] Validar política com orientação jurídica aplicável.

Estratégia:
1. Separar garantia legal, contratual e política comercial.
2. Validar textos e prazos com responsável jurídico/operacional.
3. Modelar vínculo entre OS, peças e garantia.
4. Testar retorno e decisão de cobertura.
5. Registrar justificativas e responsáveis.

Critério de confirmação:
- [ ] Política validada.
- [ ] Fluxo de retorno rastreável.
- [ ] Decisões de cobertura auditáveis.

---

# 5. UX/UI e jornadas

## 5.1 Mapa de telas e navegação
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Listar telas públicas da loja.
- [ ] Listar telas de conta e pós-compra.
- [ ] Listar telas administrativas.
- [ ] Listar telas da assistência técnica.
- [ ] Definir navegação desktop e mobile.
- [ ] Definir permissões e visibilidade por papel.
- [ ] Definir rotas, estados de retorno e páginas não encontradas.

Estratégia:
1. Derivar telas dos processos aprovados.
2. Criar sitemap por área.
3. Relacionar cada tela a objetivo, usuário e ação principal.
4. Revisar duplicidades e caminhos sem saída.
5. Validar protótipo navegável antes da implementação.

Critério de confirmação:
- [ ] Sitemap aprovado.
- [ ] Jornadas principais navegáveis de ponta a ponta.
- [ ] Cada tela tem objetivo e permissões definidos.

## 5.2 Design system e identidade visual
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir identidade visual e diretrizes de marca.
- [ ] Definir cores, tipografia, espaçamentos e tokens.
- [ ] Definir componentes e variantes.
- [ ] Definir ícones, imagens e tratamento de mídia.
- [ ] Definir padrões de formulários e validação.
- [ ] Definir responsividade.
- [ ] Definir acessibilidade e contraste.
- [ ] Definir estados loading, vazio, erro, sucesso e desabilitado.

Estratégia:
1. Confirmar referências visuais e identidade.
2. Criar tokens e componentes essenciais.
3. Prototipar páginas representativas.
4. Revisar em tamanhos de tela e com teclado/leitor quando aplicável.
5. Aprovar biblioteca antes de replicar em todas as telas.

Critério de confirmação:
- [ ] Tokens e componentes documentados.
- [ ] Protótipos aprovados.
- [ ] Verificações de acessibilidade e responsividade registradas.

## 5.3 Formulários, feedback e prevenção de erros
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir validação no cliente e no servidor.
- [ ] Definir mensagens claras e acionáveis.
- [ ] Definir confirmação para ações destrutivas.
- [ ] Definir prevenção de envio duplicado.
- [ ] Definir salvamento e recuperação quando necessário.
- [ ] Definir estados de carregamento e falha.
- [ ] Definir acessibilidade dos campos e mensagens.

Estratégia:
1. Inventariar formulários por jornada.
2. Definir regras e mensagens por campo.
3. Padronizar componentes.
4. Testar teclado, mobile, erros e envio repetido.
5. Validar com usuários representativos.

Critério de confirmação:
- [ ] Formulários críticos especificados.
- [ ] Erros não apagam dados sem aviso.
- [ ] Ações duplicadas são prevenidas ou idempotentes.

## 5.4 Conteúdo, termos e comunicação
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir textos institucionais e descrições.
- [ ] Definir conteúdo de produtos e serviços.
- [ ] Definir e revisar termos, privacidade e políticas.
- [ ] Definir modelos de e-mail e mensagens transacionais.
- [ ] Definir tom de comunicação e canais.
- [ ] Definir conteúdo de erros, confirmação e pós-venda.

Estratégia:
1. Criar inventário de conteúdo por tela e evento.
2. Separar conteúdo comercial de conteúdo jurídico.
3. Submeter políticas à revisão apropriada.
4. Testar templates e links em homologação.
5. Versionar textos relevantes.

Critério de confirmação:
- [ ] Conteúdo do MVP aprovado.
- [ ] Textos legais revisados.
- [ ] Mensagens transacionais testadas.

---

# 6. Dados e integrações

## 6.1 Modelo de dados e dicionário
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Listar entidades e seus responsáveis.
- [ ] Definir campos, tipos, nulabilidade e valores permitidos.
- [ ] Definir PKs, FKs, constraints e índices.
- [ ] Definir estados e transições.
- [ ] Definir exclusão, arquivamento e retenção.
- [ ] Definir timestamps e fuso horário.
- [ ] Definir moeda, precisão e regras de arredondamento.
- [ ] Definir unicidade e prevenção de duplicidade.
- [ ] Definir estratégia de concorrência e transações.

Estratégia:
1. Derivar entidades dos fluxos aprovados, não de telas isoladas.
2. Produzir dicionário e diagrama ER.
3. Revisar integridade, cardinalidade e índices.
4. Revisar segurança e RLS junto com cada tabela.
5. Criar migrations somente após revisão e aprovação do modelo.

Critério de confirmação:
- [ ] Dicionário e diagrama aprovados.
- [ ] Regras de integridade documentadas.
- [ ] Modelo revisado para segurança e concorrência.

## 6.2 Catálogo, categorias e atributos
**Prioridade:** P1  
**Status:** Parcialmente documentado nos docs 14 e 16; validação pendente

Checklist:
- [ ] Definir categorias e hierarquia.
- [ ] Definir herança de atributos.
- [ ] Definir atributos obrigatórios por tipo de produto.
- [ ] Definir variações e SKUs.
- [ ] Definir unidades de medida e compatibilidade.
- [ ] Definir mídias, ordem e requisitos de imagem.
- [ ] Definir rascunho, publicação e arquivamento.

Estratégia:
1. Criar amostra realista do catálogo inicial.
2. Validar categorias e atributos com produtos reais.
3. Testar herança, exceções e filtros.
4. Definir processo de cadastro e revisão.
5. Aprovar estrutura antes da carga de catálogo.

Critério de confirmação:
- [ ] Catálogo piloto cadastrado sem exceções estruturais inesperadas.
- [ ] Regras de categoria e atributos aprovadas.

## 6.3 Estoque e movimentações
**Prioridade:** P0  
**Status:** Parcialmente documentado no doc 15; validação pendente

Checklist:
- [ ] Definir depósitos/unidades e localização.
- [ ] Definir estoque disponível, reservado e comprometido.
- [ ] Definir entradas, saídas, ajustes e transferências.
- [ ] Definir reserva no checkout e expiração.
- [ ] Definir baixa em venda e consumo em OS.
- [ ] Definir inventário e ajuste com justificativa.
- [ ] Definir tratamento de concorrência e estoque negativo.
- [ ] Definir rastreabilidade por usuário e origem.

Estratégia:
1. Mapear operações físicas de estoque.
2. Definir livro de movimentações como fonte de rastreabilidade.
3. Especificar reservas e transições.
4. Simular venda simultânea e consumo por OS.
5. Validar reconciliação entre saldo e movimentos.

Critério de confirmação:
- [ ] Regras aprovadas por operação.
- [ ] Saldo reconciliável por movimentações.
- [ ] Concorrência e reservas testadas.

## 6.4 Integrações externas
**Prioridade:** P0/P1  
**Status:** Pendente

Checklist:
- [ ] Gateway de pagamento.
- [ ] Provedor de frete/transportadoras.
- [ ] Sistema fiscal.
- [ ] Bling/ERP, se necessário no MVP.
- [ ] E-mail transacional.
- [ ] WhatsApp, se aprovado para fase atual.
- [ ] Storage e entrega de mídia.
- [ ] Analytics e rastreamento próprio.
- [ ] Definir dono, credenciais, ambiente e limites de cada integração.
- [ ] Definir timeout, retry, idempotência, assinatura e logs.
- [ ] Definir reconciliação e procedimento manual de contingência.

Estratégia:
1. Classificar integrações como essenciais ao MVP, desejáveis ou futuras.
2. Escolher fornecedor só após critérios de custo, cobertura e suporte.
3. Especificar contrato de entrada/saída e estados de erro.
4. Criar adaptadores para reduzir acoplamento.
5. Testar sandbox, indisponibilidade, repetição e reconciliação.

Critério de confirmação:
- [ ] Matriz de integrações aprovada.
- [ ] Contratos e contingências documentados.
- [ ] Integrações essenciais testadas em sandbox.

## 6.5 Analytics e rastreamento
**Prioridade:** P1  
**Status:** Parcialmente documentado no doc 11; validação pendente

Checklist:
- [ ] Definir métricas de negócio do MVP.
- [ ] Definir eventos e propriedades.
- [ ] Definir identificação anônima e autenticada sem exposição indevida.
- [ ] Definir consentimento e privacidade quando aplicável.
- [ ] Definir retenção e acesso aos dados.
- [ ] Definir qualidade e deduplicação de eventos.
- [ ] Definir painel e responsáveis.

Estratégia:
1. Definir perguntas de negócio antes dos eventos.
2. Criar taxonomia de eventos.
3. Validar dados coletados e minimização.
4. Testar duplicidade e consistência.
5. Aprovar métricas e painel inicial.

Critério de confirmação:
- [ ] Plano de eventos aprovado.
- [ ] Métricas possuem definição e fonte.
- [ ] Eventos não coletam dados excessivos.

---

# 7. Testes e qualidade

## 7.1 Estratégia de testes
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir testes unitários.
- [ ] Definir testes de integração com banco.
- [ ] Definir testes de contrato de APIs e integrações.
- [ ] Definir testes E2E das jornadas críticas.
- [ ] Definir testes de RLS e autorização.
- [ ] Definir testes de regressão.
- [ ] Definir testes de acessibilidade e responsividade.
- [ ] Definir testes de carga conforme risco.
- [ ] Definir dados e ambientes de teste.
- [ ] Definir critérios mínimos para merge e release.

Estratégia:
1. Construir matriz requisito → risco → teste → evidência.
2. Priorizar checkout, pagamento, estoque, acesso e OS.
3. Automatizar testes de regra de negócio e segurança.
4. Executar E2E no Preview antes de produção.
5. Definir política de bloqueio de release por falhas críticas.

Critério de confirmação:
- [ ] Plano e matriz aprovados.
- [ ] Jornadas críticas automatizadas.
- [ ] Falhas críticas bloqueiam release.

## 7.2 Qualidade não funcional
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir metas de desempenho.
- [ ] Definir limites de tamanho de mídia e carregamento.
- [ ] Definir metas de acessibilidade.
- [ ] Definir compatibilidade de navegadores/dispositivos.
- [ ] Definir requisitos de disponibilidade.
- [ ] Definir limites de uso e proteção contra abuso.
- [ ] Definir observabilidade e logs.

Estratégia:
1. Identificar jornadas de maior impacto.
2. Definir metas mensuráveis e ferramentas de medição.
3. Estabelecer baseline em Preview.
4. Corrigir gargalos antes de liberar.
5. Monitorar indicadores após publicação.

Critério de confirmação:
- [ ] Metas mensuráveis aprovadas.
- [ ] Medições realizadas.
- [ ] Riscos fora da meta possuem plano de ação.

## 7.3 Aceite funcional
**Prioridade:** P0  
**Status:** Pendente

Checklist:
- [ ] Definir responsável por aprovar cada módulo.
- [ ] Criar cenários de aceite por requisito.
- [ ] Definir dados de teste e resultado esperado.
- [ ] Definir critérios de bloqueio por severidade.
- [ ] Registrar defeitos e decisões de não correção.
- [ ] Obter aprovação formal do MVP.

Estratégia:
1. Converter requisitos confirmados em critérios verificáveis.
2. Preparar roteiro de homologação.
3. Executar em ambiente de staging.
4. Registrar evidências e defeitos.
5. Aprovar somente quando critérios críticos forem atendidos.

Critério de confirmação:
- [ ] Roteiro executado.
- [ ] Defeitos bloqueadores resolvidos.
- [ ] Aprovação registrada.

---

# 8. Publicação e operação

## 8.1 Domínio e publicação
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir domínio e responsável pelo registro.
- [ ] Definir DNS e certificados.
- [ ] Definir domínio de produção e subdomínios de teste.
- [ ] Definir redirects e URLs canônicas.
- [ ] Definir páginas de erro e manutenção.
- [ ] Definir checklist de lançamento.

Estratégia:
1. Confirmar nome/domínio e disponibilidade.
2. Configurar primeiro em ambiente de teste.
3. Validar HTTPS, redirects e indexação.
4. Preparar checklist de lançamento e reversão.
5. Publicar após aceite funcional e operacional.

Critério de confirmação:
- [ ] Domínio e DNS validados.
- [ ] HTTPS e rotas testados.
- [ ] Checklist de lançamento aprovado.

## 8.2 Monitoramento e incidentes
**Prioridade:** P0/P1  
**Status:** Pendente

Checklist:
- [ ] Definir monitoramento de erros da aplicação.
- [ ] Definir monitoramento de banco e integrações.
- [ ] Definir alertas e responsáveis.
- [ ] Definir níveis de severidade.
- [ ] Definir canal e procedimento de incidente.
- [ ] Definir comunicação ao cliente quando necessário.
- [ ] Definir pós-incidente e prevenção de recorrência.

Estratégia:
1. Identificar falhas que afetam venda, pagamento, estoque e OS.
2. Definir sinais, limites e destinatários dos alertas.
3. Simular incidente em ambiente seguro.
4. Documentar resposta, contenção e recuperação.
5. Revisar incidentes e ações corretivas.

Critério de confirmação:
- [ ] Alertas essenciais testados.
- [ ] Responsáveis e escalonamento definidos.
- [ ] Runbooks disponíveis.

## 8.3 Operação, suporte e manutenção
**Prioridade:** P1  
**Status:** Pendente

Checklist:
- [ ] Definir responsáveis por catálogo, pedidos, estoque e assistência.
- [ ] Definir rotina de conciliação financeira.
- [ ] Definir rotina de inventário.
- [ ] Definir suporte ao cliente e prazos internos.
- [ ] Definir processo de correção de dados.
- [ ] Definir atualização de dependências e correções de segurança.
- [ ] Definir treinamento e documentação operacional.

Estratégia:
1. Mapear atividades diárias, semanais e mensais.
2. Atribuir responsáveis e substitutos.
3. Criar procedimentos operacionais curtos.
4. Simular operação com usuários representativos.
5. Ajustar o processo antes da abertura ao público.

Critério de confirmação:
- [ ] Responsáveis definidos.
- [ ] Procedimentos críticos documentados.
- [ ] Operação piloto concluída.

---

# 9. Pendências e decisões que exigem confirmação do responsável pelo produto

Os itens abaixo devem ser discutidos em sessões curtas, por bloco. As perguntas devem ser respondidas uma de cada vez, com uma recomendação e impactos apresentados antes da confirmação.

- [x] **DEC-001 — Ambientes Supabase:** confirmado pelo responsável pelo produto: um projeto `app-teste-production` com schemas `app_dev` (DEV), `app_staging` (STAGING) e `public` (PROD). A decisão de topologia está fechada; permanecem pendentes os controles técnicos de isolamento, seleção de schema e recursos compartilhados.
- [ ] **DEC-002 — Vercel:** confirmar fluxo Development local, Preview para staging e Production para main, com regras de branch e aprovação.
- [ ] **DEC-003 — Migrations:** aprovar a estratégia corporativa do documento 20 e selecionar/validar o runner após prova de conceito de schema allowlist, ledger, checksum, lock e promoção do mesmo artefato.
- [ ] **DEC-004 — Papéis:** confirmar quais perfis de equipe existirão no MVP e quais ações cada um executa.
- [ ] **DEC-005 — Pagamentos:** confirmar meios de pagamento, parcelamento e política de juros.
- [ ] **DEC-006 — Logística:** confirmar regiões, entrega, retirada e frete grátis.
- [ ] **DEC-007 — Assistência:** confirmar fluxo real de OS, orçamento e autorização de extras.
- [ ] **DEC-008 — Fiscal:** validar operação e documentos com contador.
- [ ] **DEC-009 — Integrações:** decidir o que é essencial no MVP e o que será fase futura.
- [ ] **DEC-010 — LGPD:** aprovar inventário, retenção e textos após revisão apropriada.
- [ ] **DEC-011 — UX/Marca:** confirmar identidade visual, conteúdo e protótipos.
- [ ] **DEC-012 — Operação:** confirmar metas de backup, recuperação, suporte e monitoramento.

---

# 10. Critérios para liberar o início do desenvolvimento

O desenvolvimento funcional do MVP só deve começar quando:

- [ ] Topologia de ambientes aprovada e isolamento comprovado.
- [ ] Pipeline e estratégia de migrations testados.
- [ ] Modelo inicial de dados revisado.
- [ ] Matriz de papéis e permissões aprovada.
- [ ] Estratégia RLS definida para as tabelas iniciais.
- [ ] Jornadas críticas e regras comerciais do MVP confirmadas.
- [ ] Fluxo de assistência do MVP confirmado, se incluído no primeiro lançamento.
- [ ] Integrações essenciais escolhidas e contratos definidos.
- [ ] Critérios de teste e aceite definidos.
- [ ] Backups, recuperação e monitoramento mínimos planejados.
- [ ] Pendências restantes classificadas como não bloqueadoras ou explicitamente fora do MVP.

## Observação importante

Este checklist reduz retrabalho e risco, mas não promete software sem bugs ou sem futuras mudanças. O objetivo é evitar decisões estruturais implícitas, detectar riscos cedo e tornar toda mudança rastreável.


---

# 11. Plano mestre de estratégias

O detalhamento estratégico consolidado de todas as frentes pendentes, incluindo a topologia de um único projeto Supabase com os schemas `app_dev`, `app_staging` e `public`, está em:

- [Documento 22 — Plano Mestre de Estratégias para Fechamento das Pendências](22-plano-mestre-estrategias-pendencias-mvp-e-mercado.md)

O documento 22 complementa este checklist; não altera automaticamente os status dos itens. Cada frente só poderá ser marcada como aprovada após decisões, implementação e evidências de aceite. A estratégia não autoriza alterações remotas no Supabase nem execução de migrations.


---

# 12. Pendências acrescentadas pela revisão conceitual (docs 23 e 24)

## 12.1 API e canais — P0
- [ ] Definir OpenAPI versionado, autenticação Web/Mobile, SDK e política de compatibilidade.
- [ ] Definir matriz de endpoints × papéis × escopos × auditoria.
- [ ] Provar que cada deployment usa exclusivamente o schema permitido.
- [ ] Proibir CRUD de tabelas de negócio por clientes Mobile/Web.
- [ ] Definir matriz de paridade entre Web Admin e App Admin.
- [ ] Definir ambientes e build profiles dos apps.

## 12.2 CMS / editor visual — P1
- [ ] Definir tipos de seção, slots globais e tipos de navegação.
- [ ] Definir modelo de página, revisão, draft, preview, publicação e restauração.
- [ ] Definir configurações responsivas e preview desktop/tablet/mobile.
- [ ] Definir permissões e auditoria de publicação.
- [ ] Testar invalidação de cache e renderização mobile.

## 12.3 Temas e design tokens — P1
- [ ] Definir tokens semânticos Light/Dark e fonte JSON versionada.
- [ ] Implementar editor de tema e preview.
- [ ] Validar contraste e acessibilidade.
- [ ] Definir preferência Light/Dark/System por usuário/dispositivo.
- [ ] Validar a mesma paleta no Web e nos dois apps React Native.

## 12.4 Aplicativos React Native — P1
- [ ] Aprovar especificação de handoff do documento 24.
- [ ] Definir mapa de telas e matriz de paridade Cliente/Admin.
- [ ] Definir autenticação, secure storage, push, deep links e operação offline limitada.
- [ ] Validar Android/iOS, acessibilidade, rede instável e builds por ambiente.


---

# 13. Marketing, analytics e retenção — complemento da revisão

## 13.1 Campanhas, links e afiliados — P1
- [ ] Aprovar taxonomia de canais, fontes, mídias e campanhas.
- [ ] Definir cadastro, status e ciclo de vida das campanhas.
- [ ] Definir links curtos first-party, QR Codes e códigos de panfletagem por arte/lote/região/evento.
- [ ] Definir cadastro de afiliados, termos e regras comerciais versionadas.
- [ ] Definir janela/modelo de atribuição e prioridade de cupom/link.
- [ ] Definir prevenção de fraude e revisão humana.
- [ ] Definir se/como comissão será calculada e conciliada.

## 13.2 Rastreamento e privacidade — P0
- [ ] Aprovar taxonomia de eventos e payload mínimo.
- [ ] Definir identificador anônimo first-party, sessão e expiração.
- [ ] Definir associação anon → conta no login e comportamento no logout.
- [ ] Validar base legal, transparência, consentimento quando aplicável e direitos do titular.
- [ ] Separar analytics, auditoria, segurança e transações.
- [ ] Garantir que compra/pagamento derivem do backend, nunca de pixel do navegador.
- [ ] Definir limites de lote, rate limit, deduplicação e índices.

## 13.3 KPIs e consolidação — P0
- [ ] Aprovar catálogo de KPIs, fórmulas, denominadores, timezone e filtros.
- [ ] Definir agregados diários/mensais por produto, categoria, campanha e canal.
- [ ] Definir retenção por classe de dado com validação jurídica/privacidade.
- [ ] Implementar simulação e execução idempotente de consolidação.
- [ ] Verificar contagens/totais/checksums antes de qualquer expurgo.
- [ ] Separar botão/ação de consolidação da ação de expurgo.
- [ ] Testar falhas, reexecução, concorrência e divergência.
- [ ] Garantir que dados transacionais/legais não sejam atingidos.
