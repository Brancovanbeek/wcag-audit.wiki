# Lighthouse scan
[score](https://postimg.cc/YhtqqvbL) <br>

## Names and labels<br>
### Image elements do not have [alt] attributes.<br>
*Afbeeldingen op de website missen de "alt" (alternatieve tekst) die beschrijft wat er op de afbeelding staat. Dit is belangrijk voor gebruikers van schermlezers, zodat ze weten wat er op de afbeelding te zien is, en het helpt ook bij zoekmachineoptimalisatie.<br><br>
✅`<img src="foto.jpg" alt="Beschrijving van de afbeelding">`<br><br>
### Links do not have a discernible name.<br>
*Hyperlinks op de website hebben geen duidelijke naam of beschrijving, waardoor het voor gebruikers van schermlezers lastig is te begrijpen waar de link naartoe leidt. Elke link moet een beschrijvende tekst hebben om de bestemming of functie duidelijk te maken.<br<br>
✅`<a href="pagina.html">Meer informatie over onze diensten</a>`

## Contrast<br>
### Background and foreground colors do not have a sufficient contrast ratio.<br>
*De kleuren van de tekst (voorgrond) en de achtergrond hebben onvoldoende contrast, waardoor de leesbaarheid verslechtert. Dit kan voor mensen met slechtziendheid of kleurblindheid moeilijk zijn om de inhoud te lezen. Een goed contrast zorgt voor betere toegankelijkheid<br<br>
✅`<div style="background-color: #ffffff; color: #333333;">`
  `Goed leesbare tekst`
`</div>`

## Tables and lists<br>
### List items (li) are not contained within (ul), (ol) or (menu) parent elements.<br>
*Items in een lijst (li) staan niet in een georganiseerde lijst zoals een ongeordende (ul), geordende (ol), of menulijst (menu). Dit is belangrijk om de structuur van de inhoud duidelijk te maken voor zowel gebruikers als zoekmachines.<br><br>
✅`<ul>`
  `<li>Item 1</li>`
  `<li>Item 2</li>`
`</ul>`

## Navigation<br>
### Heading elements are not in a sequentially-descending order.<br>
*De headers op de pagina (zoals H1, H2, H3, etc.) volgen niet de juiste volgorde. Dit betekent dat bijvoorbeeld een H3 direct na een H1 kan komen, zonder dat er een H2 tussen zit. Dit maakt het moeilijker voor gebruikers en zoekmachines om de hiërarchie en inhoudsstructuur van de pagina te begrijpen.<br><br>
✅`<h1>Hoofdtitel</h1>`
`<h2>Ondertitel</h2>`
`<h3>Subkop</h3>`
