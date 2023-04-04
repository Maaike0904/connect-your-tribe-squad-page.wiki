## Header
Ik wilde 2 verschillende sections maken in mijn `[nav](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L26-L67)`. Dit omdat er een deel links begon in het menu, en een deel rechts. Zoals hier: 
![WhatsApp Image 2023-04-04 at 21 52 55](https://user-images.githubusercontent.com/112861144/229905235-f9e405b9-7881-4bf7-91b5-c58a4164f55e.jpeg)

Er word een afbeelding geladen. Deze word geladen door [img src="/<%=squad.slug%>.jpg" class="headerfoto"](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L70-L71). De squad namen van de header images (van de squads) zijn vernoemd naar de squad slug en eindigen allemaal met jpg. Zo zijn ze dus vanuit de data-naam te laden.

[<%= squad.name %>](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L75) De squad name word geladen in de titel van de desbetreffende squad. 

De [buttons](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L78-L84) naar de squads zijn opgebouwd uit 3 verschillende a href's: a href="/?squad=squad-a-2022" met achter de "?squad=" alle 3 hun eigen slug. [De button van de kijklijst](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L83) heeft geen link, omdat daar geen pagina voor is gemaakt.

## Index
Je kunt de squadleden sorteren op voornaam met de volgende code: [a href="/?squad=<%= squad.slug %>&orderBy=name" class="order-by-name" >Sorteer op voornaam /a ](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L7-L10) De passende squad word opgevraagd aan de hand van de squad slug, en met de &orderBy=name word er op voornaam gesorteerd.

De [squadleden worden geladen](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L15) met squad.members.forEach. De methode forEach() roept een functie aan voor elk element binnen het stuk. 

De [website van de student](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L17) word uit de whois.fdnd API gehaald met member.website.

Als er een foto(avatar) word gevonden (met member.avatar), laat deze dan zien. En als deze niet bestaat, laat dan de foto van een puppy zien (src="/puppy.png"). Bekijk de code [hier](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L20-L29).

De informatie van de student komt onder de avatar te staan. (voornaam, prefix en achteraam). Dit is gedaan met [member.name, member.prefix en member surname](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L31).

De [section van de dramaseries](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L40-L95) is op dezelfde manier opgebouwd, alleen heeft het een andere titel.

## Footer
[Copyright](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/foot.ejs#L2) is toegevoegd