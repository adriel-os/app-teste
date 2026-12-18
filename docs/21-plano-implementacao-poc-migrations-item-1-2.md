# 21 — Plano de Implementação e Prova de Conceito do Item 1.2

**Prioridade:** P0  
**Status:** Proposta de execução — não aprovada/implementada  
**Escopo:** selecionar, construir e validar o mecanismo de migrations antes de qualquer schema de negócio.  
**Documento pai:** `docs/19-checklist-auditoria-e-fechamento-de-requisitos.md` — item 1.2.  
**Governança:** `docs/20-governanca-corporativa-banco-de-dados-e-migrations.md`.

## 1. Objetivo e limites

Demonstrar, com evidências reproduzíveis, que uma migration versionada no GitHub pode ser aplicada no destino correto, uma única vez, com integridade de conteúdo, exclusão mútua, registro auditável e recuperação controlada.

Topologia já aprovada e mantida:

| Ambiente | Projeto Supabase | Schema-alvo |
|---|---|---|
| DEV | `app-teste-production` | `app_dev` |
| STAGING | `app-teste-production` | `app_staging` |
| PROD | `app-teste-production` | `public` |

Esta prova de conceito (PoC) não cria tabelas de negócio, não configura Auth/Storage, não altera produção e não autoriza execução de DDL no projeto compartilhado. A implementação só começa após aprovação explícita do plano e confirmação do ambiente seguro de teste.

## 2. Decisão técnica a validar

### 2.1 Fonte oficial dos arquivos

- Manter um único diretório oficial: `supabase/migrations/`.
- Manter arquivos SQL imutáveis após terem sido aplicados em qualquer ambiente.
- Usar a Supabase CLI para geração/gestão dos arquivos, após fixar e registrar sua versão no repositório.
- Antes de adotar qualquer comando, registrar a saída de `supabase --version` e consultar `--help` da versão instalada.
- Não assumir que o histórico padrão da CLI oferece ledger independente por schema. Isso será testado; se não atender, não será usado como mecanismo único de promoção.
- Não manter cópias divergentes de migrations por ambiente.

### 2.2 Runner candidato

Avaliar um runner pequeno e versionado no próprio repositório, executado apenas em pipeline controlado e conectado ao PostgreSQL por credencial protegida. A CLI permanece responsável pelo fluxo de arquivos; o runner será responsável por validar o destino e executar/registrar a promoção por schema, caso a PoC confirme essa necessidade.

O runner deverá:
1. Receber um ambiente enumerado, nunca um schema arbitrário.
2. Resolver internamente a matriz fixa DEV → `app_dev`, STAGING → `app_staging`, PROD → `public`.
3. Validar o project ref esperado (`bndpyabpfpxlrcyjknrv`) antes de qualquer DDL.
4. Recusar ambiente, project ref ou schema ausente, desconhecido ou incompatível.
5. Calcular SHA-256 dos bytes exatos do arquivo SQL.
6. Adquirir lock transacional/advisory por projeto e schema.
7. Consultar ledger antes de executar.
8. Recusar versão já aplicada com checksum diferente.
9. Executar em ordem determinística e parar no primeiro erro.
10. Registrar sucesso somente após execução e verificações posteriores.
11. Não imprimir connection strings, senhas, tokens ou dados sensíveis.

A credencial do runner não poderá estar no frontend, em variáveis `NEXT_PUBLIC_*`, no Git ou em logs. Não usar a chave `service_role` como credencial de banco por conveniência. A opção de autenticação/conexão será selecionada após verificar os mecanismos atuais do Supabase e testar o menor privilégio viável.

### 2.3 Ledger

PoC deve comparar duas opções:
- histórico nativo da Supabase CLI;
- ledger próprio com unicidade por projeto + schema + versão e checksum imutável.

Se o ledger próprio for necessário, avaliar um schema de controle não exposto à Data API, por exemplo `migration_control`, com grants mínimos e sem acesso da aplicação. A criação desse schema/tabela só poderá ocorrer depois de autorização explícita. Não presumir que schemas isolam Auth, Storage, Edge Functions ou demais recursos globais do projeto.

