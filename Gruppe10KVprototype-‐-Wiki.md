Velkommen til Gruppe 10's wiki for Kartverket innmeldingssystem! Dette er et webbasert system for innmelding og behandling av kartfeil for Kartverket. Her finner du detaljert dokumentasjon om systemets funksjonalitet, teknisk arkitektur og instruksjoner for oppsett.

## Innholdsfortegnelse
1. [Systemfunksjonalitet](#systemfunksjonalitet)
2. [Teknisk Arkitektur](#teknisk-arkitektur)
3. [Brukerroller og Tilgang](#brukerroller-og-tilgang)
4. [Sikkerhet og Autentisering](#sikkerhet-og-autentisering)
5. [Utvikling og Oppsett](#utvikling-og-oppsett)
6. [Prosjektstruktur](#prosjektstruktur)
6. [API og Integrasjoner](#api-og-integrasjoner)
7. [Interne Endepunkter](#interne-endepunkter)
8. [Databaseoppsett og Struktur](#databaseoppsett-og-struktur)
9. [Prosjekthåndtering](#prosjekthåndtering)
10. [Pågående Utvikling](#pågående-utvikling)
11. [Feilsøking](#feilsøking)
12. [Dokumentasjon av Database](#dokumentasjon-av-database)

---
<br></br>
## Systemfunksjonalitet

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
<br></br>
## Teknisk Arkitektur

### Teknologivalg
#### Backend
- ASP.NET Core 8.0 MVC
- Dapper ORM for hovedfunksjonalitet
- Entity Framework Core for identitetshåndtering
- MariaDB på Azure VM

#### Frontend
- Razor Views
- Leaflet.js for kartintegrasjon
- jQuery 3.6.0
- Custom CSS

#### Infrastruktur
- Docker containerisering
- Azure VM for database

<br></br>
### Design Patterns
Prosjektet implementerer følgende arkitekturmønstre:

#### Hovedmønstre
- **MVC Pattern**: Separasjon av Model-View-Controller
- **Repository Pattern**: Abstraherer datapersistens
- **Service Layer Pattern**: Koordinerer forretningslogikk
- **Dependency Injection**: Løs kobling mellom komponenter

#### Navnekonvensjoner
- Funksjon-først navngiving
- Konsekvente suffikser:
 - Controllers: `[Funksjon]Controller`
 - ViewModels: `[Funksjon]ViewModel`
 - Views: Matcher controller-action navn

<br></br>
### Systemarkitektur

#### Komponentoversikt
<img src="https://github.com/user-attachments/assets/e583596e-b4be-42c5-8a1e-d6b2df55a9aa" alt="komponentoversikt-bilde" width="600"/>

<br></br>
Prosjektet bruker en lagdelt arkitektur med klar separasjon av ansvarsområder:

#### Models (Domenemodeller)
- **PersonModel**: Basismodell for personinformasjon
- **InnmelderModel**: Utvidet personmodell for innmeldere
- **SaksbehandlerModel**: Utvidet personmodell for saksbehandlere
- **InnmeldingModel**: Hovedmodell for kartfeilrapportering
- **Geometri**: Holder geografiske data i GeoJSON-format
- **VurderingModel**: Modell for innmeldingsvalidering

#### Interfaces Layer
 - Kontrakter for repositories og tjenester, sikrer løs kobling mellom lag.

#### Logic Layer  
- **EnumLogic**: Formatering/validering av enum-verdier
- **InnmeldingLogic**: Forretningsregler og validering
- **KommuneAPILogic**: Integrasjon mot Kartverkets API

#### Services
- **InnmeldingService**: Koordinerer operasjoner mellom repositories og domenelogikk.
- **AuthService**: Håndterer autentisering/autorisering

---
<br></br>
## Brukerroller og Tilgang

### Rollestruktur
Systemet har to hovedroller implementert via ASP.NET Identity:
- Innmelder (`UserRoles.Innmelder`)
- Saksbehandler (`UserRoles.Saksbehandler`)

### Tilgangsnivåer

#### Innmelder
- Registrere nye kartfeil med geografisk markering
- GPS-basert kartfeilregistrering
- Se og oppdatere egne innmeldinger
- Bidra med verifisering av andre innmeldinger

#### Saksbehandler
- Full oversikt over alle innmeldinger
- Kartvisning av innmeldte feil
- Endre status og prioritet på saker
- Tildele saker til andre saksbehandlere

#### Gjestebruker (Uautentisert)
- Registrere nye kartfeil med geografisk markering
- GPS-basert kartfeilregistrering

---
<br></br>
## Sikkerhet og Autentisering

#### Autentisering
- ASP.NET Core Identity med MariaDB via Pomelo provider 8.0.2
- Cookie-basert pålogging
- CSRF-beskyttelse via AntiForgeryTokens
- Passordhashing via Identity
- Claims-basert kobling mellom Identity og hoveddatabase via PersonId

#### Autorisering
- Rollebasert via [Authorize]-attributter
- To roller: Innmelder og Saksbehandler  
- PersonId claim kobler mot hoveddatabase
- Støtter gjesteinnmeldinger uten autentisering

#### Validering
- Geometrivalidering:
  - Koordinater innenfor Norge
  - Gyldig GeoJSON format og type
  - Komplette koordinatsett
- Innmeldingsvalidering:
  - Tittel (påkrevd, maks 100 tegn)
  - Beskrivelse (påkrevd)
  - Status og prioritet mot gyldige enum-verdier
  - E-post format for gjesteinnmeldinger

#### Passordkrav:
 - Minimum 6 tegn
 - Krever tall 
 - Krever små bokstaver

#### Validering og Feilhåndtering
- ModelState-validering i controllers
- Forretningsregelvalidering i Logic-laget
- Database constraints via MariaDB
- Custom exceptions for forretningsregler

---
<br></br>
## Utvikling og Oppsett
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

### Installasjonstrinn
1. Klon repositoriet
2. Konfigurer connection strings i appsettings.json
3. Kjør EF migrasjoner for identity database
4. Start Docker container
5. Bygg og kjør applikasjonen

#### Docker-konfigurasjon
Prosjektet bruker Docker Compose for enkel oppstart:

```
services:
  gruppe10kvprototype:
    image: gruppe10kvprototype
    build:
      context: .
      dockerfile: Gruppe10KVprototype/Dockerfile
```

#### Miljøvariabler
Følgende variabler må konfigureres i appsettings.json:
- MariaDbConnection_kartverket: Connection string til hoveddatabase
- MariaDbConnection_login_server: Connection string til identity database

---
<br></br>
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
<br></br>
## API og Integrasjoner
### Kartintegrasjon
Systemet benytter følgende karttjenester fra Kartverket:
- Topografisk hovedkart (WMTS)
- Kommunegrenser (WMS)

#### Kartfunksjonalitet 
- Markering med polygon, linje og punkt
- GPS-sporing for feltregistrering
- Automatisk kommunedeteksjon via koordinater

### Kartverket Karttjenester
#### WMS-tjeneste
 - Kommunegrenser (wms.geonorge.no/skwms1/wms.adm_enheter2)
 - Brukes for administrativ inndeling

#### WMTS-tjeneste
 - Topografisk kart (cache.kartverket.no/v1/wmts/1.0.0/topo/)
 - Hovedkartlag i applikasjonen

---
<br></br>
## Interne Endepunkter
### Innmelder
- Kartfeilregistrering
 - GET/POST: /KartfeilMarkering
 - GET/POST: /KartfeilSkjema
- Innmeldingshåndtering
 - GET: /MineInnmeldinger
 - GET/POST: /OppdatereInnmelding

### Saksbehandler
- Saksbehandling
 - GET/POST: /BehandleInnmeldingSaksB
 - GET: /KartvisningAlleInnmeldingerSaksB
 - GET: /OversiktAlleInnmeldingerSaksB

---
<br></br>
## Databaseoppsett og Struktur

### Sikring av database informasjon
- Applikasjonen bruker for øyeblikket en eksponert secrets.json-fil for lagring av databaseinformasjon
- Databasene som brukes i prosjektet er bare ment for utvikling og testing
- Ved deployering er det lagt til rette for at databaseinformasjonen kan oppdateres, og at *.secrets.json inkluderes i .gitignore for å hindre utilsiktet eksponering.

### Oppsett
#### Hoveddatabase (Dapper)
Krever tilgang til MariaDB instans:
- Kontakt prosjektgruppe for SSH-nøkkel
- Konfigurer connection string i appsettings.json
- Databasen er live

VM KVG10H24 for Dapper:

<img src="https://github.com/user-attachments/assets/b6ca7b6c-2ffb-4e89-8d70-8ad2866386e5" alt="vmDapper" width="600"/>

<br></br>
#### Identity Database (Entity Framework)
Krever følgende oppsett:
- Konfigurer connection string i appsettings.json
- Kjør EF migrasjoner med: dotnet ef database update

VM KartverketInnLoggingVM for Entity Framework/Identity:

<img src="https://github.com/user-attachments/assets/bcfeb5cf-0b38-4b2b-8229-1cb396eb4b29" alt="vmDapper" width="600"/>

---

Fullstendig [Dokumentasjon av Database](#dokumentasjon-av-database) med bilder ligger nederst på denne wiki siden.

---
<br></br>
### Struktur - Hoveddatabase
#### person
 - Primærnøkkel: person_id (auto-increment)
 - Grunnleggende persondata (navn, telefon)
 
#### innmelder/saksbehandler
 - Fremmednøkkel til person
 - Rollespesifikk informasjon
 
#### innmelding
 - Knytter sammen innmelder/saksbehandler
 - Status- og prioritetshåndtering
 - Tidsstempling for sporbarhet
 
#### geometri
 - GeoJSON-data for kartvisning
 - Koblet til innmelding via fremmednøkkel
 
#### vurdering
 - Kvalitetssikring av innmeldinger
 - Type (bekreftelse/avkreftelse)
 - Kommentarfelt

#### Implementasjonsdetaljer
- Dapper 2.1.35 med Repository pattern
- MySqlConnector 2.3.7 for databasetilkobling
- Kjører på Azure VM

<br></br>
### Struktur - Identitetsdatabase (EF Core 8.0.10)
ASP.NET Identity-skjema med custom tabellnavn:
- Users - brukerkontoer
- Roles - innmelder/saksbehandler
- UserRoles - rolle-tilknytninger  
- UserClaims - PersonId-claims

---
<br></br>
## Prosjekthåndtering

### Branching og Versjonskontroll
#### GitHub Flow
- main branch holdes deployable
- Feature branches: [brukernavn]/[feature-beskrivelse]
- Pull Request kreves for all kode
- Code review fra 1-2 teammedlemmer

#### Mergeprosess
1. Opprett feature branch fra main
2. Commit endringer med beskrivende meldinger
3. Push branch og opprett Pull Request
4. Gjennomfør code review
5. Merge til main etter godkjenning

---
<br></br>
## Pågående Utvikling
#### Følgende områder er under aktiv utvikling:
- Implementasjon av omfattende teststrategi
- XML-dokumentasjon på metoder og klasser
- Utvidet logging og feilhåndtering

- Mulighet for å melde inn en feil, deretter registrere bruker og få vist frem tidligere innmeldt sak i "Mine innmeldinger". For øyeblikket kan innmelder kun få opp registrerte innmeldinger på "Mine innmeldinger" dersom de allerede er innlogget og deretter melder inn en feil.
- Drop-down på saksbehandler's behandle innmeldingsside, fungerer ikke optimalt. Verdi på selve innmeldingen oppdateres, men drop-down blir ikke alltid endret i selve behandlingsskjema til saksbehandler etter å ha trykket "Lagre endringer".
- "Velg innmeldertype" er i utvikling og har foreløpig en aktiv feilmelding på plass inntil videre.

---
<br></br>
## Feilsøking
Ved problemer:
- Sjekk at Docker container på database-VM kjører
- Kontakt prosjektgruppe for databaseproblemer og support

---
<br></br>
## Dokumentasjon av Database

### VM KVG10H24 for Dapper:
<img src="https://github.com/user-attachments/assets/d58e9b27-e927-42b3-87a3-4a24c7f7fc38" alt="" width="600" />


<br></br>
### VM KartverketInnLoggingVM Entity Framework/Identity:
<img src="https://github.com/user-attachments/assets/32f9657f-a8a8-4f9c-ad0e-52ae5c2db60b" alt="" width="600" />


<br></br>
### VM KVG10H24 for Dapper:
<img src="https://github.com/user-attachments/assets/b7a5bcc5-1e9e-4ee5-9d62-1963993c0b49" alt="" width="600" />


<br></br>
### VM KartverketInnLoggingVM for Identity:
<img src="https://github.com/user-attachments/assets/5115f96c-0dbb-4c82-b302-430a81dc2581" alt="" width="600" />


<br></br>
### Docker på VM KVG10H24 for Dapper:
<img src="https://github.com/user-attachments/assets/633485f0-4c0f-4cb5-8732-8182b6cbb7fb" alt="" width="600" />


<br></br>
### Docker på VM KartverketInnLoggingVM for Identity:
<img src="https://github.com/user-attachments/assets/7b18cdf7-d7f4-4389-9771-6416d55c5777" alt="" width="600" />


<br></br>
### Kjørende container på VM KVG10H24 for Dapper:
<img src="https://github.com/user-attachments/assets/c85364d1-7166-4102-aecf-c560bc2ebdf8" alt="" width="600" />


<br></br>
### Kjørende container på VM KartverketInnLoggingVM for Identity:
<img src="https://github.com/user-attachments/assets/f678fe5e-690d-4321-ba83-4c936f7be6b5" alt="" width="600" />


<br></br>
### VM KVG10H24 for Dapper med vist MariaDB og database:
<img src="https://github.com/user-attachments/assets/9b864f5e-4b98-4c56-a6ad-df0e1ae5a8e5" alt="" width="600" />


<br></br>
### VM KartverketInnLoggingVM for Dapper med vist MariaBD og database:
<img src="https://github.com/user-attachments/assets/695a8631-d090-45b9-b694-d96ffaa9c5c3" alt="" width="600" />
