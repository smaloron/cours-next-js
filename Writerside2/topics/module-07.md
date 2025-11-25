# Module 7 : Backend et Route Handlers

## Objectifs pédagogiques

*   Créer des endpoints API REST (GET, POST, PUT, DELETE) au sein de Next.js.
*   Comprendre quand utiliser un Route Handler plutôt qu'une Server Action.
*   Manipuler les requêtes (Headers, Cookies, Query Params).
*   Utiliser les Middlewares pour intercepter les requêtes.

## Introduction

Jusqu'à présent, nous avons utilisé les **Server Actions** pour gérer les interactions depuis notre interface React (formulaires, boutons). C'est parfait quand c'est *notre* site qui parle à *notre* serveur.

Mais parfois, vous avez besoin d'ouvrir une porte vers l'extérieur :
*   Une application mobile a besoin de lire vos données (JSON).
*   Stripe (paiement) veut vous envoyer une confirmation (Webhook).
*   Vous voulez construire une API publique.

Pour cela, Next.js vous permet de créer des routes API classiques via les **Route Handlers**.

<note>
<b>Analogie : Le Guichet vs La Boîte aux Lettres</b>
<br/>
<b>Server Actions</b> : C'est comme parler directement au guichetier (le serveur) à l'intérieur de la banque. C'est intégré, sécurisé, et fait pour les clients présents.
<br/>
<b>Route Handlers</b> : C'est la boîte aux lettres de dépôt à l'extérieur. N'importe qui (le facteur, un coursier, un passant) peut y déposer quelque chose s'il respecte le format. C'est le point d'entrée standardisé pour le monde extérieur.
</note>

---

## 1. Création d'une Route API

### La Théorie : Le fichier `route.ts`

Pour créer une API, on crée un fichier nommé `route.ts` (ou `.js`) dans un dossier de `app/`.
Ce fichier ne doit pas exporter de composant React, mais des fonctions nommées selon les verbes HTTP : `GET`, `POST`, `PUT`, `DELETE`, `PATCH`.

*   Chemin : `app/api/users/route.ts`
*   URL correspondante : `http://localhost:3000/api/users`

### Exemple : Une API JSON simple

```typescript
// app/api/hello/route.ts
import { NextResponse } from 'next/server';

export async function GET() {
  return NextResponse.json({ 
    message: "Bonjour depuis l'API Next.js !",
    timestamp: Date.now()
  });
}
```

Si vous visitez `/api/hello` dans votre navigateur, vous verrez le JSON.

---

## 2. Gestion des Requêtes (Request / Response)

Les Route Handlers reçoivent un objet `request` standard du Web.

### Lire les données (POST)

```typescript
// app/api/contact/route.ts
import { NextResponse } from 'next/server';

export async function POST(request: Request) {
  // Lire le body (JSON)
  const body = await request.json();
  
  console.log("Reçu :", body);

  if (!body.email) {
    return NextResponse.json(
      { error: "Email manquant" }, 
      { status: 400 }
    );
  }

  return NextResponse.json({ success: true, received: body });
}
```

### Lire les paramètres (GET avec Query Params)

Imaginez l'URL `/api/search?query=iphone`.

```typescript
// app/api/search/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function GET(request: NextRequest) {
  const searchParams = request.nextUrl.searchParams;
  const query = searchParams.get('query'); // "iphone"

  return NextResponse.json({ search: query });
}
```

---

## 3. Routes Dynamiques API

Comme pour les pages, on peut utiliser des crochets `[id]`.

*   Fichier : `app/api/products/[id]/route.ts`
*   URL : `/api/products/123`

```typescript
// app/api/products/[id]/route.ts
import { NextResponse } from 'next/server';

// Le 2ème argument contient les params
export async function GET(request: Request, { params }: { params: { id: string } }) {
  const id = params.id;
  
  // Simulation BDD
  return NextResponse.json({ 
    id: id, 
    name: `Produit numéro ${id}` 
  });
}

export async function DELETE(request: Request, { params }: { params: { id: string } }) {
  // Logique de suppression...
  return NextResponse.json({ message: `Produit ${params.id} supprimé` });
}
```

---

## 4. Middleware (Le Gardien)

Le Middleware est un bout de code qui s'exécute **avant** que la requête n'arrive à votre page ou votre API. C'est l'endroit idéal pour vérifier une authentification ou rediriger un utilisateur.

Il se définit dans un fichier unique `middleware.ts` à la racine du projet (au même niveau que `app/`).

### Exemple : Bloquer l'accès au Dashboard

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  
  // Vérifier si on est sur une route privée
  if (request.nextUrl.pathname.startsWith('/dashboard')) {
    
    // Vérifier un cookie d'auth (fictif)
    const token = request.cookies.get('auth-token');

    if (!token) {
      // Rediriger vers le login
      return NextResponse.redirect(new URL('/login', request.url));
    }
  }

  // Sinon, on laisse passer
  return NextResponse.next();
}

