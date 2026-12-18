# 25 — Marketing próprio, campanhas, afiliados e consolidação de analytics

**Status:** Especificação proposta — aguarda aprovação.  
**Integração:** docs 11, 19, 23 e 24.  
**Objetivo:** módulo de Marketing no Admin, rastreamento first-party de visitantes logados e deslogados, campanhas digitais e offline, afiliados e consolidação de dados com retenção controlada.

## 1. Princípios e decisões

1. First-party: eventos coletados pela própria plataforma.
2. Minimização: registrar eventos úteis, não cada movimento ou interação cosmética.
3. Separar eventos brutos, sessões, atribuição, transações, agregados, auditoria e logs de segurança.
4. Pedidos, pagamentos, itens, devoluções e estoque têm como fonte de verdade os módulos transacionais.
5. Dashboards consultam agregados; não varrem logs brutos a cada abertura.
6. Identificadores anônimos são pseudônimos, não anônimos, e têm finalidade/retensão definida.
7. Consolidação é idempotente e verificável. Nunca apagar eventos antes de validar agregados.
8. Visitantes únicos, atribuição e abandono são estimativas conforme regras documentadas.

## 2. Navegação do módulo Marketing

Adicionar item principal **Marketing**, com:
- Visão geral: KPIs, tendências, campanhas ativas e alertas.
- Campanhas: criar, editar, pausar, encerrar, arquivar e comparar.
- Links e QR Codes: links curtos, destinos, parâmetros e QR para impressão.
- Afiliados e parceiros: cadastro, links, códigos, desempenho e regras de comissão.
- Origem e atribuição: canais, fontes, mídias, first/last touch e pedidos atribuídos.
- Produtos e categorias: rankings de visualização, intenção, carrinho, conversão e receita.
- Relatórios: aquisição, funil, conversão e retenção.
- Consolidação e retenção: volume armazenado, períodos pendentes, simulação, execução e histórico.
- Configurações: taxonomia, janelas de atribuição, retenção, consentimento e canais.

Permissões separadas: consultar indicadores; criar campanhas; administrar afiliados; consultar dados pseudonimizados; configurar atribuição; executar consolidação; expurgar dados. Consolidação e expurgo exigem permissão específica e auditoria.

## 3. Campanhas e links

### 3.1 Campanha
Campos: nome, slug estável, descrição, objetivo, canal, fonte, mídia, datas, fuso, responsável, destino padrão, status (draft/scheduled/active/paused/ended/archived), custo/orçamento opcional, moeda, metas e observações. Uma campanha pode conter muitos links, criativos, afiliados, QR Codes e códigos.

### 3.2 Links rastreáveis
Cada link pertence a uma campanha e pode identificar criativo/peça, canal, fonte, mídia, afiliado, cupom, validade, estado e destino. Exemplos:
- Instagram para produto;
- WhatsApp para categoria;
- link de afiliado;
- QR em panfleto por região, evento ou lote;
- código digitável impresso para quem não usa QR.

### 3.3 Redirecionador first-party
Criar endpoint próprio de URL curta (ex.: `/go/{slug}`). Deve validar estado/validade, bloquear open redirect por allowlist, registrar click válido com deduplicação/bot filtering e redirecionar rapidamente. Falha analítica não deve necessariamente impedir navegação (fail-open controlado). Não expor IDs internos nem aceitar destino arbitrário.

### 3.4 Divulgação offline
Permitir códigos distintos por campanha, material, arte, região/evento/ponto e lote. Atribuição ocorre pelo QR/código utilizado, nunca por geolocalização precisa do visitante. Registrar lote e local de distribuição como metadados administrativos da campanha, não como localização do usuário.

## 4. Afiliados e comissão

Cadastro: nome público, contato operacional mínimo, status, campanhas, links/códigos, termos aceitos, regra de comissão versionada e responsável. Dados fiscais/financeiros ficam em módulo restrito; não duplicar dados completos nos eventos.

