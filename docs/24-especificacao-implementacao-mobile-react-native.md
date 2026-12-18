# 24 — Especificação de implementação dos aplicativos React Native

**Público-alvo:** agente de desenvolvimento mobile  
**Status:** Especificação de handoff — pronta para planejamento técnico; não implementada  
**Dependência bloqueadora:** contrato OpenAPI e autenticação da API definidos no documento 23 antes de integrar dados reais.  
**Objetivo:** desenvolver dois aplicativos nativos React Native: Cliente e Equipe/Admin, com backend único compartilhado com a aplicação web.

---

## 1. Resultado esperado e limites

Entregar:
- **App Cliente:** experiência de navegação, compra e acompanhamento de pedidos e assistência técnica.
- **App Equipe/Admin:** acesso móvel a todas as ações administrativas e operacionais aprovadas, incluindo gestão de loja, produtos, estoque, compras, pedidos, pagamentos, oficina, conteúdo, temas, usuários e configurações.

Os dois aplicativos devem consumir o mesmo backend/API da plataforma. Não criar regras de negócio independentes no mobile e não acessar tabelas da aplicação diretamente.

A aplicação mobile não implementa:
- lógica própria de preço, impostos, frete, compatibilidade, estoque ou estado de pedido;
- integração direta a gateway, ERP, transportadora ou provedor fiscal;
- credenciais privileged/service-role;
- seleção de schema Supabase;
- SQL, RPCs internas ou acesso direto às tabelas de domínio;
- autorização baseada apenas em tela/rota ou papel salvo localmente.

O aplicativo pode manter cache, rascunhos e estado de interface. A fonte de verdade de pedidos, pagamentos, estoque, OS, permissões, conteúdo publicado e configurações é a API/backend.

## 2. Stack e estrutura recomendadas

### 2.1 Base técnica

- React Native + TypeScript.
- Expo como framework de desenvolvimento e distribuição.
- Expo Router para navegação e deep links.
- EAS Build/Submit/Update conforme estratégia de release aprovada.
- SDK de API gerado do OpenAPI e fixado em versão.
- Biblioteca de formulários e validação compatível com React Native; não duplicar regras de domínio.
- Camada de cache de servidor com invalidação explícita, sem tratar cache como verdade.
- Secure storage nativo baseado em Keychain (iOS) e Keystore (Android).
- Biblioteca de notificações push e deep linking compatível com Expo.

React Native recomenda começar com um framework para novos aplicativos; Expo é a opção recomendada em sua documentação. Expo Router oferece navegação baseada em arquivos, rotas tipadas e deep links:  
https://reactnative.dev/docs/environment-setup  
https://docs.expo.dev/router/introduction/

Não fixar versões de bibliotecas neste documento. O agente deverá escolher versões compatíveis e suportadas no início da execução, registrar decisões, fixar versões e manter lockfile.

### 2.2 Organização em monorepo

```text
apps/
  mobile-customer/
    app/                       # rotas Expo Router
    src/
      features/
      components/
      services/
      hooks/
      theme/
      storage/
      notifications/
      config/
  mobile-admin/
    app/
    src/
      features/
      components/
      services/
      hooks/
      theme/
      storage/
      notifications/
      config/
packages/
  api-client/                  # SDK gerado a partir do OpenAPI
  api-contracts/
  design-tokens/
  domain-contracts/
  validation/
```

Os diretórios `apps/mobile-customer` e `apps/mobile-admin` representam aplicativos/builds separados. Isso reduz confusão de navegação e distribuição e evita expor a experiência administrativa no produto de clientes. A autorização continua sempre no backend; dois apps não substituem RBAC.

Não compartilhar componentes DOM/Next.js com React Native. Compartilhar tokens, tipos, cliente HTTP, enums públicos e funções puras realmente compatíveis.

## 3. Ambientes e ligação com API

### 3.1 Perfis de build

Manter perfis separados:
- Development → endpoint de API DEV;
- Preview/Staging → endpoint de API STAGING;
- Production → endpoint de API PROD.

Cada build deve carregar somente a URL pública do backend daquele ambiente. A URL não é segredo; chaves privilegiadas, senhas e service-role nunca entram no bundle mobile.

A aplicação mobile não deve receber variáveis como `DB_SCHEMA` para selecionar schema. Ela conhece apenas o endpoint HTTP do backend.