Campos mínimos conceituais:
- project_ref, target_schema;
- migration_version, migration_name;
- checksum_sha256, source_commit_sha;
- execution_status;
- started_at, finished_at, duration_ms;
- executor_identity;
- sanitized_error;
- validation_result.

Restrição lógica: uma versão por projeto/schema. Um registro de falha nunca será interpretado como sucesso. O ledger não poderá ser editado pela role normal da aplicação.

## 3. Plano de execução por fases

### Fase 0 — Preparação sem escrita no banco

1. Revisar os documentos 18, 19 e 20.
2. Confirmar que o projeto remoto continua sem DDL de negócio e que os schemas-alvo estão no estado esperado.
3. Registrar versões de Supabase CLI, runtime e dependências do runner.
4. Consultar documentação oficial atual sobre migrations, CLI, conexão PostgreSQL, permissões e locks.
5. Criar branch de trabalho e PR para os arquivos de configuração/código da PoC.
6. Definir um banco local descartável ou outro alvo isolado aprovado para testes destrutivos.
7. Proibir uso de `public` remoto como alvo de testes automatizados.

**Saída:** relatório de pré-requisitos, versões fixadas e desenho técnico revisado.

### Fase 1 — Teste de capacidade da ferramenta

1. Criar migration de teste exclusivamente no repositório/ambiente descartável.
2. Verificar geração, ordenação, listagem e detecção de pendências na CLI.
3. Testar o comportamento com dois schemas não produtivos.
4. Verificar se o histórico nativo diferencia execução por schema de forma confiável.
5. Documentar limitações, comandos e resultados reais; não inferir comportamento pela documentação genérica.

**Critério:** decisão registrada entre CLI nativa isolada ou CLI + runner/ledger complementar.

### Fase 2 — Runner mínimo e ledger

Implementar somente após a Fase 1:
- allowlist de ambiente/schema/project ref;
- validação fail-closed;
- checksum SHA-256;
- lock contra concorrência;
- ledger e unicidade;
- execução ordenada;
- transação quando suportada;
- log estruturado e sanitizado;
- validação pós-execução.

Não desenvolver funcionalidades genéricas além do necessário para os testes definidos.

### Fase 3 — Testes negativos e de resiliência

Executar em ambiente descartável:
1. Ambiente ausente.
2. Ambiente desconhecido.
3. Schema incompatível com ambiente.
4. Project ref incorreto.
5. Migration já aplicada com mesmo checksum.
6. Migration já aplicada com checksum alterado.
7. Duas execuções simultâneas.
8. Erro SQL proposital antes do fim.
9. Interrupção do processo durante a execução.
10. Falha de conexão antes e durante a operação.
11. Tentativa de usar credencial da aplicação para DDL.
12. Tentativa de inserir/alterar ledger sem permissão.
13. Tentativa de executar migration fora da ordem.
14. Verificação de que logs não revelam segredos.

Para cada cenário, registrar resultado esperado, resultado observado, logs sanitizados e aprovação/reprovação.

### Fase 4 — Promoção controlada DEV → STAGING

Somente após aprovação das fases anteriores e autorização para usar os schemas remotos não produtivos:

1. Preparar uma migration inofensiva e identificada como PoC.
2. Registrar commit e checksum do arquivo.
3. Aplicar em `app_dev`.
4. Confirmar objeto criado, ledger e checksum.
5. Promover exatamente os mesmos bytes para `app_staging`.
6. Confirmar que não houve edição ou regeneração do SQL entre os ambientes.
7. Reexecutar e provar idempotência operacional (não reaplicar DDL já registrada).
8. Remover o objeto de teste por procedimento controlado e registrar a limpeza, sem apagar o histórico de execução.

Nenhuma execução em `public` faz parte desta fase.

### Fase 5 — Simulação de promoção para PROD

A promoção para produção será validada inicialmente em simulação, sem conexão de escrita a `public`:
- gerar plano de execução;
- validar bloqueio por ausência de aprovação;
- validar bloqueio por checksum/commit divergente;
- validar exigência de aprovação e identidade do executor;
- comprovar que o pipeline não possui caminho automático de teste para produção.

