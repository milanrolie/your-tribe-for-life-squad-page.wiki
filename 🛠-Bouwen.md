## Tim

### Prismic

Om te beginnen met bouwen zijn wij eerst gaan kijken hoe wij data konden invoeren in prismic, door de docs te lezen en videos te kijken over pages en custom types weten wij nu hoe je een pagina maakt met data. 

bronnen:
[Video Sveltekite en prismic](https://www.youtube.com/watch?v=mDQy0NsBrwg&t=2322s&ab_channel=Prismic),
[Slice machine](https://prismic.io/docs/slice-machine)


***


### Code

#### Components


We werken met verschillende components, ik heb bijvoorbeeld de header gemaakt dus er is een apart header.svelte. Hierdoor kunnen we makkelijk zelf een component maken zonder dat je in iemand anders file zit.

> <img width="20%" alt="Scherm­afbeelding 2023-09-15 om 09 40 00" src="https://github.com/milanrolie/your-tribe-for-life-squad-page/assets/62908209/64f27fcf-2feb-4b0b-89f8-19f2a7bb1c57">


***

#### Fetch

Onze fetch wordt op deze manier gedaan:

```js 
import { createClient } from "$lib/prismicio";

export async function load({ fetch, request }) {
  const client = createClient({ fetch, request });
  const document = await client.getByUID("home", "home", {
    fetchLinks: ["squad_member.afbeelding", "squad_member.squad", "squad_member.naam"],
  });
  return document.data;
}
```

Met fetchLinks zie je dat wij nog extra data ophalen wat in de uid home zit maar deze data niet mee krijgen, door fetchLinks te gebruiken krijgen wij ook de data van de specifieke persoon.

***

#### UID

Om een personal page te maken heb ik in de documentatie van Prismic kunnen vinden dat je door een mapje ``UID`` te maken, hierdoor hoef je niet voor elk persoon een aparte pagina te maken. Het was belangrijk dat we data opnieuw ophaalde dmv een server.js bestand.

<img width="20%" alt="Scherm­afbeelding 2023-09-15 om 09 47 21" src="https://github.com/milanrolie/your-tribe-for-life-squad-page/assets/62908209/bf6ea0c8-b3af-44c2-b0c8-19d36143b07f">



