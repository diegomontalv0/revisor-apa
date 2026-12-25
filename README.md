# Revisor de plan de tesis

A web page that checks the format, citations and APA 7 references of a thesis plan written in Word. It lists what to fix and where. It does not rewrite the text.

- Everything runs in the visitor's browser. The document is never uploaded, and the page blocks outside connections.
- It uses fixed rules, with no AI.
- It covers the thesis **plan** outline (2026 guide), not the full thesis.

## Publish on GitHub Pages

1. Create a **public** repository, for example `revisor-apa`.
2. Choose **Add file > Upload files** and upload `index.html` and `README.md`.
3. Go to **Settings > Pages**. Under *Branch* choose `main` and `/ (root)`, then **Save**.
4. After a minute or two the page is at `https://YOUR-USER.github.io/revisor-apa/`.

Never upload student documents to this repository. It is public.

## Change a rule

Open `index.html` and go to the section `1. REGLAS QUE SE PUEDEN CAMBIAR`:

- `REGLAS`: margins, font, size, spacing, indents, title length, character limits.
- `ESTRUCTURA`: sections the plan must have.
- `SIGLAS`: acronyms, to match a citation such as (MINEDU, 2016) with its reference.
- `TILDES`: words that are usually missing an accent.

The rules for punctuation and citations are in section 2, references in section 3, and the full document in section 5.
