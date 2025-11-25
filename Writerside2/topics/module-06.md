# Module 6 : Style et Assets

## Objectifs pédagogiques

*   Choisir et utiliser une stratégie de style (Tailwind CSS vs CSS Modules).
*   Optimiser les performances des images avec le composant `<Image />`.
*   Éliminer le *Layout Shift* (décalage visuel).
*   Intégrer des polices Google de manière performante et conforme au RGPD (`next/font`).

## Introduction

Nous avons construit une application fonctionnelle, dynamique et interactive. Mais soyons honnêtes : si elle est moche ou si elle met 10 secondes à charger une image géante, personne ne l'utilisera.

<note>

<b>Analogie : La Décoration Intérieure</b>
<br/>
Les modules précédents étaient le gros œuvre (murs, électricité, plomberie).
Ce module, c'est la peinture, les meubles design et l'éclairage.
Mais attention : en développement web, la décoration pèse lourd ! Une image non optimisée est comme un canapé en plomb : impossible à déplacer. Next.js nous fournit des outils pour avoir une déco magnifique ET légère.

</note>

---

## 1. Styling : Tailwind CSS vs CSS Modules

Next.js est agnostique, mais il supporte nativement deux approches majeures.

### A. CSS Modules (L'approche classique isolée)
Si vous aimez le CSS traditionnel mais détestez les conflits de noms (ex: deux classes `.btn` qui s'écrasent), les CSS Modules sont pour vous.

*   Fichier : `Button.module.css`
*   Import : `import styles from './Button.module.css'`
*   Utilisation : `className={styles.btn}`

Next.js va générer un nom de classe unique (ex: `Button_btn__1a2b3`), rendant le style impossible à écraser accidentellement ailleurs.

### B. Tailwind CSS (L'approche utilitaire - Recommandée)
C'est le standard actuel dans l'écosystème Next.js. Au lieu d'écrire du CSS, vous composez le design directement dans le HTML.

*   Avantages : Pas de fichiers séparés, design system cohérent, purge automatique du CSS inutilisé.
*   Inconvénients : Le HTML peut devenir verbeux ("soup of classes").

### Comparatif Visuel

```plantuml
@startuml
skinparam monochrome true
package "CSS Modules" {
  [Composant] -> [Style Unique (.btn_xh5)]
  note right: Isolation parfaite\nFichiers séparés
}

package "Tailwind CSS" {
  [Composant] -> [Style Global (.px-4 .py-2)]
  note right: Développement rapide\nPas de contexte switch
}
@enduml
```

### 💻 Exercice 1 : Conversion

**Énoncé :**
Voici un bouton écrit avec un style inline (mauvaise pratique) et CSS classique. Convertissez-le en **Tailwind CSS**.

```tsx
// Avant
<button style={{ 
  backgroundColor: 'blue', 
  color: 'white', 
  padding: '10px 20px', 
  borderRadius: '5px' 
}}>
  Cliquez-moi
</button>
```

#### Correction exercice 1
{collapsible="true"}
> **Solution Tailwind :**
> ```tsx
> <button className="bg-blue-600 text-white px-5 py-2 rounded hover:bg-blue-700 transition">
>   Cliquez-moi
> </button>
> ```
> *Note : J'ai ajouté un `hover` et une `transition` pour le plaisir, car c'est très facile avec Tailwind.*

---

## 2. Optimisation des Images (`<Image />`)

### Le Problème
1.  **Poids :** Une photo 4K de 5Mo ralentit le site sur mobile.
2.  **CLS (Cumulative Layout Shift) :** L'image charge, pousse le texte vers le bas, et l'utilisateur clique sur le mauvais bouton par erreur. Google déteste ça.

### La Solution : `next/image`
Le composant `<Image />` remplace la balise `<img>`.
*   **Redimensionnement automatique :** Il génère des versions petites pour les mobiles.
*   **Conversion format :** Il sert du WebP ou AVIF (plus léger que JPG/PNG).
*   **Lazy Loading :** L'image ne charge que quand on scrolle dessus.
*   **Placeholders :** Il réserve la place (width/height) pour éviter le CLS.

### Utilisation

**Cas 1 : Image Locale (dans le projet)**
Next.js connaît déjà la taille, c'est facile.

```tsx
import Image from 'next/image';
import myPhoto from '@/public/profil.jpg'; // Import statique

export default function Profil() {
  return (
    <Image
      src={myPhoto}
      alt="Photo de profil"
      placeholder="blur" // Effet flou pendant le chargement
    />
  );
}
```

**Cas 2 : Image Distante (URL)**
Vous **devez** spécifier la largeur et la hauteur pour éviter le CLS.

```tsx
<Image
  src="https://example.com/photo.jpg"
  alt="Description"
  width={500}
  height={300}
  className="object-cover" // Pour gérer le ratio si besoin
/>
```

<warning>
<b>Configuration Requise :</b>
Pour des raisons de sécurité, Next.js refuse par défaut d'optimiser des images venant de domaines inconnus. Vous devez les autoriser dans <code>next.config.js</code>.
</warning>

```javascript
// next.config.js (version Next.js 14+)
const nextConfig = {
  images: {
    remotePatterns: [
      {
        protocol: 'https',
        hostname: 'images.unsplash.com',
      },
    ],
  },
};
module.exports = nextConfig;
```

---

## 3. Polices d'écriture (`next/font`)

### Le Problème {id="le-probl-me_1"}
Utiliser Google Fonts via une balise `<link>` oblige le navigateur à faire une requête vers les serveurs de Google. Cela ralentit le chargement et pose des problèmes de confidentialité (RGPD).

### La Solution : `next/font/google`
Next.js télécharge la police **au moment du build** et l'héberge avec vos autres fichiers statiques.
*   Zéro requête externe.
*   Zéro "Layout Shift" (grâce à `size-adjust`).

### Mise en place

Généralement, on configure la police dans `app/layout.tsx`.

```tsx
// app/layout.tsx
import { Roboto, Inter } from 'next/font/google';
import "./globals.css";

// Configuration de la police
const roboto = Roboto({ 
  weight: ['400', '700'],
  subsets: ['latin'],
  variable: '--font-roboto' // Optionnel: pour l'utiliser via Tailwind
});

export default function RootLayout({ children }) {
  return (
    <html lang="fr">
      <body className={roboto.className}>
        {children}
      </body>
    </html>
  );
}
```

---

## TP : La Galerie d'Art

**Objectif :** Créer une page esthétique utilisant une police personnalisée et des images optimisées provenant d'une source externe (Unsplash).

**Consignes :**

1.  **Configuration :**
    *   Autorisez le domaine `images.unsplash.com` dans votre `next.config.js` (ou `next.config.mjs`). Redémarrez le serveur.
2.  **Police :**
    *   Importez la police **"Playfair Display"** (très élégante pour de l'art) via `next/font/google`.
    *   Appliquez-la uniquement aux titres `h1` et `h2`. Le reste du texte reste en police par défaut.
3.  **Composant Carte :**
    *   Créez un composant qui prend une URL d'image, un titre et un auteur.
    *   Utilisez `<Image />` avec `width={400}` et `height={300}`.
    *   Ajoutez un effet de zoom léger sur l'image au survol (hover) avec Tailwind.
4.  **La Page :**
    *   Affichez une grille de 3 œuvres d'art.

#### Correction du TP
{collapsible="true"}
> **1. Configuration (`next.config.mjs`)**
> ```javascript
> /** @type {import('next').NextConfig} */
> const nextConfig = {
>   images: {
>     remotePatterns: [
>       { protocol: 'https', hostname: 'images.unsplash.com' },
>     ],
>   },
> };
> export default nextConfig;
> ```
> *N'oubliez pas de redémarrer `npm run dev` !*
>
> **2. La Page (`app/gallery/page.tsx`)**
> ```tsx
> import Image from "next/image";
> import { Playfair_Display } from "next/font/google";
>
> // Chargement de la police
> const playfair = Playfair_Display({ subsets: ["latin"] });
>
> // Données fictives (normalement récupérées en DB)
> const artworks = [
>   { 
>     id: 1, 
>     title: "Nuit Étoilée", 
>     artist: "Van Gogh", 
>     url: "https://images.unsplash.com/photo-1541963463532-d68292c34b19" 
>   },
>   { 
>     id: 2, 
>     title: "Abstrait Bleu", 
>     artist: "Inconnu", 
>     url: "https://images.unsplash.com/photo-1549490349-8643362247b5" 
>   },
>   { 
>     id: 3, 
>     title: "Sculpture Moderne", 
>     artist: "Rodin", 
>     url: "https://images.unsplash.com/photo-1554188248-986adbb73be0" 
>   },
> ];
>
> export default function GalleryPage() {
>   return (
>     <main className="p-10 bg-gray-50 min-h-screen">
>       <h1 className={`${playfair.className} text-4xl text-center mb-10 text-gray-800`}>
>         Galerie d'Art Next.js
>       </h1>
>
>       <div className="grid grid-cols-1 md:grid-cols-3 gap-6">
>         {artworks.map((art) => (
>           <div key={art.id} className="bg-white rounded-xl shadow-lg overflow-hidden group">
>             
>             {/* Conteneur image pour gérer l'overflow du zoom */}
>             <div className="overflow-hidden">
>               <Image
>                 src={art.url}
>                 alt={art.title}
>                 width={400}
>                 height={300}
>                 className="w-full h-64 object-cover transition-transform duration-500 group-hover:scale-110"
>               />
>             </div>
>             
>             <div className="p-4">
>               <h2 className={`${playfair.className} text-xl font-bold`}>
>                 {art.title}
>               </h2>
>               <p className="text-gray-500 text-sm">Par {art.artist}</p>
>             </div>
>           </div>
>         ))}
>       </div>
>     </main>
>   );
> }
> ```

---

## Auto-évaluation

**Question 1 :** Quelle est la principale mesure de performance améliorée par l'utilisation de `width` et `height` sur une image ?
1. Le TBT (Total Blocking Time).
2. Le CLS (Cumulative Layout Shift).
3. Le TTFB (Time To First Byte).

**Question 2 :** Si j'utilise une image provenant de "mon-site.com/logo.png" (externe), que dois-je faire ?
1. Rien, ça marche tout seul.
2. Utiliser la balise `<img>` standard.
3. Ajouter le domaine dans `next.config.js`.

**Question 3 :** Avec `next/font/google`, où sont téléchargées les polices lors de la visite d'un utilisateur ?
1. Depuis les serveurs de Google Fonts (fonts.googleapis.com).
2. Elles ne sont pas téléchargées, elles sont système.
3. Depuis votre propre serveur (elles sont auto-hébergées).

**Question 4 :** Quelle classe Tailwind permet de rendre un élément invisible sur mobile mais visible sur ordinateur ?
1. `mobile:hidden`
2. `display: none`
3. `hidden md:block`
4. `invisible-mobile`

**Question 5 :** Pourquoi préférer `<Image />` à `<img>` ?
*(Citez au moins 2 avantages)*

#### Correction Auto-évaluation
{collapsible="true"}
> **Réponses :**
>
> 1.  **Réponse 2 : Le CLS**. En réservant l'espace, la page ne saute pas quand l'image arrive.
> 2.  **Réponse 3 : Ajouter le domaine dans `next.config.js`**.
> 3.  **Réponse 3 : Depuis votre propre serveur**. Next.js les télécharge au build pour la confidentialité et la perf.
> 4.  **Réponse 3 : `hidden md:block`** (Caché par défaut, affiché en block à partir du breakpoint 'medium').
> 5.  **Réponse ouverte :** Optimisation automatique du format (WebP), Lazy loading automatique, Redimensionnement pour mobile, Prévention du CLS.

---

## Conclusion

Vous savez maintenant rendre votre application belle et performante.
L'optimisation des assets est souvent négligée par les débutants, mais c'est ce qui différencie un site "amateur" d'un site "professionnel" agréable à utiliser.

### Pour aller plus loin
Dans le module suivant, nous allons voir comment créer nos propres points d'entrée API via les **Route Handlers**, utile si vous devez recevoir des webhooks (ex: Stripe) ou construire une API REST pour une application mobile.

### Suggestion de projet (Niveau Débutant)
**"Clone d'Instagram (Vue Grille)"** :
*   Récupérez une liste de photos depuis une API publique.
*   Affichez-les dans une grille responsive (1 colonne sur mobile, 3 sur PC).
*   Utilisez `<Image />` pour optimiser le chargement.
*   Ajoutez une police manuscrite pour le logo en haut de page.