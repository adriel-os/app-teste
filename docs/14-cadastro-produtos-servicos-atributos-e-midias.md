# 14 — Cadastro de produtos, serviços e atributos dinâmicos

## Objetivo e decisão funcional

O cadastro administrativo será guiado por um wizard quando o administrador criar um novo item do catálogo. A primeira decisão do wizard define o tipo do registro e determina o formulário, as validações, os campos e o fluxo subsequentes.

Tipos iniciais:
- **Peça:** componente destinado à reposição/manutenção de veículos de mobilidade elétrica, com atributos técnicos e compatibilidade.
- **Produto físico (objeto):** mercadoria física que não precisa ser classificada como peça de reposição, com dados comerciais, logísticos e técnicos pertinentes.
- **Serviço:** atividade oferecida pela oficina, com formulário e regras próprios; não deve herdar campos de estoque de mercadoria, peso ou dimensões quando não aplicáveis.

A escolha do tipo é explícita. O sistema não deve tentar inferir automaticamente se um item é peça, produto físico ou serviço apenas pelo nome ou categoria. O tipo poderá ser alterado somente por fluxo administrativo controlado, com validação dos dados incompatíveis e auditoria.

## Wizard de criação

Etapas sugeridas, adaptadas ao tipo escolhido:

1. **Tipo:** peça, produto físico ou serviço.
2. **Categoria:** selecionar uma categoria existente, filtrada pelas categorias válidas para o tipo.
3. **Identificação:** nome, código/SKU, descrição, marca/fabricante e estado (rascunho/publicado).
4. **Características:** carregar o conjunto padrão de atributos da categoria e permitir ajustes conforme permissões.
5. **Comercial e operação:** preço, custo conforme permissões, fornecedor(es), tributação/configurações aplicáveis, estoque e logística para mercadorias; preço, duração, requisitos e agenda para serviços.
6. **Mídia e documentos:** galeria de imagens, manuais e documentos PDF, vídeos e tutoriais.
7. **Revisão:** resumo dos dados, validações, avisos de campos pendentes e ação para salvar como rascunho ou publicar.

O wizard deve permitir salvar rascunho, voltar às etapas anteriores sem perder dados e indicar claramente campos obrigatórios, opcionais e condicionais. A edição posterior poderá usar abas/seções do formulário específico, sem obrigar o administrador a repetir o wizard inteiro.

## Formulários por tipo

### Peça

Além dos campos comuns, apresentar atributos técnicos definidos pela categoria, compatibilidade confirmada com modelos/variantes de veículos e evidências/fontes da confirmação. Exemplos de categorias: motores, baterias completas, controladores, displays, pneus, freios, carregadores e conectores.

### Produto físico (objeto)

Apresentar dados de catálogo e venda, fabricante/marca, origem quando aplicável, fornecedor(es), preço, dimensões, peso, embalagem, estoque e demais características da categoria. Não exibir campos de compatibilidade de peça quando não fizerem sentido.

### Serviço

Formulário próprio, com descrição, categoria, tipos de veículo aceitos, preço fixo ou estimado, duração prevista, requisitos, capacidade/recursos necessários, política de agendamento (automático, manual ou híbrido), antecedência, instruções prévias e condições de cancelamento/remarcação. Serviço não deve movimentar estoque de mercadoria como se fosse produto físico; peças consumidas durante a execução entram pela ordem de serviço e pelos movimentos de estoque correspondentes.

## Atributos dinâmicos por categoria

O catálogo terá um cadastro administrativo de atributos e conjuntos de atributos por categoria. Ao selecionar a categoria no wizard, o formulário carrega automaticamente os atributos padrão associados àquela categoria.

Exemplos ilustrativos:
- **Motores:** tipo de motor, tensão nominal, potência, corrente, dimensões, posição/montagem, tipo de eixo, sensores Hall, quantidade de fios, conectores, pinagem, protocolo, rotação e modelos compatíveis confirmados.
- **Baterias completas:** química/tipo quando conhecido, tensão nominal, capacidade (Ah/Wh), dimensões, peso, conector, polaridade, pinagem, sistema/BMS e modelos confirmados. O cadastro é de conjunto completo; não representa autorização para abrir ou recuperar células.
- **Carregadores:** tensão de saída, corrente, potência, conector, polaridade, pinagem e modelos/baterias confirmados.
- **Pneus e câmaras:** diâmetro, largura, medida/identificação, tipo, válvula e compatibilidade confirmada.
- **Controladores:** tensão, corrente, potência suportada, tipo de motor, sensores, conectores, pinagem, protocolo e modelos confirmados.

