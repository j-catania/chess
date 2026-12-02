# Instructions pour les agents

## Contexte du projet

- Le projet est une page statique : l’interface et la logique JavaScript sont
  dans `index.html`.
- Il n’y a ni outil de compilation, ni dépendances locales, ni suite de tests.
  PeerJS, Tailwind CSS et Font Awesome sont chargés depuis des CDN.
- L’interface et les messages destinés aux joueurs sont en français.

## Modifications

- Préserver l’architecture simple : ne pas ajouter de framework, de serveur ou
  d’étape de compilation sans besoin explicite.
- Conserver les changements ciblés et respecter les conventions déjà présentes
  dans `index.html` : JavaScript natif, noms explicites et classes Tailwind.
- Maintenir l’interface responsive et vérifier les états de connexion, d’attente
  et de partie lorsque le comportement associé est modifié.
- Toute donnée de chat ou autre contenu fourni par un joueur doit rester traité
  comme du texte, et non être injecté comme HTML exécutable.
- La logique d’échecs est volontairement simplifiée. Ne pas présenter les
  règles manquantes comme prises en charge ; documenter tout changement de
  comportement dans `README.md`.
- Garder `CNAME` cohérent avec le domaine personnalisé du déploiement.

## Vérification

- Il n’existe pas de commande de build ou de tests automatisés à lancer.
- Pour les changements d’interface ou de jeu, lancer la page avec un serveur
  HTTP local et vérifier manuellement le parcours concerné.
- Vérifier les modifications avec `git diff --check`.
