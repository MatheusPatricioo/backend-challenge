# Solution

Solução do desafio back-end em PHP: API de produtos e categorias (empresa XPTO Ltda.) com as correções e as novas funcionalidades pedidas pelo cliente, em arquitetura Controller → Service → Repository, com testes, linter, análise estática e Docker.

## O que foi construído

- Correção da categoria errada na listagem de produtos e de produtos com categoria `null` ou incompleta na busca individual; o campo `category` foi substituído por `categories` (lista).
- Filtros e ordenação em `GET /products`: `active`, `category_id` e `sort` (`created_at` ou `-created_at`).
- Relatório com a coluna de logs no formato `(Nome do usuário, Tipo de alteração, Data)`.
- Traduções de categorias (`POST /categories/{id}`, com `lang` na busca e fallback para inglês).
- Estoque de produtos (`stock`, padrão `0`, filtro `min_stock`).
- Comentários em produtos: criar, responder, remover (soft delete), curtir e listar em hierarquia.
- Refatoração para Controller → Service → Repository, com prepared statements em todas as queries e tratamento centralizado de erros (`ExceptionMiddleware`).
- Correção dos testes unitários (`composer test`) e novos testes de feature.

## Stack

- PHP 8.0+, Slim, SQLite (Phinx para migrations)
- PHPUnit 9.6, PHP_CodeSniffer (PSR-12), PHPStan (nível 5)
- Docker e Docker Compose, Postman (`docs/postman-api.json`)

## Como rodar

```bash
docker compose up -d --build   # sobe a aplicação em localhost:8000
docker compose exec app composer migrate   # executa as migrations
```

Sem Docker: `composer install` e servir a pasta `public` (por exemplo, `php -S localhost:8000 -t public`).

## Testes

```bash
docker compose exec app composer test       # todos os testes (unitários e de feature)
docker compose exec app composer lint       # linter (PSR-12)
docker compose exec app composer analyse    # análise estática (PHPStan)
docker compose exec app bash check_deploy.sh # pipeline completa de validação
```

---



# DESAFIO BACKEND

## Sobre o teste

O objetivo do teste é avaliar suas habilidades como programador **back-end**, por isso montamos esse desafio que consiste em desenvolver uma API REST para o cliente **XPTO Ltda.**, que fabrica produtos eletrônicos.

## Seu trabalho é atender às demandas solicitadas pelo cliente.

**Instruções e recursos utilizados para o desenvolvimento:**

## Requisitos do Projeto

O desenvolvimento deve ser realizado em PHP >= 8.0 ou Node.js (NestJS, Express), usando banco de dados à escolha do candidato. Para facilitar o processo, pode-se utilizar qualquer tecnologia adicional de suporte, conforme necessário.

> [!CAUTION]
> A entrega deve ser realizada em um repositório **_PRIVADO_** do **GitHub**;
> Não é permitido commitar o arquivo .env;
> Os dados de acesso ao repositório privado devem ser enviados por e-mail para [matheus.patricio@luby.com.br](mailto:matheus.patricio@luby.com.br), [renan.ferreira@luby.com.br](mailto:renan.ferreira@luby.com.br) e [nicolas.cruz@luby.com.br](mailto:nicolas.cruz@luby.com.br).
> Ao concluir, responda ao e-mail de envio do teste informando a conclusão da entrega e que o repositório já está disponível para análise.

> [!IMPORTANT]
> Não é permitido realizar commits no repositório após o envio do e-mail de conclusão, visto que todas as alterações devem ser feitas antes da finalização;
> A entrega deve ser realizada em até 5 dias úteis após o recebimento do teste;
> Responder e-mail dentro do prazo é essencial para garantir a análise da sua entrega. O e-mail deve ser enviado como resposta ao e-mail original, mantendo o mesmo assunto;
> Candidatos que não cumprirem os prazos serão automaticamente desclassificados.
> O repositório privado no GitHub deve ser nomeado **backend-challenge** e conter a descrição **Desafio Back-end**.

## Descrição do Cliente

**XPTO Ltda.** é uma empresa que fabrica produtos eletrônicos. Atualmente, a empresa mantém seus produtos cadastrados em planilhas, mas precisa de uma API REST para gerenciar os produtos de forma mais organizada e eficiente. Além disso, a empresa deseja a correção de algumas funcionalidades e implementação de novas funcionalidades.

