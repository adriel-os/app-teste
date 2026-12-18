# 16 — Categorias hierárquicas e atributos herdados

## Objetivo

Organizar categorias e subcategorias em árvore ilimitada, usando uma única tabela auto-referenciada. Cada categoria poderá ter um pai e vários filhos; categorias-raiz não possuem pai. A árvore alimenta a navegação da loja, filtros e formulários dinâmicos de cadastro.

## Modelo hierárquico

- Entidade conceitual: Category, com `id`, `parent_category_id` (FK para Category.id, anulável), `name`, `slug`, `description`, `sort_order`, `status`, `created_at` e `updated_at`.
- `parent_category_id` é a autorreferência na mesma tabela; não criar uma tabela diferente para cada nível.
- Profundidade não será limitada artificialmente: categoria pode ser filha, neta ou descendente em níveis adicionais.
- `sort_order` define a ordem entre irmãs sob o mesmo pai. A ordenação da árvore é hierárquica, não uma sequência global que misture níveis.
- `slug` deve ser único no escopo definido pela aplicação (preferencialmente global para URLs simples, ou único entre irmãs se houver estratégia de URL hierárquica explícita). A escolha final deve ser consistente com rotas e SEO.
- Impedir que uma categoria seja pai de si mesma e impedir ciclos indiretos (por exemplo, mover um ancestral para dentro de um descendente). Validar no servidor dentro de transação.
- Exclusão de categoria com produtos, atributos, filhos ou histórico deve ser bloqueada ou substituída por arquivamento/desativação e reclassificação explícita. Não apagar histórico.
- Movimentar uma categoria na árvore deve preservar IDs e relações existentes; recalcular caminhos/cache de descendentes se a implementação usar materialização para leitura.

Exemplo ilustrativo:

```text
Peças e componentes
└── Motores
    ├── Motores sem escova (BLDC)
    │   ├── Motor de cubo para patinete
    │   └── Motor de cubo para bicicleta
    └── Motores com escova
```

## Atributos por categoria e herança

Os atributos continuam em estruturas próprias, relacionados às categorias; não serão colunas adicionadas à tabela Category nem campos fixos em uma tabela por categoria.

- CategoryAttribute associa uma categoria a uma definição de atributo e guarda configuração local, como obrigatoriedade, ordem, visibilidade, uso em filtros e eventuais opções/validações específicas.
- AttributeDefinition descreve a identidade e o tipo do atributo (texto, número, booleano, opção, medida etc.), unidade, chave estável e metadados de validação.
- ProductAttributeValue armazena os valores efetivos do produto/variante, preservando tipo e integridade.
- Ao montar o formulário de uma categoria, o sistema percorre a categoria selecionada e seus ancestrais, reunindo os atributos herdados.
- Regra inicial: atributos do pai são herdados pelos descendentes; a categoria filha pode acrescentar atributos próprios. Exemplo: Motores define tensão, potência nominal, tipo de montagem e fabricante; Motores sem escova acrescenta número de fases, sensores Hall, configuração de polos ou outros campos tecnicamente aplicáveis.
- Um atributo herdado não deve ser duplicado só porque foi associado também à filha. Usar chave/identidade estável para consolidar a lista.
- Uma categoria filha pode ajustar configurações permitidas de um atributo herdado (por exemplo, torná-lo obrigatório ou alterar ordem/visibilidade), mas não pode alterar silenciosamente seu tipo ou unidade de forma incompatível.
- Para substituir tipo/unidade ou remover atributo obrigatório herdado, exigir uma decisão explícita de modelagem: criar nova definição/versionar o atributo ou configurar exceção permitida, preservando valores históricos. Não reinterpretar valores já cadastrados.
- Atributos locais podem ser desassociados para novos cadastros sem apagar valores já gravados em produtos existentes.
- Mudanças na árvore ou nas associações devem refletir nos novos formulários; produtos existentes mantêm seus valores e recebem indicação de atributos descontinuados/incompatíveis para revisão, sem perda automática.
- Serviços também podem usar categorias e atributos herdados, mas suas regras operacionais (duração, agenda, requisitos) permanecem no módulo de serviços.

## Experiência no painel e na loja

- Painel administrativo apresenta árvore expansível, com criar categoria raiz, criar subcategoria, editar, reordenar, mover, arquivar e visualizar quantidade de produtos descendentes.
- Formulário de categoria permite selecionar categoria-pai existente; raiz é uma opção explícita.
- Antes de mover categoria, apresentar impacto nos descendentes, produtos e atributos herdados.
- Editor de atributos mostra separadamente atributos herdados e atributos definidos localmente, com indicação de origem e possibilidade de ajuste permitido.
- O wizard de produto carrega atributos da categoria selecionada e seus ancestrais, com seções agrupadas por origem quando isso melhorar a compreensão.
- Navegação pública pode exibir categorias e subcategorias em árvore; só categorias publicadas e aplicáveis ao catálogo público aparecem.
- Filtros podem usar atributos marcados como filtráveis; valores e unidades devem ser consistentes entre categorias.

## Integridade, desempenho e segurança

- Chave estrangeira auto-referenciada com política de exclusão restritiva; não usar cascata que apague subárvores acidentalmente.
- Validar ausência de ciclos e consistência de movimentações no servidor; RLS e permissões protegem operações administrativas.
- Índices em `parent_category_id`, status e campos de ordenação/slug conforme consultas reais.
- Para leitura eficiente, pode-se usar CTE recursiva ou uma projeção de caminho/closure table/cache. A fonte canônica permanece a relação pai-filho na mesma tabela; qualquer projeção deve ser reconstruível e transacionalmente consistente.
- Paginar/limitar resultados em árvores muito grandes e evitar carregar toda a árvore sem necessidade.
- Registrar auditoria para criação, alteração de pai, reordenação, arquivamento e alteração de atributos herdados.

## Modelo conceitual

- Category: autorreferência por `parent_category_id`.
- AttributeDefinition: definição reutilizável e tipada.
- CategoryAttribute: associação e configuração de atributo por categoria.
- ProductAttributeValue: valor preenchido no produto/variante.
- Opcionalmente CategoryTreeProjection/CategoryPath como estrutura derivada para consulta, nunca substituindo a relação canônica.

## Critérios de aceite

- Criar categoria-raiz e subcategorias na mesma tabela.
- Suportar múltiplos níveis sem limite artificial.
- Ordenar irmãs por `sort_order` e exibir a hierarquia corretamente.
- Impedir autorreferência direta e ciclos indiretos.
- Herdar atributos de todos os ancestrais e permitir adicionar atributos na filha.
- Consolidar atributos sem duplicação e preservar valores históricos ao alterar a árvore.
- Validar tipos, unidades e obrigatoriedade no servidor.
- Atualizar formulário do wizard conforme categoria escolhida.
- Não executar DDL antes de inspecionar o CRM existente e obter aprovação explícita.

## Pendências para implementação

- Definir taxonomia inicial de categorias e subcategorias para peças, produtos físicos e serviços.
- Definir política final de unicidade de slug e padrão de URL pública.
- Definir quais configurações de atributo herdado podem ser sobrescritas pela categoria filha.
- Avaliar CTE recursiva versus projeção de caminho conforme volume e consultas reais.