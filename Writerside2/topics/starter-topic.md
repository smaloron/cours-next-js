# Module 1 : Introduction et Fondamentaux

## 🎯 Objectifs pédagogiques

*   Comprendre la différence fondamentale entre une *Single Page Application* (React classique) et une application *Next.js*.
*   Installer et configurer un environnement de développement Next.js (App Router).
*   Appréhender la structure des fichiers d'un projet Next.js moderne.
*   Nettoyer le code boilerplate pour partir sur des bases saines.

## 👋 Introduction

Bienvenue dans l'univers de Next.js !

Si vous maîtrisez déjà React, vous savez que c'est une librairie formidable pour construire des interfaces utilisateur dynamiques. Mais vous avez probablement rencontré ses limites : le référencement (SEO) est difficile, le temps de chargement initial peut être lent sur de gros projets, et il faut configurer manuellement le routage.

Next.js se présente comme le "Framework React pour la Production".

<note>
Imaginez que React est un moteur de voiture ultra-performant. C'est génial, mais pour rouler, vous avez besoin de roues, d'un châssis, d'un volant et de sièges. Next.js, c'est la voiture complète, prête à rouler, avec le moteur React sous le capot.
</note>

Dans ce module, nous allons poser les fondations de votre future application et comprendre pourquoi Next.js est devenu le standard de l'industrie.

---

## 1. Pourquoi Next.js ? (CSR vs SSR)

### L'histoire : Le montage de meuble

Pour comprendre l'intérêt de Next.js, utilisons une analogie simple : l'achat d'un meuble.

1.  **React classique (CSR - Client Side Rendering) :** Vous achetez un meuble en kit. Le magasin (le Serveur) vous donne un carton plat (un fichier HTML vide) et une notice de montage (le JavaScript). Vous rentrez chez vous (le Navigateur), vous ouvrez le carton et vous devez monter le meuble vous-même avant de pouvoir l'utiliser. C'est long au démarrage, et tant que ce n'est pas fini, la pièce semble vide.
2.  **Next.js (SSR - Server Side Rendering) :** Vous commandez un meuble sur mesure. Le menuisier (le Serveur) construit le meuble dans son atelier. Lorsqu'il vous le livre (le Navigateur), le meuble est déjà monté. Vous pouvez l'utiliser immédiatement.

### La Théorie

Next.js résout les problèmes du "Client-Side Rendering" (CSR) en déplaçant une partie du travail sur le serveur.

*   **Performance initiale :** Le HTML est généré sur le serveur et envoyé complet au navigateur. L'utilisateur voit le contenu plus vite.
*   **SEO (Search Engine Optimization) :** Les robots de Google (crawlers) voient directement le texte et les liens, contrairement à une page React vide qui attend le chargement du JS.
*   **Routing intégré :** Plus besoin de `react-router-dom`. L'architecture des dossiers définit vos routes (nous y reviendrons).

Voici un diagramme comparant les deux approches :

```plantuml
@startuml
skinparam handwritten true
skinparam monochrome true

actor User
participant "Navigateur" as Browser
participant "Serveur" as Server

group React Classique (CSR)
    User -> Browser: Demande la page
    Browser -> Server: Requête GET index.html
    Server --> Browser: Renvoie HTML vide + bundle.js
    Browser -> Browser: Télécharge & Exécute JS
    note right: L'utilisateur voit un écran blanc\nou un spinner pendant ce temps
    Browser -> Browser: Génère le DOM (Rendu)
    Browser --> User: Affiche la page
end

group Next.js (SSR)
    User -> Browser: Demande la page
    Browser -> Server: Requête GET
    Server -> Server: Génère le HTML complet
    Server --> Browser: Renvoie HTML pré-rendu
    Browser --> User: Affiche le contenu (Immédiat)
    Browser -> Browser: Hydratation (Rend la page interactive)
end
@enduml
```

### 💻 Exercice 1 : Analyse de cas

**Contexte :**
Vous êtes lead dev dans une agence. Un client vient vous voir pour deux projets différents :
1.  Un site e-commerce grand public qui vend des chaussures (besoin de SEO critique).
2.  Un tableau de bord d'administration (CRM) accessible uniquement par les employés via mot de passe.

**Question :**
Pour quel projet Next.js est-il *indispensable* par rapport à un React classique (Vite/CRA), et pourquoi ?

