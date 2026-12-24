# plot_twist

Le mie risposte a **Oh, plot!**, la sfida mensile di dataviz di
[Plot Twist Dataviz Lab](https://www.instagram.com/plottwist_datavizlab/).

Una cartella per ogni mese, ogni cartella è una pagina statica autonoma.

| Mese | Progetto | Tema |
| --- | --- | --- |
| Agosto 2026 | [Dieci minuti fermo a osservare](august_26/) | people watching |
| Settembre 2026 | [Long way to a good show](september_26/) | destinazioni da sogno |

## Agosto 2026 — Dieci minuti fermo a osservare

Dieci minuti su una panchina dei Giardini Cavour di Torino, dalle 17.10 alle
17.20, con il battito cardiaco misurato in relazione agli avvistamenti di cani.
Il tracciato scorre in tempo reale: a ogni cane l'animazione si ferma, la foto
entra in stop-motion e poi si aggancia alla timeline.

Interfaccia in italiano e inglese. Le foto dei cani si possono sostituire
trascinando un'immagine su una qualsiasi anteprima: la sostituzione resta salvata
nel browser (`localStorage`).

Nessuna dipendenza, nessun build step: HTML, CSS e JavaScript vanilla.
`dieci-minuti.dc.html` è il canvas Claude Design da cui è partito il progetto,
conservato come sorgente (non è la pagina da aprire).

## Settembre 2026 — Long way to a good show

Un grafico statico: otto destinazioni da sogno, la distanza da Torino e la
probabilità (inventata) di vederci un concerto di Kendrick Lamar. Il grafico è
un'immagine, in inglese; testi, tabella e descrizione sono in due lingue dentro
`september_26/index.html`.

## Lingua

Le pagine si aprono in italiano. Con `?lang=en` in fondo all'indirizzo si aprono
in inglese, per esempio `august_26/?lang=en`.

## Sviluppo in locale

Serve un server statico — aprendo i file con `file://` le foto non si caricano.

```bash
python3 -m http.server 8000
```

Poi apri <http://localhost:8000>.

## Pubblicazione

Il sito è pubblicato con GitHub Pages dal branch `main`, cartella `/ (root)`.
Il file `.nojekyll` disattiva l'elaborazione Jekyll, che non serve.
