# Module 3 : Rendu et Composants (Server vs Client)

## Objectifs pédagogiques

* Comprendre le changement de paradigme des **React Server Components (RSC)**.
* Savoir quand utiliser `'use client'`.
* Maîtriser le pattern de composition pour mélanger interactivité et performance.
* Éviter les erreurs classiques (utiliser des Hooks côté serveur).

## Introduction

Si vous venez de React "classique", préparez-vous à un petit choc culturel.

Jusqu'à présent, React était **100% Client**. Le navigateur téléchargeait tout le code JavaScript, et c'est votre
ordinateur qui travaillait pour afficher la page.

Avec Next.js (App Router), nous passons à un modèle **Hybride**.

<note>
<b>L'analogie du Restaurant : Cuisine vs Salle</b>
<br/>
Imaginez un restaurant.
<br/>
<b>Le Serveur (Server Components)</b>, c'est la <b>Cuisine</b>. C'est là que sont les ingrédients bruts, les couteaux tranchants, les recettes secrètes et les fours chauds. Le client (vous) n'a pas le droit d'y entrer. Le chef prépare le plat et le sort prêt à manger.
<br/>
<b>Le Client (Client Components)</b>, c'est la <b>Salle</b>. C'est là que vous ajoutez du sel, que vous coupez votre viande, que vous interagissez avec le serveur.
<br/>
<b>Le changement :</b> Avant, React vous donnait les ingrédients crus et vous deviez cuisiner à table. Maintenant, Next.js vous sert le plat cuisiné, et vous n'avez plus qu'à déguster (et assaisonner un peu).
</note>

---

## 1. React Server Components (RSC) : Le défaut

### La Théorie

Dans le dossier `app/`, **tous** les composants sont par défaut des **Server Components**.

Cela signifie que le code de ces composants est exécuté **uniquement sur le serveur**. Le code JavaScript de ces
composants n'est **JAMAIS** envoyé au navigateur. Le navigateur ne reçoit que le résultat (le HTML).

**Les Super-pouvoirs des RSC :**

1. **Accès direct au Backend :** Vous pouvez lire une base de données ou un fichier directement dans le composant.
2. **Sécurité :** Vous pouvez utiliser des clés API secrètes (ex: Stripe, AWS) sans risque qu'elles fuient vers le
   client.
3. **Performance :** Zéro JavaScript ajouté au bundle final pour ces composants.

**Les Limitations (Interdits) :**

* Pas de Hooks (`useState`, `useEffect`, `useContext`...).
* Pas d'écouteurs d'événements (`onClick`, `onChange`, `onSubmit`...).
* Pas d'accès aux API du navigateur (`localStorage`, `window`, `document`).

### Exemple

```tsx
// app/page.tsx
// Ceci est un Server Component par défaut

import db from '@/lib/db'; // Imaginaire

export default async function Page() {
    // On peut faire des opérations lourdes ici
    // Ce code ne sera jamais vu par le navigateur
    const data = await db.products.findAll();

    console.log("Je m'affiche dans le terminal du serveur, pas la console du navigateur");

    return (
        <main>
            <h1>Liste des produits</h1>
            <ul>
                {data.map(product => (
                    <li key={product.id}>{product.name}</li>
                ))}
            </ul>
        </main>
    );
}
```

---

## 2. Client Components : L'interactivité

### La directive `'use client'`

Pour ramener de l'interactivité (cliquer sur un bouton, gérer un formulaire, utiliser un carrousel), nous devons
explicitement dire à Next.js : "Ce bout de code doit être envoyé au navigateur".

On utilise la directive `'use client'` **tout en haut** du fichier.

<warning>

<b>Attention à la confusion !</b>
<br/>
Un "Client Component" n'est pas rendu <i>uniquement</i> sur le client.
Il est <b>pré-rendu en HTML sur le serveur</b> (pour le SEO et la vitesse), puis il est <b>hydraté</b> (rendu interactif) sur le navigateur.
C'est le comportement "classique" de React.

</warning>

### Quand l'utiliser ?

Utilisez `'use client'` si vous avez besoin de :

1. Interactivité : `onClick`, `onChange`...
2. État : `useState`, `useReducer`...
3. Effets : `useEffect`...
4. APIs Navigateur : `localStorage`, `geolocation`...

### Exercice 1 : Chasse aux erreurs

**Énoncé :**
Le code suivant se trouve dans `app/compteur/page.tsx`. Il va provoquer une erreur. Pourquoi ? Et comment corriger ?

```tsx
// app/compteur/page.tsx
import {useState} from 'react';

export default function Compteur() {
    const [count, setCount] = useState(0);

    return (
        <div>
            <p>Vous avez cliqué {count} fois</p>
            <button onClick={() => setCount(count + 1)}>
                Cliquez-moi
            </button>
        </div>
    );
}
```

#### Correction exercice 1

