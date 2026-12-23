<p align="center">
  <picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/banner-dark.webp"><img src=".github/assets/banner-light.webp" alt="Creative Developer, a 2025 prototype of my portfolio built with React Three Fiber" width="100%"></picture>
</p>

A **2025 prototype of my portfolio**, kept here as a record of the exploration. The finished portfolio is
**[julesmilard.com](https://julesmilard.com)**.

It is a single-page site where a 3D scene sits behind the content: glass and iridescent metal objects move between
keyframes as you scroll, and the selected works open as a draggable 3D gallery.

<picture><source media="(prefers-color-scheme: dark)" srcset=".github/assets/screens-dark.webp"><img src=".github/assets/screens-light.webp" alt="Portfolio sections: hero, about, method and skills, selected works"></picture>

## What is inside

- **Scroll-driven 3D background.** The scroll position is smoothed on every frame and used to interpolate the objects
  between a list of keyframes (position, rotation, scale), so the scene changes as you read the page.
- **Physically based materials.** Glass from drei's `MeshTransmissionMaterial`, and `MeshPhysicalMaterial` with clear
  coat, full metalness and iridescence for the torus behind the title.
- **3D gallery of works.** Project images placed in a 3D scene with sparkles and an environment map, explored by
  dragging (`OrbitControls`).
- **Interface.** Loading screen, reveal-on-scroll sections, and a bold black-and-white layout that frames the colour of
  the 3D scene.

## Tech stack

| Layer | Tools |
|---|---|
| Interface | React 19, TypeScript, Vite |
| 3D | Three.js, React Three Fiber, drei |
| Icons | lucide-react |

## Run it locally

```bash
npm install
npm run dev      # http://localhost:5173
npm run build    # production build in dist/
```

## Project structure

| Path | Content |
|---|---|
| `components/Landing/ArtisticBackground.tsx` | Scroll-driven 3D scene and materials |
| `components/Landing/sections/` | Hero, About, Method, Works and Footer sections |
| `components/UI/InfiniteMenu.tsx` | Draggable 3D gallery of works |
| `components/UI/LoadingScreen.tsx`, `ScrollReveal.tsx` | Loading screen and reveal animations |

## License

[MIT](LICENSE).

<details>
<summary>🇫🇷 En bref</summary>

Un prototype de mon portfolio (2025), conservé comme trace de l'exploration (le portfolio abouti : [julesmilard.com](https://julesmilard.com)).
Site d'une page avec une scène 3D en arrière-plan : des objets en verre et en métal irisé évoluent au fil du défilement,
et les projets s'affichent dans une galerie 3D que l'on fait tourner à la souris. React 19, Three.js, React Three Fiber.

</details>
