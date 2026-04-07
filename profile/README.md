# MeisterPlan Platform

MeisterPlan ist in diesem Workspace als plattformübergreifendes Multi-Repo-Setup organisiert. Das System besteht aus einem React-Frontend, einem TypeScript-Gateway als zentralem Einstiegspunkt sowie mehreren fachlich getrennten Backend-Services für Kunden, Produkte und Lagerbestand.

Diese README ist bewusst als zentrale Übersicht formuliert. Sie eignet sich sowohl als Einstieg für neue Entwickler als auch als Grundlage für eine GitHub-Organizationsseite, auf der mehrere Repositories gemeinsam präsentiert werden.

## Überblick

- Frontend für Bedienung, Navigation und REST-Integration
- API-Gateway für Routing, Orchestrierung und serviceübergreifende Schnittstellen
- Customers Service für Business-Kunden-Verwaltung
- Products Service für Produktverwaltung
- Inventory Service für Lager- und Bestandsverwaltung
- Event-getriebene Synchronisation zwischen Produkt- und Lagerdomäne

## Architektur auf einen Blick

```text
Browser
  |
  v
Frontend (React + Vite)
  |
  v
Gateway (Node.js + Express + TypeScript)
  |-----------------------------> Customers Service (Node.js + Prisma + PostgreSQL)
  |-----------------------------> Products Service (Spring Boot + PostgreSQL)
  |-----------------------------> Inventory Service (ASP.NET Core + PostgreSQL)
  |
  +--> Event Bus im Gateway
         |
         +--> InventorySyncHandler reagiert auf Produkt-Events
```

Der typische Request-Flow läuft vom Frontend zum Gateway und von dort zu den jeweiligen Fachservices. Für Produktänderungen existiert zusätzlich ein eventbasierter Pfad: Das Gateway emittiert bei Produktoperationen Events und stößt darüber die Synchronisation des Inventory Service an.

## Repository-Landkarte

| Bereich           | Pfad                                                     | Aufgabe                                                   | Stack                                    | Standard-Port |
| ----------------- | -------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------- | ------------- |
| Frontend          | [frontend](frontend)                                     | Benutzeroberfläche, Navigation, Formulare, API-Anbindung  | React 18, TypeScript, Vite, Tailwind     | 5173          |
| Gateway           | [gateway](gateway)                                       | API-Einstiegspunkt, Routing, Orchestrierung, Event-System | Node.js, Express 5, TypeScript, Jest     | 3000          |
| Customers Service | [services/customers-service](services/customers-service) | Business-Kunden CRUD und Persistenz                       | Node.js, Express, Prisma, PostgreSQL     | 3001          |
| Products Service  | [services/products-service](services/products-service)   | Produktverwaltung und Katalogdaten                        | Spring Boot, Java 21, Flyway, PostgreSQL | 8080          |
| Inventory Service | [services/inventory-service](services/inventory-service) | Lagerbestand, Artikelmengen, Lagerorte                    | ASP.NET Core 8, EF Core, PostgreSQL      | 8081          |

## Workspace-Struktur

```text
frontend/
gateway/
services/
  customers-service/
  products-service/
  inventory-service/
```

Der Workspace wirkt wie ein Monorepo, technisch sind die Bestandteile aber als eigenständige Repositories beziehungsweise separat betreibbare Services angelegt. Das ist für eine Organisation sinnvoll, in der Teams Services unabhängig versionieren, deployen und dokumentieren.

## Komponenten im Detail

### Frontend

Das Frontend ist eine moderne Single-Page-Anwendung auf Basis von React, Vite und TypeScript. Die Anwendung ist modular aufgebaut und trennt Komponenten, Features, Hooks, Layouts, Seiten, Services und Konfiguration klar voneinander.

Wichtige Merkmale:

- zentrales Routing über [frontend/src/router/AppRouter.tsx](frontend/src/router/AppRouter.tsx)
- zentrale API-Konfiguration über [frontend/src/config/apiConfig.ts](frontend/src/config/apiConfig.ts)
- UI- und Feature-Struktur für Produkte, Kunden, Inventar und Authentifizierung
- Tailwind CSS für konsistentes Styling und schnelle UI-Iteration

Das Frontend spricht standardmäßig direkt das Gateway unter Port 3000 an und erwartet dort die aggregierten REST-Endpunkte.

### Gateway

Das Gateway ist die zentrale Integrationsschicht der Plattform. Es bündelt HTTP-Zugriffe auf nachgelagerte Services und implementiert zusätzlich eine eventgetriebene Orchestrierung für produktbezogene Bestandsprozesse.

Wichtige Merkmale:

- Express-basierter API-Einstiegspunkt
- zentrale Konfiguration der Downstream-Services in [gateway/src/config/env.ts](gateway/src/config/env.ts)
- Route-Registrierung und Middleware-Zusammensetzung in [gateway/src/App.ts](gateway/src/App.ts)
- ServiceEventBus als zentrales Event-Backbone
- InventorySyncHandler zur automatischen Reaktion auf Produkt-Events
- Jest- und Supertest-basierte Testabdeckung für App, Routes, Services, Events und Integrationspfade

