# Module 4 : Gestion des Données (Data Fetching)

## Objectifs pédagogiques

* Comprendre comment récupérer des données côté serveur avec l'API `fetch` étendue.
* Maîtriser les stratégies de mise en cache : **Statique**, **Dynamique**, et **ISR**.
* Améliorer l'expérience utilisateur grâce au **Streaming** et à `<Suspense>`.
* Oublier le pattern `useEffect` + `fetch` pour la récupération initiale de données.

## Introduction

Si vous venez de React "classique", vous avez sûrement l'habitude de ce schéma :

1. Le composant s'affiche (vide ou avec un spinner).
2. `useEffect` se déclenche.
3. On appelle l'API.
4. On met les données dans un `useState`.
5. Le composant se rafraîchit avec les données.

C'est ce qu'on appelle le "Client-side Fetching". C'est fonctionnel, mais cela oblige le navigateur de l'utilisateur à
faire tout le travail, et Google ne voit rien au premier chargement.

Avec Next.js App Router, nous allons récupérer les données **directement sur le serveur**, avant même d'envoyer le HTML.

<note>
<b>Analogie : Le Journal TV vs Netflix</b>
<br/>
<b>Statique (Cache) :</b> C'est comme un film sur Netflix. Il est enregistré une fois, stocké sur les serveurs, et tout le monde voit la même chose très vite.
<br/>
<b>Dynamique (No-Cache) :</b> C'est comme le Journal TV en direct. Le contenu change à chaque seconde, il ne peut pas être pré-enregistré.
<br/>
<b>ISR (Incremental Static Regeneration) :</b> C'est comme un journal météo mis à jour toutes les heures. Entre 14h00 et 15h00, tout le monde voit la même carte. À 15h00, une nouvelle carte est générée automatiquement.
</note>

---

## 1. Fetch API étendu

### La Pratique : Async Server Components

Dans les Server Components, vous pouvez rendre votre fonction `async`. Cela vous permet d'attendre (`await`) une
promesse directement dans le corps du composant. C'est une révolution en React.

```tsx
// app/users/page.tsx

// 1. Définir le type de données
type User = {
    id: number;
    name: string;
}

// 2. Fonction de récupération (peut être dans un fichier séparé)
async function getUsers(): Promise<User[]> {
    const res = await fetch('https://jsonplaceholder.typicode.com/users');

    if (!res.ok) {
        throw new Error('Failed to fetch data');
    }

    return res.json();
}

// 3. Le Composant Async
export default async function UsersPage() {
    const users = await getUsers(); // <-- Pause ici le temps que le serveur récupère les données

    return (
        <main>
            <h1>Liste des utilisateurs</h1>
            <ul>
                {users.map((user) => (
                    <li key={user.id}>{user.name}</li>
                ))}
            </ul>
        </main>
    );
}
```

### La Théorie

Next.js a modifié la fonction native `fetch` du Web. Elle ne fait pas qu'appeler une URL, elle gère aussi le **Cache**
et la **Déduplication**.
Si vous appelez `getUsers()` à 5 endroits différents de votre page, Next.js ne fera qu'une seule requête réelle à l'API.

---

## 2. Stratégies de Rendu (Caching)

C'est ici que vous décidez de la fraîcheur de vos données. Tout se joue dans le deuxième argument de `fetch`.

### A. Static Data Fetching (Par défaut)

