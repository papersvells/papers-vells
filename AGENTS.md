# Papers Vells — Context del projecte

## Què és

Arxiu de premsa antiga catalana (1899–1938). Web estàtica feta amb **Hugo**, desplegada a **GitHub Pages** al domini **`https://papersvells.cat/`**. El tema és custom (no és un tema extern).

**`baseURL` de `hugo.toml` és la font de veritat de l'URL pública:** d'ella surten
`rel=canonical`, `og:url`, `og:image`, els enllaços absoluts de CSS/JS/imatges i les
URL del `sitemap.xml` i de l'`index.xml`.

## Compilació local

Executa les ordres des de l'arrel del repositori:

```bash
hugo --minify # genera el lloc a public/
hugo server   # servidor local
```

## Desplegament a GitHub Pages

El lloc es publica amb GitHub Actions, no amb una branca `gh-pages`. La configuració
és a `.github/workflows/hugo.yml`:

- Cada `push` a `main` inicia el desplegament; també es pot executar manualment des
  de la pestanya Actions (`workflow_dispatch`).
- El job de build instal·la Hugo Extended `0.164.0` i Dart Sass, compila amb
  `hugo --minify` i puja `public/` com a artefacte de GitHub Pages.
- Un segon job publica l’artefacte amb `actions/deploy-pages`; necessita els permisos
  `pages: write` i `id-token: write`. Els desplegaments es serialitzen amb el grup
  `pages`.
- GitHub Pages té com a font de publicació `GitHub Actions`, serveix el domini
  personalitzat `papersvells.cat` i té **Enforce HTTPS** activat.
- La URL canònica generada pel build prové de `baseURL` a `hugo.toml`; el workflow
  no la sobreescriu. Mantén la versió local de Hugo alineada amb `HUGO_VERSION`.

## Git: cada commit s'ha de pujar

**Sempre que es faci un commit, cal pujar-lo a GitHub immediatament** (no deixar
commits locals pendents). GitHub Pages es desplega automàticament amb el push a
`origin/main`.

Abans de fer un commit, revisa `git status --short` i `git diff --cached`.
Prepara només els fitxers de la tasca amb `git add -- <fitxers>` i puja el commit
amb `git push`. Evita `../pujar-a-github.sh`: fa `git add .` i pot incloure fitxers
locals aliens a la tasca.

## Domini, canonical i redireccions

**Domini canònic: `https://papersvells.cat/`**, sense `www`, amb barra final.

### Qui fa què

| Capa | Funció | On viu |
|---|---|---|
| `baseURL = 'https://papersvells.cat/'` | Font de veritat de totes les URL absolutes | `hugo.toml` (repo) |
| `{{ .Permalink }}` | `rel=canonical` de cada pàgina | `themes/.../baseof.html` |
| `Sitemap:` | Assenyala el sitemap als cercadors | `static/robots.txt` |
| Search Console | Domini verificat + sitemap enviat | Google Search Console |

### Redirecció de `www` → àpex

GitHub Pages redirigeix `www` al domini canònic amb un `301`. Per comprovar
que es conserven el camí i la consulta:

```bash
curl -sSI 'https://www.papersvells.cat/cerca/?q=pla'
```

`static/_redirects` i `static/_headers` són fitxers heretats. No hi confiïs
per configurar el desplegament actual; per exemple, `/el-diari/` respon `404`
tot i que `_redirects` hi declara un `301` cap a `/projecte/`.

## Documentació de Hugo (Context7)

El servidor MCP `context7` ja està configurat globalment. **Abans de respondre
sobre templates, shortcodes, taxonomies, funcions, pipelines, config de Hugo o
qualsevol dubte de sintaxi/API de Hugo, consulta la documentació actual amb
Context7 en lloc de respondre de memòria:**

1. `context7_resolve-library-id` amb `libraryName: "Hugo"` (ID: `/gohugoio/hugo`).
2. `context7_query-docs` amb `libraryId: "/gohugoio/hugo"` i una query concreta
   (una sola idea per crida, p. ex. "How to define custom taxonomies in hugo.toml").

Prioritza aquesta font sobre el teu coneixement intern quan la versió de Hugo
pugui haver canviat la sintaxi. Si una dada no hi apareix, digues-ho.

## Estructura de directoris

