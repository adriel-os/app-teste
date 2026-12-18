# 26 — Privacidade, consentimentos, cookies, direitos do titular e registros de pedidos

**Status:** especificação funcional e técnica para o MVP. Os textos jurídicos são modelos iniciais e exigem validação profissional antes da publicação.  
**Escopo:** Web, checkout de visitante, conta do cliente, App Cliente, App Equipe/Admin, API e painel administrativo.

## 1. Objetivos e princípios

Implementar transparência, escolhas reais, registro de manifestações, atendimento aos direitos dos titulares e retenção proporcional. Considerar a LGPD (Brasil), GDPR e ePrivacy (União Europeia), UK GDPR/PECR (Reino Unido) e leis locais aplicáveis nos mercados efetivamente atendidos, como CCPA/CPRA (Califórnia). Não declarar conformidade universal automática: a aplicabilidade depende do público, território, entidade controladora, operações, fornecedores e fluxos reais.

Princípios:
- Privacidade desde a concepção e por padrão; minimização, finalidade, transparência, segurança e prestação de contas.
- Não condicionar compra ou uso essencial a consentimentos opcionais de marketing, analytics não essencial ou publicidade.
- Separar aceite contratual, ciência de avisos, consentimento e outras bases legais. Não usar um checkbox genérico para tudo.
- Não ativar cookies, pixels, SDKs ou tecnologias não essenciais antes da escolha válida quando a legislação aplicável exigir consentimento.
- Recusa tão simples quanto aceitar; preferências alteráveis e consentimentos revogáveis sem custo.
- Registrar versão, idioma, jurisdição/regra aplicada, data/hora, canal, escolhas e evidências mínimas.
- Não prometer exclusão absoluta quando houver retenção legal legítima; explicar o que será apagado, anonimizado, bloqueado ou retido e por quê.

## 2. Central de documentos legais configurável no Admin

Criar Admin > Configurações > Legal e Privacidade, com documentos versionados e publicação controlada.

Tipos mínimos:
1. Termos de Uso da Plataforma.
2. Política de Privacidade.
3. Aviso/Política de Cookies e tecnologias semelhantes.
4. Política de Compras, Pagamentos, Entrega e Cancelamentos.
5. Política de Trocas, Devoluções, Reembolsos e Garantia.
6. Termos de Agendamento, Serviços e Assistência Técnica.
7. Avisos específicos de marketing, afiliados e analytics, quando aplicável.
8. Identificação do controlador, canal de privacidade/DPO quando aplicável, endereço e contato.

Cada documento terá identificador, título, conteúdo, idioma, jurisdição/mercado, versão, estado (rascunho, revisão, publicado, substituído), vigência, autor, revisor/aprovador, motivo da alteração, hash do conteúdo publicado e histórico imutável. Suportar variáveis da empresa e campos obrigatórios. Bloquear publicação se informações essenciais estiverem vazias.

Fluxo: rascunho → revisão jurídica/privacidade → aprovação → publicação agendada ou imediata → arquivo da versão anterior. Alteração material pode exigir novo aceite ou ciência conforme análise. Nunca invalidar retroativamente evidências anteriores. O cliente consulta a versão vigente e, quando pertinente, a versão que aceitou.

Editor sem scripts, HTML ou CSS arbitrários; renderização segura e sanitizada. Publicação auditável e reversível sem apagar o histórico.

## 3. Avisos, aceite e experiência do cliente

### 3.1 Primeira visita e banner de cookies

Exibir aviso claro com finalidade geral, links para políticas e ações equivalentes e visíveis: **Aceitar opcionais**, **Rejeitar opcionais** e **Configurar**. Informar categorias, finalidades, fornecedores/terceiros e duração. Disponibilizar acesso persistente às preferências no rodapé e nas configurações da conta.

Categorias: estritamente necessários (sempre ativos, sem classificá-los como consentimento opcional), preferências/funcionais, analytics/medição e publicidade/marketing. Categorias opcionais desativadas por padrão quando exigido. Não usar caixas pré-marcadas, consentimento por rolagem, silêncio ou continuidade de navegação. Bloquear scripts, pixels e SDKs opcionais até autorização. Registrar prova de consentimento e versão do aviso. Renovar solicitação após mudança material de finalidade/fornecedor ou quando a validade configurada e legalmente avaliada expirar.

### 3.2 Termos e contratação

No cadastro, checkout, contratação de serviço e funcionalidades relevantes:
- disponibilizar termos e políticas antes da ação final;
- obter manifestação afirmativa separada para aceite contratual quando necessário;
- apresentar resumo dos pontos importantes e link para o texto integral;
- não marcar caixas antecipadamente;
- guardar versão exata e evento comprobatório;
- não exigir aceite de marketing como condição de compra.

