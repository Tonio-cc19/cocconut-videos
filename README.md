# cocconut-videos

Vidéos du site [Cocconut Flix](https://tonio-cc19.github.io/Cocconut-Flix/).

Le site (dépôt `cocconut-flix`) lit les films et épisodes ici, pour ne pas dépasser la limite d'environ 1 Go par site GitHub Pages.

- Un dossier par film ou épisode : `index.m3u8`, `init.mp4` et les morceaux `sNNN.m4s` (qualité d'origine).
- Dans `catalogue.json` du site, le champ `hls` pointe vers `https://tonio-cc19.github.io/cocconut-videos/DOSSIER/index.m3u8`.
- Ne pas supprimer ni renommer un dossier utilisé par le catalogue.
