# My Canteen

My Canteen est un portail web pour la cantine universitaire de l'UdM. Il permet aux étudiants de consulter les menus, les prix, la disponibilité et leurs commandes.

## Structure du projet

```text
Mon_cantine-/
├── index.html          # Page d'accueil
├── Accueill.html       # Redirection vers la page d'accueil
├── pages/              # Pages secondaires
├── assets/
│   ├── css/            # Feuilles de style
│   └── images/         # Images du site
├── README.md
└── .gitignore
```

## Pages

- `index.html` : accueil
- `pages/Menu.html` : menu du jour
- `pages/apropos.html` : présentation
- `pages/checkout.html` : panier et réservation
- `pages/myOrder.html` : suivi de commande
- `pages/registre.html` : inscription

## Utilisation

Ouvrez `index.html` dans un navigateur, ou utilisez une extension de serveur local pour visualiser le site.

## Organisation Git

- `main` : version stable
- `chore/repository-organization` : organisation des dossiers et des chemins
- Les nouvelles fonctionnalités doivent être développées dans une branche `feature/...`.