#### Correction exercice 1
{collapsible="true"}
> **Réponse :**
> Next.js est **indispensable pour le projet 1 (Site E-commerce)**.
>
> *   **Raison principale :** Le SEO. Pour vendre des chaussures, les pages produits doivent être indexées par Google. Avec le SSR de Next.js, le contenu est visible immédiatement par les robots d'indexation.
> *   **Raison secondaire :** La performance perçue (Core Web Vitals) est meilleure pour les clients sur mobile.
>
> Pour le **Projet 2 (CRM)**, Next.js est un bon choix, mais pas *indispensable*. Comme le contenu est privé, le SEO n'est pas nécessaire. Une SPA React classique suffirait, bien que Next.js apporte d'autres avantages (gestion des routes, backend intégré) qui restent utiles.

---

## 2. Installation et Structure (App Router)

### L'histoire : La mise en place du Chef

Avant de cuisiner un grand plat, un chef fait sa "mise en place". Il sort ses couteaux, prépare ses ingrédients et organise son plan de travail.
Installer Next.js, c'est préparer votre cuisine. Contrairement à d'autres frameworks où vous devez tout configurer (Webpack, Babel, Router), Next.js arrive avec une cuisine toute équipée.

### La Pratique : Création du projet

Ouvrez votre terminal favori. Nous allons utiliser `create-next-app` qui est l'outil officiel (équivalent de `vite` ou `create-react-app`).

