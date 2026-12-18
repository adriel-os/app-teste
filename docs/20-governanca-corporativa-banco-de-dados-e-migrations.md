# 20 — Governança Corporativa de Banco de Dados e Migrations

**Classificação:** P0 — Controle crítico de mudança  
**Estado:** Estratégia proposta para aprovação; não implementada  
**Escopo:** PostgreSQL/Supabase, schemas `app_dev`, `app_staging` e `public`, migrations, releases e operações de banco.

## 1. Objetivo e princípios

Estabelecer controles de mudança de banco inspirados em práticas de instituições financeiras e empresas de alta criticidade, proporcionais ao porte atual do produto.

Princípios obrigatórios:

1. **Fonte única da verdade:** código, migrations e documentação ficam versionados no GitHub.
2. **Imutabilidade:** migration aplicada em ambiente compartilhado não é editada; correções são novas migrations.
3. **Segregação de funções:** quem propõe não deve ser a única pessoa a revisar e autorizar uma mudança crítica.
4. **Menor privilégio:** aplicação, operador e runner têm credenciais e permissões diferentes.
5. **Destino explícito:** toda execução declara projeto, ambiente e schema; nunca confiar em defaults ambíguos.
6. **Promoção do mesmo artefato:** o mesmo conteúdo SQL, identificado por hash, percorre DEV, STAGING e PROD.
7. **Falha segura:** dúvida de destino, checksum, compatibilidade, permissão ou estado interrompe a execução.
8. **Rastreabilidade:** toda mudança tem autor, revisor, aprovador, commit, artefato, ticket/justificativa, execução e resultado.
9. **Recuperabilidade:** backup não é considerado suficiente sem teste de restauração.
10. **Evidência:** aprovação e sucesso precisam ser demonstráveis por registros, logs e testes.

## 2. Topologia e limites de confiança

Topologia aprovada pelo responsável pelo produto:

| Ambiente | Projeto | Schema |
|---|---|---|
| DEV | `app-teste-production` | `app_dev` |
| STAGING | `app-teste-production` | `app_staging` |
| PROD | `app-teste-production` | `public` |

A separação por schema organiza os objetos PostgreSQL, mas **não equivale a isolamento de projetos/instâncias**. Auth, Storage, credenciais do projeto, recursos e serviços compartilhados exigem controles adicionais.

Controles obrigatórios:
- [ ] Não usar dados pessoais reais em DEV/STAGING por padrão.
- [ ] Usar contas, arquivos e dados de teste identificáveis e descartáveis.
- [ ] Separar credenciais de execução por ambiente sempre que tecnicamente possível.
- [ ] Restringir quem pode executar SQL privilegiado.
- [ ] Proibir credenciais privilegiadas em frontend, repositório, logs e ferramentas locais sem proteção.
- [ ] Restringir permissões de cada role PostgreSQL por schema.
- [ ] Definir explicitamente schemas expostos à Data API e grants correspondentes.
- [ ] Habilitar RLS nas tabelas expostas e validar policies; RLS não substitui grants nem isolamento de schema.
- [ ] Definir controles de Storage/Auth compartilhados antes de usar dados de clientes.
- [ ] Avaliar separação em projetos Supabase distintos antes de operação comercial ou caso os requisitos de risco exijam isolamento forte.

**Regra de segurança:** nenhuma migration de DEV ou STAGING pode ser executada em `public` por inferência, variável ausente ou valor padrão. O runner deve falhar se o destino não estiver explicitamente autorizado.

## 3. Papéis e segregação de responsabilidades

Papéis funcionais mínimos:

| Papel | Responsabilidade | Limite |
|---|---|---|
| Autor | Propõe mudança, escreve SQL, descreve impacto e testes | Não aprova sozinho mudança crítica |
| Revisor técnico | Revisa SQL, performance, compatibilidade e integridade | Não substitui aprovação de segurança |
| Revisor de segurança | Revisa grants, RLS, funções, views, dados e exposição | Pode bloquear por risco |
| Aprovador de produção | Autoriza janela e execução em PROD | Deve ser distinto do executor quando houver equipe |
| Executor automatizado | Executa artefato aprovado com credencial restrita | Não decide nem altera o SQL |
| Auditor/operador | Consulta evidências, logs, ledger e reconciliação | Sem permissão de escrita desnecessária |