Na compra como visitante, registrar aceite vinculado ao pedido e referência de checkout/sessão, sem obrigar criação de conta.

### 3.3 Reaceite

Exigir novo aceite apenas quando houver alteração material dos termos contratuais ou exigência legal. Mudanças editoriais podem gerar ciência sem novo aceite. A regra é configurável por tipo de documento, sujeita a aprovação e sem transformar consentimento opcional em condição de acesso.

## 4. Área do cliente: privacidade e controle de dados

Criar Minha Conta > Privacidade e Dados, disponível também por canal alternativo acessível.

Ações:
- visualizar e alterar preferências de cookies, analytics e marketing;
- revogar consentimentos opcionais;
- solicitar cópia/acesso e correção;
- solicitar exclusão da conta e dados pessoais elegíveis;
- solicitar anonimização/bloqueio quando cabível;
- apagar dados de navegação e histórico comportamental associado, respeitados os limites descritos;
- acompanhar status e protocolo.

Exigir reautenticação proporcional para ações sensíveis. Oferecer verificação alternativa segura para quem perdeu acesso, sem exigir documentos excessivos.

### 4.1 Apagar dados de navegação

A ação Apagar meus dados de navegação deve apagar ou desvincular sessões, identificadores pseudônimos, eventos brutos, pesquisas, páginas/produtos visualizados, carrinhos abandonados e preferências comportamentais elegíveis; revogar identificadores/cookies próprios e encerrar sessões pertinentes; propagar instruções a operadores quando aplicável; manter apenas evidências mínimas da solicitação quando houver base legal.

Não apagar pedidos, pagamentos, registros fiscais, garantias, ordens de serviço, registros de segurança ou auditoria que precisem ser mantidos. Antes da confirmação, informar escopo, exceções e prazo estimado. Não usar fingerprinting. A exclusão de analytics não pode comprometer registros transacionais ou financeiros.

### 4.2 Excluir conta e dados pessoais

Fluxo com confirmação explícita, reautenticação, protocolo, análise de dependências e fila auditável. Ao concluir:
- desativar credenciais e sessões; revogar tokens;
- remover perfil, endereços salvos, preferências e dados pessoais sem fundamento válido para retenção;
- excluir ou anonimizar dados de marketing e analytics vinculáveis, quando aplicável;
- desvincular dispositivos e notificações;
- manter registros transacionais estritamente necessários, com acesso restrito, prazo definido e finalidade documentada;
- informar categorias eliminadas, anonimizadas ou retidas, justificativa e, quando possível, data prevista de descarte.

A conta excluída não poderá ser reativada automaticamente. Não reutilizar dados retidos para marketing ou finalidades incompatíveis. Uma nova conta será um novo cadastro.

### 4.3 Prazos e exceções

Definir SLA operacional por tipo de solicitação e jurisdição, com alertas e escalonamento. Não codificar prazo universal sem análise legal. Se houver impossibilidade total ou parcial, registrar motivo, fundamento, dados afetados e resposta ao titular. Pedidos pendentes, disputas, chargebacks, prevenção a fraude e obrigações legais devem ser avaliados caso a caso; não justificam retenção indiscriminada.

## 5. Espelho imutável dos dados no momento da compra/contratação

No fechamento confirmado de cada pedido ou contratação, criar snapshot dos dados estritamente necessários para comprovar e executar aquela transação. O snapshot é histórico do pedido, não uma cópia viva do perfil.

Campos possíveis, conforme necessidade: nome/razão social e identificação necessária; e-mail e telefone de contato da operação; endereços de cobrança e entrega; destinatário e instruções de entrega; identificação fiscal estritamente necessária; unidade/loja, itens, quantidades, preços, descontos, frete, tributos, condições, forma/status de pagamento (sem dados completos de cartão); termos/políticas e versões aplicáveis, aceite/ciência e timestamp; dados do serviço/equipamento e escopo contratado.

Regras:
- snapshot gerado no servidor a partir de dados validados; nunca confiar em payload arbitrário do cliente.
- snapshot imutável após confirmação; correções posteriores por eventos/adendos auditáveis, sem sobrescrever o original.
- alterações futuras do perfil não alteram snapshot nem apresentação histórica do pedido.
- lista e detalhes exibem o snapshot, com rótulo como “Dados informados nesta compra”.
- separar snapshot transacional de perfil atual, endereço salvo e identidade de login.
- acesso limitado por papel e finalidade; mascarar dados em listagens e logs.
- retenção por categoria e jurisdição; descarte seguro ao fim do prazo, salvo retenção adicional justificada.
- não incluir dados de cartão, credenciais, tokens ou dados sensíveis desnecessários.
- permitir correção do dado do pedido por fluxo formal quando cabível, preservando histórico.

