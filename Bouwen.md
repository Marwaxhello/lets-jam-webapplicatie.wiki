### Carousel Bouwen

Het maken van de kennisclips was een uitdaging, vooral het verkrijgen van alle informatie uit Hygraph bij het klikken op de 'next'-knop. Ondanks mijn inspanningen met bronnen en iframes, besloot ik alles opnieuw te bouwen. Het begon met het plaatsen van de clips via een {#each}-structuur, maar dit resulteerde in stilstaande video's naast elkaar, zonder de gewenste breedteverandering.

<img width="500" alt="Screenshot 2024-01-24 at 13 59 11" src="https://github.com/Marwaxhello/lets-jam-webapplicatie/assets/112861555/211474f4-87a2-4e3c-81c8-97c18e212a3e">

Ik heb een container gemaakt waarin ik de knoppen en clips stop. Ik gebruik opnieuw `src={data.categories[index].youTubeLink}` om met de 'next' en 'previous'-knoppen naar de gewenste video te gaan. Hetzelfde geldt voor de titel en de inhoud.

```html
<main>
  <section class="clips-container">
    <button on:click={previousButton}
      ><img
        class="left-arrow"
        src="./arrows_black.svg"
        alt="Knop met pijl naar volgende video"
      />
    </button>

    <iframe
      class="youtubelink"
      title="kennisclips"
      src={data.categories[index].youTubeLink}
    ></iframe>

    <button on:click={nextButton}
      ><img
        class="right-arrow"
        src="./arrows_black.svg"
        alt="Knop met pijl naar volgende video"
      />
    </button>
  </section>

  <section class="text-container">
    <h1>{data.categories[index].title}</h1>
    <p>{@html data.categories[index].content.html}</p>
  </section>
</main>
```

Hier liep ik vast, maar toen herinnerde ik me dat ik dit al eerder had gedaan, zonder Hygraph, met JavaScript. Ik keek naar mijn vorige voorbeeld waar ik `let currentVideoIndex = 0;` gebruikte. Met die herinnering slaagde ik erin alle video's en titels uit Hygraph te halen en succesvol te navigeren tussen de video's met de 'next' en 'previous'-knoppen.

`Oude opmaak`

```js
  let currentVideoIndex = 0;

  const videos = [
    "https://www.youtube.com/embed/yr-rRMElLFg?si=CkdyjnxpUFMqM7se",
    "https://www.youtube.com/embed/KaX4moO99mA?si=-Ga2yVRDq6corNkW",

  function playPrevious() {
    if (currentVideoIndex > 0) {
      currentVideoIndex -= 1;
    }
  }

  function playNext() {
    if (currentVideoIndex < videos.length - 1) {
      currentVideoIndex += 1;
    }
  }
```

`Nieuwe opmaak`

Index 0 is waar het begint, met mijn eerste video. Daarna wordt de index voor de volgende video + 1 en voor de vorige video is de index - 1.

```js
  let index = 0;

  export let data;
  console.log(data);

  const nextButton = () => {
    index = index + 1;
  };

  const previousButton = () => {
    index = index - 1;
  };
```

Hier haal ik mijn data uit! (+page.server.js)

```js
import { gql } from "graphql-request";
import { hygraph } from "$lib/utils/hygraph.js";

export async function load() {
  let query = gql`
    query VisualThinking {
      categories(first: 10) {
        title
        youTubeLink
        content {
          html
        }
      }
    }
  `;

  return await hygraph.request(query);
}
```

### Bronnen

(Hier had ik uiteindelijk niks mee gedaan)

* https://css-tricks.com/css-only-carousel/
* https://tw-elements.com/docs/standard/components/video-carousel/
* https://www.instagram.com/p/CpofjQKPIFF/?igsh=MXdyeWpsb2dpdnVjZA%3D%3D&img_index=4
* https://www.instagram.com/webdesignuniversity/p/C0vMnD6Pfds/?img_index=4



#### Craousel beneden

Ik heb mijn code van mijn component building block gebruikt en toen ging ik verder