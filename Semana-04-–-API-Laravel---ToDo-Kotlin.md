# 📅 Semana 04 – Laravel + Kotlin + RabbitMQ

## 🎯 Objetivo Geral
Criar uma **API REST completa com Laravel**, com **autenticação (Sanctum)**, **front-end com Blade**, e integração com **RabbitMQ para notificações assíncronas**.  
No fim de semana, complementar com estudo em Kotlin (App ToDo simples).

---

## 📘 PHP com Laravel (Segunda a Sexta)

### 🎯 Objetivos da Semana

- [x] Criar API REST com Laravel (rotas, controllers, resources)
- [x] Implementar autenticação com Sanctum
- [x] Criar front-end com Blade (login, tarefas, filtros)
- [x] Integrar filas com RabbitMQ (Laravel Queue)
- [x] Testar com Postman e pelo navegador

---

## 🚀 Projeto: `task-manager-laravel`

### 📦 Funcionalidades

- ✅ Cadastro, login e logout
- ✅ CRUD completo de tarefas
- ✅ Filtros por status e data
- ✅ Front-end com Blade (sem SPA)
- ✅ API REST com autenticação Sanctum
- ✅ Notificações assíncronas com RabbitMQ (envio de eventos em background)

---

### 🧱 Stack Utilizada

- Laravel 11
- Laravel Sanctum
- Blade (templating)
- Laravel Queue com driver RabbitMQ
- RabbitMQ (via Docker)
- MySQL ou SQLite

---

### 📂 Estrutura do Projeto

```
routes/
├── web.php          # Rotas para Blade (login, tarefas)
└── api.php          # Rotas da API REST protegidas com Sanctum

app/
├── Http/Controllers/
│   ├── AuthController.php
│   └── TaskController.php
├── Events/
│   └── TaskCreated.php, TaskCompleted.php
├── Jobs/
│   ├── TaskCreatedJob.php
│   └── TaskCompletedJob.php
└── Models/
    ├── User.php
    └── Task.php
```

---

### 📋 Funcionalidades com Blade

- [x] Formulário de login e cadastro
- [x] Tabela com tarefas do usuário
- [x] Criação, edição, remoção de tarefas
- [x] Marcar tarefa como concluída
- [x] Filtros por status e data
- [x] Mensagens de sucesso/erro com `@session` e `@error`

---

### 🔄 Funcionalidades da API REST

- `POST /api/register`
- `POST /api/login`
- `POST /api/logout`
- `GET /api/profile`
- `GET /api/tasks`
- `POST /api/tasks`
- `PUT /api/tasks/{id}`
- `PATCH /api/tasks/{id}/complete`
- `DELETE /api/tasks/{id}`

Todas protegidas por `auth:sanctum`.

---

### 🐇 Integração com RabbitMQ

**Objetivo**: Disparar eventos assíncronos em background ao criar ou concluir tarefas.

- [x] Docker RabbitMQ:
```bash
docker run -d --hostname rabbit --name rabbitmq \
 -p 5672:5672 -p 15672:15672 rabbitmq:3-management
```

- [x] Driver instalado:
```bash
composer require vladimir-yuldashev/laravel-queue-rabbitmq
```

- [x] `.env`:
```env
QUEUE_CONNECTION=rabbitmq
RABBITMQ_HOST=127.0.0.1
RABBITMQ_PORT=5672
RABBITMQ_USER=guest
RABBITMQ_PASSWORD=guest
RABBITMQ_QUEUE=default
```

- [x] Jobs criados:
  - `TaskCreatedJob` → loga ou envia notificação
  - `TaskCompletedJob` → loga ou envia notificação

- [x] Disparados no controller:
```php
TaskCreatedJob::dispatch($task);
TaskCompletedJob::dispatch($task);
```

- [x] Worker:
```bash
php artisan queue:work
```

---

## 📗 Kotlin (Final de Semana)

### 🎯 Objetivos Kotlin

- [ ] Criar app ToDo simples (console ou Android)
- [ ] Usar coleções mutáveis e funções lambda
- [ ] Implementar:
  - [ ] Adicionar tarefa
  - [ ] Listar tarefas
  - [ ] Remover tarefas

### 📁 Projeto: `kotlin-todo-app`

- Estrutura simples
- CRUD no console
- GitHub atualizado com readme e código limpo

---

## ✅ Check de Status da Semana

- [x] API Laravel com autenticação
- [x] Front com Blade funcional
- [x] RabbitMQ configurado e funcional
- [ ] Kotlin ToDo app implementado
- [ ] Projetos atualizados no GitHub

---

## 🧠 Anotações

- Analisar vantagens de usar filas para tarefas que não devem travar a request principal
- Usar o front com Blade ajudou a entender o ciclo tradicional do Laravel MVC
- Sanctum foi mais simples que Passport para esse tipo de projeto

---

## 🔗 Links Úteis

- [Laravel Queue - RabbitMQ Driver](https://github.com/vyuldashev/laravel-queue-rabbitmq)
- [Laravel Sanctum Docs](https://laravel.com/docs/10.x/sanctum)
- [Laravel Controllers e Routing](https://laravel.com/docs/10.x/controllers)
- [Kotlin Lambdas e Collections](https://kotlinlang.org/docs/lambdas.html)