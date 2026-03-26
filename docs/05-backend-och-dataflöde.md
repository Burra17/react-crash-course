# Backend och dataflöde

## Översikt

Projektet har en enkel **Express.js-backend** som fungerar som ett API. Den tar emot och skickar data i JSON-format och sparar allt i en lokal fil (`posts.json`).

```
┌──────────────┐         HTTP          ┌──────────────────┐
│   React-app  │  ◄──── JSON ────►    │  Express-server   │
│  (port 5173) │                       │   (port 8080)     │
└──────────────┘                       └────────┬─────────┘
                                                │
                                         ┌──────▼──────┐
                                         │ posts.json   │
                                         │ (datalagring)│
                                         └─────────────┘
```

---

## API-endpoints

Backend-servern har tre endpoints:

### GET /posts - Hämta alla inlägg
```
Begäran:  GET http://localhost:8080/posts
Svar:     { "posts": [{ "body": "...", "author": "...", "id": "..." }, ...] }
```
> Har en inbyggd **1.5 sekunders fördröjning** för att simulera en långsam server (så man kan testa laddningstillstånd i React).

### GET /posts/:id - Hämta ett specifikt inlägg
```
Begäran:  GET http://localhost:8080/posts/abc123
Svar:     { "post": { "body": "...", "author": "...", "id": "abc123" } }
```

### POST /posts - Skapa nytt inlägg
```
Begäran:  POST http://localhost:8080/posts
Body:     { "body": "Min text", "author": "Anna" }
Svar:     { "post": { "body": "Min text", "author": "Anna", "id": "genererat-id" } }
```

---

## Dataflöde: Hämta inlägg (via React Router loader)

```
1. Användaren navigerar till "/"
2. React Router kör postsLoader INNAN komponenten renderas
3. fetch('http://localhost:8080/posts') skickas

4. Express tar emot GET-begäran
5. Läser posts.json från disk
6. Väntar 1.5 sekunder (simulerad fördröjning)
7. Skickar tillbaka JSON-svar

8. React Router tar emot svaret
9. Posts-komponenten renderas
10. PostsList hämtar datan via useLoaderData()
11. Inläggen visas i ett rutnät
```

Koden i Posts.jsx:
```jsx
export async function loader() {
  const response = await fetch('http://localhost:8080/posts');
  const resData = await response.json();
  return resData.posts;
}
```

Och i PostsList.jsx:
```jsx
const posts = useLoaderData();
```

---

## Dataflöde: Skapa nytt inlägg (via React Router action)

```
1. Användaren fyller i formuläret i NewPost
2. Klickar Submit

3. React Router triggar action-funktionen i NewPost.jsx:
   a) request.formData() hämtar formulärdata
   b) Object.fromEntries(formData) konverterar till { body: "text", author: "namn" }
   c) fetch('POST') skickar datan till backend

4. Express tar emot POST-begäran:
   a) Genererar slumpmässigt ID med Math.random()
   b) Lägger till i existerande posts-array
   c) Skriver till posts.json
   d) Skickar tillbaka bekräftelse

5. action returnerar redirect('/')
6. React Router kör postsLoader igen automatiskt
7. Inläggslistan uppdateras med det nya inlägget
```

Koden i NewPost.jsx:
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

### Skillnad mot optimistisk uppdatering

Den tidigare versionen av appen använde "optimistisk uppdatering" - UI:t uppdaterades direkt utan att vänta på backend. Nu använder appen istället React Routers inbyggda mönster: efter att action körs klart laddas alla relevanta loaders om automatiskt, vilket garanterar att UI:t alltid visar korrekt data från servern.

---

## CORS - Cross-Origin Resource Sharing

Backend-servern har CORS aktiverat:
```javascript
app.use((req, res, next) => {
  res.setHeader('Access-Control-Allow-Origin', '*');
  res.setHeader('Access-Control-Allow-Methods', 'GET, POST');
  res.setHeader('Access-Control-Allow-Headers', 'Content-Type');
  next();
});
```

**Varför behövs detta?** Webbläsaren blockerar normalt anrop från en webbsida (port 5173) till en annan server (port 8080) av säkerhetsskäl. CORS-headers säger åt webbläsaren: "Det är OK, tillåt dessa anrop."

---

## Datamodell

Varje inlägg (post) har denna struktur:

```json
{
  "body": "Innehållet i inlägget",
  "author": "Författarens namn",
  "id": "0.123456789"
}
```

Alla inlägg lagras i `posts.json`:
```json
{
  "posts": [
    { "body": "Hej!", "author": "Anna", "id": "0.847382" },
    { "body": "React är kul", "author": "Erik", "id": "0.293847" }
  ]
}
```