Next.js met en cache le résultat indéfiniment (jusqu'au prochain build). C'est idéal pour des données qui ne changent
jamais (Articles de blog, FAQ).

```tsx
// Comportement par défaut (équivalent à 'force-cache')
fetch('https://api.example.com/data'); 
```

### B. Dynamic Data Fetching (Temps réel)

Pour des données qui changent à chaque requête (Prix de bourse, Données utilisateur connecté). On désactive le cache.

```tsx
fetch('https://api.example.com/data', {cache: 'no-store'});
```

### C. Revalidation (ISR)

Le compromis parfait. On garde le cache pendant une durée définie (ex: 60 secondes). Si un utilisateur vient après 60s,
Next.js sert la vieille page *une dernière fois*, puis régénère la nouvelle en arrière-plan pour le suivant.

```tsx
fetch('https://api.example.com/data', {next: {revalidate: 60}});
```

### Diagramme de décision

```plantuml
@startuml
skinparam activityBackgroundColor #FEFECE
skinparam activityBorderColor #A80036

start
:J'ai besoin de données;
if (Les données changent-elles souvent ?) then (Non, jamais)
  :Utiliser le **Défaut**;
  note right: fetch(url)\nBuild Time
else (Oui)
  if (Besoin de temps réel critique ?) then (Oui, à la seconde près)
    :Utiliser **no-store**;
    note right: fetch(url, { cache: 'no-store' })\nRequest Time
  else (Non, une minute de délai est acceptable)
    :Utiliser **ISR**;
    note right: fetch(url, { next: { revalidate: 60 } })\nHybrid
  endif
endif
stop
@enduml
```

### Exercice 1 : Le Menu du Restaurant

**Contexte :**
Vous développez le site d'un restaurant.

1. La liste des "Classiques" change une fois par an.
2. Le "Plat du jour" change tous les matins.

**Tâche :**
Écrivez deux appels `fetch` fictifs avec les bonnes options de cache pour ces deux cas.

#### Correction exercice 1

{collapsible="true"}
> **Solution :**
>
> 1. **Les Classiques (Statique)**
     >     Comme cela change très rarement, on peut utiliser le comportement par défaut (ou forcer le cache).
     >     ```tsx
     > const classiques = await fetch('https://api.resto.com/classiques');
     > // ou
     > const classiques = await fetch('https://api.resto.com/classiques', { cache: 'force-cache' });
     >     ```
>
> 2. **Le Plat du Jour (ISR ou Dynamique)**
     >     Si le site est "rebuildé" tous les jours, le statique suffit. Mais si l'admin change le plat via un CMS sans
     rebuild, il faut revalider. Disons toutes les heures (3600s) ou en "no-store" pour être sûr.
     >     ```tsx
     > // Option ISR (Recommandé pour la performance)
     > const platDuJour = await fetch('https://api.resto.com/plat-du-jour', { next: { revalidate: 3600 } });
     >
     >     // Option Dynamique (Si on veut être sûr à 100% tout de suite)
     > const platDuJour = await fetch('https://api.resto.com/plat-du-jour', { cache: 'no-store' });
     >     ```

---

## 3. Streaming et Suspense

### Le Problème : Le maillon faible

Avec les Server Components `async`, le navigateur ne reçoit **rien** tant que le `await` n'est pas fini.
Si votre API met 3 secondes à répondre, l'utilisateur voit une page blanche pendant 3 secondes. C'est mauvais.

### La Solution : Streaming

Nous voulons envoyer le HTML de la page (Header, Footer, Sidebar) tout de suite, et afficher un "trou" (skeleton ou
spinner) là où sera le contenu lent.

On utilise le composant `<Suspense>` de React.

```tsx
import {Suspense} from 'react';
import SlowComponent from './SlowComponent';
import LoadingSkeleton from './LoadingSkeleton';

export default function Page() {
    return (
        <div>
            <h1>Ma Page Rapide</h1>
            <p>Ce texte s'affiche instantanément.</p>

            {/* Le contenu lent est encapsulé */}
            <Suspense fallback={<LoadingSkeleton/>}>
                <SlowComponent/>
            </Suspense>
        </div>
    );
}
```

### Exercice 2 : Simulation de lenteur

**Énoncé :**

1. Créez un composant `app/components/SlowData.tsx`.
2. Dans ce composant, créez une fonction `wait(ms)` qui retourne une promesse résolue après `ms` millisecondes.
3. Utilisez `await wait(3000)` avant de retourner du JSX (ex: "Données chargées !").
4. Dans `app/page.tsx`, importez `SlowData`, enveloppez-le dans un `<Suspense>` avec un fallback "Chargement...".

#### Correction exercice 2

{collapsible="true"}
> **Fichier `app/components/SlowData.tsx`**
> ```tsx
> async function wait(ms: number) {
>   return new Promise(resolve => setTimeout(resolve, ms));
> }
>
> export default async function SlowData() {
>   await wait(3000); // Bloque pendant 3 secondes
>   return <div className="p-4 bg-green-100 text-green-800">✅ Données chargées !</div>;
> }
> ```
>
> **Fichier `app/page.tsx`**
> ```tsx
> import { Suspense } from 'react';
> import SlowData from './components/SlowData';
>
> export default function Home() {
>   return (
>     <main className="p-10">
>       <h1 className="text-2xl font-bold mb-4">Test de Streaming</h1>
>       
>       <Suspense fallback={<div className="p-4 bg-gray-200">⏳ Chargement long...</div>}>
>         <SlowData />
>       </Suspense>
>     </main>
>   );
> }
> ```
> *Résultat : Vous verrez le titre immédiatement, puis "Chargement long...", et enfin "Données chargées !" après 3s.*

---

## TP : Dashboard Météo (Simulé)

**Objectif :** Créer un dashboard qui combine des données rapides (statiques) et des données lentes (dynamiques) avec
une gestion propre du chargement.

**Scénario :**
Vous créez un tableau de bord météo.

1. **Header :** Nom de la ville (Statique, rapide).
2. **Météo Actuelle :** Température (API externe, moyenne vitesse, doit être à jour).
3. **Prévisions 7 jours :** Calcul complexe (Lent, simulé).

**Consignes :**

1. Utilisez l'API gratuite : `https://jsonplaceholder.typicode.com/users/1` (pour simuler la météo actuelle, on
   affichera le nom de l'user comme si c'était la ville/température).
2. Configurez cet appel pour qu'il ne soit **jamais** mis en cache (`no-store`).
3. Créez un composant `Forecast` qui simule une attente de 4 secondes et affiche "Pluie demain".
4. Dans la page principale, affichez tout cela. L'utilisateur doit voir la "Météo actuelle" dès que possible, et un
   squelette de chargement pour les "Prévisions".