### 3.2 Controles

- API DEV e STAGING devem exigir controles de acesso/allowlist adequados.
- Não distribuir builds de DEV/STAGING para usuários reais.
- Não inserir dados de clientes reais em desenvolvimento/homologação.
- O backend seleciona schema por configuração server-side fixa.
- O mesmo usuário Supabase Auth pode existir nos três ambientes lógicos porque Auth é compartilhado; portanto, endpoints não produtivos devem restringir quem pode autenticar e operar neles.
- O app deve exibir claramente nome do ambiente em builds não produtivos, inclusive cor/faixa de aviso.
- Ao publicar build de produção, validar automaticamente que URL, bundle ID, canal e API target correspondem a PROD.

## 4. Identidade, autenticação e segurança mobile

### 4.1 Cliente

- Navegação pública sem login.
- Checkout de visitante continua permitido, sem conta obrigatória.
- Login/cadastro manual para recursos de conta e histórico.
- Login social só deve aparecer quando o provedor estiver formalmente habilitado; Google/Facebook permanecem desligados no MVP.
- Link de acompanhamento de pedido deve usar mecanismo seguro com expiração/escopo, sem depender de número de pedido previsível.
- A conta só acessa pedidos, veículos e OS a que o backend comprovar vínculo.

### 4.2 Equipe/Admin

- Login exclusivo para identidades internas autorizadas.
- MFA obrigatório conforme política definida para equipe privilegiada; reautenticação para ações de maior risco.
- Papéis/permissões carregados do backend; cache local é apenas para UX e expira.
- Não guardar cópia permanente de dados pessoais/financeiros além do necessário.
- Ações administrativas devem criar trilha de auditoria.
- Remover sessão e dados sensíveis locais em logout, troca de conta, revogação ou expiração.
- Biometria local pode proteger o retorno ao app, mas não substitui autenticação/MFA do servidor.

### 4.3 Armazenamento

- Access/refresh tokens em armazenamento seguro nativo; nunca AsyncStorage, arquivo plaintext, logs, analytics ou crash reports.
- Segredos de integração não existem no app.
- Cache de conteúdo público pode persistir; dados pessoais e financeiros devem ter política específica de cache e limpeza.
- Capturas de tela/clipboard para dados sensíveis devem ser avaliadas por tela e plataforma.
- Não registrar CPF completo, tokens, endereço, dados de cartão ou documentos nos logs.

## 5. App Cliente — mapa funcional

A navegação deve ser simples, orientada às tarefas mais frequentes, com tabs inferiores ou equivalente.

### 5.1 Início e catálogo

- Home alimentada pelo CMS publicado e pelo tema ativo da loja.
- Busca, categorias, filtros e ordenação.
- Vitrines de produtos e seções CMS responsivas.
- Página de produto com fotos, especificações, compatibilidade confirmada, variantes, disponibilidade e preço.
- Busca sem resultado com sugestões.
- Favoritos/lista salva, caso aprovado no escopo.
- Conteúdo de manutenção e serviços.

A versão nativa deve renderizar os tipos de seção CMS suportados pelo aplicativo. Tipo desconhecido deve falhar de forma segura, ser omitido com aviso interno e nunca quebrar a home inteira.

### 5.2 Carrinho e compra

- Carrinho persistente para usuário autenticado; carrinho de visitante preservado localmente conforme política segura.
- Quantidades, remoção e validação de disponibilidade.
- Checkout de visitante.
- Endereço de entrega, retirada e opções reais de frete.
- Revisão de itens, descontos, frete e total calculados no servidor.
- Pagamento via fluxo/tokenização do provedor aprovado; nunca capturar/armazenar dados completos de cartão no app.
- Proteção contra toque duplo e requisições repetidas com idempotency key.
- Exibir estados pendente, confirmado, recusado, expirado ou em análise sem inferir aprovação pelo retorno do app.

### 5.3 Conta e pós-venda

- Perfil e contatos.
- Endereços.
- Pedidos e detalhes.
- Remessas, rastreio e status por pacote.
- Solicitação de cancelamento/devolução conforme elegibilidade retornada pela API.
- Histórico e documentos disponíveis.
- Preferência Light/Dark/System e notificações.

### 5.4 Veículos e assistência

