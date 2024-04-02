# 1. Beschrijving

**Beschrijf in eigen woorden wat dit component is en wat de core functionaliteit is:**

De core functionaliteit is het in- en uitklappen van een element om meer informatie te verkrijgen bij de veelgestelde vragen.

# 2. Schets

**Schets het component en de interactie**

<img width="700" alt="Scherm­afbeelding 2024-04-01 om 22 44 40" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/cce92aa2-7fc4-4007-9679-57a695b34696">


# 3. Core functionality: HTML

Voor de core HTML van dit component heb ik het `details` element gebruikt met daarin `summary` en de gegeven tekst. Dit ziet er zo uit:
 
``` HTML

<details>
      <summary>Wat is frontend development?</summary>
      <p>
        Een frontend developer ontwerpt en bouwt websites in HTML, CSS en
        JavaScript. Deze frontend talen leer je bij ons, je hebt dus geen
        voorkennis nodig.
      </p>
    </details>

    <details>
      <summary>Moet ik al kunnen coderen?</summary>
      <p>
        Nee, je hebt helemaal geen voorkennis nodig om te beginnen aan deze
        opleiding, we kunnen je alles leren! Als je wel al voorkennis hebt, is
        dat alleen maar goed, dan kunnen we je helpen je skills te verbeteren en
        te verdiepen in de stof.
      </p>
    </details>

    <details>
      <summary>Wat is een Associate Degree?</summary>
      <p>
        Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau
        5. Een Ad slaat een brug tussen het mbo-4 (niveau 4) en een hbo-bachelor
        (niveau 6). Met een Associate degree kies je voor een praktijkgerichte
        hbo-opleiding; je wordt opgeleid voor een beroep dat aansluit bij de
        praktijk. In dit geval word je opgeleid tot ‘frontend
        designer/developer' of kortweg ‘frontender’. Frontenders ontwerpen en
        maken interactieve, toegankelijke toepassingen voor het web. Frontenders
        werken binnen het gebied van software development, interactieontwerp en
        digitaal visueel ontwerp. Na afronding van deze tweejarige
        hbo-opleiding, krijg je een wettelijk erkend hbo-diploma met de graad
        Associate degree. Met dit Ad-diploma kun je direct aan de slag in het
        werkveld of doorstromen naar de bacheloropleiding Communication and
        Multimedia Design (CMD).
      </p>
    </details>

```

<img width="2400" alt="Scherm­afbeelding 2024-04-01 om 17 54 31" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/f45c86cc-6968-4a80-af47-e5f99665e3b1">

## 3.1 HTML Test

**Test deze HTML versie op verschillende browsers en devices:**


# 5. CSS

Ik heb vervolgens basic CSS toegevoegd om de details margin, een background, een border, een cursor: pointer, etc. te geven.

<img width="400" alt="Scherm­afbeelding 2024-04-01 om 17 56 44" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/e8232ab7-fada-4e0b-8301-85c34453bbe5">



## 5.1 CSS Test

# 6 Extra CSS / JS 

Als enhancement heb ik de `summary` / `details[open]` een styling gegeven; `padding`, `fit-content`, etc.

<img width="950" alt="Scherm­afbeelding 2024-04-01 om 18 08 50" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/4e7e7ee3-9380-43c3-b8a4-e62b734b00e7">


# 7 Enhanced Test

Ik heb de FAQ op verschillende (oude) browsers getest, waarbij het bij allebei de content goed laat zien. De CSS verschilt bij beide zoals de buttons anders worden weergegeven, maar dit is niet erg.

### Google Pixel 3 v9.0 \ Chrome
<img width="375" alt="Scherm­afbeelding 2024-04-01 om 19 45 00" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/d585ee00-40f8-4340-ab7c-f83b13b25d62">

***
### Google Chrome (oude versie)
<img width="983" alt="Scherm­afbeelding 2024-04-01 om 19 44 46" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/f138cc7f-72ab-4339-a9cd-186d3e4c1d8b">

### Samsung Galaxy Tab S5
<img width="429" alt="Scherm­afbeelding 2024-04-01 om 19 45 15" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/75413405-fd72-44b9-8447-fad5fa9ddc0f">