A empresa já possuía um sistema web com uma interface simples, que possuía algumas funcionalidades, mas enfrentou problemas no desenvolvimento da API, especialmente no que diz respeito à integração com a aplicação web.

Um desenvolvedor já havia criado uma API simples, porém, ele não completou o trabalho e, por isso, a API está incompleta e com erros.

## Funcionalidades existentes

- **Listagem de Produtos**: Exibir todos os produtos com suas categorias e descrições.
- **Busca de Produto**: Exibir detalhes de um produto específico.
- **Relatório de Produtos**: Gerar um relatório com a lista de produtos e o **_total_** de produtos cadastrados.

## Demandas do cliente

**IMPORTANTE**: Todas as mudanças solicitadas pelo cliente devem ser desenvolvidas em uma branch separada, com a **base** da branch sendo a branch **main** e o nome da branch sendo **solution**.

- **Correção na categoria do produto**: O cliente relatou que a categoria de alguns produtos está incorreta na listagem.
- **Correção na busca de produtos**: O cliente informou que ao buscar um produto específico, às vezes a categoria do produto está incorreta ou incompleta.
- **Refatoração do código**: O cliente gostaria que o código fosse refatorado para melhorar sua manutenibilidade. Além disso, é importante que o código siga os princípios de **orientação a objetos** e as melhores práticas.
- **Filtro de produtos**: Permitir filtrar os produtos na listagem com base nos seguintes critérios:
  - Produtos ativos.
  - Categoria do produto.
- **Ordenação de Produtos**: Permitir a ordenação dos produtos na listagem com base na data de criação, tanto de forma ascendente quanto descendente.
- **Traduções de categorias**: O cliente necessita que as categorias possam ter traduções em diferentes idiomas, como português, inglês e espanhol. É necessário poder cadastrar e consultar as categorias nos idiomas disponíveis.
- **Estoque de produtos**: Adicionar um campo de **estoque** aos produtos, permitindo controlar a quantidade disponível. O valor padrão do estoque deve ser **0**, e deve ser possível filtrar os produtos por estoque mínimo.
- **Comentários em produtos**: Adicionar a funcionalidade de comentários aos produtos. Os usuários poderão adicionar comentários, responder a comentários existentes, remover comentários (utilizando o padrão de exclusão lógica — soft delete), curtir comentários e visualizar os comentários em formato de hierarquia.
- **Relatório de produtos**: O cliente pediu para adicionar uma coluna de **logs** no relatório, que deve incluir informações sobre as alterações realizadas nos produtos, como:
  - Nome do usuário
  - Tipo de alteração
  - Data da alteração
- **Testes unitários**: O cliente percebeu que os testes unitários criados pelo desenvolvedor anterior estão quebrados e precisam ser corrigidos. Além disso, é necessário criar novos testes para as funcionalidades desenvolvidas, incluindo os testes de feature para as rotas.
- **Qualidade do código**: O cliente deseja que o projeto possua linter e análise estática de código, visando garantir a qualidade e a padronização do código.

## Considerações

- É fundamental que **todos os erros** encontrados na API sejam corrigidos.
- Ao implementar novas funcionalidades, considere os padrões de design e a arquitetura do projeto. O padrão atual pode ser alterado ou aprimorado se necessário para atender melhor às demandas do cliente.
- O candidato pode utilizar **IA** para ajudar no desenvolvimento, mas deve estar preparado para explicar o que foi feito e as decisões tomadas.
- É permitido e encorajado a utilização de **Docker** para a execução da aplicação e do banco de dados.
- Recomenda-se a utilização de **boas práticas** de desenvolvimento, como:
  - Utilizar **_prepared statements_** para todas as queries;
  - Implementar **_tratamento de exceções_**;
  - Criar **_commits pequenos_** e bem descritos;
  - Não subir arquivos desnecessários.
- A **entrega** deve ser feita na branch **solution** em até 5 dias úteis, contando a partir do recebimento do teste.

### Sobre a entrega

> [!CAUTION]
> A entrega deve ser realizada em um repositório **_PRIVADO_** do **GitHub**;
> Não é permitido commitar o arquivo .env;
> Os dados de acesso ao repositório privado devem ser enviados por e-mail para [matheus.patricio@luby.com.br](mailto:matheus.patricio@luby.com.br), [renan.ferreira@luby.com.br](mailto:renan.ferreira@luby.com.br) e [nicolas.cruz@luby.com.br](mailto:nicolas.cruz@luby.com.br).
> Ao concluir, responda ao e-mail de envio do teste informando a conclusão da entrega e que o repositório já está disponível para análise.

