# Evidență chirii

Aplicație instalabilă (PWA) pentru evidența a 5 locații închiriate: chirie în euro (perioadă de pe 1 sau 15, avans, termen lunar), facturi în lei (gaze, electricitate, TV, întreținere), totaluri separate și termene depășite.

Funcționează fără server: datele se salvează în browserul telefonului (localStorage). Nu trimite nimic nicăieri.

## Publicare pe GitHub Pages

1. Pune fișierele din acest folder în rădăcina repo-ului (`index.html`, `manifest.webmanifest`, `sw.js`, `icons/`).
2. Repo → Settings → Pages → Source: *Deploy from a branch*, branch `main`, folder `/ (root)`.
3. După un minut aplicația e la `https://NUME.github.io/NUME-REPO/`.

Pages gratuit cere repo public. Repo-ul conține doar codul, nu datele tale. Nu pune în el fișiere de backup.

## Instalare pe telefon

- **Android (Chrome):** meniul ⋮ → *Instalează aplicația* (sau *Adaugă pe ecranul principal*).
- **iPhone (Safari):** butonul Partajare → *Adaugă pe ecranul de pornire*.

Instalează întâi, apoi introdu datele. Pe iPhone, aplicația instalată are stocare separată de cea a filei din Safari.

## Backup

Datele există doar pe telefon. Apasă periodic **Salvează backup** și păstrează fișierul JSON într-un loc sigur (de exemplu în cloud, nu în repo-ul public). Pe un telefon nou, apasă **Restaurează backup** și alege fișierul.
