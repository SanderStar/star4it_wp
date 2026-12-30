# Ruimte Reservering WordPress Plugin

Deze plugin biedt een compleet systeem voor het beheren van ruimtes, personen en reserveringen, inclusief iCal-export en conflict-detectie.

## Functies
- Beheer ruimtes, personen en reserveringen via custom admin pagina's
- Het reserveringenoverzicht toont de Agenda per reservering
- Telefoonnummer bij personen
- iCal export via `/ruimte-reservering.ics`
- Frontend reserveringsformulier (shortcode `[ruimte_reservering_form]`)
- Conflict-detectie bij reserveringen

## Installatie
1. Maak vanuit de hoofdmap van de repository een zip van de volledige map `ruimte-reservering`, niet alleen van de inhoud. De zip moet beginnen met:
   ```text
   ruimte-reservering/
     ruimte_reservering.php
     includes/
   ```
   Upload de zip via het WordPress admin plugin scherm. Kies bij een bestaande installatie voor het vervangen van de huidige versie.
2. Activeer de plugin.
3. Gebruik het menu "Ruimte Reservering" in de admin voor beheer.
4. Voeg het reserveringsformulier toe aan een pagina met de shortcode `[ruimte_reservering_form]`.

## iCal Export
De iCal-feed is beschikbaar op: `https://jouwdomein.nl/ruimte-reservering.ics`

Reserveringstijden worden geïnterpreteerd in de tijdzone van WordPress (Instellingen > Algemeen) en in UTC geëxporteerd.

Elke reservering kan een optionele waarde voor **Agenda** krijgen. Filter de iCal-feed op een exacte Agenda-waarde met de `agenda`-parameter, bijvoorbeeld:

`https://jouwdomein.nl/ruimte-reservering.ics?agenda=Team%20A`

Zonder deze parameter bevat de feed reserveringen uit alle agenda's.

Je kunt de iCal-feed rechtstreeks in Donkey Mobile gebruiken door de feed-URL daar als agenda toe te voegen. Gebruik hiervoor de URL zonder filter, of de URL met `agenda`-parameter om alleen reserveringen uit een specifieke agenda te tonen.

### Voorbeeldconfiguratie in Donkey Mobile

Voeg de iCal-feed toe als externe agenda. In dit voorbeeld is de feed gefilterd op de agenda `Lichtbron`.

![Voorbeeld van de iCal-feed als gekoppelde agenda in Donkey Mobile](donkey-mobile-agenda.png)

## Ondersteuning
Voor vragen of problemen, neem contact op met de ontwikkelaar.
