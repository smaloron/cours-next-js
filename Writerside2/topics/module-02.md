Voici la deuxième partie du support de cours, consacrée au **Module 2 : Le Routing**.

---

# Module 2 : Le Routing (App Router)

## Objectifs pédagogiques

*   Comprendre le routage basé sur le système de fichiers (File-system based routing).
*   Créer des routes statiques et dynamiques.
*   Gérer la navigation entre les pages sans rechargement complet (`<Link>`).
*   Utiliser les fichiers spéciaux pour gérer les états de chargement (`loading`) et les erreurs (`not-found`, `error`).

## Introduction

Dans une application web classique, lier une URL (ex: `/contact`) à un morceau de code est souvent une tâche fastidieuse qui demande un fichier de configuration complexe.

Avec Next.js, nous allons jouer à "l'architecte".

<note>
<b>Analogie :</b> Imaginez un grand bâtiment de bureaux.
<br/>
Dans d'autres frameworks, vous avez besoin d'un réceptionniste (le Router) qui consulte un grand livre (fichier de config) pour dire au visiteur : "Pour le service compta, allez au 3ème étage, porte B".
<br/>
Avec Next.js, le bâtiment est conçu de manière logique : si vous allez dans le couloir "Compta", vous trouvez le bureau de la compta. L'architecture <b>est</b> le plan. Le dossier <code>app/contact</code> correspondra automatiquement à l'URL <code>/contact</code>.
</note>

---

## 1. Architecture des fichiers

### La Théorie : Dossiers et Fichiers

Dans l'**App Router** (dossier `app/`), la règle est simple :
1.  **Les dossiers** définissent les **segments de l'URL**.
2.  **Les fichiers `page.tsx`** définissent le **contenu visible** à cette URL.

Si vous créez un dossier sans fichier `page.tsx` à l'intérieur, ce ne sera pas une route accessible publiquement.

```plantuml
@startuml
salt
{
{T
 + app
 ++ page.tsx (URL: /)
 ++ about
 +++ page.tsx (URL: /about)
 ++ blog
 +++ page.tsx (URL: /blog)
 +++ first-post
 ++++ page.tsx (URL: /blog/first-post)
 ++ components (Pas de page.tsx -> Pas une route)
}
}
@enduml
```

### Le Concept de Layout Imbriqué

Nous avons vu le `RootLayout` (`app/layout.tsx`) dans le module précédent. Mais saviez-vous que vous pouvez avoir des layouts spécifiques à des sous-dossiers ?

Si vous créez un fichier `layout.tsx` dans le dossier `app/blog/`, ce layout s'appliquera **uniquement** aux pages du blog, et il sera lui-même imbriqué dans le `RootLayout`.

### Exercice 1 : Création de routes statiques

**Énoncé :**
1.  Dans votre projet, créez un dossier `app/contact`.
2.  À l'intérieur, créez un fichier `page.tsx`.
3.  Ajoutez un composant React simple qui affiche "Contactez-nous" et un faux numéro de téléphone.
4.  Testez l'URL `http://localhost:3000/contact`.

#### Correction exercice 1
{collapsible="true"}
> **Fichier : `app/contact/page.tsx`**
>
> ```tsx
> export default function ContactPage() {
>   return (
>     <main className="p-8">
>       <h1 className="text-3xl font-bold mb-4">Contactez-nous</h1>
>       <p className="text-lg">
>         Vous pouvez nous joindre au :
>         <span className="font-mono bg-gray-200 p-1 ml-2 rounded">
>             01 23 45 67 89
>         </span>
>       </p>
>     </main>
>   );
> }
> ```
> *Notez que le nom de la fonction (`ContactPage`) n'a pas d'importance pour le routing, mais il est utile pour le débogage.*

---

## 2. La Navigation (`<Link>` vs `<a>`)

### L'histoire : La téléportation

Utiliser une balise `<a>` classique en HTML, c'est comme déménager à chaque fois que vous changez de pièce : le navigateur détruit la page actuelle, télécharge la nouvelle, et reconstruit tout. C'est lent et l'écran clignote.

