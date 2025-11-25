# Module 5 : Mutations et Server Actions

## Objectifs pédagogiques

* Comprendre le concept de **Server Action** (RPC).
* Créer des formulaires qui fonctionnent sans JavaScript côté client (Progressive Enhancement).
* Gérer les mises à jour de l'interface après une modification de données (`revalidatePath`, `redirect`).
* Améliorer l'expérience utilisateur (UX) avec `useFormStatus` et la gestion des erreurs.
* Sécuriser les entrées avec de la validation (Zod).

## Introduction

Jusqu'à présent, nous avons appris à **lire** des données. Maintenant, nous allons apprendre à en **écrire** (Créer,
Modifier, Supprimer).

Dans une application React classique, pour envoyer un formulaire, vous deviez :

1. Créer une API REST (`POST /api/contact`).
2. Dans votre composant, créer un état `useState` pour chaque champ.
3. Gérer le `onSubmit` avec `e.preventDefault()`.
4. Faire un `fetch` vers votre API.
5. Gérer le chargement et les erreurs.

C'est long. Très long.

Next.js introduit les **Server Actions**. C'est une fonctionnalité qui vous permet d'appeler une fonction qui s'exécute
sur le serveur **directement depuis votre composant**, comme si c'était une fonction locale.

<note>
<b>Analogie : Le Tube Pneumatique</b>
<br/>
Imaginez les anciens systèmes de tubes pneumatiques dans les banques ou les grands magasins.
<br/>
Avec une API classique, vous devez sortir du bâtiment, prendre votre voiture, aller au centre de traitement, déposer votre dossier et revenir.
<br/>
Avec les <b>Server Actions</b>, vous mettez votre formulaire dans une capsule, vous l'insérez dans le tube directement depuis votre bureau (le composant), et "Vloum !", il est aspiré vers le serveur, traité, et la réponse revient par le même tube. Vous n'avez pas quitté votre chaise, et vous n'avez pas eu besoin de construire de route.
</note>

---

## 1. Introduction aux Server Actions

### La Théorie : La directive `'use server'`

Une Server Action est une fonction asynchrone marquée par la directive `'use server'`. Elle peut être définie :

1. À l'intérieur d'un Server Component.
2. Dans un fichier séparé (recommandé pour la réutilisabilité).

Quand vous appelez cette fonction depuis un formulaire ou un bouton, Next.js crée automatiquement une requête HTTP POST
en arrière-plan. C'est transparent pour vous.

### Exemple Simple : Formulaire sans JS

Voici comment créer un formulaire qui fonctionne même si le JavaScript est désactivé sur le navigateur.

```tsx
// app/page.tsx
import {revalidatePath} from "next/cache";

// Base de données simulée (variable globale pour l'exemple)
let todos: string[] = ["Acheter du pain"];

export default function Page() {

    // 1. Définition de l'action serveur
    async function createTodo(formData: FormData) {
        'use server'; // <--- LA MAGIE OPÈRE ICI

        const newTodo = formData.get("todo") as string;
        console.log("Reçu sur le serveur :", newTodo);

        // Simulation d'ajout en BDD
        if (newTodo) todos.push(newTodo);

        // Rafraîchir l'affichage
        revalidatePath("/");
    }

    return (
        <main className="p-10">
            <h1>Ma Todo List</h1>
            <ul>
                {todos.map((t, i) => <li key={i}>{t}</li>)}
            </ul>

            {/* 2. Connexion via l'attribut action */}
            <form action={createTodo} className="mt-4 border p-4">
                <input
                    name="todo"
                    className="border p-2 mr-2 text-black"
                    placeholder="Nouvelle tâche..."
                />
                <button type="submit" className="bg-blue-500 text-white p-2">
                    Ajouter
                </button>
            </form>
        </main>
    );
}
```

```plantuml
@startuml
actor User
participant "Navigateur" as Client
participant "Next.js Server" as Server
database "Base de Données" as DB

User -> Client: Remplit le formulaire et valide
Client -> Server: Envoie requête POST (Cachée)
note right: Payload: { todo: "Lait" }
Server -> Server: Exécute la fonction createTodo()
Server -> DB: Insert "Lait"
Server -> Server: revalidatePath('/')
Server -> Server: Régénère le HTML de la page
Server --> Client: Renvoie le nouveau HTML
Client -> User: Affiche la liste mise à jour
@enduml
```

