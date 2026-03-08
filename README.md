# 📰 Familéo — La gazette de votre famille

Application web permettant à plusieurs membres d'une même famille de partager des publications, et de générer automatiquement une gazette familiale en PDF.

## ✨ Fonctionnalités

- 🔐 Authentification complète (inscription, connexion, déconnexion)
- 🏠 Gestion des familles (création, invitation par code/lien)
- ✍️ Publications avec texte et photos (jusqu'à 5)
- ❤️ Réactions emoji sur les publications
- 📰 Génération de gazette PDF élégante
- 👤 Gestion du profil utilisateur
- 📱 Responsive mobile-first
- 🔒 Sécurité RLS Supabase

---

## 🚀 Installation rapide

### 1. Cloner et installer

```bash
git clone <votre-repo>
cd famileo
npm install
```

### 2. Créer le projet Supabase

1. Allez sur [supabase.com](https://supabase.com) et créez un nouveau projet
2. Dans **SQL Editor**, exécutez le contenu de `supabase/schema.sql`
3. Dans **Storage**, créez ces buckets :
   - `avatars` — Public
   - `families` — Public
   - `posts` — Public
   - `gazettes` — Private

### 3. Configurer les variables d'environnement

```bash
cp .env.example .env.local
```

Remplissez `.env.local` avec vos clés Supabase (Dashboard → Settings → API).

### 4. Lancer le serveur de développement

```bash
npm run dev
```

Ouvrez [http://localhost:3000](http://localhost:3000) 🎉

---

## 🗂️ Structure du projet

```
famileo/
├── app/
│   ├── (auth)/               # Pages sans nav (login, register)
│   │   ├── connexion/
│   │   └── inscription/
│   ├── (app)/                # Pages authentifiées
│   │   ├── dashboard/        # Tableau de bord
│   │   ├── famille/[id]/     # Page famille + fil
│   │   │   ├── publier/      # Créer/modifier une publication
│   │   │   └── gazette/      # Générer la gazette
│   │   └── profil/           # Profil utilisateur
│   ├── api/
│   │   ├── gazette/generate/ # API génération PDF
│   │   └── famille/rejoindre/# API rejoindre famille
│   ├── rejoindre/[code]/     # Page invitation publique
│   ├── layout.tsx            # Root layout
│   └── page.tsx              # Landing page
├── components/
│   ├── famille/              # CreateFamilyButton, InviteSection, MembersSection
│   ├── layout/               # AppNav
│   ├── publications/         # PostCard, ImageGallery
│   └── ui/                   # ConfirmDialog
├── lib/
│   ├── supabase/
│   │   ├── client.ts         # Client browser
│   │   └── server.ts         # Client serveur
│   └── utils/                # Fonctions utilitaires
├── types/                    # Types TypeScript
├── supabase/
│   └── schema.sql            # Schéma base de données complet
├── middleware.ts              # Protection des routes
├── next.config.ts
├── tailwind.config.ts
└── .env.example
```

---

## 🗃️ Base de données

### Tables

| Table | Description |
|-------|-------------|
| `profiles` | Profils utilisateurs (étend auth.users) |
| `families` | Familles avec code d'invitation unique |
| `family_members` | Relation famille/membre avec rôle |
| `invitations` | Invitations par email (optionnel) |
| `posts` | Publications avec titre et contenu |
| `post_images` | Images attachées aux publications |
| `reactions` | Réactions emoji par utilisateur |
| `gazettes` | Historique des gazettes générées |

### Sécurité RLS

- Chaque utilisateur ne voit que les données de ses familles
- Seul l'auteur ou l'admin peut modifier/supprimer une publication
- L'admin peut gérer les membres et modérer

---

## 📄 Génération PDF

La route `/api/gazette/generate` génère un HTML de gazette élégant.

### Pour un vrai PDF (recommandé en production)

**Option A — Puppeteer sur Vercel (recommandé)**
```bash
npm install @sparticuz/chromium puppeteer-core
```

```typescript
// Dans app/api/gazette/generate/route.ts
import chromium from '@sparticuz/chromium'
import puppeteer from 'puppeteer-core'

const browser = await puppeteer.launch({
  args: chromium.args,
  executablePath: await chromium.executablePath(),
  headless: chromium.headless,
})
const page = await browser.newPage()
await page.setContent(html, { waitUntil: 'networkidle0' })
const pdf = await page.pdf({ format: 'A4', printBackground: true })
await browser.close()
return new NextResponse(pdf, {
  headers: {
    'Content-Type': 'application/pdf',
    'Content-Disposition': 'attachment; filename="gazette.pdf"',
  },
})
```

**Option B — Browserless.io (API externe, 0 config)**
```bash
# Abonnement gratuit sur browserless.io
# BROWSERLESS_TOKEN=xxx dans .env.local
```

```typescript
const response = await fetch(`https://chrome.browserless.io/pdf?token=${process.env.BROWSERLESS_TOKEN}`, {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ html, options: { format: 'A4', printBackground: true } }),
})
```

**Option C — @react-pdf/renderer (100% JS)**
```bash
npm install @react-pdf/renderer
```

---

## 🚀 Déploiement sur Vercel

```bash
# Installer Vercel CLI
npm i -g vercel

# Déployer
vercel

# Configurer les variables d'environnement dans le dashboard Vercel :
# - NEXT_PUBLIC_SUPABASE_URL
# - NEXT_PUBLIC_SUPABASE_ANON_KEY
# - SUPABASE_SERVICE_ROLE_KEY
# - NEXT_PUBLIC_APP_URL (votre domaine Vercel)
```

### Variables Supabase à configurer

Dans Supabase → Authentication → URL Configuration :
- Site URL : `https://votre-app.vercel.app`
- Redirect URLs : `https://votre-app.vercel.app/**`

---

## 🔜 Prochaines étapes MVP → Premium

### Fonctionnalités prioritaires

1. **Génération PDF réelle** — Intégrer Puppeteer/Browserless
2. **Envoi par email** — Intégrer Resend ou SendGrid pour envoyer la gazette en PDF
3. **Notifications** — Email/push quand quelqu'un publie
4. **Commentaires** — Système de commentaires sur les publications

### Fonctionnalités Premium

- 💳 **Abonnement mensuel** — Stripe pour l'accès aux fonctionnalités avancées
- 🖨️ **Impression physique** — Intégration avec un imprimeur (Print API)
- 🎨 **Templates gazette** — Plusieurs mises en page au choix
- 📅 **Gazette automatique** — Génération et envoi programmés chaque mois
- 📊 **Analytics** — Statistiques de lecture et d'engagement
- 🌍 **Multi-langue** — Support EN, DE, ES
- 🤖 **IA résumé** — Résumé automatique des publications avec Claude/GPT
- 📱 **App native** — React Native ou Expo pour iOS/Android
- 👥 **Groupes** — Sous-groupes au sein d'une famille
- 🔔 **Rappels** — Rappels pour publier régulièrement
- ☁️ **Backup** — Export complet des données et photos

### Optimisations techniques futures

- **Cache** — React Query ou SWR pour le client, ISR pour certaines pages
- **Optimistic UI** — Mises à jour immédiates avant confirmation serveur
- **Images CDN** — Cloudflare Images ou imgix pour optimisation automatique
- **Search** — Algolia ou Supabase Full Text Search pour rechercher dans les publications
- **Rate limiting** — Protection contre les abus avec Upstash Redis
- **Monitoring** — Sentry pour les erreurs, Vercel Analytics pour les perfs
- **Tests** — Vitest pour les utils, Playwright pour les E2E
- **Storybook** — Documentation des composants

---

## 🤝 Contribution

Ce projet est une MVP fonctionnelle. Pour contribuer :

1. Forkez le repo
2. Créez une branche (`git checkout -b feature/ma-feature`)
3. Committez (`git commit -m 'feat: ma feature'`)
4. Pushez (`git push origin feature/ma-feature`)
5. Ouvrez une Pull Request

---

## 📝 Licence

MIT — Libre d'utilisation pour vos projets personnels et commerciaux.

---

Fait avec ❤️ pour garder les familles proches.
