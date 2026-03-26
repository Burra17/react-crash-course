# Komponent-guide - Varje fil förklarad

Här går vi igenom varje komponent i projektet och förklarar vad den gör.

---

## main.jsx - Startpunkten

```jsx
import React from 'react'
import ReactDOM from 'react-dom/client'
import { RouterProvider, createBrowserRouter } from 'react-router-dom'

import NewPost, { action as newPostAction } from './routes/NewPost'
import RootLayout from './routes/RootLayout'
import './index.css'
import Posts, { loader as postsLoader } from './routes/Posts'
import PostDetails, { loader as postDetailsLoader } from './routes/PostDetails'

const router = createBrowserRouter([...]);

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <RouterProvider router={router} />
  </React.StrictMode>
)
```

**Vad händer här?**
- `createBrowserRouter` definierar hela appens routing-struktur med nästlade rutter
- Varje rutt kan ha `loader` (hämtar data) och `action` (hanterar formulär)
- `RouterProvider` kopplar routern till React-appen
- `StrictMode` varnar om potentiella problem under utveckling
- `import './index.css'` laddar de globala stilarna

---

## RootLayout.jsx - Rotlayouten

**Ansvar:** Tillhandahåller appens grundstruktur med header och plats för barnrutter.

**Renderar:**
```
<>
  <MainHeader />     ← Sidhuvud (visas alltid)
  <Outlet />         ← Här renderas den aktiva barnrutten (Posts)
</>
```

**Nyckelinsikt:** `Outlet` är React Routers sätt att visa barnrutter. RootLayout vet inte *vad* som ska visas - det bestäms av den aktiva URL:en.

---

## Posts.jsx - Huvudsidan

**Ansvar:** Visar inläggslistan med en Outlet för modaler (NewPost, PostDetails).

**Loader:** Hämtar alla inlägg via `GET http://localhost:8080/posts` **innan** komponenten renderas.

**Renderar:**
```
<>
  <Outlet />         ← Nästlad rutt: NewPost eller PostDetails (modal)
  <main>
    <PostsList />    ← Listar alla inlägg
  </main>
</>
```

**Nyckelinsikt:** Genom att ha `<Outlet />` ovanför PostsList renderas modaler (NewPost, PostDetails) som överläggsrutor ovanpå inläggslistan.

---

## MainHeader.jsx - Sidhuvudet

**Ansvar:** Visar logotypen, titeln och navigeringslänk för att skapa nytt inlägg.

**Innehåll:**
- `<MdMessage />`-ikon + titeln "React Poster"
- En `<Link to='/create-post'>` som navigerar till formulärrutten

**Styling:** `MainHeader.module.css` - flexbox-layout, lila knapp med hover-effekt.

**Nyckelinsikt:** Använder `<Link>` istället för `<button>` + onClick. React Router hanterar navigeringen.

---

## PostsList.jsx - Listar inlägg

**Ansvar:** Hämtar loader-data och visar alla inlägg i ett rutnät.

**Hooks:**
- `useLoaderData()` - hämtar inlägg som laddats av Posts-komponentens loader

**Två tillstånd i rendering:**

1. **Har inlägg** (`posts.length > 0`):
   → Visar ett rutnät med `<Post />`-komponenter

2. **Inga inlägg** (`posts.length === 0`):
   → Visar "There are no posts yet. Start adding some!"

**Nyckelinsikt:** Ingen `useEffect` eller `useState` behövs! React Routers loader hanterar all datahämtning.

---

## Modal.jsx - Popup-rutan

**Ansvar:** En återanvändbar modal (popup) med mörk bakgrund.

**Props som tas emot:**
- `children` - innehållet som visas i modalen (NewPost eller PostDetails)

**Hooks:**
- `useNavigate()` - för att navigera tillbaka vid klick på bakgrunden

**Struktur:**
```jsx
<>
  <div className={classes.backdrop} onClick={closeHandler} />   {/* Mörk bakgrund */}
  <dialog open className={classes.modal}>                        {/* Popup-rutan */}
    {children}                                                   {/* Formuläret */}
  </dialog>
</>
```

**Beteende:** Klickar du på den mörka bakgrunden (backdrop) navigeras du tillbaka med `navigate('..')`, vilket stänger modalen.

---

## NewPost.jsx - Formuläret

**Ansvar:** Formulär där användaren skriver text och författarnamn. Renderas i en Modal.

**Komponenter:**
- `<Modal>` - wrapper för modalen
- `<Form method='post'>` - React Routers Form-komponent

**Fält:**
- `textarea` med `name="body"` - inläggets text
- `input` med `name="author"` - författarnamn

**Knappar:**
- `<Link to="..">Cancel</Link>` - navigerar tillbaka (stänger modalen)
- `<button>Submit</button>` - triggar action-funktionen

**Action-funktion:**
```jsx
export async function action({ request }) {
  const formData = await request.formData();
  const postData = Object.fromEntries(formData);
  await fetch('http://localhost:8080/posts', {
    method: 'POST',
    body: JSON.stringify(postData),
    headers: { 'Content-type': 'application/json' },
  });
  return redirect('/');
}
```

**Flöde:**
1. Formuläret skickas → React Router anropar action
2. `request.formData()` hämtar fältens data (name-attributen)
3. `Object.fromEntries(formData)` konverterar till `{ body: "...", author: "..." }`
4. Data skickas till backend via POST
5. `redirect('/')` navigerar tillbaka och triggar en omladdning av postsLoader

---

## PostDetails.jsx - Detaljvy

**Ansvar:** Visar detaljer för ett enskilt inlägg i en modal.

**Hooks:**
- `useLoaderData()` - hämtar inlägget från loadern

**Loader-funktion:**
```jsx
export async function loader({ params }) {
  const response = await fetch('http://localhost:8080/posts/' + params.id);
  const resData = await response.json();
  return resData.post;
}
```

**Två tillstånd:**
1. **Inlägg hittat** → Visar författare och text i en Modal
2. **Inlägg ej hittat** (`!post`) → Visar "Could not find post" med en "Okay"-länk

---

## Post.jsx - Ett enskilt inlägg

**Ansvar:** Visar ett enskilt inlägg som ett lila kort med en klickbar länk.

**Props som tas emot:**
- `id` - inläggets ID (används i länken)
- `author` - författarens namn
- `body` - inläggets text

**Rendering:**
```jsx
<li className={classes.post}>
  <Link to={id}>
    <p className={classes.author}>{author}</p>
    <p className={classes.text}>{body}</p>
  </Link>
</li>
```

Klickar man på kortet navigeras man till `/:id` som renderar PostDetails i en modal.

**CSS-detalj:** Varje Post har en `animate-in`-animation som får kortet att glida in och fade:a in.

---

## Sammanfattning: Dataflödet genom komponenterna

```
URL ändras (navigering)
    │
    ▼
React Router kör loader (hämtar data från backend)
    │
    ▼
Komponent renderas med data tillgänglig via useLoaderData()
    │
    ├── RootLayout
    │   ├── MainHeader ──(Link)──► URL: /create-post
    │   └── Outlet
    │       └── Posts
    │           ├── Outlet
    │           │   ├── NewPost ──(Form action)──► POST till backend ──► redirect('/')
    │           │   └── PostDetails ──(loader)──► GET från backend
    │           └── PostsList
    │               └── Post ──(Link)──► URL: /:id
    │
    ▼
Vid redirect('/') → React Router kör postsLoader igen → listan uppdateras
```

**Data hämtas via loaders** (innan rendering) och **formulärdata hanteras via actions** (vid submit). React Router sköter omladdning av data automatiskt efter en action.