Marketing attribution não paga comissão automaticamente. Definir regra comercial separada: janela, modelo, prioridade link/cupom, autoindicação, fraude, cancelamentos/devoluções, base de cálculo, teto e moeda. Recomendação inicial: guardar first-touch e last-touch para análise, usar last eligible non-direct click como atribuição padrão de relatório e definir regra única e explícita para comissão. Pedido elegível deve estar confirmado no backend; descontar cancelamentos/devoluções conforme política. Heurísticas não bloqueiam pedido/pagamento automaticamente; sinalizam para revisão humana.

## 5. Identidade logada e deslogada

### Anônimo
Quando permitido pela política de privacidade, gerar identificador aleatório first-party (UUID ou equivalente seguro), sessão com expiração por inatividade e prazo máximo configurável. Web usa cookie first-party com flags de segurança adequadas; app usa identificador de instalação/sessão. Não usar fingerprinting, canvas, fontes, IP persistente ou combinação invasiva de atributos.

### Autenticado
Backend obtém identidade da sessão validada; nunca confiar em user_id enviado pelo cliente. Eventos futuros podem ser associados ao ID interno do cliente, sem nome, e-mail, telefone ou CPF no payload analítico. Separar métricas de contas autenticadas e visitantes pseudônimos.

### Login e logout
Após login, vincular somente sessão anônima recente e elegível, no servidor, conforme finalidade/base legal. Não unir dispositivos automaticamente nem sobrescrever dados de outra conta em dispositivo compartilhado. Logout encerra associação à conta anterior. Deve ser possível desvincular, anonimizar ou excluir conforme direitos aplicáveis.

## 6. Taxonomia de eventos

Eventos úteis:
- Aquisição: campaign_link_clicked, landing_page_viewed, campaign_code_applied.
- Navegação: page_viewed, category_viewed, product_viewed, internal_search_performed (consulta normalizada e permitida).
- Intenção: product_added_to_cart, product_quantity_changed, product_removed_from_cart, checkout_started, checkout_step_completed (sem dados digitados), service_booking_started.
- Conversão: purchase_completed (derivado no servidor), order_item_cancelled, order_item_returned, service_booking_confirmed, work_order_created/completed quando útil.

Não rastrear mousemove, cada scroll, teclas, foco/blur, render React ou mudanças cosméticas. Scroll só em marcos discretos e se houver finalidade. Compra, pagamento, cancelamento e estoque nunca dependem de evento do navegador.

Payload mínimo: event_id idempotente, event_name, schema_version, timestamp de recebimento do servidor, visitor/session pseudônimos, customer_id derivado da sessão, IDs de produto/categoria, quantidade, campaign/link/affiliate e tipo de página quando aplicável. Não guardar URL com query pessoal, referer integral, IP persistente, user-agent bruto, dados de formulário, senhas, cartão ou dados sensíveis. Payloads são allowlisted e tipados.

## 7. Redução do consumo do banco

- Registrar apenas eventos relevantes e deduplicar por event_id.
- Deduplicar visualizações repetidas do mesmo produto na mesma sessão dentro de janela configurável.
- Rate limit por sessão, usuário e endpoint; limitar tamanho e quantidade do lote.
- SDK acumula eventos e envia lote (por exemplo, 10–20 eventos ou poucos segundos, configurável); não depender do evento de fechamento da página/app.
- Retry com backoff somente para lotes idempotentes.
- Eventos de compra são registrados pelo backend transacional.
- Evitar índices redundantes e JSONB como único campo consultável; campos de filtro são tipados.
- Dashboards leem agregados.
- Avaliar particionamento mensal de eventos brutos apenas se volume medido justificar; aumenta complexidade de migrations e operação.

