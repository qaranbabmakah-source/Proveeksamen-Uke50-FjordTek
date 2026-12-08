# Proveeksamen-Uke50-FjordTek
## Prøveeksamen uke 50 – Web, database, integrasjon og selvstendig drift av FjordTek-servermiljø.

## Sjekkpunkt A – Kort helsesjekk av uke 49-miljøet

Formålet med helsesjekken var å kontrollere at det eksisterende servermiljøet fra uke 49 fortsatt fungerer før jeg begynner med webserver, database og integrasjon.

Jeg brukte det eksisterende miljøet uten å installere tjenester på nytt eller opprette nye brukere.

## Kontroll av IP-adresser på SERVER01

Jeg brukte hostname for å bekrefte servernavnet og ipconfig for å kontrollere nettverksinnstillingene.

Nettverksinnstilling

IP-adresse

Servernavn

SERVER01

Ekstern IP-adresse

192.168.1.104

Intern IP-adresse

172.22.50.1

Subnettmaske

255.255.255.0

Standard gateway

192.168.1.1

Resultat: IP-adressene stemmer med nettverksoppsettet fra uke 49.

## Kontroll av DNS

På CLIENT01 brukte jeg følgende kommandoer:

nslookup server01.fjordtek.test

nslookup fjordtek.test

Begge oppslagene returnerte de forventede IP-adressene. CLIENT01 bruker SERVER01 som DNS-server.

Resultat: DNS fungerer uten timeout, og klienten finner både serveren og domenet.

## Kontroll av innlogging med domenebruker

Jeg logget inn på CLIENT01 med domenebrukeren FJORDTEK\adm02.

Deretter brukte jeg kommandoen whoami for å kontrollere hvilken bruker som var logget inn.

Kommandoen returnerte fjordtek\adm02.

Resultat: Innlogging med domenebruker fungerer som forventet.

## Kontroll av gruppebasert filtilgang

Jeg testet tilgang til den delte mappen:

\\SERVER01.fjordtek.test\Felles

Jeg brukte to forskjellige domenebrukere for å kontrollere tilgangsstyringen.

Bruker

Forventet resultat

Faktisk resultat

adm02

Tilgang tillatt

Tilgang tillatt

support03

Tilgang nektet

Tilgang nektet

Brukeren adm02 fikk tilgang til mappen, mens support03 fikk en melding om manglende tillatelse.

Resultat: Gruppebasert tilgangsstyring fungerer som forventet. Brukere uten nødvendige rettigheter får ikke tilgang til den delte mappen.

## Kontroll av Group Policy

På CLIENT01 åpnet jeg CMD som administrator og brukte kommandoen:

gpresult /r /scope computer

Under Applied Group Policy Objects fant jeg:

GPO-CLIENT01-Sikkerhet

Default Domain Policy

## Resultat: GPO-en fra uke 49 er fortsatt anvendt på CLIENT01.

## Avvik og reparasjoner

Ingen avvik ble funnet under helsesjekken. Det var derfor ikke nødvendig å endre nettverksinnstillinger, brukere, grupper eller Group Policy.

Ingen reparasjoner var nødvendige.

## Konklusjon

Alle fem kontrollpunktene ble gjennomført med forventet resultat.

Helsesjekken viser at grunnmiljøet fra uke 49 fortsatt fungerer. DNS, domenepålogging, gruppebasert filtilgang og sentral administrasjon fungerer som forventet.

Jeg har derfor et fungerende grunnmiljø som jeg kan bygge videre på med webserver, database og integrasjon.

Status: Sjekkpunkt A – Fullført.
