# Module 8 : SEO et Métadonnées

## Objectifs pédagogiques

* Comprendre l'importance des métadonnées pour le référencement (SEO).
* Définir des métadonnées statiques (`layout.tsx`).
* Générer des métadonnées dynamiques pour les pages de contenu (`generateMetadata`).
* Configurer l'apparence des liens sur les réseaux sociaux (Open Graph).
* Générer automatiquement un `sitemap.xml` et un `robots.txt`.

## Introduction

Vous avez construit une application magnifique. Elle est rapide, elle est belle, elle fonctionne.
Mais il y a un problème : **personne ne peut la trouver.**

Si Google ne comprend pas de quoi parle votre site, vous serez invisible. Si votre lien ressemble à une ligne de texte
ennuyeuse sur Facebook ou LinkedIn, personne ne cliquera dessus.

Next.js possède l'un des meilleurs systèmes de gestion du SEO (Search Engine Optimization) du marché.

<note>
<b>Analogie : La Bibliothèque</b>
<br/>
Imaginez que votre site est un livre dans une bibliothèque immense (Internet).
<br/>
Les <b>Métadonnées</b>, c'est la fiche cartonnée dans le catalogue de la bibliothèque. Elle indique le titre, l'auteur et le résumé. Sans cette fiche, le bibliothécaire (Google) ne peut pas classer votre livre, et les lecteurs ne peuvent pas savoir s'il les intéresse avant de l'ouvrir.
</note>

---

## 1. Metadata API (Statique)

Dans l'App Router, on ne manipule plus manuellement la balise `<head>` HTML. On exporte un objet constant nommé
`metadata`.

### Dans `layout.tsx` (Global)

C'est ici qu'on définit les valeurs par défaut pour tout le site.

```typescript
// app/layout.tsx
import type {Metadata} from 'next';

export const metadata: Metadata = {
    title: {
        template: '%s | Mon Super Site', // %s sera remplacé par le titre de la page enfant
        default: 'Mon Super Site - Accueil', // Titre par défaut si la page n'en a pas
    },
    description: 'La meilleure application Next.js du monde.',
    keywords: ['Next.js', 'React', 'Formation'],
};

export default function RootLayout({children}) {
    // ...
}
```

### Dans `page.tsx` (Spécifique)

Si vous définissez un titre dans une page, il remplacera ou complétera celui du layout.

```typescript
// app/about/page.tsx
import type {Metadata} from 'next';

export const metadata: Metadata = {
    title: 'À propos',
    // Résultat final dans l'onglet : "À propos | Mon Super Site"
    description: "Découvrez notre équipe.",
};

export default function Page() {
    return <h1>À
    propos < /h1>;
}
```

---

## 2. Métadonnées Dynamiques

### Le Problème

Pour une page de produit (`/products/123`), vous ne pouvez pas écrire le titre en dur. Il dépend du produit chargé
depuis la base de données.

### La Solution : `generateMetadata`

Au lieu d'exporter une variable `const`, vous exportez une fonction `async`.

```typescript
// app/products/[id]/page.tsx
import type {Metadata} from 'next';

type Props = {
    params: { id: string }
}

// Fonction spéciale appelée par Next.js avant le rendu
export async function generateMetadata({params}: Props): Promise<Metadata> {
    // 1. Récupérer les données (Next.js déduplique cette requête automatiquement)
    const product = await fetch(`https://api.example.com/products/${params.id}`)
        .then((res) => res.json());

    // 2. Retourner l'objet metadata
    return {
        title: product.name,
        description: `Achetez ${product.name} au meilleur prix.`,
    };
}

// Votre composant de page habituel
export default function Page({params}: Props) {
    // ...
}
```

---

## 3. Open Graph (Réseaux Sociaux)

L'Open Graph (OG), c'est le standard qui permet à Facebook, Twitter (X), LinkedIn et Discord d'afficher une belle "
carte" avec une image quand on partage votre lien.

```typescript
export const metadata: Metadata = {
    title: 'Mon Article',
    openGraph: {
        title: 'Mon Article',
        description: 'Lisez ceci absolument !',
        url: 'https://monsite.com/article',
        siteName: 'Mon Super Site',
        images: [
            {
                url: 'https://monsite.com/og-image.jpg',
                width: 800,
                height: 600,
            },
        ],
        locale: 'fr_FR',
        type: 'website',
    },
};
```

<tip>
<b>Astuce Pro :</b> Next.js permet de générer des images Open Graph dynamiquement !
Créez un fichier <code>opengraph-image.tsx</code> dans le dossier de votre route. Vous pouvez utiliser du code (CSS/JSX) pour dessiner l'image qui sera générée automatiquement.
</tip>

---

## 4. Sitemap et Robots

Ce sont des fichiers techniques essentiels pour les robots d'indexation (crawlers).

### `app/robots.ts`

Définit qui a le droit de visiter quoi.

```typescript
import {MetadataRoute} from 'next';

