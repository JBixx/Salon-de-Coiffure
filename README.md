# Salon Éclat

Site vitrine d’un salon de coiffure à Pointe-Noire (Congo).  
Projet réalisé dans le cadre de l’Akieni Academy (HTML / CSS / Git).

Le site présente le salon, ses prestations et un formulaire pour prendre rendez-vous.

## Pages

1. **Accueil** (`index.html`) — présentation du salon, aperçu des services et appel à réserver  
2. **Services** (`services.html`) — 4 prestations avec tarifs indicatifs  
3. **Contact** (`contact.html`) — infos pratiques + formulaire de contact  

## Comment ça marche

Rien de compliqué : c’est un site statique, sans serveur ni base de données.

1. Le visiteur arrive sur l’accueil et découvre le salon.
2. Il peut consulter les services (coupe, tresses, coloration, soins).
3. Pour réserver, il va sur Contact et remplit le formulaire (validation HTML5 côté navigateur).
4. La navigation fonctionne sur les 3 pages, y compris sur mobile (menu en CSS).

## Lancer le projet

Ouvre `index.html` dans ton navigateur, ou lance un petit serveur local :

```bash
python -m http.server 8080
```

Puis va sur `http://localhost:8080`.

## Déploiement (GitHub Pages)

1. Pousse le projet sur GitHub.
2. Dans le dépôt : **Settings → Pages**.
3. Source : branche `main` (ou `master`), dossier `/ (root)`.
4. Le site sera en ligne sur `https://<ton-pseudo>.github.io/<nom-du-repo>/`.

## Auteur

HIRWA Jean Baptiste  
© 2026 Salon Éclat. Tous droits réservés.
