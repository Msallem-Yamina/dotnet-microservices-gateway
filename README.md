# TP – Introduction aux Microservices avec ASP.NET Core

TP du **Chapitre 6** (cours de Malek Zribi) : une petite architecture microservices en **ASP.NET Core 8**, avec une **API Gateway Ocelot** et une communication asynchrone entre microservices grâce à **RabbitMQ** et **MassTransit**.

## Architecture

```
                    Client (navigateur / Postman / curl)
                                  │
                                  ▼
                 ┌────────────────────────────────┐
                 │  ApiGateway (Ocelot)  :5000    │
                 └───────────────┬────────────────┘
                   /apigateway/Products   /apigateway/Orders
                          │                    │
                          ▼                    ▼
             ┌──────────────────┐    ┌──────────────────┐
             │ ProductsAPI :5001│    │ OrdersAPI  :5002 │
             │  (émetteur)      │    │  (récepteur)     │
             │  products.db     │    │  orders.db       │
             └────────┬─────────┘    └────────▲─────────┘
                      │  ProductCreated       │
                      ▼                       │
             ┌────────────────────────────────┴─┐
             │  RabbitMQ (Docker)  :4001         │
             │  file d'attente « event-listener »│
             └───────────────────────────────────┘
```

Quand un produit est ajouté dans **ProductsAPI**, un message `ProductCreated` est publié dans RabbitMQ. **OrdersAPI** consomme ce message et enregistre le produit dans sa propre table `Products`. Les deux bases restent ainsi synchronisées.

## Projets de la solution

| Projet | Rôle |
|---|---|
| `ProductsAPI` | Microservice des produits (CRUD), publie `ProductCreated` |
| `OrdersAPI` | Microservice des commandes (CRUD), consomme `ProductCreated` |
| `ApiGateway` | Point d'entrée unique, redirige les requêtes avec Ocelot |
| `Shared` | Bibliothèque de classes contenant le message `ProductCreated` |

## Technologies

- .NET 8 / ASP.NET Core Web API
- Entity Framework Core 8 + SQLite
- Ocelot 23 (API Gateway)
- MassTransit 8 + RabbitMQ 3 (Docker)
- Swagger

## Prérequis

- .NET SDK 8
- Outil EF Core : `dotnet tool install --global dotnet-ef --version 8.*`
- Docker

## Lancer le projet

**1. Démarrer RabbitMQ**

```bash
docker run -d --hostname my-rabbit --name ecomm -p 15672:15672 -p 4001:5672 rabbitmq:3-management
```

(par la suite : `docker start ecomm`)

Administration : http://localhost:15672 (guest / guest)

**2. Créer les bases de données**

```bash
cd ProductsAPI && dotnet ef database update && cd ..
cd OrdersAPI && dotnet ef database update && cd ..
```

**3. Lancer les 3 projets (un terminal chacun)**

```bash
cd ProductsAPI && dotnet run --urls "http://localhost:5001"
cd OrdersAPI   && dotnet run --urls "http://localhost:5002"
cd ApiGateway  && dotnet run --urls "http://localhost:5000"
```

## Routes de la Gateway

| Méthode | URL Gateway | Microservice |
|---|---|---|
| GET, POST | `/apigateway/Products` | ProductsAPI `/api/Products` |
| GET, PUT, DELETE | `/apigateway/Products/{id}` | ProductsAPI `/api/Products/{id}` |
| GET, POST | `/apigateway/Orders` | OrdersAPI `/api/Orders` |
| GET, PUT, DELETE | `/apigateway/Orders/{id}` | OrdersAPI `/api/Orders/{id}` |

## Tester la communication RabbitMQ

```bash
# Ajouter un produit via la Gateway
curl -X POST http://localhost:5000/apigateway/Products \
  -H "Content-Type: application/json" \
  -d '{"name":"ProduitDemo","stockQte":5,"price":99}'

# Vérifier qu'il est arrivé dans la base d'OrdersAPI
sqlite3 OrdersAPI/orders.db "SELECT * FROM Products;"
```

## Adaptations par rapport au cours (Ubuntu)

Le cours est prévu pour Windows et Visual Studio. Ce TP a été réalisé sous **Ubuntu** avec les adaptations suivantes :

- **SQLite** au lieu de SQL Server LocalDB (non disponible sous Linux)
- **dotnet ef** en ligne de commande au lieu de la console du gestionnaire de package
- **http** avec des ports fixes (5000, 5001, 5002) au lieu de https
- **Ocelot 23** au lieu de 18 (compatible .NET 8)
- **MassTransit 8** sans `MassTransit.AspNetCore` (intégré à MassTransit depuis la v8)
- **Docker Engine** au lieu de Docker Desktop

## Auteur

Yamina Msallem
