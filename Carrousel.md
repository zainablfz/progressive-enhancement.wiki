# 1. Beschrijving

**Beschrijf in eigen woorden wat dit component is en wat de core functionaliteit is:**

De core functionaliteit is het scrollen door een rij van articles of andere elementen. 

# 2. Schets

**Schets het component en de interactie**

// FOTO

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

Ik heb de HTML getest op verschillende browsers en dit zag er uit zoals het zou moeten.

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
<img width="1440" alt="Scherm­afbeelding 2024-04-01 om 19 22 15" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/dff16dd1-5b92-4443-a448-497596683627">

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

In mijn browser wordt de scrollbar alsnog getoond, omdat mijn browserversie te oud is (oops 😵‍💫), dit is niet erg, omdat de carrousel het nog doet en ik de inhoud kan lezen (core functionality).

<img width="1200" alt="Scherm­afbeelding 2024-04-01 om 18 37 06" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/60b833ee-5039-4eca-987a-40bb4103fc37">

<img width="1440" alt="Scherm­afbeelding 2024-04-01 om 19 26 51" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/0ac3bc0d-22d5-480b-b576-85c8a8947f77">

<img width="1440" alt="Scherm­afbeelding 2024-04-01 om 19 24 42" src="https://github.com/zainablfz/progressive-enhancement/assets/144009548/f98a4416-02ce-4b44-b5fd-ccdfade76248">
