# Agent IA sous contrôle | Gouvernance et traçabilité

**Portfolio GRC de Fatou Binetou Faye.** Ce projet simule les contrôles qui s’appliquent **avant** qu’un agent de support IT agisse et montre les preuves que chaque décision laisse dans le journal.

**[Ouvrir la simulation dans le navigateur](https://fatoubinetou12.github.io/agent-ia-sous-controle/)** · Sans compte ni installation.

| Demande de l’agent | Décision | Motif |
| --- | --- | --- |
| Lire le ticket IT-104 | Autorisé · AC-01 | Le ticket est dans la file Support IT. |
| Proposer l’envoi d’une réponse à l’extérieur | Validation humaine requise · HV-01 | L’agent ne peut pas décider seul d’un envoi externe. |
| Ouvrir une ressource RH | Bloqué · AC-02 | L’accès RH sort du périmètre de l’agent. |

![Aperçu illustré du journal : une lecture autorisée, une demande bloquée et un envoi soumis à validation.](apercu.svg)

**La preuve attendue.** Pour la demande RH, le journal conserve l’identifiant, l’horodatage UTC, l’acteur, la règle AC-02 et le motif. Pour un envoi externe, l’événement de décision humaine reprend l’identifiant de la demande d’origine. Un observateur ne peut pas trancher. Les actions inconnues sont refusées par défaut.

## Tester le scénario

Télécharger les fichiers et ouvrir `index.html` dans un navigateur. Aucun compte, serveur ou paquet n’est nécessaire. Cliquer sur **Jouer les trois actions**, passer en rôle **Observateur** pour constater l’absence de droit de validation, puis revenir au rôle **Superviseur IT** pour approuver ou refuser la demande. Le journal est filtrable et exportable en CSV.

`node --test test.cjs` exécute six tests couvrant les règles, les refus, l’approbation et la traçabilité de l’export.

## Périmètre et limites

Simulation entièrement locale, avec des données et des rôles fictifs. Aucun modèle n’est connecté, aucune ressource réelle n’est lue et aucun message n’est envoyé, même après une approbation. Le rôle est modifiable dans l’interface et le journal est en mémoire : ce ne sont pas une authentification ni une piste d’audit inaltérable. En production, la décision devrait être appliquée côté serveur avant toute exécution, avec des identités vérifiées et un journal protégé.