// Optionnel : Configurer sur quelles routes il s'applique
export const config = {
  matcher: '/dashboard/:path*',
};
```

---

## TP : Création d'une API de Tâches

**Objectif :** Créer une API REST complète pour gérer une liste de tâches, testable avec un outil comme Postman ou Thunder Client (ou via le navigateur pour le GET).

**Consignes :**

1.  **Stockage :** Utilisez une variable globale simple pour stocker les tâches en mémoire (comme au module 5).
    *   `let tasks = [{ id: 1, title: "Apprendre Next.js" }]`.
2.  **GET `/api/todos` :** Retourne la liste complète des tâches.
3.  **POST `/api/todos` :** Accepte un JSON `{ title: "..." }`, crée une nouvelle tâche avec un ID aléatoire, l'ajoute à la liste et retourne la tâche créée.
4.  **DELETE `/api/todos/[id]` :** Supprime la tâche correspondante à l'ID et retourne un succès.

**Outil de test :** Si vous n'avez pas Postman, vous pouvez créer une petite page `test-api/page.tsx` avec des boutons qui font des `fetch` côté client vers votre API.

#### Correction du TP
{collapsible="true"}
> **Fichier `app/api/todos/route.ts`**
> ```typescript
> import { NextResponse } from "next/server";
>
> // "Base de données" en mémoire
> let todos = [
>   { id: 1, title: "Apprendre les API Next.js" }
> ];
>
> export async function GET() {
>   return NextResponse.json(todos);
> }
>
> export async function POST(request: Request) {
>   const body = await request.json();
>   
>   if (!body.title) {
>     return NextResponse.json({ error: "Title required" }, { status: 400 });
>   }
>
>   const newTodo = {
>     id: Date.now(),
>     title: body.title
>   };
>
>   todos.push(newTodo);
>   
>   return NextResponse.json(newTodo, { status: 201 });
> }
> ```
>
> **Fichier `app/api/todos/[id]/route.ts`**
> ```typescript
> import { NextResponse } from "next/server";
>
> // On doit importer la même variable 'todos' si elle est dans un fichier externe.
> // Pour l'exercice simplifié, attention : si 'todos' est redéfini ici, ça ne marchera pas entre les fichiers.
> // Idéalement, mettez 'todos' dans un fichier `lib/db.ts` et importez-le.
> 
> // Supposons l'import : import { todos, deleteTodo } from '@/lib/db';
>
> export async function DELETE(
>   request: Request, 
>   { params }: { params: { id: string } }
> ) {
>   const id = parseInt(params.id);
>   
>   // Logique de suppression (exemple simplifié)
>   // En réalité, on modifierait le tableau importé
>   
>   return NextResponse.json({ message: `Todo ${id} deleted` });
> }
> ```
>
> *Note technique : En développement, Next.js vide parfois la mémoire lors du rafraîchissement rapide. Pour un vrai test persistant, il faudrait écrire dans un fichier JSON ou une vraie BDD.*

---

## Auto-évaluation

**Question 1 :** Quel est le nom du fichier pour créer une route API dans `app/users/` ?
1. `api.ts`
2. `server.ts`
3. `route.ts`
4. `index.js`

**Question 2 :** Quelle fonction exportée correspond à une requête HTTP permettant d'envoyer des données pour création ?
1. `export async function GET()`
2. `export async function CREATE()`
3. `export async function POST()`
4. `export default function handler()`

**Question 3 :** Comment lire le corps JSON d'une requête dans un Route Handler ?
1. `const body = req.body;`
2. `const body = await request.json();`
3. `const body = JSON.parse(request);`

**Question 4 :** À quoi sert le fichier `middleware.ts` ?
1. À définir les styles CSS globaux.
2. À créer des composants réutilisables.
3. À intercepter les requêtes avant qu'elles n'atteignent les routes (ex: Auth).

**Question 5 :** Quand devriez-vous utiliser un Route Handler plutôt qu'une Server Action ?
1. Pour gérer la soumission d'un formulaire `<form>`.
2. Pour construire une API publique accessible par une application mobile.
3. Pour récupérer des données dans un composant React.

#### Correction Auto-évaluation
{collapsible="true"}
> **Réponses :**
>
> 1.  **Réponse 3 : `route.ts`**.
> 2.  **Réponse 3 : `export async function POST()`**.
> 3.  **Réponse 2 : `const body = await request.json();`**.
> 4.  **Réponse 3 : À intercepter les requêtes**.
> 5.  **Réponse 2 : Pour une API publique**. Pour les besoins internes (React vers Next), les Server Actions sont préférables.

---

## Conclusion

Vous savez maintenant comment transformer votre application Next.js en une API backend à part entière !
Vous n'avez pas besoin d'un serveur Express.js ou Node.js séparé. Tout est au même endroit.

### Pour aller plus loin
Votre application fonctionne, mais si personne ne la trouve sur Google, elle ne sert à rien. Le prochain module est crucial pour la visibilité : **SEO et Métadonnées**.

### Suggestion de projet (Niveau Avancé)
**"Raccourcisseur d'URL"** :
*   Créez une API POST `/api/shorten` qui prend une URL longue et retourne un code court (ex: `abc`). Stockez le lien `abc -> URL` en BDD.
*   Créez une route dynamique `app/[code]/route.ts`.
*   Dans le `GET` de cette route, cherchez l'URL longue correspondante et utilisez `NextResponse.redirect(longUrl)`.
*   Vous avez créé votre propre `bit.ly` !