#### Correction du TP

{collapsible="true"}
> **1. Le Composant de données temps réel (`components/CurrentWeather.tsx`)**
> ```tsx
> async function getWeather() {
>   // On utilise no-store pour simuler du temps réel
>   const res = await fetch('https://jsonplaceholder.typicode.com/users/1', { 
>     cache: 'no-store' 
>   });
>   return res.json();
> }
>
> export default async function CurrentWeather() {
>   const data = await getWeather();
>   return (
>     <div className="border p-4 rounded bg-blue-50 mb-4">
>       <h2 className="text-xl font-bold">Météo à {data.address.city}</h2>
>       <p className="text-3xl">24°C (Donnée simulée par {data.username})</p>
>     </div>
>   );
> }
> ```
>
> **2. Le Composant lent (`components/Forecast.tsx`)**
> ```tsx
> export default async function Forecast() {
>   // Simulation de lenteur
>   await new Promise(resolve => setTimeout(resolve, 4000));
>
>   return (
>     <div className="border p-4 rounded bg-yellow-50">
>       <h3 className="font-bold">Prévisions 7 jours</h3>
>       <ul>
>         <li>Lundi: ☀️</li>
>         <li>Mardi: 🌧️</li>
>         <li>Mercredi: ⛅</li>
>       </ul>
>     </div>
>   );
> }
> ```
>
> **3. La Page (`app/dashboard/page.tsx`)**
> ```tsx
> import { Suspense } from 'react';
> import CurrentWeather from '@/components/CurrentWeather';
> import Forecast from '@/components/Forecast';
>
> export default function DashboardPage() {
>   return (
>     <main className="p-8">
>       <h1 className="text-3xl font-bold mb-8">Ma Météo</h1>
>       
>       {/* Chargement critique : on attend que ça soit prêt ou on laisse Next gérer le loading global */}
>       <CurrentWeather />
>
>       {/* Chargement secondaire : on ne bloque pas la page pour ça */}
>       <div className="mt-8">
>         <Suspense fallback={<p className="animate-pulse">Calcul des prévisions en cours...</p>}>
>           <Forecast />
>         </Suspense>
>       </div>
>     </main>
>   );
> }
> ```

---

## Auto-évaluation

**Question 1 :** Par défaut, comment se comporte `fetch` dans Next.js ?

1. Il ne met jamais en cache.
2. Il met en cache indéfiniment (Statique).
3. Il met en cache pendant 10 secondes.

**Question 2 :** Quelle option utiliser pour rafraîchir les données toutes les 60 secondes ?

1. `{ cache: 'no-store' }`
2. `{ revalidate: 60 }`
3. `{ next: { revalidate: 60 } }`
4. `setTimeout(60000)`

**Question 3 :** Si je fais `await fetch(...)` directement dans mon composant `page.tsx` sans Suspense, que se
passe-t-il ?

1. La page s'affiche progressivement.
2. L'utilisateur voit une page blanche tant que le fetch n'est pas fini.
3. Une erreur s'affiche.

**Question 4 :** Dans quel type de composant peut-on utiliser `async / await` ?

1. Client Component uniquement.
2. Server Component uniquement.
3. Les deux.

**Question 5 :** Quel est le rôle de `<Suspense>` ?

1. Gérer les erreurs API.
2. Afficher une interface de repli (fallback) pendant qu'un composant enfant charge ses données.
3. Mettre l'application en pause.

#### Correction Auto-évaluation

{collapsible="true"}
> **Réponses :**
>
> 1. **Réponse 2 : Il met en cache indéfiniment (Statique)**.
> 2. **Réponse 3 : `{ next: { revalidate: 60 } }`**.
> 3. **Réponse 2 : L'utilisateur voit une page blanche**. C'est le comportement bloquant par défaut des Server
     Components.
> 4. **Réponse 2 : Server Component uniquement**. Les Client Components ne peuvent pas être des fonctions async (pour le
     moment).
> 5. **Réponse 2 : Afficher une interface de repli**.

---

## 🎓 Conclusion

Vous savez maintenant comment récupérer des données de manière performante !
Fini les `useEffect` complexes et les chaînes de chargement côté client. Avec Next.js, le serveur prépare les données,
et le streaming assure que l'utilisateur n'attend jamais inutilement.

### Pour aller plus loin

Récupérer des données, c'est bien (Lecture / GET). Mais comment en envoyer ? Comment créer, modifier ou supprimer des
données dans notre base ?
C'est l'objet du prochain module sur les **Server Actions**.

### Suggestion de projet (Niveau Intermédiaire)

**"Comparateur de Prix Crypto"** :

* Utilisez l'API publique CoinGecko.
* Affichez le Top 10 des cryptos (Cached, revalidate: 60s).
* Créez une page détail `/crypto/[id]`.
* Sur la page détail, affichez le prix actuel (no-store) et, via Suspense, affichez un graphique historique (qui est
  plus lent à charger).