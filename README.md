# API Gateway

Microservices projesinin tek giriş noktası. Tüm API istekleri bu servis üzerinden ilgili backend servislere yönlendirilir.

## Teknolojiler

- **Spring Cloud Gateway** (reactive / WebFlux)
- **Netflix Eureka Client** – servis keşfi ve load balancing

## Gereksinimler

- Java 17
- Çalışan **Eureka Discovery Server** (varsayılan: `http://localhost:8761`)
- Yönlendirilecek servislerin Eureka’ya kayıtlı olması: product-service, order-service, inventory-service

## Çalıştırma

```bash
# Root dizinden
./mvnw spring-boot:run -pl api-gateway

# veya api-gateway dizininden
./mvnw spring-boot:run
```

Uygulama **http://localhost:8080** adresinde ayağa kalkar.

## Route’lar

| Path | Hedef servis |
|------|--------------|
| `/api/v1/product/**` | product-service |
| `/api/v1/order/**` | order-service |
| `/api/v1/inventory/**` | inventory-service |

İstemciler sadece `http://localhost:8080` kullanır; gateway path’e göre isteği doğru servise iletir.

## Yapılandırma

- **Port:** `server.port=8080` (`application.properties`)
- **Eureka:** `eureka.client.service-url.defaultZone=http://localhost:8761/eureka/`
- **Route’lar:** `application.properties` içinde `spring.cloud.gateway.server.webflux.routes[...]` ile tanımlı

## Detaylı doküman

Bu modülün mimarideki rolü ve istek akışı: [API-GATEWAY.md](./API-GATEWAY.md).