- Cadastro de patinete, bicicleta elétrica ou scooter do cliente.
- Marca/modelo, identificação/serial quando aplicável e notas.
- Serviços disponíveis e agendamento.
- Ordens de serviço e linha do tempo.
- Inspeção, diagnóstico e fotos permitidas ao cliente.
- Orçamentos versionados; aprovar/recusar total ou parcialmente quando suportado pela regra de negócio.
- Autorizar serviços adicionais antes da execução.
- Acompanhar status, previsão e instruções de retirada.
- Histórico de manutenção e garantia.

### 5.5 Notificações

- Push para eventos úteis: pedido, pagamento, expedição, orçamento, mudança relevante de OS, agendamento e necessidade de ação.
- Preferências por categoria de notificação.
- Deep link para tela exata após autenticação.
- Mensagem push não deve conter CPF, endereço completo, valor sensível ou detalhes privados; buscar detalhes após abrir o app.
- Se push falhar, o estado continua acessível pela API e pelo histórico no app.

## 6. App Equipe/Admin — paridade de funcionalidades

**Requisito de paridade:** toda ação administrativa aprovada e disponível na aplicação web deve ter um caminho funcional no app Equipe/Admin. O layout pode ser diferente e otimizado para celular, mas não pode existir uma operação comum que exija abrir o painel web como única forma de executá-la.

Antes do desenvolvimento, criar uma matriz web-admin × mobile-admin com cada ação de cada módulo, endpoint, permissão, risco e teste. Nenhuma função deve ser declarada concluída apenas porque existe uma tela de consulta.

### 6.1 Visão geral

- Indicadores por perfil/unidade.
- Pendências e tarefas: pedidos aguardando ação, orçamentos, OS, estoque baixo, pagamentos/integrações com erro.
- Busca global com acesso autorizado a clientes, pedidos, produtos e OS.
- Filtros rápidos, alertas e notificações internas.

### 6.2 Clientes e veículos

- Criar, consultar, editar e arquivar conforme permissão.
- Endereços e contatos.
- Histórico de compras e OS.
- Veículos e evidências anexadas.
- Ações com confirmação para alterações sensíveis.

### 6.3 Catálogo e conteúdo de produto

- Criar/editar/publicar produto, peça e serviço por wizard.
- Categorias, atributos herdados, variantes e SKUs.
- Compatibilidade e dados técnicos.
- Preço, mídia, manuais e documentos.
- Rascunho, revisão e publicação.
- Leitura de dashboard de produto.

### 6.4 Estoque e compras

- Consultar saldos por unidade.
- Reservas, entradas, saídas, transferências, ajustes e inventários conforme permissão.
- Identificar/consultar serial da unidade física.
- Receber mercadorias com conferência, documentos e vínculo ao pedido de compra.
- Registrar divergências e recebimentos parciais.
- Consulta a histórico e auditoria.
- Operações críticas exigem confirmação e motivo; operações irreversíveis exigem reautenticação.

### 6.5 Pedidos, pagamentos e logística

- Listar pedidos, pedidos-filhos, itens e remessas.
- Separação, expedição, entrega/retirada e atualização de status autorizada.
- Consultar pagamento, conciliação, tentativas, estorno e reembolso conforme permissão do papel.
- Cotar frete e visualizar origem/serviço selecionado.
- Tratar falhas e exceções operacionais.
- Nunca confirmar pagamento manualmente sem ação explícita permitida e trilha auditável; o estado financeiro canônico deve vir do gateway ou de procedimento de reconciliação autorizado.

### 6.6 Oficina e assistência técnica

- Abrir OS e registrar recebimento/inspeção.
- Fotografar equipamento, serial, acessórios e danos prévios.
- Diagnóstico e checklist técnico.
- Criar/alterar versões de orçamento; enviar ao cliente.
- Registrar aprovação/recusa do cliente.
- Atribuir técnico, agenda, tarefas e status.
- Registrar execução, testes, peças consumidas e controle de qualidade.
- Concluir/entregar OS e registrar garantia.
- Captura de fotos deve preservar qualidade razoável, reduzir tamanho e solicitar permissões no momento de uso.

### 6.7 Loja, CMS e temas