{collapsible="true"}
> **L'erreur :**
> Next.js va crier : `Error: useState only works in Client Components`.
> Comme nous sommes dans `app/`, le composant est par défaut un **Server Component**. Or, les Server Components ne
> supportent pas `useState` ni `onClick`.
>
> **La correction :**
> Ajouter `'use client'` à la toute première ligne.
>
> ```tsx
> 'use client'; // <--- INDISPENSABLE
> 
> import { useState } from 'react';
>
> export default function Compteur() {
>   // ... le reste du code
> }
> ```

---

## 3. Le Pattern de Composition (L'architecture idéale)

### Le Problème : La contagion du client

Si vous mettez `'use client'` dans votre `layout.tsx` racine, **toute** votre application devient une application "
Client-side". Vous perdez les avantages des Server Components.

<tip>
<b>Règle d'or :</b> Repoussez le `'use client'` le plus loin possible dans les "feuilles" de votre arbre de composants.
</tip>

### L'Approche : "L'îlot d'interactivité"

Imaginez une page statique (Server Component) avec un petit bouton interactif au milieu.

1. La **Page** reste un Server Component (récupère les données, affiche le texte).
2. Le **Bouton** est extrait dans son propre fichier avec `'use client'`.
3. La Page importe le Bouton.

C'est valide : Un Server Component peut importer un Client Component.

```plantuml
@startuml
skinparam handwritten true
skinparam componentStyle rectangle

package "Server (Côté Serveur)" {
  [Page (RSC)] 
  [Header (RSC)]
  [Footer (RSC)]
}

package "Client (Navigateur)" {
  [SearchBar (Client)]
  [LikeButton (Client)]
}

[Page (RSC)] --> [Header (RSC)]
[Page (RSC)] --> [Footer (RSC)]
[Header (RSC)] --> [SearchBar (Client)] : Importe
[Page (RSC)] --> [LikeButton (Client)] : Importe

note right of [SearchBar (Client)]
  Contient 'use client'
  Gère l'état et les clicks
end note
@enduml
```

### Exercice 2 : Refactoring

**Situation :**
Vous avez un gros fichier `app/produit/page.tsx` qui contient la description du produit (statique) et une galerie
d'images complexe (interactive). Pour que la galerie marche, vous avez mis `'use client'` sur toute la page.

**Problème :** Le SEO de la description du produit est moins bon car tout est considéré comme du code client, et le
chargement est plus lourd.

**Tâche :** Décrivez la stratégie pour optimiser cela.

#### Correction exercice 2

{collapsible="true"}
> **Stratégie de découpage :**
>
> 1. **Garder `app/produit/page.tsx` comme Server Component** (supprimer `'use client'`).
> 2. Y laisser le titre, la description, le prix (HTML statique).
> 3. **Créer un nouveau composant** `components/ProductGallery.tsx`.
> 4. Mettre `'use client'` dans `ProductGallery.tsx`.
> 5. Déplacer toute la logique d'images (state, effets, click) dans ce fichier.
> 6. Importer `<ProductGallery />` dans `page.tsx`.
>
> **Résultat :** La page se charge instantanément (HTML serveur), et seul le JavaScript nécessaire à la galerie est
> téléchargé par le navigateur.

---

## 4. Passer des Server Components dans des Client Components

Il y a une subtilité importante.

* Server Component importe Client Component.
* Client Component importe Client Component.
* **Client Component NE PEUT PAS importer Server Component.**

Pourquoi ? Parce que si un composant client importe un composant serveur, ce dernier doit être envoyé au navigateur,
donc il devient *de facto* un composant client.

**La Solution : Les `children` (Composition)**

Si vous voulez mettre un composant serveur *à l'intérieur* d'un composant client (ex: un cadre interactif qui entoure du
contenu statique), vous devez passer le composant serveur via les **props** (généralement `children`).

**Exemple : Un contexte de thème**

```tsx
// components/ThemeProvider.tsx
'use client'
// Ce composant doit être client car il utilise React Context

export default function ThemeProvider({children}) {
    return (
        <div id="theme-root">{children}</div>
    );
}
```

```tsx
// app/layout.tsx
import ThemeProvider from '@/components/ThemeProvider';

export default function RootLayout({children}) {
    return (
        <html>
        <body>
        <ThemeProvider>
            {/* Ceci fonctionne ! 'children' peut être du contenu Serveur */}
            {children}
        </ThemeProvider>
        </body>
        </html>
    );
}
```

---

## TP : Le Système de "Likes"

**Objectif :** Créer une page mixte combinant contenu serveur et interactivité client.

**Scénario :**
Vous créez une page de détails pour un article de blog. Le contenu de l'article est statique (Server), mais il y a un
bouton "J'aime" qui compte les clics (Client).

**Consignes :**

1. **Structurez les fichiers :**
    * `app/article/page.tsx` (Server Component).
    * `components/LikeButton.tsx` (Client Component).