Modelo lógico:
- marketing_campaign, marketing_tracking_link;
- marketing_affiliate, marketing_affiliate_terms;
- analytics_event (bruto, retenção curta);
- analytics_session e analytics_identity_link;
- analytics_attribution_touch e analytics_order_attribution;
- analytics_product_daily, analytics_category_daily, analytics_campaign_daily, analytics_channel_daily;
- analytics_*_monthly;
- analytics_consolidation_run.

Nomes são conceituais; modelo físico, índices e migrations dependem de modelagem e PoC.

## 8. Indicadores fixos da plataforma

### Aquisição
Cliques válidos; sessões atribuídas; visitantes únicos estimados; novos clientes atribuídos; pedidos/receita líquida atribuídos; conversão por campanha, canal, fonte, mídia, link e afiliado; custo por aquisição e ROI apenas quando custo e fórmula estiverem disponíveis.

### Produtos e categorias
Produtos/categorias mais visualizados; visitantes/sessões por produto; mais adicionados ao carrinho; unidades adicionadas; mais removidos; taxa de adição por visualização; produtos com mais checkout; produtos com maior conversão; muita visualização/baixa conversão; categorias por conversão e receita; buscas sem resultado se permitido.

### Funil
Sessões com produto visto, carrinho, checkout e pedido confirmado; taxas com denominadores explícitos; abandono estimado por inatividade; tempo agregado entre etapas.

### Vendas e assistência
Pedidos/itens por produto, categoria e campanha; receita bruta, descontos, frete, cancelamentos, devoluções e receita líquida com fórmulas; ticket médio; clientes novos/recorrentes quando permitido; agendamentos e OS atribuídos a canais, sem confundir abertura de OS com venda.

### Segmentos
Web versus App Cliente; autenticado versus anônimo; categorias amplas de dispositivo se necessárias. Não incluir App Admin em métricas de clientes. Região somente em granularidade apropriada e justificada.

Cada KPI deve documentar fórmula, unidade, janela, fonte, timezone, deduplicação e denominador. Sem dados deve ser “sem dados”, não zero.

## 9. Atribuição

Manter first-touch e last-touch separadamente. Salvar snapshot de atribuição por pedido/item no momento da conversão. Proposta inicial: janela analítica configurável (30 dias como hipótese a validar); last eligible non-direct click como atribuição principal; first-touch para descoberta; acesso direto não apaga automaticamente toque não direto ainda elegível; cupom é dimensão de influência; afiliado segue regra comercial própria. Não atribuir receita por page_view isolada. Checkout visitante pode ser atribuído sem exigir cadastro.

## 10. Consolidação diária e mensal

- Eventos brutos são temporários.
- Rotina diária agrega por dia, produto, categoria, campanha, canal e dimensões permitidas.
- Rotina mensal fecha períodos e reconcilia agregados diários.
- Mês corrente usa agregados diários e transações recentes, sem varrer logs.
- Timestamps em UTC; fechamento por timezone de negócio definido.
- Agregados efetivamente não identificáveis podem ter retenção prolongada; pseudônimos e pontos de contato individualizados têm retenção própria.

Cada execução registra período, timezone, versão da fórmula, watermark, contagens elegíveis/ignoradas/duplicadas/inválidas, reconciliação/checksum, status, iniciador e erros sanitizados. Reprocessar deve substituir/reconciliar agregados idempotentemente, sem duplicar. Alteração de fórmula exige nova versão.

### Ordem obrigatória
1. Selecionar período fechado.
2. Simular volume, tamanho e agregados afetados.
3. Calcular em transação ou lotes controlados.
4. Conferir contagens, totais e checksums.
5. Marcar como verified.
6. Só depois liberar expurgo dos eventos brutos vencidos.
7. Registrar quantidade removida, período e responsável.
8. Preservar evidência da execução sem preservar payload eliminado.

Falha ou divergência bloqueia expurgo. Consolidação não apaga pedidos, pagamentos, estoque, documentos fiscais, auditoria obrigatória ou evidências de comissão.

## 11. Operação manual no Admin

