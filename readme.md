# API de E-commerce - Desafio Final Arquiteto(a) de Software

Este repositório contém a solução para o Desafio Final do Bootcamp **Arquiteto(a) de Software**. O projeto consiste no design, documentação e implementação de uma API REST para uma grande empresa de vendas online.

Como "uma grande empresa de vendas" é meio amplo, eu considerei que o sistema precisa ser arquitetado para um cenário com aproximadamente 7 milhões de clientes, 15 mil produtos e 5 mil pedidos diários.

## 2\. Decisões Arquiteturais de Infra e Backend

A arquitetura foi pensada para ser resiliente, escalável e de fácil manutenção, respeitando a simplicidade que precisa ter uma V1. Decidi seguir uma abordagem Cloud First.

  * **Padrão Arquitetural**: A aplicação segue o padrão **MVC**, com uma camada de serviços e repositórios para uma clara separação de responsabilidades. A estrutura de pastas é modular e orientada a funcionalidades para facilitar a escalabilidade e respeitar a separation of concerns.
  * **Abordagem Monolith First**: A V1 do sistema será um monólito. Pois é melhor começar simples e inserir complexidade somente quando realmente precisar. Pensando em próximos passos, eu provavelmente iria para um microsserviço de pedidos criando uma espécie de OMS (Order Management System) permitindo assim realizar pedidos por outras plataformas e não apenas pelo ecommerce.
  * **Alta Disponibilidade e Escalabilidade**: Alta disponibilidade é uma palavra-chaave para um ecommerce de grande porte, pois qualquer minuto fora do ar pode representar milhões em prejuízo. O sistema deve ser projetado para escalar horizontalmente sob demanda, utilizando um Load Balancer para distribuir o tráfego. Uma estratégia de recuperação de desastres com redundância em múltiplas regiões geográficas é importante garantir essa alta disponibilidade, especialmente durante picos de vendas como Black Friday, dia das mães, natal, etc.
  * **Sistema de Busca Avançada**: Uma das funcionalidades mais importantes de um e-commerce é com certeza a busca, e para entregar resultados de busca rápidos, será implementado o Elasticsearch. Isso desacopla a funcionalidade de busca do banco de dados relacional, melhorando a performance geral e permitindo funcionalidades complexas como autocompletar e filtros avançados.
  * **Processamento Assíncrono**: Não no primeiro momento, mas com alta prioridade eu implementaria filas de mensagens para processar tarefas que não necessitam de resposta síncronas, como o processamento de pedidos e o envio de e-mails, evitando gargalos na aplicação principal.
  * **Segurança**: Dados sensíveis de pagamento devem ser gerenciados por um serviço terceiro especializado como o Stripe, minimizando os riscos de segurança. Pensando em segurança e performance também usaremos o Cloudflare como gestor de tráfego, oferecendo proteção contra ataques DDoS e um Web Application Firewall (WAF)..
  * **Deploy (CI/CD)**: Será estabelecido um pipeline de CI/CD automatizado para garantir a qualidade e a agilidade nas entregas. A esteira incluirá testes automatizados, análise de segurança e deploy em múltiplos ambientes, permitindo entregas frequentes e seguras.
  * **Observabilidade**: Para garantir a saúde operacional e a rápida identificação de problemas, a aplicação será equipada com um sistema robusto de monitoramento. Utilizaremos o Datadog para uma visão macro de métricas e logs de infraestrutura e o Sentry para o rastreamento detalhado de erros em tempo real.

### Decisões Arquiteturais de Frontend

  * **Estratégia de Frontend e Performance**: Para garantir máxima performance, uma experiência de usuário fluida e otimização para mecanismos de busca (SEO) — fator vital para um e-commerce — a aplicação web será construída com Next.js, utilizando Server-Side Rendering (SSR).
  * **Gestão de Mídia Otimizada**: Imagens e vídeos dos produtos serão armazenados em um serviço de object storage escalável (como AWS S3). Para a entrega, as mídias passarão por um serviço de otimização em tempo real (como o Cloudinary), garantindo que cada dispositivo receba o arquivo no formato e tamanho ideais, maximizando a velocidade de carregamento das páginas.
  * **Mobile-First**: Hoje em dia qualquer loja virtual precisa ser mobile-first para conseguir o melhor desempenho possível para aparelhos móveis que são massivamente usado pela população.
  * **100% Responsivo**: Precisa se adaptar para todas as telas, hoje os usuários são multi-plataforma e multi-telas. Eles acessam do celular, tablet, notebook e até mesmo da televisão.

## 3\. Tecnologia Utilizada

A escolha da stack tecnológica foi baseada no conhecimento do time, tempo de desenvolvimento e necessidade do negócio.

| Categoria                  | Tecnologia                         | Justificativa                                                                                               |
| :------------------------- | :--------------------------------- | :---------------------------------------------------------------------------------------------------------- |
| **Backend**                | **Node.js + Express + Typescript** | Ecossistema de alta performance e rápido desenvolvimento.                                                   |
| **Frontend**               | **Next.js + Typescript**           | Otimização para SEO e performance através de Server-Side Rendering (SSR) e permite PWA.                     |
| **Banco de Dados**         | **PostgreSQL**                     | Banco de dados relacional robusto e confiável para garantir a integridade dos dados.                        |
| **Busca**                  | **Elasticsearch & Kibana**         | Para indexação e otimização de buscas, entregando resultados rápidos e relevantes aos usuários.             |
| **Armazenamento de Mídia** | **AWS S3 (ou similar)**            | Armazenamento escalável e durável para imagens e vídeos de produtos.                                        |
| **Otimização de Mídia**    | **Cloudinary (ou similar)**        | Para entregar imagens otimizadas em diferentes resoluções sem impactar a performance.                       |
| **Monitoramento**          | **Datadog & Sentry**               | Visão macro da saúde do sistema (Datadog) e rastreamento detalhado de erros (Sentry).                       |
| **Cache**                  | **a definir**                      | Considerado para uma implementação futura para cachear os produtos mais acessados e melhorar a performance. |

## 4\. Documentação da Arquitetura (C4 Model)

A documentação detalhada da arquitetura do software, incluindo diagramas de Contexto, Contêiner, Componentes e Código pode ser encontrada na pasta `/C4 Model`.

## 5\. API Endpoints (Domínio: Produtos)

A API expõe os seguintes endpoints para o gerenciamento de produtos:

| Método | Endpoint        | Descrição                                                  |
| :----- | :-------------- | :--------------------------------------------------------- |
| `POST` | `/products`     | Cria um novo produto.                                      |
| `PUT`  | `/products/:id` | Atualiza um produto existente pelo seu ID.                 |
| `GET`  | `/products/:id` | Retorna um produto específico pelo seu ID.                 |
| `GET`  | `/products`     | Lista todos os produtos com suporte a filtros e paginação. |

#### Exemplo de Resposta para `GET /products`

A listagem de produtos segue um padrão de paginação para otimizar a entrega de dados, retornando os itens e metadados sobre a consulta.

```json
{
  "items": [
    {
      "id": "prod_123",
      "name": "Smartphone XPTO",
      "price": 3999.99,
      "description": "..."
    }
  ],
  "metadata": {
    "currentPage": 1,
    "totalPages": 2,
    "pageSize": 3,
    "totalCount": 6,
    "hasPrevious": false,
    "hasNext": true
  }
}
```
