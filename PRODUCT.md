# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

PWA en un seul fichier (`index.html`, HTML + CSS + JS vanilla, sans dépendance), publiée sur GitHub Pages (`https://boykah.github.io/Trade-Validator/`). Sur Android, elle tourne dans un APK WebView (`android-app/`) qui charge cette même URL, avec un bridge pour les notifications TOI. Le langage visuel est celui du web, pas celui d'Android natif.

## Users

Un seul utilisateur : Pierre, trader discrétionnaire sur les futures NQ. Il suit la méthode ICT de la formation **Trade Legacy** (fiche *Time & Price* : HTF IOF → DOL → POI → TOI → CSD, SMT facultatif). Il a tendance au FOMO et entre souvent au marché, sans temps pour cliquer au moment de l'entrée.

L'appli n'est pas prévue pour d'autres utilisateurs.

## Product Purpose

Outil **anti-FOMO** pour rester dans la stratégie de la formation.

- **Le validateur sert avant le trade.** Un écran express : contexte HTF (POI, DOL), cases « Avant d'entrer », question d'état. Il donne un verdict WAIT / NO GO / CONFORME.
- **Le journal sert après le trade.** Il retrouve le verdict à la minute d'entrée, compte les trades évités et les sessions sans trade, et affiche un dashboard de performance.

Le succès se mesure à : « 100 % de trades conformes — pas le payout ». La retenue (trade évité, pas de setup, « Non » honnête à la question d'état) compte plus que le résultat en R.

## Positioning

Ce n'est pas un journal de trading générique. C'est un garde-fou personnel, calé sur une méthode précise et sur les règles que Pierre s'est fixées :

- le verdict découle des critères de la formation ;
- les garde-fous ajoutés par Pierre (pause après une perte, limite de 2 SL par jour, question d'identité) sont toujours présentés comme les siens, pas comme des règles du formateur ;
- la gamification récompense la retenue, jamais le résultat.

## Operating Context

- **Au travail**, Pierre trade sur l'ordinateur, avec l'appli ouverte dans un onglet. Il peut aussi la consulter sur son téléphone. Dans les deux cas, l'usage doit rester **discret**.
- **À la maison**, le téléphone est posé à côté des charts, ou l'appli est dans un onglet de l'ordi.
- L'appli doit donc être aussi bonne sur mobile (Android d'abord) que sur ordi.
- Tout ce qui touche aux bougies est en **heure de New York** : TOI, sessions, jour de trading pour la limite de SL. L'heure de Paris est affichée à côté pour la vie courante.
- Le calendrier du NQ (horaires et jours fériés) est écrit en dur jusqu'au 02/01/2028 et doit être prolongé à la main chaque année.
- Le journal se synchronise entre appareils via un dépôt GitHub privé (`journal.json`). Le jeton reste sur l'appareil.

## Capabilities and Constraints

- **Volontairement absents** : la gestion de l'exécution (entrée, stop, target, taille de position). Ne pas les ajouter.
- **Interface en français.** Vocabulaire de la formation : POI, DOL, TOI, CSD, SMT, IFVG, MSS, PDH/PDL, etc.
- **Règles de la formation** : elles viennent des transcriptions et de la fiche (skill `transcriptions-trade-legacy`). Ne jamais inventer de règle ICT. Toujours distinguer une règle de la formation d'une suggestion ou d'un garde-fou ajouté.
- **Choix de Pierre** :
  - pas de délai forcé avant CONFORME ;
  - hors TOI et « NQ fermé » sont des avertissements, jamais un blocage ;
  - pas de niveaux dans la gamification ;
  - pas d'import des trades de l'ancien Excel.
- **Réglages synchronisés** : les cases « Avant d'entrer » se règlent dans l'appli. POI et DOL sont des champs texte libres (plus de tuiles d'aide depuis le 02/12/2026, pour un validateur plus léger). Les cases de la formation se renomment mais ne se suppriment pas.
- **Données** : localStorage (`ptv_v8`) avec migrations, et sauvegarde JSON importable.
- **Export** : fichier `.xlsx` écrit à la main, et copie TSV pour Google Sheets.
- **Mises à jour** : elles n'arrivent sur les appareils qu'après un push sur `main`. Une version par push.

## Brand Commitments

- Nom : **Trade Validator** (titre de page « Pre-Trade Validator »).
- Ton : direct, en français, centré sur le processus. Exemples à garder :
  - « Processus conforme — résultat non prédit »
  - « Pas de setup — je ne trade pas »
  - « Ajoutés par toi, pas des règles de la formation »
- Verdicts en majuscules (WAIT / NO GO / CONFORME). Le reste du texte est en casse normale.
- Le bloc « Contexte HTF » est teinté en bleu, à la demande de Pierre.

## Evidence on Hand

- Le journal réel de Pierre, synchronisé dans le dépôt privé `BoyKaH/Trade-Validator-data`.
- Les sources de la méthode, dans le skill `transcriptions-trade-legacy` : fiche *process_time_price_eleves*, exemples Time & Price, lives des 12, 13 et 19/11/2026.
- Les critiques de design archivées dans `.impeccable/critique/`.
- **Aucune donnée d'un autre utilisateur, aucun témoignage, aucune statistique externe** : ne pas en inventer.

## Product Principles

1. **Le processus avant le résultat.** Rien ne récompense le R. La conformité et la retenue sont ce qui compte.
2. **Zéro friction au moment de la tentation.** La décision (cases + verdict) et le bouton « Trade évité » doivent être atteignables tout de suite, sur mobile comme sur ordi.
3. **L'honnêteté ne doit jamais être punie.** Un « Non », un trade évité ou une session sans trade sont des réussites.
4. **Distinguer la formation et les règles de Pierre.** Chaque garde-fou dit d'où il vient.
5. **Discret et lisible d'un coup d'œil.** L'appli est utilisée aussi au travail, à côté des charts : pas de distraction.

## Accessibility & Inclusion

Aucun besoin particulier signalé. Garder les bonnes pratiques :

- textes ≥ 11,5 px ;
- contraste AA, placeholders compris ;
- cibles tactiles ≥ 40 px ;
- focus visible ;
- le sens d'un verdict ne repose jamais sur la couleur seule.