> [!IMPORTANT]
> Não é permitido realizar commits no repositório após o envio do e-mail de conclusão, visto que todas as alterações devem ser feitas antes da finalização;
> A entrega deve ser realizada em até 5 dias úteis após o recebimento do teste;
> Responder e-mail dentro do prazo é essencial para garantir a análise da sua entrega. O e-mail deve ser enviado como resposta ao e-mail original, mantendo o mesmo assunto;
> Candidatos que não cumprirem os prazos serão automaticamente desclassificados.
> O repositório privado no GitHub deve ser nomeado **backend-challenge** e conter a descrição **Desafio Back-end**.

## Dúvidas

Caso tenha alguma dúvida sobre a implementação, entre em contato com [nicolas.cruz@luby.com.br](mailto:nicolas.cruz@luby.com.br).

## Suas Respostas, Dúvidas e Observações

## A solução

Neste projeto, a primeira decisão foi não corrigir a API por cima do que existia, mas sim reconstruí-la com uma separação clara de responsabilidades e com a intenção de que qualquer pessoa que entre no projeto consiga entender onde cada coisa mora.

## Estrutura adotada

A API foi organizada em três camadas, seguindo a ideia de **Controller → Service → Repository**:

### 1. Controller (`src/Controllers`)

A primeira camada é o **Controller**, responsável por receber a requisição, chamar o serviço e devolver a resposta ao cliente.

**Exemplo:**

```php
public function index(Request $request, Response $response)
{
    $products = $this->productService->listProducts($request->getQueryParams());
    return $response->withJson($products);
}
```

O Controller **não contém regra de negócio**. Ele apenas recebe a requisição, chama o Service e retorna a resposta ao cliente.

### 2. Service (`src/Services`)

A segunda camada é o **Service**, responsável por concentrar a lógica de negócio da aplicação, como filtros, ordenações e validações.

**Exemplo:**

```php
public function listProducts(array $filters): array
{
    $filters = $this->validateFilters($filters);
    return $this->productRepository->findAll($filters);
}
```

### 3. Repository (`src/Repositories`)

A terceira camada é o **Repository**, responsável por encapsular a comunicação com o banco de dados.

**Exemplo:**

```php
public function findAll(array $filters): array
{
    $query = "SELECT p.*, c.name AS category_name FROM products p
              LEFT JOIN categories c ON c.id = p.category_id";
    if (!empty($filters['active'])) {
        $query .= " WHERE p.active = :active";
    }
    $stmt = $this->pdo->prepare($query);
    $stmt->execute(['active' => $filters['active']]);
    return $stmt->fetchAll(PDO::FETCH_ASSOC);
}
```

## Middlewares

Para não repetir lógica de validação e tratamento de erro nos controllers, foram criados middlewares específicos:

- **`AdminUserMiddleware`**: garante que o header `admin_user_id` seja informado nas rotas que precisam de um usuário autenticado.
- **`ValidationMiddleware`**: realiza a validação de dados de entrada, como campos obrigatórios e tipos esperados.
- **`ExceptionMiddleware`**: centraliza o tratamento de erros e evita que erros internos sejam expostos ao cliente. A resposta padrão de erro possui o seguinte formato:

```json
{
  "error": "Mensagem de erro"
}
```

## Rotas

As rotas da API foram organizadas por recurso, seguindo o padrão REST, em `src/routes.php`:

### Categorias

- `GET /categories` — Lista todas as categorias.
- `GET /categories/{id}` — Exibe os detalhes de uma categoria.
- `POST /categories` — Cria uma nova categoria.
- `PUT /categories/{id}` — Atualiza uma categoria existente.
- `DELETE /categories/{id}` — Remove uma categoria.
- `POST /categories/{id}` — Atualiza as traduções de uma categoria.

### Produtos

- `GET /products` — Lista todos os produtos, com filtros de produtos ativos, categoria e ordenação por data de criação.
- `GET /products/{id}` — Exibe os detalhes de um produto específico.
- `POST /products` — Cria um novo produto.
- `PUT /products/{id}` — Atualiza um produto existente.
- `DELETE /products/{id}` — Remove um produto.
- `GET /products/report` — Gera um relatório com a lista de produtos, o **total** de produtos cadastrados e a coluna de logs.