Cada atributo deve possuir, conforme necessário: nome e chave estável, tipo de dado (texto, número, decimal, booleano, opção única, múltipla opção, medida/unidade, data), unidade, opções permitidas, descrição/ajuda, valor padrão, obrigatoriedade, visibilidade na loja, possibilidade de filtro/busca, validações e ordem de exibição. Valores numéricos devem guardar unidade explicitamente e evitar misturar grandezas.

O administrador autorizado poderá:
- adicionar atributos a uma categoria;
- remover/desassociar atributos não obrigatórios;
- reordenar e configurar rótulo, ajuda, obrigatoriedade e visibilidade;
- criar atributos reutilizáveis em mais de uma categoria;
- adicionar um atributo específico ao produto quando necessário, sem alterar inadvertidamente todos os produtos da categoria.

Atributos essenciais do sistema, usados por estoque, preço, logística, segurança ou integridade, não poderão ser removidos como se fossem características livres. A interface deve distinguir atributo técnico configurável de campo estrutural do domínio. Alterações no modelo de categoria não devem apagar valores já registrados nos produtos; desassociar um atributo impede seu uso padrão futuro, mas preserva histórico e dados existentes. Exclusão definitiva só poderá ocorrer se não houver referências, ou por migração explícita e auditada.

## Dados estruturados versus atributos livres

Nem toda informação deve ser armazenada como atributo dinâmico:
- Fornecedor deve ser uma relação com o cadastro de fornecedores, permitindo múltiplos fornecedores e histórico de custo/cotação.
- Origem geográfica deve usar campos estruturados apropriados (por exemplo, país de origem), quando exigida.
- Número de série pertence normalmente à unidade física/ativo rastreável, não ao cadastro genérico do modelo/SKU. Deve ser registrado por unidade recebida/estocada ou equipamento atendido, com vínculo ao produto, unidade, recebimento e, quando aplicável, cliente/ordem de serviço.
- SKU, código de barras, preço, peso, dimensões logísticas, status e saldos de estoque devem manter campos próprios quando participarem de regras e integrações.
- Tensão, potência, corrente, conectores e outras especificações podem ser atributos tipados, com unidade e validação adequadas.

**Decisão aprovada:** controlar número de série individual por unidade física nas categorias em que a rastreabilidade é relevante, incluindo como exemplos iniciais baterias completas e motores. No recebimento, cada unidade serializada terá seu próprio registro; na venda ou uso em ordem de serviço, o sistema identificará exatamente qual unidade saiu e para onde foi destinada. A exigência será configurável por categoria e poderá ser aplicada a outras categorias quando necessário. Não tornar o número de série obrigatório para todo o catálogo.

Para cada unidade serializada, registrar quando disponível: número de série do fabricante, identificador interno, produto/variante, unidade/estoque, recebimento e documento/pedido de origem, estado operacional, movimentações, vínculo de venda ou ordem de serviço, cliente/destino quando aplicável e informações de garantia. Validar duplicidade conforme fabricante/modelo e política definida; permitir registrar ausência/ilegibilidade do serial somente por exceção autorizada e auditada, sem inventar identificadores do fabricante. A movimentação e baixa da unidade devem ser transacionais e manter histórico.

## Galeria de imagens, PDFs e vídeos

Cada produto ou serviço poderá ter uma coleção de mídias e documentos:
- galeria de imagens com imagem principal, ordenação, legenda e texto alternativo;
- manuais, fichas técnicas, certificados e outros documentos, incluindo PDF;
- vídeos de apresentação, instalação, manutenção ou tutoriais gravados pela equipe, além de vídeos do fabricante quando houver autorização/uso legítimo.

Cada arquivo terá metadados como tipo, título, descrição, origem/autoria, idioma, ordem, visibilidade (público/interno), data de inclusão e vínculo ao produto/serviço. A página pública exibirá somente mídia marcada como pública. Documentos internos, dados de fornecedor e anexos operacionais não podem ser expostos ao cliente por padrão.

Usar porta de armazenamento de mídia e adapter de storage, sem acoplar o domínio ao fornecedor. Validar extensão, MIME real, tamanho e limites; gerar nomes/chaves aleatórios; controlar permissões; verificar arquivos enviados contra malware quando houver serviço disponível; servir arquivos com políticas adequadas e URLs temporárias quando privados. Não executar conteúdo enviado. Vídeos grandes podem ser hospedados em serviço de vídeo/storage compatível e referenciados por identificador seguro, respeitando direitos autorais e termos do provedor. Registrar legenda/transcrição ou resumo acessível quando viável.

