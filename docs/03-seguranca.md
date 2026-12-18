# 03 — Segurança da informação e privacidade

## Objetivo
Proteger dados pessoais, credenciais, pedidos, pagamentos, agenda e informações operacionais. Este documento é uma linha de base, não certificação nem garantia de imunidade; controles precisam ser implementados, testados e revisados.

## Identidade e senhas
- Usar Supabase Auth ou solução equivalente validada.
- Nunca armazenar senha em texto puro nem criar algoritmo próprio.
- Exigir autenticação nas áreas privadas.
- Aplicar autorização por papel e escopo; autenticação não concede acesso irrestrito.
- Prever recuperação de conta, revogação de sessões e expiração adequada.
- Considerar MFA obrigatório para administradores.
- Não usar metadados editáveis pelo usuário como fonte de autorização.

## Dados e criptografia
- TLS/HTTPS em todas as comunicações.
- Criptografia em repouso oferecida pela infraestrutura, confirmando escopo do provedor/plano.
- Criptografia adicional na aplicação para campos sensíveis quando a análise de risco justificar.
- Gestão, rotação e separação de chaves por ambiente.
- Minimização de dados, retenção definida e atendimento aos direitos aplicáveis da LGPD.
- Não registrar dados pessoais, tokens, senhas ou segredos sem necessidade.

Senhas são responsabilidade do provedor de identidade, armazenadas com hash seguro; não são criptografadas e guardadas pela aplicação.

## Supabase/PostgreSQL
- RLS em todas as tabelas expostas pela Data API.
- Políticas específicas por operação, perfil e propriedade do registro.
- Testes contra acesso cruzado entre contas (IDOR/BOLA).
- Revisão de views, funções, triggers e permissões.
- Nunca expor service_role ou secret key no navegador.
- Chaves publishable/client-side só com RLS e grants corretamente configurados.
- Segredos em variáveis de ambiente protegidas; nunca no GitHub.
- Privilégio mínimo e backups com restauração testada.

## Aplicação e APIs
- Validar dados no servidor.
- Autenticar e autorizar cada operação sensível.
- Cookies seguros: HttpOnly, Secure e SameSite conforme o fluxo.
- CORS restritivo, headers de segurança e CSP adequada.
- Consultas parametrizadas/SDK seguro contra SQL injection.
- Escapar conteúdo conforme contexto para reduzir XSS.
- Rate limiting em login, cadastro, recuperação, busca e endpoints sensíveis.
- Limitar payload e uploads.
- Recalcular preço, total e disponibilidade no servidor; não confiar no navegador.

## DDoS e disponibilidade
Usar CDN, firewall/WAF e proteções antiabuso da hospedagem; rate limiting por IP/conta/rota; monitorar picos, erros e consumo; definir resposta a incidentes. Mitigação depende da infraestrutura e do plano contratado: não prometer proteção absoluta.

## Pagamentos
Usar gateway; não armazenar número completo do cartão ou CVV. Preferir checkout hospedado/tokenização. Validar assinatura dos webhooks, processar de forma idempotente e validar pedido, valor e moeda. Nunca confirmar pagamento apenas pelo retorno do navegador.

## Auditoria e cadeia de suprimentos
Auditar alterações de preço, estoque, permissões, cancelamentos, reembolsos e agenda. Restringir logs e evitar segredos. Atualizar dependências, revisar vulnerabilidades, fixar versões, proteger branch principal e separar ambientes.

## LGPD
Mapear dados, finalidade, base legal, compartilhamento, retenção e direitos dos titulares. Definir política de privacidade, termos e processo de incidentes antes da abertura pública.

## Checklist de produção
- [ ] RLS habilitada e testada em tabelas expostas.
- [ ] Testes de autorização entre usuários e perfis.
- [ ] MFA para administradores, quando suportado.
- [ ] Segredos fora do repositório e do bundle do navegador.
- [ ] Webhooks autenticados e idempotentes.
- [ ] Rate limiting e proteção de borda.
- [ ] Backup e restauração testados.
- [ ] Logs sem segredos e com acesso restrito.
- [ ] Privacidade e termos revisados.
- [ ] Testes de segurança e dependências executados.

## Privacidade e segurança do rastreamento analítico first-party

Eventos analíticos de produtos serão armazenados no banco próprio e limitados às finalidades informadas. Usar visitor_id aleatório e pseudônimo para visitantes não autenticados, sem fingerprinting invasivo; associar a conta somente após autenticação e conforme base legal, transparência e consentimento quando exigido. Não coletar senhas, conteúdo de formulários, dados de pagamento ou dados sensíveis para analytics.