### Comentários

- `POST /products/{id}/comments` — Cria um comentário em um produto.
- `POST /comments/{id}/reply` — Responde a um comentário existente.
- `DELETE /comments/{id}` — Remove um comentário (soft delete).
- `POST /comments/{id}/like` — Curte um comentário.
- `GET /products/{id}/comments` — Lista os comentários de um produto em formato de hierarquia.

## Banco de dados

O projeto usa **SQLite** como banco de dados, com a biblioteca **Phinx** para migrations e seeds. O banco pode ser resetado a partir do backup em `db/db_backup.sqlite3`.

## Migrations

As migrations estão em `db/migrations` e os seeds em `db/seeds`. Para gerenciar as migrations, utilize os seguintes comandos:

```bash
vendor/bin/phinx status -c phinx.yml
vendor/bin/phinx migrate -c phinx.yml
vendor/bin/phinx rollback -c phinx.yml
vendor/bin/phinx create CreateUsersTable -c phinx.yml
vendor/bin/phinx seed:run -c phinx.yml
```

## Seeds

Os seeds estão em `db/seeds` e são responsáveis por popular o banco de dados com os dados iniciais, como categorias, produtos e usuários.

## Testes

Os testes estão em `tests/` e são divididos em testes unitários e testes de feature. Para executar os testes, utilize o seguinte comando:

```bash
composer test
```

Os testes unitários estão em `tests/Unit` e os testes de feature estão em `tests/Feature`. Um exemplo de teste de feature é o teste de listagem de produtos, que verifica se a rota `GET /products` retorna uma lista de produtos.

> O PHPUnit utilizado no projeto é a versão **9.6**.

## Linter e análise estática

Para manter a qualidade do código e garantir a padronização, foram configurados dois tipos de ferramentas:

- **Linter**: PHP_CodeSniffer (PSR-12).
- **Análise estática**: PHPStan, com o nível de severidade **5** (máximo), para identificar erros e possíveis problemas no código.

Os comandos para executar o linter e a análise estática são:

```bash
composer lint
composer analyse
```

## Pipeline de validação

Para validar o projeto, foi criado um script chamado `check_deploy.sh` que executa o linter, a análise estática e os testes. Para executá-lo, utilize o seguinte comando:

```bash
bash check_deploy.sh
```

Esse script pode ser executado em um ambiente de **CI/CD**, como o GitHub Actions, para validar o projeto automaticamente.

## Docker

O projeto foi configurado para rodar com **Docker** e **Docker Compose**, com as seguintes imagens:

- **app**: Imagem com o **PHP 8.1** e as dependências do projeto instaladas.
- **db**: Imagem com o **SQLite** como banco de dados.
- **nginx**: Imagem com o **Nginx** como servidor web.

Para executar o projeto com o Docker, utilize o seguinte comando:

```bash
docker compose up -d --build
```

## Como Rodar

Para rodar o projeto, é necessário ter o **PHP 8.1** ou superior, o **Composer** e o **Docker** instalados.

1. Clone o repositório:
```bash
git clone https://github.com/MatheusPatricioo/backend-challenge.git
```

2. Instale as dependências do projeto:
```bash
composer install
```

3. Execute as migrations:
```bash
composer migrate
```

4. Suba o ambiente de desenvolvimento:
```bash
docker compose up -d --build
```

5. Acesse a API em `http://localhost:8000`.

## Ambiente

### Configuração

O arquivo `.env` é o arquivo de configuração do ambiente. Para configurá-lo, copie o arquivo `.env.example` para `.env` e preencha as variáveis de ambiente.

```bash
cp .env.example .env
```

### Variáveis de ambiente

- `DB_HOST`: Host do banco de dados.
- `DB_PORT`: Porta do banco de dados.
- `DB_NAME`: Nome do banco de dados.
- `DB_USER`: Usuário do banco de dados.
- `DB_PASS`: Senha do banco de dados.

## Endpoints

A documentação da API se encontra na pasta `docs/api-docs.pdf` e no **Postman**, com o arquivo de importação em `docs/postman-api.json`.

## Observações

- **Os dados utilizados são apenas para fins de testes.**
- O projeto foi desenvolvido com a intenção de ser um desafio de back-end, e não um projeto de produção.

## Dúvidas

