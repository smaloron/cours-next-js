# Module 9 : Déploiement et Production

## Objectifs pédagogiques

*   Différencier l'environnement de développement (`dev`) de la production (`prod`).
*   Gérer les variables d'environnement en toute sécurité.
*   Comprendre le processus de "Build" et d'optimisation.
*   Déployer une application sur **Vercel** (Hébergement géré).
*   Conteneuriser une application avec **Docker** (Auto-hébergement).

## Introduction

Félicitations ! Vous avez codé une application complète. Mais pour l'instant, elle ne vit que sur votre machine ("localhost"). Si vous éteignez votre ordinateur, le site disparaît.

Le déploiement, c'est l'étape où votre code quitte le nid pour aller vivre sa vie sur un serveur accessible par le monde entier.

<note>
<b>Analogie : Le manuscrit et l'imprimerie</b>
<br/>
Travailler avec <code>npm run dev</code>, c'est comme écrire un manuscrit au brouillon. Vous raturez, vous gommez, vous réécrivez des pages. C'est flexible, mais c'est lent à lire.
<br/>
Lancer <code>npm run build</code>, c'est envoyer le manuscrit à l'imprimerie. On fige le texte, on met en page, on optimise l'encre et le papier. Le résultat final (le livre imprimé) ne peut plus être modifié, mais il est optimisé pour une lecture ultra-rapide par des milliers de personnes.
</note>

---

## 1. Le Build et l'Optimisation

Avant de mettre en ligne, Next.js doit compiler votre code.

### La Commande `build`

Dans votre terminal, lancez :

```bash
npm run build
```

Next.js va effectuer plusieurs tâches :
1.  **Vérification de Types :** Si vous utilisez TypeScript, il vérifie qu'il n'y a pas d'erreurs.
2.  **Minification :** Il supprime les espaces, les commentaires et raccourcit les noms de variables pour réduire la taille des fichiers.
3.  **Génération Statique :** Il transforme les Server Components statiques en fichiers HTML purs.

### Analyse de la sortie

À la fin du build, vous verrez un résumé ressemblant à ceci :

```text
Route (app)                              Size     First Load JS
┌ ○ /                                    5.2 kB   85 kB
├ ○ /_not-found                          0 B      0 B
├ λ /api/hello                           0 B      0 B
└ ● /blog/[slug]                         1.5 kB   81.2 kB
+ First Load JS shared by all            79.8 kB
  ├ chunks/main-app.js                   30.1 kB
  └ chunks/framework.js                  45.2 kB

○  (Static)  prerendered as static content
●  (SSG)     prerendered as static HTML (uses getStaticProps)
λ  (Dynamic) server-rendered on demand using Node.js
```

*   **○ (Static) :** Page ultra-rapide, générée une fois pour toutes.
*   **λ (Dynamic) :** Page générée à chaque requête (car elle utilise des cookies, des headers ou `no-store`).

---

## 2. Variables d'Environnement

Vos clés API secrètes (Stripe, Base de données, AWS) ne doivent **jamais** être écrites en dur dans le code, et surtout pas commises sur GitHub.

### Fichiers `.env`

Next.js supporte nativement le chargement des variables.

1.  Créez un fichier `.env.local` à la racine (il est ignoré par git par défaut).
2.  Ajoutez vos clés :

```properties
# .env.local
DB_PASSWORD="super-secret-password"
NEXT_PUBLIC_ANALYTICS_ID="123456"
```

### Utilisation

*   **Côté Serveur :** `process.env.DB_PASSWORD`. (Invisible pour le navigateur).
*   **Côté Client :** `process.env.NEXT_PUBLIC_ANALYTICS_ID`.
    <warning>
    Seules les variables commençant par <code>NEXT_PUBLIC_</code> sont envoyées au navigateur. Les autres sont undefined côté client pour la sécurité.
    </warning>

---

## 3. Option A : Déploiement sur Vercel (Recommandé)

Vercel est l'entreprise qui a créé Next.js. Leur plateforme est optimisée pour ce framework. C'est le chemin le plus simple.

<procedure title="Déployer sur Vercel" id="deploy-vercel">
    <step>
        <p>Poussez votre code sur un repo <b>GitHub</b>, GitLab ou Bitbucket.</p>
    </step>
    <step>
        <p>Créez un compte sur <a href="https://vercel.com">Vercel.com</a>.</p>
    </step>
    <step>
        <p>Cliquez sur "Add New Project" et sélectionnez "Import Git Repository".</p>
    </step>
    <step>
        <p>Choisissez votre repo dans la liste.</p>
    </step>
    <step>
        <p>Dans la section "Environment Variables", copiez-collez le contenu de votre <code>.env.local</code>.</p>
    </step>
    <step>
        <p>Cliquez sur <b>Deploy</b>.</p>
    </step>
</procedure>

Vercel va automatiquement détecter chaque "push" sur votre branche `main` et redéployer le site.

```plantuml
@startuml
actor Développeur
participant "GitHub" as Git
participant "Vercel" as Cloud

Développeur -> Git: git push origin main
Git -> Cloud: Webhook "Nouveau Code"
activate Cloud
Cloud -> Cloud: Clone le repo
Cloud -> Cloud: npm install
Cloud -> Cloud: npm run build
Cloud -> Cloud: Déploie sur les serveurs Edge
deactivate Cloud
@enduml
```

