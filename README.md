# EAN API: Gestão de Produtos, Vendas e Clientes

API REST em **Laravel 12** para cadastro de produtos a partir do **código de barras (EAN/GTIN)**, com gestão de categorias, clientes e vendas com vários produtos, além de dashboard e relatórios.

Ao consultar um EAN, a API procura o produto primeiro no banco local. Se não encontrar, busca automaticamente em fontes externas e salva o resultado:

1. **[Cosmos (Bluesoft)](https://cosmos.bluesoft.com.br/)**: base brasileira de produtos de mercado (descrição, marca, NCM, pesos, imagem)
2. **[Open Food Facts](https://world.openfoodfacts.org/)**: alimentos
3. **[Google Books](https://developers.google.com/books)**: livros, para códigos ISBN iniciados em `978` ou `979`

---

## 🚀 Tecnologias utilizadas

### Back-end

| Tecnologia | Uso no projeto |
| --- | --- |
| [PHP](https://www.php.net/) `^8.2` | Linguagem |
| [Laravel](https://laravel.com/) `^12.0` | Framework: rotas, Eloquent ORM, validação, migrations, seeders |
| [Laravel Sanctum](https://laravel.com/docs/sanctum) `^4.0` | Autenticação por token (Bearer) |
| [MySQL](https://www.mysql.com/) `8.0` | Banco de dados |
| [Laravel Sail](https://laravel.com/docs/sail) + Docker Compose | Ambiente de desenvolvimento em containers (PHP 8.4 + MySQL) |
| [L5-Swagger](https://github.com/DarkaOnLine/L5-Swagger) / [swagger-php](https://github.com/zircote/swagger-php) | Documentação OpenAPI/Swagger gerada a partir de anotações |
| [Laravel Excel (maatwebsite/excel)](https://laravel-excel.com/) `^3.1` | Exportação de produtos em CSV |
| Laravel HTTP Client | Integração com as APIs Cosmos, Open Food Facts e Google Books |
| [PHPUnit](https://phpunit.de/) `^11.5`, [Faker](https://fakerphp.org/), [Pint](https://laravel.com/docs/pint) | Testes, dados de exemplo e padronização de código |

### Front-end (páginas de teste)

| Tecnologia | Uso no projeto |
| --- | --- |
| [Vite](https://vitejs.dev/) `^6` + `laravel-vite-plugin` | Build dos assets |
| [Tailwind CSS](https://tailwindcss.com/) `^4` | Estilos |
| [Axios](https://axios-http.com/) | Requisições HTTP nas views Blade de teste |

---

## 📁 Estrutura do projeto

```
ean-api/
├── app/
│   ├── Exports/ProdutosExport.php        # Exportação de produtos (Laravel Excel)
│   ├── Helpers/LogHelper.php             # Log de atividades em arquivo e no banco
│   ├── Http/
│   │   ├── Controllers/
│   │   │   ├── AuthController.php        # Registro e login (Sanctum)
│   │   │   ├── ProductController.php     # Busca por EAN, CRUD de produtos e upload de imagens
│   │   │   ├── ProductExportController.php
│   │   │   ├── CategoryController.php    # CRUD, estatísticas e ativação de categorias
│   │   │   ├── CategoryExportController.php
│   │   │   ├── DashboardController.php   # Métricas consolidadas do dashboard
│   │   │   ├── AnalyticsController.php   # Análise por categoria e de lucro
│   │   │   ├── ActivityLogController.php # Consulta de logs (admin)
│   │   │   └── Api/
│   │   │       ├── SalesController.php     # Vendas com vários itens, métricas e exportação
│   │   │       └── CustomersController.php # CRUD de clientes
│   │   ├── Middleware/CheckRole.php      # Controle de acesso por perfil (admin / operador)
│   │   └── Resources/                    # API Resources (formatação das respostas JSON)
│   └── Models/                           # User, Product, Category, Customer, Sale, SaleItem, ActivityLog
├── database/
│   ├── migrations/                       # Estrutura das tabelas
│   └── seeders/                          # Dados de exemplo (categorias, produtos, clientes, vendas)
├── routes/
│   ├── api.php                           # Rotas da API (prefixo /api)
│   └── web.php                           # Páginas de teste (login, exportação CSV, imagens)
├── resources/views/test/                 # Views Blade usadas para testes manuais
├── storage/api-docs/api-docs.json        # Especificação OpenAPI gerada
├── config/services.php                   # Chave da API Cosmos
└── docker-compose.yml                    # Serviços do Sail (app + MySQL)
```

---

## 🗄️ Modelo de dados

| Tabela | Principais campos |
| --- | --- |
| `users` | `name`, `email`, `password`, `role` (`admin` ou `operador`) |
| `products` | `ean` (único), `description`, `brand`, `ncm`, `unit`, `gross_weight`, `net_weight`, `image`, `source` (cosmos / openfoodfacts / googlebooks), `type`, `complete`, `price`, `cost`, `category_id` |
| `categories` | `name`, `slug`, `description`, `status` (`ativo` ou `inativo`), `image` |
| `customers` | `name`, `email`, `phone`, `address` |
| `sales` | `sale_number` (gerado automaticamente), `customer_id`, `subtotal`, `shipping`, `discount_total`, `tax_total`, `total`, `status` (`pago`, `pendente`, `cancelado`), `payment_method` (`mastercard`, `visa`, `pix`, `boleto`), `sale_date`, `notes` |
| `sale_items` | `sale_id`, `product_id`, `quantity`, `unit_price`, `total_price`, `discount`, `notes` |
| `activity_logs` | `user_id`, `action`, `description` |

Relacionamentos: uma **categoria** tem vários **produtos**, um **cliente** tem várias **vendas** e uma **venda** tem vários **itens**, cada um ligado a um produto.

---

## ⚙️ Instalação e execução (Laravel Sail)

### Pré-requisitos

- Docker e Docker Compose
- PHP 8.2+ e Composer (para a instalação inicial das dependências)
- Uma chave da [API Cosmos](https://cosmos.bluesoft.com.br/api) (opcional, mas necessária para a busca de produtos de mercado)

### Passo a passo

```bash
git clone https://github.com/VitorAraujo63/ean-api.git
cd ean-api

composer install
cp .env.example .env
```

Ajuste o `.env`:

```env
COSMOS_API_KEY=<sua-chave-cosmos>

DB_CONNECTION=mysql
DB_HOST=mysql
DB_PORT=3306
DB_DATABASE=laravel
DB_USERNAME=sail
DB_PASSWORD=password
```

Suba os containers e prepare a aplicação:

```bash
./vendor/bin/sail up -d
./vendor/bin/sail artisan key:generate
./vendor/bin/sail artisan migrate
./vendor/bin/sail artisan storage:link
```

A API fica disponível em `http://localhost/api`.

> Dica: crie o alias `alias sail='./vendor/bin/sail'` para usar apenas `sail artisan ...`.

### Dados de exemplo (seeders)

```bash
# Limpa os dados existentes
sail artisan db:seed --class=CleanDatabaseSeeder

# Popula categorias, produtos, clientes e vendas com itens
sail artisan db:seed --class=CompleteSeeder
```

### Documentação Swagger

```bash
sail artisan l5-swagger:generate
```

A interface fica disponível em `http://localhost/api/documentation`.

---

## 🔐 Autenticação e perfis

A autenticação usa **Laravel Sanctum**. Faça login em `POST /api/login` e envie o token recebido nas requisições:

```
Authorization: Bearer <token>
```

Os usuários têm o perfil `admin` ou `operador` (o padrão). As rotas restritas usam o middleware `role:admin`.

---

## 📌 Endpoints

Todas as rotas abaixo usam o prefixo `/api`.

### Autenticação

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/register` | Registra um usuário (`name`, `email`, `password`, `role`) |
| `POST` | `/login` | Faz login e retorna o token Sanctum e os dados do usuário |
| `GET` | `/debug-user` | Retorna o usuário autenticado *(auth)* |

### Produtos

| Método | Rota | Descrição |
| --- | --- | --- |
| `POST` | `/produto` | Busca um produto pelo EAN (`{ "ean": "7891000100103" }`). Consulta o banco e, se não encontrar, Cosmos, Open Food Facts e Google Books, salvando o resultado |
| `GET` | `/produtos` | Lista os produtos |
| `GET` | `/produtos/{id}` | Detalha um produto |
| `POST` | `/produtos` | Cadastra um produto manualmente |
| `PUT` | `/produtos/{id}` | Atualiza um produto |
| `DELETE` | `/produtos/{id}` | Exclui um produto |
| `GET` | `/produtos/export/csv` | Exporta os produtos em CSV |

### Categorias

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/categorias` | Lista as categorias com busca (`search`), filtro (`status`), ordenação e paginação |
| `GET` | `/categorias/{id}` | Detalha uma categoria |
| `POST` | `/categorias` | Cria uma categoria |
| `PUT` | `/categorias/{id}` | Atualiza uma categoria |
| `PATCH` | `/categorias/{id}/toggle-status` | Alterna entre ativo e inativo |
| `DELETE` | `/categorias/{id}` | Exclui uma categoria *(admin)* |
| `GET` | `/categorias/export/csv` | Exporta as categorias |

### Clientes

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/customers` | Lista os clientes com busca |
| `POST` | `/customers` | Cria um cliente |
| `GET` | `/customers/{customer}` | Detalha um cliente |
| `PUT` | `/customers/{customer}` | Atualiza um cliente |
| `DELETE` | `/customers/{customer}` | Exclui um cliente |

### Vendas

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/sales` | Lista as vendas com paginação e filtros (`search`, `status`, `date_from`, `date_to`, `sort_by`, `sort_order`, `per_page`) |
| `POST` | `/sales` | Cria uma venda com vários itens |
| `GET` | `/sales/{sale}` | Detalha uma venda com cliente e itens |
| `PUT` | `/sales/{sale}` | Atualiza uma venda e, opcionalmente, os itens |
| `DELETE` | `/sales/{sale}` | Exclui uma venda |
| `GET` | `/sales/metrics` | Métricas: receita, total de vendas e clientes, com variação em relação ao período anterior |
| `GET` | `/sales/export` | Exporta os dados das vendas |

Exemplo de criação de venda:

```json
POST /api/sales
{
  "customer_id": 1,
  "status": "pago",
  "payment_method": "pix",
  "sale_date": "2025-06-10",
  "shipping": 15.00,
  "items": [
    { "product_id": 3, "quantity": 2 },
    { "product_id": 7, "quantity": 1, "unit_price": 49.90, "discount": 5.00 }
  ]
}
```

Quando o `unit_price` não é informado, a API usa o preço cadastrado no produto. O número da venda (`sale_number`) e os totais (subtotal, descontos e total) são calculados automaticamente, dentro de uma transação.

### Dashboard e análises

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/dashboard?period=month` | Visão geral, desempenho por categoria, vendas, lucro, dados de gráficos, atividades recentes, produtos mais vendidos e informações sobre clientes |
| `GET` | `/dashboard/quick-stats` | Indicadores rápidos |
| `GET` | `/analytics/category/{categoryId}` | Análise de vendas de uma categoria |
| `GET` | `/analytics/profit` | Análise de lucro (preço × custo) por período e categoria |

### Logs (admin)

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/logs` | Conteúdo do arquivo `storage/logs/activity.log` |
| `GET` | `/logs/db` | Logs de atividade gravados no banco |

---

## 🧪 Páginas de teste (web)

| Rota | Descrição |
| --- | --- |
| `/login` | Tela de login de teste |
| `/teste-export-csv` | Teste da exportação CSV |
| `/images` | Upload e listagem de imagens (`storage/app/public/images`) |

---

## ✅ Testes

```bash
sail artisan test
```
