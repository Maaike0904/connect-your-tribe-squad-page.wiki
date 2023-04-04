## Header
Ik wilde 2 verschillende sections maken in mijn [nav](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L26-L67). Dit omdat er een deel links begon in het menu, en een deel rechts. Zoals hier: 
<br>![WhatsApp Image 2023-04-04 at 21 52 55](https://user-images.githubusercontent.com/112861144/229905235-f9e405b9-7881-4bf7-91b5-c58a4164f55e.jpeg)

<br>Er word een afbeelding geladen. Deze word geladen door [img src="/<%=squad.slug%>.jpg" class="headerfoto"](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L70-L71). De squad namen van de header images (van de squads) zijn vernoemd naar de squad slug en eindigen allemaal met jpg. Zo zijn ze dus vanuit de data-naam te laden.

<br><img width="1242" alt="Scherm­afbeelding 2023-04-04 om 22 56 09" src="https://user-images.githubusercontent.com/112861144/229918887-f1a86758-69ee-4a35-bb8a-1165c7bd01b0.png">

<br>[<%= squad.name %>](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L75) De squad name word geladen in de titel van de desbetreffende squad. 

<br><img width="763" alt="Scherm­afbeelding 2023-04-04 om 22 54 39" src="https://user-images.githubusercontent.com/112861144/229918638-fd87d185-eddd-44c1-bf80-63af659144d9.png">

<br>De [buttons](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L78-L84) naar de squads zijn opgebouwd uit 3 verschillende a href's: a href="/?squad=squad-a-2022" met achter de "?squad=" alle 3 hun eigen slug. [De button van de kijklijst](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/head.ejs#L83) heeft geen link, omdat daar geen pagina voor is gemaakt.

<br><img width="734" alt="Scherm­afbeelding 2023-04-04 om 22 55 31" src="https://user-images.githubusercontent.com/112861144/229918775-c8a868a0-86dd-4a17-92f0-be782c2504b7.png">


## Index
Je kunt de squadleden sorteren op voornaam met de volgende code: [a href="/?squad=<%= squad.slug %>&orderBy=name" class="order-by-name" >Sorteer op voornaam /a ](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L7-L10) De passende squad word opgevraagd aan de hand van de squad slug, en met de &orderBy=name word er op voornaam gesorteerd.

<br><img width="678" alt="Scherm­afbeelding 2023-04-04 om 22 56 48" src="https://user-images.githubusercontent.com/112861144/229919013-79a92537-6674-4c7e-8457-49ce296702bc.png">

<br>De [squadleden worden geladen](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L15) met squad.members.forEach. De methode forEach() roept een functie aan voor elk element binnen het stuk. 

<br>De [website van de student](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L17) word uit de whois.fdnd API gehaald met member.website.

<br>Als er een foto(avatar) word gevonden (met member.avatar), laat deze dan zien. En als deze niet bestaat, laat dan de foto van een puppy zien (src="/puppy.png"). Bekijk de code [hier](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L20-L29).

<br><img width="341" alt="Scherm­afbeelding 2023-04-04 om 22 57 55" src="https://user-images.githubusercontent.com/112861144/229919315-c787ee66-05fc-485d-8793-058b2ec92b0d.png">

<br>De informatie van de student komt onder de avatar te staan. (voornaam, prefix en achteraam). Dit is gedaan met [member.name, member.prefix en member surname](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L31).

<br><img width="177" alt="Scherm­afbeelding 2023-04-04 om 22 58 40" src="https://user-images.githubusercontent.com/112861144/229919610-3976b6bd-5ae3-4f71-a332-ab298d84bdcf.png">

<br>De [section van de dramaseries](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L40-L95) is op dezelfde manier opgebouwd, alleen heeft het een andere titel.

## Footer
[Copyright](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/partials/foot.ejs#L2) is toegevoegd

## Slider
[Dit](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/views/index.ejs#L4) is hoe ik de slider heb opgezet in mijn ejs-bestand. Ik heb de class van de slider van de komedieseries opgezet met [display: grid, grid-auto-flow: column, grid-auto-columns: 16%, overflow-x: auto, overscroll-behavior-inline: contain](https://github.com/Maaike0904/connect-your-tribe-squad-page/blob/374336ea292b49f625a04ce35ca65ed68f4a4981/public/style.css#L206-L217). Display: grid, om aan te geven dat je in een grid wilt werken. Grid-auto-flow: column om alles in kolommen te zetten in plaats van rijen. Grid-auto-columns: 16%, dit geeft aan dat elke kolom 16% breed is. Overflow-x: auto zorgt ervoor dat je alleen dat stukje kunt scrollen, en niet de hele pagina. Overscroll-behavior-inline: contain, om alleen dit element te kunnen laten scrollen.