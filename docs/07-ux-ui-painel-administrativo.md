# 07 — UX/UI e painel administrativo modular

## Objetivo
Definir princípios de experiência, interface e organização do sistema administrativo (CRM/ERP operacional). O painel deve permitir que a equipe encontre e execute tarefas com rapidez, mantendo uma experiência moderna, intuitiva, consistente e visualmente interessante.

## Decisão de modularidade
O painel será dividido em módulos funcionais independentes na navegação e na organização do código. Cada módulo terá responsabilidade clara e poderá evoluir sem concentrar toda a lógica em telas gigantes.

Módulos previstos:
- **Visão geral:** indicadores operacionais e atalhos relevantes por perfil.
- **Clientes:** cadastro, contatos, endereços, histórico e relacionamento.
- **Veículos:** patinetes, bicicletas elétricas e scooters vinculados aos clientes.
- **Fornecedores:** cadastro, contatos, condições, histórico e cotações.
- **Catálogo e produtos:** categorias, atributos técnicos e compatibilidade.
- **Estoque:** saldos, reservas, movimentações, ajustes e rastreabilidade.
- **Serviços e agenda:** serviços, duração, capacidade, disponibilidade e agendamentos.
- **Oficina / ordens de serviço:** diagnóstico, orçamento, aprovação, execução, peças utilizadas e entrega.
- **Pedidos e vendas:** pedidos, separação, entrega/retirada e status.
- **Transportadoras e frete:** cadastro de transportadoras, serviços, regiões, configurações de integração, modalidades e acompanhamento de cotações/expedições.
- **Pagamentos:** transações, conciliação, estornos, meios habilitados e condições de parcelamento suportadas.
- **Conteúdo:** banners, campanhas e conteúdos publicados.
- **Configurações da loja virtual:** módulo próprio para editar a home, ordenar/ativar seções, destaques, categorias, banners, campanhas e aparência da loja pública.
- **Configurações da plataforma:** módulo separado para parâmetros gerais, usuários, perfis, permissões, integrações, notificações e preferências operacionais.
- **Relatórios e auditoria:** consultas gerenciais e trilha de ações, com acesso controlado.

A lista poderá ser refinada conforme os casos de uso reais. Nem toda tela ou aba precisa virar um módulo de domínio.

## Arquitetura de navegação
- Shell administrativo consistente, com navegação lateral ou estrutura equivalente, cabeçalho contextual e área principal de trabalho.
- Agrupar módulos por contexto operacional, evitando uma lista excessiva e plana.
- Cada módulo terá páginas, filtros, detalhes e ações próprias.
- Exibir apenas módulos e ações autorizados; a autorização real deve ser aplicada no servidor e no banco.
- Usar rotas previsíveis, breadcrumbs, títulos, descrições curtas e ações primárias claras.

## Direção de UX e linguagem visual
A interface deve ser moderna e intuitiva, evitando monotonia sem recorrer a decoração que prejudique o trabalho. Usar hierarquia tipográfica, espaçamento, contraste, ícones consistentes, cards e gráficos quando agregarem significado, tabelas operacionais eficientes e feedback visual de estado. Variar a composição conforme a tarefa, mantendo padrões reconhecíveis.

Princípios:
1. **Clareza primeiro:** nomes familiares, ações explícitas e informação prioritária em destaque.
2. **Eficiência operacional:** reduzir cliques e digitação em tarefas frequentes; filtros, busca e ações em lote quando fizerem sentido.
3. **Consistência:** padrões compartilhados para formulários, tabelas, diálogos, alertas, status e feedback.
4. **Contexto:** mostrar informações relacionadas sem sobrecarregar a tela.
5. **Feedback:** tratar carregamento, vazio, sucesso, erro, confirmação e processamento.
6. **Acessibilidade:** teclado, foco visível, rótulos, contraste e semântica.
7. **Responsividade:** priorizar desktop para rotinas densas sem tornar tablet/celular inutilizáveis.
8. **Personalidade visual com propósito:** variedade visual deve reforçar compreensão, não competir com os dados.

