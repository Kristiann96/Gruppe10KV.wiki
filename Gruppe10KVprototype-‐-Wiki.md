Velkommen til Gruppe 10's wiki for Kartverket innmeldingssystem! Dette er et webbasert system for innmelding og behandling av kartfeil for Kartverket. Her finner du detaljert dokumentasjon om systemets funksjonalitet, teknisk arkitektur og instruksjoner for oppsett.

## Table of Contents
1. [Systemfunksjonalitet](#systemfunksjonalitet)
2. [Teknisk Arkitektur](#teknisk-arkitektur)
3. [Brukerroller og Sikkerhet](#brukerroller-og-sikkerhet)
4. [Utvikling og Oppsett](#utvikling-og-oppsett)
5. [API og Integrasjoner](#api-og-integrasjoner)
6. [Databasestruktur](#databasestruktur)
7. [Prosjekthåndtering](#prosjekthåndtering)

---
## Systemfunksjoner

### Kjernefunksjoner for innmeldere
- Registrering av kartfeil med presis geografisk markering
- GPS-basert innmelding av feil i felt
- Bidrag til kvalitetssikring gjennom verifisering av eksisterende innmeldinger
- Oppfølging av egne innmeldinger med statusinnsikt
- Mulighet for både registrerte brukere og gjesteinnmeldinger

### Kjernefunksjoner for saksbehandlere
- Oversikt over alle innmeldinger med filtrering og søk
- Kartvisning av innmeldte feil med kommuneinformasjon
- Prioritering og statusoppdatering av saker
- Delegering av saker mellom saksbehandlere

---
## Brukerroller og Tilgang

### Rollestruktur
Systemet har to hovedroller implementert via ASP.NET Identity:
- Innmelder (`UserRoles.Innmelder`)
- Saksbehandler (`UserRoles.Saksbehandler`)

### Innmelder
Tilgang til:
- Registrere nye kartfeil med geografisk markering
- GPS-basert kartfeilregistrering
- Se og oppdatere egne innmeldinger
- Bidra med verifisering av andre innmeldinger

### Saksbehandler
Tilgang til:
- Full oversikt over alle innmeldinger
- Kartvisning av innmeldte feil
- Endre status og prioritet på saker
- Tildele saker til andre saksbehandlere

### Gjestebruker (Uautentisert)
Begrenset tilgang til:
- Registrere nye kartfeil med geografisk markering
- GPS-basert kartfeilregistrering

---
## Design Patterns
Prosjektet implementerer følgende arkitekturmønstre:

### Hovedmønstre
- **MVC Pattern**: Separasjon av Model-View-Controller
- **Repository Pattern**: Abstraherer datapersistens
(- **Service Layer Pattern**: Koordinerer forretningslogikk)
- **Dependency Injection**: Løs kobling mellom komponenter

### Navnekonvensjoner
- Funksjon-først navngiving
- Konsekvente suffikser:
 - Controllers: `[Funksjon]Controller`
 - ViewModels: `[Funksjon]ViewModel`
 - Views: Matcher controller-action navn

---
## Teknisk Stack

### Backend
- ASP.NET Core 8.0 MVC
- Dapper ORM for hovedfunksjonalitet
- Entity Framework Core for identitetshåndtering
- MariaDB på Azure VM

### Frontend
- Razor Views
- Leaflet.js for kartintegrasjon
- jQuery 3.6.0
- Custom CSS

### Infrastruktur
- Docker containerisering
- Azure VM for database

---
## Kartintegrasjon
Systemet benytter følgende karttjenester fra Kartverket:
- Topografisk hovedkart (WMTS)
- Kommunegrenser (WMS)

Kartfunksjonalitet inkluderer:
- Markering med polygon, linje og punkt
- GPS-sporing for feltregistrering
- Automatisk kommunedeteksjon via koordinater

---
## Systemarkitektur

### Komponentoversikt
<img src="https://github.com/user-attachments/assets/e583596e-b4be-42c5-8a1e-d6b2df55a9aa" alt="komponentoversikt-bilde" width="600"/>

---
Prosjektet bruker en lagdelt arkitektur med klar separasjon av ansvarsområder:

#### Models (Domenemodeller)
- **PersonModel**: Basismodell for personinformasjon
- **InnmelderModel**: Utvidet personmodell for innmeldere
- **SaksbehandlerModel**: Utvidet personmodell for saksbehandlere
- **InnmeldingModel**: Hovedmodell for kartfeilrapportering
- **Geometri**: Holder geografiske data i GeoJSON-format
- **VurderingModel**: Modell for innmeldingsvalidering

#### Interfaces Layer
Kontrakter for repositories og tjenester, sikrer løs kobling mellom lag.

#### Logic Layer  
- **EnumLogic**: Formatering/validering av enum-verdier
- **InnmeldingLogic**: Forretningsregler og validering
- **KommuneAPILogic**: Integrasjon mot Kartverkets API

#### Services
- **InnmeldingService**:Koordinerer operasjoner mellom repositories og domenelogikk.
- **AuthService**: Håndterer autentisering/autorisering

---
## Databasestruktur - Hoveddatabase

### person
 - Primærnøkkel: person_id (auto-increment)
 - Grunnleggende persondata (navn, telefon)
 
### innmelder/saksbehandler
 - Fremmednøkkel til person
 - Rollespesifikk informasjon
 
### innmelding
 - Knytter sammen innmelder/saksbehandler
 - Status- og prioritetshåndtering
 - Tidsstempling for sporbarhet
 
### geometri
 - GeoJSON-data for kartvisning
 - Koblet til innmelding via fremmednøkkel
 
### vurdering
 - Kvalitetssikring av innmeldinger
 - Type (bekreftelse/avkreftelse)
 - Kommentarfelt

### Implementasjonsdetaljer
- Dapper 2.1.35 med Repository pattern
- MySqlConnector 2.3.7 for databasetilkobling
- Kjører på Azure VM

### Identitetsdatabase (EF Core 8.0.10)
ASP.NET Identity-skjema med custom tabellnavn:
- Users - brukerkontoer
- Roles - innmelder/saksbehandler
- UserRoles - rolle-tilknytninger  
- UserClaims - PersonId-claims

---
### Databaseoppsett

#### Hoveddatabase (Dapper)
Krever tilgang til MariaDB instans:
- Kontakt prosjektgruppe for SSH-nøkkel
- Konfigurer connection string i appsettings.json
- Databasen er live

#### Identity Database (Entity Framework)
Krever følgende oppsett:
- Konfigurer connection string i appsettings.json
- Kjør EF migrasjoner med: dotnet ef database update

---
## Autentisering/Autorisering

#### Autentisering
- ASP.NET Core Identity med MariaDB via Pomelo provider 8.0.2
- Cookie-basert pålogging
- Passordkrav:
 - Minimum 6 tegn
 - Krever tall 
 - Krever små bokstaver

#### Autorisering
- Rollebasert via [Authorize]-attributter
- To roller: Innmelder og Saksbehandler  
- PersonId claim kobler mot hoveddatabase
- Støtter gjesteinnmeldinger uten autentisering

#### Sikkerhet
- CSRF-beskyttelse via AntiForgeryTokens
- Passordhashing via Identity
- Geometrivalidering:
  - Koordinater innenfor Norge
  - Gyldig GeoJSON format og type
  - Komplette koordinatsett
- Innmeldingsvalidering:
  - Tittel (påkrevd, maks 100 tegn)
  - Beskrivelse (påkrevd)
  - Status og prioritet mot gyldige enum-verdier
  - E-post format for gjesteinnmeldinger

---
## Oppsett og Installasjon

### Forutsetninger
- .NET 8.0 SDK
- Docker Desktop
- Visual Studio 2022 eller JetBrains Rider
- Mermaid extension (valgfritt - for å se database/dataflyt-diagrammer)
- SSH-nøkkel for databasetilgang

### IDE Oppsett
Prosjektet kan utvikles i:
- Visual Studio 2022
- JetBrains Rider

### Docker-konfigurasjon
Prosjektet bruker Docker Compose for enkel oppstart:

```
services:
  gruppe10kvprototype:
    image: gruppe10kvprototype
    build:
      context: .
      dockerfile: Gruppe10KVprototype/Dockerfile
```

### Installasjonstrinn
1. Klon repositoriet
2. Konfigurer connection strings i appsettings.json
3. Kjør EF migrasjoner for identity database
4. Start Docker container
5. Bygg og kjør applikasjonen

### Mergeprosess
1. Opprett feature branch fra main
2. Commit endringer med beskrivende meldinger
3. Push branch og opprett Pull Request
4. Gjennomfør code review
5. Merge til main etter godkjenning

### Miljøvariabler
Følgende variabler må konfigureres i appsettings.json:
- MariaDbConnection_kartverket: Connection string til hoveddatabase
- MariaDbConnection_login_server: Connection string til identity database

---
## Prosjektstruktur
### Hovedapplikasjon (Gruppe10KVprototype)

```
├── Controllers/
│   ├── HomeControllers/ - Generelle sidevisninger
│   ├── InnmelderControllers/ - Funksjonalitet for innmeldere
│   └── SaksbehandlerControllers/ - Funksjonalitet for innmeldere
├── Views/  - Følger controller-struktur med matchende mappenavn, Viewmodels for hver hovedfunksjon
├── wwwroot/
│   ├── js/maps/ - Leaflet-integrasjon og kartkonfigurasjon
│   └── css/ - Leaflet-integrasjon og kartkonfigurasjon
```

### Arkitekturelle Lag
- **Models**: Domeneobjekter og entiteter
- **ViewModels**: MVC view-spesifikke modeller
- **Interfaces**: Kontrakter for repositories og tjenester
- **DataAccess**: Dapper-implementasjoner og repositories
- **AuthDataAccess**: Identity-implementasjon
- **Logic**: Forretningsregler og validering
- **Services**: Applikasjonstjenester

---
## Branching og Versjonskontroll

### GitHub Flow
- main branch holdes deployable
- Feature branches: [brukernavn]/[feature-beskrivelse]
- Pull Request kreves for all kode
- Code review fra 1-2 teammedlemmer

## API-integrasjoner
#### Kartverket Karttjenester
- **WMS-tjeneste**:
 - Kommunegrenser (wms.geonorge.no/skwms1/wms.adm_enheter2)
 - Brukes for administrativ inndeling
- **WMTS-tjeneste**:
 - Topografisk kart (cache.kartverket.no/v1/wmts/1.0.0/topo/)
 - Hovedkartlag i applikasjonen

---
## Interne Endepunkter

#### Innmelder
- Kartfeilregistrering
 - GET/POST: /KartfeilMarkering
 - GET/POST: /KartfeilSkjema
- Innmeldingshåndtering
 - GET: /MineInnmeldinger
 - GET/POST: /OppdatereInnmelding

#### Saksbehandler
- Saksbehandling
 - GET/POST: /BehandleInnmeldingSaksB
 - GET: /KartvisningAlleInnmeldingerSaksB
 - GET: /OversiktAlleInnmeldingerSaksB


---
## Sikkerhet og Autentisering

- To brukerroller: Innmelder og Saksbehandler
- Passordkrav for bruker:
 - Minimum 6 tegn
 - Krever tall 
 - Krever små bokstaver

- Støtte for gjesteinnmeldinger uten autentisering

- ASP.NET Core Identity med MariaDB via Pomelo provider 8.0.2
- CSRF-beskyttelse via AntiForgeryTokens
- Passordhashing via ASP.NET Core Identity
- Rollebasert autorisering via [Authorize]-attributter
- Claims-basert kobling mellom Identity og hoveddatabase via PersonId

### Valideringsregler
- Geometrivalidering:
  - Koordinater innenfor Norge
  - Gyldig GeoJSON format og type
  - Komplette koordinatsett

- Innmeldingsvalidering:
  - Tittel (maks 100 tegn)
  - Beskrivelse (påkrevd)
  - Status- og prioritetsvalidering mot gyldige enum-verdier
  - E-postformatvalidering

### Validering og Feilhåndtering
- ModelState-validering i controllers
- Forretningsregelvalidering i Logic-laget
- Database constraints via MariaDB
- Custom exceptions for forretningsregler

---
## Pågående Utvikling
#### Følgende områder er under aktiv utvikling:
- Implementasjon av omfattende teststrategi
- XML-dokumentasjon på metoder og klasser
- Utvidet logging og feilhåndtering

---
## Feilsøking
Ved problemer:
- Sjekk at Docker container på database-VM kjører
- Kontakt prosjektgruppe for databaseproblemer og support