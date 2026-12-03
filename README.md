# Yazdani Hussain — Dreamwalker

### 🔗 Live: **[yazdanihussain.github.io/portfolio](https://yazdanihussain.github.io/portfolio/)**

A 3D interactive portfolio you walk through. A glowing sun man looks into a mirror, steps through it, and from then on you see the world through his eyes. A white-and-orange cat guides him through six dream worlds, with two koi alongside him (Pisces).

| World | What's inside |
|---|---|
| 0 · The Mirror | The sun man meets his reflection |
| I · The Poolrooms | Liminal pools, the 2am builder |
| II · The Museum at the End of the World | Every GitHub repo hung as a painting; click one to open it |
| III · Neon Fog | Skills as neon signs in the rain |
| IV · The Void | Hackathons and wins among the stars |
| V · The Sky | Stairs into the clouds, and "Let's get in touch" |

## Auto-updating
The site reads my public GitHub repos and their languages on every visit:
- **New repo** → a new painting in the Museum and a new catalogue card.
- **New language or tool** → a new skill sign.
- Forks, archived repos, and repos with the topic `hide-from-portfolio` are skipped.

## Built with
Three.js (WebGL, custom GLSL shaders, bloom), Web Audio API (generated soundscapes for each world), the GitHub REST API, and vanilla JS. Everything is in one `index.html` file, with no build step.

## Run locally
```bash
python -m http.server 8000
# open http://localhost:8000
```
Best with sound on and a mouse: move the cursor down to look at yourself.

## Contact
[Email](mailto:yazdanihussain1111@gmail.com) · [LinkedIn](https://www.linkedin.com/in/yazdani-hussain) · [GitHub](https://github.com/YazdaniHussain)
