# React-koncept förklarade

Det här dokumentet förklarar de viktigaste React-koncepten som används i projektet, med exempel direkt från koden.

---

## 1. Komponenter

En **komponent** är en återanvändbar byggsten i React. Tänk på det som en egen HTML-tagg som du skapar själv.

Varje `.jsx`-fil i projektet exporterar en komponent. Till exempel `Post.jsx`:

```jsx
function Post({ id, author, body }) {
  return (
    <li className={classes.post}>
      <Link to={id}>
        <p className={classes.author}>{author}</p>
        <p className={classes.text}>{body}</p>
      </Link>
    </li>
  );
}
```

En komponent är helt enkelt **en funktion som returnerar JSX** (HTML-liknande syntax).

---

## 2. JSX

**JSX** låter dig skriva HTML-liknande kod direkt i JavaScript. Det ser ut som HTML men kompileras till JavaScript.

Skillnader mot vanlig HTML:
- `class` → `className` (class är reserverat i JS)
- `for` → `htmlFor` (for är reserverat i JS)
- `{}` används för att bädda in JavaScript-uttryck
- Varje komponent måste returnera **ett** rotelement

```jsx
// JSX - ser ut som HTML men är JavaScript
<li className={classes.post}>
  <Link to={id}>
    <p>{author}</p>
  </Link>
</li>
```

---

## 3. Props (egenskaper)

**Props** är hur data skickas från en föräldrakomponent till en barnkomponent. Tänk på det som funktionsargument.

**Skicka props** (i PostsList.jsx):
```jsx
<Post key={post.id} id={post.id} author={post.author} body={post.body} />
```

**Ta emot props** (i Post.jsx):
```jsx
function Post({ id, author, body }) {   // destrukturering av props
  return <p>{author}</p>;
}
```

`{ id, author, body }` kallas **destrukturering** - det plockar ut specifika värden ur props-objektet.

### Speciellt prop: `children`

`children` är ett speciellt prop som representerar allt som skrivs *inuti* en komponents taggar:

```jsx
// Användning (i NewPost.jsx):
<Modal>
  <Form method='post'>...</Form>     {/* ← detta blir "children" */}
</Modal>

// Modal-komponenten tar emot children:
function Modal({ children }) {
  return <dialog>{children}</dialog>;   // Form renderas här
}
```

---

## 4. React Router - Routing och navigation

**React Router** hanterar navigering i appen utan att sidan laddas om. Projektet använder tre nyckelfunktioner:

### createBrowserRouter - Definiera rutter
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
```

### Loaders - Hämta data före rendering
```jsx
// I Posts.jsx - körs INNAN komponenten renderas
export async function loader() {
  const response = await fetch('http://localhost:8080/posts');
  const resData = await response.json();
  return resData.posts;
}
```

### Actions - Hantera formulärdata
```jsx
// I NewPost.jsx - körs vid form submit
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

### Outlet - Platshållare för barnrutter
```jsx
function RootLayout() {
  return (
    <>
      <MainHeader />
      <Outlet />    {/* Här renderas Posts, NewPost, PostDetails etc. */}
    </>
  );
}
```

### Link - Navigation utan sidladdning
```jsx
<Link to="/create-post">New Post</Link>   // Navigera till rutt
<Link to="..">Cancel</Link>                // Navigera tillbaka (relativ)
```

### useNavigate - Programmatisk navigation
```jsx
const navigate = useNavigate();
navigate('..');   // Navigera tillbaka programmatiskt
```

### useLoaderData - Hämta loader-data
```jsx
const posts = useLoaderData();   // Hämtar data från postsLoader
```

---

## 5. Nästlade rutter (Nested Routes)

Nästlade rutter är nyckeln till modalerna i projektet. `NewPost` och `PostDetails` är barnrutter till `Posts`:

```
/                → Posts (med PostsList)
/create-post     → Posts + NewPost (modal ovanpå listan)
/:id             → Posts + PostDetails (modal ovanpå listan)
```

Posts-komponenten har en `<Outlet />` där barnrutterna renderas:
```jsx
function Posts() {
  return (
    <>
      <Outlet />     {/* NewPost eller PostDetails renderas här som modal */}
      <main>
        <PostsList />  {/* Listan syns alltid bakom modalen */}
      </main>
    </>
  );
}
```

---

## 6. Form-komponenten (React Router)

React Routers `<Form>`-komponent ersätter vanliga HTML-formulär. Den triggar automatiskt den exporterade `action`-funktionen:

```jsx
<Form method='post' className={classes.form}>
  <textarea id="body" name="body" required />
  <input type="text" id="name" name="author" required />
  <button>Submit</button>
</Form>
```

Attributet `name` på input-elementen bestämmer vilka nycklar som finns i `formData`.

---

## 7. Villkorlig rendering

React kan visa olika saker beroende på data:

```jsx
// Mönster: && (logiskt OCH)
{posts.length > 0 && (
  <ul>{posts.map(post => <Post ... />)}</ul>
)}
{posts.length === 0 && (
  <div>
    <h2>There are no posts yet.</h2>
    <p>Start adding some!</p>
  </div>
)}
```

Och i PostDetails:
```jsx
if (!post) {
  return <Modal><h1>Could not find post</h1></Modal>;
}
return <Modal><p>{post.author}</p><p>{post.body}</p></Modal>;
```

---

## 8. Listor och .map()

För att visa en lista med data i React använder man `.map()`:

```jsx
{posts.map((post) => (
  <Post key={post.id} id={post.id} author={post.author} body={post.body} />
))}
```

`.map()` går igenom varje element i arrayen och returnerar en komponent för var och en.

**`key`-propen** är obligatorisk för listor. React använder den för att effektivt uppdatera DOM:en. Här används `post.id` som unikt ID.

---

## 9. CSS Modules

CSS Modules gör att stilar är **begränsade till sin komponent** - de läcker inte ut och påverkar inte andra komponenter.

```jsx
import classes from './Post.module.css';   // Importera som objekt

function Post() {
  return <li className={classes.post}>    // Använd som classes.namn
    ...
  </li>;
}
```

I `.module.css`-filen:
```css
.post {
  background-color: #9c7eee;
}
```

React genererar automatiskt unika klassnamn (t.ex. `Post_post_x7k2d`) så att `.post` i Post.module.css aldrig krockar med `.post` i en annan fil.

---

## 10. Fragment

Varje React-komponent måste returnera **ett** rotelement. Fragment (`<>...</>`) låter dig gruppera element utan att lägga till en extra `<div>` i DOM:en:

```jsx
// Modal.jsx
return (
  <>
    <div className={classes.backdrop} onClick={closeHandler} />
    <dialog open className={classes.modal}>
      {children}
    </dialog>
  </>
);
```
