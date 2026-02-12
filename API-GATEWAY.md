# API Gateway – Bu Projede Ne İşe Yarar?

Bu doküman, **microservices** projesindeki **api-gateway** modülünün rolünü ve nasıl çalıştığını proje yapısına göre açıklar.

---

## 1. API Gateway Nedir?

API Gateway, dış dünya (istemci uygulamaları, frontend, mobil) ile arka plandaki mikroservisler arasında **tek giriş noktası (single entry point)** olarak duran bir katmandır. İstekleri path’e veya diğer kurallara göre ilgili servise **yönlendirir (routing)**.

---

## 2. Bu Projede API Gateway’in Rolü

Bu projede api-gateway şunları yapar:

| Görev | Açıklama |
|------|----------|
| **Tek adres** | Tüm API istekleri tek porttan (`8080`) gelir; istemci sadece `http://localhost:8080` bilir. |
| **Path’e göre yönlendirme** | `/api/v1/product/**` → product-service, `/api/v1/order/**` → order-service, `/api/v1/inventory/**` → inventory-service. |
| **Servis adresi gizleme** | product-service ve inventory-service rastgele portta (`server.port=0`) çalışıyor; istemci bu portları bilmez, gateway Eureka ile bulur. |
| **Load balancing** | `lb://servis-adi` ile Eureka’dan alınan instance’lar arasında yük dağıtımı yapılır (birden fazla instance varsa). |

Yani: **İstemci sadece gateway’e (8080) istek atar; gateway path’e bakıp isteği doğru servise iletir.**

---

## 3. Projedeki Route Yapısı

`api-gateway/src/main/resources/application.properties` içindeki tanımlar:

| Path (istemci bunu kullanır) | Hedef servis (Eureka adı) | Açıklama |
|-----------------------------|---------------------------|----------|
| `/api/v1/product/**` | `product-service` | Ürün ekleme, listeleme (MongoDB) |
| `/api/v1/order/**` | `order-service` | Sipariş oluşturma (PostgreSQL, inventory ile iletişim) |
| `/api/v1/inventory/**` | `inventory-service` | Stok sorgulama (PostgreSQL) |

- **Predicate:** `Path=/api/v1/...` → İstek URL’i bu path ile başlıyorsa ilgili route kullanılır.
- **URI:** `lb://product-service` → “Eureka’dan `product-service` adlı servisin adresini al ve oraya yönlendir” (lb = load-balanced).

Servislerin controller path’leri ile birebir eşleşiyor:

- `ProductController`: `@RequestMapping("/api/v1/product")`
- `OrderController`: `@RequestMapping("/api/v1/order")`
- `InventoryController`: `@RequestMapping("/api/v1/inventory")`

---

## 4. İstek Akışı (Örnek)

1. İstemci: `GET http://localhost:8080/api/v1/product` çağrısı yapar.
2. İstek önce **api-gateway** (port 8080) tarafından alınır.
3. Gateway path’e bakar: `/api/v1/product/**` → route **product-service**.
4. Eureka’dan `product-service` instance’ı(ları) alınır; `lb://product-service` ile birine yönlendirilir.
5. İstek product-service’e iletilir; cevap gateway üzerinden istemciye döner.

İstemci, product-service’in gerçek portunu (örn. 54321) hiç bilmez; sadece `http://localhost:8080` kullanır.

---

## 5. Neden Reactive (WebFlux)?

`application.properties` içinde:

```properties
spring.main.web-application-type=reactive
```

Spring Cloud Gateway, **reactive** (WebFlux) tabanlıdır. Bu projede gateway sadece yönlendirme yaptığı için ek bir iş mantığı yok; önemli olan, gateway’in **Spring MVC (servlet)** ile aynı uygulamada olmamasıdır. Bu ayar, uygulamanın reactive olarak başlamasını garanti eder ve “Spring MVC found on classpath” gibi hataları önler.

---

## 6. Özet

| Soru | Cevap |
|------|--------|
| **API Gateway bu projede ne işe yarar?** | Tek giriş noktası (8080); path’e göre product / order / inventory servislerine yönlendirme ve Eureka ile adres çözümleme + load balancing. |
| **İstemci ne kullanır?** | Sadece `http://localhost:8080/api/v1/product`, `.../order`, `.../inventory`; servis portlarını bilmez. |
| **Route’lar nerede?** | `api-gateway/src/main/resources/application.properties` (Spring Cloud Gateway route tanımları). |

Bu projede API Gateway, **tek adres + path tabanlı yönlendirme + Eureka entegrasyonu** ile mikroservis mimarisinin giriş katmanı görevini görür.