- A **documentação** da API se encontra na pasta `docs/api-docs.pdf` e no **Postman**, com o arquivo de importação em `docs/postman-api.json`.
- O arquivo de **Postman** contém as rotas da API e os exemplos de requisições, mas não é possível testar as rotas diretamente pelo Postman, pois o arquivo de **Postman** não possui o ambiente configurado.
- O arquivo de **Postman** foi gerado a partir do arquivo de **rotas** da API, mas não é possível testar as rotas diretamente pelo Postman, pois o arquivo de **Postman** não possui o ambiente configurado.

## Configuração do Ambiente

### Requisitos

- **PHP >= 8.0** e [extensões](https://www.php.net/manual/pt_BR/extensions.php) (**não esquecer de instalar as seguintes extensões: `pdo`, `pdo_sqlite` e `sqlite3`**);
- **SQLite**;
- **Composer**.

### Instalação

- Instalar dependências pelo composer com `composer install` na raiz do projeto;
- As migrations podem ser executadas com `composer migrate`;
- Sugestão (PHP Built in Server): `php -S localhost:8000 -t public`. Exemplo para servir a pasta public: `php -S localhost:8000 -t public`.

### Sobre a entrega

- **O repositório** deve ser privado no GitHub e o arquivo **.env** não deve ser commitado;
- Você deve adicionar os usuários [pedroosouki](https://github.com/pedroosouki) e [aloefller](https://github.com/aloefller) como colaboradores do repositório com permissão de leitura para que seu teste possa ser avaliado.
- A primeira etapa é realizar um commit inicial com o código sem nenhuma modificação;
- As modificações devem estar separadas por commits coerentes com as funcionalidades e mudanças realizadas ao longo do processo, não um único commit com todas as modificações;
- As soluções elaboradas e implementadas por você devem ser apresentadas na seção **Suas Respostas, Dúvidas e Observações** ao fim do README.

### Sobre o Cliente

- O cliente XPTO Ltda. contratou seu serviço para realizar alguns ajustes em seu sistema de cadastro de produtos;
- O sistema permite cadastro, edição e exclusão de produtos e categorias de produtos para a empresa;
- O sistema deve utilizar **MySQL** ou **SQLite** como banco de dados;
- O sistema possui categorias padrão que pertencem a todas as empresas, bem como categorias personalizadas dedicadas a uma dada empresa. As categorias padrão são: `['clothing', 'phone', 'computer' e 'house']` e **devem** aparecer para todas as empresas.
- O sistema tem um relatório de dados dedicado ao cliente.

### Sobre a API

- As rotas estão divididas em:
  - **Listagem de categorias**;
  - **CRUD de categorias**;
  - **Listagem de produtos**;
  - **Busca de produto**;
  - **Rota de busca de um relatório** que retorna um html.
- Deve ser utilizado o [Postman](https://www.postman.com/) para desenvolvimento e documentação, o arquivo para importação das rotas se encontra em `docs/postman-api.json`.
- É importante que se adicione o header `admin_user_id` com o id do usuário desejado ao acessar as rotas para simular o uso de um usuário no sistema.

A documentação da API se encontra na pasta `docs/api-docs.pdf`

- **O header `admin_user_id` na documentação está indicado o valor '1', mas pode ser usado o id de qualquer outro usuário caso deseje (_pesquisando no banco de dados é possível ver os outros id's de usuários_).**

### Sobre o Banco de Dados

- O banco de dados é o **SQLite simples** e já vem com dados preenchidos por padrão no projeto;
- O banco tem um arquivo de backup em `db/db_backup.sqlite3` com o estado inicial do projeto caso precise ser **resetado**.

### Migrations

- Funcionamento que exibe modificações no banco de dados (seja nos dados ou na estrutura) **devem estar contidas em `migrations`**, não enviadas diretamente com o banco;
- A biblioteca utilizada para as migrations foi o **`Phinx`** (<https://book.cakephp.org/phinx/0/en/index.html>);
- A biblioteca utilizada para as migrations foi o **`Phinx`** (<https://book.cakephp.org/phinx/0/en/index.html>);
- Para interagir com as migrations, você pode usar os seguintes comandos:
  - `vendor/bin/phinx status -c phinx.yml`
  - `vendor/bin/phinx migrate -c phinx.yml`
  - `vendor/bin/phinx rollback -c phinx.yml`
  - `vendor/bin/phinx create CreateUsersTable -c phinx.yml`
  - `vendor/bin/phinx seed:run -c phinx.yml`
