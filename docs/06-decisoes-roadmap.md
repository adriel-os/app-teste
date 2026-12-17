# 06 — Decisões, pendências e roadmap

## Decisões alinhadas
- Repositório permanece app-teste; não renomear.
- GitHub: adriel-os/app-teste.
- Projeto Vercel app-teste foi criado/vinculado; primeiro deploy falhou porque o repositório estava vazio.
- Stack: Next.js, TypeScript, shadcn/ui, Tailwind CSS, Supabase/PostgreSQL e Vercel.
- Monólito modular com princípios DDD e Clean Architecture.
- Repository e Adapter para independência de persistência e integrações.
- Segurança e privacidade desde o início.
- Loja pública, área do cliente e painel administrativo.
- Home personalizável pelo painel.
- Painel administrativo modular por áreas funcionais, com módulos separados para clientes, fornecedores, configurações da plataforma e configurações da loja virtual.
- Configurações da loja virtual incluem home, seções, banners, campanhas e aparência.
- UX administrativa moderna e intuitiva, baseada em shadcn/ui com customizações pontuais.
- Componentes e padrões reutilizáveis para reduzir duplicação e manter consistência, sem abstrações artificiais.
- Cliente pode comprar peças avulsas e agendar assistência.
- Pagamento online Pix/cartão é requisito.
- Agendamento configurável por serviço: automático, manual ou híbrido.
- Escopo: peças, acessórios e assistência para patinetes, bicicletas elétricas e scooters; sem venda de veículos novos, aluguel, bicicletas convencionais ou abertura de células de bateria.

## Pendências
- Gateway de pagamento.
- Frete/entrega e retirada.
- Cancelamento, troca, devolução e reembolso.
- Provedor de notificações.
- Perfis e permissões administrativas.
- Mapa de navegação, arquitetura de informação e permissões por módulo/ação do painel.
- Direção visual, tokens e padrões do design system.
- Regras de cadastro de clientes e veículos.
- Política de privacidade, termos e retenção.
- Identidade visual e conteúdo inicial.
- Serviços, preços, duração e capacidade.
- Orçamento e aprovação de reparos.
- Compra como visitante ou conta obrigatória.
- Domínio próprio e estratégia de publicação.

## Roadmap
### Fase 0 — Fundação e preservação
Confirmar Supabase saudável; inspecionar CRM; definir isolamento; revisar Vercel/repositório; criar aplicação; configurar ambientes, lint, typecheck e testes.

### Fase 1 — Identidade e administração
Autenticação, autorização, perfis, shell do painel, navegação modular, design system reutilizável, permissões por módulo/ação e auditoria.

### Fase 2 — Catálogo e estoque
Produtos, categorias, especificações, compatibilidade, fornecedores, cotações e movimentações.

### Fase 3 — Loja pública
Home configurável, busca, categorias, produtos/serviços, conta e veículos.

### Fase 4 — Pedidos e pagamentos
Carrinho, checkout, gateway, webhooks, conciliação e estoque consistente.

### Fase 5 — Agenda e oficina
Serviços, disponibilidade, regras automáticas/manuais/híbridas, ordens de serviço e diagnóstico.

### Fase 6 — Lançamento
Testes de segurança e ponta a ponta, backup/restauração, monitoramento, proteção de borda, revisão LGPD e deploy após homologação.

## Cautelas
- Não alterar CRM sem inspeção e aprovação.
- Não versionar segredos.
- Não presumir compatibilidade técnica.
- Não publicar painel sem autenticação e autorização.
- Não marcar pagamento como aprovado pelo retorno do navegador.
- Não prometer proteção DDoS absoluta.
- Estimativas de estoque e custos são preliminares, não cotações confirmadas.

## Instruções para continuidade por outro agente
1. Ler README e todos os documentos em docs/.
2. Verificar estado real de GitHub, Vercel e Supabase.
3. Preservar o nome app-teste.
4. Não executar DDL antes de inspecionar CRM e propor isolamento.
5. Separar decisões confirmadas de hipóteses e pendências.
6. Fazer alterações pequenas, testáveis e documentadas.
