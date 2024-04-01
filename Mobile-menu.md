# 1. Beschrijving

**Beschrijf in eigen woorden wat dit component is en wat de core functionaliteit is:**

De core functionaliteit is het in en uit kunnen klappen van een hamburger menu.

# 2. Schets

**Schets het component en de interactie**

// FOTO

# 3. Core functionality: HTML

De HTML bestaat uit een `nav`, die overigens al is gegeven. Hierbij heb ik een `<a>` element bij toegevoegd om het menu te openen.

``` HTML
<nav id="menu">
        <ul>
          <li><a href="index.html">Home</a></li>
          <li><a href="faq.html">Veelgestelde vragen</a></li>
          <li><a href="switch.html">Switch control</a></li>
          <li><a href="menu.html">Mobiel menu</a></li>
          <li><a href="rating.html">Rating</a></li>
          <li><a href="carrousel.html">Carrousel</a></li>
          <li><a href="pickers.html">Favorieten picker</a></li>
          <li><a href="tabs.html">Tabbladen</a></li>
          <li><a href="file.html">File image upload met preview</a></li>
        </ul>

```

## 3.1 HTML Test

**Test deze HTML versie op verschillende browsers en devices:**


# 5. CSS

Vervolgens heb ik dit een (basic) styling gegeven


``` CSS
body {
   margin: 0;
   padding: 0;
}

main a {
   background-color: var(--blue);
   color: var(--green);
   text-decoration: none;
   border-radius: 0.3rem;
   padding: 0.3rem;
}

nav {
   background-color: var(--green);
   height: 100vh;
   width: 75vw;
}

nav ul {
   list-style: none;
   margin: 0;
   padding: 0;
   padding-top: 5rem;
}

nav ul li {
   cursor: pointer;
   display: block; /* het vullen van de hele list item, zo is de hele list item klikbaar en niet alleen de <a>*/
}

nav ul li a {
   display: block; /* het vullen van de hele breedte van het <a> element */
   text-decoration: none;
   color: var(--blue);
   font-weight: 700;
   padding: 1rem;
}

nav ul li:hover {
   background-color: var(--blue);
}

nav ul li a:hover {
   color: var(--green);
}

nav a.close {
   position: absolute;
   right: 2rem;
   top: 2rem;
}

nav a.close:active {
   border: 0.1rem solid black;
   padding: 0.3rem;
   border-radius: 1.5rem;
}

nav ul li:focus, nav ul li a:focus {
   color: var(--green);
   background-color: var(--blue);
}

```

## 5.1 CSS Test



# 6 Progressive Enhancement

Voor de 3e laag heb ik `:target` gebruikt, wat er voor zorgt dat het in- en uitklappen van het menu en voor een grijze filter waneer de nav "actief" is. Dit is een progressive enhancements omdat niet alle browsers transform ondersteunen. Mocht dit niet werken dan is het menu niet meer in- en uitklapbaar, maar krijg je het menu standaard bovenaan het scherm te zien.

``` CSS 

nav {
  background-color: var(--green);
  height: 100vh;
  width: 50vw;
  transition: 0.5s ease-out;
  transform: translateX(-100%); /* verbergen van de nav */
  z-index: 100; /* overlay van de nav op de main */
  position: fixed;
  inset: 0;
  right: 100%;
}

/* interactie in- en -uitklappen van menu */

nav:target {
   transform: translateX(0);
}

nav:target + main {
   background: grey 80%;
}

```

## 7 Enhanced Test

<img width="1440" alt="Scherm­afbeelding 2024-04-01 om 19 28 09" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/0d9926c7-89a3-4f5e-b21d-074712012f32">
<img width="1440" alt="Scherm­afbeelding 2024-04-01 om 19 24 55" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/dd53cff5-2f59-4aa1-ad87-8adba677c4eb">
<img width="1440" alt="Scherm­afbeelding 2024-04-01 om 19 26 24" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/df616ec2-a164-4d0c-976f-7259e604484d">