Na fase de equipe reduzida, uma pessoa pode acumular funções operacionais por necessidade, mas o processo deve preservar revisão independente sempre que possível. Para mudanças críticas em produção, exigir duas confirmações humanas distintas antes da execução; se isso ainda não for operacionalmente possível, registrar a exceção, seu prazo e controles compensatórios. Não simular uma segregação que não existe.

## 4. Classificação de risco das mudanças

Toda migration recebe classificação antes da aprovação.

### Classe 0 — Rotineira e compatível
Exemplos: adicionar tabela isolada, coluna nullable, índice não bloqueante em ambiente controlado.

Controles:
- revisão técnica;
- testes automatizados;
- execução DEV e STAGING;
- aprovação de release conforme pipeline.

### Classe 1 — Sensível
Exemplos: alterar constraints, índices grandes, policies RLS, views, funções, triggers, grants, tabelas com volume relevante.

Controles adicionais:
- revisão de segurança;
- estimativa de lock, duração e impacto;
- plano de monitoramento;
- teste com volume representativo;
- aprovação explícita antes de PROD.

### Classe 2 — Crítica ou potencialmente destrutiva
Exemplos: remover/renomear coluna ou tabela, transformação de dados irreversível, mudança de chave, alteração de permissões privilegiadas, migração de dados pessoais/financeiros, alteração que possa interromper checkout, estoque ou OS.

Controles adicionais:
- análise de impacto formal;
- aprovação por duas pessoas distintas;
- backup/recuperação verificados;
- plano de execução e de contingência;
- janela autorizada;
- validação pós-execução;
- plano de reversão ou migration compensatória;
- acompanhamento após a mudança.

Nenhuma classificação substitui análise técnica. Se houver dúvida, usar a classe de maior risco.

## 5. Padrão de autoria e conteúdo das migrations

- [ ] Criar migrations pela ferramenta/versionamento oficial adotado no repositório.
- [ ] Usar identificador temporal único e nome descritivo.
- [ ] Manter SQL e código dependente no mesmo repositório e em commits rastreáveis.
- [ ] Qualificar objetos com o schema correto; evitar depender de `search_path` implícito.
- [ ] Não usar SQL dinâmico para montar schema a partir de entrada não validada.
- [ ] Evitar `DROP`, `TRUNCATE`, `CASCADE` e alterações destrutivas sem justificativa e aprovação específicas.
- [ ] Definir constraints, índices, defaults e nulabilidade explicitamente.
- [ ] Considerar locks, tamanho de tabela, duração e impacto em consultas.
- [ ] Usar transações quando suportadas e seguras para a operação.
- [ ] Para operações que não podem ocorrer em transação, documentar o motivo e a recuperação.
- [ ] Incluir comentários e documentação quando a regra não for óbvia.
- [ ] Incluir validações pós-migration.
- [ ] Nunca inserir dados pessoais, senhas, tokens ou secrets em SQL versionado.
- [ ] Não editar migration já aplicada em qualquer ambiente compartilhado.
- [ ] Corrigir por nova migration, preservando histórico.

Cada mudança deve ter descrição contendo:
- motivo e requisito/ticket;
- objetos afetados;
- schema(s) de destino;
- classificação de risco;
- compatibilidade com versões anterior e nova da aplicação;
- impacto esperado em locks/performance;
- estratégia de dados;
- testes executados;
- plano de contingência;
- aprovação exigida.

## 6. Pipeline obrigatório de mudança

### Fase A — Proposta
1. Abrir Pull Request.
2. Vincular requisito, issue ou justificativa.
3. Descrever impacto e classificar risco.
4. Incluir SQL, testes e plano de execução.
5. Identificar explicitamente os schemas permitidos.

### Fase B — Revisão automatizada
1. Verificar formatação e sintaxe.
2. Verificar nomes e unicidade de migrations.
3. Detectar operações perigosas.
4. Verificar referências a schemas e objetos.
5. Verificar ausência de secrets e dados sensíveis.
6. Executar testes de build, tipos e regras afetadas.
7. Calcular SHA-256 do conteúdo final de cada migration.
8. Bloquear alteração de migration previamente aplicada ou aprovada.