Uma execução real em `public` exige nova autorização explícita, janela aprovada, backup/recuperação confirmados e PoC DEV/STAGING aprovada. A aprovação desta estratégia não equivale a autorização para executar migration em produção.

## 4. Matriz de testes e evidências

| Teste | Resultado obrigatório | Evidência |
|---|---|---|
| Destino permitido | Somente schema mapeado para ambiente | Log + teste automatizado |
| Destino inválido | Bloqueio antes de DDL | Log de recusa |
| Project ref errado | Bloqueio antes de DDL | Log de recusa |
| Mesmo arquivo/mesmo destino | Não reaplica | Ledger + estado do schema |
| Mesmo número/checksum diferente | Bloqueio | Erro controlado |
| Concorrência | Uma execução obtém lock; outra aguarda ou falha com segurança | Logs correlacionados |
| Falha SQL | Não registra sucesso; sequência para | Ledger + estado do banco |
| Repetição após falha | Retomada definida sem duplicação ou falsa conclusão | Relatório de recuperação |
| Credencial da aplicação | Não consegue DDL nem alterar ledger | Teste de permissões |
| Promoção | Mesmo commit e checksum em cada estágio | Artefatos e logs |
| Segredos | Nenhum segredo em logs/artefatos | Varredura automatizada |

Guardar evidências no PR ou artefato de CI com retenção definida. Não incluir valores de secrets, dados pessoais ou connection strings.

## 5. Critérios de aprovação do item 1.2

O item 1.2 só poderá ser marcado como aprovado quando todos forem verdadeiros:

- [ ] Ferramenta e versões estão fixadas e justificadas.
- [ ] O comportamento de histórico por schema foi testado e documentado.
- [ ] Runner ou mecanismo nativo aprovado valida projeto e schema por allowlist.
- [ ] Ledger por ambiente/schema e checksum foram demonstrados.
- [ ] Lock e concorrência foram testados.
- [ ] Reexecução, falha parcial e recuperação foram testadas.
- [ ] Credenciais e permissões impedem DDL pela aplicação comum.
- [ ] O mesmo artefato foi promovido de DEV para STAGING sem alteração.
- [ ] Produção está protegida por aprovação explícita e bloqueio fail-closed.
- [ ] Logs e evidências são suficientes para reconstruir quem executou o quê, quando, onde e com qual resultado.
- [ ] Riscos residuais da topologia de projeto compartilhado foram documentados e aceitos.
- [ ] Nenhuma alteração estrutural foi feita manualmente em produção.

## 6. Governança e autorizações

- O responsável pelo produto aprova a estratégia e cada mudança de escopo/custo.
- O autor da migration não deve ser o único revisor de mudança crítica.
- Mudanças Classe 2 seguem as aprovações reforçadas do documento 20.
- Qualquer alteração no projeto Supabase, criação de schema/tabela de controle, grants, roles, secrets ou execução remota exige autorização específica antes da ação.
- Esta PoC não autoriza criação de tabelas de negócio nem execução em `public`.
- Se uma ferramenta falhar repetidamente, interromper e reavaliar a abordagem em vez de repetir comandos sem diagnóstico.

## 7. Referências oficiais a verificar durante a PoC

- [Supabase — Database migrations](https://supabase.com/docs/guides/local-development/database-migrations)
- [Supabase — Declarative database schemas](https://supabase.com/docs/guides/local-development/declarative-database-schemas)
- [Supabase CLI — Reference](https://supabase.com/docs/reference/cli/introduction)
- [PostgreSQL — Advisory Locks](https://www.postgresql.org/docs/current/explicit-locking.html)

A documentação oficial pode mudar. Registrar a data da consulta e a versão da CLI usada nos testes.

## 8. Resultado esperado

Ao final, deve existir:
1. PR aprovado com runner/configuração de PoC;
2. relatório de escolha da ferramenta;
3. testes automatizados positivos e negativos;
4. evidências de DEV/STAGING, se autorizados;
5. matriz de permissões e credenciais;
6. procedimento de recuperação;
7. decisão formal sobre aprovação ou pendências do item 1.2.

Até a aprovação desses artefatos, o item 1.2 permanece **Em andamento** e migrations de negócio continuam bloqueadas.