Le composant `<Link>` de Next.js, c'est de la téléportation. Le navigateur ne recharge pas la page entière. Il ne change que ce qui est nécessaire (le contenu du milieu), tout en gardant le layout (la barre de navigation) intact. C'est ce qu'on appelle une **SPA (Single Page Application)** feel.

### La Pratique

On importe `Link` depuis `next/link`.

```tsx
import Link from 'next/link';

export default function Navbar() {
  return (
    <nav>
      {/* Mauvaise pratique : Rechargement complet */}
      <a href="/about">About (Lent)</a>
      
      {/* Bonne pratique : Navigation fluide */}
      <Link href="/about">About (Rapide)</Link>
    </nav>
  );
}
```

### Navigation Programmatique (useRouter)

Parfois, vous devez rediriger l'utilisateur après une action (ex: après avoir rempli un formulaire). On utilise le hook `useRouter`.

<warning>
Attention : Les <b>Hooks</b> (comme <code>useRouter</code>) nécessitent que le composant soit un "Client Component". Vous devez ajouter la ligne <code>'use client'</code> tout en haut du fichier. Nous détaillerons cela au Module 3.
</warning>

```tsx
'use client' // Nécessaire pour les hooks
import { useRouter } from 'next/navigation';

export default function LoginButton() {
  const router = useRouter();

  return (
    <button onClick={() => router.push('/dashboard')}>
      Se connecter
    </button>
  );
}
```

---

## 3. Routes Dynamiques

### Le Problème
Vous construisez un blog. Vous allez avoir des centaines d'articles. Vous ne pouvez pas créer manuellement un dossier pour chaque article (`app/blog/article-1`, `app/blog/article-2`...).

### La Solution : Les crochets `[slug]`

Next.js permet de créer des segments d'URL dynamiques en entourant le nom du dossier par des crochets.

*   Structure : `app/blog/[id]/page.tsx`
*   URLs correspondantes : `/blog/1`, `/blog/abc`, `/blog/banana`

Le composant de page reçoit une prop spéciale appelée `params`.

### Exemple Concret

Fichier : `app/blog/[id]/page.tsx`

```tsx
// Définition du type pour TypeScript
type Props = {
  params: { id: string }
}

export default function ArticlePage({ params }: Props) {
  return (
    <div className="p-10">
      <h1 className="text-2xl font-bold">
        Affichage de l'article numéro : {params.id}
      </h1>
      <p>Ici, on ferait une requête à la BDD pour récupérer le contenu.</p>
    </div>
  );
}
```

### Exercice 2 : Profil Utilisateur Dynamique

**Énoncé :**
1.  Créez une route dynamique pour afficher des profils utilisateurs : `app/users/[username]/page.tsx`.
2.  Dans cette page, récupérez le `username` via les `params`.
3.  Affichez un message de bienvenue personnalisé : "Profil de [username]".
4.  Testez avec `http://localhost:3000/users/batman`.

#### Correction exercice 2
{collapsible="true"}
> **Fichier `app/users/[username]/page.tsx`**
>
> ```tsx
> export default function UserProfile({ params }: { params: { username: string } }) {
>   return (
>     <main className="p-10 text-center">
>       <h1 className="text-4xl font-bold text-blue-600 capitalize">
>         Profil de {params.username}
>       </h1>
>       <p className="mt-4 text-gray-600">
>         Bienvenue sur la page personnelle de cet utilisateur.
>       </p>
>     </main>
>   );
> }
> ```

---

## 4. UI Spéciales (Loading, Error, Not Found)

Next.js utilise des fichiers avec des noms réservés pour gérer automatiquement les états de l'interface.

### `not-found.tsx` (Erreur 404)
Si un utilisateur visite une URL qui n'existe pas, ou si vous appelez la fonction `notFound()`, ce fichier est affiché.

### `loading.tsx` (Chargement)
Si votre page met du temps à charger (ex: grosse requête BDD), Next.js affiche automatiquement ce fichier pendant l'attente. C'est basé sur React Suspense.