---

## 2. Revalidation et Redirection

Une fois l'action effectuée, l'interface utilisateur doit refléter le changement. Next.js ne met pas à jour le cache
automatiquement, vous devez lui dire quoi faire.

### `revalidatePath(path)`

Dit à Next.js : "Les données de cette URL ont changé, oublie le cache et régénère la page lors de la prochaine visite ou
immédiatement".

* Exemple : Après avoir ajouté un commentaire, on revalide `/post/123`.

### `redirect(path)`

Redirige l'utilisateur vers une autre page.

* Exemple : Après avoir créé un produit, on redirige vers `/products`.

<warning>
<b>Attention :</b> <code>redirect()</code> lance une erreur spéciale pour fonctionner. Elle doit toujours être appelée à la fin de l'action, en dehors des blocs <code>try/catch</code>.
</warning>

### Exercice 1 : Formulaire de Newsletter

**Énoncé :**

1. Créez une page `app/newsletter/page.tsx`.
2. Ajoutez un formulaire simple avec un champ `email` et un bouton "S'inscrire".
3. Créez une Server Action `subscribe` qui :
    * Affiche l'email dans la console du serveur.
    * Simule une attente de 1 seconde.
    * Redirige l'utilisateur vers `/newsletter/merci`.
4. Créez la page de destination `app/newsletter/merci/page.tsx` avec un message de succès.

#### Correction exercice 1

{collapsible="true"}
> **Fichier `app/newsletter/page.tsx`**
> ```tsx
> import { redirect } from "next/navigation";
>
> export default function NewsletterPage() {
>   
>   async function subscribe(formData: FormData) {
>     'use server';
>     
>     const email = formData.get("email");
>     console.log("Nouvel inscrit :", email);
>     
>     // Simulation délai
>     await new Promise(r => setTimeout(r, 1000));
>     
>     // Redirection
>     redirect("/newsletter/merci");
>   }
>
>   return (
>     <div className="p-10">
>       <h1 className="text-2xl mb-4">Inscrivez-vous !</h1>
>       <form action={subscribe} className="flex gap-2">
>         <input 
>           type="email" 
>           name="email" 
>           required 
>           placeholder="votre@email.com"
>           className="border p-2"
>         />
>         <button className="bg-green-600 text-white px-4 py-2">Go</button>
>       </form>
>     </div>
>   );
> }
> ```
>
> **Fichier `app/newsletter/merci/page.tsx`**
> ```tsx
> export default function MerciPage() {
>   return (
>     <div className="p-10 text-center">
>       <h1 className="text-4xl">🎉 Merci !</h1>
>       <p>Votre inscription est validée.</p>
>     </div>
>   );
> }
> ```

---

## 3. UX : État de chargement (`useFormStatus`)

Le problème avec l'approche "Formulaire HTML basique", c'est que l'utilisateur ne sait pas si sa requête est en cours de
traitement. Il peut cliquer 10 fois sur le bouton.

Nous allons utiliser le hook `useFormStatus` pour désactiver le bouton pendant l'envoi.

<note>
<b>Règle importante :</b> <code>useFormStatus</code> est un Hook, il ne fonctionne que dans un <b>Client Component</b>. De plus, il doit être utilisé dans un composant qui est <b>à l'intérieur</b> du <code>&lt;form&gt;</code>.
</note>

### La Pratique : Extraire le bouton

Nous devons créer un composant bouton dédié.

```tsx
// components/SubmitButton.tsx
'use client'; // Hook = Client

import {useFormStatus} from "react-dom";

export default function SubmitButton() {
    const {pending} = useFormStatus();

    return (
        <button
            type="submit"
            disabled={pending}
            className={`p-2 text-white ${pending ? 'bg-gray-400' : 'bg-blue-500'}`}
        >
            {pending ? "Envoi..." : "Envoyer"}
        </button>
    );
}
```

