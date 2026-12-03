# Abteilung7

Static website für die Bigband Abteilung 7

## Lokal entwickeln

Benötigt wird die Extended-Version von [Hugo](https://gohugo.io/installation/).
Nach dem Klonen des Repositories das Theme-Submodul laden:

```sh
git submodule update --init --recursive
```

Lokale Vorschau mit Live-Reload:

```sh
hugo server
```

Produktionsbuild:

```sh
hugo --minify
```

## Veröffentlichung

Pull Requests nach `main` werden auf einen erfolgreichen Hugo-Build geprüft.
Pushes auf `main` veröffentlichen den Build automatisch über GitHub Pages.