---

## 4. Option B : Docker (Auto-hébergement)

Si vous voulez héberger votre site sur un VPS (OVH, AWS EC2, DigitalOcean) ou dans un cluster Kubernetes, vous devez créer une image Docker.

### Préparation : Standalone Mode

Next.js possède un mode spécial pour réduire drastiquement la taille de l'image Docker.

```javascript
// next.config.mjs
/** @type {import('next').NextConfig} */
const nextConfig = {
  output: "standalone", // <--- Activez ceci
};
export default nextConfig;
```

### Le Dockerfile

Voici un `Dockerfile` optimisé pour la production. Créez ce fichier à la racine du projet.

```docker
# Étape 1 : Base
FROM node:18-alpine AS base

# Étape 2 : Dépendances
FROM base AS deps
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci

# Étape 3 : Builder
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
# Désactive la télémétrie Next.js
ENV NEXT_TELEMETRY_DISABLED 1
RUN npm run build

# Étape 4 : Runner (Image finale légère)
FROM base AS runner
WORKDIR /app
ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

# Création d'un utilisateur système pour la sécurité
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

# Copie des fichiers générés par le mode 'standalone'
COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000
ENV PORT 3000

CMD ["node", "server.js"]
```

### Commandes Docker

```bash
# Construire l'image
docker build -t mon-app-next .

# Lancer le conteneur
docker run -p 3000:3000 mon-app-next
```

---

## TP : Préparation au lancement

**Objectif :** Simuler un processus de mise en production complet en local.

**Consignes :**

1.  **Variables d'environnement :**
    *   Créez une variable `NEXT_PUBLIC_APP_VERSION="1.0.0"` dans `.env.local`.
    *   Affichez cette version dans le pied de page (`layout.tsx`).
2.  **Build Local :**
    *   Lancez `npm run build`.
    *   S'il y a des erreurs (TypeScript ou ESLint), corrigez-les ! Le build doit réussir.
3.  **Test de la version de production :**
    *   Une fois le build terminé, lancez `npm start`.
    *   Naviguez sur `http://localhost:3000`. C'est exactement cette version qui sera en ligne. Vérifiez que tout fonctionne (la navigation, les images).
4.  *(Optionnel - Si Docker est installé)* : Créez le Dockerfile ci-dessus, buildez l'image et lancez-la.

#### Correction du TP
{collapsible="true"}
> **1. Footer avec variable d'environnement (`app/layout.tsx`)**
> ```tsx
> // ...
> <footer className="p-4 text-center text-gray-500">
>   <p>&copy; 2024 Mon App</p>
>   <p className="text-xs">Version : {process.env.NEXT_PUBLIC_APP_VERSION}</p>
> </footer>
> // ...
> ```
>
> **2. Commandes Terminal**
> ```bash
> # Création du fichier env
> echo 'NEXT_PUBLIC_APP_VERSION="1.0.0"' > .env.local
>
> # Build
> npm run build
>
> # Si succès :
> npm start
> ```
>
> **Observation :** Vous remarquerez que la navigation avec `npm start` est beaucoup plus rapide qu'avec `npm run dev`, car les pages sont pré-calculées.

---

## Auto-évaluation

**Question 1 :** Quelle commande doit-on lancer sur le serveur de production pour démarrer l'application Next.js optimisée ?
1. `npm run dev`
2. `npm start`
3. `node index.js`
4. `npm build`

**Question 2 :** J'ai une clé API secrète `API_SECRET_KEY="123"`. Puis-je l'utiliser dans un composant avec `'use client'` ?
1. Oui, sans problème.
2. Non, car elle sera visible dans le code source du navigateur.
3. Oui, mais seulement si je la renomme `NEXT_PUBLIC_API_SECRET_KEY`.

**Question 3 :** Que signifie le symbole `○ (Static)` dans le rapport de build ?
1. La page est vide.
2. La page a été générée en HTML statique lors du build.
3. La page est générée dynamiquement à chaque requête serveur.

**Question 4 :** Pourquoi utiliser `output: "standalone"` pour Docker ?
1. Pour que l'application fonctionne sans connexion internet.
2. Pour réduire la taille de l'image Docker en ne copiant que les fichiers nécessaires.
3. Pour désactiver React.

**Question 5 :** Si je modifie mon code, que dois-je faire pour voir les changements en production ?
1. Rien, c'est automatique.
2. Juste rafraîchir la page.
3. Refaire un build (`npm run build`) et redémarrer le serveur (`npm start`), ou pousser sur git si j'utilise Vercel.

#### Correction Auto-évaluation
{collapsible="true"}
> **Réponses :**
>
> 1.  **Réponse 2 : `npm start`** (après avoir fait un `npm run build`).
> 2.  **Réponse 2 : Non**. Les secrets ne doivent jamais aller côté client. Si vous en avez besoin, créez une Route Handler (API) intermédiaire ou une Server Action.
> 3.  **Réponse 2 : La page a été générée en HTML statique**.
> 4.  **Réponse 2 : Pour réduire la taille de l'image Docker**.
> 5.  **Réponse 3 : Refaire un build et redémarrer**.

---

