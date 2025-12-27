# Architecture Microservices avec Eureka

Application microservices composée de plusieurs services.

## Services

- **Eureka-Server** - Registre de services (port 8761)
- **GateWay** - Passerelle API (port 8888)
- **Client** - Service de gestion des clients
- **Voiture** - Service de gestion des véhicules

## Technologies

- Spring Boot
- Spring Cloud Netflix Eureka
- Spring Cloud Gateway
- OpenFeign
- Spring Data JPA

## Démarrage

1. Eureka Server
2. Gateway
3. Service Client
4. Service Voiture

```bash
# Dans chaque répertoire
mvn spring-boot:run
```
# tp-19


## Author

- **Karkachi Mohamed**