A exclusão da conta remove o perfil vivo elegível, mas não reescreve pedidos históricos legalmente retidos. Quando possível, separar a chave de associação com a conta e manter o registro transacional minimizado. Avaliar anonimização efetiva quando cessar a necessidade de identificar o titular; pseudonimização não equivale a anonimização.

## 6. Cancelamentos, devoluções e reembolsos

A política configurável deve distinguir cancelamento antes/depois do pagamento, antes do envio, arrependimento em compra à distância e hipóteses legais, produto enviado/entregue, devolução e logística reversa, produtos personalizados/digitais e serviços iniciados, agendamento/falta/reagendamento, defeito, garantia legal/contratual e assistência técnica. Informar prazos, canais, custos, reembolso, estorno e comunicação.

Não configurar renúncia genérica a direitos legais. Regras comerciais parametrizadas por país/estado, categoria, canal, tipo de produto/serviço e etapa do pedido, sempre subordinadas à norma obrigatória. Exibir resumo antes da compra e política completa acessível. Revisão jurídica no Brasil e assessoria local nos mercados externos atendidos.

## 7. Modelo lógico sugerido (não é autorização para DDL)

- legal_document: metadados e versionamento.
- legal_document_publication: publicação, vigência, hash e aprovadores.
- legal_acceptance: aceite contratual/ciência por titular, pedido ou sessão.
- privacy_consent: consentimentos por finalidade/categoria, versão, origem e estado.
- cookie_vendor e cookie_category: inventário de tecnologias e fornecedores.
- privacy_request: acesso, correção, exclusão, portabilidade, oposição/revogação e status.
- privacy_request_action: execução, exceções, evidências e operadores acionados.
- customer_data_snapshot: retrato transacional imutável associado a pedido/serviço.
- retention_rule: finalidade, categoria, jurisdição, prazo/regra e fundamento.
- privacy_audit_event: trilha de auditoria minimizada.

Relações devem seguir modelo oficial, RLS e menor privilégio. Consentimentos e solicitações não devem ser graváveis diretamente pelo cliente em tabelas privilegiadas; operações via API central com validação, idempotência e auditoria. Nunca confiar em user_id enviado pelo cliente para definir titularidade.

## 8. Segurança, auditoria e governança

API central versionada; autorização no servidor e RLS como defesa adicional. Separar editor, revisor jurídico/privacidade, aprovador e publicador. Logs sem conteúdo excessivo; não registrar documentos completos, cookies secretos, tokens ou payloads integrais. Criptografia em trânsito/em repouso, gestão e rotação de chaves. Exportações protegidas, links temporários e expiração; registrar acesso administrativo a snapshots.

Jobs de exclusão idempotentes, com checkpoints, retries, dead-letter e reconciliação. Bloquear exclusão automática se houver dependência transacional/legal não resolvida e encaminhar para análise humana. Avaliar operadores, contratos de tratamento, transferências internacionais, subprocessadores e localização dos dados. Manter inventário de tratamentos, bases legais, finalidades, prazos e avaliação de legítimo interesse quando usada. Plano de resposta a incidentes e comunicação conforme regras aplicáveis. Testes de autorização cruzada, exportação, exclusão parcial, restauração, retenção, consentimento e bloqueio de scripts.

## 9. Critérios de aceite

1. Banner oferece aceitar, rejeitar e configurar com destaque equivalente.
2. Tecnologias opcionais não disparam antes do consentimento quando exigido.
3. Preferências podem ser alteradas e consentimentos revogados.
4. Aceite de termos, consentimento de marketing e escolhas de cookies são registros separados.
5. Cada evidência aponta para versão exata e contexto mínimo necessário.
6. Visitante compra sem criar conta e o aceite fica vinculado ao pedido.
7. Cliente apaga dados de navegação elegíveis sem apagar pedidos legalmente retidos.
8. Cliente solicita exclusão da conta e acompanha resultado e exceções.
9. Snapshot permanece igual após alteração de perfil ou exclusão da conta, dentro da retenção aplicável.
10. Dados retidos são minimizados, restritos, não usados para marketing e eliminados ao fim do prazo.
11. Política de cancelamento respeita direitos obrigatórios e é exibida antes da contratação.
12. Admin mantém versões, aprovações, hashes, vigência e histórico sem sobrescrita.
13. Interface informa o que foi apagado, retido ou anonimizado e por quê.
14. Testes cobrem LGPD, GDPR/ePrivacy, UK GDPR/PECR e leis locais relevantes ao mercado atendido.

## 10. Modelos iniciais de texto — sujeitos a preenchimento e revisão jurídica

Os textos abaixo são modelos operacionais, não parecer jurídico nem garantia de conformidade. Completar razão social, CNPJ/identificação, endereço, contatos, mercados, fornecedores, finalidades reais, bases legais, prazos e fluxos efetivos.

