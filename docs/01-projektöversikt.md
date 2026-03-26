# Projektöversikt - React Crash Course

## Vad är det här projektet?

Det här är en enkel "social media"-app byggd med **React**, **React Router** och **Vite**. Användare kan skapa korta inlägg (posts) med en text och ett författarnamn, samt klicka på inlägg för att se detaljer. Appen har en **backend-server** (Express.js) som lagrar inläggen i en JSON-fil.

Projektet visar grundläggande React-koncept:

- Komponenter och komponentträd
- React Router med nästlade rutter, loaders och actions
- Hämta och skicka data till ett API via loaders/actions
- CSS Modules för styling
- Villkorlig rendering (visa/dölj element)
- Modaler via nästlade rutter

---

## Mappstruktur

```
react-crash-course/
├── src/                          ← All frontend-kod
│   ├── main.jsx                  ← Startpunkt - sätter upp router och renderar appen
│   ├── index.css                 ← Globala stilar (bakgrund, typsnitt)
│   ├── routes/                   ← Route-komponenter
│   │   ├── RootLayout.jsx        ← Rotlayout med MainHeader + Outlet
│   │   ├── Posts.jsx             ← Huvudsidan - loader hämtar alla inlägg
│   │   ├── NewPost.jsx           ← Formulär i modal - action skapar nytt inlägg
│   │   ├── NewPost.module.css
│   │   ├── PostDetails.jsx       ← Detaljvy i modal - loader hämtar enskilt inlägg
│   │   └── PostDetails.module.css
│   └── components/               ← Återanvändbara komponenter
│       ├── MainHeader.jsx        ← Sidhuvud med titel och "New Post"-länk
│       ├── MainHeader.module.css
│       ├── PostsList.jsx         ← Visar inlägg via useLoaderData
│       ├── PostList.module.css
│       ├── Post.jsx              ← Enskilt inlägg (kort) med länk till detaljer
│       ├── Post.module.css
│       ├── Modal.jsx             ← Modal-wrapper med useNavigate
│       └── Modal.module.css
├── dummy-backend/                ← Backend-server
│   ├── app.js                    ← Express-server med API-endpoints
│   ├── data/posts.js             ← Läs/skriv-logik för posts.json
│   └── posts.json                ← Datalagring (JSON-fil)
├── public/                       ← Statiska filer (ikoner)
├── index.html                    ← HTML-mall som laddar React
├── package.json                  ← Projektets beroenden
└── vite.config.js                ← Vite-konfiguration
```

---

## Teknikstack

| Teknik              | Roll                                         |
| ------------------- | -------------------------------------------- |
| **React 19**        | UI-bibliotek - bygger gränssnittet           |
| **React Router 7**  | Routing med loaders, actions och nästlade rutter |
| **Vite 8**          | Byggverktyg - snabb utvecklingsserver        |
| **Express**         | Backend-server (dummy-backend/)              |
| **CSS Modules**     | Komponent-specifik styling                   |
| **react-icons**     | Ikoner i gränssnittet (MdPostAdd, MdMessage) |

---

## Hur man startar projektet

**Frontend** (i projektets rotmapp):
```bash
npm install
npm run dev
```
Öppnas på `http://localhost:5173`

**Backend** (i dummy-backend/):
```bash
cd dummy-backend
npm install
node app.js
```
Körs på `http://localhost:8080`

> Båda måste köras samtidigt för att appen ska fungera fullt ut.
