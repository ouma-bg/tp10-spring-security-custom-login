# TP10 - Formulaire de connexion personnalise

Projet Spring Boot qui montre un formulaire de connexion personnalise avec Spring Security.

## Technologies

- Java 17
- Spring Boot 3.2.0
- Spring Web
- Spring Security
- Thymeleaf
- Maven

## Lancer le projet

```bash
mvn clean spring-boot:run
```

L'application demarre sur:

```text
http://localhost:8080
```

## Authentification

Comptes de test definis en memoire:

| Username | Password | Role |
| --- | --- | --- |
| admin | 1234 | ADMIN |
| user | 1111 | USER |

## Endpoints

| Methode | URL | Acces |
| --- | --- | --- |
| GET | `/login` | Public |
| POST | `/authenticate` | Traitement du login |
| GET | `/home` | Authentifie |
| GET | `/user/dashboard` | USER ou ADMIN |
| GET | `/admin/dashboard` | ADMIN |
| POST | `/logout` | Authentifie |

## Verification

```bash
mvn clean test
```
