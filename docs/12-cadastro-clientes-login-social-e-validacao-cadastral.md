# 12 — Cadastro de clientes, login social e validação cadastral

## Experiência de cadastro
A loja permitirá cadastro direto e acesso rápido por Google e Facebook. No cadastro direto, o cliente informa o e-mail e recebe um código de uso único para confirmar a posse do endereço. Depois completa dados básicos, contatos, CPF, endereço residencial e um ou mais endereços de entrega. Poderá manter endereço padrão e escolher outro por pedido.

O código de e-mail deve expirar, ser invalidado após uso, ter limite de tentativas e reenvios, ser armazenado protegido e nunca aparecer em logs. As mensagens não devem revelar se um e-mail já possui conta.

## Login social e adapters
Criar portas desacopladas SocialIdentityProvider/ExternalIdentityProvider e adapters GoogleIdentityAdapter e FacebookIdentityAdapter. A conta interna é a identidade canônica. Vincular identidade externa por provedor/issuer e subject estável, não apenas pelo e-mail. Validar OAuth/OIDC, incluindo state, nonce, issuer, audience, assinatura e expiração, usando Authorization Code com PKCE quando aplicável e escopos mínimos.

Login social não substitui coleta de CPF, dados fiscais ou endereço. Não presumir que Google ou Facebook forneçam esses dados.

## CPF e nome civil
Distinguir:
1. Validação sintática: formato e dígitos verificadores. Não comprova existência, titularidade ou nome.
2. Validação de identidade: confirmação de CPF e nome civil por fonte/provedor autorizado e adequado à finalidade.

Criar porta CpfIdentityVerificationProvider e integrar somente fontes cujo acesso e uso estejam autorizados. Não consultar bases restritas nem fazer scraping. Se a validação oficial não estiver disponível, manter estado não verificado; não apresentar o nome digitado como nome civil oficialmente confirmado.

Após confirmação confiável, preservar o nome civil verificado para uso fiscal. Correções passam por nova validação e auditoria. A necessidade de CPF em cada documento/operação fiscal deve ser validada com contador e provedor fiscal; dígitos válidos, isoladamente, não autorizam tratar o cadastro como identidade fiscal confirmada.

## Endereços e contatos
Manter endereço residencial e um ou mais endereços de entrega como registros associados ao cliente, com destinatário, CEP, logradouro, número, complemento, bairro, cidade e UF. Permitir descrição, endereço padrão e edição. O pedido guarda snapshot do endereço e destinatário utilizados no checkout, mesmo se o perfil for alterado depois.

## Segurança e privacidade
CPF, nome, e-mail, telefone e endereço são dados pessoais. Aplicar proteção em trânsito e repouso, avaliar criptografia de campo para CPF, mascaramento em telas e logs, acesso restrito e auditoria. Nunca incluir CPF, códigos ou tokens em URLs, analytics ou logs. Aplicar rate limiting, proteção contra enumeração e força bruta, retenção definida, transparência, base legal e direitos do titular conforme LGPD.

## Entidades conceituais
CustomerAccount, CustomerProfile, CustomerContact, CustomerAddress, ExternalIdentity, EmailVerificationChallenge, CustomerTaxIdentity e IdentityVerificationAttempt. São conceitos de domínio, não autorização para criar tabelas. Antes de qualquer DDL, inspecionar o Supabase/CRM, preservar dados, propor isolamento e obter aprovação.

## Critérios de aceite
- Cadastro direto confirma e-mail por código de uso único.
- Google e Facebook usam adapters e vinculam identidades externas com segurança.
- Cliente gerencia endereço residencial e endereços de entrega.
- CPF tem validação de dígitos separada da validação de titularidade/nome.
- Nome digitado não é tratado como nome fiscal oficialmente confirmado sem fonte confiável.
- Checkout e integração fiscal usam dados validados e snapshots necessários.
- CPF, tokens e códigos são protegidos e excluídos de logs/analytics.