## Componentes e design system
- Base: **shadcn/ui + Tailwind CSS**.
- Componentes shadcn/ui serão incorporados ao repositório e poderão ser customizados quando necessário.
- Criar componentes compartilhados para padrões recorrentes: campos, grupos de formulário, busca/filtros, tabelas, paginação, badges de status, diálogos, notificações, cabeçalhos, estados vazios e cartões de resumo.
- Manter primitives genéricas em src/components/ui/ e padrões compostos em src/components/shared/.
- Componentes específicos de negócio ficam no módulo correspondente, por exemplo src/modules/customers/presentation/.
- Preferir composição e variantes explícitas a componentes gigantes cheios de condicionais.
- Evitar duplicação, mas não criar abstrações genéricas antes de haver repetição e estabilidade suficientes.
- Definir tokens para cores semânticas, tipografia, espaçamento, bordas, elevação, estados e temas.
- Componentes visuais não devem consultar Supabase nem conter regras de negócio; recebem dados e callbacks por contratos claros.

## Organização de código sugerida
```text
src/
  app/
    (admin)/admin/
      layout.tsx
      page.tsx
      customers/
      suppliers/
      store-settings/
      platform-settings/
  components/
    ui/          # primitives shadcn/ui customizadas
    shared/      # padrões reutilizáveis entre módulos
  modules/
    customers/presentation/
    suppliers/presentation/
    store-settings/presentation/
    platform-settings/presentation/
```
A estrutura é ilustrativa e será ajustada ao App Router. Cada módulo completo terá suas camadas domain/application/infrastructure conforme a necessidade; a apresentação não deve concentrar regras de negócio.

## Configurações da loja versus configurações da plataforma
- **Loja virtual:** conteúdo e apresentação pública — home, seções, banners, campanhas, destaques, categorias e aparência.
- **Plataforma:** operação e governança — usuários internos, papéis, permissões, integrações, notificações, parâmetros gerais e auditoria.
A separação deve aparecer na navegação, nos limites de código e nas permissões.

## Segurança e autorização
- Acesso ao painel exige autenticação.
- Autorização por perfil, módulo e ação, com princípio do menor privilégio.
- Validar permissões no servidor e nas políticas do banco; não confiar em controles apenas visuais.
- Registrar operações sensíveis em auditoria, como alterações de permissões, estoque, preços, pagamentos e configurações.
- Proteger rotas e APIs administrativas contra acesso direto e IDOR.
- MFA para administradores é recomendado conforme suporte do provedor.

## Critérios de qualidade
- Componentes compartilhados têm propósito e contrato claros.
- Formulários e tabelas mantêm comportamento consistente.
- Componentes são testados nos estados relevantes e com teclado/acessibilidade.
- Regras de negócio permanecem fora dos componentes React.
- Mudanças em navegação, módulos ou design system são refletidas neste documento e na arquitetura.
- Validar UX com fluxos reais: localizar cliente, consultar fornecedor, editar produto, ajustar estoque, agendar serviço, abrir ordem de serviço e editar a home.

## Pendências para detalhamento
- Mapa final de módulos e submenus.
- Perfis administrativos e matriz de permissões.
- Identidade visual, tema claro/escuro e tokens.
- Wireframes dos fluxos prioritários.
- Regras de dashboard e indicadores por perfil.

## Ações e dashboard na listagem de produtos
Na tabela/listagem de produtos, cada linha deverá oferecer duas ações distintas: **Editar produto** e **Ver dashboard**. A primeira abre o fluxo de edição conforme permissões; a segunda abre o dashboard analítico já filtrado para o produto/variante selecionado. O dashboard deve organizar indicadores em grupos de compras/aquisição, vendas e comportamento na loja (visualizações, visitantes, adições/remoções do carrinho, abandono estimado, checkout e compras), com filtros de período e unidade e definições claras das métricas. Ver docs/11-analytics-proprios-e-rastreamento-de-produtos.md.


## Wizard de cadastro de produtos e serviços
A ação de criar item no catálogo iniciará um wizard curto e adaptativo: tipo do item, categoria, identificação, características, dados comerciais/operacionais, mídias/documentos e revisão. A seleção entre peça, produto físico e serviço determina o formulário; ao escolher uma categoria, os atributos padrão correspondentes aparecem automaticamente. O administrador autorizado poderá ajustar atributos quando necessário. O wizard deve permitir rascunho, navegação entre etapas sem perda de dados, validações por etapa e resumo antes de publicar. A edição posterior usará seções específicas do tipo, sem reiniciar o wizard.

