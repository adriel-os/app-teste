# 18 — Versionamento de releases, migrations e configuração do sistema

## Objetivo e prioridade

Esta capacidade é **prioridade P0 de fundação**. Antes de automatizar deploys de produção, o projeto deve conseguir provar qual código está publicado em cada ambiente e qual estado de banco esse código espera/encontrou. Código e banco são componentes versionados e coordenados de uma mesma release.

## Topologia aprovada

- Um único projeto Supabase: `app-teste-production` (ref `bndpyabpfpxlrcyjknrv`).
- `app_dev`: desenvolvimento.
- `app_staging`: homologação/Preview.
- `public`: produção.
- O projeto CRM antigo permanece independente e intocado.
- Os schemas separam tabelas, funções e objetos PostgreSQL, mas não criam isolamento completo de projeto: Supabase Auth e Storage são compartilhados. Dados de teste, contas e arquivos devem ser planejados considerando esse compartilhamento.

## Tabela de configuração por schema

Criar uma tabela `system_configuration` dentro de cada schema de aplicação (`app_dev`, `app_staging` e `public`). Cada schema terá uma única linha ativa para identificar o estado implantado naquele ambiente. A tabela é um ponteiro operacional para a release atual; não substitui o histórico detalhado das migrations.

Campos mínimos:

| Campo | Tipo conceitual | Regra |
|---|---|---|
| `id` | UUID | Chave primária; linha singleton por schema. |
| `environment` | texto/enum | `development`, `staging` ou `production`, coerente com o schema. |
| `release_version` | texto | Versão SemVer ou identificador imutável da release implantada. |
| `git_commit_sha` | texto | SHA completo do commit exato publicado. |
| `last_migration_version` | texto | Identificador da última migration aplicada com sucesso nesse schema; nulo apenas antes da primeira migration. |
| `app_updated_at` | timestamptz | Data/hora UTC em que a versão do aplicativo foi publicada/ativada com sucesso. |
| `database_updated_at` | timestamptz | Data/hora UTC em que a última migration registrada nesse schema terminou com sucesso. |
| `updated_at` | timestamptz | Data/hora UTC da última atualização da própria linha. |

Regras adicionais:

- A linha deve ser singleton, protegida por constraint/estratégia equivalente, e atualizada transacionalmente pelo pipeline/runner confiável.
- `app_updated_at` e `database_updated_at` são independentes: um deploy sem migration atualiza somente o primeiro; uma aplicação de migration atualiza o segundo. A release só é considerada concluída quando código, schema e metadados estiverem consistentes.
- Atualizar `last_migration_version` e `database_updated_at` somente após confirmação de sucesso da migration. Não marcar uma migration falha como aplicada.
- Não armazenar chaves, tokens, URLs privadas, senhas ou qualquer segredo nessa tabela.
- Restringir escrita ao mecanismo de deploy/migration no servidor. O frontend e usuários comuns não podem alterar esses valores.
- A tabela deve ser acessível para diagnóstico apenas conforme política de segurança; não expor detalhes internos desnecessários pela API pública.

## Histórico e execução das migrations

- As migrations ficam versionadas em `supabase/migrations` no mesmo repositório e commit que introduz a mudança de código dependente delas.
- Identificadores de migration são únicos e ordenáveis, preferencialmente timestamps gerados pela Supabase CLI. Nunca editar uma migration já aplicada em ambiente compartilhado; corrigir por nova migration.
- A aplicação e o histórico precisam ser independentes por schema. Registrar cada aplicação pela combinação `(target_schema, migration_version)` em um ledger controlado, ou solução equivalente testada.
- Não presumir que o histórico padrão do Supabase CLI, sozinho, separa a aplicação em `app_dev`, `app_staging` e `public`. Definir e validar o runner antes da primeira migration de negócio.
- Migrations devem qualificar explicitamente o schema-alvo ou receber o alvo de forma segura pelo runner; não depender implicitamente do `search_path` padrão.
- O runner deve impedir execução concorrente no mesmo schema, verificar checksum/conteúdo para detectar alteração de migration e falhar fechado diante de divergência.
- Cada migration deve ser testada em desenvolvimento, promovida para staging e só então produção, com aprovação explícita para produção.

## Sequência de release

1. Fixar o commit e a versão imutável da release.
2. Validar lint, typecheck, testes e conjunto de migrations.
3. Confirmar explicitamente o ambiente e o schema de destino.
4. Comparar migrations do commit com o ledger daquele schema e aplicar somente as pendentes, em ordem.
5. Verificar o resultado no banco; registrar a migration e `database_updated_at` somente após sucesso.
6. Publicar/ativar o código compatível com o schema resultante.
7. Atualizar `release_version`, `git_commit_sha` e `app_updated_at` em `system_configuration` após deploy bem-sucedido.
8. Executar smoke tests e confirmar que a versão do código, o schema e o ledger correspondem. Se qualquer etapa falhar, interromper a promoção e emitir alerta.

## Compatibilidade, rollback e segurança

- Usar Expand and Contract para alterações incompatíveis: adicionar estruturas compatíveis, migrar dados, publicar código compatível, validar e remover estruturas antigas somente em release posterior.
- Rollback de código não desfaz migrations automaticamente. Não executar rollback destrutivo automático.
- Mudanças destrutivas exigem aprovação explícita, backup/recuperação verificados e plano de reversão ou migration compensatória.
- Bloquear deploy quando o ambiente/schema não puder ser comprovado, houver migration pendente/falha, checksum divergente ou incompatibilidade entre release e banco.
- Nunca executar migrations de staging ou desenvolvimento em `public` por inferência ou configuração padrão ambígua.

## Critérios de aceite

- Consultar cada schema e identificar ambiente, release, commit, última migration e horários independentes do aplicativo e do banco.
- Reexecutar o pipeline sem reaplicar migrations concluídas.
- Simular falha de migration e comprovar que ela não é registrada como concluída nem atualiza `database_updated_at`.
- Comprovar que deploy sem migration atualiza os metadados do aplicativo sem alterar o horário do banco.
- Comprovar que promoção para produção exige validação e aprovação explícita.
- Testar isolamento de acesso entre schemas e reconhecer/documentar o compartilhamento de Auth e Storage.

## Estado de implementação

- Esta especificação registra a decisão e a prioridade.
- A tabela, os schemas, o ledger de migrations e o runner ainda precisam ser implementados e testados por migrations versionadas. Não considerar a infraestrutura criada apenas porque está documentada.

## Relação com outros documentos

- `docs/02-arquitetura.md`: arquitetura e ambientes.
- `docs/03-seguranca.md`: segurança, permissões e exposição de schemas.
- `docs/06-decisoes-roadmap.md`: decisão aprovada e prioridade P0.
- `README.md`: resumo executivo e link para esta especificação.


## Governança corporativa de mudanças

A execução, revisão, classificação de risco, segregação de funções, runner, checksums, ledger, promoção entre ambientes, backup, recuperação e evidências devem seguir também `docs/20-governanca-corporativa-banco-de-dados-e-migrations.md`. O documento 20 complementa esta especificação; não substitui a topologia e os campos de configuração definidos aqui.
