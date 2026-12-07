# CICD-1 Lab 1 - Order Service

Order Service runs on port 8082.

## Endpoints

- GET /orders
- POST /orders

## Architecture

Browser / Swagger

+--> Catalog Service :8081 --> temporary Product List<>

+--> Order Service :8082 --> temporary Order List<>

The services are stored in separate GitHub repositories.

The `productId` in an order refers to a product owned by the Catalog Service, but there is no network call between the services yet.

Catalog Service repository:
https://github.com/d4nv/cicd1-catalog-service

## Lab 7 - Docker

**Why must Maven package run before docker build?**
The Dockerfile only copies the JAR, it doesn't build it. So Maven has to make the JAR first, or there's nothing to copy.

**Image vs running container?**
An image is the saved package. A container is a running copy of it, and you can run loads of containers from one image.

**What does 8082:8082 mean? Does EXPOSE 8082 alone work?**
It means laptop port 8082 goes to container port 8082. EXPOSE on its own does nothing, it's just a note. You need -p to actually reach it from Windows.

**Why might Feign to localhost:8081 fail?**
Inside the Order container, localhost means Order itself, not Catalog. On a shared Compose network you use the service name instead, like http://catalog:8081.

**Why did the Product survive compose down and up -d?**
The data was saved in a named volume, and down doesn't delete volumes. With in-memory H2, it would all be gone as soon as the container stopped.

![Catalog and Order Docker images](images/docker-images.png)

Product retrieved after docker compose down then up -d: ID 1, "Docker Mug"