O formulário deverá oferecer uma galeria ordenável de imagens, anexos PDF (manuais/fichas técnicas) e vídeos tutoriais, com título, descrição, autoria/origem e visibilidade pública ou interna. Somente mídias publicadas e explicitamente públicas serão exibidas na loja. Uploads terão limites, validação de tipo/tamanho e permissões no servidor. Detalhes de domínio e dados em docs/14-cadastro-produtos-servicos-atributos-e-midias.md.


## Configuração inicial e reinicialização do bootstrap
No primeiro acesso, apresentar wizard protegido para dados da loja, administrador proprietário, revisão e inicialização. Depois de concluído, o wizard não volta a aparecer em acessos comuns. Nas configurações administrativas haverá ação restrita ao proprietário para reabrir o assistente, com explicação de impacto, reautenticação, MFA, backup e confirmação reforçada. A ação padrão preserva dados operacionais; qualquer limpeza total será separada e não habilitada no MVP. Dados da loja continuam editáveis nas configurações comuns sem reinicialização. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


---

## Editor visual de páginas e home

O módulo de configurações da loja incluirá um editor de páginas baseado em seções tipadas. O administrador poderá incluir, configurar, reordenar, duplicar, ocultar, excluir e publicar seções; visualizar previews em desktop, tablet e mobile; salvar rascunhos; consultar histórico e restaurar uma versão. O sistema não permitirá HTML, JavaScript ou CSS livre.

Seções iniciais: banner/hero; faixa de anúncio; grade/carrossel de banners; vitrine de produtos selecionados; produtos por categoria; mais vendidos/novidades/ofertas; categorias; marcas; serviços/oficina; conteúdo editorial; benefícios; passo a passo; avaliações/depoimentos com origem verificada; FAQ e artigos/guias.

Topo/barra de anúncio, cabeçalho, busca, menus, navegação mobile e rodapé são elementos globais da loja e terão editor próprio. O menu deverá suportar níveis e comportamento mobile (drawer/accordion), com rótulos, destinos, ícones opcionais e ordem. Cabeçalho e menu não podem ser arrastados para o meio da página.

Todas as seções possuem layouts responsivos predefinidos. O editor oferece parâmetros limitados por breakpoint (colunas, orientação, proporção de imagem, ordem, alinhamento e espaçamento por token). No celular, reordenação deve ser possível por controles de mover para cima/baixo além de drag-and-drop.

A publicação valida configurações, referências, mídia, links, texto alternativo e responsividade; produz revisão imutável; invalida cache da loja; registra autor e horário. Preview é privado, não indexável e usa token curto. Preço e disponibilidade são obtidos das fontes transacionais, não congelados dentro da configuração CMS.

## Temas Light/Dark

O módulo de aparência permitirá personalizar tokens semânticos do shadcn/ui separadamente para Light e Dark, com preview de componentes, presets, restauração, salvamento de rascunho, publicação, histórico e verificação de contraste. Não aceitar CSS livre ou cores não validadas. Os pares foreground/surface devem ser revisados para texto, ícones, botões, inputs, bordas, foco, estados e gráficos.

A preferência individual será Light, Dark ou System e não altera a paleta global da loja. A interface administrativa também poderá alternar sua aparência. A fonte de tokens será compartilhada com os apps React Native, que converterão os mesmos tokens para estilos nativos.

Detalhamento de modelo, segurança, CMS, tokens e publicação: docs/23-auditoria-conceitual-cms-temas-api-e-mobile.md.


---

## Módulo Marketing

Adicionar **Marketing** à navegação principal do Admin, com submenus Visão geral, Campanhas, Links e QR Codes, Afiliados e parceiros, Origem e atribuição, Produtos e categorias, Relatórios, Consolidação e retenção e Configurações.

A tela de campanhas permitirá criar uma campanha e vários links rastreáveis, com canal, fonte, mídia, criativo, destino, validade e afiliado opcional. O sistema gerará URLs curtas first-party e QR Codes. Códigos de panfletagem devem permitir separar arte, lote, evento e ponto de distribuição sem rastrear localização precisa do visitante.

A área de Afiliados administrará status, links/códigos, campanhas, regras de comissão versionadas e desempenho. Comissão não é calculada apenas por clique: depende de pedido elegível confirmado e das regras financeiras aprovadas.

A área de consolidação apresentará volume de dados, períodos pendentes, retenção, simulação, execução, reprocessamento e expurgo em ações separadas. Expurgo exige permissão específica, confirmação, auditoria e agregados previamente verificados. Ver documento 25.
