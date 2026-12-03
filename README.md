<div align="center">

# Yazdani Hussain · Dreamwalker

**A portfolio you walk through, not scroll past.**

A glowing sun man steps through a mirror. From then on you see the world through his eyes, as a cat guides him through six dream worlds. Every one of my GitHub projects hangs in a museum at the end of the world.

[![Live demo](https://img.shields.io/badge/Live%20demo-yazdanihussain.github.io%2Fportfolio-ff9a40?style=for-the-badge)](https://yazdanihussain.github.io/portfolio/)
[![Three.js](https://img.shields.io/badge/Three.js-r170-black?style=for-the-badge&logo=threedotjs)](https://threejs.org)
[![Auto-updates](https://img.shields.io/badge/Auto--updates-from%20GitHub-2a2140?style=for-the-badge&logo=github)](https://github.com/YazdaniHussain)

<img src="docs/screenshots/hero.jpg" alt="The sun man at the mirror, the museum at the end of the world, and the cat on the path through the void" width="100%">

</div>

## Links

- **Live site:** https://yazdanihussain.github.io/portfolio/ (best on a laptop or desktop, with sound on)
- **My other site:** https://yazdanihussain.github.io (the typewriter archive)
- **LinkedIn:** https://www.linkedin.com/in/yazdani-hussain
- **Email:** yazdanihussain1111@gmail.com

## Why

Most portfolios are a list of projects and a skills bar. I wanted mine to feel like me: a little dystopian, always hopeful, and never staying in one room for long. I'm a big dreamcore fan, my aesthetic changes with my mood, and I'm a Pisces. So the portfolio became a dream you walk through. My real cat walks ahead as the guide, and two koi follow me the whole way.

It also had to stay up to date without me touching it. When I push a new repo, it shows up as a new painting on its own.

## Screenshots

**Desktop**

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/01-gate.jpg" width="200"><br>The gate | <img src="docs/screenshots/02-mirror.jpg" width="200"><br>0 · The Mirror | <img src="docs/screenshots/03-walk-in.jpg" width="200"><br>My name appears in the glass | <img src="docs/screenshots/04-poolrooms.jpg" width="200"><br>I · The Poolrooms |
| <img src="docs/screenshots/05-museum.jpg" width="200"><br>II · The Museum | <img src="docs/screenshots/06-exhibit.jpg" width="200"><br>Exhibit card for each painting | <img src="docs/screenshots/07-catalogue.jpg" width="200"><br>The catalogue, synced from GitHub | <img src="docs/screenshots/08-neon-skills.jpg" width="200"><br>III · Neon Fog: skills |
| <img src="docs/screenshots/09-void-wins.jpg" width="200"><br>IV · The Void: hackathons | <img src="docs/screenshots/10-void.jpg" width="200"><br>The cat on the hex path | <img src="docs/screenshots/11-sky.jpg" width="200"><br>V · The Sky | <img src="docs/screenshots/12-contact.jpg" width="200"><br>Let's get in touch |

**Phone**

| | | | |
|:-:|:-:|:-:|:-:|
| <img src="docs/screenshots/m1-gate.jpg" width="160"><br>Gate | <img src="docs/screenshots/m2-mirror.jpg" width="160"><br>The Mirror | <img src="docs/screenshots/m3-exhibit.jpg" width="160"><br>Museum exhibit | <img src="docs/screenshots/m4-skills.jpg" width="160"><br>Skills |
| <img src="docs/screenshots/m5-contact.jpg" width="160"><br>Contact | | | |

## Features

### The journey
- **Six worlds, one scroll:** The Mirror → The Poolrooms → The Museum at the End of the World → Neon Fog → The Void → The Sky. Each world has its own fog, light, bloom, mood label and soundscape. A blink transition and a big chapter title card mark each boundary.
- **The mirror intro:** a glowing man stands in a candle-lit hall in front of an arched mirror that really reflects (a live reflection, not an image). As you scroll, "YAZDANI" writes itself into the glass letter by letter, and he walks into it.
- **First person, like a game:** after the mirror, the camera sits at his eyes. Move the cursor to look around, and move it down to see your own glowing legs and hands as you walk. Stop scrolling and he slowly looks down at himself. The walk, run and idle animations blend with how fast you scroll, and footsteps play every stride.
- **The sun man:** a white-hot body whose surface flows upward like plasma on the sun, with darker, redder edges like the real sun. A flickering flame halo, light rays and rising embers surround him.

### The guide and the koi
- **My cat:** white with orange patches down the back to the tail, and light orange stripes on the forehead and cheeks. It walks ahead, sits and looks back at you when you stop, and blinks. It changes outfit in every world: crown, swim ring and goggles, red scarf, neon visor, astronaut helmet, then halo and wings.
- **Two koi (Pisces):** one white and orange, one black and gold. They swim around each other in a yin-yang circle ahead of you, with scales and patterns drawn by a shader.

### Auto-updating from GitHub
- **Projects:** on every visit, the site reads my public repos and each repo's languages from the GitHub API.
  - Each repo becomes a framed painting with its own generated artwork, under a spotlight. Paintings alternate between the left and right walls.
  - As you walk past, the view turns toward the painting and an exhibit card shows the title, tags, description and links.
  - Clicking a painting opens the live site, or the code if there's no live site.
- **Catalogue:** every project also appears as a card. Repos created in the last 3 weeks are marked "new wing" and move to the front.
- **Skills:** my main skill groups are written by hand. Any new language in my repos, or a known tool named in a repo's description or topics, is added automatically under "Picked up from GitHub" and lit up as a neon sign.
- **Filters:** forks, archived repos, this repo, my typewriter site, and any repo with the topic `hide-from-portfolio` are skipped.
- **Caching and fallback:** results are cached in the browser for 1 hour. If GitHub can't be reached, the site uses the last cache or a built-in list of my projects.

### Details
- **Sound:** every world has its own background sound, built in the browser with the Web Audio API (no audio files), plus footsteps, chimes and whooshes. It can be turned on or off at any time.
- **Text and cursor effects:** split-letter and blur-in headings, shiny text, number counters, a glowing ribbon cursor trail, click sparks, a magnetic "say hello" button, glare on cards, and a circular "dreamwalker" ring that counts scroll progress.
- **Film look:** film grain, vignette and a live IST clock with the current mood in the header.
- **Phones and accessibility:** phones get fewer particles and a lighter bloom. If your system asks for reduced motion, the page animations and text effects are switched off. The 3D scene still runs.

## What I built and why

| Choice | Why |
|---|---|
| A real mirror reflection for the intro | The story is "who do you see when you look closer?". It needed to be a real reflection, not a picture. |
| A shader that reshapes the body | I couldn't sculpt a new model, so the shader uses the rig's bone weights to push out the chest, shoulders and arms and pull in the waist. |
| First person with only the legs and arms shown | Showing the torso up close blocks the view and looks wrong. Hiding it, as games do with a first-person body, lets you look down and see your own legs walking. |
| Cat built from metaballs | Soft blobs merge into a body that reads as fur, so I could animate legs, tail and sitting in code with no model file. |
| Artwork generated for each painting | A new repo gets a unique painting immediately, with nothing for me to design or upload. |
| Everything in one `index.html` | No build step and no server. GitHub Pages serves it as is. |
| A pixel-cleanup step before bloom | On some graphics cards, one bad pixel was spreading into a black box over the scene. The cleanup step removes bad pixels before the glow is added. |

## Architecture

```mermaid
flowchart LR
  V[Visitor] --> P[index.html on GitHub Pages]
  P -->|ES modules| CDN[jsDelivr: Three.js r170 + Xbot rig]
  P -->|on load| C{Cache younger than 1h?}
  C -- yes --> R[Render]
  C -- no --> API[GitHub REST API<br>/users/:user/repos<br>/repos/:repo/languages]
  API --> F[Filter: forks, archived, hidden]
  F --> R
  API -. fails .-> FB[Last cache or built-in list] --> R
  R --> M[Museum paintings + exhibit cards]
  R --> K[Catalogue cards]
  R --> S[Skills: hand-written + detected]
  subgraph Scene[Every frame]
    SC[Scroll position] --> W[Current world + progress]
    W --> CH[Walk path, animation blend, footsteps]
    CH --> CAM[Camera: third person at the mirror,<br>first person after]
    CAM --> FX[Render → pixel cleanup → bloom → output]
  end
```

## Tech stack

- **3D:**
  - Three.js r170: WebGL2, GLTFLoader, Reflector, MarchingCubes
  - Post-processing: EffectComposer, UnrealBloomPass and a ShaderPass
  - Custom GLSL hooked into the standard materials
- **Character:** the Xbot rig and its animations from the three.js examples
- **Sound:** Web Audio API, generated live in the browser
- **Data:** GitHub REST API (no login needed) and localStorage
- **UI:** HTML and CSS with vanilla JavaScript. No framework and no build step.
- **Hosting:** GitHub Pages

## Run it locally

```bash
git clone https://github.com/YazdaniHussain/portfolio.git
cd portfolio
python -m http.server 8000
# open http://localhost:8000
```

Opening `index.html` directly in the browser also works. You need an internet connection for Three.js, the body model and the GitHub data.

To change the content, edit the `CONFIG` block at the top of the script. It holds the GitHub username, hidden repos, contact links, project titles and descriptions, skill groups, hackathons, certifications, journey and music.

## Honest limits

- **It needs a real graphics card.** On weak laptops and older phones it can stutter. There is no low-quality mode yet besides lighter settings on phones.
- **GitHub API limits:** anonymous calls are limited to 60 per hour per visitor's network. One fresh visit uses one call for the repo list plus one per repo. Heavy refreshing can hit the limit, and then the site shows the cached or built-in list.
- **Updates can take up to an hour,** because of the 1-hour browser cache.
- **Skill detection is basic:** only languages and a fixed list of known tool names in repo descriptions and topics are recognised.
- **The museum shows up to 16 projects.** The catalogue lists all of them.
- **On touch screens you can't look around freely.** You see the scripted view and the idle look-down.
- **The body is a stock rig,** reshaped by a shader. It isn't a 3D scan of me.
- **Some sections are still empty:** certifications appear once I add them, and Instagram and resume links aren't filled in yet.
- **It doesn't work offline,** because Three.js and the rig load from a CDN.

## Roadmap

- [ ] Certifications and a resume link
- [ ] Gyroscope look-around on phones
- [ ] A quality toggle for weaker devices
- [ ] A custom 3D body model of my own
- [ ] My cat's name on its collar

## Author

**Yazdani Hussain**, a computer science engineer in the making. Builder, dreamer, Pisces.

[GitHub](https://github.com/YazdaniHussain) · [LinkedIn](https://www.linkedin.com/in/yazdani-hussain) · [Email](mailto:yazdanihussain1111@gmail.com) · [Typewriter site](https://yazdanihussain.github.io)