A análise estática é uma barreira adicional, não substitui revisão humana.

### Fase C — Revisão humana
1. Revisão técnica por pessoa diferente do autor, quando possível.
2. Revisão de segurança para RLS, grants, views, funções, triggers, Storage ou dados pessoais.
3. Revisão operacional para mudanças de alto risco.
4. Registrar comentários resolvidos e aprovações.
5. Bloquear merge se houver solicitação de mudança aberta.

### Fase D — DEV
1. O runner recebe alvo explícito `app_dev`.
2. Verifica identidade do projeto e schema.
3. Obtém lock exclusivo de execução.
4. Confere ledger, versão e checksum.
5. Executa migration.
6. Valida objetos, constraints, grants, RLS e dados.
7. Registra resultado e evidências.
8. Executa testes automatizados da aplicação.

### Fase E — STAGING
1. Promover o mesmo commit e os mesmos bytes SQL aprovados.
2. Confirmar alvo explícito `app_staging`.
3. Repetir verificações de identidade, lock, ledger e checksum.
4. Aplicar migration.
5. Executar regressão, segurança, integração e E2E.
6. Validar compatibilidade entre aplicação e schema.
7. Registrar aceite de homologação.

### Fase F — Produção
1. Criar release imutável vinculada ao commit.
2. Gerar resumo do que será alterado e dos riscos.
3. Confirmar backup e possibilidade de restauração.
4. Obter aprovação explícita para PROD.
5. Confirmar janela e responsável de plantão.
6. O runner valida projeto e schema `public` por allowlist.
7. Exigir confirmação adicional de destino para Classe 2.
8. Aplicar somente o artefato aprovado e testado em STAGING.
9. Validar resultado e executar smoke tests.
10. Atualizar metadados de release somente após confirmação.
11. Monitorar e encerrar a mudança com evidências.

**Proibido:** editar SQL manualmente entre STAGING e PROD, executar comandos de produção fora do processo autorizado ou usar o painel para mudanças estruturais sem migration e registro.

## 7. Runner de migrations: requisitos técnicos

O runner será um componente privilegiado e pequeno, com comportamento previsível.

### Identidade e destino
- [ ] Receber ambiente e schema por parâmetros explícitos.
- [ ] Validar combinação permitida: DEV → `app_dev`; STAGING → `app_staging`; PROD → `public`.
- [ ] Validar identificador do projeto Supabase esperado.
- [ ] Falhar se ambiente, projeto ou schema estiver ausente ou inconsistente.
- [ ] Não aceitar destino arbitrário enviado por usuário ou workflow não autorizado.
- [ ] Não usar `search_path` como único controle de destino.

### Execução
- [ ] Usar credencial restrita ao propósito de migration.
- [ ] Não compartilhar credencial do runner com a aplicação.
- [ ] Adquirir advisory lock ou mecanismo equivalente por projeto/schema.
- [ ] Aplicar migrations em ordem determinística.
- [ ] Verificar checksum antes da execução.
- [ ] Recusar checksum diferente de migration já registrada.
- [ ] Registrar início, fim, status, duração, executor, commit, release e erro sanitizado.
- [ ] Registrar sucesso somente após execução e validações exigidas.
- [ ] Em falha, parar a sequência e não marcar migration como concluída.
- [ ] Ser seguro contra reexecução e concorrência.
- [ ] Não imprimir credenciais ou dados sensíveis.

### Permissões
- [ ] Separar role de aplicação, role de leitura/diagnóstico e role de migration.
- [ ] Restringir DDL à role de migration.
- [ ] Revogar privilégios desnecessários de `PUBLIC`, `anon` e `authenticated`.
- [ ] Revisar funções `SECURITY DEFINER`, views e grants como parte do processo.
- [ ] Guardar credenciais em secret manager/ambiente protegido, nunca no Git.

**Nota:** a ferramenta e o modo de execução ainda precisam ser validados em prova de conceito. Não assumir que o histórico padrão do Supabase CLI fornece ledger independente por schema. A CLI pode continuar sendo usada para gerar e administrar arquivos, mas o mecanismo de promoção e registro precisa demonstrar o comportamento requerido.

## 8. Ledger, checksums e configuração

