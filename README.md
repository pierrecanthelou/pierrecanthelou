# Pierre Canthelou

Engineering Manager au pass Culture, développeur depuis 1998, longtemps côté web (PHP, HTML5 et Full CSS) et mobile (React Native, Flutter).

Ici, mes projets personnels. J'y teste une question précise : **comment confier du code à des usines d'agents sans les croire sur parole ?** Ma réponse tient en trois outils : des critères d'acceptation écrits avant le code, des tests qui prouvent qu'ils savent échouer, et une relecture par un autre agent que celui qui a codé.

## Projets

### [garde-fous](https://github.com/pierrecanthelou/garde-fous) · Claude Code, Node.js, GitHub Actions
Des contrôles qui savent dire non à un agent de code. L'agent ne peut pas committer tant que le code n'a pas été vérifié dans son état exact, qu'un secret traîne ou qu'une zone sensible n'a pas été relue. Les erreurs de type ne peuvent que baisser, et un agent relecteur cherche ce que les scripts ne voient pas. Chaque refus a son test, sous Linux et Windows. Extrait d'un projet personnel privé où j'ai d'abord retiré l'humain de la boucle, avant de l'y remettre.

### [veganbrain](https://github.com/pierrecanthelou/veganbrain) · Kotlin Multiplatform, Compose, SwiftUI, Cloudflare
Le projet en cours, et qui me sert de support d'écriture à quelques articles. Un carnet partagé pour noter les produits vegan testés à deux. Interfaces natives sur iOS et Android, logique commune en Kotlin, synchronisation hors-ligne écrite pour le projet. En cours de développement.

### [genliv](https://github.com/pierrecanthelou/genliv) · TypeScript, React, Cloudflare Workers, API Claude
Un éditeur de livres dont vous êtes le héros, dont l'aventure est ensuite jouée par une IA. L'IA raconte, mais c'est le code qui lance les dés et tient les règles. Plus de 3 000 tests, et un score de mutation d'au moins 90 exigé sur les règles du jeu. Projet en attente de reprise et de révision des règles "papier" du jeu de rôle associé.

## Au pass Culture

L'application est open source, et j'y contribue avec mon compte professionnel, [@pcanthelou-pass](https://github.com/pcanthelou-pass) :

- [12 décisions d'architecture](https://github.com/pass-culture/pass-culture-app-native/pull/8748) (DR010 à DR021) : découpage par fonctionnalité, séparation des états, reprise du code ancien
- [Plus de 300 pull requests relues](https://github.com/pass-culture/pass-culture-app-native/pulls?q=is%3Apr+reviewed-by%3Apcanthelou-pass+-author%3Apcanthelou-pass) sur l'application React Native

Mon rôle y est d'abord de faire avancer une équipe : je relis plus que je ne code.

## Avant l'IA

- **Kifépaf** (2018) : l'application d'un œuf en chocolat connecté, conçu par B'ananas Studio et [médaille d'or au concours Lépine](https://www.francebleu.fr/infos/insolite/des-designers-du-chalonnais-decrochent-une-medaille-d-or-au-concours-lepine-1525883887). Trois mini-jeux chargent une baguette magique, puis on secoue le téléphone et l'œuf s'ouvre, en Bluetooth. Cordova, PixiJS.
- **Les 8 recettes magiques de la forêt des contes** (2017) : un [livre numérique animé à choix](https://www.lasourisquiraconte.com/blog/interview-croisee-les-8-recettes-magiques-de-la-foret-des-contes/) pour La Souris Qui Raconte, 78 scènes sur un moteur JavaScript écrit pour l'occasion. genliv reprend la même envie, avec une IA pour conteur.

## Écrits et contact

- [Medium](https://pierrecanthelou.medium.com/), dont « L'air de l'IA : coder sans la croire sur parole »
- [LinkedIn](https://www.linkedin.com/in/pierrecanthelou/)
- pierre.canthelou@ik.me
