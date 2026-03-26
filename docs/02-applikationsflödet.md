# Applikationsflödet - Steg för steg

## Hur appen startar

Allt börjar i **index.html**. Det är den enda HTML-filen i hela projektet (det är så en SPA - Single Page Application - fungerar). Den innehåller en tom `<div id="root">` som React tar över.

```
index.html  →  src/main.jsx  →  RouterProvider  →  RootLayout  →  resten av komponenterna
```

### Steg 1: index.html
```html
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```
HTML-filen laddar `main.jsx` som en JavaScript-modul.

### Steg 2: main.jsx
```jsx
const router = createBrowserRouter([
  {
    path: '/',
    element: <RootLayout />,
    children: [
      {
        path: '/',
        element: <Posts />,
        loader: postsLoader,
        children: [
          { path: '/create-post', element: <NewPost />, action: newPostAction },
          { path: '/:id', element: <PostDetails />, loader: postDetailsLoader }
        ],
      },
    ],
  },
]);

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>
)
```
Här definieras hela appens routing-struktur med `createBrowserRouter`. Varje rutt kan ha en `loader` (hämtar data före rendering) och en `action` (hanterar formulärdata).

### Steg 3: RootLayout (rotlayouten)
RootLayout renderar:
- `<MainHeader />` - sidhuvudet med navigation
- `<Outlet />` - platshållare där barnrutter renderas

---

## Komponentträdet

Så här hänger komponenterna ihop:

```
RouterProvider
└── RootLayout
    ├── MainHeader          ← Visar rubrik + "New Post"-länk
    └── Outlet (Posts)      ← Huvudsidan
        ├── Outlet          ← Nästlad rutt (modal)
        │   ├── NewPost     ← Formuläret i modal (via /create-post)
        │   └── PostDetails ← Detaljvy i modal (via /:id)
        └── PostsList       ← Listar alla inlägg
            └── Post (x flera) ← Varje enskilt inlägg (kort med länk)
```

---

## Flöde: Visa inlägg (vid sidladdning)

```
1. Användaren besöker "/"
2. React Router kör postsLoader INNAN komponenten renderas
   → GET http://localhost:8080/posts
3. Backend svarar med en lista av inlägg (efter 1.5s fördröjning)
4. Posts-komponenten renderas med data tillgänglig via useLoaderData()
5. PostsList hämtar datan med useLoaderData() och renderar varje Post
6. Varje inlägg visas som en <Post />-komponent med en klickbar länk
```

**Vad händer om det inte finns några inlägg?**
En informationsruta visas med texten "There are no posts yet. Start adding some!"

---

## Flöde: Skapa ett nytt inlägg

```
1. Användaren klickar "New Post"-länken i MainHeader
   → React Router navigerar till /create-post

2. Posts-komponentens Outlet renderar NewPost (nästlad rutt)
   → NewPost visas i en Modal ovanpå inläggslistan

3. Användaren fyller i formuläret (text + författarnamn)

4. Användaren klickar "Submit"
   → React Routers Form-komponent triggar den exporterade action-funktionen
   → action: skickar POST till http://localhost:8080/posts med formulärdata
   → action: returnerar redirect('/') → navigerar tillbaka

5. React Router laddar om postsLoader automatiskt
   → Inläggslistan uppdateras med det nya inlägget
```

---

## Flöde: Visa inläggsdetaljer

```
1. Användaren klickar på ett inlägg (Post-kort)
   → React Router navigerar till /:id

2. postDetailsLoader körs INNAN rendering
   → GET http://localhost:8080/posts/:id

3. PostDetails renderas i en Modal med inläggets data

4. Om inlägget inte hittas → visar "Could not find post" med en "Okay"-länk
```

---

## Flöde: Stänga modalen

Det finns tre sätt att stänga modalen:

1. **Klicka på "Cancel"** (i NewPost) - `<Link to="..">` navigerar tillbaka
2. **Klicka på bakgrunden** (backdrop) - `useNavigate('..')` navigerar tillbaka
3. **Klicka på "Okay"** (i PostDetails vid fel) - `<Link to="..">` navigerar tillbaka

Alla använder React Routers relativa navigation (`..`) för att gå tillbaka till förälderrutten.

---

## Visuell sammanfattning

```
┌─────────────────────────────────────────┐
│             MainHeader                   │
│  [ikon]  React Poster  [New Post-länk]  │
├─────────────────────────────────────────┤
│                                         │
│   ┌──────────┐ ┌──────────┐ ┌────────┐ │
│   │  Post 1   │ │  Post 2   │ │ Post 3 │ │
│   │  "text"   │ │  "text"   │ │ "text" │ │
│   │  AUTHOR   │ │  AUTHOR   │ │ AUTHOR │ │
│   └──────────┘ └──────────┘ └────────┘ │
│                                         │
└─────────────────────────────────────────┘

     ↓ Klicka "New Post" eller ett inlägg ↓

┌─────────────────────────────────────────┐
│  ████████ MÖRK BAKGRUND ████████████████│
│  ██┌───────────────────────────┐████████│
│  ██│  Text                     │████████│
│  ██│  [textarea]               │████████│
│  ██│  Your name                │████████│
│  ██│  [input]                  │████████│
│  ██│  [Cancel]     [Submit]    │████████│
│  ██└───────────────────────────┘████████│
│  ████████████████████████████████████████│
└─────────────────────────────────────────┘
```