Das Gateway bildet den technischen Knotenpunkt zwischen Frontend und Fachservices. Es ist damit die richtige Stelle für spätere Themen wie Authentifizierung, Policies, Observability, API-Versionierung oder Tenant-spezifisches Routing.

### Customers Service

Der Customers Service verwaltet Business-Kunden und nutzt Prisma ORM gegen PostgreSQL. Er ist klassisch als REST-Service mit Controller-, Service-, Validator- und Datenbankschicht aufgebaut.

Wichtige Merkmale:

- CRUD-Endpunkte für Business-Kunden
- Prisma-Schema für relationale Persistenz
- Docker-Setup inklusive Datenbank
- Render-Deployment bereits vorbereitet

Der Service ist aktuell die dedizierte Quelle für Kundendaten und lässt sich unabhängig von den übrigen Services deployen.

### Products Service

Der Products Service ist ein Spring-Boot-basierter Microservice für Produktdaten. Er nutzt eine mehrschichtige Architektur mit klarer Trennung von API-, Application-, Domain- und Persistence-Layer.

Wichtige Merkmale:

- Java 21 als Laufzeitbasis
- Spring Boot Web, JPA, Actuator und Flyway
- PostgreSQL als Persistenzschicht
- Docker-Compose-Setup mit Health-Checks

Produkte bilden in der aktuellen Plattform einen zentralen Auslöser für nachgelagerte Prozesse. Deshalb ist dieser Service fachlich eng mit dem eventgetriebenen Verhalten im Gateway gekoppelt, ohne direkt mit dem Inventory Service verdrahtet zu sein.

### Inventory Service

Der Inventory Service ist ein ASP.NET-Core-Service zur Verwaltung von Lagerbeständen. Er nutzt EF Core mit PostgreSQL und bringt Swagger-Support, Retry-Logik beim Datenbankstart und Containerisierung bereits mit.

Wichtige Merkmale:

- CRUD-API für Lagerartikel
- automatische Datenbankinitialisierung beim Start
- Retry-Logik für robuste Verbindungsaufnahme
- Swagger UI im Development-Modus
- Docker-Compose- und Kubernetes-Bezug in der Dokumentation

Der Service eignet sich als Grundlage für spätere Erweiterungen wie Reservierungen, Wareneingänge, Umbuchungen oder Bestandsbewertung.

## Kommunikationsmodell

### 1. Synchrone REST-Kommunikation

Das Frontend kommuniziert mit dem Gateway, das Anfragen an die jeweiligen Backend-Services weiterleitet. Dadurch bleibt die Client-Seite von serviceinternen URLs, Datenformaten und Orchestrierungsdetails entkoppelt.

Standardmäßig werden folgende Schnittstellen verwendet:

- Frontend -> Gateway: http://localhost:3000
- Gateway -> Customers Service: http://localhost:3001/api/business-customers
- Gateway -> Products Service: http://localhost:8080/api/products
- Gateway -> Inventory Service: http://localhost:8081/api/inventory

### 2. Event-getriebener Produkt-zu-Inventar-Flow

Das Gateway implementiert zusätzlich einen internen Event-Flow:

1. Ein Produkt wird über die Products-Route angelegt, aktualisiert oder gelöscht.
2. Das Gateway emittiert ein typisiertes Event über den ServiceEventBus.
3. Der InventorySyncHandler reagiert auf dieses Event.
4. Der Inventory Service wird automatisiert nachgezogen.

Diese Architektur reduziert direkte Kopplung zwischen Services und schafft eine gute Basis für spätere Erweiterungen wie Notifications, Audit-Logging, Outbox-Pattern oder asynchrone Message-Broker.

## Technologien

### Frontend

- React 18
- TypeScript
- Vite
- Tailwind CSS
- React Router

### Backend und Services

- Node.js und Express
- Prisma ORM
- PostgreSQL
- Spring Boot und Flyway
- ASP.NET Core 8 und Entity Framework Core

### Qualität und Betrieb

- Jest und Supertest im Gateway
- Docker und Docker Compose
- Swagger für Inventory API
- Event-driven Architektur im Gateway

## Lokale Entwicklung

### Voraussetzungen

- Node.js ab Version 18
- npm
- Docker und Docker Compose
- Java 21 für den Products Service
- .NET 8 SDK für den Inventory Service bei lokalem Start ohne Docker
- PostgreSQL nur dann lokal notwendig, wenn Services nicht containerisiert betrieben werden

### Empfohlene Startreihenfolge

1. Customers Service starten
2. Products Service starten
3. Inventory Service starten
4. Gateway starten
5. Frontend starten

Damit ist sichergestellt, dass das Gateway beim Start erreichbare Downstream-Ziele hat und das Frontend auf eine funktionsfähige API trifft.