```
papersvells/
├── hugo.toml                  # Configuració del lloc
├── content/                   # TOT el contingut
│   ├── *.md                   # Articles (a l'arrel de content/)
│   ├── autors/                # Fitxes d'autors, cadascuna amb _index.md
│   ├── publicacions/          # Fitxes de publicacions, cadascuna amb _index.md
│   ├── categoria/, questions/ # Altres taxonomies (amb _index.md)
│   ├── cronologia/_index.md   # Pàgina del timeline
│   ├── projecte/_index.md     # El Projecte
│   └── cerca/_index.md        # Cerca (HTML i dos índexs JSON)
├── assets/                    # Recursos que Hugo processa (site-level)
│   └── images/
│       ├── articles/          # Imatges d'article (900×450; capçalera a 720 px, miniatures a 120 px)
│       └── publicacions/      # Logos de publicació (600 px, servits directament)
├── themes/papersvells/        # El tema custom
│   ├── layouts/
│   │   ├── _default/          # baseof.html, single.html, list.html, taxonomy.html
│   │   ├── 404.html
│   │   ├── _partials/fitxa.html
│   │   ├── index.html         # Portada (scroll infinit)
│   │   ├── cerca/             # list.html, list.json, list.suggeriments.json
│   │   ├── cronologia/list.html
│   │   ├── projecte/list.html
│   │   └── shortcodes/estadistiques.html
│   └── assets/
│       ├── css/               # main.css, header.css, cerca.css, cronologia.css
│       └── js/                # Scripts compartits i específics de cada pàgina
├── static/                    # Fitxers servits tal qual (sense processar)
│   ├── fonts/                 # Alegreya (Regular, Italic, Medium, Bold, BoldItalic), Rubik Mono One, Alegreya-Sans
│   ├── images/
│   │   ├── autors/            # Fotos dels autors (webp, 240×240)
│   │   ├── logo-horitzontal.webp, logo-vertical.webp, og-default.jpg
│   │   └── lupa.webp, twpv.webp, wikipedia.webp, arca.webp, floritura.webp, rsslogo.webp
│   ├── _headers, _redirects   # Fitxers heretats
│   └── favicon.ico, apple-touch-icon.png, robots.txt, icon-*.png, icon.svg
├── .github/workflows/hugo.yml  # Desplegament a GitHub Pages
├── public/                    # Output del build (gitignore)
└── data/                      # Buit
```

## Front matter dels articles

```yaml
---
title: "Títol de l'article"
autors: ["Nom de l'Autor"]         # Array (pot tenir 1+ elements)
publicacions: ["Nom de la Revista"] # Array
date: 1925-03-18                    # Data històrica original
publicat: 2019-08-14                # Data de publicació al web (ordenació portada)
categoria: "Assaig"                 # Taxonomy
slug: "autor-slug/titol-slug"       # URL personalitzada
image: "fitxer.webp"                # Imatge de capçalera (opcional)
description: "Text breu"            # Meta descripció (opcional)
draft: false

# Camps opcionals:
tema: "Descripció del context"
serie: "Nom de la sèrie"
respon_a: "Títol de l'article al qual respon"
respostes: true
questions: ["Premi Crexells de 1928"]  # Taxonomy (array)
autors_citats: ["Nom A", "Nom B"]      # Array d'autors esmentats (no és taxonomy, és camp de text)
---
```

**IMPORTANT:** `autors_citats` NO és una taxonomy — és un camp array normal que s'usa al template per trobar articles on surt un autor esmentat.

## Taxonomies (definides a hugo.toml)

| Taxonomy       | Ús                                      | Ordenació         |
|----------------|------------------------------------------|--------------------|
| `autors`       | Fitxes d'autors                         | `Params.cognom` asc |
| `publicacions` | Nom de la revista/diari                  | Alfabètica         |
| `questions`    | Qüestions/debats (ex: Premi Crexells)   | Alfabètica         |
| `categoria`    | Gènere de l'article (Assaig, Ressenya…) | Alfabètica         |
| `tags`         | Etiquetes (poc usat)                     | Alfabètica         |

## Estructura d'un autor

```
content/autors/josep-pla/
└── _index.md
```

```yaml
---
title: "Josep Pla"
cognom: "Pla"
bio: "Escriptor i periodista de Palafrugell (1897–1981)..."
wikipedia: "https://ca.wikipedia.org/wiki/Josep_Pla_i_Casadevall"
---
```

- `cognom` és clau: s'usa per ordenar la graella d'autors
- `wikipedia` és opcional: si existeix, es mostra icona de Viquipèdia

## Estructura d'una publicació

```yaml
---
title: "La Veu de Catalunya"
bio: "La Veu de Catalunya va ser un destacat diari..."
wikipedia: "https://ca.wikipedia.org/wiki/La_Veu_de_Catalunya"
arca: "https://arca.bnc.cat/arcabib_pro/ca/consulta/registro.do?id=2321"
---
```

- `arca` és opcional: enllaç al registre de la publicació a ARCA (Arxiu de Revistes
  Catalanes Antigues). Es mostra com a insígnia al costat de la de Viquipèdia i
  s'afegeix al `sameAs` del JSON-LD. Ha de ser la URL completa
  (`https://arca.bnc.cat/arcabib_pro/ca/consulta/registro.do?id=NNNN`), triada de
  manera que el període del registre cobreixi els articles publicats al web
  (algunes capçaleres tenen diversos registres, un per etapa). Per obtenir l'id:
  cerca el títol a https://arca.bnc.cat, obre la fitxa i copia el `id=` de la URL
  del registre