2. **Le Composant `LikeButton` :**
    * Doit utiliser `useState` pour gérer un compteur.
    * Affiche un bouton "❤️ J'aime (x)".
    * Incrémente le compteur au clic.
3. **La Page `Article` :**
    * Affiche un titre H1 et quelques paragraphes de *lorem ipsum*.
    * Importe et affiche le `LikeButton` à la fin de l'article.
    * Ajoutez un `console.log("Rendu Serveur")` dans la page pour vérifier où ça s'exécute.

#### Correction du TP

{collapsible="true"}
> **1. Le Composant Client (`components/LikeButton.tsx`)**
>
> ```tsx
> 'use client'; // Indispensable pour l'interactivité
>
> import { useState } from 'react';
>
> export default function LikeButton() {
>   const [likes, setLikes] = useState(0);
>
>   return (
>     <button 
>       onClick={() => setLikes(likes + 1)}
>       className="bg-red-500 text-white px-4 py-2 rounded hover:bg-red-600 transition"
>     >
>       J'aime ({likes})
>     </button>
>   );
> }
> ```
>
> **2. La Page Serveur (`app/article/page.tsx`)**
>
> ```tsx
> import LikeButton from '@/components/LikeButton';
>
> export default function ArticlePage() {
>   console.log("--- Je suis exécuté sur le SERVEUR ---");
>
>   return (
>     <main className="max-w-2xl mx-auto p-10">
>       <h1 className="text-4xl font-bold mb-6">Pourquoi Next.js est génial</h1>
>       
>       <p className="mb-4 text-gray-700">
>         Lorem ipsum dolor sit amet, consectetur adipiscing elit. 
>         Sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.
>       </p>
>       
>       <p className="mb-8 text-gray-700">
>         Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris 
>         nisi ut aliquip ex ea commodo consequat.
>       </p>
>
>       {/* Intégration de l'îlot d'interactivité */}
>       <div className="border-t pt-4">
>         <LikeButton />
>       </div>
>     </main>
>   );
> }
> ```
>
> **Observation :**
> Si vous regardez votre terminal (où tourne `npm run dev`), vous verrez le log. Si vous regardez la console du
> navigateur (F12), vous ne le verrez pas (sauf si le LikeButton avait aussi un log).

---

## Auto-évaluation

**Question 1 :** Par défaut, un composant dans `app/` est :

1. Un Client Component.
2. Un Server Component.
3. Hybride.

**Question 2 :** Quelle ligne doit-on ajouter pour utiliser `useState` ?

1. `'use server'`
2. `'use client'`
3. `'use hooks'`
4. `'use state'`

**Question 3 :** Je veux accéder à la base de données directement dans mon composant. Quel type de composant dois-je
utiliser ?

1. Server Component.
2. Client Component.

**Question 4 :** Vrai ou Faux : Un "Client Component" n'est jamais rendu sur le serveur.
*(Vrai / Faux)*

**Question 5 :** Pourquoi est-il recommandé de repousser les Client Components "au bout" de l'arbre (les feuilles) ?

1. Pour faire joli.
2. Pour réduire la taille du code JavaScript envoyé au navigateur (Bundle Size).
3. Parce que CSS ne marche pas sur le serveur.

#### Correction Auto-évaluation

{collapsible="true"}
> **Réponses :**
>
> 1. **Réponse 2 : Un Server Component**.
> 2. **Réponse 2 : `'use client'`**.
> 3. **Réponse 1 : Server Component** (C'est sécurisé et performant).
> 4. **Faux**. Un Client Component est pré-rendu en HTML sur le serveur (SSR) pour l'affichage initial, puis hydraté sur
     le client.
> 5. **Réponse 2 : Pour réduire la taille du Javascript**. Plus on garde de code côté serveur, moins le navigateur a de
     travail à faire.

---

## 🎓 Conclusion

Vous venez de franchir l'étape la plus conceptuelle de Next.js.
Rappelez-vous simplement de cette règle : **"Serveur par défaut, Client si nécessaire".**

Cette architecture vous permet d'avoir le meilleur des deux mondes : la vitesse du HTML statique et la richesse des
applications interactives modernes.

### Pour aller plus loin

Maintenant que nous savons *où* écrire notre code (Serveur ou Client), nous devons apprendre à l'alimenter en données.
Dans le prochain module, nous verrons comment récupérer des données (Data Fetching) de manière efficace.

### Suggestion de projet (Niveau Intermédiaire)

**"Catalogue de Films Interactif"** :

* Créez une page qui liste des films (Tableau statique en dur dans un Server Component pour l'instant).
* Pour chaque film, créez un composant `<FavoriteToggle />` (Client Component) qui permet de changer une icône étoile (
  vide/pleine) au clic.
* Le défi : ne pas rendre toute la liste en Client Component, mais seulement les petits boutons étoiles.