### `error.tsx` (Gestion des crashs)
Si une erreur survient dans une page, ce fichier s'affiche à la place de faire crasher toute l'application. Il doit toujours être un `'use client'`.

```plantuml
@startuml
hide empty description

state "Navigateur demande /dashboard" as Request
state "Serveur prépare les données..." as Fetching
state "Affiche loading.tsx" as LoadingUI
state "Données prêtes" as Ready
state "Erreur serveur" as Crash
' Définition explicite du dernier état avec un alias (ErrorUI)
state "Affiche error.tsx" as ErrorUI

Request --> Fetching
Fetching --> LoadingUI : Immédiat
LoadingUI --> Ready : Succès (Affiche page.tsx)
LoadingUI --> Crash : Échec
' Utilisation de l'alias ici
Crash --> ErrorUI : Fallback
@enduml
```

### Exemple de `loading.tsx`
Placez ce fichier dans le même dossier que votre page (ou à la racine).

```tsx
export default function Loading() {
  return (
    <div className="text-center p-10">
      <h2 className="text-xl animate-pulse">Chargement en cours...</h2>
    </div>
  );
}
```

---

## 5. Organisation Avancée

### Groupes de Routes `(dossier)`
Parfois, on veut organiser nos fichiers sans changer l'URL.
Si vous nommez un dossier avec des parenthèses, ex: `(marketing)`, il sera **ignoré** par l'URL.

*   `app/(marketing)/about/page.tsx` -> URL : `/about`
*   `app/(shop)/account/page.tsx` -> URL : `/account`

Cela permet de regrouper des pages qui partagent un même `layout.tsx` spécifique (ex: un layout différent pour le shop et le marketing).

### Dossiers Privés `_dossier`
Si vous voulez placer des fichiers dans `app/` qui ne doivent absolument pas être des routes (ex: des composants, des utilitaires, des styles), préfixez le dossier par un underscore `_`.

---

## TP : Le Mini-Wiki

**Objectif :** Créer une structure de navigation complète pour un site de documentation.

**Consignes :**

1.  **Structure :**
    *   Accueil (`/`) : Présentation du Wiki.
    *   Liste des concepts (`/concepts`) : Une liste de liens statiques.
    *   Détail d'un concept (`/concepts/[slug]`) : Page dynamique.
    *   Page 404 personnalisée.

2.  **Navigation :**
    *   Modifiez le `RootLayout` pour inclure une barre de navigation (Navbar) visible partout. Elle doit contenir des liens vers "Accueil" et "Concepts".

3.  **Détails :**
    *   La page dynamique `/concepts/[slug]` doit afficher le nom du concept.
    *   Créez une page `not-found.tsx` sympathique (ex: "Oups, cette page a été perdue dans le cyberespace").

#### Correction du TP
{collapsible="true"}