Ensuite, on l'utilise dans notre page serveur :

```tsx
import SubmitButton from "@/components/SubmitButton";

// ... dans le JSX de la page
<form action={monAction}>
    <input name="data"/>
    <SubmitButton/> {/* Le bouton est "enfant" du form */}
</form>
```

---

## 4. Validation des données (Zod)

Ne faites jamais confiance à ce qui arrive du client. Un utilisateur malin peut modifier le HTML pour envoyer n'importe
quoi.

Nous utiliserons la librairie **Zod** pour valider les schémas.

1. Installez Zod : `npm install zod`
2. Définissez un schéma.
3. Validez dans l'action.

### Exemple complet sécurisé

```tsx
// actions.ts (Fichier séparé pour les actions)
'use server';

import {z} from "zod";
import {revalidatePath} from "next/cache";

// Définition du schéma
const schema = z.object({
    username: z.string().min(3, "Le nom doit faire au moins 3 caractères"),
    email: z.string().email("Email invalide"),
});

export async function registerUser(prevState: any, formData: FormData) {
    // Extraction des données brutes
    const rawData = {
        username: formData.get("username"),
        email: formData.get("email"),
    };

    // Validation
    const validatedFields = schema.safeParse(rawData);

    // Gestion erreur validation
    if (!validatedFields.success) {
        return {
            message: "Erreur de validation",
            errors: validatedFields.error.flatten().fieldErrors,
        };
    }

    // Si tout est OK
    console.log("Sauvegarde en BDD :", validatedFields.data);

    return {message: "Utilisateur enregistré avec succès !"};
}
```

*Note : Pour afficher ces erreurs de retour côté client, on utilise généralement `useFormState` (ou `useActionState`
dans les versions React Canary/19), mais cela dépasse le cadre de ce module d'introduction.*

---

## TP : Le Livre d'Or (Guestbook)

**Objectif :** Créer un système de commentaires complet avec Server Actions, Revalidation et Loading State.

**Consignes :**

1. **Données :** Simulez une base de données avec un tableau en mémoire (dans un fichier `lib/data.ts` par exemple) ou
   simplement en haut de votre fichier page.
    * Structure : `{ id: number, name: string, message: string }`.
2. **Composant `GuestbookForm` :**
    * Doit être un Client Component (pour vider le champ après envoi via `ref` ou simplement pour utiliser
      `useFormStatus` dans un sous-composant).
    * Doit contenir des champs "Nom" et "Message".
    * Utilisez un bouton avec `useFormStatus` pour montrer "Envoi en cours...".
3. **Action Serveur :**
    * Récupère les données.
    * Attend 2 secondes (simulation).
    * Ajoute le message au tableau.
    * Revalide le chemin.
4. **Affichage :**
    * Affichez la liste des messages en dessous du formulaire.

#### Correction du TP

