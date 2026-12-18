# Note per Claude

## Versioni
- Ogni aggiornamento dell'app incrementa la versione (semver, es. 1.0.2 → 1.0.3)
  nel file `VERSION`, nella stessa pull request della modifica.
- Il tag `vX.Y.Z` lo crea `.github/workflows/tag.yml` al push su `main`, se non
  esiste già; poi avvia `.github/workflows/docker.yml` (immagine
  `ghcr.io/angelc112/housefunds:X.Y.Z`) e `.github/workflows/release.yml`
  (zip nella release GitHub). Non creare tag a mano.
