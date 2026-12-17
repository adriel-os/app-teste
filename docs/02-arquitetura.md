# 02 — Arquitetura e organização técnica

## Stack
- Next.js com React e TypeScript para aplicação web e camada de servidor.
- shadcn/ui para componentes, com Tailwind CSS.
- Supabase com PostgreSQL e Supabase Auth.
- Vercel para hospedagem e deploy.
- GitHub para versionamento.

shadcn/ui é uma coleção de componentes incorporados e customizados no projeto; não substitui Next.js nem é framework de backend.

## Estilo arquitetural
Começar como monólito modular, organizado por domínios. Não iniciar com microserviços. Aplicar DDD, Clean Architecture/arquitetura hexagonal quando útil, SOLID, inversão de dependência, Repository e Adapter/Ports.

A arquitetura deve ser pragmática: evitar abstrações sem necessidade, mas impedir dependências irreversíveis entre domínio, banco e interface.

## Direção das dependências
O domínio não importa Next.js, Supabase SDK, SDK de gateway ou bibliotecas visuais. A apresentação recebe a interação; a aplicação executa casos de uso; o domínio valida regras; portas/interfaces definem persistência e integrações; adaptadores implementam essas portas.

## Estrutura sugerida
src/
  app/                         rotas e composição Next.js
  modules/
    catalog/
      domain/
      application/
      infrastructure/
      presentation/
    inventory/
    customers/
    vehicles/
    suppliers/
    services/
    scheduling/
    work-orders/
    orders/
    payments/
    content/
    identity/
  shared/
    domain/
    application/
    infrastructure/
  config/
  components/ui/

A estrutura concreta será ajustada ao App Router. Não colocar regras de negócio em componentes React ou handlers de rota.

## Repository
Exemplo conceitual:

    export interface ProductRepository {
      findById(id: string): Promise<Product | null>;
      findAll(filter?: ProductFilter): Promise<Product[]>;
      save(product: Product): Promise<void>;
    }

Um adaptador SupabaseProductRepository implementa a interface. Casos de uso dependem da interface, não da implementação Supabase. Trocar o banco exige outro adaptador e tratar migração, consultas, transações e diferenças de persistência; não é automático nem sem custo.

O mesmo princípio vale para pagamentos, notificações, frete, mídia e outras APIs.

## Módulos
Catálogo e especificações; clientes e identidade; veículos; estoque; fornecedores e cotações; serviços e agendamento; ordens de serviço e diagnóstico; pedidos e checkout; pagamentos e reembolsos; conteúdo da home; auditoria e notificações.

## Qualidade
Testes unitários de domínio, testes de aplicação, integração de repositórios/adaptadores e testes ponta a ponta. Lint, typecheck e testes em CI. Fixar versões e versionar lockfile.

## Regras
- Não acoplar domínio ao formato das tabelas.
- Não acessar Supabase diretamente em componentes de apresentação.
- Validar entradas no servidor.
- Usar operações atômicas quando pedido, pagamento e estoque precisarem permanecer consistentes.
- Projetar idempotência para webhooks e operações repetíveis.
- Não criar microserviços sem motivação comprovada.
