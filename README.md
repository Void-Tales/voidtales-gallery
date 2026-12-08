# Void Tales Gallery

![VoidTales Gallery Banner](./public/images/githeader.webp)

![Astro 7](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)
![Preact](https://img.shields.io/badge/Preact-673AB8?logo=preact&logoColor=white)
![Node ≥ 22.12](https://img.shields.io/badge/Node-%E2%89%A5%2022.12-5FA04E?logo=node.js&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?logo=pnpm&logoColor=white)
![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-a78bfa)

The screenshot gallery of the Void Tales Minecraft server, live at
[gallery.voidtales.win](https://gallery.voidtales.win).

This is an internal tool of the Void Tales team, built for this one site. It is not a template
and we don't support running it anywhere else. The code is public so anyone can see how the
gallery works, report problems and send fixes.

## Contributing

- Spotted a typo, a broken link or a bug? Open an issue, or a pull request if you can fix it.
- One change per pull request, and say what you checked. `pnpm run check`, `pnpm run stylelint`
  and `pnpm test` must pass, plus `node --test api/server.test.js` if you touched `api/`.
- A fresh clone has no screenshots; `pnpm run gen:testdata` adds dummy images.
- A merge into `main` goes live right away, so a maintainer merges after review.

Questions: [Discord](https://discord.gg/QEMQsFect6).

## License

[CC BY-NC-SA 4.0](LICENSE)
