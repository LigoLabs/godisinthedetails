# God is in the Details

Site vitrine interactif pour le projet **« God is in the Details »**.

🔗 **Voir le site en ligne :** [https://ligolabs.github.io/godisinthedetails/](https://ligolabs.github.io/godisinthedetails/)

## À propos

Expérience monopage construite autour de contenus vidéo et de GIF animés. Le
visiteur peut lancer le film d'intro, parcourir les œuvres de façon aléatoire,
afficher plus d'informations sur chaque pièce et découvrir l'artiste.

- **Designer / Client :** Hugo Daunois
- **Développeur :** Steven Dieu

## Technologies

Site développé en **HTML**, **CSS** et **JavaScript** (jQuery 3.2.1).

## Structure du projet

```
.
├── index.html          # Page principale
├── css/                # Feuilles de style et polices
├── js/                 # Scripts (common.js, jQuery)
├── img/                # Images, icônes et GIF aléatoires
├── json/               # Données de contenu
└── media/              # Vidéos et audio
```

## Lancer le projet

C'est un site statique, aucune étape de build n'est nécessaire.

Il suffit d'ouvrir `index.html` dans votre navigateur préféré, ou de servir le
dossier avec un serveur local (recommandé pour que les médias se chargent
correctement) :

```bash
# Python 3
python3 -m http.server 8000
```

Puis ouvrez [http://localhost:8000](http://localhost:8000).

Enjoy !

## Déploiement

Le site est déployé automatiquement sur **GitHub Pages** via GitHub Actions.
Chaque push sur la branche `master` déclenche le workflow
[`Deploy to GitHub Pages`](.github/workflows/deploy.yml), qui publie le site sur :

[https://ligolabs.github.io/godisinthedetails/](https://ligolabs.github.io/godisinthedetails/)

> **Remarque :** GitHub Pages doit être configuré pour utiliser **GitHub Actions**
> comme source (Settings → Pages → Build and deployment → Source : *GitHub Actions*).

---

Steven Dieu
