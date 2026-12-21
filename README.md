# Twig + Slim with Docker

Estrutura MVC em PHP com Slim Framework e templates Twig, rodando em Docker
(Nginx + PHP-FPM + MySQL). Projeto de estudo/base reutilizável (2020–2022):
validação de dados, CRUD completo, erros descritivos (Whoops), paginação com
busca, envio de e-mails com template, login/admin e upload de foto de perfil.

## Stack

- PHP 7.1 (imagem `php:7.1-fpm` no `Dockerfile`) com `pdo_mysql`, `mbstring`, `zip`, `gd`
- Slim Framework `^3.9`, Twig `^2.4`, `dopesong/slim-whoops ^2.3`
- PHPMailer `^6.1`, Intervention Image `^2.5` / ImageCache `2.4`
- MySQL 5.7 e Nginx 1.17.3 via `docker-compose.yml`
- Autoload PSR-4 `app\` → `app/` + helpers em `app/functions/helpers.php`

## Como rodar

Pré-requisitos: Docker e Docker Compose.

```bash
composer install        # gera vendor/ (ou use o vendor/ versionado)
docker compose up --build
# aplicação em http://localhost:8080  (MySQL exposto em localhost:3307)
```

A configuração de banco/e-mail fica em `config.php` e nas variáveis do
`docker-compose.yml` — ajuste os valores para o seu ambiente e não versione
credenciais reais.

## Rotas principais

`/` (home), `/cadastro` + `/cadastro/store`, `/user/edit/{id}`,
`/user/update/{id}`, `/user/delete/{id}`, `/contato` + `/contato/store`,
`/perfil`, `/user/photo/update`, `/admin`, `/login`, `/painel`, `/admin/logout`.

## Estrutura

```
app/
  controllers/   Home, Cadastro, User, Perfil, Posts, Contato, Subscribe, admin/
  models/        Connection, Model, Users, Posts, Paginate, admin/
  src/           Email, Flash, Image, Load, Login, Password, Redirect, Validate, Whoops
  traits/        Create, Read, Update, Delete, Sanitize, Validations, View, Links
  templates/     Template, Contato (e-mails)
  views/         *.twig (master, home, cadastro, user, perfil, posts, contato, admin/)
  functions/     helpers.php, twig.php
public/          index.php (front controller), assets/, css/, js/, emails/
webserver/       nginx.conf
bootstrap.php    bootstrap da aplicação
config.php       configuração (banco, e-mail, paths)
Dockerfile / docker-compose.yml
tests/           (vazio no estado atual)
```

## Status e plano de atualização

- **Status:** arquivado/estudo; último commit de código em 2022. Sem testes automatizados.
- **Dependências não atualizadas nesta revisão (2026-12):** o ambiente de
  revisão não tinha PHP/Composer/Docker para validar, e os upgrades são
  *major* com quebra de API. Plano, nesta ordem, validando com testes a cada passo:
  1. PHP 7.1 → 8.3 (imagem Docker) e MySQL 5.7 → 8.x; Nginx 1.17 → 1.27+.
  2. Slim 3 → 4 (novo container PSR-11, rotas/middleware mudam) e
     `dopesong/slim-whoops` → alternativa compatível com Slim 4.
  3. Twig 2 → 3; PHPMailer 6.1 → 6.9+; Intervention Image 2 → 3
     (ImageCache precisa de substituto).
  4. Remover `vendor/` do versionamento, adicionar `.env.example`,
     testes (PHPUnit) e CI antes de considerar o projeto retomado.