{collapsible="true"}
> **1. L'action serveur (`app/actions.ts`)**
> ```tsx
> 'use server';
> 
> import { revalidatePath } from "next/cache";
>
> // Simuler une BDD persistante tant que le serveur tourne
> export type Entry = { name: string; message: string };
> export const db: Entry[] = []; 
>
> export async function addEntry(formData: FormData) {
>   const name = formData.get("name") as string;
>   const message = formData.get("message") as string;
>
>   // Petit délai pour voir le loader
>   await new Promise((resolve) => setTimeout(resolve, 2000));
>
>   if (name && message) {
>     db.push({ name, message });
>     revalidatePath("/guestbook"); // Rafraîchit la page
>   }
> }
> ```
>
> **2. Le Bouton Submit (`components/SubmitBtn.tsx`)**
> ```tsx
> 'use client';
> import { useFormStatus } from "react-dom";
>
> export default function SubmitBtn() {
>   const { pending } = useFormStatus();
>   return (
>     <button 
>       disabled={pending}
>       className="bg-blue-600 text-white px-4 py-2 rounded disabled:bg-gray-400"
>     >
>       {pending ? "Signature en cours..." : "Signer le livre"}
>     </button>
>   );
> }
> ```
>
> **3. La Page (`app/guestbook/page.tsx`)**
> ```tsx
> import { addEntry, db } from "../actions"; // Adapter le chemin
> import SubmitBtn from "@/components/SubmitBtn";
>
> export default function Guestbook() {
>   return (
>     <main className="max-w-xl mx-auto p-10">
>       <h1 className="text-3xl font-bold mb-8">Livre d'Or</h1>
>
>       <form action={addEntry} className="flex flex-col gap-4 mb-10 border p-6 rounded bg-gray-50">
>         <input 
>           name="name" 
>           placeholder="Votre nom" 
>           required 
>           className="border p-2 rounded"
>         />
>         <textarea 
>           name="message" 
>           placeholder="Votre message..." 
>           required 
>           className="border p-2 rounded"
>         />
>         <SubmitBtn />
>       </form>
>
>       <div className="space-y-4">
>         <h2 className="text-xl font-semibold">Messages récents :</h2>
>         {db.length === 0 && <p className="text-gray-500">Soyez le premier !</p>}
>         {db.map((entry, i) => (
>           <div key={i} className="border-b pb-2">
>             <p className="font-bold">{entry.name}</p>
>             <p className="text-gray-700">{entry.message}</p>
>           </div>
>         ))}
>       </div>
>     </main>
>   );
> }
> ```

---

## Auto-évaluation

**Question 1 :** Quelle directive doit être présente au début d'une fonction pour qu'elle soit une Server Action ?

1. `'use client'`
2. `'use server'`
3. `'server action'`
4. `async function`

**Question 2 :** Comment récupérer la valeur d'un input nommé "username" dans une Server Action ?

1. `req.body.username`
2. `formData.get('username')`
3. `useState('username')`
4. `document.getElementById('username').value`

**Question 3 :** À quoi sert `revalidatePath('/blog')` ?

1. À rediriger l'utilisateur vers le blog.
2. À valider les données du formulaire.
3. À effacer le cache de la page blog pour afficher les nouvelles données.

**Question 4 :** Pour utiliser `useFormStatus` (gestion du loading), le composant doit être :

1. Un Server Component.
2. Un Client Component.
3. Défini directement dans la page.

**Question 5 :** Peut-on appeler une Server Action depuis un `useEffect` ou un `onClick` ?

1. Non, uniquement via l'attribut `action` d'un formulaire.
2. Oui, c'est juste une fonction asynchrone JavaScript standard.

#### Correction Auto-évaluation

{collapsible="true"}
> **Réponses :**
>
> 1. **Réponse 2 : `'use server'`**.
> 2. **Réponse 2 : `formData.get('username')`**.
> 3. **Réponse 3 : À effacer le cache**. C'est ce qui permet à l'interface de se mettre à jour.
> 4. **Réponse 2 : Un Client Component**. Tous les hooks React nécessitent `'use client'`.
> 5. **Réponse 2 : Oui**. Bien que l'utilisation principale soit via les formulaires, on peut invoquer une Server Action
     n'importe où (ex: `onClick={() => myAction()}`).

---

## 🎓 Conclusion

Vous possédez maintenant les compétences d'un développeur Fullstack !
Vous savez créer des interfaces (Modules 1-3), récupérer des données (Module 4) et maintenant modifier ces données via
les Server Actions.

Ce modèle simplifie énormément le code en supprimant la couche API intermédiaire pour les besoins internes de
l'application.

### Pour aller plus loin

Dans une vraie application, vous aurez besoin de styliser tout cela pour que ce soit agréable à l'œil. Dans le prochain
module, nous parlerons de **CSS, Tailwind et des Assets**.

### Suggestion de projet (Niveau Avancé)

**"Todo List Drag & Drop"** :

* Affichez une liste de tâches.
* Utilisez une Server Action pour ajouter une tâche.
* Utilisez une Server Action pour supprimer une tâche (bouton avec form action).
* *(Bonus)* : Ajoutez un bouton pour passer une tâche en "Terminé" qui met à jour la base de données sans rechargement
  visible (juste une Server Action invoquée au clic).