## Convencions de noms de fitxers

- Articles: `YYYY-MM-DD_publicacio_autor_-_titol.md` (guions, sense accents al fitxer)
- Imatges d'autors: `<slug-sense-accents>.webp`, a `static/images/autors/`
- Imatges de publicacions: `<slug>.webp` — **600px d'ample** (es serveixen directament, sense
  resize de Hugo; exporta sempre els logos nous a 600px). Virolles a `assets/images/publicacions/`
- Imatges d'articles: `<mateix-nom-del-fitxer-md>.webp` (900×450, a `assets/images/articles/`).
  L'original fa de màster: el hero se serveix com a variant de 720px (`.Resize "720x webp q82"`)
  i el timeline en genera miniatures de 120px amb `images.Fill`

## IMPORTANT: carpetes de termes amb accents/apòstrofs

Per crear una fitxa nova a `content/autors/` o `content/publicacions/`, copia el
nom exacte del terme tal com apareix al front matter dels articles, amb els
accents i els apòstrofs. Per exemple, `content/autors/Lluís Nicolau d'Olwer/`
correspon a `/lluis-nicolau-dolwer/`.

El repositori també té fitxes amb carpetes que ja fan servir el slug, com
`content/autors/josep-pla/`. Edita la fitxa existent i comprova al build
que la URL, la biografia i la llista d'articles són les esperades.

## Layouts clau

Rutes de fitxer relatives a `themes/papersvells/layouts/`:

| Ruta                   | Layout                         | Què fa                              |
|------------------------|--------------------------------|--------------------------------------|
| `/`                    | `index.html`                   | Portada, graella 4 columnes, scroll infinit |
| `/josep-pla/`          | `_default/taxonomy.html` (vista individual) | Fitxa d'autor i articles |
| `/publicacions/`       | `_default/taxonomy.html`       | Graella de logos                    |
| `/autors/`             | `_default/taxonomy.html`       | Graella d'avatars circulars B/N     |
| `/questions/`          | `_default/taxonomy.html`       | Llista de targetes amb anys         |
| `/categoria/`          | `_default/taxonomy.html`       | Llista de targetes sense anys       |
| `/<autor>/<article>/`  | `_default/single.html`         | Article amb fitxa documental        |
| `/cerca/`              | `cerca/list.html`               | Cerca client-side                   |
| `/cronologia/`         | `cronologia/list.html`          | Cronologia d'articles               |
| `/projecte/`           | `projecte/list.html`            | El Projecte i xifres del catàleg    |
| `/404.html`            | `404.html`                     | «Potser buscaves»: cerca rutes similars (Levenshtein) |

## CSS i JS

- **CSS:** bundles via Hugo Pipes. `base.css` = `header.css` + `main.css` (a totes les pàgines);
  `cerca.css` (a `/cerca/` i 404) i `cronologia.css` (a `/cronologia/`) es carreguen només on cal,
  via el bloc `css-extra` de `baseof.html`. Minified + fingerprinted.
- **JS (`themes/papersvells/assets/js/`):** `principal.js` = concatenació de `menu.js` (hamburguesa)
  i `header-scroll.js` (hide on scroll), a totes les pàgines. Específics: `portada.js`,
  `cronologia.js`, `fitxa.js`, `cerca.js` (a `/cerca/` i 404) i `suggeriments.js` (només 404).
  Els fitxers JS es minifiquen i reben una empremta al nom.
- **Índexs de cerca:** `/cerca/index.json` (text complet, el carrega `cerca.js`) i
  `/cerca/suggeriments.json` (URL, títol i secció, el carrega `suggeriments.js`).
  Al 404 l'índex gros **no es demana** fins que l'usuari escriu (`data-cerca-diferida`).
- **Font principal:** Alegreya (serif) + Rubik Mono One (metadades) + Alegreya-Sans (nav)
- **Color accent:** `#973330` (vermell fosc)

## Cerca

Funciona 100% client-side:
1. Hugo genera `/cerca/index.json` amb array de {t, u, a, p, d, x} (títol, URL, autors, publicacions, data, text pla)
2. `cerca.js` carrega el JSON una sola vegada i filtra amb `String.includes()`
3. Hi ha 3 seccions: articles, autors, publicacions

## Notes importants

- L'ordenació de la portada és per `Params.publicat` (data de pujada al web), NO per `Date` (data històrica)
- El camp `autors_citats` permet trobar articles on surt un autor esmentat (secció «Ha estat citat en…» de `taxonomy.html`)
- El shortcode `{{< estadistiques >}}` calcula les xifres del catàleg (articles,
  autors, publicacions i període) a partir del contingut.
- El theme NO té fitxer `theme.toml` ni `package.json` — és totalment custom
- `.gitignore`: `public/`, `/resources/_gen/`, `/.hugo_build.lock`, `/skills-lock.json`. `public/` ja no es versiona