- Gerenciar barra superior, cabeçalho, menus e navegação mobile.
- Abrir editor de home com lista de seções, adicionar, configurar, duplicar, ocultar, excluir e reordenar.
- Configurar vitrines, banners, categorias, serviços, FAQ e conteúdos.
- Preview e publicação de revisão.
- Editor de tokens Light e Dark com preview e alertas de contraste.
- Restaurar preset e versões.
- A interface mobile pode usar uma lista ordenável e formulários em vez de canvas desktop, mas deve permitir executar todas as ações do editor previstas para o administrador.

### 6.8 Plataforma e governança

- Usuários internos, papéis e permissões.
- Configurações operacionais autorizadas.
- Integrações: status e configuração permitida; secrets nunca exibidos em texto puro.
- Relatórios, analytics e auditoria conforme escopo.
- Ações sensíveis exigem MFA/step-up e confirmação clara.
- Operações potencialmente destrutivas exigem fluxo reforçado e aprovação conforme governança; o app não deve criar atalhos que contornem a política definida para web.

## 7. Experiência, design system e temas

- Interface nativa: navegação, listas, formulários, sheets, dialogs, menus e feedback adequados ao toque.
- Não reduzir o desktop a uma tela estreita; repensar composição, hierarquia e ações.
- Alvos de toque adequados, teclado correto por campo, safe areas, suporte a orientação e tamanhos de fonte do sistema.
- Estados loading, vazio, erro, offline, sem permissão, sessão expirada e sincronização pendente.
- Tokens compartilhados Light/Dark do pacote `design-tokens`; manter a correspondência semântica com shadcn, não copiar CSS.
- Modos `system`, `light` e `dark`; persistir preferência local e sincronizar quando logado, sem bloquear a abertura offline.
- Respeitar contraste, leitores de tela, labels e tamanho de texto.
- Imagens e vídeos com placeholders, carregamento progressivo e cache controlado.

## 8. Estado offline e sincronização

A primeira versão deve ser **online-first** para operações transacionais.

Permitido após desenho explícito:
- cache de catálogo e conteúdo público;
- consulta a dados recentemente carregados;
- rascunhos locais de formulários não enviados;
- captura de fotos em rascunho com upload posterior marcado como pendente.

Não executar offline:
- confirmação de pagamento;
- mudança de saldo ou transferência de estoque;
- recebimento de compra;
- estorno/reembolso;
- publicação CMS;
- aprovação de orçamento ou conclusão de OS sem confirmação do servidor;
- concessão/revogação de permissão.

Ao reconectar, o app deve detectar conflito, mostrar o estado mais recente do servidor e exigir ação humana quando houver divergência. Nunca reproduzir mutações financeiras ou de estoque cegamente.

## 9. API, cache e sincronização

- Consumir SDK gerado do OpenAPI; não escrever fetches despadronizados por tela.
- Centralizar API base URL, token refresh, timeout, retry seguro, request ID e normalização de erros.
- Retry automático somente para operações seguras/idempotentes.
- Paginar listas; não baixar todo catálogo/estoque/pedidos.
- Cancelar requisições ao sair de tela quando aplicável.
- Invalidar cache após ações de escrita.
- Usar WebSocket/Realtime ou push apenas para sinalizar que há atualização; buscar estado canônico na API.
- Upload de imagem/documento inicia por endpoint autorizado e URL assinada; validar tipo, tamanho e acesso.
- Nunca incluir credenciais Supabase privilegiadas, conexão PostgreSQL ou segredos externos no bundle.

## 10. Deep links e navegação externa

Suportar links para:
- produto/categoria;
- carrinho/checkout;
- pedido/remessa;
- OS/orçamento/agendamento;
- notificação e tarefa administrativa.

Links com informação privada devem exigir autenticação e autorização após abrir. Usar universal links/app links com fallback para o site. Não confiar em IDs recebidos via deep link sem revalidar vínculo no backend.

## 11. Qualidade, testes e publicação

### Testes obrigatórios

- Unitários para formatação, validadores locais e lógica de apresentação.
- Testes do SDK/API contra OpenAPI.
- Testes de autenticação, expiração, refresh, logout e revogação.
- Testes de autorização por papel e propriedade de recurso.
- E2E de compra visitante, pagamento, pedido, consulta de OS e aprovação de orçamento.
- E2E administrativos para produto, ajuste/transferência de estoque, recebimento, OS, orçamento, CMS e tema.
- Testes de rede lenta, offline, retomada, token expirado e requisição repetida.
- Testes em dispositivos/simuladores Android e iOS, telas pequenas e grandes.
- Acessibilidade, tamanho de fonte, contraste e leitor de tela.
- Verificação do bundle para garantir ausência de secrets e configurações de produção em builds não produtivos.