Tela Marketing → Consolidação e retenção:
- volume por tabela/camada e por período;
- períodos pendentes;
- última execução e resultado;
- política de retenção e elegibilidade para expurgo;
- **Simular consolidação**;
- **Executar consolidação**;
- **Reprocessar período** (motivo obrigatório);
- **Expurgar eventos consolidados e vencidos** (ação separada);
- histórico e divergências.

Fluxo: escolher período → simular → confirmar com permissão/reautenticação → executar com lock, lotes e checkpoints → verificar → expurgo separado e auditado. Não oferecer botão único que consolida e apaga sem preview. Não expurgar mês aberto, execução falha ou período sem agregados verificados.

## 12. Retenção e privacidade

Prazos abaixo são parâmetros iniciais para discussão, não prazos legais:
- eventos brutos de navegação: até 90 dias;
- sessões e identificadores pseudônimos: até 90 dias após última atividade, salvo justificativa documentada;
- pontos de contato individualizados: apenas pelo prazo necessário à atribuição/contestação;
- agregados efetivamente não identificáveis: retenção histórica conforme finalidade;
- pedidos, pagamentos, notas, comissões e auditoria: retenção transacional/legal própria, nunca a política de analytics.

Validar base legal, cookies/SDK, transparência, consentimento quando aplicável, direitos dos titulares e prazos com responsável de privacidade/jurídico. Analytics essencial, marketing, afiliados e personalização podem ter finalidades distintas. Respeitar recusas e revogações em Web e apps. Pseudonimização não equivale a anonimização. IP/logs de segurança ficam separados. Não compartilhar navegação individual com afiliados.

Expurgo em lotes limitados, fora de pico, com lock, checkpoint e métricas. Particionamento mensal só após medir volume e testar migrations, locks, índices e operação no Supabase.

## 13. Testes e critérios de aceite

- [ ] Eventos duplicados são deduplicados e payload inválido rejeitado.
- [ ] Cliente não consegue forjar identidade ou compra.
- [ ] Visitante não é identificado nominalmente.
- [ ] Login associa apenas sessão elegível; logout encerra associação.
- [ ] Preferências de privacidade são respeitadas.
- [ ] Campanha gera múltiplos links/QR e panfletos têm códigos por lote.
- [ ] Link expirado/inativo e open redirect são bloqueados.
- [ ] Bot/clique repetido não infla métricas indevidamente.
- [ ] Pedido atribuído usa confirmação transacional.
- [ ] Comissão respeita elegibilidade, cancelamento e devolução.
- [ ] Dashboards consultam agregados.
- [ ] Reexecução não duplica agregados.
- [ ] Falha/divergência impede expurgo.
- [ ] Consolidação manual exige permissão, simulação e auditoria.
- [ ] Expurgo não alcança tabelas transacionais.
- [ ] Rotinas não degradam checkout/estoque.

## 14. Fases

1. Aprovar taxonomia, KPIs, finalidades, bases legais, janelas e retenção.
2. Modelar campanhas, links, eventos, sessões, atribuição e agregados.
3. Implementar ingestão em lote, validação, idempotência e rate limit.
4. Implementar campanhas, redirect, QR, códigos offline e afiliados.
5. Implementar dashboards.
6. Implementar consolidação diária/mensal, simulação, reprocessamento e expurgo separado.
7. Testar carga, privacidade, segurança, reconciliação e recuperação.

Não começar pelo expurgo automático. Primeiro provar qualidade e consistência dos agregados em ambiente não produtivo.

## 15. Limites

Fora do escopo: fingerprinting, cross-site tracking, session replay, coleta contínua de scroll/mouse/teclado, compartilhamento de perfis individuais com afiliados, comissões pagas por heurística, exclusão antes de verificação e retenção indefinida de eventos brutos.

**Estado:** especificação proposta. Não cria tabelas, jobs, funções, consentimento ou rotinas Supabase. Alterações de banco e execução remota dependem dos gates e autorizações dos documentos 20 e 21.