Definir retenção, controle de acesso, minimização, anonimização/exclusão quando cabível e separação entre analytics, auditoria e logs de segurança. Evitar armazenar IP em eventos analíticos; qualquer uso para segurança deve ser separado, restrito e ter retenção própria. Eventos de compra, pagamento e cancelamento devem ser confirmados no servidor a partir dos registros transacionais, não confiados ao navegador. Consultar docs/11-analytics-proprios-e-rastreamento-de-produtos.

## Proteção dos dados cadastrais dos clientes
CPF, nome civil, e-mail, telefone e endereços são dados pessoais. Restringir acesso por finalidade e perfil, mascarar CPF, proteger dados em trânsito e repouso, avaliar criptografia de campo e gerenciar chaves no servidor. Não registrar CPF, códigos de verificação ou tokens em logs, URLs ou analytics. Códigos devem expirar, ser de uso único e ter tentativas/reenvios limitados. Fluxos OAuth/OIDC validam state, nonce, issuer, audience, assinatura e expiração. Dígitos verificadores não comprovam titularidade ou nome oficial; consultas devem usar fonte autorizada. Definir retenção, transparência, base legal e direitos LGPD. Ver docs/12-cadastro-clientes-login-social-e-validacao-cadastral.md.

## Blacklist de nomes no cadastro
A lista de nomes proibidos será mantida somente por usuários administrativos autorizados, com auditoria de inclusão, alteração, ativação e desativação. Não expor a blacklist em endpoints públicos nem permitir que usuários comuns a consultem. Validar o nome no servidor, normalizar antes da comparação e evitar mensagens de erro que revelem o conteúdo da lista. A blacklist é uma regra de moderação cadastral, não um mecanismo de verificação de identidade.


## Segurança do bootstrap e reinicialização da plataforma
A senha do primeiro administrador será recebida apenas por formulário HTTPS e processada pelo Supabase Auth; não armazenar senha, hash próprio, tokens ou segredos em tabelas de perfil, seeds, logs, analytics, arquivos ou variáveis públicas. A rota de primeiro acesso deve validar no servidor estado persistente pending e impedir concorrência/duplicação. Após completed, bloquear reentrada pública. A reabertura exige papel proprietário, sessão recente, reautenticação, MFA, backup verificado, confirmação reforçada e auditoria. O comportamento padrão preserva pedidos, clientes, pagamentos, estoque, OS e documentos fiscais. Limpeza total é operação separada, desabilitada no MVP. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


## Backup obrigatório antes de reinicialização destrutiva
A reinicialização completa exige backup integral armazenado fora do banco/projeto que será limpo, criptografado e com acesso restrito. Validar integridade e, quando tecnicamente viável, testar restauração em ambiente isolado antes de permitir a limpeza. Se backup ou verificação falhar, bloquear a operação destrutiva. Registrar escopo, ambiente, versão do esquema, checksum e resultado sem expor credenciais ou URLs assinadas. Após limpeza, invalidar sessões conforme escopo e manter backup pelo prazo aprovado. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


## Controles contra abuso da reinicialização
A reinicialização completa prefere segregação de funções: proprietário solicita e segundo administrador de segurança, em conta independente, aprova; solicitante não aprova a própria ação. Se houver somente um administrador, usar exclusivamente o fluxo excepcional de código temporário enviado ao e-mail verificado, sem dispensar MFA, reautenticação, janela de espera e auditoria. Exigir MFA resistente a phishing (preferência WebAuthn/passkey ou FIDO2), reautenticação em cada etapa, aprovações vinculadas ao ambiente/escopo/backup, janela de espera com notificação e cancelamento. Isolar execução destrutiva em worker dedicado com credenciais efêmeras e privilégio mínimo; credenciais de destruição não ficam no processo web e não podem apagar backups. Armazenar backup em conta separada, criptografado, versionado e imutável quando suportado. Auditoria append-only fora do banco alvo, alertas independentes, proteção CSRF/replay/rate limit e validação de origem. Qualquer falha ou incerteza bloqueia a limpeza. Esses controles reduzem risco, mas não garantem imunidade absoluta. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.


## Confirmação alternativa por e-mail para conta administrativa única
Quando existir somente uma conta administrativa ativa, admitir fluxo excepcional de confirmação por código temporário enviado ao e-mail previamente verificado do proprietário. O código é de uso único, validade máxima de 10 minutos, vinculado à solicitação/ambiente/escopo/backup, armazenado apenas como hash e nunca registrado em logs. Não é senha e não substitui reautenticação nem MFA resistente a phishing. Manter janela de espera recomendada de 24 horas, alertas independentes, cancelamento, rate limit e bloqueio diante de risco ou falha. A exceção tem garantia inferior à aprovação por duas pessoas; e-mail sozinho nunca autoriza exclusão. Ver docs/17-bootstrap-inicial-e-reinicializacao-controlada.md.
