<p align="right"><a href="https://github.com/enesthedev/dotnet6-minimal-api-example/blob/master/README_TR.md" title="Bu sayfayı Türkçe olarak görüntüle" target="_blank"><img height="20" src="https://raw.githubusercontent.com/enesthedev/art/master/see-at-turkish.ico"/></a></p>

<p align="center">
  <img src=".github/assets/logo.svg" alt="Pizza Store logo" width="160">
</p>

<h1 align="center">Pizza Store API</h1>

<p align="center">
  A .NET 6 minimal API example from the Microsoft Learn .NET 6 learning path.
</p>

<p align="center">
  <a href="#requirements">Requirements</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#endpoints">Endpoints</a> ·
  <a href="#architecture">Architecture</a>
</p>

This project is the result of a Microsoft Learn .NET 6 module. It is a small CRUD API for pizzas, built with ASP.NET Core minimal APIs and documented with Swagger. The pizzas live in an in-memory list, so every restart brings back the three seed pizzas and drops your changes.

## Features

- **Minimal API.** All routes are mapped in `Program.cs` with `MapGet`, `MapPost`, `MapPut` and `MapDelete`. No controllers.
- **CRUD for pizzas.** List, read, create, update and delete a pizza with an `Id` and a `Name`.
- **Swagger UI.** The OpenAPI document "Pizza Store API v1" is generated with Swashbuckle.
- **In-memory data.** `DB.cs` holds a static list seeded with three pizzas. There is no database.

## Requirements

| Tool | Version |
|---|---|
| .NET SDK | 6.0 (`net6.0`) |
| Swashbuckle.AspNetCore | 6.2.3, restored by `dotnet restore` |
| Editor | Any IDE for C# development |

## Getting started

```bash
git clone https://github.com/enesthedev/dotnet6-minimal-api-example.git
cd dotnet6-minimal-api-example
dotnet run
```

The `PizzaStore` launch profile starts the API at:

- `https://localhost:7050`
- `http://localhost:5274`

Open `https://localhost:7050/swagger` for the Swagger UI. The OpenAPI document is at `/swagger/v1/swagger.json`.

## Endpoints

| Method | Route | Body | Returns |
|---|---|---|---|
| `GET` | `/` | | `Hello World!` |
| `GET` | `/pizzas` | | All pizzas |
| `GET` | `/pizzas/{id}` | | The pizza with that `id`, or `null` |
| `POST` | `/pizzas` | Pizza JSON | The created pizza |
| `PUT` | `/pizzas` | Pizza JSON | The updated pizza, matched by `id` |
| `DELETE` | `/pizzas/{id}` | | Nothing |

A pizza looks like this:

```json
{ "id": 4, "name": "Margherita" }
```

## Architecture

The high-level architecture of the project:

![High-level architecture](https://user-images.githubusercontent.com/16338242/198822571-2f8e0758-ef67-445e-b429-8e20ce0cd4ac.png)