Manter três camadas distintas:

### 8.1 Arquivos versionados
Os SQLs oficiais no GitHub são a fonte da intenção de mudança.

### 8.2 Ledger de execução
Registrar cada aplicação por projeto, schema e versão. Campos conceituais mínimos:
- project_ref;
- target_schema;
- migration_version;
- migration_name;
- checksum_sha256;
- source_commit_sha;
- release_version;
- execution_status;
- started_at;
- finished_at;
- executed_by;
- duration_ms;
- sanitized_error;
- validation_result.

Restrições:
- unicidade de (project_ref, target_schema, migration_version);
- checksum imutável após sucesso;
- status de falha não equivale a sucesso;
- registros de produção protegidos contra alteração pela aplicação;
- histórico consultável para auditoria.

### 8.3 Estado operacional
A tabela `system_configuration` descrita no documento 18 representa a release/estado atual do schema. Ela não substitui o ledger histórico.

Atualizar `last_migration_version` e `database_updated_at` somente após a migration e suas validações terminarem com sucesso. Registrar versão do código e horários de aplicação de forma independente.

## 9. Compatibilidade e evolução de schema

Adotar **Expand → Migrate → Switch → Contract**:

1. **Expand:** adicionar estrutura nova sem quebrar código atual.
2. **Migrate:** preencher/transformar dados em lotes controlados, com checkpoint e reconciliação.
3. **Switch:** publicar código que passa a usar a estrutura nova, mantendo compatibilidade durante a transição.
4. **Contract:** remover estrutura antiga em release posterior, após comprovar que nenhum código ou processo depende dela.

Regras:
- Não combinar mudança destrutiva e troca de aplicação em um único passo quando puder ser separado.
- Backfill grande deve ser retomável, observável e limitado para não degradar produção.
- Definir critérios de conclusão e reconciliação de contagens/valores.
- Não presumir que rollback de código reverte o banco.
- Preferir forward-fix ou migration compensatória.
- Rollback destrutivo automático é proibido.

## 10. Backup, recuperação e continuidade

Antes de mudança Classe 2:
- [ ] Confirmar backup disponível e horário do último backup.
- [ ] Confirmar retenção e capacidade de recuperação point-in-time conforme plano/serviço contratado.
- [ ] Verificar que backup cobre os dados/objetos necessários.
- [ ] Definir RPO e RTO aprovados pelo negócio.
- [ ] Definir plano de restauração e responsável.
- [ ] Avaliar se restauração afetará todos os schemas do projeto compartilhado.
- [ ] Planejar recuperação sem sobrescrever dados válidos posteriores, quando aplicável.
- [ ] Registrar autorização de execução.

Testes periódicos:
- [ ] Restaurar backup em ambiente isolado.
- [ ] Verificar integridade referencial e consistência funcional.
- [ ] Medir RPO/RTO obtidos.
- [ ] Registrar evidência e corrigir falhas.

**Risco específico:** como os três ambientes estão no mesmo projeto, uma restauração em nível de projeto pode afetar mais de um schema/ambiente. O procedimento de recuperação deve considerar esse acoplamento; não presumir restauração independente por schema sem validar tecnicamente.

## 11. Monitoramento, alertas e reconciliação

Monitorar:
- migrations pendentes, falhas e duração anormal;
- divergência de checksum;
- tentativas de execução em schema não permitido;
- alterações de DDL fora do pipeline;
- drift entre schema real e migrations versionadas;
- falha de RLS/grants/advisors;
- locks longos e degradação de consultas;
- inconsistência entre release, commit e ledger;
- falhas de backup e restauração.

Alertas críticos devem identificar projeto, schema, migration, commit e horário, sem incluir segredos ou dados pessoais.

Executar reconciliação periódica entre:
1. migrations versionadas;
2. ledger por schema;
3. estado real do banco;
4. `system_configuration`;
5. release ativa da aplicação.

## 12. Gestão de incidentes e exceções

Toda execução malsucedida deve:
1. interromper a sequência;
2. preservar logs e evidências;
3. impedir promoção para o próximo ambiente;
4. identificar se a transação foi revertida ou parcialmente aplicada;
5. avaliar impacto e integridade dos dados;
6. abrir incidente/tarefa corretiva;
7. obter autorização antes de qualquer reparo manual;
8. criar migration corretiva versionada sempre que possível;
9. repetir testes em DEV e STAGING antes de produção.

