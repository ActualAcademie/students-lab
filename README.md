# Plateforme d’apprentissage du développement web

Plateforme pédagogique destinée à accompagner des étudiants majeurs dans une formation au développement web. Elle réunit les contenus de formation, les projets, leurs tâches, les évaluations, le suivi de progression et les outils administratifs d’un organisme de formation.

> **Le projet est actuellement en phase de cadrage fonctionnel.**
> Ce dépôt contient le cahier des charges, pas encore une application déployable.

| Public | Périmètre |
| --- | --- |
| Étudiants majeurs et équipe pédagogique | Formation hybride, suivi pédagogique et gestion administrative |

Le dépôt GitHub de référence est [ActualAcademie/students-lab](https://github.com/ActualAcademie/students-lab.git).

## Sommaire

[Vision et périmètre](#vision-et-périmètre)

[Structure pédagogique](#structure-pédagogique)

[Rôles et permissions](#rôles-et-permissions)

[Fonctionnalités pédagogiques](#fonctionnalités-pédagogiques)

[Progression et notation](#progression-et-notation)

[Cohortes, campus et calendriers](#cohortes-campus-et-calendriers)

[Présences et émargement](#présences-et-émargement)

[Gestion administrative](#gestion-administrative)

[Peer review et entretiens blancs](#peer-review-et-entretiens-blancs)

[Checker GitHub et terminal Linux](#checker-github-et-terminal-linux)

[Qualité, sécurité et accessibilité](#qualité-sécurité-et-accessibilité)

[Expérience utilisateur](#expérience-utilisateur)

[Phasage](#phasage)

[Capacité visée et décisions
  techniques](#capacité-visée-et-décisions-techniques)
  
[Documentation](#documentation)

## Vision et périmètre

- La plateforme vise à rendre l’apprentissage pratique, progressif et suivi.
- Les étudiants consultent les notions et ressources utiles, réalisent des projets et
  obtiennent des retours automatisés ou humains.
- Les revues entre étudiants complètent l’accompagnement des mentors.

- Le produit est prévu pour une seule organisation de formation et un public majeur.
- Les cursus doivent pouvoir servir à plusieurs cohortes, chacune avec ses propres dates et son
  calendrier.
- Les catégories de formation prévues sont la formation continue, l’apprentissage en CFA et les
  parcours préparant à une certification.

---

## Structure pédagogique

> **Cursus → Projets → Tâches**

- Un cursus contient un ou plusieurs projets.
- Le mentor définit l’ordre des projets dans le cursus et l’ordre des tâches et QCM dans chaque
  projet.
- Une tâche peut présenter un contenu, proposer un exercice ou demander une soumission vérifiée
  par le checker.
- Un mentor peut ajouter un QCM directement à un projet, sans créer une tâche séparée.
- Le QCM compte comme une tâche notée dans le score et la progression du projet, et reçoit son
  propre coefficient dans le cursus.
- Les ressources, images, liens documentaires, prérequis et consignes peuvent être associés au
  projet ou à ses tâches.

---

## Rôles et permissions

### Étudiant

- Consulter son cursus, ses projets, ses tâches, les échéances et les prérequis.
- Réaliser les tâches de contenu, les QCM et les exercices.
- Associer ou soumettre le dépôt GitHub attendu et consulter les résultats du checker.
- Voir son avancement, ses scores, ses présences et son propre historique.
- Déposer les documents administratifs qui lui sont demandés et suivre leur statut.
- Il ne peut consulter que ses propres pièces.
- Participer aux revues peer-to-peer lorsqu’elles sont prévues par le cursus.
- Gérer les paramètres de profil qui lui sont autorisés et ses préférences de notification.
- Une langue d’affichage supplémentaire pourra être ajoutée après le lancement français.
- Valoriser ses projets dans un portfolio, sous réserve des règles de publication et de
  confidentialité.

### Mentor

- Créer et gérer les cursus, projets, tâches, QCM, contenus, critères, échéances et évaluations
  dans le périmètre pédagogique qui lui est confié.
- Choisir le mode de correction de chaque tâche : Auto-validation, Correcteur ou Manual Review.
- Écrire les critères et répartir les points d’une grille Manual Review.
- Tester en mode étudiant isolé les cursus qu’il a lui-même créés, puis réinitialiser les
  validations, la progression, les scores, les tentatives de quiz et les résultats du checker,
  sur tout le cursus ou sur un projet ou une tâche sélectionnée.
- Ne pas tester ni réinitialiser les données de test d’un cursus créé par un autre mentor, sauf
  accès à la session de test indépendante d’une version soumise pour validation.
- Suivre les étudiants de ses cohortes, corriger des évaluations, planifier les séances et
  rédiger des feedbacks internes.
- Forcer manuellement un automatisme en cas de bug ou de blocage, avec motif et journalisation.

- Un mentor ne peut pas approuver le contenu qu’il a lui-même créé.
- Dans le circuit normal, un autre mentor teste la version en mode étudiant et peut la valider.
- Le Super Admin peut aussi réaliser le test et l’approbation.
- Il est le seul à pouvoir décider qu’une cohorte déjà en cours adopte une nouvelle version du
  cursus.
- Cette décision est historisée.

### Admin, administratif

- Gérer les comptes étudiants, les campus, les cohortes, les inscriptions, les présences et les
  dossiers administratifs.
- Vérifier et valider les documents des étudiants, produire les exports administratifs
  autorisés et traiter les retards de présence.
- Corriger une présence après clôture avec un motif obligatoire.
- Consulter uniquement le relevé de notes final validé, en lecture seule, après la clôture des
  échéances du cursus.
- Ne pas accéder à l’espace pédagogique des mentors, aux tentatives de quiz, aux soumissions
  détaillées ou aux feedbacks pédagogiques.
- Ne pas modifier les pénalités de retard des activités pédagogiques.

### Super Admin, responsable pédagogique

- Le Super Admin dispose de tous les droits administratifs et pédagogiques.
- Il gère les comptes des mentors, définit les règles globales, tranche les situations
  pédagogiques et peut intervenir dans tout espace.

- Il est le seul à décider qu’une cohorte en cours adopte une nouvelle version d’un cursus.
- Il peut approuver le contenu après test indépendant ou forcer sa publication sans test
  préalable.
- Toute publication forcée est historisée.

- Les signalements sensibles de violence, de harcèlement ou de discrimination sont accessibles
  au Super Admin et aux référents nommément désignés.

---

## Fonctionnalités pédagogiques

### Création et publication des contenus

- Création autonome de cursus par les mentors, avec projets et tâches réutilisables.
- Édition de contenus avec texte, images, liens de documentation, pièces jointes, objectifs,
  prérequis et durée indicative.
- Création de tâches de contenu, d’exercices et de QCM directement dans un projet.
- Défis facultatifs et réutilisation de fiches de concepts, ressources et aide contextuelle
  dans plusieurs projets.
- Contenus organisés dans un catalogue réutilisable avec étiquettes, niveaux, compétences,
  durées indicatives, ressources et modalités d’évaluation.
- Exemples d’activités interactives : mini-projets, interfaces, animations, jeux simples et
  outils web.
- Lorsque l’environnement le permet, l’étudiant peut visualiser l’exécution du code et revoir
  certaines étapes.
- États de publication : brouillon, en validation, approuvé, publié.
- L’auteur peut prévisualiser et tester ses propres contenus, mais ne peut pas les approuver.
- Un autre mentor teste la version soumise en mode étudiant et peut l’approuver ou la renvoyer
  avec un motif.
- Le Super Admin peut aussi la tester et l’approuver.
- Seul un contenu approuvé est publiable, sauf publication forcée sans test par le Super Admin.
- Cette action est journalisée.
- Une modification d’un cursus publié crée une nouvelle version.
- Les cohortes déjà engagées ne changent pas automatiquement de version.

### Modes de correction par tâche

- **Auto-validation** : évaluation automatique selon les critères configurés, notamment par le
  checker pour les tâches de code. **Correcteur** : évaluation et retour saisis par un mentor ou
  un correcteur habilité. **Manual Review** : grille d’évaluation définie par le mentor, avec
  critères et points associés.
- Si une tâche combine une évaluation automatique et une évaluation humaine, leurs pondérations
  sont configurables et totalisent 100 %.
- Les tâches notées et les QCM directement ajoutés au projet reçoivent un coefficient dans le
  cursus.
- Les coefficients sont normalisés à 100 % à la publication.

### QCM et quiz

- QCM uniquement au lancement, avec mélange de l’ordre des questions et des choix de réponse.

- Le mentor peut programmer chaque vendredi un quiz obligatoire sur les concepts de la semaine,
  à une heure précise par cohorte.
- Le quiz s’ouvre automatiquement pour les étudiants connectés et doit être complété pour
  poursuivre le cursus.
- S’il n’est pas connecté, le quiz l’attend à sa prochaine connexion et reste soumis à
  l’échéance configurée.
- Les questions peuvent accepter plusieurs bonnes réponses et accorder des points partiels.
- Calcul des points partiels :

```text
score maximal
× (bonnes options sélectionnées / bonnes options attendues)
× (bonnes options sélectionnées / options sélectionnées)
```

- Le score est nul si aucune option n’est sélectionnée.
- Les options erronées réduisent le score.
- La formule plafonne le résultat selon la précision des réponses.
- Un QCM est effectué une seule fois par défaut.
- Le mentor peut accorder des tentatives supplémentaires, une autorisation par tentative.
- La dernière tentative détermine le score retenu.
- La durée maximale est configurée pour chaque quiz.
- À l’échéance, les réponses enregistrées sont soumises automatiquement et les réponses
  manquantes valent zéro.
- Le score et la correction sont présentés après la tentative.
- La sortie du pointeur hors de la zone du quiz ou le passage de la page en arrière-plan peut
  déclencher une baisse du score en points par minute.
- Le taux est défini par quiz et le score ne descend pas sous zéro.
- Les événements sont consignés.
- En cas de problème technique ou de sortie involontaire, le mentor peut annuler la pénalité
  avec un motif.
- Il peut aussi autoriser séparément une nouvelle tentative.
- Les aménagements d’accessibilité doivent être pris en compte.

### Exercices et checker

- Soumissions illimitées pendant la période d’accès au cursus.
- Le score retenu avant clôture est celui de la dernière soumission.
- Une tâche de type exercice est clôturée dès que son score brut du checker atteint 100 %.
- Le checker applique le contrat de dépôt défini pour la tâche : dépôt, branche, dossiers,
  fichiers et commandes attendus.
- Les critères visibles expliquent ce qui est évalué, sans donner d’exemple ni révéler les cas
  de test complets avant la soumission.
- Après exécution, l’étudiant voit les résultats par test et des indices limités.

---

## Progression et notation

- La progression d’un projet dépend du nombre d’éléments obligatoires validés parmi les
  éléments obligatoires du projet.
- Les QCM obligatoires comptent comme des tâches.
- Une tâche est terminée quand le critère de validation configuré est atteint.
- Le passage de la deadline ne clôture pas automatiquement le projet.
- Les scores du cursus et la moyenne générale sont des moyennes pondérées.
- Les coefficients des tâches notées et des QCM sont définis par le mentor.
- Un cursus est réussi à partir de 80 % de score global.
- Toute activité notée obligatoire non remise à la fin de la période d’accès au cursus compte
  pour zéro.
- Une tâche notée remise après l’échéance reçoit un coefficient de 0,65 sur le score obtenu.
- La pénalité s’applique à toutes les activités notées.
- Il n’y a pas de période de grâce.
- Les pénalités de retard et de sortie d’écran se cumulent.
- L’interface affiche le score brut, les pénalités et le score final.
- Les exceptions aux pénalités relèvent du mentor ou du Super Admin, avec motif et historique.
- L’Admin ne gère pas les pénalités pédagogiques.
- Les étudiants peuvent recommencer les exercices sans limite tant qu’ils restent dans la
  période du cursus.
- En cas de redoublement, seuls les scores et validations du trimestre redoublé sont
  réinitialisés.
- Les résultats antérieurs restent historisés.

---

## Cohortes, campus et calendriers

- Une cohorte suit un seul cursus commun et est rattachée à un campus unique.
- Un étudiant est inscrit dans une seule cohorte à la fois.
- Plusieurs cohortes peuvent suivre le même cursus avec des dates différentes.
- L’Admin et les mentors explicitement autorisés peuvent inscrire les étudiants et modifier le
  calendrier des cohortes qui relèvent de leur périmètre.
- Les inscriptions et changements de calendrier sont historisés.
- Les cohortes sont nommées avec l’année et le campus.
- L’Admin les clôture et les archive manuellement.
- L’Admin ou un mentor autorisé peut planifier les projets, tâches et QCM dans une cohorte et
  modifier les dates sans changer l’ordre du cursus ni les dates d’une autre cohorte.
- Un campus porte son fuseau horaire, les jours fériés officiels de sa zone et ses périodes de
  fermeture.
- Les jours de formation sont configurables par cohorte.
- La génération du planning exclut les week-ends, jours fériés et fermetures du campus.
- L’Admin ou un mentor autorisé peut ajuster les journées générées.
- Les journées et échéances propres à une cohorte ne modifient pas celles des autres cohortes.
- En alternance, chaque journée ou période peut être indiquée comme formation à l’école ou en
  entreprise.
- L’administration peut corriger cette affectation.
- L’ordre pédagogique des projets est défini dans le cursus.
- Chaque cohorte reçoit son propre planning, avec une date et une heure d’ouverture et de fin
  prévue pour chaque projet, tâche et QCM.
- Les cohortes peuvent suivre le même cursus aux mêmes ordres de projets, mais avec des dates
  différentes.
- Les plannings sont consultables en calendrier, Gantt ou chronologie.
- La date de fin prévue est l’échéance : elle déclenche la pénalité de retard, mais ne ferme
  pas automatiquement le contenu, qui reste accessible jusqu’à la fin de la période du cursus
  selon les règles de fermeture applicables.
- Un recalcul du planning affiche les changements proposés et ne remplace pas des modifications
  manuelles sans confirmation.
- Chaque jour férié situé entre l’ouverture et la deadline initiale d’un projet ajoute un jour
  ouvré à sa deadline.
- Un transfert de cohorte conserve la progression et les résultats des activités équivalentes.
- Les activités sans équivalent nécessitent une décision du Super Admin.

---

## Présences et émargement

- La plateforme affiche automatiquement une demande d’émargement le matin et l’après-midi,
  selon les horaires, jours et durées configurés par cohorte.
- Le fuseau horaire du campus s’applique.
- L’étudiant dispose d’une tolérance de trois minutes et ne peut plus émarger après la clôture.
- Si l’étudiant n’émarge pas le matin, il est noté absent pour la matinée.
- L’émargement de l’après-midi reste accessible.
- L’absence du matin bloque l’accès au cursus jusqu’à régularisation par l’administration.
- Les jours fériés sont des jours de repos : aucun émargement n’est demandé.
- Sur site, l’étudiant répond au contrôle affiché dans la plateforme au moment prévu.
- À distance, chaque émargement associe le pointage à des preuves d’activité : séance synchrone
  : pointage et présence Meet vérifiée ; activité asynchrone : tâches pédagogiques réalisées
  pendant la demi-journée.
- La participation Meet est une preuve complémentaire et ne marque jamais automatiquement
  l’étudiant présent.
- Le pilote permet une vérification manuelle par le mentor.
- Après clôture, l’Admin ou un mentor habilité peut corriger un statut avec un motif
  obligatoire.
- L’administration rétablit normalement l’accès après un émargement manqué.
- Les catégories d’absence sont configurables par l’Admin.
- Un seuil fixe défini par l’Admin déclenche une alerte qui lui est adressée.
- Les exports de présence sont accessibles à l’Admin et aux mentors pour leurs cohortes.
- Les statuts et corrections sont historisés et visibles en temps réel par les personnes
  habilitées.

### Rituels obligatoires Google Meet

- Pour chaque rituel obligatoire, le suivi est enregistré par étudiant et par séance : présent,
  en retard ou absent, heures d’arrivée et de départ, durée, départ anticipé et interruption.
- Les périodes où la caméra est désactivée sont également notées si Google Meet expose cette
  donnée.
- La caméra désactivée reste un indicateur distinct et ne transforme pas automatiquement la
  présence en absence.

- En phase pilote, le mentor vérifie et saisit les éléments manuellement.
- Une phase ultérieure pourra importer les données disponibles dans Google Meet ; les
  événements qui ne sont pas fournis par l’intégration pourront toujours être consignés
  manuellement.
- L’Admin ou un mentor habilité peut corriger le suivi après la séance avec un motif
  obligatoire.
- Toute correction est historisée.
- Ce suivi détaillé d’une réunion reste distinct de l’émargement matin et après-midi, même s’il
  peut fournir une preuve complémentaire pour une séance synchrone.

---

## Gestion administrative

### Dossiers et documents étudiants

- L’Admin configure les documents requis et leurs échéances selon la formation.
- Les pièces importées sont reliées à la fiche étudiant et classées par type.
- L’Admin examine les pièces, valide ou refuse un document, motive un refus et peut demander un
  complément.
- Les statuts incluent à traiter, accepté, refusé ou expiré.
- L’Admin seul consulte les dossiers administratifs.
- Le Super Admin a un accès complet et chaque étudiant ne voit que ses propres pièces.
- Les mentors n’y ont pas accès.
- Les fichiers sont privés, limités en type et en taille, analysés et leur accès ou
  modification est tracé.
- Le dossier reste conservé jusqu’à la fin de la période d’étude.
- L’Admin reçoit un rappel pour l’archiver manuellement.
- Les durées de conservation s’appliquent ensuite selon la politique définie par type de
  document.

### Feedbacks, preuves qualité et exports

- Les feedbacks internes sont datés, attribués à un auteur et associés à une cohorte.
- Ils peuvent utiliser une étiquette prédéfinie ou un texte libre.
- Les étudiants ne voient pas les feedbacks dans l’usage courant.
- Les modifications conservent l’historique des versions.
- Les étiquettes pédagogiques sont gérées par les mentors et le Super Admin.
- Les étiquettes administratives sont gérées par l’Admin.
- Les preuves qualité sont organisées par action de formation, cohorte et bénéficiaire, avec
  date, auteur, statut, responsable et historique.
- La plateforme prévoit une matrice versionnée reliant catégories de formation, indicateurs
  applicables et preuves attendues.
- Les éléments de suivi incluent les présences, activités à distance, accompagnement,
  évaluations, réclamations, actions correctives et amélioration continue.
- Pour le CFA, le suivi comprend les retours des apprentis sur les contenus et enseignements,
  le suivi avec l’apprenti et l’entreprise et les améliorations décidées.
- L’accès aux éléments de preuve respecte les permissions des données sources.
- Les mentors voient les preuves pédagogiques de leurs cohortes.
- L’Admin voit les pièces administratives et résultats finaux autorisés.
- Le Super Admin dispose de l’accès complet.
- L’Admin peut générer les exports PDF à partir de modèles préconfigurés, par exemple des
  relevés de notes validés, attestations ou diplômes effectivement délivrés.
- Les données confidentielles sont exclues par défaut.
- Les signalements de violence, harcèlement ou discrimination sont réservés au Super Admin et
  aux référents désignés, avec accès journalisés.

---

## Peer review et entretiens blancs

- Les revues de projets peer-to-peer sont activées par le mentor lorsqu’un cursus ou un projet
  les prévoit.
- L’attribution des revues est automatique.
- Le nombre, les critères, le caractère obligatoire et le modèle pédagogique sont configurés
  par le mentor.
- La réalisation d’une revue obligatoire compte dans le cursus selon un critère binaire.
- Les mentors modèrent les revues.
- Les étudiants peuvent signaler un contenu ou un comportement.
- Le Super Admin tranche les désaccords.
- Aucun forum général ni messagerie d’entraide n’est prévu au lancement.
- Les entretiens blancs peuvent être planifiés par cohorte et sont obligatoires lorsque le
  cursus les prévoit.

---

## Checker GitHub et terminal Linux

### Intégration GitHub

- Dépôts publics ou privés reliés par GitHub App ou OAuth, avec permissions minimales et accès
  en lecture seule au code.
- Le checker est lancé à la demande de l’étudiant.
- Chaque tâche de type exercice spécifie le dépôt, la branche, les dossiers, les fichiers, les
  commandes et la version des tests.
- Chaque exécution est associée au commit SHA, à l’image d’exécution et à la configuration de
  test pour assurer la traçabilité.
- Le premier langage et environnement seront choisis avec l’exercice pilote.

### Tests et environnement d’exécution

- Contrôles de structure et de nommage, analyse statique, tests fonctionnels, cas limites,
  entrées invalides et robustesse sur plusieurs cas.
- L’étudiant voit les critères avant soumission, mais pas d’exemple ni les tests complets.
- Après soumission, il reçoit un résultat par test avec des indices limités.
- Le code étudiant est non fiable.
- Le checker s’exécute dans un environnement isolé et temporaire, avec limites de CPU, mémoire,
  stockage, durée et concurrence.
- Le réseau sortant est bloqué par défaut.
- Les secrets ne sont jamais transmis au processus qui exécute le code.
- L’environnement est nettoyé après exécution et les journaux ne contiennent pas de secret.
- Un terminal Linux web est prévu dès le lancement dans un bac à sable séparé du checker, avec
  ses propres quotas et limites.

---

## Qualité, sécurité et accessibilité

- La plateforme aide l’organisme à organiser et retrouver les éléments de preuve qualité.
- Elle ne garantit pas à elle seule une certification ou la conformité de l’organisme.
- Les éléments suivis comprennent les informations publiées sur les formations, les compétences
  des intervenants, l’adaptation aux besoins des apprenants, les présences, la progression à
  distance, les accompagnements, les évaluations, les retours et les actions d’amélioration.
- Les catégories d’action et indicateurs doivent pouvoir évoluer avec le référentiel
  applicable.
- La plateforme vise WCAG 2.2 niveau AA.
- L’applicabilité des obligations RGAA doit être vérifiée selon le statut de l’organisme.
- Les règles RGPD, durées de conservation, sauvegardes, restauration, disponibilité et
  confidentialité détaillées seront définies pendant la conception technique.
- Les accès aux pièces administratives et signalements sensibles sont limités aux personnes
  autorisées et journalisés.

---

## Expérience utilisateur

- Interface en français au lancement, utilisable sur ordinateur et mobile.
- Tableaux de bord par cohorte et étudiant, calendrier mensuel, cartes de contenu, recherche,
  filtres, échéances et états de verrouillage explicites.
- Les contenus affichent leur date d’ouverture ou le prérequis manquant.
- Identité graphique originale et accessible, avec une expérience d’apprentissage ludique,
  interactive et orientée pratique.
- Le système graphique reprend la palette de couleurs du site Actual académie, formalisée en
  variables partagées avec des contrastes vérifiés.
- Les composants et mises en page restent propres à la plateforme.
- La structure s’appuie sur une navigation latérale, une zone centrale de travail et des
  panneaux contextuels.
- Dans les exercices, consignes, éditeur, terminal et résultats du checker s’organisent dans un
  espace cohérent et adaptable aux petits écrans, en reprenant les repères d’un logiciel de
  développement sans en copier l’interface ni les éléments graphiques.
- Projets et tâches de même type gardent une présentation cohérente : même hiérarchie
  d’information, mêmes composants et mêmes repères visuels.
- Les différences signalent seulement le type de contenu ou son état.
- Navigation claire avec recherche, filtres, cartes de contenu et états visibles pour les
  contenus verrouillés.
- Les modals sont privilégiées pour les actions courtes dans le contexte d’une fiche ou d’une
  liste.
- Les parcours complexes et contenus riches ont des pages dédiées.
- Les mises à jour de présence, documents, calendrier, progression et checker se propagent en
  temps réel, avec une cible de cinq secondes en fonctionnement normal.
- En cas de perte réseau, l’interface indique que les données peuvent être périmées puis se
  resynchronise.
- Les erreurs sont compréhensibles et les états de chargement visibles.
- Les fonctionnalités sont accessibles selon les rôles et permissions définis, sans niveaux
  d’offre ni options payantes.
- Les pages et actions courantes doivent rester réactives sur ordinateur et mobile.
- Les traitements longs, comme le checker et les exports, s’exécutent en arrière-plan et
  affichent leur état sans bloquer l’interface.
- Le checker doit supporter la capacité visée de plusieurs milliers d’exécutions par jour et
  absorber les pointes par une file d’attente et des limites de concurrence.
- Les objectifs chiffrés et scénarios de charge seront fixés en conception technique.

---

## Architecture et maintenabilité

- La conception doit séparer les domaines fonctionnels, les règles métier, l’interface, l’accès
  aux données et les intégrations externes.
- Les composants communs (formulaires, modals, tableaux, filtres, messages et indicateurs)
  ainsi que les styles et règles métier partagés sont réutilisés plutôt que dupliqués.
- Les conventions d’architecture, de nommage et de contribution sont documentées.
- Les modules restent lisibles, faiblement couplés et accompagnés d’une documentation technique
  minimale.

---

## Phasage

### Phase pilote

- Objectif : lancer sous six mois un parcours complet sur une cohorte pilote, avec une
  architecture compatible dès le départ avec plusieurs campus et cohortes.

- Le pilote comprend :

- Les quatre rôles et leurs permissions.
- La création, la validation indépendante, la publication et la version des cursus, projets et
  tâches.
- Les tâches de contenu, exercices et QCM, avec les règles de progression, notation et
  pénalités.
- Le checker GitHub pour un premier exercice et le terminal Linux isolé.
- Les campus, cohortes, calendriers, inscriptions et transferts.
- Les documents administratifs essentiels, le suivi des présences et l’émargement matin et
  après-midi.
- Les éléments de preuve qualité de base et les exports PDF administratifs.
- Les revues peer-to-peer lorsqu’elles sont prévues au cursus.
- L’association manuelle d’un lien Google Meet à chaque séance.

### Phases ultérieures

- Création et synchronisation automatisées des événements Google Calendar et des réunions
  Google Meet.
- Badges et certificats, avec critères à définir.
- Notifications multicanales et analyses avancées.

---

## Capacité visée et décisions techniques

- Cible initiale : 100 à 500 étudiants et plusieurs milliers de tests du checker par jour.
- Le langage et l’environnement du premier exercice pilote restent à choisir.
- L’architecture d’exécution isolée, la disponibilité cible, les sauvegardes, la restauration
  et les objectifs de confidentialité restent à définir.
- La plateforme sera conçue en tenant compte du RGPD et des règles de conservation applicables.
- Les décisions détaillées appartiennent à la phase de conception technique.

---

## Documentation

- [Cahier des charges détaillé](CAHIER_DES_CHARGES.md)
