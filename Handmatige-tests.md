# Accessibility Review

What is read by a screen reader?

* Link: *NO ACCESSIBLE NAME*
* Link: Bezoek ons nu
* Link: Bezoek ons nu
* Link: Bezoek ons nu
* Link: @carwashvolendam
* Link: *NO ACCESSIBLE NAME*
* Link: *NO ACCESSIBLE NAME*
* Link: *NO ACCESSIBLE NAME*
* Link: facebook
* Link: instagram
* Link: info@carwashvolendam.nl
* Link: Privacyverklaring

## Toetsenbord Navigatie Test
**Resultaten:**
- **Navigatie:** Alle interactieve elementen zijn toegankelijk via het toetsenbord.
- **Focusring:** De meeste elementen hebben een duidelijke focusring, maar enkele links zonder tekst zoals “NO ACCESSIBLE NAME” vertonen geen focusring.
- **Activering:** Alle knoppen en links zijn correct te activeren met de Enter-toets.

**Verbetering:**
- Voeg focusring toe aan elementen zonder tekst om de zichtbaarheid te verbeteren.

## Screen Reader Test (VoiceOver)
**Resultaten:**
- **Navigatie:** Alle links en knoppen zijn toegankelijk, maar enkele links zonder tekst worden aangegeven als "link" zonder verdere uitleg.
- **Headings:** Headings worden correct voorgelezen, maar er worden wel readings overgeslagen.
- **Aria-labels:** Links met `aria-labels` worden correct aangekondigd door VoiceOver. Elementen zonder aria-labels zijn problematisch.

**Verbetering:**
- Zorg ervoor dat alle links een toegankelijke naam hebben door aria-labels toe te voegen.
- Zet de headings op volgorde van `H1` naar `H2` naar `H3 `enz.

## Interactive Elements, Headings, and Landmarks Test
**Resultaten:**
- **Headings:** Headings zijn goed gestructureerd, maar op de pagina ontbreekt er een juiste volgorde van de heading.
- **Landmarks:** De pagina bevat correcte landmarks voor `header`, `main`, en `footer`, maar mist een `nav` landmark voor de navigatie.
- **Interactie:** Knoppen en formulieren werken goed, maar enkele knoppen missen een duidelijke tekst of aria-label, zoals in het geval van “NO ACCESSIBLE NAME”.

**Verbetering:**
- Voeg ontbrekende landmarks toe, met name `nav` voor de navigatie.
- Zorg ervoor dat alle knoppen een duidelijke tekst of aria-label hebben.

## Conclusie van de Accessibility Review
**Algemene bevindingen:**
- Toetsenbordnavigatie werkt goed, maar focusring ontbreekt op enkele links zonder tekst.
- Screen reader test onthulde problemen met links zonder toegankelijke namen en het ontbreken van een juiste heading volgorde op de pagina.
- Interactieve elementen zijn functioneel, maar missen soms aria-labels of zichtbare tekst.

**Verbeteringen:**
1. Voeg aria-labels toe aan links zonder tekst.
2. Zorg ervoor dat de pagina een duidelijke heading structuur heeft.
3. Voeg ontbrekende landmarks zoals `nav` toe aan de pagina’s.
4. Verbeter de zichtbaarheid van de focusring op alle interactieve elementen.
"""
