- **Router - Express** corresponde ao arquivo `src/modules/products/product.routes.ts`. É ele quem define o endpoint `/products` e o direciona para o controller.

- **Product Controller** corresponde ao arquivo `src/modules/products/product.controller.ts`. Ele recebe a requisição vinda do router.

- **Product Service** corresponde ao arquivo `src/modules/products/product.service.ts`. É chamado pelo controller para aplicar a lógica de negócio.

- **Product Repository / Model** corresponde aos arquivos `src/modules/products/product.repository.ts` (que executa as queries) e `src/modules/products/product.model.ts` (que define a estrutura da entidade).

- **PostgreSQL** é o banco de dados com o qual o `product.repository.ts` se comunica, cujas configurações de conexão estão em `src/config/database.config.ts`.