## Schnellstart pro Repository

### Frontend

```bash
cd frontend
npm install
npm run dev
```

### Gateway

```bash
cd gateway
npm install
npm run dev
```

### Customers Service

```bash
cd services/customers-service
npm install
npx prisma generate
npm run dev
```

Für den containerisierten Start liegt zusätzlich [services/customers-service/docker-compose.yaml](services/customers-service/docker-compose.yaml) vor.

### Products Service

```bash
cd services/products-service
docker compose up --build
```

Alternativ lokal über Gradle beziehungsweise Spring Boot, sofern Java-Toolchain und PostgreSQL vorhanden sind.

### Inventory Service

```bash
cd services/inventory-service
docker compose up --build
```

Alternativ lokal über dotnet run, sofern .NET SDK und PostgreSQL vorhanden sind.

## Ports und Infrastruktur

| Komponente           | Port | Zweck                           |
| -------------------- | ---- | ------------------------------- |
| Frontend             | 5173 | Vite Dev Server                 |
| Gateway              | 3000 | Zentrale API für das Frontend   |
| Customers Service    | 3001 | Kunden-API                      |
| Products Service     | 8080 | Produkt-API                     |
| Inventory Service    | 8081 | Lager-API                       |
| Customers PostgreSQL | 5432 | Datenbank für Customers Service |
| Products PostgreSQL  | 5433 | Datenbank für Products Service  |
| Inventory PostgreSQL | 5434 | Datenbank für Inventory Service |

## Testing und Qualitätssicherung

Der aktuell ausgebauteste Testbereich liegt im Gateway. Dort existieren Unit- und Integrationstests für Routing, Services, Event-Handling und serviceübergreifende Workflows.

Wichtige Qualitätsthemen im Workspace:

- typisierte Konfiguration im Gateway
- klare Servicegrenzen pro Domäne
- dokumentierte Event-Architektur
- containerisierte lokale Laufzeitumgebungen
- vorhandene Testdokumentation im Gateway mit bekannten Randfällen bei CORS- und Router-Erwartungen

## Dokumentation im Projekt

Für tiefergehende Details lohnt sich der Einstieg über die vorhandenen projektspezifischen Dokumente:

- [frontend/README.md](frontend/README.md)
- [gateway/README.md](gateway/README.md)
- [gateway/TEST_DOCUMENTATION.md](gateway/TEST_DOCUMENTATION.md)
- [gateway/docs/EVENT_DRIVEN_ARCHITECTURE.md](gateway/docs/EVENT_DRIVEN_ARCHITECTURE.md)
- [gateway/docs/HYBRID_ARCHITECTURE.md](gateway/docs/HYBRID_ARCHITECTURE.md)
- [services/customers-service/README.md](services/customers-service/README.md)
- [services/products-service/README.md](services/products-service/README.md)
- [services/inventory-service/README.md](services/inventory-service/README.md)
- [services/inventory-service/API-Documentation.md](services/inventory-service/API-Documentation.md)

## Geeignet für GitHub Organization Profile

Diese zentrale README ist so aufgebaut, dass sie nicht nur ein einzelnes Repository erklärt, sondern die Gesamtplattform. Für eine GitHub-Organisation ist das sinnvoll, weil dort nicht die Details eines einzelnen Services im Vordergrund stehen, sondern:

- welche Repositories zusammengehören
- welche Rolle jedes Repository in der Plattform spielt
- wie Entwickler lokal starten
- wie die Services miteinander kommunizieren
- wo weiterführende Dokumentation liegt

Wenn du diese Plattform in einer GitHub-Organisation präsentierst, kannst du diese README direkt als organisationsweite Einstiegserklärung verwenden oder als Basis für ein Profil-README der Organisation ausbauen.

## Strategische Ausrichtung

Die vorhandenen Architektur-Dokumente zeigen, dass das Projekt nicht nur als lokales Entwicklungssetup gedacht ist, sondern perspektivisch auch für hybride Betriebsmodelle vorbereitet wird:

- SaaS-Betrieb
- On-Premise-Installation
- Private-Cloud-Szenarien
- spätere Trennung von Core-Logik und deployment-spezifischen Komponenten

Damit ist MeisterPlan nicht nur ein Satz einzelner CRUD-Services, sondern bereits als ausbaufähige Plattform mit Organisations- und Produktpotenzial angelegt.

## Zusammenfassung

MeisterPlan ist eine modular aufgebaute Plattform mit klar getrennten Zuständigkeiten pro Domäne. Das Frontend bleibt über das Gateway von den Backend-Details entkoppelt, während das Gateway zusätzlich erste eventgetriebene Integrationslogik bereitstellt. Die aktuelle Struktur ist gut geeignet für eine Organisation mit mehreren Repositories, unabhängigen Services und schrittweiser Professionalisierung in Richtung skalierbarer Produktplattform.
