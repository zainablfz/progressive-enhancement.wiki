# 1. Beschrijving

**Beschrijf in eigen woorden wat dit component is en wat de core functionaliteit is:**

De core functionaliteit is het scrollen door een rij van articles of andere elementen. 

# 2. Schets

**Schets het component en de interactie**

<img width="700" alt="Scherm­afbeelding 2024-04-01 om 22 44 50" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/b2653232-e8c8-4f62-a1d3-98e6288dde0b">


# 3. Core functionality: HTML

Aan de hand van Krijn's workshop hebben wij de html opgedeeld in een `<section>` met `<article>'s` met daarin `<blockquotes>`. 

``` HTML

<section>
	<article>
		<blockquote>“Websites leren bouwen, én praktijkervaring opdoen?”</blockquote>
	</article>
	
	<article>
		<blockquote>“FDND is de enige HBO-opleiding voor Frontend Development in Nederland, in twee jaar stomen wij jou klaar voor het werkveld”</blockquote>
	</article>
	
	<article>
		<blockquote>“Je werkt bij ons aan échte projecten voor échte opdrachtgevers”</blockquote>
	</article>
	
	<article>
		<blockquote>“In het studiomodel werken studenten onder begeleiding van coaches en experts uit het vakgebied aan praktijkgerichte opdrachten”</blockquote>
	</article>
	
	<article>
		<blockquote>“Bij FDND leer je websites bouwen en andere belangrijke skills die jij in de praktijk toe kan passen”</blockquote>
	</article>
	
	<article>
		<blockquote>“Een Associate degree-opleiding is een tweejarige hbo-opleiding op niveau 5”</blockquote>
	</article>
</section>
<button>Vorige</button>
<button>Volgende</button>

```

## 3.1 HTML Test

**Test deze HTML versie op verschillende browsers en devices:**

Ik heb de HTML getest op verschillende browsers en dit zag er uit zoals het hoort.

# 5. CSS

Bij de tweede laag heb ik basic css styling toegepast. 

``` CSS

article {
        font-style: italic;
        font-weight: bold;
        font-size: 3em;
        margin-block: 3em;
        padding: 3em;
        text-align: center;
        background: var(--yellow);
        width: 30em;
        flex: 30em 0 0;
        width: 70vw;
        flex-basis: 70vw;
        scroll-snap-align: center;
        margin-bottom: 0;
      }

section {
        display: flex;
        overflow: auto;
        scroll-snap-type: x mandatory;
      }

```

## 5.1 CSS Test

Ik heb hier een test gedaan om te kijken of de browser de CSS van de browser zou laten zien, dit is wel het geval, al ziet het er niet mooi uit, maar wel acceptabel

<img width="397" alt="Scherm­afbeelding 2024-04-01 om 19 40 14" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/b632a751-54c7-4f4c-9347-d770d43aa280">


# 6 Progressive Enhancement

``` CSS
      @supports (scrollbar-width: none) {
        section {
          scrollbar-width: none;
        }
      }

```

Als enhancement heb ik hier de scroll-snap-type toegevoegd voor een betere scroll-functie. Hierbij wordt de scrollbar niet getoond als de browserversie dit support. 

## 7 Enhanced Test

Ik heb de carrousel op verschillende (oude) browsers getest, waarbij het bij allebei de content goed laat zien. De CSS verschilt bij beide zoals de buttons anders worden weergegeven, maar dit is niet erg. 

### Firefox (v11.5)
<img width="983" alt="Scherm­afbeelding 2024-04-01 om 19 40 46" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/d7034379-4336-4ff3-bedf-ef966e4a631a">

### Windows XP | Firefox (v47.0)
<img width="983" alt="Scherm­afbeelding 2024-04-01 om 19 41 21" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/2ba6007d-ff22-47ad-8c2d-0d8126cdf24c">

### Chrome (mijn laptop)

In mijn browser wordt de scrollbar alsnog getoond, omdat mijn browserversie te oud is (oops 😵‍💫), dit is niet erg, omdat de carrousel het nog doet en ik de inhoud kan lezen (core functionality).

<img width="1169" alt="Scherm­afbeelding 2024-04-01 om 19 41 50" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/329e1b47-3657-4f75-98b9-b6907a241f87">