Exceção emergencial:
- somente para risco operacional ou de segurança justificado;
- autorização registrada por responsável designado;
- escopo e duração mínimos;
- execução por canal controlado;
- evidência completa;
- regularização posterior em migration versionada;
- revisão pós-incidente e prevenção de recorrência.

Não usar “emergência” para contornar revisão ou acelerar entrega comum.

## 13. Evidências obrigatórias por mudança

Cada mudança deve deixar um pacote de evidências:
- PR e revisões;
- classificação de risco;
- commit e release;
- artefato SQL e checksum;
- ambientes/schemas onde foi executada;
- aprovações;
- logs de execução;
- resultado de testes e validações;
- referência ao backup/recuperação quando exigido;
- resultado de smoke tests;
- incidentes/exceções, se houver;
- responsável pelo encerramento.

Retenção e acesso às evidências devem ser definidos na política de auditoria do projeto.

## 14. Prova de conceito antes de produção

Não aplicar migrations de negócio em produção antes de demonstrar:

- [ ] Uma migration de teste é aplicada apenas em `app_dev`.
- [ ] A mesma migration, com o mesmo checksum, é promovida a `app_staging`.
- [ ] O mesmo artefato é aprovado e promovido a `public`.
- [ ] Destino ausente ou incorreto faz o runner falhar.
- [ ] Tentativa de aplicar migration de DEV em PROD sem aprovação é bloqueada.
- [ ] Reexecução não duplica alterações.
- [ ] Execução concorrente é bloqueada por lock.
- [ ] Checksum alterado é detectado e bloqueado.
- [ ] Falha simulada não é registrada como sucesso.
- [ ] Ledger e `system_configuration` ficam consistentes.
- [ ] Permissões impedem a aplicação de executar DDL.
- [ ] RLS e grants são verificados.
- [ ] Logs não expõem secrets.
- [ ] Restauração de backup é demonstrada em ambiente isolado.
- [ ] Processo de forward-fix é exercitado.

## 15. Critérios de aprovação da estratégia

A estratégia só será considerada aprovada quando:
- [ ] Papéis, revisões e aprovações estiverem definidos.
- [ ] Runner tiver prova de conceito concluída.
- [ ] Destino por schema estiver protegido por allowlist e validação de projeto.
- [ ] Ledger e checksum forem testados.
- [ ] Pipeline promover o mesmo artefato entre ambientes.
- [ ] Segurança de roles, grants, RLS e recursos compartilhados estiver documentada.
- [ ] Procedimento de backup e recuperação for testado.
- [ ] Evidências de auditoria forem produzidas automaticamente.
- [ ] Riscos residuais do projeto Supabase compartilhado forem aceitos explicitamente.

## 16. Implantação gradual dos controles

**Etapa 1 — Fundação**
- convenção de migrations;
- proteção de branches e PR;
- classificação de risco;
- checklist de revisão;
- credenciais protegidas.

**Etapa 2 — Execução controlada**
- runner com seleção explícita de schema;
- lock;
- ledger por schema;
- checksum;
- logs estruturados.

**Etapa 3 — Promoção e auditoria**
- pipeline DEV → STAGING → PROD;
- aprovação de produção;
- evidências automáticas;
- reconciliação de release e banco.

**Etapa 4 — Resiliência**
- backup e restauração testados;
- monitoramento de drift;
- simulação de incidentes;
- revisão periódica de acessos e exceções.

Não declarar conformidade de nível bancário ou certificação com base apenas neste documento. A estratégia é um padrão interno de engenharia e governança; controles regulatórios, auditorias independentes, segregação física e requisitos formais dependem de avaliação específica.

## 17. Relação com outros documentos

- `docs/18-versionamento-de-releases-e-migrations.md`: versão, ledger e configuração do sistema.
- `docs/19-checklist-auditoria-e-fechamento-de-requisitos.md`: acompanhamento e aprovação dos requisitos.
- `docs/03-seguranca.md`: permissões, RLS, segredos e auditoria.
- `docs/02-arquitetura.md`: ambientes e topologia.
