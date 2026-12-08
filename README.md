# Proposte di Tesi (LM) — PHuSe Lab

Catalogo delle proposte di tesi di Laurea Magistrale nell’area **Health, AI e Multimedia Analysis** (Prof. Giuliano Grossi, Dipartimento di Informatica, Università degli Studi di Milano).

- **Sito pubblicato:** https://giulianogrossi.github.io/proposte_tesi/
- **Generatore:** [Quarto](https://quarto.org/) (`project.type: book`, output HTML + PDF scaricabile)

## Struttura della repository

- `_quarto.yml` — configurazione del libro (capitoli, lingua italiana, output HTML/PDF, footer, download PDF)
- `_brand.yml` e `styles.css` — palette colori e stile grafico HTML
- `index.qmd` — introduzione, tabella riepilogativa delle proposte e contatti
- `*.qmd` — singole schede di proposta tesi
- `_template_tesi.qmd` — modello pronto per aggiungere una nuova proposta (ignorato da Quarto durante la build)
- `references.qmd` e `references.bib` — bibliografia unificata in fondo al libro
- `images/` e `papers/` — figure e documenti di riferimento

## Come aggiungere una nuova proposta

1. Copiare `_template_tesi.qmd` in `nuova_proposta.qmd` e compilarne i contenuti (usando `.tag-teorica`, `.tag-sperimentale` o `.tag-integrata`).
2. Salvare eventuali immagini in `images/` aggiungendo sempre una didascalia e l’attributo `fig-alt`.
3. Registrare `nuova_proposta.qmd` sotto `book.chapters` in `_quarto.yml` (prima di `references.qmd`).
4. Aggiungere una riga corrispondente alla tabella in `index.qmd`.
5. Aggiungere eventuali voci BibTeX in `references.bib`.

## Anteprima, build e pubblicazione

```bash
# Anteprima locale con live reload
quarto preview

# Compilazione completa (HTML + PDF in _book/)
quarto render

# Pubblicazione su GitHub Pages (branch gh-pages)
quarto publish gh-pages
```

> Nota: `main` contiene i sorgenti; `gh-pages` contiene il sito compilato. Dopo una modifica conviene committare e fare push su `main`, poi eseguire `quarto publish gh-pages`.
