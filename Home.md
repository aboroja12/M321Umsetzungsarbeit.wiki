# Entwicklung von Microservices für die Shop-Anwendung


***

**Team:** Andrej, Gentian


***

## Übersicht:

In diesem Projekt wird eine moderne Shop-Anwendung entwickelt, die auf einer Microservices-Architektur basiert. Ziel ist es, grundlegende Funktionen für den Online-Einkauf bereitzustellen und dabei zentrale Microservices-Patterns sowie bewährte Praktiken anschaulich umzusetzen.


***

## Systemarichtektur:

![image](https://github.com/user-attachments/assets/4fe8257b-ea56-4f8c-8214-a18953eb1e2e)



***

## Architektur und Komponenten der Shop-Anwendung

### Frontend

**Single Page Application (SPA):** Entwickelt mit React, um eine dynamische und benutzerfreundliche Oberfläche zu bieten.

**Responsive Design:** Optimiert für verschiedene Endgeräte, einschliesslich Desktop, Tablet und Smartphone.

**API-Kommunikation:** Der Austausch von Daten erfolgt ausschliesslich über das API Gateway.

### Backend Services

**API Gateway**

Zentraler Einstiegspunkt für alle Anfragen der Clients.
Weiterleitung der Anfragen an die entsprechenden Microservices.
Unterstützung von Circuit Breaker Patterns zur Erhöhung der Systemstabilität.
Load Balancing und Transformation von Anfragen und Antworten.

**Service Discovery (Eureka)**

Automatische Registrierung von Microservices.
Überwachung der Verfügbarkeit der Services (Health Checking).
Unterstützung von dynamischem Load Balancing und Service Discovery.

**Auth Service**

Verwaltung der Benutzerauthentifizierung.
Generierung und Validierung von JWT-Tokens.
Rollenbasierte Zugriffskontrolle.
Integration mit dem API Gateway zur Authorisierung von Anfragen.

**Core Services**

User Service: Verwaltung von Benutzerkonten, Profilen und Adressen.
Product Service: Management des Produktkatalogs, Produktsuche, Kategorienverwaltung und Preismanagement.
Cart Service: Verwaltung des Warenkorbs, temporäre Datenspeicherung und Berechnung von Preisen.
Order Service: Bearbeitung von Bestellungen, Verwaltung des Bestellstatus und Bereitstellung einer Bestellhistorie.


***

## Infrastruktur

**Datenbank**

Eine zentrale MySQL-Datenbank dient als Datenspeicher für alle Services.
Separate Schemas für jeden Service gewährleisten eine logische Trennung.
Konsistente Datenhaltung über die gesamte Plattform.

**Message Bus**

Verwendung von Apache Kafka zur Unterstützung einer Event-Driven Architecture.
Ermöglicht asynchrone Kommunikation zwischen den Microservices.
Nutzung von Event Sourcing zur Nachverfolgbarkeit wichtiger Geschäftsprozesse.


***

## Technologie Stack

**Frontend**

React.js TypeScript Tailwind CSS


**Backend**

Spring Boot Spring Cloud Spring Data JPA Spring Security


**Infrastruktur**

Docker & Docker Compose MySQL Apache Kafka Eureka Server Spring Cloud Gateway


**Entwicklungsprozess**

Git für Versionskontrolle GitLab für CI/CD Wöchentliche Iterationen Regelmäßige Code Reviews Dokumentation im Wiki

***

## Entities

Folgende Entities haben wir für unsere Applikation definiert:

- **User**:
  - id
  - username
  - password
  - role
- **Product**:
  - id
  - name
  - description
  - price
  - stock
- **Order**:
  - id
  - user_id
  - product_id
  - quantity
  - total_price
  - order_date
- **CartItem**:
  - id
  - product_id
  - quantity
- **Order**
  - id
  - user_id
  - product_id
  - quantity
  - total_price
  - order_date

***

## Fazit
Wir haben erfolgreich eine Microservice-Architektur entwickelt, bei der alles reibungslos funktioniert hat. Die Zusammenarbeit war effizient und harmonisch, wodurch wir die einzelnen Dienste erfolgreich implementieren konnten. Bei auftretenden Fragen haben wir uns gegenseitig unterstützt und rasch Lösungen gefunden. Das Projekt war gut überschaubar, und wir haben die Anforderungen systematisch und Schritt für Schritt umgesetzt. Insgesamt sind wir mit dem Ergebnis sehr zufrieden und wir denken, dass wir das Projekt erfolgreich umgesetzt haben.