> **1. La Navbar dans `app/layout.tsx`**
>
> ```tsx
> import Link from "next/link";
> // ... imports
>
> export default function RootLayout({ children }: { children: React.ReactNode }) {
>   return (
>     <html lang="fr">
>       <body>
>         <nav className="p-4 bg-slate-800 text-white flex gap-4">
>           <Link href="/" className="hover:text-blue-300">Accueil</Link>
>           <Link href="/concepts" className="hover:text-blue-300">Concepts</Link>
>         </nav>
>         {children}
>       </body>
>     </html>
>   );
> }
> ```
>
> **2. La liste des concepts `app/concepts/page.tsx`**
>
> ```tsx
> import Link from "next/link";
>
> export default function ConceptsList() {
>   const concepts = ["routing", "rendering", "data-fetching"];
>
>   return (
>     <main className="p-8">
>       <h1 className="text-2xl font-bold mb-4">Concepts Next.js</h1>
>       <ul className="space-y-2">
>         {concepts.map((c) => (
>           <li key={c}>
>             <Link 
>               href={`/concepts/${c}`} 
>               className="text-blue-600 underline hover:no-underline"
>             >
>               Lire sur : {c}
>             </Link>
>           </li>
>         ))}
>       </ul>
>     </main>
>   );
> }
> ```
>
> **3. Le détail dynamique `app/concepts/[slug]/page.tsx`**
>
> ```tsx
> export default function ConceptDetail({ params }: { params: { slug: string } }) {
>   return (
>     <main className="p-8">
>       <Link href="/concepts" className="text-sm text-gray-500">← Retour</Link>
>       <h1 className="text-3xl font-bold mt-4 capitalize">
>         Concept : {params.slug}
>       </h1>
>       <p className="mt-4">
>         Explication détaillée du concept {params.slug}...
>       </p>
>     </main>
>   );
> }
> ```
>
> **4. La 404 personnalisée `app/not-found.tsx`**
>
> ```tsx
> import Link from "next/link";
>
> export default function NotFound() {
>   return (
>     <div className="flex flex-col items-center justify-center min-h-screen">
>       <h2 className="text-4xl font-bold text-red-500">404 - Perdu ?</h2>
>       <p className="mb-4">Cette page n'existe pas dans notre Wiki.</p>
>       <Link href="/" className="px-4 py-2 bg-blue-600 text-white rounded">
>         Retour à l'accueil
>       </Link>
>     </div>
>   );
> }
> ```

---

## Auto-évaluation

**Question 1 :** Quelle est l'URL correspondant au fichier `app/shop/shoes/page.tsx` ?
1. `/app/shop/shoes`
2. `/shop-shoes`
3. `/shop/shoes`
4. Ce fichier n'est pas une route valide.

**Question 2 :** Comment récupérer la valeur "123" de l'URL `/products/123` dans le fichier `app/products/[id]/page.tsx` ?
1. `props.id`
2. `props.params.id`
3. `useRouter().query.id`
4. `props.searchParams.id`

**Question 3 :** Pourquoi utiliser `<Link>` plutôt que `<a>` ?
*(Réponse ouverte)*

**Question 4 :** À quoi sert un dossier nommé `(dashboard)` (avec parenthèses) dans `app/` ?
1. À créer une route dynamique.
2. À créer un dossier privé inaccessible.
3. À grouper des routes sans affecter l'URL (Route Group).
4. À définir une variable d'environnement.

**Question 5 :** Quel fichier est affiché automatiquement pendant qu'une page charge ses données ?
1. `wait.tsx`
2. `spinner.tsx`
3. `loading.tsx`
4. `layout.tsx`

#### Correction Auto-évaluation {collapsible="true"}
> **Réponses :**
>
> 1.  **Réponse 3 : `/shop/shoes`**.
> 2.  **Réponse 2 : `props.params.id`**.
> 3.  **Réponse ouverte :** `<Link>` permet une navigation côté client (SPA) sans recharger toute la page HTML, ce qui est beaucoup plus rapide et préserve l'état de l'application, contrairement à `<a>` qui force un rechargement complet.
> 4.  **Réponse 3 : À grouper des routes sans affecter l'URL**.
> 5.  **Réponse 3 : `loading.tsx`**.

---

## Conclusion

Vous savez maintenant comment structurer une application multi-pages avec Next.js !
Le routage par système de fichiers est puissant car il est visuel : l'arborescence de vos dossiers reflète l'architecture de votre site.

### Pour aller plus loin
Dans ce module, nous avons créé des pages statiques ou dynamiques simples. Mais pour l'instant, ces pages sont un peu "bêtes", elles n'affichent que du texte.
Dans le prochain module, nous aborderons le **Rendu et les Composants** pour comprendre comment rendre ces pages interactives et performantes.

### Suggestion de projet (Niveau Débutant)
**"Le Blog de Recettes"** :
Créez une application avec :
*   Une page d'accueil listant des catégories (Entrées, Plats, Desserts).
*   Une route dynamique `/recettes/[nom]` pour afficher le détail.
*   Un fichier `loading.tsx` avec une icône de casserole qui chauffe.
*   Une page 404 disant "Cette recette a brûlé !".