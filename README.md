# Portfolio · Hana Talbi

Portfolio web one-page réalisé pour l'entretien d'admission au **Mastère Spécialisé® "Science des données pour la Connaissance Client"** de l'ENSAI (promotion 2026).

## À propos

Site statique en HTML / CSS / JS pur, sans framework, optimisé pour la présentation en visioconférence (partage d'écran) et le déploiement sur GitHub Pages.

## Fonctionnalités

- Design dark mode premium (palette bleu nuit / or / teal)
- Navigation sticky avec scroll smooth
- Animations subtiles au scroll (fade-in, slide-in)
- Cards projets cliquables (modal détaillé)
- Barres de compétences animées
- Effet parallax léger sur le hero
- Indicateur de scroll en haut de page
- **Mode présentation** (bouton en haut à droite ou `Ctrl+P`) · masque le menu et agrandit les polices pour la visio
- Responsive (optimisé desktop)

## Structure

- `index.html` · Tout le portfolio (HTML + CSS + JS inline)
- `README.md` · Ce fichier
- `CNAME` · Domaine personnalisé GitHub Pages (vide)

## Déploiement sur GitHub Pages

1. Créer un repo public sur GitHub (par exemple `portfolio-ensai`)
2. Pousser ces fichiers à la racine
3. Aller dans **Settings → Pages**
4. Source : `Deploy from a branch` → `main` → `/ (root)`
5. Le site sera disponible sur `https://<username>.github.io/<repo>/`

## Personnalisation

- **Photo** : remplacer le SVG dans `.hero-photo-inner` par `<img src="photo.jpg" alt="Hana Talbi">`
- **Email / LinkedIn** : éditer la section `<footer>` pour mettre les vrais liens
- **Couleurs** : ajuster les variables CSS dans `:root`

## Raccourcis clavier

- `Ctrl + P` (ou `Cmd + P`) : basculer le mode présentation
- `Échap` : fermer un modal projet

---

*Portfolio réalisé pour l'entretien d'admission · MS Science des données pour la Connaissance Client, ENSAI 2026.*
