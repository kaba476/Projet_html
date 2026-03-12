================================================================================
  PROJET SITE WEB — Groupe X
================================================================================

NOM DU PROJET
-------------
Site web statique (Groupe X)
Site vitrine avec page d'accueil, présentation, blog et formulaire de contact.


TECHNOLOGIES UTILISÉES
----------------------
- HTML 5 : structure des pages, sémantique (header, main, section, footer, nav)
- CSS 3 : mise en forme, design system, Flexbox, grille, mise en page responsive
- Police : Roboto (Google Fonts)


STRUCTURE DU PROJET
-------------------

groupe_x/
│
├── index.html          Page d'accueil
├── about.html          Page À propos
├── blog.html           Page Blog
├── contact.html        Page Contact
├── README.txt          Ce fichier
│
├── css/
│   └── style.css       Feuille de style unique (design system, composants)
│
└── images/             Dossier des images (logo, hero, about, articles)
        logo.png
        hero.png
        about.png
        blog-1.jpg, blog-2.jpg, blog-3.jpg


DESCRIPTION DES PAGES
---------------------

--- index.html (Accueil) ---
Page d'entrée du site. Contient :
- Un bandeau hero avec un grand titre, un paragraphe d'introduction, un bouton
  "Nous contacter" et une image (hero.png).
- Une section Features avec trois cartes (Qualité, Rapidité, Support) : icône,
  titre et court texte pour chaque carte.
- Header et footer communs à tout le site.


--- about.html (À propos) ---
Page de présentation. Contient :
- Une section avec un grand titre "À propos de nous", un paragraphe de
  description et une image (about.png). Le texte est à gauche et l'image à
  droite, mise en page en Flexbox.
- Header et footer communs.


--- blog.html (Blog) ---
Page listant des articles. Contient :
- Une section avec une grille de trois articles (cards). Chaque article affiche
  une image, un titre, un résumé et un bouton "Read more". Mise en page en
  grille CSS (grid) responsive.
- Header et footer communs.


--- contact.html (Contact) ---
Page de contact. Contient :
- Un formulaire avec les champs : Nom, Email, Message, et un bouton "Envoyer".
  Formulaire centré avec un style simple (padding, border-radius).
- Header et footer communs.


ÉLÉMENTS COMMUNS À TOUTES LES PAGES
------------------------------------
- Header : logo (lien vers l'accueil), menu de navigation (Home, About, Blog,
  Contact).
- Footer : nom du site, copyright, liens réseaux sociaux (Facebook, Twitter,
  LinkedIn).


================================================================================
