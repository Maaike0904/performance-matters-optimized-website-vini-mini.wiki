# 𝔹𝕠𝕦𝕨𝕖𝕟

### 𝔻𝕠𝕔𝕦𝕞𝕖𝕟𝕥 𝕠𝕡𝕫𝕖𝕥𝕥𝕖𝕟🔌

We hebben de ['Hello world' demo](https://medium.com/@mohammedijas/hello-world-in-node-js-b333275ddc89) uit de readme van sprint 7 (connect-your-tribe-profile-card) gebruikt om ons bestand opnieuw op te zetten met Node. 

We kwamen ons eerste probleem tegen:
App is not defined.

<img width="848" alt="Scherm­afbeelding 2023-04-24 om 11 21 33" src="https://user-images.githubusercontent.com/112861144/233956205-c6837c2d-5719-47a6-a17b-56f877d290e5.png">

Ivar heeft een [issue](https://github.com/Maaike0904/performance-matters-optimized-website/issues/1) ingeschoten om ons te helpen met dit probleem. Dit hebben we toegepast en daarna kregen we een andere error:

<img width="728" alt="Scherm­afbeelding 2023-04-24 om 11 49 12" src="https://user-images.githubusercontent.com/112861144/233962452-5b467b1d-7ae5-43bb-830e-325b9ce31622.png">

Dit wijst erop dat de module package nog niet goed is geinstalleerd.


We zijn op internet verder gaan zoeken en we kwamen een [artikel](https://www.npmjs.com/package/express) tegen die ons goed kon helpen. We zijn `npm install express` opnieuw gaan typen in de terminal, toen was het probleem opgelost en konden we met `npm start` de port openen.

Fouad had ook nog een goede [issue](https://github.com/Maaike0904/performance-matters-optimized-website/issues/2) voor ons probleem. Dit hebben we toegepast ("main": "app.js" veranderen naar "main": "index.js").

### ℙ𝕒𝕘𝕚𝕟𝕒'𝕤📑
We hebben een **views map** aangemaakt met daarin een _index.ejs_ bestand en een **partials map**. In deze partials map zit een _foot.ejs_ (voor de footer) en een _head.ejs_ (voor de header).

<br><img width="168" alt="Scherm­afbeelding 2023-04-24 om 12 06 56" src="https://user-images.githubusercontent.com/112861144/233966412-d92f7538-85c9-40c3-bc28-7b0a054edb31.png">

### 𝔹𝕠𝕦𝕨 𝕡𝕣𝕠𝕔𝕖𝕤𝕤🧱

`𝟚𝟞-𝟘𝟜-𝟚𝟘𝟚𝟛`

We hebben geprobeerd om een responsive menu te maken door het kijken van YouTube tutorials, maar dit lukte niet goed. We hadden te veel dingen geprobeerd. Het werd uiteindelijk te onoverzichtelijk, dus hebben we een hoop weggegooid (bekijk deze [commit](https://github.com/Maaike0904/performance-matters-optimized-website/commit/a611257bb5430c4555ed55fbb5e79f2e811952e9))

Uiteindelijk had Maaike een andere idee om onze menu te maken en toen was het gelukt om ons menu te bouwen en responsive te maken. We hebben ook andere informatie op onze homepagina geplaatst. Ons volgende probleem is echter dat ons dropdownmenu buiten beeld staat.

https://github.com/Maaike0904/performance-matters-optimized-website/blob/main/public/style.css#L76-L125

<img width="400" alt="Screenshot 2023-04-26 at 15 28 37" src="https://user-images.githubusercontent.com/112861555/234675981-f3e79def-464c-47fa-8814-1bee170a88c5.png">

### ℍ𝕖𝕒𝕕𝕖𝕣 𝕤𝕥𝕣𝕦𝕔𝕥𝕦𝕦𝕣 🔢 

We hebben 2 headers. De gewone header is gevuld met de informatie die iedereen kan zien, en in head-ingelogd zijn meer persoonlijke dingen te vinden zoals de kalender, en de producten speciaal aangepast voor de mini en zijn dus pas te zien als je bent ingelogd op je account.
 
<img width="187" alt="Scherm­afbeelding 2023-05-09 om 16 46 43" src="https://github.com/Maaike0904/performance-matters-optimized-website/assets/112861144/08cda0ce-69e0-48d5-8721-dea8988ec7e9">

<br><img width="1289" alt="Scherm­afbeelding 2023-05-09 om 16 47 14" src="https://github.com/Maaike0904/performance-matters-optimized-website/assets/112861144/1455a3a8-1998-4cd7-a97b-0c42871d077f">
<br> _Head_

<br><img width="1283" alt="Scherm­afbeelding 2023-05-09 om 16 47 37" src="https://github.com/Maaike0904/performance-matters-optimized-website/assets/112861144/f5d0b1ad-7aec-470c-9ac0-98f1d7486183">
<br> _Head ingelogd_

### 𝕋𝕖𝕤𝕥 𝕓𝕠𝕦𝕨𝕖𝕟 🪚

Bij het bouwen van de test was het idee om een leuke manier te vinden waar je kan zien hoever je bent en hoelang je nog moet. Deze leuke idee heb ik van codepen gekregen. Ik zat hier vast wanneer ik een stuk javascript moest inplementeren en hier had Maaike en Justus mij geholpen.

<img width="400" alt="Screenshot 2023-05-11 at 23 04 24" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861555/f68a5e6b-b879-411a-849a-fc260367fcc7">

Hier had ik een aparte Script moeten maken ("animatie.js").

<img width="400" alt="Screenshot 2023-05-11 at 23 07 04" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861555/96da52a1-c362-4fa3-9dba-8faa3741be07">

### 𝕀𝕟𝕝𝕠𝕘 𝕓𝕠𝕦𝕨𝕖𝕟 🪚

Gebruikersnaam en wachtwoord waren eerts labels.

<img width="400" alt="Screenshot 2023-05-09 at 21 49 10" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861555/ec0456c1-5e71-4f81-b67c-d8d7ec3fd3a9">

Dit hebben we veranderd in placeholders.

<img width="400" alt="Screenshot 2023-05-12 at 11 07 13" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861555/cf719cbc-465a-47dd-a204-c25772b06451">

### 𝕀𝕟𝕕𝕖𝕩 𝕓𝕠𝕦𝕨𝕖𝕟 🪚
<img width="400" alt="Scherm­afbeelding 2023-05-12 om 11 10 43" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861144/b696701d-a827-4c41-8d3b-1a97ca7231d5">
<img width="400" alt="Scherm­afbeelding 2023-05-12 om 11 11 53" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861144/1dd2a9ca-d6d2-4678-b552-3c0034d3a7c7">
<img width="416" alt="Scherm­afbeelding 2023-05-12 om 11 12 59" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861144/120da5e5-4f71-4ba8-9b1a-8e9a6af1a2f4">

We hebben een grid op de homepage gezet om zo 2 kolommen te maken. We hebben het stuk van bijvoorbeeld "Welk product past bij mijn mini?" met de tekst eronder en de buttons samen in een div gezet, zodat dit wel bij elkaar blijft. Dat stuk samen met de foto ernaast is samen in een andere div gezet, zodat dit wel bij elkaar blijft. Zo is de rest van de pagina ook opgebouwd.

## Paarse menu
<img width="500" alt="Scherm­afbeelding 2023-05-12 om 11 17 49" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861144/3c279101-fcfa-47dc-ba19-6c01d471e3d7">

<img width="500" alt="Scherm­afbeelding 2023-05-12 om 11 16 03" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861144/d4c81663-4076-436b-a449-beec966bd78c">
<img width="365" alt="Scherm­afbeelding 2023-05-12 om 11 19 26" src="https://github.com/Maaike0904/performance-matters-optimized-website-vini-mini/assets/112861144/c7bd07f4-31ba-4f41-9b45-92f5407bdb1e">

De links in het menu werden paars. Dit kwam omdat we de "a" geen kleur hadden gegeven. 