<procedure title="Initialisation du projet" id="init-project">
    <step>
        <p>Naviguez vers votre dossier de projets.</p>
    </step>
    <step>
        <p>Lancez la commande suivante :</p>
        <code-block lang="bash">
        npx create-next-app@latest mon-premier-next
        </code-block>
    </step>
    <step>
        <p>Répondez aux questions interactives comme suit :</p>
        <list>
            <li>Would you like to use TypeScript? <b>Yes</b> (Standard industrie)</li>
            <li>Would you like to use ESLint? <b>Yes</b> (Qualité de code)</li>
            <li>Would you like to use Tailwind CSS? <b>Yes</b> (Nous l'utiliserons plus tard)</li>
            <li>Would you like to use `src/` directory? <b>No</b> (Gardons-le simple pour l'instant)</li>
            <li>Would you like to use App Router? <b>Yes</b> (C'est le standard moderne !)</li>
            <li>Would you like to customize the default import alias? <b>No</b></li>
        </list>
    </step>
    <step>
        <p>Entrez dans le dossier et lancez le serveur :</p>
        <code-block lang="bash">
        cd mon-premier-next
        npm run dev
        </code-block>
    </step>
    <step>
        <p>Ouvrez votre navigateur sur <code>http://localhost:3000</code>.</p>
    </step>
</procedure>

### La Théorie : Analyse de l'architecture

Depuis la version 13, Next.js utilise l'**App Router**. Tout se passe dans le dossier `app/`.

Voici une vue d'ensemble de la structure que nous venons de créer :

```plantuml
@startuml
salt
{
{T
 + mon-premier-next
 ++ .next/ (Généré par le build - ne pas toucher)
 ++ app/ (Le cœur de votre application)
 +++ favicon.ico
 +++ globals.css (Styles globaux)
 +++ layout.tsx (Le cadre commun à toutes les pages)
 +++ page.tsx (La page d'accueil "/")
 ++ public/ (Assets statiques : images, polices)
 ++ node_modules/
 ++ next.config.js (Configuration avancée)
 ++ package.json
 ++ tailwind.config.ts
 ++ tsconfig.json
}
}
@enduml
```

*   **`app/page.tsx`** : C'est l'équivalent de `App.js` ou de votre route `/` (Accueil).
*   **`app/layout.tsx`** : C'est le fichier qui enveloppe votre application. Il contient les balises `<html>` et `<body>`. Tout ce que vous mettez ici (Navbar, Footer) sera visible sur **toutes** les pages.
*   **`public/`** : Les fichiers accessibles directement via l'URL (ex: `mon-site.com/logo.png`).

### 💻 Exercice 2 : Exploration

**Énoncé :**
1. Ouvrez `app/page.tsx`.
2. Repérez le texte "Get started by editing".
3. Modifiez ce texte par "Bienvenue sur mon app Next.js !".
4. Sauvegardez et observez le navigateur.
5. Ouvrez `app/layout.tsx` et changez le titre de l'onglet dans les métadonnées (`title: "Create Next App"` -> `title: "Mon App"`).

#### Correction exercice 2
{collapsible="true"}
> **Fichier `app/page.tsx` (extrait) :**
> ```tsx
> export default function Home() {
>   return (
>     <main className="flex min-h-screen flex-col items-center justify-between p-24">
>       {/* ... autres codes ... */}
>       <p>Bienvenue sur mon app Next.js !</p>
>       {/* ... */}
>     </main>
>   );
> }
> ```
>
> **Fichier `app/layout.tsx` (extrait) :**
> ```tsx
> import type { Metadata } from "next";
> // ... imports
>
> export const metadata: Metadata = {
>   title: "Mon App", // Changement ici
>   description: "Generated by create next app",
> };
> // ...
> ```
> Vous devriez voir le texte changer instantanément (Fast Refresh) et le titre de l'onglet du navigateur se mettre à jour.

---

## 3. Nettoyage (Le "Clean Start")

### L'histoire : La page blanche

Quand vous emménagez dans un appartement déjà meublé mais dont la déco est horrible, la première chose à faire est de tout vider pour y mettre votre style.
Le boilerplate par défaut de Next.js est joli, mais rempli de code SVG et de CSS dont nous n'avons pas besoin pour apprendre. Nous allons faire "Tabula Rasa".

### La Pratique : Nettoyage du code

Nous allons transformer notre application en une page blanche propre.

1.  **Nettoyer le CSS global :**
    Ouvrez `app/globals.css`. Supprimez **tout** le contenu, mais gardez les directives Tailwind (les 3 premières lignes) :

    ```css
    @tailwind base;
    @tailwind components;
    @tailwind utilities;
    
    /* Tout le reste est supprimé */
    ```

2.  **Simplifier la page d'accueil :**
    Ouvrez `app/page.tsx`. Remplacez tout le code par ce composant simple :

    ```tsx
    export default function Home() {
      return (
        <main className="p-10">
          <h1 className="text-3xl font-bold text-blue-600">
            Hello World Next.js
          </h1>
          <p className="mt-4 text-gray-600">
            Ceci est une page propre prête pour le développement.
          </p>
        </main>
      );
    }
    ```

3.  **Nettoyer les assets :**
    Vous pouvez supprimer `public/next.svg` et `public/vercel.svg` si vous le souhaitez.

<note>
Remarquez que nous utilisons des classes comme <code>text-3xl</code> ou <code>p-10</code>. C'est <b>Tailwind CSS</b>. Si vous ne connaissez pas, ne vous inquiétez pas, considérez-les comme des raccourcis de style pour l'instant.
</note>

---

## 🧪 TP : Création d'une Landing Page Simple

**Objectif :** Mettre en pratique l'installation, le nettoyage et la structure de base pour créer une page de présentation personnelle.

**Consignes :**

1.  Assurez-vous que votre projet est "propre" (cf. section précédente).
2.  Dans `app/page.tsx`, structurez votre page pour afficher :
    *   Un titre H1 avec votre nom ou pseudo.
    *   Un sous-titre décrivant votre rôle (ex: "Futur Développeur Fullstack").
    *   Une brève description de vous.
    *   Une liste (ul/li) de 3 technologies que vous aimez (ex: React, JS, HTML).
3.  Modifiez le fichier `app/layout.tsx` pour ajouter un "Footer" (pied de page) qui apparaîtra sur toutes les pages. Ce footer doit contenir le texte "© 2024 - Mon Portfolio".

**Conseil :** Rappelez-vous que `layout.tsx` contient le `<body>`. Le footer doit être placé à l'intérieur du `<body>`, juste après `{children}`.

#### Correction du TP
{collapsible="true"}
> **1. Le contenu de la page (`app/page.tsx`)**
>
> ```tsx
> export default function Home() {
>   return (
>     <main className="flex flex-col items-center justify-center min-h-screen p-8">
>       {/* Titre Principal */}
>       <h1 className="text-4xl font-extrabold mb-4 text-indigo-600">
>         Jean Dupont
>       </h1>
>       
>       {/* Sous-titre */}
>       <h2 className="text-2xl font-semibold text-gray-700 mb-6">
>         Apprenti Concepteur Développeur d'Application
>       </h2>
>       
>       {/* Description */}
>       <p className="max-w-md text-center text-gray-600 mb-8">
>         Passionné par le web moderne, je me forme actuellement sur la stack
>         React et Next.js pour créer des applications performantes.
>       </p>
>       
>       {/* Liste des technos */}
>       <div className="bg-gray-100 p-6 rounded-lg shadow-md">
>         <h3 className="font-bold mb-3">Mes technos préférées :</h3>
>         <ul className="list-disc list-inside">
>           <li>JavaScript (ES6+)</li>
>           <li>React.js</li>
>           <li>Next.js</li>
>         </ul>
>       </div>
>     </main>
>   );
> }
> ```
>
> **2. Le Layout global (`app/layout.tsx`)**
>
> ```tsx
> import type { Metadata } from "next";
> import { Inter } from "next/font/google";
> import "./globals.css";
>
> const inter = Inter({ subsets: ["latin"] });
>
> export const metadata: Metadata = {
>   title: "Portfolio Jean",
>   description: "Mon portfolio dev",
> };
>
> export default function RootLayout({
>   children,
> }: Readonly<{
>   children: React.ReactNode;
> }>) {
>   return (
>     <html lang="fr">
>       <body className={inter.className}>
>         
>         {/* C'est ici que le contenu de page.tsx est injecté */}
>         {children}
>
>         {/* Footer ajouté globalement */}
>         <footer className="w-full py-4 text-center border-t mt-10">
>           <p className="text-sm text-gray-500">
>             © 2024 - Mon Portfolio Next.js
>           </p>
>         </footer>
>         
>       </body>
>     </html>
>   );
> }
> ```

---

## 📝 Auto-évaluation

Testez vos connaissances avant de passer au module suivant.

**Question 1 :** Quelle est la commande pour lancer le serveur de développement ?
1. `npm start`
2. `npm run build`
3. `npm run dev`
4. `node server.js`

**Question 2 :** Dans le dossier `app/`, à quoi sert le fichier `layout.tsx` ?
1. À définir la page d'accueil uniquement.
2. À définir l'interface commune (header, footer) partagée par les pages enfants.
3. À configurer la base de données.
4. À gérer les erreurs 404.

**Question 3 :** Quelle est la différence majeure entre le rendu CSR (React classique) et SSR (Next.js) ?
*(Réponse ouverte)*

**Question 4 :** Si je veux que mon CSS s'applique à toute l'application, dans quel fichier dois-je l'importer ?
1. `app/page.tsx`
2. `app/layout.tsx`
3. `next.config.js`
4. `package.json`

**Question 5 :** Où se trouvent les fichiers statiques comme les images (logo, favicon) ?
1. Dans le dossier `assets/`
2. Dans le dossier `static/`
3. Dans le dossier `public/`
4. Dans le dossier `app/images/`

#### Correction Auto-évaluation
{collapsible="true"}
> **Réponses :**
>
> 1.  **Réponse 3 : `npm run dev`**. (`npm start` sert généralement à lancer la version de production après le build).
> 2.  **Réponse 2 : À définir l'interface commune**. Il enveloppe les `children`.
> 3.  **Réponse ouverte :** En CSR (Client-Side Rendering), le navigateur reçoit une page vide et le JavaScript construit le contenu ensuite. En SSR (Server-Side Rendering), le serveur construit le HTML complet et l'envoie au navigateur, ce qui est plus rapide à l'affichage initial et meilleur pour le SEO.
> 4.  **Réponse 2 : `app/layout.tsx`** (C'est là qu'on importe `globals.css` par défaut).
> 5.  **Réponse 3 : `public/`**.

---

## 🎓 Conclusion

Félicitations ! Vous avez fait vos premiers pas avec Next.js.
Vous avez appris que Next.js n'est pas "juste une autre librairie", mais un cadre de travail complet qui prépare le terrain (SSR) pour que vos applications soient performantes et visibles sur le web.

Vous avez maintenant un environnement de développement propre, prêt à accueillir des fonctionnalités complexes.

### Pour aller plus loin
Pour le moment, nous n'avons qu'une seule page. Dans le prochain module, nous allons découvrir comment créer plusieurs pages et naviguer entre elles grâce au puissant système de **Routing** de Next.js.

### 💡 Suggestion de projet (Niveau Débutant)
**"Carte de visite numérique"** :
Utilisez ce que vous venez d'apprendre pour faire une page unique très soignée (CSS) qui contient tous vos liens réseaux sociaux (LinkedIn, GitHub, Twitter), une belle photo de profil (dans `public/`) et un bouton "Télécharger mon CV" (lien vers un PDF dans `public/`).