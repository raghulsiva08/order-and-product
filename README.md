# order-and-product
# Order Service

A Spring Boot microservice for managing customer orders. This service communicates with the Product Service to fetch product details such as price and quantity before storing the order.

---

## Features

- Create Order
- Get All Orders
- Get Order by ID
- Update Order
- Delete Order
- Fetch Product Details using REST API
- Spring Data JPA
- H2 Database

---

## Technologies Used

- Java 21
- Spring Boot
- Spring Data JPA
- Maven
- H2 Database
- REST API
- IntelliJ IDEA
- Postman

---

## Project Structure

```
src
└── main
    ├── java
    │   └── com.skillfirstlab.order
    │       ├── controller
    │       ├── dto
    │       ├── entity
    │       ├── repository
    │       ├── service
    │       └── OrderApplication.java
    └── resources
        └── application.properties
```

---

## Run the Application

```bash
mvn spring-boot:run
```

Runs on

```
http://localhost:8081
```

---

## REST APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | /orders | Create Order |
| GET | /orders | Get All Orders |
| GET | /orders/{id} | Get Order by ID |
| PUT | /orders/{id} | Update Order |
| DELETE | /orders/{id} | Delete Order |

---

## Sample Request

POST

```
http://localhost:8081/orders
```

```json
{
  "customerName":"Raghul",
  "productId":1
}
```

---

## Database

- H2 Database
- Console

```
http://localhost:8081/h2-console
```

JDBC URL

```
jdbc:h2:mem:orderdb
```

---
## POSTMAN
<img width="1265" height="658" alt="Screenshot 2026-07-11 110034" src="https://github.com/user-attachments/assets/cbd68a81-6778-4c74-8992-4e929621ea42" />

## Author

**Raghul S**

Saveetha Engineering College

BE Computer Science Engineering

# Product Service

A Spring Boot microservice for managing product information. This service provides REST APIs to create, retrieve, update, and delete product details. It is consumed by the Order Service.

---

## Features

- Add Product
- View All Products
- Get Product by ID
- Update Product
- Delete Product
- Spring Data JPA
- H2 Database
- REST API

---

## Technologies Used

- Java 21
- Spring Boot
- Spring Data JPA
- Maven
- H2 Database
- REST API
- IntelliJ IDEA
- Postman

---

## Project Structure

```
src
└── main
    ├── java
    │   └── com.skillfirstlab.product
    │       ├── controller
    │       ├── entity
    │       ├── repository
    │       ├── service
    │       └── ProductApplication.java
    └── resources
        └── application.properties
```

---

## Run the Application

```bash
mvn spring-boot:run
```

Runs on

```
http://localhost:8080
```

---

## REST APIs

| Method | Endpoint | Description |
|---------|----------|-------------|
| POST | /products | Add Product |
| GET | /products | Get All Products |
| GET | /products/{id} | Get Product by ID |
| PUT | /products/{id} | Update Product |
| DELETE | /products/{id} | Delete Product |

---

## Sample Request

POST

```
http://localhost:8080/products
```

```json
{
  "productName":"Pizza",
  "productPrice":250,
  "productCategory":"Fast Food",
  "quantity":50
}
```

---

## Database

- H2 Database
- Console

```
http://localhost:8080/h2-console
```

JDBC URL

```
jdbc:h2:mem:productdb
```

---

## Integration

The Product Service exposes REST APIs that are consumed by the Order Service using **RestTemplate** to retrieve product details.

---
## POSTMAN
<img width="1256" height="673" alt="Screenshot 2026-07-11 110049" src="https://github.com/user-attachments/assets/a02510e4-87fa-4c28-b865-c4cfb4998c04" />
## OUTPUT
<img width="1512" height="806" alt="Screenshot 2026-07-11 103612" src="https://github.com/user-attachments/assets/801622aa-548b-4ff0-b09b-647f7970163e" />


## Author

**Raghul S**

Saveetha Engineering College

BE Computer Science Engineering