### Release

- Identificadores únicos para App Cliente e App Admin.
- Build profiles separados por ambiente e canal.
- Segredos de assinatura no serviço seguro de build, nunca no GitHub.
- Versionamento e changelog por app.
- Política de atualização mínima quando API exigir versão de cliente compatível.
- TestFlight e Google Play internal testing antes da publicação.
- Rollout gradual, métricas de crash/ANR, monitoramento de API e plano de rollback/retirada da versão.

## 12. Fases de execução recomendadas

1. **Preparação:** mapear telas, papéis e matriz de paridade; aprovar API/OpenAPI; validar ambiente e autenticação.
2. **Fundação mobile:** criar os dois projetos Expo, navegação, tema, SDK, sessão e build profiles.
3. **Cliente — leitura:** home CMS, busca, produto, conta, pedidos e OS.
4. **Cliente — transações:** carrinho, checkout, pagamento, agendamento e decisão de orçamento.
5. **Admin — operação:** clientes, produtos, estoque, compras, pedidos, pagamentos e oficina.
6. **Admin — loja/configurações:** editor CMS, navegação, temas, usuários, relatórios e demais ações.
7. **Hardening:** acessibilidade, offline, notificações, E2E, segurança e testes em aparelhos.
8. **Distribuição:** testes internos, rollout e monitoramento.

As fases organizam execução; a decisão de release deve considerar a matriz de funcionalidades aprovada. Não publicar um app administrativo como "completo" se ainda faltar uma ação que o responsável exige poder executar pelo celular.

## 13. Entregáveis obrigatórios do agente mobile

- Projetos Expo configurados e compiláveis para Android e iOS.
- Estrutura de pastas e ADRs das decisões relevantes.
- SDK gerado e integrado à API documentada.
- Matriz de paridade funcional Web Admin × Mobile Admin e Cliente Web × App Cliente.
- Mapa de navegação/telas e fluxos principais.
- Implementação de autenticação e armazenamento seguro.
- Sistema de temas e tokens compartilhados.
- Upload de mídia, push e deep links conforme fases.
- Testes automatizados, relatório de dispositivos e evidências E2E.
- Instruções de desenvolvimento, build, configuração de ambientes e publicação.
- Lista de endpoints utilizados e lacunas do contrato reportadas antes de criar workaround.

## 14. Critérios finais de aceite

- Os apps Android e iOS podem ser compilados de forma reproduzível.
- Nenhum app acessa diretamente tabelas de negócio ou escolhe schema.
- App Cliente permite navegar, comprar como visitante, acompanhar pedidos e acompanhar/gerenciar solicitações de assistência previstas.
- App Admin executa todas as ações administrativas aprovadas, com autorização equivalente à web.
- Os dois apps consomem o mesmo backend e não duplicam regras de negócio.
- Tema, preferências e CMS têm experiência coerente com a web.
- Tokens e dados sensíveis ficam protegidos.
- Falhas de rede, repetição, sessão expirada e conflitos são tratados.
- Todos os fluxos críticos têm testes e aprovação registrada.
- Não há chave privilegiada ou secret no bundle.

**Nota para o agente:** se o contrato da API, os papéis ou a regra de negócio estiverem indefinidos, registre a lacuna e proponha ajuste ao documento de domínio. Não crie regra própria no app para contornar ausência de endpoint.


## Marketing e analytics nos aplicativos
O App Cliente pode gerar eventos first-party relevantes usando o SDK compartilhado e a API, respeitando preferências de privacidade, consentimento quando aplicável, lotes e deduplicação. Não coletar eventos de interação contínua nem dados digitados. Links de campanhas e afiliados devem manter atribuição first-party sem expor dados pessoais.

O App Equipe/Admin deverá permitir as ações administrativas de Marketing aprovadas: consultar indicadores, gerir campanhas, links/QR, afiliados e regras conforme permissões, além de simular/executar consolidação e expurgo apenas para papéis explicitamente autorizados. A interface móvel deve apresentar resumo do impacto e confirmação reforçada. Não executar rotinas pesadas localmente; chamar jobs server-side e acompanhar status. Ver docs/25.
