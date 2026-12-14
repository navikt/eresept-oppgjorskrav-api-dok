# Eresept oppgjørskontroll API

**(Dette er dokumentasjon for et API som skal overta for dagens ebXML-baserte løsning – det er ikke et ferdig produkt for allmenn bruk.)**

API-et brukes av apotek og bandasjister for innsending av oppgjørskrav og rapportering av egenandeler til Helfo.
Innsending skjer gjennom en oppgjørskravsmelding (M18) via en HTTP POST-request. API-et gir også mulighet til å hente status, hente M22, M23 og vedtaksbrev, og kontrollere om utleverer har avtale om direkteoppgjølr med Helfo.

## Forutsetninger

For å kunne bruke API-et må helseaktøren være registrert hos Helfo med gyldig direkteoppgjørsavtale for innsending av oppgjørskrav.

Se [direkteoppgjørsavtale for apotek](https://www.helfo.no/Apotek/slik-inngar-eller-endrer-apotek-avtale-om-direkteoppgjor) og
[direkteoppgjøsravtalle for bandasjist](https://www.helfo.no/Bandasjist/slik-inngar-eller-endrer-bandasjist-avtale-om-direkte-oppgjor)
for mer informasjon om inngåelse av avtale.

### Apotek og bandasjister autentiseres via HelseID.
Det forventes at vi finner utleverers organisasjonsnummer som et claim i HelseID-tokenet (`helseid://claims/client/claims/orgnr_child`, eller 
`helseid://claims/client/claims/orgnr_parent` dersom `helseid://claims/client/claims/orgnr_child` ikke er satt), 
og at dette samsvarer med organisasjonsnummeret som er oppgitt i
`/mh:MsgHead/mh:MsgInfo/mh:Sender/mh:Organisation/mh:Ident[mh:TypeId/@V='LOK']/mh:Id/text()`, eller 
`/mh:MsgHead/mh:MsgInfo/mh:Sender/mh:Organisation/mh:Ident[mh:TypeId/@V='ENH']/mh:Id/text()` dersom 
`/mh:MsgHead/mh:MsgInfo/mh:Sender/mh:Organisation/mh:Ident[mh:TypeId/@V='LOK']/mh:Id/text()` ikke er angitt.

Selve innsendingen skjer ved å sende en M18 kryptert med Eresepts offentlige nøkkel.
Etter innsending kan krav følges opp ved å hente status og kontrollresultater.

## API-endepunkter

| Navn                                                                       | Path                             | Scope                        | Audience         | Type       | Beskrivelse                                                              |
|----------------------------------------------------------------------------|----------------------------------|------------------------------|------------------|------------|--------------------------------------------------------------------------|
| [Test av utleverer](ping.md)                                               | /oppgjorskrav/ping               | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/TEXT   | Svarer med pong om utleverer er autorisert for å sende inn oppgjørskrav. |
| [Hent Eresept Public Json Web Key - JWK](jwk.md)                           | /oppgjorskrav/jwk                | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/JSON   | Returnerer eresepts offentlige krypteringsnøkkel (JWK).                  |
| [Hent status for innsendt oppgjørskrav](status.md)                         | /oppgjorskrav/status             | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/JSON   | Returnerer status for et eller flere krav.                               |
| [Hent vedtaksbrev for innsendt oppgjørskrav](vedtaksbrev.md)               | /oppgjorskrav/vedtaksbrev        | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/PDF    | Returnerer vedtaksbrev for et enkelt krav.                               |
| [Send inn oppgjørskrav (M18)](m18.md)                                      | /oppgjorskrav/m18                | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | POST/JWE   | Innsending av M18.                                                       |
| [Hent M22 for innsendt oppgjørskrav](m22.md)                               | /oppgjorskrav/m22                | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/XML    | Returnerer M22 for et enkelt krav.                                       |
| [Hent M23 for innsendt oppgjørskrav](m23.md)                               | /oppgjorskrav/m23                | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/XML    | Returnerer M23 for et enkelt krav.                                       |
| [Validering av oppgjørskrav iht JSON schema](validate.md)                  | /oppgjorskrav/validate           | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | POST/JWE   | Validering av oppgjørskrav (JSON)                                        |
| [Hent oppgjørskrav JSON schema](schema.md)                                 | /oppgjorskrav/schema             | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/JSON   | Returnerer oppgjørskrav JSON schema                                      |
| [Send inn oppgjørskrav (JSON)](oppgjorskrav.md)                            | /oppgjorskrav/oppgjorskrav       | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | POST/JWE   | Innsending av oppgjørskrav                                               |
| [Hent oppgjørsresultat for innsendt oppgjørskrav](oppgjorsresultat.md)     | /oppgjorskrav/oppgjorsresultat   | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/JSON   | Returnerer Oppgjorsresultat for et enkelt krav.                          |
| [Hent oppgjørsutbetaling for innsendt oppgjørskrav](oppgjorsutbetaling.md) | /oppgjorskrav/oppgjorsutbetaling | hdir:eresept-ok/oppgjorskrav | hdir:eresept-ok  | GET/JSON   | Returnerer Oppgjorsrutbetaling for et enkelt krav.                       |
| [Hent takster](../takst/takst.md)                                                   | /takst/takster                   | hdir:eresept-ok/takst        | hdir:eresept-ok  | GET/JSON   | Returnerer takster, kun for apotek.                                      |

### Typer endepunkt

| Type         | Beskrivelse                                                                                                                                                                                                 |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **POST/JWE** | HTTP POST der request-body er kryptert som JWE. Responsen returneres som ukryptert JSON. Der payload ikke er av type JSON vil innholdet base64 enkodes før kryptering og base64 dekodes etter dekryptering. |
| **GET/JSON** | HTTP GET som returnerer ukryptert JSON.                                                                                                                                                                     |
| **GET/XML**  | HTTP GET som returnerer ukryptert XML.                                                                                                                                                                      |
| **GET/PDF**  | HTTP GET som returnerer ukryptert PDF.                                                                                                                                                                      |
| **GET/TEXT** | HTTP GET som returnerer ukryptert tekst                                                                                                                                                                     |

*(Ukryptert betyr at dataene kun er sikret med HTTPS, ikke innholdskryptert.)*

## Autentisering og autorisasjon

### HelseID

Foretrukket autentiseringsmekansime.

Mer informasjon:
[HelseID – NHN utviklerportal](https://utviklerportal.nhn.no/informasjonstjenester/helseid/)

For APIet brukes HelseID scope **hdir:eresept-ok/oppgjorskrav**

#### Algoritmer

Vi støtter ikke RS-algoritmene (RS256, RS384 og RS512) i DPoP beviset og heller ikke i HelseID token
(HelseID slutter å støtte dem i januar 2027).
PS256, PS384 eller PS512 kan benyttes i stedet.

#### Organisasjonsnumre
APIet krever organisasjonsnummer, hovedenhet og eventuell underenhet. 
Se [organisasjonsnumre](https://utviklerportal.nhn.no/informasjonstjenester/helseid/bruksmoenstre-og-eksempelkode/bruk-av-helseid/docs/tekniske-mekanismer/organisasjonsnumre_no_nbmd) 
for hvordan man kan få dette inkludert i tokenet.

Dersom både `helseid://claims/client/claims/orgnr_parent` og `helseid://claims/client/claims/orgnr_child` 
claimene finnes i tokene gjøres det oppslag mot Enhetsregisteret for å sjekke at `child` 
organisasjonsnummeret faktisk er en underenhet til `parent`. Om det ikke er tilfelle avvises kallet med 451.
Dersom `helseid://claims/client/claims/orgnr_child` claim ikke er tilstede gjøres ingen oppslag. Et token uten
`helseid://claims/client/claims/orgnr_parent` claim gir ikke mening og vil bli avvist.

#### Generelle feilstatuser

| Status | Response | Forklaring                                                                                          |
|--------|----------|-----------------------------------------------------------------------------------------------------|
| 401    |          | Feil under autentisering                                         |
| 403    |          | Forbidden |
| 451    |          | Direkteoppgjørsavtale er ikke på plass                                                              |

> **Note**
>
> Oppslagene mot Enhetsregisteret gjøres også i test-miljøet. 
> Testmiljøet til Enhetsregisteret inneholder ikke reelle organisasjonsnummer.

## Kryptering av helseopplysninger

Endepunkter av typen **POST/JWE** krever ende-til-ende-kryptering med JSON Web Encryption (JWE).
Dataene må krypteres med eresepts offentlige nøkkel før innsending.

Dette er et ekstra sikkerhetstiltak på grunn av mengden sensitive helseopplysninger som behandles.

Mer informasjon:
[JWE-kryptering av POST-requests (POST/JWE)](jwe_ende_til_ende_kryptering.md)

## Miljøer

| Miljø | KUHR Krav API URL                                                                      | Maskinporten                                                                                                                               | HelseID                                                                                                                              |
| ----- |----------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| DEV   | [https://teameresept-gw.ekstern.dev.nav.no](https://teameresept-gw.ekstern.dev.nav.no) | [https://test.maskinporten.no/.well-known/oauth-authorization-server](https://test.maskinporten.no/.well-known/oauth-authorization-server) | [https://helseid-sts.test.nhn.no/.well-known/openid-configuration](https://helseid-sts.test.nhn.no/.well-known/openid-configuration) |
| PROD  | [https://teameresept-gw.nav.no](https://teameresept-gw.nav.no)                         | [https://maskinporten.no/.well-known/oauth-authorization-server](https://maskinporten.no/.well-known/oauth-authorization-server)           | [https://helseid-sts.nhn.no/.well-known/openid-configuration](https://helseid-sts.nhn.no/.well-known/openid-configuration)           |


## Versjonering

Header `x-api-version` brukes for å angi versjon dersom endringer gjør at det blir nødvendig å skille på versjoner.
Gyldige versjoner er `1.0` og `2.0`.

## OpenAPI-spesifikasjon

*(lenke kommer kanskje)*


## Endringslogg

Det føres en endringslogg for dokumentasjonen til API-et for å kunne følge oppdateringer:
[Endringslogg](endringslogg.md)