### 10.1 Aviso curto de privacidade
“Respeitamos sua privacidade. Utilizamos seus dados para permitir a navegação, processar compras e serviços, entregar pedidos, prestar suporte, cumprir obrigações legais e proteger a plataforma. Quando necessário, solicitaremos sua autorização separada para finalidades opcionais, como determinadas medições e comunicações de marketing. Consulte nossa Política de Privacidade para conhecer os dados tratados, finalidades, compartilhamentos, prazos de retenção e como exercer seus direitos. Você pode gerenciar suas preferências e solicitar acesso, correção ou exclusão dos dados elegíveis na área Privacidade e Dados.”

### 10.2 Banner de cookies
“Usamos cookies e tecnologias semelhantes para manter a plataforma funcionando. Com sua autorização, também poderemos usar tecnologias opcionais para lembrar preferências, medir o uso e personalizar publicidade. Você pode aceitar, rejeitar ou escolher por categoria. Cookies estritamente necessários permanecem ativos porque viabilizam funções solicitadas, como segurança, sessão e carrinho. Saiba mais no Aviso de Cookies.”

Ações: “Aceitar opcionais” | “Rejeitar opcionais” | “Configurar”.

### 10.3 Termos de uso — trecho de aceite
“Ao selecionar ‘Li e aceito os Termos de Uso’, você confirma que teve acesso à versão indicada, pôde consultá-la antes de utilizar a funcionalidade e concorda com as condições aplicáveis. Autorizações opcionais de marketing e cookies são solicitadas separadamente e podem ser recusadas ou revogadas sem impedir funcionalidades que não dependam delas. Os direitos previstos em lei permanecem preservados.”

### 10.4 Política de compras, cancelamentos e devoluções — trecho
“Você poderá solicitar cancelamento, devolução ou reembolso pelos canais informados nesta política. O tratamento da solicitação observará a etapa do pedido, a natureza do produto ou serviço e os direitos obrigatórios previstos na legislação aplicável ao local da contratação. Nada nesta política limita direitos que não possam ser afastados por contrato. Prazos, condições de logística reversa e forma de reembolso serão informados de maneira clara e antes da conclusão da compra, conforme aplicável.”

### 10.5 Exclusão de conta — aviso de confirmação
“A exclusão desativará sua conta e removerá ou anonimizará os dados pessoais que não precisem ser mantidos. Alguns registros relacionados a compras, pagamentos, garantias, serviços, obrigações fiscais, prevenção a fraude ou defesa de direitos poderão ser preservados pelo período necessário e permitido por lei. Esses registros serão separados do perfil ativo, terão acesso restrito e não serão usados para marketing. Seus pedidos poderão continuar visíveis em registros históricos minimizados, sem que alterações futuras de perfil modifiquem os dados registrados no momento da compra.”

### 10.6 Apagar dados de navegação — aviso
“Esta ação apagará ou desvinculará os dados de navegação elegíveis, como sessões, pesquisas, páginas e produtos visualizados e eventos comportamentais associados. Ela não apaga registros de compras, pagamentos, garantias ou serviços que precisem ser mantidos por obrigação legal ou outra base válida. A exclusão pode levar algum tempo para alcançar sistemas e fornecedores. Você receberá um protocolo e poderá acompanhar o resultado.”

## 11. Referências normativas e fontes oficiais para revisão

- Brasil — Lei nº 13.709/2018 (LGPD), especialmente princípios, bases legais, direitos do titular, término e conservação.
- ANPD — Guia Orientativo “Cookies e Proteção de Dados Pessoais”: https://www.gov.br/anpd/pt-br/assuntos/noticias-periodo-eleitoral/anpd-lanca-guia-orientativo-201ccookies-e-protecao-de-dados-pessoais201d
- União Europeia — GDPR (Regulamento UE 2016/679): https://eur-lex.europa.eu/eli/reg/2016/679/oj
- Comissão Europeia — bases legais: https://commission.europa.eu/law/law-topic/data-protection/information-business-and-organisations/legal-grounds-processing-data_en
- União Europeia — cookies e privacidade online: https://europa.eu/youreurope/business/growing/digitalising/online-privacy/index_en.htm
- Reino Unido — ICO, cookies e PECR: https://ico.org.uk/for-organisations/direct-marketing-and-privacy-and-electronic-communications/guide-to-pecr/cookies-and-similar-technologies/
- Califórnia — CCPA/CPRA: https://oag.ca.gov/privacy/ccpa

**Observação de escopo:** esta especificação não substitui análise jurídica por jurisdição. Antes de atender consumidores fora do Brasil, mapear países/estados efetivamente atendidos, entidade controladora, representantes quando exigidos, transferências internacionais, regras de consumo, cookies, marketing direto, retenção e mecanismos de exercício de direitos.
