# PATHBIT Recruiting - .NET Development Challenge Level 1

[Português (Brasil)](README.md) · [English](README.en.md) · [Español](README.es.md)

## Introduction

This challenge asks you to build a REST API in .NET using C#, with a focus on development practices, software design, and system architecture. The goal is to build a customer and order management system that applies modern programming concepts and architectural design.

## Prerequisites

This repository contains the challenge brief. Create your solution in your own repository and configure its runtime environment there.

- **.NET SDK 8 or later.** Install the SDK and use `dotnet --list-sdks` to check which versions are available. Use a version that meets the brief and supports the Entity Framework Core version you choose for your solution. [Download the .NET SDK](https://dotnet.microsoft.com/download) · [EF Core compatibility](https://learn.microsoft.com/en-us/ef/core/what-is-new/)
- **PostgreSQL.** Have an instance available. To run your solution locally, you can install the database or run it in a container. [Download PostgreSQL](https://www.postgresql.org/download/) · [Official PostgreSQL image](https://hub.docker.com/_/postgres)
- **Docker with Compose.** Install it to set up and check the containerized deployment requested for submission. Check with `docker compose version`. [Install Docker Compose](https://docs.docker.com/compose/install/)
- **Git and GitHub.** Use Git to track your solution and your GitHub account to publish it in the requested personal repository. [Download Git](https://git-scm.com/downloads) · [GitHub](https://github.com/)
- **Project dependencies and postal code service.** Add xUnit and Entity Framework Core to your project as specified in the brief. Order creation queries ViaCEP at runtime. [xUnit](https://xunit.net/) · [Entity Framework Core](https://learn.microsoft.com/en-us/ef/core/) · [ViaCEP](https://viacep.com.br/)

## Important

1. Build CRUD operations for every entity listed in this challenge.
2. Follow the mandatory rules and add any rules, endpoints, and other elements required to deliver the project's CRUD operations.
3. Apply industry practices and propose better ways to solve the problem. Be creative.
4. Unit tests are important and mandatory. The target minimum test coverage for this project is 70%.

## Required Technologies and Practices

- Use .NET 8 or later with C#.
- Apply object-oriented programming, SOLID principles, and Clean Code.
- Implement unit tests with xUnit.
- Use PostgreSQL.
- Use the latest stable Entity Framework Core release compatible with the solution’s .NET target.
- Protect API endpoints with Basic authentication.
- Document the API with Swagger.
- Write logs to a text file at `./logs/application.log` and exclude the log files from version control through `.gitignore`.

## Project Structure

Follow Domain-Driven Design (DDD) and organize the project into these directories.

- `./src`
  - `./Api`
  - `./Application`
  - `./Common`
  - `./Domain`
  - `./Infrastructure`
- `./tests/UnitTests`

## Challenge - Customer and Order Management System

### Main Entities

- **User.** User ID (GUID), email, username, password, and role (`CLIENTE` or `ADMINISTRADOR`).
- **Customer.** Customer ID (GUID), name, and email.
- **Product.** Product ID (GUID), name, price, and available quantity.
- **Order.** Order ID (GUID), order date, status (`ENVIADO`), customer ID, product ID, quantity, price, shipping postal code, and shipping address.
- **Note.** Link the Order, Product, and Customer entities through foreign key relationships.

### Mandatory Endpoints and Rules

> [1] Generate IDs automatically in `GUID` format.
>
> [2] Add any other endpoints and rules you consider necessary.
>
> [3] THE RULES BELOW ARE MANDATORY. IMPLEMENT THE OTHER RULES AND ENDPOINTS NEEDED FOR A MORE RESILIENT AND COMPLETE PROJECT.

- **POST /signup** registers customers and users and stores the password as a SHA256 hash.
  - Provide the data that will be stored in the Customer table and a password.
  - Store the username (the email address), email, and password in User, and the name and email in Customer.
  - Store the password as a hash using SHA256.
  - **Note.** This endpoint must be accessible without JWT authorization.

- **POST /login** authenticates the user and generates a JWT valid for one hour.
  - Provide the username and password.
  - Hash the supplied password and compare the supplied credentials with the data stored in the database.
  - Generate a JWT valid for up to one hour for use with the remaining endpoints. Include the customer ID, name, and email.
  - **Note.** This endpoint must be accessible without JWT authorization.

- **POST /products** allows administrators to add products.
  - Only users with the `ADMINISTRADOR` role can add products.
  - The product quantity must be an integer greater than zero.

- **POST /orders** is reserved for customers and validates the shipping address, product, and quantity.
  - Only users with the `CLIENTE` role can place orders.
  - Look up the shipping address through viacep.com.br when submitting an order. Reject the order if the address does not exist.
  - Use the customer ID from the token.
  - Check that the requested product exists.
  - Check that the available quantity is greater than the quantity in the order.
  - Update the available quantity after saving an order in the database. Use a transaction to apply this rule safely.

### Specific Operations

- Specify the operations needed to manage customers, orders, and products.
- Validate and update available product quantities safely.

### Submission Criteria

- Host the source code on GitHub. In the `README.md`, explain how to run the project locally, run it with Docker, and assess test coverage.
- Document the endpoints with Swagger.
- Include a `Dockerfile` and `docker-compose.yml` for running the project with Docker.
- Place the initial database setup scripts in `./scripts/db`.

### Assessment

The assessment focuses on your order management strategy, unit test coverage and quality, code quality, adherence to SOLID and Clean Code, database design and performance, correct use of HTTP methods and status codes, and API error handling.

## How to Verify Your Solution

- Run the API locally and with Docker Compose according to your solution's README. In both runs, check that the API can access PostgreSQL and that the Swagger documentation opens.
- Walk through signup, login, and customer and administrator operations with test data. Check the JWT lifetime, the ViaCEP lookup during order creation, and the inventory update after a valid order. Also try an invalid postal code and an order outside the allowed quantity.
- Run the xUnit tests from your solution with `dotnet test`. Use the coverage report from your chosen tool to check that the submission reaches the required 70%.

## Submission

When you complete the challenge, publish the code in a public personal Git repository under your name and send its link to the PATHBIT recruiting team. Document how to run the project and any other information you consider relevant.

Good luck!

---

## Coding agent setup

Use Node.js 24 or later with npm to recreate the agent setup after cloning the repository. [Download Node.js](https://nodejs.org/en/download).

```console
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs
node .pbai4devs/scripts/sincronizar-agentes/SCRIPT.mjs --check
```

The selection is stored in `.pbai4devs/project.json`. The second command checks whether the local agent files are up to date.

---

## Contributing and Branch Protection

To suggest changes to the challenge brief, open an [issue](https://github.com/pathbit/pathbit-dotnet-test-level-1/issues) or submit a pull request from your fork to `master` and wait for review. To submit your solution, follow the [Submission](#submission) instructions.

---

## 📄 License

This repository contains no license file. Contact Pathbit with questions about using or redistributing the challenge brief.

---

Developed with ❤️ by [Pathbit](https://www.pathbit.com.br/)