## Modelo conceitual

Entidades e relações conceituais, ainda não são autorização para criar tabelas:
- CatalogItem ou Product, com itemType discriminando peça, produto físico e serviço.
- Category, associada a um tipo permitido.
- AttributeDefinition, definição reutilizável do atributo e seu tipo/unidade/validações.
- CategoryAttribute, associação/configuração do atributo na categoria.
- ProductAttributeValue, valor tipado do atributo em um item.
- ProductVariant, quando houver variantes comerciais/técnicas.
- SupplierProduct e SupplierQuote, relação com fornecedores e condições.
- SerializedUnit ou InventorySerialNumber, rastreio individual de unidade física quando aplicável.
- ProductMedia / ServiceMedia e MediaAsset, imagens, PDFs, vídeos e metadados.
- PartCompatibility, vínculos de compatibilidade confirmada e respectivas fontes.
- ServiceOffering, configuração operacional específica dos serviços.

A implementação poderá normalizar ou ajustar nomes conforme o modelo existente do CRM, preservando limites de domínio e evitando duplicação de entidades já existentes.

## Arquitetura, validação e segurança

- O módulo catalog será responsável por itens, categorias, atributos, variantes, compatibilidade e mídia associada ao catálogo; serviços mantêm suas regras operacionais no módulo services, integrados por identificadores e contratos.
- Definições e valores de atributos serão validados no servidor conforme tipo, unidade, opções e obrigatoriedade.
- O frontend renderiza os campos a partir de metadados autorizados, mas não é fonte confiável para validação.
- Casos de uso dependem de portas como ProductRepository, CategoryRepository, AttributeDefinitionRepository e MediaStorage; adapters implementam persistência e armazenamento.
- Mudanças em atributos, categorias, tipo do item, compatibilidade, mídias públicas e números de série devem gerar auditoria conforme criticidade.
- Uploads exigem autorização, limites de tamanho e tipo, proteção contra abuso e regras de acesso; segredos de storage ficam no servidor.
- Compatibilidade técnica nunca será inferida automaticamente apenas por tensão, nome, aparência ou atributo coincidente. Exigir confirmação explícita e fonte/evidência.

## Critérios de aceite

- Novo cadastro inicia por wizard e exige escolha explícita entre peça, produto físico e serviço.
- Categoria selecionada carrega atributos padrão correspondentes e específicos.
- Administrador autorizado pode adicionar, configurar, reordenar e desassociar atributos sem apagar valores históricos.
- Categorias configuradas para rastreabilidade exigem registro individual das unidades por número de série, incluindo baterias completas e motores quando aplicável; venda/uso em ordem de serviço identifica a unidade exata e preserva histórico.
- Campos estruturais (fornecedor, origem, SKU e serialização) mantêm semântica e relações adequadas.
- Formulário de serviço é próprio e não exibe campos de estoque/logística de mercadoria sem necessidade.
- Produtos e serviços aceitam galeria de imagens, PDFs e vídeos, com controle de visibilidade e acesso.
- Loja pública mostra somente mídias publicadas e autorizadas.
- Valores e arquivos são validados no servidor; mudanças sensíveis são auditadas.
- Compatibilidade só aparece como confirmada quando houver registro e evidência adequados.

## Pendências de configuração

- Definir lista inicial de categorias e atributos obrigatórios por categoria com a equipe técnica.
- Definir limites de tamanho, formatos de imagem/PDF/vídeo e estratégia de hospedagem de vídeos.
- Configurar a matriz inicial de categorias com rastreabilidade obrigatória e o procedimento de exceção para serial ausente/ilegível.
- Definir campos fiscais específicos por tipo de item com contador/provedor, sem presumir regra única.


## Categorias hierárquicas e formulários por herança
Categorias e subcategorias serão armazenadas em uma única tabela auto-referenciada por `parent_category_id`. A categoria selecionada no wizard determina a composição do formulário: atributos definidos nos ancestrais são herdados e a subcategoria pode acrescentar campos mais específicos. Por exemplo, Motores define características comuns; Motores sem escova acrescenta atributos técnicos próprios. A associação e configuração por categoria ficam em CategoryAttribute; definições tipadas permanecem em AttributeDefinition e valores preenchidos em ProductAttributeValue. Ver docs/16-categorias-hierarquicas-e-atributos-herdados.md.
