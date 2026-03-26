# React Poster

En enkel social media-app byggd med React och React Router. Användare kan skapa inlägg, se en lista med alla inlägg och klicka på enskilda inlägg för att se detaljer - allt med modaler och klient-routing.

Projektet är byggt som en del av en React-kurs av Udemy och demonstrerar moderna React-mönster.

## Funktioner

- Visa alla inlägg i ett responsivt rutnät
- Skapa nya inlägg via en modal-dialog
- Visa inläggsdetaljer i en modal
- Klient-routing med React Router (inga sidladdningar)
- Data hämtas via loaders och skickas via actions (React Router-mönster)
- Backend-API med Express.js och JSON-fillagring

## Teknikstack

| Teknik             | Version | Roll                                      |
| ------------------ | ------- | ----------------------------------------- |
| React              | 19      | UI-bibliotek                              |
| React Router       | 7       | Routing med loaders, actions, nästlade rutter |
| Vite               | 8       | Byggverktyg och utvecklingsserver         |
| Express            | -       | Backend-API (dummy-backend/)              |
| CSS Modules        | -       | Komponent-scopad styling                  |
| react-icons        | 5       | Ikoner (MdPostAdd, MdMessage)             |

## Kom igång

### Förutsättningar

- Node.js (v18+)

### Installation och start

**1. Frontend:**
```bash
npm install
npm run dev
```
Körs på `http://localhost:5173`

**2. Backend (i separat terminal):**
```bash
cd dummy-backend
npm install
node app.js
```
Körs på `http://localhost:8080`

> Båda måste köras samtidigt för att appen ska fungera.

## Projektstruktur

```
src/
├── main.jsx                  # Startpunkt - router-konfiguration
├── index.css                 # Globala stilar
├── routes/                   # Route-komponenter
│   ├── RootLayout.jsx        # Layout med header + Outlet
│   ├── Posts.jsx             # Huvudsida + loader för alla inlägg
│   ├── NewPost.jsx           # Skapa inlägg (modal) + action
│   └── PostDetails.jsx       # Inläggsdetaljer (modal) + loader
└── components/               # Återanvändbara komponenter
    ├── MainHeader.jsx        # Sidhuvud med navigation
    ├── PostsList.jsx         # Listar inlägg från loader-data
    ├── Post.jsx              # Enskilt inläggskort med länk
    └── Modal.jsx             # Återanvändbar modal-wrapper

dummy-backend/
├── app.js                    # Express-server (GET/POST /posts)
├── data/posts.js             # Fil-I/O för posts.json
└── posts.json                # Datalagring
```

## API-endpoints

| Metod | Endpoint     | Beskrivning            |
| ----- | ------------ | ---------------------- |
| GET   | /posts       | Hämta alla inlägg      |
| GET   | /posts/:id   | Hämta ett inlägg       |
| POST  | /posts       | Skapa nytt inlägg      |

## Rutter

| Sökväg        | Komponent    | Beskrivning                              |
| ------------- | ------------ | ---------------------------------------- |
| /             | Posts        | Huvudsida med alla inlägg                |
| /create-post  | NewPost      | Modal med formulär (nästlad under Posts) |
| /:id          | PostDetails  | Modal med detaljer (nästlad under Posts) |

## Dokumentation

Detaljerad dokumentation (på svenska) finns i `docs/`-mappen:

1. **[Projektöversikt](docs/01-projektöversikt.md)** - Mappstruktur, teknikstack, uppstart
2. **[Applikationsflödet](docs/02-applikationsflödet.md)** - Steg-för-steg flöden med diagram
3. **[React-koncept](docs/03-react-koncept-förklarade.md)** - Koncept förklarade med kodexempel
4. **[Komponent-guide](docs/04-komponent-guide.md)** - Varje komponent förklarad i detalj
5. **[Backend och dataflöde](docs/05-backend-och-dataflöde.md)** - API, CORS och datamodell

## Scripts

```bash
npm run dev       # Starta utvecklingsserver
npm run build     # Bygg för produktion
npm run preview   # Förhandsgranska produktionsbygge
npm run lint      # Kör ESLint
```
