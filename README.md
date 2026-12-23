# Sellunio

A platform where creators build landing pages, share digital downloads and run
their email marketing. It is a friend's startup, currently in beta, and I'm the
sole developer.

Website: [sellunio.com](https://sellunio.com)

Want to try it? I can set up a test account on request: frano.gugic8@gmail.com

*The source code is private. This repository only describes the project.*

## Features

- **Landing pages** built from ready-made sections, with an AI assistant that
  drafts a page from a short description
- **Digital products** (PDF, EPUB, ZIP) delivered by email through private links
- **Email campaigns** with templates, scheduling and A/B tests
- **Contacts, orders and analytics** for creators
- **Stripe payments**, built but not enabled yet, until the Stripe account is
  approved

## Architecture

```
React app ──── API (.NET) ────┬── PostgreSQL
                              ├── Redis
               Worker (.NET) ─┴── file storage, email service
```

- **Modular monolith:** each part of the product, such as orders or email, is a
  separate module with its own database schema.
- **Outbox pattern:** the API only saves an email to the database, and a separate
  worker sends it. A large campaign doesn't slow down the app, and emails are not
  lost if sending fails.
- **CI/CD:** GitHub Actions runs the tests, builds the Docker images and deploys.

## Tech stack

- **Backend:** .NET 10, ASP.NET Core, Entity Framework Core
- **Frontend:** React, TypeScript, Vite
- **Data:** PostgreSQL, Redis
- **Infrastructure:** Docker, GitHub Actions

## How I work: a pipeline of AI agents

Most of the code is written by AI agents (Claude Code). I set them up as a
pipeline in which every agent has one role, and every change follows the same
path:

1. **Spec:** a task starts with a written description and acceptance criteria.
2. **Tests first:** one agent writes the tests from the spec, before any code
   exists.
3. **Implementation:** a separate agent writes the code. There are different
   agents for backend, frontend, infrastructure and email.
4. **Review:** an agent that didn't write the code checks its quality and
   security.
5. **Verification:** another agent builds the project and runs all the tests.
6. **Pull request:** the whole change is reviewed once more, and CI has to pass
   before it is merged and deployed.

Mistakes go into a lessons file, so that the next tasks don't repeat them.

I decide what gets built and I'm responsible for the result. The pipeline lets
one person develop a product of this size, and it is also how I learn how larger
systems are put together.
