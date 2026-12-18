# 12 — Cadastro de clientes, login social e validação cadastral

## Experiência de cadastro
No MVP, a loja permitirá somente cadastro manual diretamente na plataforma. O cadastro direto, o cliente informa o e-mail e recebe um código de uso único para confirmar a posse do endereço. Depois completa dados básicos, contatos, CPF, endereço residencial e um ou mais endereços de entrega. Poderá manter endereço padrão e escolher outro por pedido.

O código de e-mail deve expirar, ser invalidado após uso, ter limite de tentativas e reenvios, ser armazenado protegido e nunca aparecer em logs. As mensagens não devem revelar se um e-mail já possui conta.

## Login social e adapters
Criar portas desacopladas SocialIdentityProvider/ExternalIdentityProvider e adapters GoogleIdentityAdapter e FacebookIdentityAdapter. A conta interna é a identidade canônica. Vincular identidade externa por provedor/issuer e subject estável, não apenas pelo e-mail. Validar OAuth/OIDC, incluindo state, nonce, issuer, audience, assinatura e expiração, usando Authorization Code com PKCE quando aplicável e escopos mínimos.

Login social não substitui coleta de CPF, dados fiscais ou endereço. Não presumir que Google ou Facebook forneçam esses dados.

## CPF e nome completo
O campo de nome completo será obrigatório, não poderá ficar vazio e deverá conter pelo menos duas palavras. A plataforma aplicará uma blacklist administrável de nomes proibidos. A comparação normalizará maiúsculas/minúsculas, acentos e espaços excedentes; inicialmente será feita sobre o nome completo, evitando bloquear nomes legítimos por coincidência de uma palavra isolada. A equipe autorizada poderá incluir, editar, ativar e desativar entradas, com motivo interno e histórico de alterações.

O CPF terá validação local de formato e dígitos verificadores. Não haverá consulta oficial de titularidade nem confirmação externa de que o nome informado corresponde ao registro civil. A blacklist é uma regra de moderação cadastral: não comprova identidade nem garante que o nome seja o nome civil oficial. Essa limitação deverá ser considerada na operação fiscal e validada com o contador.

## Endereços e contatos
Manter endereço residencial e um ou mais endereços de entrega como registros associados ao cliente, com destinatário, CEP, logradouro, número, complemento, bairro, cidade e UF. Permitir descrição, endereço padrão e edição. O pedido guarda snapshot do endereço e destinatário utilizados no checkout, mesmo se o perfil for alterado depois.

## Segurança e privacidade
CPF, nome, e-mail, telefone e endereço são dados pessoais. Aplicar proteção em trânsito e repouso, avaliar criptografia de campo para CPF, mascaramento em telas e logs, acesso restrito e auditoria. Nunca incluir CPF, códigos ou tokens em URLs, analytics ou logs. Aplicar rate limiting, proteção contra enumeração e força bruta, retenção definida, transparência, base legal e direitos do titular conforme LGPD.

## Entidades conceituais
CustomerAccount, CustomerProfile, CustomerContact, CustomerAddress, ExternalIdentity, EmailVerificationChallenge, CustomerTaxIdentity e IdentityVerificationAttempt. São conceitos de domínio, não autorização para criar tabelas. Antes de qualquer DDL, inspecionar o Supabase/CRM, preservar dados, propor isolamento e obter aprovação.

## Critérios de aceite
- Cadastro manual permite registrar e validar os dados exigidos.
- Google e Facebook permanecem desabilitados e não são apresentados no MVP.
- Cliente gerencia endereço residencial e endereços de entrega.
- Nome completo é obrigatório e tem pelo menos duas palavras; nomes presentes na blacklist ativa são rejeitados.
- CPF é validado localmente por formato e dígitos, sem consulta externa de titularidade.
- Checkout e integração fiscal usam dados validados e snapshots necessários.
- CPF, tokens e códigos são protegidos e excluídos de logs/analytics.

## Entidades conceituais adicionais
- ProhibitedCustomerName: entrada de blacklist, forma normalizada, estado, motivo interno e auditoria.

## Critérios de aceite revisados
- Campo nome completo obrigatório, não vazio e com pelo menos duas palavras.
- Entradas que correspondam à blacklist ativa são rejeitadas.
- Normalização evita contornar a lista apenas mudando caixa, acentos ou espaços.
- Equipe autorizada administra a blacklist com histórico.
- CPF é validado localmente por formato/dígitos, sem consulta externa de titularidade.
- Interface e processos não afirmam que o nome foi oficialmente confirmado.
## Escopo do MVP e integrações futuras
No MVP, o único método de cadastro/autenticação adicional previsto para clientes será o cadastro manual diretamente na plataforma, com formulário próprio e validações cadastrais descritas neste documento. Login/cadastro social por Google e Facebook fica fora do MVP e não deverá ser disponibilizado ao cliente nesta primeira entrega.

A arquitetura, porém, deverá permitir habilitar essas integrações posteriormente como plugins/adapters independentes. Na configuração geral do módulo de clientes haverá uma seção de integrações de cadastro/autenticação, com controles individuais:
- Google: desabilitado por padrão.
- Facebook: desabilitado por padrão.

A ativação será uma decisão explícita de administrador autorizado. Enquanto desabilitado, o provedor não poderá iniciar fluxo OAuth, aparecer como opção de cadastro/login na loja nem receber chamadas. Ao habilitar futuramente, exigir configuração e validação das credenciais/URLs de callback no servidor, teste de conexão e confirmação da ativação. Desabilitar deve retirar imediatamente a opção da interface e impedir novos fluxos; tratar sessões já autenticadas conforme política de sessão definida.

Os adapters poderão ser preparados na arquitetura, mas não será necessário concluir nem publicar os fluxos sociais no MVP. Não manter integrações sociais ativas por padrão.