export default function robots(): MetadataRoute.Robots {
    return {
        rules: {
            userAgent: '*',
            allow: '/',
            disallow: '/admin/', // Interdire l'accès à l'admin aux robots
        },
        sitemap: 'https://monsite.com/sitemap.xml',
    };
}
```

### `app/sitemap.ts`

Liste toutes les URLs de votre site pour aider Google à ne rien rater.

```typescript
import {MetadataRoute} from 'next';

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
    // 1. URLs statiques
    const routes = ['', '/about', '/contact'].map((route) => ({
        url: `https://monsite.com${route}`,
        lastModified: new Date(),
    }));

    // 2. URLs dynamiques (ex: depuis une API)
    const products = await fetch('https://api.example.com/products')
        .then(res => res.json());

    const productRoutes = products.map((product: any) => ({
        url: `https://monsite.com/products/${product.id}`,
        lastModified: new Date(),
    }));

    return [...routes, ...productRoutes];
}
```

---

## TP : Optimisation SEO d'un Blog

**Objectif :** Rendre un blog "Google Friendly" et prêt à être partagé sur Twitter.

**Consignes :**

1. **Layout Racine :** Configurez un modèle de titre : `"%s - Mon Blog Tech"`.
2. **Page Statique :** Ajoutez un titre "Contact" sur la page `/contact`. Vérifiez que l'onglet affiche "Contact - Mon
   Blog Tech".
3. **Page Dynamique :** Sur la page `/blog/[slug]`, utilisez `generateMetadata` pour :
    * Afficher le slug (ou un titre simulé) dans l'onglet.
    * Ajouter une description.
4. **Sitemap :** Créez un fichier `app/sitemap.ts` qui liste la page d'accueil et la page contact.

#### Correction du TP

{collapsible="true"}
> **1. `app/layout.tsx`**
> ```typescript
> import type { Metadata } from "next";
> 
> export const metadata: Metadata = {
>   title: {
>     template: '%s - Mon Blog Tech',
>     default: 'Mon Blog Tech',
>   },
>   description: 'Tutoriels et actualités web.',
> };
> // ... reste du layout
> ```
>
> **2. `app/contact/page.tsx`**
> ```typescript
> import type { Metadata } from "next";
>
> export const metadata: Metadata = {
>   title: 'Contact',
>   description: 'Nous envoyer un message.',
> };
>
> export default function Contact() {
>   return <h1>Contactez-nous</h1>;
> }
> ```
>
> **3. `app/blog/[slug]/page.tsx`**
> ```typescript
> type Props = { params: { slug: string } };
>
> export async function generateMetadata({ params }: Props) {
>   // Simulation de récupération de données
>   const title = params.slug.replace(/-/g, ' ').toUpperCase();
>   
>   return {
>     title: title,
>     description: `Lisez notre article complet sur ${title}`,
>     openGraph: {
>         title: title,
>         description: "Un super article à lire.",
>     }
>   };
> }
>
> export default function BlogPost({ params }: Props) {
>   return <h1>Article : {params.slug}</h1>;
> }
> ```
>
> **4. `app/sitemap.ts`**
> ```typescript
> import { MetadataRoute } from 'next';
>
> export default function sitemap(): MetadataRoute.Sitemap {
>   const baseUrl = 'https://mon-blog-demo.com';
>   
>   return [
>     {
>       url: baseUrl,
>       lastModified: new Date(),
>     },
>     {
>       url: `${baseUrl}/contact`,
>       lastModified: new Date(),
>     },
>   ];
> }
> ```

---

## Auto-évaluation

**Question 1 :** Quelle propriété permet de définir un modèle de titre (ex: "Page | Site") dans le layout ?

1. `title.format`
2. `title.template`
3. `title.pattern`
4. `title.layout`

**Question 2 :** Dans quel cas utiliser `generateMetadata` ?

1. Pour toutes les pages, c'est obligatoire.
2. Pour les pages statiques comme "À propos".
3. Pour les pages dynamiques dont le contenu dépend d'une base de données ou d'un paramètre URL.

**Question 3 :** Si je définis une métadonnée `description` dans `layout.tsx` et une autre dans `page.tsx`, laquelle est
affichée ?

1. Celle du layout (priorité au parent).
2. Celle de la page (priorité à l'enfant).
3. Les deux concaténées.

**Question 4 :** À quoi sert l'Open Graph (`openGraph` dans l'objet metadata) ?

1. À afficher un graphique des visites du site.
2. À contrôler l'apparence du lien lorsqu'il est partagé sur les réseaux sociaux.
3. À ouvrir des pop-ups graphiques.

**Question 5 :** Où doit-on placer le fichier `sitemap.ts` ?

1. Dans le dossier `public/`.
2. Dans le dossier `app/api/`.
3. Directement dans le dossier `app/`.

#### Correction Auto-évaluation

{collapsible="true"}
> **Réponses :**
>
> 1. **Réponse 2 : `title.template`**.
> 2. **Réponse 3 : Pour les pages dynamiques**.
> 3. **Réponse 2 : Celle de la page**. Les métadonnées les plus "profondes" écrasent celles des parents (sauf pour les
     listes/tableaux qui peuvent parfois fusionner).
> 4. **Réponse 2 : À contrôler l'apparence sur les réseaux sociaux**.
> 5. **Réponse 3 : Directement dans le dossier `app/`**. Next.js le détecte et génère le XML à l'URL `/sitemap.xml`.

---

## Conclusion

Le SEO n'est plus une magie noire complexe. Avec Next.js, c'est une partie intégrante du code.
En configurant correctement vos métadonnées, vous assurez à votre application la visibilité qu'elle mérite.

### Pour aller plus loin

Votre application est complète : Frontend, Backend, Base de données simulée, Design, SEO.
Il ne reste plus qu'une étape : **La mettre en ligne**.
C'est le sujet du dernier module : le **Déploiement**.

### Suggestion de projet (Niveau Intermédiaire)

**"Portfolio avec OG Image Dynamique"** :

* Reprenez votre portfolio.
* Ajoutez un fichier `app/opengraph-image.tsx`.
* Faites en sorte que l'image générée contienne votre nom et le titre de la page en gros texte sur un fond coloré.
* Partagez le lien sur un outil de prévisualisation (ex: opengraph.xyz) pour voir le résultat.