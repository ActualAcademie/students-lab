# Cahier des charges : plateforme d’apprentissage du développement web

| Version | Statut | Date |
| --- | --- | --- |
| 0.1, cadrage initial | Document de travail | 26 novembre 2026 |

> **Objet du document**
> Décrire le périmètre fonctionnel, les règles de gestion et les critères d’acceptation de la plateforme.

## 1. Présentation du projet

### 1.1 Objet et périmètre

Le projet consiste à créer, pour une seule organisation de formation et un
public étudiant majeur, une plateforme pédagogique où les étudiants suivent un
cursus de développement web structuré en projets et tâches. Les soumissions aux
tâches peuvent être vérifiées automatiquement à partir de dépôts GitHub publics
ou privés connectés au moyen d’une GitHub App ou d’OAuth. La pédagogie
recherchée repose sur la
progression individuelle et l’apprentissage entre pairs (peer-to-peer), avec des
mentors qui structurent les contenus, les évaluations et le calendrier.

La cible exprimée est un lancement sous six mois avec un budget contraint. Le
périmètre sera livré par étapes selon la phase pilote définie en section 9.
Le dépôt GitHub de référence du projet est
[ActualAcademie/students-lab](https://github.com/ActualAcademie/students-lab.git).

Ce document transforme les besoins exprimés en première base de travail. Les
décisions non encore prises sont indiquées comme telles plutôt que supposées.

---

## 2. Objectifs

- Permettre aux étudiants de suivre un cursus organisé en projets et tâches,
  dans un ordre défini.

- Donner aux mentors les moyens de créer, planifier et administrer les activités
  pédagogiques.

- Évaluer automatiquement des dépôts GitHub selon des conventions de dépôt, de
  dossiers et de fichiers définies par la plateforme.

- Vérifier la correction, la robustesse et la polyvalence des scripts sur
  plusieurs cas de test.

- Favoriser l’entraide et l’évaluation entre étudiants, sans remplacer les
  retours des mentors.

- Rendre visibles la progression, les résultats et les prochaines étapes de
  chaque étudiant.

### 2.1 Vision pédagogique et expérience cible

La plateforme doit donner envie d’apprendre en pratiquant dès le début. Elle
organise l’apprentissage autour des principes suivants :

- **Progression par projets :** apporter les notions au moment où l’étudiant en
  a besoin, puis les mettre en pratique dans des tâches concrètes.

- **Difficulté progressive :** développer l’autonomie et la résolution de
  problèmes par étapes et au moyen de défis accessibles.

- Proposer des exercices interactifs et des mini-projets liés à des situations
  visibles ou motivantes, notamment des interfaces, animations, jeux simples
  et outils web.

- Découper les explications en séquences courtes, illustrées par des exemples de
  code et suivies rapidement d’une mise en pratique.

- Fournir des retours compréhensibles en langage clair, des indices graduels et
  des pistes de réflexion. L’aide doit guider l’étudiant sans lui donner
  directement la solution.

- Quand l’environnement d’exercice le permet, visualiser l’exécution du code et
  permettre de revoir les étapes ou les changements d’état pour aider à
  comprendre le comportement du programme.

- Marquer les réussites et les étapes de progression de façon encourageante.
  Permettre de valoriser les projets réalisés dans un portfolio étudiant, sous
  réserve des règles de publication et de confidentialité.

- Donner une identité visuelle accueillante, énergique et ludique, tout en
  gardant une interface lisible et professionnelle pour les cours, le suivi et
  l’administration.

- Définir une identité graphique originale et cohérente pour la plateforme:
  une expérience pédagogique vivante, ludique et interactive, des illustrations
  expressives, des cartes engageantes et des repères de progression valorisants.
  La composition doit rendre l’apprentissage pratique et motivant, avec une
  hiérarchie claire, des interactions directes et des retours visuels utiles.
  Utiliser la palette de couleurs du site Actual académie comme base du système
  graphique de la plateforme, en reprenant ses couleurs principales, ses
  accents et ses tons neutres. Formaliser les couleurs exactes en variables
  partagées et vérifier leur contraste pour respecter l’accessibilité. La
  combinaison doit rester originale et cohérente avec un outil de formation
  professionnelle. Les boutons d’action principaux
  doivent se distinguer immédiatement des actions secondaires, avec des
  libellés explicites et des états visibles. Les filtres peuvent utiliser des
  pastilles ou boutons arrondis. Les contenus détaillés peuvent s’appuyer sur
  un fil d’Ariane et des onglets lorsque cela facilite le repérage. Les cartes,
  filtres, onglets et autres contrôles doivent partager des formes, espacements
  et comportements cohérents dans toute l’interface. Ces principes sont une
  orientation à adapter à la plateforme, sans copier les pages, illustrations,
  textes ou éléments distinctifs d’un autre site.

- **Espace de travail :** s’appuyer sur des repères familiers aux logiciels de
  développement, avec une navigation latérale persistante, une zone centrale et
  des panneaux contextuels.

- **Espace d’exercice :** faire cohabiter les consignes, l’éditeur, le terminal
  et les résultats du checker. Adapter les panneaux aux petits écrans et
  permettre de les réduire ou de les réorganiser. Cette référence est
  structurelle et ne reprend ni l’interface, ni les icônes, ni l’identité de
  VS Code.

- Maintenir une présentation visuelle cohérente pour tous les projets et toutes
  les tâches : mêmes repères, hiérarchie de l’information, composants et
  dispositions pour les contenus de même type. Les différences d’apparence
  servent à signaler le type de contenu ou son état, sans donner à chaque projet
  ou tâche une interface sans rapport avec les autres.

- Garder une navigation latérale claire et persistante qui regroupe les zones
  principales, par exemple parcours, défis, concepts, guides, communauté et
  progression. Dans chaque zone, présenter les contenus sous forme de cartes
  illustrées avec titre, catégorie, résumé court et état d’accès. Ajouter une
  recherche et des filtres par thème lorsque le catalogue le justifie.

- Réserver les pages dédiées aux projets et aux tâches qui nécessitent une
  vraie surface de travail. Utiliser les modals pour les actions secondaires
  et courtes, conformément à la règle de navigation définie dans les exigences
  transverses.
Cette vision complète le checker GitHub selon deux usages :

- Les tâches interactives soutiennent l’apprentissage guidé.
- Le checker valide les tâches de projet dans le dépôt attendu, selon le
  contrat défini pour chacune.

---

## 3. Utilisateurs et rôles

### 3.1 Étudiant (Student)

L’étudiant doit pouvoir:

- Activer et utiliser le compte qui lui est attribué par l’Admin, se connecter
  et modifier uniquement les informations de profil et paramètres qui lui sont
  autorisés.

- Consulter son cursus, les projets et tâches accessibles et les activités à
  venir.

- Accéder aux contenus autorisés selon le calendrier et les prérequis.
- Consulter les supports (texte, images, liens vers la documentation).
- Réaliser les tâches de contenu, quiz et exercice.
- Relier ou soumettre le dépôt GitHub attendu.
- Consulter les résultats du checker, les erreurs et les retours reçus.
- Consulter les documents administratifs demandés, leur statut et les échéances,
  puis déposer les pièces autorisées.

- Consulter son historique de présence, retards et absences, ainsi que les
  éventuelles demandes de justification.

- Suivre sa progression et participer aux revues de projets peer-to-peer
  lorsqu’elles sont activées dans le cursus.

- Gérer ses préférences de notification et, si plusieurs langues sont proposées,
  sa langue d’affichage.

### 3.2 Mentor

Le mentor gère le côté pédagogique des cohortes qui lui sont confiées.

#### 3.2.1 Création et validation des cursus

- Créer un cursus depuis le catalogue, le structurer en projets et ordonner les tâches de chaque projet.
- Enregistrer un brouillon, le tester comme un étudiant, puis le soumettre à validation indépendante.
- Ne pas approuver son propre cursus, projet ou tâche. Après ses tests, demander le test et la validation d’un autre mentor ou du Super Admin.
- Créer, modifier, organiser et publier les projets et leurs tâches, avec texte, images, documentation, consignes, objectifs, critères, échéances et modes de correction.
- Définir et modifier l’ordre des projets du cursus, puis celui des tâches et QCM de chaque projet.
- Choisir pour chaque tâche un mode de correction : Auto-validation, Correcteur ou Manual Review. Définir les critères et points de la Manual Review avant publication.

#### 3.2.2 Tests et réutilisation

- Tester en conditions réelles uniquement les cursus qu’il a créés, dans un mode étudiant isolé couvrant contenus, quiz, exercices, correction, scores, échéances et progression.
- Réinitialiser les données de test de tout son cursus, d’un projet ou d’une tâche, sans modifier les données réelles des étudiants.
- Ne pas tester ni réinitialiser la progression d’un cursus créé par un autre mentor.
- Réutiliser ses cursus ou éléments dans plusieurs cohortes sans mélanger leurs calendriers.
- Modifier un cursus en préparation. Pour un cursus publié, créer une nouvelle version.

#### 3.2.3 Planning et suivi pédagogique

- Définir, pour chaque cohorte, les dates et heures d’ouverture et de fin prévue des projets, tâches et QCM.
- Générer un calendrier à partir d’une date et d’une durée, selon les jours de formation hebdomadaires, hors week-ends, jours fériés officiels et fermetures du campus.
- Ajuster les journées générées et préciser, pour les alternants, le lieu prévu entre école et entreprise.
- Gérer les activités pédagogiques dont il est responsable lorsqu’elles sont prévues.
- Consulter la progression, les soumissions, les résultats du checker, les retours étudiants et les présences de sa cohorte.
- Signaler une erreur de pointage selon les permissions accordées.
- Forcer manuellement tout automatisme en cas de bug ou de blocage. Enregistrer un motif et l’intervention dans l’historique.

#### 3.2.4 Feedback et suivi à distance

- Rédiger des feedbacks individuels pour les étudiants de ses cohortes, par exemple sur une absence, un retard ou un bilan de trimestre.
- Choisir une étiquette ou un modèle prédéfini, ou rédiger un feedback libre.
- Compléter une évaluation automatique lorsque nécessaire.
- Documenter la progression à distance, les activités réalisées, l’accompagnement, les évaluations et les preuves pédagogiques utiles au suivi qualité.

#### 3.2.5 Répartition des responsabilités

| Rôle | Responsabilités principales | Limites et droits particuliers |
| --- | --- | --- |
| Admin | Comptes et inscriptions des étudiants, dossiers, cohortes et présences. | Gère les retards et corrections d’émargement. Ne modifie pas les retards ni les pénalités des activités pédagogiques. |
| Mentor | Activités pédagogiques des cohortes confiées : cursus, projets, tâches, échéances, évaluations et revues peer-to-peer. | Peut forcer manuellement un automatisme en cas de bug ou de blocage. Le motif et l’intervention sont journalisés. |
| Super Admin | Responsable pédagogique avec accès à toutes les données et tous les espaces. | Peut gérer tous les comptes, effectuer toute action administrative ou pédagogique et intervenir sur tout automatisme. |

### 3.3 Admin (administratif)

L’espace Admin couvre les fonctions suivantes :

- Comptes et inscriptions des étudiants.
- Campus et cohortes.
- Dossiers et documents administratifs.
- Présences, retards et corrections d’émargement.
- Éléments administratifs du suivi qualité.

Les limites d’accès sont les suivantes :

- L’Admin ne modifie pas les pénalités de retard des quiz, exercices, projets
  ni des autres tâches pédagogiques.

- Il ne peut pas ouvrir l’espace pédagogique des mentors.
- Il ne peut pas consulter les brouillons, tentatives de quiz, soumissions
  détaillées ni feedbacks pédagogiques.

- Il consulte les résultats pédagogiques uniquement dans un relevé en lecture
  seule, après clôture des échéances et validation finale par le mentor ou le
  Super Admin.

- Pour les exports qualité, il accède uniquement aux pièces administratives et
  aux résultats pédagogiques validés auxquels son rôle lui donne accès.

- Les éléments pédagogiques détaillés restent réservés aux mentors de leurs
  cohortes et au Super Admin.

- Le Super Admin conserve l’accès complet. Les restrictions Admin ne
  s’appliquent pas à ce rôle.

### 3.4 Super Admin

Le Super Admin est le responsable pédagogique. Il peut :

- Consulter et modifier toutes les données.
- Gérer les comptes et les permissions.
- Effectuer toute action administrative ou pédagogique, y compris celles
  normalement réservées à l’Admin ou aux mentors.

---

## 4. Cohortes, cursus et règles d’accès

### 4.1 Cohortes et campus

Une cohorte regroupe des étudiants suivant un cursus commun pendant une
période donnée. Ses règles principales sont les suivantes :

- Son nom comprend l’année et le campus.
- Elle est rattachée à un seul campus.
- Sa clôture et son archivage sont effectués manuellement par l’Admin.
- Plusieurs cohortes peuvent suivre les mêmes projets et tâches à des dates
  différentes. Le calendrier est défini par cohorte.

### 4.2 Structure pédagogique

Le modèle retenu est : Cursus → Projet(s) → Tâche(s) et QCM.

- Un cursus contient un ou plusieurs projets. Chaque projet contient des tâches
  ordonnées selon la progression pédagogique et peut aussi contenir directement
  un ou plusieurs QCM. Une tâche peut présenter un contenu ou demander un
  exercice. Un QCM est un élément d’évaluation du projet au même niveau qu’une
  tâche : il compte dans la note et la progression du projet comme une tâche
  notée, avec son propre coefficient.

- Le mentor définit l’ordre des projets dans le cursus, puis l’ordre des tâches
  et QCM dans chaque projet. Cet ordre fait partie de la structure pédagogique.

- Pour chaque cohorte, le planning attribue séparément à chaque projet, tâche et
  QCM une date et une heure d’ouverture ainsi qu’une date et une heure de fin
  prévue. Le même cursus peut donc conserver son ordre pédagogique tout en
  ayant des dates différentes selon la cohorte. La date de fin prévue constitue
  l’échéance : elle déclenche la pénalité de retard, mais ne ferme pas à elle
  seule l’activité, qui reste accessible jusqu’à la fin de la période du cursus
  selon les règles de fermeture déjà définies.

- La cohorte peut consulter et ajuster ce planning dans des vues calendrier,
  Gantt ou chronologie. Un recalcul de planning doit présenter les changements
  proposés et préserver les modifications manuelles, sauf confirmation
  explicite de leur remplacement par un rôle habilité.

### 4.3 Affectation et calendrier

- Une cohorte est associée à un seul cursus commun, à une période de formation et
  à un ou plusieurs mentors. Plusieurs cohortes peuvent suivre le même cursus
  à des dates différentes.

- Chaque cohorte est rattachée à un seul campus. Le campus définit son fuseau
  horaire, le calendrier officiel des jours fériés correspondant à sa
  localisation et ses périodes de fermeture, qui sont pris en compte dans le
  calendrier de ses cohortes.

- Chaque étudiant est inscrit dans une seule cohorte à la fois. Un changement de
  cohorte passe par le processus de transfert décrit dans cette section.

- L’Admin gère les inscriptions des étudiants et les autres opérations
  administratives. Un mentor explicitement autorisé peut aussi inscrire des
  étudiants dans les cohortes qui lui sont confiées et en modifier le
  calendrier, sans accéder aux autres opérations administratives. Les
  inscriptions et changements de calendrier sont historisés.

### 4.4 Accès aux activités

- Les dates d’ouverture, échéances et éventuelles dates de fermeture des
  activités sont configurables indépendamment pour chaque cohorte.

- Un même contenu pédagogique peut être réutilisé dans plusieurs cohortes avec
  des calendriers distincts. Une mise à jour du contenu ne doit pas écraser
  les dates propres à une cohorte.

- Avant la date d’ouverture prévue pour sa cohorte, un étudiant ne peut pas
  consulter ni soumettre l’activité concernée. Les étudiants d’une autre
  cohorte peuvent avoir accès au même contenu si leur propre calendrier le
  permet.

- À la date et à l’heure d’ouverture de la cohorte, l’accès est accordé selon le
  fuseau horaire du campus associé à la cohorte.

- La plateforme doit afficher clairement la cohorte de l’étudiant, les contenus
  verrouillés et la date ou le prérequis manquant.

- Les changements de calendrier doivent être traçables et leurs effets sur les
  étudiants déjà inscrits doivent être maîtrisés.

- La date d’échéance déclenche la pénalité de retard sans fermer automatiquement
  l’activité. L’étudiant peut soumettre jusqu’à la fin de la période d’accès,
  sauf un exercice dont le score brut du checker atteint 100 %, qui est alors
  clôturé.

### 4.5 Transfert et continuité de progression

- Un transfert d’étudiant vers une autre cohorte conserve sa progression et les
  résultats acquis pour les activités correspondantes. Il ne réinitialise pas
  ces données. Les activités équivalentes sont rapprochées dans la cohorte
  d’arrivée. Les activités sans équivalent sont soumises à la validation du
  Super Admin. Le transfert et ses effets sont historisés.

---

## 5. Cursus, projets et tâches

Les formations sont hybrides : les étudiants avancent en autonomie dans leurs
projets et participent à des séances planifiées par cohorte.

### 5.1 Modes de correction et pondération

Le mentor choisit un mode de correction pour chaque tâche.

| Mode | Règle d’évaluation |
| --- | --- |
| Auto-validation | Validation selon des critères vérifiables automatiquement, par exemple par le checker. |
| Correcteur | Évaluation de la soumission par un mentor ou un correcteur habilité, avec note et retour. |
| Manual Review | Grille créée par le mentor avant publication, avec critères et points. La note correspond aux points attribués. |

Les pondérations et coefficients suivent ces règles :

- Si une tâche combine une évaluation automatique et humaine, le mentor fixe
  leurs pondérations. Leur total est de 100 %.

- Le mentor attribue un coefficient à chaque tâche notée et à chaque QCM ajouté
  directement dans un projet.

- Les coefficients fixent le poids de chaque élément dans la note du cursus.
  Ils sont normalisés à 100 % à la publication, selon les règles globales du
  Super Admin.

- Les pénalités s’appliquent au résultat de l’activité notée.

### 5.2 Projets et contenus pédagogiques

Chaque projet définit les informations suivantes :

- Son titre et son résumé.
- Ses objectifs et prérequis.
- Sa durée indicative et ses échéances.
- Les tâches à réaliser.
- Les contenus associés : sections pédagogiques, images, documentation et
  pièces jointes.

Une tâche de contenu peut présenter des explications et des ressources utiles à
la réalisation du projet.

### 5.3 QCM intégrés aux projets

Le mentor peut ajouter un QCM directement dans un projet, à la place d’une
tâche. Il compte dans la note et la progression du projet comme une tâche notée
et reçoit son propre coefficient.

#### 5.3.1 Tentatives et durée

- Un étudiant effectue chaque quiz une seule fois par défaut.
- Le mentor peut autoriser plusieurs tentatives supplémentaires. Chaque
  autorisation est tracée.

- La dernière tentative détermine le score retenu.
- Le mentor définit la durée maximale. Le compte à rebours démarre au lancement.
- À l’échéance, les réponses enregistrées sont soumises automatiquement. Les
  questions sans réponse valent zéro.

- À la fin de la tentative, la plateforme affiche le score et la correction.

#### 5.3.2 Questions et calcul des points

- Au lancement, les quiz utilisent uniquement des QCM.
- Une question peut avoir plusieurs bonnes réponses.
- Le score partiel suit la formule : **score maximal × (bonnes options
  sélectionnées / bonnes options attendues) × (bonnes options sélectionnées /
  total d’options sélectionnées)**.

- Si aucune option n’est sélectionnée, le score est zéro.
- Les choix erronés réduisent le score. Cocher toutes les options ne donne pas
  le maximum.

- L’ordre des questions et des choix est mélangé pour chaque tentative.

#### 5.3.3 Sortie de fenêtre et incidents

- Avant le démarrage, le quiz annonce sa durée et sa règle de pénalité.
- Pendant la tentative, la plateforme journalise la sortie du pointeur hors de
  la fenêtre du quiz et le passage de la page en arrière-plan, si le navigateur
  expose ces événements.

- Ces signaux ne mesurent pas l’attention réelle de l’étudiant.
- Le score diminue selon un taux configurable en points par minute et par quiz,
  sans descendre sous zéro.

- En cas de sortie involontaire ou de perte de connexion, l’étudiant peut
  fournir une justification. Le mentor peut annuler la pénalité avec motif et
  trace dans l’historique.

- Prévoir des aménagements lorsque les outils d’accessibilité nécessitent de
  quitter la fenêtre du quiz.

### 5.4 Tâches de type exercice

#### 5.4.1 Informations requises

Chaque exercice précise :

- La consigne et les objectifs d’apprentissage.
- Le langage, les outils et l’environnement attendus.
- Le dépôt GitHub attendu et les conventions de nommage.
- Les fichiers et chemins requis.
- Les critères de validation et les cas de test.
- Les modalités de soumission, les délais et les retours du checker.

#### 5.4.2 Soumissions et clôture

- L’étudiant peut soumettre l’exercice au checker autant de fois qu’il le
  souhaite, sous réserve de la pénalité de retard.

- La note retenue est celle de la dernière soumission.
- L’exercice est clôturé dès que le score brut du checker atteint 100 %.
- La pénalité de retard est déterminée à partir de l’horodatage de cette
  soumission. Un exercice clôturé après l’échéance peut donc avoir une note
  finale de 65 %.

#### 5.4.3 Pénalité de retard

Toute activité notée soumise après sa date limite reçoit 65 % du score brut,
soit un coefficient de 0,65. Par exemple, 80 sur 100 devient 52 sur 100.

- Si la pénalité de sortie d’écran d’un quiz s’applique aussi, elle est
  d’abord intégrée au score du quiz, puis la pénalité de retard est appliquée.

- L’interface affiche le score avant et après chaque pénalité.
- Les échéances sont définies dans le calendrier de la cohorte. Aucune période
  de grâce n’est prévue.

- Les activités notées restent accessibles jusqu’à la fin de la période
  d’accès au cursus, sauf l’exercice clôturé à 100 % brut et le quiz dont les
  tentatives sont épuisées.

- Les exceptions relèvent du mentor ou du Super Admin, avec motif et
  historisation. L’Admin ne gère pas les pénalités pédagogiques.

- Cette règle s’applique à toutes les activités notées.

#### 5.4.4 Réussite et rattrapage

- Le cursus est réussi lorsque son score global atteint au moins 80 %. Le seuil
  porte sur le cursus entier, et non sur chaque quiz ou exercice.

- La plateforme affiche la moyenne générale séparément du score de chaque
  cursus.

- Les scores du cursus et la moyenne générale sont des moyennes pondérées.
- Le mentor définit les coefficients des tâches notées et des QCM directs,
  selon les règles du Super Admin.

- Toute activité notée non remise à la fin de la période d’accès compte pour
  zéro dans le score global.

- L’étudiant peut soumettre à nouveau un exercice autant de fois qu’il le
  souhaite pendant la période d’accès.

- Un quiz est effectué une fois par défaut. Le mentor peut autoriser plusieurs
  tentatives supplémentaires, chacune avec historique.

- Les dates de fermeture et la fin de la période d’accès sont définies pour
  chaque cohorte.

#### 5.4.5 Redoublement de trimestre

- Réinitialiser uniquement les scores et validations du trimestre redoublé.
- Ne pas modifier les résultats des autres trimestres.
- Conserver les résultats antérieurs du trimestre redoublé dans l’historique et
  enregistrer séparément le nouveau suivi.

### 5.5 Fonctions pédagogiques à prévoir

Les fonctions ci-dessous traduisent les besoins retenus et précisent leur
application dans les principaux parcours de la plateforme.

- **Tableau de bord du cursus :** afficher les projets, les tâches à réaliser,
  leurs échéances et un indicateur de progression pour chaque projet.

- **Calendrier pédagogique :** proposer une vue mensuelle des activités, un
  agenda pour la date sélectionnée, une légende par parcours et une navigation
  entre les mois. Pour notre plateforme, les événements et leurs dates restent
  propres à chaque cohorte.

- **Fiche projet structurée :** séparer le contexte, les ressources, les
  objectifs d’apprentissage, les prérequis, les exigences techniques, les
  règles de dépôt GitHub, la compilation et les consignes de test.

- **Tâches de projet :** présenter chaque projet comme une liste ordonnée de
  tâches, avec leur état, leur barème, leur consigne et leurs critères de
  validation. Réutiliser une même structure visuelle pour les projets et tâches
  de même type : titre, consignes, état, échéances, progression et actions
  disponibles gardent les mêmes repères d’un contenu à l’autre.

- **Contrat technique explicite :** préciser l’environnement cible, les
  commandes de compilation ou d’exécution, les fichiers obligatoires, les
  conventions et les sorties attendues.

- **Bibliothèque de concepts :** organiser des fiches pédagogiques en sections
  courtes (explication, usage, exemple de code, ressources externes) et
  permettre de les réutiliser depuis plusieurs projets ou tâches.

- **Défis facultatifs :** proposer des projets ou tâches d’approfondissement en
  dehors du chemin obligatoire. Afficher leurs prérequis et leur état de
  déverrouillage, permettre d’y revenir et de les recommencer, sans empêcher la
  progression dans le cursus requis.

- **Aide contextuelle :** rendre accessibles depuis les projets et tâches une
  base d’aide consultable, des réponses aux questions fréquentes et des
  ressources associées au sujet étudié.

- **Évaluation mixte :** combiner les résultats automatiques avec une revue
  humaine du mentor lorsque l’objectif nécessite une appréciation qualitative.

- **Revue par les pairs organisée :** offrir une file de projets à relire et
  équilibrer les rôles lorsque le mentor active cette fonction dans le cursus
  ou le projet. Le mentor en configure le nombre, les modalités, les critères
  à partir d’un modèle pédagogique et le caractère obligatoire. L’attribution
  est automatique si elle est activée. Les mentors modèrent les revues. Le
  Super Admin tranche les désaccords et signalements.

- **Quiz avec historique :** afficher les quiz passés, leur durée, leur résultat
  et l’accès à un détail de correction. Chaque quiz est effectué une seule
  fois par défaut. Le mentor peut accorder une ou plusieurs tentatives
  supplémentaires avec historique. Après chaque tentative, l’étudiant voit le
  score et la correction.

- **Environnement de pratique isolé :** proposer dès le lancement un bac à sable
  Linux avec terminal web pour coder et exécuter les exercices. Cette fonction
  est distincte du runner automatique du checker. Les deux doivent être
  isolés et soumis à des limites de ressources.

- **Suivi daté :** conserver un historique des validations, retours et
  événements de progression, avec leur date et leur type, visible à l’étudiant
  et aux mentors autorisés.

- **Entraînement oral :** permettre de planifier par cohorte les entretiens
  blancs prévus dans le cursus, avec durée, retour et résultat. Ils sont
  obligatoires lorsque le cursus les prévoit.

Avant la soumission, l’étudiant voit les consignes et critères, sans exemple ni
cas de test. Une fois l’exécution du checker terminée, il voit le résultat par
test accompagné d’indices limités, sans révélation directe de la correction.

### 5.6 Administration de la plateforme

Les fonctions sont regroupées par domaine pour faciliter le repérage :

- Comptes, rôles, cohortes, campus et calendrier.
- Dossiers étudiants, documents et feedbacks.
- Présences, émargement et réunions.
- Pilotage et indicateurs.
- Suivi administratif et éléments de preuve qualité.

#### 5.6.1 Comptes, rôles et organisation

- **Administration distincte :** prévoir un rôle Admin pour les opérations administratives des étudiants, des cohortes, des campus, des documents et des présences. L’Admin crée, invite, modifie et désactive les comptes étudiants. Le Super Admin gère les comptes des mentors et la supervision pédagogique globale. Les mentors gèrent le catalogue et les activités pédagogiques.

- **Espace administratif organisé :** regrouper les fonctions et informations administratives dans un espace dédié, structuré par catégories clairement nommées (étudiants, cohortes, documents, présences, plannings, feedbacks, suivi qualité et exports).
  - Permettre d’accéder à une vue d’ensemble, puis de retrouver rapidement chaque élément depuis la fiche étudiant ou la cohorte concernée.
  - Proposer recherche, filtres, statuts lisibles et raccourcis vers les actions courantes.
  - Chaque rubrique, fiche, document et action est visible uniquement aux rôles et membres explicitement habilités.
  - Les données confidentielles ont des permissions spécifiques.

- **Séparation Admin et Mentor :** maintenir des espaces, menus et permissions distincts.
  - Le rôle Admin ne peut pas ouvrir l’espace Mentor ni consulter les brouillons de projets et de tâches, les tentatives de quiz, les soumissions détaillées ou les feedbacks pédagogiques.
  - Son seul accès aux résultats pédagogiques est un relevé de notes en lecture seule, visible uniquement lorsque toutes les échéances du cursus sont closes et que le mentor ou le Super Admin a validé les résultats finaux.
  - Ces restrictions ne s’appliquent pas au Super Admin, qui dispose d’un accès complet.
  - Toute correction ultérieure entraîne une nouvelle validation et la mise à jour tracée du relevé.

- **Gestion opérationnelle des cohortes :** filtrer les cohortes selon leur état (à venir, en cours, terminées, sans cursus), rechercher et consulter les informations utiles telles que le lieu, les effectifs et les cursus associés. Proposer des exports de suivi aux Admins et aux mentors, ces derniers étant limités aux cohortes qui leur sont confiées.

- **Gestion des campus :** gérer les campus selon les mêmes principes opérationnels que les cohortes, avec liste, recherche, filtres, fiche détaillée, statuts et actions de création, modification ou archivage. Un campus peut regrouper plusieurs cohortes et porter les paramètres communs définis par l’administration, notamment son nom, son adresse, son fuseau horaire et son calendrier de jours fériés.

- **Génération et affectation du planning pédagogique :** l’Admin ou un mentor autorisé peut générer le calendrier d’une cohorte.
  - Définir une date de début, une durée et les jours de formation hebdomadaires.
  - Respecter l’ordre des projets défini dans le cursus.
  - Attribuer à chaque projet, tâche et QCM une date et une heure d’ouverture ainsi qu’une fin prévue.
  - Ne pas modifier l’ordre du cursus ni le calendrier des autres cohortes.
  - Exclure les week-ends, les jours fériés officiels et les fermetures du campus rattaché.
  - Permettre à l’Admin ou au mentor autorisé de modifier, ajouter ou supprimer manuellement les journées générées.

- **Présence école ou entreprise :** pour les parcours en alternance, permettre de définir par cohorte le lieu prévu pour chaque journée ou période, avec les valeurs école et entreprise.
  - Le planning doit afficher clairement cette affectation.
  - L’administration peut corriger le lieu prévu.
  - Cette affectation décrit le lieu de formation et reste distincte du statut d’émargement (présent, en retard, absent ou absence justifiée).

- **Association datée cohorte-cursus :** traiter le cursus comme un modèle réutilisable et son affectation à une cohorte comme une donnée distincte, avec dates de début et de fin propres à cette cohorte. Ainsi, plusieurs cohortes peuvent suivre un même cursus avec des calendriers différents sans modifier le modèle global.

- **Création autonome de cursus par les mentors :** permettre aux mentors autorisés de composer et gérer leurs cursus.
  - Créer un cursus depuis le catalogue, y ajouter des projets, puis définir et ordonner les tâches de chaque projet.
  - Pour chaque tâche, choisir Auto-validation, Correcteur ou Manual Review, définir les critères requis et attribuer un coefficient au cursus.
  - En Manual Review, préciser avant publication les critères d’évaluation et les points correspondants.
  - Enregistrer un brouillon, prévisualiser et gérer la publication dans son périmètre.
  - Tester en conditions réelles ses projets et tâches dans un mode étudiant isolé.
  - Réinitialiser les données de test du cursus entier, d’un projet ou d’une tâche.
  - Ne pas tester ni réinitialiser la progression de test d’un cursus créé par un autre mentor.
  - Ne jamais modifier les données réelles des étudiants avec ces tests.
  - Laisser au Super Admin la gestion des règles globales et la supervision.

- **Versionnement des cursus publiés :** conserver la version utilisée par chaque cohorte. Une modification d’un cursus publié crée une nouvelle version et ne change pas silencieusement les cohortes qui suivent déjà une version antérieure. Seul le Super Admin peut décider qu’une cohorte en cours adopte la nouvelle version, avec historisation de la décision.

- **Catalogue pédagogique réutilisable :** organiser les cursus, projets, compétences, diplômes, concepts et ressources. Prévoir des étiquettes, niveaux, durées indicatives, tâches, modalités d’évaluation, visibilité et indicateurs de réutilisation.

- **Cycle de publication et validation indépendante :** distinguer brouillon, en validation, approuvé et publié pour les cursus, projets et tâches.
  - L’auteur peut créer, tester et soumettre son contenu, mais ne peut pas l’approuver lui-même.
  - Après soumission, un autre mentor réalise un test indépendant en mode étudiant et peut valider ou renvoyer le contenu à son auteur avec un motif.
  - Le Super Admin peut également réaliser le test et approuver le contenu.
  - Seul un contenu approuvé peut être publié.
  - Le Super Admin peut

exceptionnellement
  forcer la publication sans test préalable. L’intervention est historisée avec
  son motif, son auteur et sa date.

- **Planification contextualisée :** rattacher les séances, rappels, tâches de quiz, journées de revue peer-to-peer et entretiens blancs à une cohorte et à une date.
  - Permettre de programmer, pour chaque cohorte, un quiz d’évaluation hebdomadaire le vendredi sur les concepts étudiés pendant la semaine, avec une heure d’ouverture précise.
  - À l’heure prévue, le quiz s’ouvre automatiquement dans la plateforme pour les étudiants connectés.
  - Il est obligatoire et ne peut pas être ignoré pour poursuivre le cursus.
  - Si l’étudiant n’est pas connecté à l’heure d’ouverture, le quiz obligatoire lui est présenté à sa prochaine connexion, dans le respect de son échéance et des règles de retard.
  - Les corrections et soumissions restent consultables dans le contexte de l’activité et selon les droits d’accès.

- **Gestion de l’organisation :** gérer les campus/lieux, jours fériés et fermetures, congés de cohorte, rôles internes et journaux d’activité selon les permissions définies.

#### 5.6.2 Dossiers étudiants et documents

- **Dossier administratif étudiant :** centraliser dans la fiche de chaque étudiant les pièces demandées et les informations administratives nécessaires au suivi de la formation.
  - Un rôle habilité peut importer un ou plusieurs fichiers, les associer à la fiche de l’étudiant et les classer par type de document.
  - Configurer les types de documents, leur caractère obligatoire, leur date de réception et, le cas échéant, leur échéance.
  - Gérer les états à traiter, accepté, refusé ou expiré, avec motif de refus et demandes de complément.
  - Permettre à l’étudiant de déposer ou remplacer les documents autorisés et de voir le nouveau statut dès son enregistrement.
  - Réserver la consultation des dossiers administratifs à l’Admin.
  - Le Super Admin dispose de son accès complet.
  - Chaque étudiant ne peut consulter que ses propres pièces.
  - Les mentors n’y ont pas accès.
  - Limiter les types et tailles de fichiers, analyser les fichiers déposés, les stocker en espace privé et tracer les accès, imports, téléchargements et changements.
  - Conserver le dossier jusqu’à la fin de la période d’étude de l’étudiant, puis rappeler à l’administration de l’archiver manuellement selon la politique de conservation applicable.

- **Pièces exigées par formation :** permettre de définir pour chaque formation la liste des documents administratifs attendus et leurs échéances. L’Admin vérifie et valide les documents déposés, avec statut, date de vérification et historique.

- **Feedback individuel étudiant :** permettre aux mentors d’ajouter au dossier de suivi d’un étudiant de leurs cohortes une note datée, associée à une catégorie ou étiquette pédagogique prédéfinie, ou rédigée librement.
  - Le Super Admin peut tout gérer.
  - Les étiquettes administratives relèvent de l’Admin, les étiquettes pédagogiques du mentor ou du Super Admin.
  - Les feedbacks sont internes et invisibles aux étudiants dans l’usage courant de la plateforme.
  - Chaque entrée indique son auteur, sa date et sa cohorte.
  - Les modifications conservent la version précédente, l’auteur et la date de modification.
  - La politique d’accès aux données doit aussi permettre de traiter une éventuelle demande formelle d’accès ou de rectification selon les règles applicables.

- **Export PDF par l’administration :** permettre aux Admins de sélectionner un étudiant, prévisualiser et générer un PDF mis en page à partir de modèles préconfigurés, par exemple un relevé de notes validé, un diplôme ou titre effectivement délivré par l’organisme ou son certificateur, une attestation ou un récapitulatif de données non confidentielles.
  - Le Super Admin dispose également de cette capacité.
  - Le document précise son titre, l’identité de l’étudiant, la période ou cohorte concernée, la date d’émission, l’émetteur autorisé et, si nécessaire, son statut ou ses mentions de validation.
  - Les champs exportables sont définis par type de document.
  - Les documents administratifs, justificatifs, feedbacks internes et autres champs confidentiels sont exclus par défaut.

#### 5.6.3 Présences, émargement et réunions

- **Présences, retards et absences :** enregistrer une séance ou journée de formation, sa cohorte, sa date et les étudiants attendus.
  - Pour chaque étudiant, permettre les statuts présent, en retard, absent ou absence justifiée, avec heure d’arrivée et durée de retard si applicable, commentaire et justificatif selon les catégories d’absence et règles configurées par l’Admin.
  - Autoriser la saisie par un rôle habilité.
  - Après clôture, l’Admin ou un mentor habilité peut corriger le statut en indiquant un motif obligatoire.
  - La correction est historisée.
  - Permettre la consultation d’un historique par étudiant et par cohorte.
  - Les changements doivent apparaître sans rechargement manuel dans les vues autorisées.
  - Prévoir filtres, synthèses et exports accessibles à l’Admin et aux mentors pour leurs cohortes respectives, ainsi qu’une alerte adressée à l’Admin lorsqu’un seuil fixe d’absence défini par l’Admin est atteint.

- **Émargement automatique matin et après-midi :** afficher automatiquement dans la plateforme une demande d’émargement aux étudiants aux horaires configurés pour le début de matinée et le début d’après-midi, sous forme de modal ou de contrôle clairement visible.
  - Pour chaque séance et demi-journée, enregistrer la modalité (présentiel ou distance), éventuellement différente selon l’étudiant en cas de dispositif hybride.
  - Les Admins et mentors autorisés peuvent définir les jours de semaine concernés, heures d’ouverture et durée des fenêtres par cohorte.
  - Les horaires suivent le fuseau du campus.
  - Sur site, l’étudiant répond au contrôle affiché dans la plateforme.
  - À distance, le mode de preuve dépend du format : pour une séance synchrone, associer le pointage à la présence à la réunion Meet.
  - En phase pilote, le mentor peut vérifier et enregistrer cette présence manuellement, puis l’intégration Google pourra l’importer dans une phase ultérieure.
  - Pour une activité asynchrone, associer le pointage à la réalisation horodatée d’une ou plusieurs activités pédagogiques de la cohorte pendant la demi-journée: tâche de contenu dont le critère de validation est atteint, quiz terminé, exercice soumis ou revue peer-to-peer achevée.
  - Une simple connexion ou un onglet laissé ouvert ne suffit pas.
  - Le système conserve le mode, l’heure, l’étudiant et les éléments de preuve associés, selon les droits d’accès.
  - Les données Meet sont une preuve complémentaire et ne modifient pas automatiquement le statut de présence.
  - Aucune réponse étudiante n’est acceptée après clôture.
  - Une correction après clôture relève d’un rôle habilité, avec motif obligatoire et historique.
  - Une tolérance fixe de 3 minutes après l’heure prévue permet de répondre sans être marqué en retard.
  - À la clôture du créneau du matin, l’absence de validation entraîne le statut absent pour la matinée et bloque temporairement l’accès au cursus jusqu’à régularisation par l’administration.
  - L’émargement de l’après-midi reste affiché et peut être effectué normalement.
  - Les jours fériés configurés sont des jours de repos : aucun émargement n’est demandé et la deadline d’un projet est décalée d’un jour ouvré par jour férié compris entre l’ouverture du projet et sa deadline initiale.
  - Les réponses et corrections sont historisées et mises à jour en temps réel dans les vues autorisées.

- **Rituels obligatoires en visioconférence :** permettre aux mentors de planifier les réunions récurrentes par cohorte, avec jours, horaires, durée et lien Google Meet.
  - En phase pilote, le lien est associé manuellement.
  - La création et la synchronisation via Google Calendar/Meet sont prévues dans une phase ultérieure, avec le compte Google de l’organisation et une connexion autorisée par l’Admin.
  - Pour chaque étudiant et chaque séance, consigner séparément le statut de participation (présent, en retard, absent), les heures d’arrivée et de départ, la durée, les départs anticipés et les interruptions détectées.
  - Enregistrer également les périodes où la caméra est désactivée ou indisponible lorsque cette information est fournie par l’intégration.
  - Ces événements sont des indicateurs distincts du statut de présence : la caméra désactivée ne produit pas à elle seule une absence automatique.
  - En phase pilote, le mentor peut saisir et vérifier ces éléments manuellement.
  - L’import automatique est limité aux données effectivement exposées par Google Meet.
  - Les informations non disponibles restent saisissables manuellement.
  - L’Admin ou un mentor habilité peut corriger le suivi après la séance avec motif obligatoire et historique de modification.
  - La participation au rituel reste distincte de l’émargement matin/après-midi : elle peut constituer une preuve complémentaire pour la séance synchrone, sans modifier automatiquement le statut d’émargement.
  - Prévoir l’échec ou l’expiration d’un lien, ainsi que la modification ou l’annulation d’une séance.

#### 5.6.4 Pilotage et indicateurs

- **Vue de pilotage :** fournir aux personnes autorisées une vue des prochaines activités et des indicateurs par cohorte, avec recherche, filtres et historique des changements importants. Les changements de données doivent se répercuter automatiquement dans les tableaux de bord et compteurs concernés.

#### 5.6.5 Suivi administratif et éléments de preuve qualité

La plateforme soutient la mise en œuvre et la démonstration des processus
qualité de l’organisme, sans garantir à elle seule sa conformité ou sa
certification.

- Organiser les preuves par action de formation, cohorte et bénéficiaire.
- Pour chaque élément, conserver la date, l’auteur, le statut et l’historique
  des modifications.
- Faciliter la présentation des preuves et leur utilisation dans l’amélioration
  continue.
- Paramétrer les indicateurs applicables selon la catégorie d’action et la
  version en vigueur du référentiel.
- Couvrir les formations continues, l’apprentissage en CFA et les formations
  préparant à une certification.

L’accès et l’export des preuves suivent les permissions des données sources :

- L’Admin gère et exporte les pièces administratives et les résultats finaux
  auxquels son rôle donne accès.
- Les mentors gèrent les preuves pédagogiques de leurs cohortes.
- Seul le Super Admin peut consulter et exporter l’ensemble des preuves
  pédagogiques et administratives.

- Maintenir une matrice versionnée reliant les catégories d’action, les
  indicateurs qualité applicables, les éléments de preuve, leurs responsables,
  leur état et leur date de mise à jour. La matrice doit pouvoir suivre
  l’évolution du référentiel national qualité.

---

## 6. Checker automatique et intégration GitHub

### 6.1 Fonctionnement attendu

- L’étudiant associe un dépôt GitHub ou soumet l’URL attendue au moyen de
   l’intégration autorisée.

- Le checker d’une tâche de type exercice est lancé uniquement à la demande de
   l’étudiant depuis la plateforme.

- La plateforme vérifie que le dépôt, la branche, les répertoires et les
   fichiers respectent le contrat défini pour la tâche de type exercice.

- Le checker récupère une version identifiée et immuable du code (commit SHA)
   et exécute les vérifications configurées.

- Les résultats sont enregistrés et présentés à l’étudiant et au mentor.

### 6.2 Contrat de dépôt

Les étudiants créent leur dépôt selon le contrat défini pour chaque exercice.
Chaque contrat précise :

- Le nom ou motif accepté du dépôt et la branche attendue.
- Les chemins et noms de fichiers requis.
- Les commandes d’exécution et la version du checker.
- Les consignes et critères visibles avant la soumission. Aucun exemple ni cas
  de test complet n’est communiqué.

- Le versionnement du contrat, afin qu’une modification ultérieure ne change
  pas silencieusement les critères d’une évaluation déjà effectuée.

### 6.3 Vérifications

Selon la tâche de type exercice, le checker pourra combiner:

- Contrôles de structure et de nommage.
- Contrôles statiques de motifs, syntaxe ou conventions.
- Tests fonctionnels sur plusieurs entrées représentatives.
- Cas limites et entrées invalides.
- Contrôles de polyvalence afin de repérer les solutions qui ne fonctionnent que
  pour un exemple donné.

- Retour détaillé indiquant le résultat de chaque test réussi, échoué ou non
  exécuté, accompagné d’indices limités sans révéler directement la
  correction.

#### 6.3.1 Modes d’évaluation

Chaque tâche utilise le mode défini dans le cursus : Auto-validation par critères
automatiques, correction par un mentor ou correcteur habilité, ou Manual Review
selon une grille de critères et de points rédigée par le mentor.

- Le résultat distingue les critères automatiques des appréciations humaines.
- Lorsque les deux modes sont combinés, leurs pondérations totalisent 100 %.
- Le coefficient de la tâche détermine sa part dans le score global du cursus.
  Les coefficients sont normalisés à 100 % à la publication selon les règles du
  Super Admin.

#### 6.3.2 Permissions GitHub

- Demander uniquement les permissions minimales nécessaires.
- Privilégier l’accès en lecture au contenu des dépôts sélectionnés par
  l’étudiant.

- Ne demander aucune permission d’écriture au checker.

### 6.4 Sécurité et fiabilité

Le code étudiant est considéré comme non fiable. Son analyse et son exécution
ont lieu dans un environnement temporaire isolé.

- Bloquer par défaut le réseau sortant.
- Limiter la durée, la mémoire, le processeur, le stockage et l’accès aux
  fichiers.

- Conserver les jetons GitHub hors du runner et ne jamais les transmettre au
  processus qui exécute le code. Appliquer le moindre privilège.

- Associer chaque résultat au commit SHA, à l’image d’exécution et à la
  configuration de test pour assurer sa traçabilité et sa reproductibilité.

- Définir des protections contre les boucles infinies, accès réseau, lectures
  de fichiers, processus non autorisés, dépendances malveillantes, dénis de
  service et abus de ressources.

- Appliquer des quotas, une durée maximale, des limites de concurrence, le
  nettoyage des environnements et des journaux sans secret. Ces règles
  concernent le checker et le terminal Linux.

---

## 7. Progression et peer-to-peer

### 7.1 Progression et validation

La plateforme présente la progression dans le contexte de la cohorte. Elle
affiche au minimum :

- Les projets terminés.
- Les tâches en cours et à venir.
- Les résultats des QCM et exercices.
- Pour les mentors, la progression par cohorte et par étudiant.

La progression d’un projet est le nombre d’éléments obligatoires validés divisé
par leur nombre total. Les QCM obligatoires sont comptés comme des tâches et
doivent atteindre leur critère de validation configuré. La progression reflète
l’avancement réel. Le passage de l’échéance ne termine pas automatiquement le
projet.

### 7.2 Parcours obligatoire et défis facultatifs

- Distinguer visuellement le parcours obligatoire des défis facultatifs.
- Pour un contenu verrouillé, indiquer la date ou le prérequis manquant.
- Ne pas bloquer le parcours requis lorsqu’un défi facultatif n’est pas réalisé.
- Permettre aux étudiants de consulter leurs réussites, les étapes franchies
  et l’historique de leurs tentatives.

- Prévoir des badges et certificats. Leur conception et leurs critères seront
  définis après le lancement du socle.

### 7.3 Revues peer-to-peer

Au lancement, les échanges se limitent aux revues de projets peer-to-peer.
Aucun forum général ni messagerie d’entraide n’est prévu.

- Les revues sont désactivées par défaut. Le mentor les active par cursus ou
  projet et définit leur nombre, leurs critères, leur caractère obligatoire et
  leur prise en compte dans le cursus.

- Lorsqu’elles sont activées et requises, l’attribution est automatique.
- La réalisation est évaluée selon un critère binaire.
- Les mentors modèrent les revues. Les étudiants peuvent signaler un retour ou
  un comportement inapproprié.

- Le Super Admin tranche les désaccords et les signalements.

---

## 8. Exigences transverses

### 8.1 Architecture et qualité technique

Les exigences sont réparties entre organisation du code, composants partagés et
capacité de la plateforme.

#### 8.1.1 Architecture modulaire

- **Architecture maintenable :** concevoir la plateforme sous forme de modules
  clairement délimités par grands domaines fonctionnels (comptes et droits,
  cursus, cohortes et planning, évaluations, présences, administration et
  checker). Séparer les responsabilités de présentation, de règles métier,
  d’accès aux données et d’intégration avec les services externes. Les
  dépendances entre modules doivent rester explicites afin qu’une évolution
  d’une fonction ne provoque pas de régressions inutiles dans les autres.
  Documenter les conventions de structure, de nommage, de gestion des erreurs
  et les règles de contribution. Éviter les duplications de logique métier.

#### 8.1.2 Composants réutilisables

- **Composants et règles partagés :** créer et réutiliser une bibliothèque de
  composants d’interface pour les éléments communs, notamment boutons,
  formulaires, champs, modals, tableaux, filtres, cartes, messages d’état et
  indicateurs de progression. Les composants prennent en charge les états de
  chargement, erreur, désactivation, validation et accessibilité de manière
  cohérente. Centraliser les styles, couleurs, espacements, typographies et
  règles visuelles dans un système graphique partagé. Mutualiser les règles
  métier qui doivent produire le même résultat dans les différentes
  interfaces, sans dupliquer leur implémentation.

#### 8.1.3 Évolutivité et qualité du code

- **Évolutivité et qualité du code :** privilégier des modules lisibles,
  faiblement couplés et faciles à faire évoluer. Définir une stratégie de
  versions des interfaces entre modules et services. Fournir une documentation
  technique minimale pour l’installation, la configuration, l’architecture et
  les opérations courantes. La conception technique précisera les contrôles
  automatisés de qualité et les critères de revue du code avant intégration.

#### 8.1.4 Performance et capacité

- **Performance et capacité :** concevoir l’application pour des temps de réponse
  rapides et stables sur ordinateur et mobile, y compris en période de forte
  activité. Les pages et interactions courantes restent réactives. Les
  traitements longs, notamment le checker et les exports, s’effectuent en
  arrière-plan avec un état d’avancement et un résultat consultable sans
  bloquer l’interface. Le checker doit absorber plusieurs
  milliers d’exécutions par jour pour 100 à 500 étudiants, gérer les pointes de
  soumissions avec une file d’attente et des limites de concurrence, et ne pas
  dégrader les autres fonctions de la plateforme. Surveiller les temps de
  réponse, files d’attente, erreurs et ressources consommées. La conception
  technique fixera les objectifs mesurables de performance, les scénarios de
  charge, les seuils d’alerte et les stratégies de montée en charge.

### 8.2 Interface et navigation

- Proposer une interface en français au lancement. Les autres langues sont hors du périmètre pilote.
- Fournir une aide en ligne recherchable et classée par catégories, avec des articles datés, des liens contextuels et un moyen de contacter l’équipe ou de signaler un problème.
- Garantir une utilisation sur ordinateur et mobile.
- Privilégier les modals pour les actions courtes dans le contexte d’une liste ou d’une fiche : ajout, modification rapide, confirmation et consultation d’un détail.
- Garder des pages dédiées aux parcours longs, formulaires complexes, contenus riches ou tâches qui nécessitent une URL partageable.
- Rendre les modals accessibles au clavier, clairement fermables, capables de conserver le contexte à la fermeture et adaptées aux petits écrans.

### 8.3 Sécurité et droits d’accès

Les contrôles couvrent les permissions, les actions sensibles et les données
confidentielles.

#### 8.3.1 Authentification et permissions

- Authentification sécurisée et séparation nette des droits Student, Mentor,
  Admin et Super Admin.

#### 8.3.2 Confidentialité et traçabilité

- Toutes les fonctionnalités prévues sont accessibles selon les rôles et
  permissions définis. La plateforme ne comporte ni niveaux d’offre ni options
  payantes.

- Organisation claire de l’espace administratif : les informations sont classées
  par fonction et reliées aux fiches étudiant, cohortes et formations
  concernées. La navigation, la recherche et les filtres facilitent l’accès
  aux données autorisées sans exposer les dossiers confidentiels aux autres
  rôles.

- Contrôle d’accès aux données et journalisation des actions d’administration,
  notamment les changements de cohorte, calendrier, permissions et publication
  de contenus.

- Protection renforcée des pièces administratives et justificatifs : accès selon
  le rôle et stockage sécurisé. La politique de confidentialité et de
  conservation définira les durées applicables et les règles de suppression.

- Traçabilité des changements de contenus, des soumissions et des résultats de
  vérification.

### 8.4 Temps réel et continuité de service

- Propager les modifications enregistrées (présence, document, calendrier, progression, correction ou résultat du checker) aux utilisateurs autorisés, sans actualisation manuelle.
- Viser un affichage dans les 5 secondes en fonctionnement normal.
- En cas de perte de connexion, signaler que les données affichées peuvent être périmées, puis synchroniser l’interface au retour du réseau.
- Afficher des messages d’erreur compréhensibles et des états de chargement.
- Permettre au mentor de forcer manuellement un automatisme en cas de bug ou de blocage. Exiger un motif et conserver une trace dans l’historique.

### 8.5 Données et confidentialité

La conception technique et la politique RGPD préciseront :

- Les sauvegardes de contenus et données, leur conservation et la procédure de restauration.
- Les traitements, leurs finalités, fondements juridiques, catégories de données, destinataires et prestataires.
- Les durées de conservation par catégorie et l’information des personnes.
- La gestion des droits des personnes, les mesures de sécurité, les sauvegardes et la gestion des violations.
- Les règles applicables au territoire d’exploitation. La seule fin de période d’étude ne constitue pas une durée de conservation générale.

### 8.6 Accessibilité

- Viser WCAG 2.2 niveau AA dès la conception.
- Prévoir la navigation au clavier, un focus visible, des libellés accessibles,
  des contrastes suffisants et la compatibilité avec les lecteurs d’écran.

- Vérifier les obligations légales applicables à l’organisme avant le
  lancement. Si le RGAA s’applique, prévoir l’évaluation formelle et les
  informations publiques requises.

- La conformité WCAG visée ne vaut pas automatiquement conformité réglementaire
  au RGAA.

---

## 9. Périmètre de la phase pilote et feuille de route

### 9.1 Périmètre fonctionnel du pilote

Le périmètre retenu pour la première mise en production est un cursus complet,
organisé en projets et tâches, sur une cohorte pilote:

- Comptes Student, Mentor, Admin et Super Admin avec droits distincts.
- Gestion des campus et rattachement des cohortes.
- Création de cohortes, inscription des étudiants et association des mentors.
- Gestion des documents administratifs demandés, de leur dépôt et de leur
   statut.

- Saisie et consultation des présences, retards et absences par séance et par
   cohorte.

- Création de cursus organisés en projets et tâches par un mentor, avec les quiz,
   exercices et entretiens blancs prévus dans les tâches.

- Calendrier par cohorte, avec publication programmée et verrouillage avant
   ouverture.

- Progression visible par étudiant et par cohorte.
- Association d’un dépôt GitHub à une tâche de type exercice.
- Checker initial limité à un langage/environnement convenu, avec contrôle de
    structure et tests fonctionnels isolés.

- Affichage des résultats et retours au student et au mentor.
- Émargements automatiques matin et après-midi par cohorte, avec jours et
    modalités (présentiel/distanciel) configurables, preuves associées et
    tolérance de 3 minutes.

- Réunions journalières par cohorte avec création ou association d’un lien
    Google Meet.

- Suivi des preuves qualité, appréciations, difficultés et réclamations, avec
    traitement tracé et export filtré pour les contrôles qualité de
    l’organisme.

- Transfert de cohorte avec conservation de la progression et des résultats
    des activités correspondantes.

#### 9.1.1 Éléments inclus au lancement

- Les revues peer-to-peer sont incluses. Le mentor choisit leur activation par
  projet ou cursus.

- Le terminal Linux intégré est inclus dans cette phase.

#### 9.1.2 Éléments envisagés après le socle

- Les fonctions peer-to-peer plus élaborées.
- Les badges et certificats.
- Les notifications multicanales.
- Les analytics détaillés.

Ces éléments pourront être planifiés après validation du socle.

### 9.2 Phasage de livraison

**Phasage de livraison validé :** la première mise en production doit permettre
un parcours complet sur une cohorte pilote. Le modèle de données doit prendre
en charge plusieurs campus et cohortes dès le départ.

La première phase comprend:

- Les rôles et permissions.
- La création de cursus par les mentors, avec projets, tâches, quiz, exercices
  et entretiens blancs prévus au cursus.

- La progression et les règles de notation.
- Un checker GitHub pilote pour un exercice et un terminal Linux isolé.
- Les présences, les documents administratifs essentiels et les preuves qualité
  de base.

- Les exports PDF requis et les revues peer-to-peer lorsqu’un cursus les prévoit.
- L’association manuelle du lien Google Meet.

La création et la synchronisation automatisées via Google Calendar et Meet, les
badges, les notifications multicanales et les analyses avancées sont prévues
dans une phase ultérieure. Les jalons, délais et critères d’entrée en production
seront détaillés dans le plan de réalisation.

---

## 10. Critères d’acceptation initiaux

### 10.1 Gestion des comptes, rôles et contenus

- Un Admin peut créer des cohortes et y inscrire des étudiants. Les mentors
  explicitement autorisés peuvent aussi inscrire des étudiants dans leurs
  cohortes et gérer leur planning.

- Un Admin peut créer et gérer des campus, puis y rattacher les cohortes
  concernées.

- Un Admin peut créer, inviter, modifier et désactiver un compte étudiant. Un
  étudiant ne peut pas créer un compte ou modifier lui-même ses droits et son
  inscription.

#### 10.1.2 Création et test des contenus pédagogiques

- Un mentor autorisé peut créer un cursus en brouillon, y ajouter des projets,
  définir et ordonner les tâches de chaque projet, puis le prévisualiser avant
  publication.

- Un mentor peut tester comme un étudiant un cursus qu’il a lui-même créé,
  notamment réaliser ses tâches, essayer les quiz et exercices et vérifier les
  scores, échéances et règles de progression dans un environnement de test isolé.

- Il peut réinitialiser les validations, la progression, les scores, les
  tentatives de quiz et les résultats du checker dans l’environnement de test,
  pour tout le cursus ou uniquement pour un projet ou une tâche sélectionnée. La
  réinitialisation de test est historisée. Il ne peut pas tester ni
  réinitialiser les données de test d’un cursus appartenant à un autre mentor.
  Aucune opération de test ou de réinitialisation ne modifie les données réelles
  des étudiants.

- Pour chaque tâche d’un cursus, le mentor peut choisir Auto-validation,
  Correcteur ou Manual Review. Il peut aussi ajouter un QCM directement à un
  projet. Ce QCM compte comme une tâche notée dans le score et la progression
  du projet et reçoit son propre coefficient. En Manual Review, il définit les
  critères et les points avant publication. Les coefficients des tâches notées
  et des QCM sont configurés dans le cursus et normalisés à 100 %.

#### 10.1.3 Validation et publication

- L’auteur ne peut pas valider lui-même un cursus, un projet ou une tâche qu’il a
  créé. Un autre mentor doit tester la version soumise en mode étudiant puis la
  valider, ou le Super Admin peut effectuer ce test et cette validation. Seul un
  contenu approuvé peut être publié, sauf si le Super Admin force la publication
  sans test préalable. Cette action est journalisée.

- Un autre mentor peut tester en mode étudiant une version soumise pour
  validation, sans modifier le contenu ni les données de test de son auteur.

- Le mentor auteur ne peut pas approuver sa propre version. L’approbation requiert
  le test et la validation d’un autre mentor ou du Super Admin.

- Le Super Admin peut forcer la publication d’un cursus sans test préalable. La
  publication forcée est enregistrée dans l’historique.

### 10.2 Cohortes, transferts et calendrier

#### 10.2.1 Affectation et calendrier pédagogique

- Un cursus publié peut être affecté à plusieurs cohortes avec des calendriers
  indépendants.

- La modification d’un cursus publié crée une nouvelle version et ne change pas
  le contenu suivi par une cohorte sans décision explicite d’un rôle autorisé.

- Le mentor peut modifier l’ordre des projets dans le cursus et l’ordre des
  tâches et QCM dans chaque projet. La modification suit le versionnement et le
  circuit de validation des contenus.

- Un Admin ou mentor autorisé peut attribuer, dans le planning d’une cohorte, une
  date d’ouverture et une date de fin prévue à chaque projet, tâche et QCM.

- Deux cohortes suivant le même cursus peuvent avoir des dates différentes.
- La fin prévue déclenche la pénalité de retard sans fermer automatiquement le
  contenu. Les règles de fermeture de la période du cursus restent applicables.

- Le planning peut être consulté en calendrier, Gantt ou chronologie. Un
  recalcul montre les changements proposés et ne remplace pas des dates
  modifiées manuellement sans confirmation.

- Un mentor peut programmer le même projet à des dates différentes pour deux
  cohortes.

- Un étudiant ne peut pas ouvrir un projet ou une tâche avant la date prévue pour
  sa cohorte et peut y accéder après celle-ci.

- Modifier le calendrier d’une cohorte ne modifie pas celui des autres cohortes.
- Un Admin autorisé peut associer un même cursus à plusieurs cohortes avec des
  dates indépendantes pour chacune.

#### 10.2.2 Transfert et redoublement

- Lors d’un transfert, les activités terminées et les résultats acquis de
  l’étudiant sont conservés pour les activités correspondantes dans la cohorte
  d’arrivée. Les activités sans équivalent sont soumises au Super Admin pour
  décision, et le transfert ainsi que ses effets sont historisés.

- Lors d’un redoublement, seuls les scores et validations du trimestre redoublé
  sont réinitialisés pour le nouveau suivi. Les résultats des autres
  trimestres restent inchangés et l’historique du trimestre antérieur reste
  consultable par les rôles autorisés.

#### 10.2.3 Génération et gestion du planning

- Un Admin ou mentor explicitement autorisé peut générer le calendrier d’une
  cohorte à partir d’une date de début, d’une durée, des jours de formation
  hebdomadaires et des jours fériés configurés. Les week-ends, jours fériés
  officiels et fermetures du campus ne reçoivent pas de journée de formation.

- L’administration peut corriger pour une cohorte les journées générées et leur
  affectation école ou entreprise. Cette affectation est commune à la
  cohorte. Les journées excluent les week-ends, les jours fériés officiels et
  les fermetures du campus.

- Le lieu prévu (école ou entreprise) est affiché séparément du statut
  d’émargement et ne marque pas automatiquement l’étudiant présent ou absent.

#### 10.2.4 Accès par rôle et résultats validés

- Un Admin peut rechercher et filtrer les cohortes selon leur statut et
  consulter les cursus qui leur sont associés.

- L’Admin peut consulter les dossiers administratifs des étudiants. Le Super
  Admin dispose aussi de cet accès complet. Chaque étudiant peut uniquement
  consulter ses propres documents, et les mentors n’y ont pas accès.

- Un Admin ne peut pas accéder à l’espace pédagogique des mentors ni aux
  brouillons, tentatives de quiz, soumissions détaillées ou feedbacks
  pédagogiques. Le Super Admin peut accéder à tous ces espaces et éléments.

- Un utilisateur Admin ne peut consulter le relevé de notes qu’en lecture seule,
  après la clôture de toutes les échéances du cursus et sa validation finale
  par un mentor ou le Super Admin. Le Super Admin conserve un accès complet
  aux résultats et à leur gestion.

- Toute modification d’un résultat après validation est historisée et nécessite
  une nouvelle validation avant mise à jour du relevé accessible à
  l’administration.

- Les contenus peuvent être réutilisés dans plusieurs cursus sans dupliquer
  leur définition ni confondre leur calendrier de cohorte.

### 10.3 Documents, suivi administratif et qualité

#### 10.3.1 Documents et feedbacks

- Un Admin peut configurer un document requis, examiner les pièces déposées par
  un étudiant, changer leur statut et, si nécessaire, demander un complément
  avec un motif.

- Un rôle administratif habilité peut importer un document et le retrouver dans
  la fiche de l’étudiant concerné, classé selon son type.

- À la fin de la période d’étude d’un étudiant, l’administration reçoit un
  rappel pour archiver manuellement son dossier administratif.

- Un mentor autorisé peut ajouter un feedback interne au dossier d’un étudiant
  en choisissant une étiquette prédéfinie ou en rédigeant une note libre. Le
  feedback indique son auteur, sa date et sa cohorte, et n’est pas visible par
  l’étudiant.

- Les feedbacks internes sont invisibles aux étudiants et leurs modifications
  conservent la version antérieure, l’auteur et la date dans l’historique.

#### 10.3.2 Exports et preuves qualité

- L’Admin et le Super Admin peuvent sélectionner un étudiant, prévisualiser et
  générer un export PDF à partir des modèles préconfigurés.

- Les exports PDF standards excluent les documents administratifs,
  justificatifs, feedbacks internes et autres champs confidentiels. Seuls les
  champs prévus pour le type de document sont inclus.

- Une personne habilitée peut retrouver et exporter les éléments de preuve de
  son périmètre : l’Admin pour les pièces administratives et résultats finaux
  autorisés, les mentors pour les preuves pédagogiques de leurs cohortes, et
  le Super Admin pour l’ensemble, avec dates, statuts et historique de
  modification.

- Une difficulté ou réclamation enregistrée possède un responsable, un état de
  traitement, une réponse ou résolution et, si nécessaire, une action
  d’amélioration associée.

- L’archivage en fin de période d’étude déclenche un rappel à l’administration
  sans supprimer automatiquement les documents.

- Un étudiant peut consulter le statut de ses documents et déposer une pièce
  demandée sans accéder aux dossiers des autres étudiants.

### 10.4 Quiz et évaluations

#### 10.4.1 Tentatives et durée

- Un quiz configuré avec cette règle applique la pénalité annoncée au score
  lorsqu’une sortie de fenêtre est détectée, et enregistre l’événement dans
  l’historique de tentative.

- Les scores des quiz contribuent au score global du cursus. Le seuil de
  réussite de 80 % est évalué sur l’ensemble du cursus, pas sur chaque quiz
  isolément.

- Un étudiant ne peut effectuer chaque quiz qu’une seule fois par défaut et voit
  le score et la correction à la fin. Un mentor peut autoriser plusieurs
  tentatives supplémentaires, chacune avec historique.

- Lorsqu’un quiz comporte plusieurs tentatives, la dernière tentative détermine
  le score retenu.

- Un mentor peut fixer une durée maximale par quiz. À l’échéance, les réponses
  enregistrées sont soumises automatiquement.

- Un mentor peut ajouter directement un QCM à un projet sans créer de tâche
  séparée. Le QCM est compté comme une tâche notée pour le score et la
  progression du projet, et son coefficient est configurable dans le cursus.

#### 10.4.2 Barème et pénalités

- Un QCM à réponses multiples applique le calcul partiel validé : score maximal
  × (bonnes options sélectionnées / bonnes options attendues) × (bonnes
  options sélectionnées / total d’options sélectionnées), avec zéro si aucune
  option n’est sélectionnée.

- Le taux de pénalité de sortie d’écran est paramétrable par quiz et calculé en
  points par minute.

#### 10.4.3 Incidents techniques

- En cas de problème technique pendant un quiz, le mentor peut annuler la
  pénalité et, séparément, autoriser une tentative supplémentaire. Les deux
  actions sont tracées.

### 10.5 Présences, émargement et réunions

#### 10.5.1 Séances, quiz hebdomadaires et émargement

- Un rôle habilité peut enregistrer la présence, le retard ou l’absence d’un
  étudiant pour une séance. Après clôture, l’Admin ou un mentor habilité peut
  corriger le statut avec un motif obligatoire et une trace de l’action.

- Un mentor peut programmer pour chaque cohorte un quiz obligatoire le vendredi
  sur les concepts de la semaine, avec une heure d’ouverture précise. Pour les
  étudiants connectés, le quiz s’ouvre automatiquement à cette heure. Il est
  présenté à la prochaine connexion des étudiants absents et bloque la poursuite
  du cursus jusqu’à sa soumission.

- Pour chaque cohorte, un Admin ou mentor autorisé peut configurer les jours de
  semaine et heures des émargements du matin et de l’après-midi.

- Aux horaires configurés, la plateforme affiche une demande d’émargement dans
  son interface aux étudiants concernés. Ils peuvent répondre pendant la
  période de disponibilité définie et voient un accusé de prise en compte.

- Le mode présentiel ou à distance est conservé par séance et la preuve de
  présence est adaptée. En formation à distance, la plateforme rattache les
  traces d’activité et de progression pertinentes.

- Un étudiant qui n’a pas effectué l’émargement du matin est marqué absent pour
  la matinée et ne peut pas accéder au cursus jusqu’à régularisation par
  l’administration. La demande d’émargement de l’après-midi reste accessible.

- Une réponse reçue dans les 3 minutes suivant l’heure prévue est enregistrée
  comme à l’heure. Une réponse ultérieure reçue avant la clôture est
  enregistrée comme en retard.

- Une réponse d’émargement et toute correction autorisée sont historisées et
  visibles en temps réel par les rôles habilités.

- Aucun émargement n’est demandé les jours fériés configurés. La deadline d’un
  projet est décalée d’un jour ouvré par jour férié compris entre son
  ouverture et sa deadline initiale.

#### 10.5.2 Réunions Google Meet

- En phase pilote, un mentor ou Admin autorisé peut associer manuellement un
  lien Google Meet à chaque séance. La création et synchronisation
  automatisées Google Calendar/Meet sont prévues dans une phase ultérieure.

- Les étudiants de la cohorte peuvent retrouver le lien de la séance dans leur
  calendrier ou leur espace du cursus, selon les droits d’accès définis.

- Pour chaque rituel Meet obligatoire, la plateforme conserve par étudiant le
  statut présent, en retard ou absent, les heures d’arrivée et de départ, la
  durée de participation, les départs anticipés et interruptions, ainsi que
  les périodes caméra désactivée lorsque cette donnée est disponible. En phase
  pilote, le mentor peut saisir ces informations manuellement. Toute
  correction par l’Admin ou un mentor habilité exige un motif et laisse une
  trace historisée. L’import automatique ultérieur ne porte que sur les données
  exposées par Google Meet. Une caméra désactivée est un indicateur distinct et
  ne crée pas automatiquement un statut d’absence. La présence à une réunion
  Meet ne modifie pas automatiquement le statut d’émargement dans la plateforme.

#### 10.5.3 Consultation et mise à jour en temps réel

- Un étudiant autorisé peut consulter son propre historique de présence. Les
  vues par cohorte ne sont accessibles qu’aux rôles habilités.

- Après enregistrement d’une présence, d’une correction ou d’un changement de
  statut d’un document, les utilisateurs autorisés qui consultent la donnée
  voient la mise à jour sans recharger la page, dans un délai maximal de 5
  secondes en fonctionnement normal.

- Une mise à jour de progression ou de résultat du checker se reflète dans les
  vues concernées dans le même délai cible, avec un état visible lorsque le
  traitement est encore en cours.

- En cas de perte de connexion, l’interface indique que les données affichées
  peuvent être périmées et se resynchronise au retour du réseau.

### 10.6 Checker GitHub et progression

#### 10.6.1 Contrat, notation et soumissions

- Un mentor peut publier une tâche de type exercice avec un contrat de dépôt
  explicite.

- Un étudiant peut soumettre un dépôt GitHub conforme et obtenir un résultat
  associé à cette soumission.

- Toute activité notée soumise après l’échéance reçoit 65 % du score brut
  obtenu, selon le coefficient 0,65. L’étudiant peut consulter le score brut,
  la pénalité appliquée et le résultat final. L’Admin ne peut pas modifier
  cette pénalité sur les activités pédagogiques. Les exceptions relèvent du
  mentor ou du Super Admin.

- Les scores de toutes les tâches notées et des QCM ajoutés directement aux
  projets contribuent au score global pondéré du cursus. Les tâches et QCM
  obligatoires jamais remis à la fin de la période comptent pour zéro. Le seuil
  de réussite de 80 % est évalué sur le cursus entier après pénalités.

- Chaque tâche de projet utilise le mode de correction choisi par le mentor
  (Auto-validation, Correcteur ou Manual Review). Une grille Manual Review
  contient les critères et points définis avant publication. Si une tâche
  combine correction automatique et humaine, les pondérations totalisent 100 %
. Les coefficients des tâches notées et des QCM, configurés dans le cursus,
  déterminent le score global et sont normalisés à 100 %.

- Un étudiant peut soumettre une tâche de type exercice au checker autant de fois
  qu’il le souhaite jusqu’à l’obtention de 100 % au score brut du checker,
  moment où la tâche est clôturée. Le score final de cette soumission tient compte de
  la pénalité de retard.

- Avant cette clôture, le score retenu est celui de la dernière soumission. Le
  coefficient de retard applicable est déterminé à partir de l’horodatage de
  cette soumission.

#### 10.6.2 Exécution sécurisée et progression

- Une structure de dépôt incorrecte produit un retour compréhensible sans lancer
  les tests du code.

- Les tests couvrent plusieurs cas normaux et limites définis pour la tâche de
  type exercice.
  Après leur exécution, l’étudiant voit le résultat de chaque test accompagné
  d’indices limités, sans exemple ni cas de test complet révélé avant la
  soumission.

- Le code soumis est exécuté de manière isolée et les résultats sont
  consultables par les rôles autorisés.

- En cas de bug ou de blocage de la plateforme, un mentor peut forcer
  manuellement un automatisme en enregistrant un motif et une trace de
  l’intervention.

- La progression affichée correspond aux règles de validation définies pour le
  parcours.

- Un étudiant peut distinguer les projets obligatoires des défis facultatifs.
  un défi facultatif non commencé ne bloque pas la suite du cursus.

- Tout contenu verrouillé indique à l’étudiant la date ou le prérequis
  nécessaire pour y accéder.

- Le mentor peut activer et paramétrer les revues peer-to-peer par cursus ou
  projet. Quand elles sont requises, elles sont attribuées automatiquement,
  leur réalisation peut être notée selon un critère binaire, les mentors les
  modèrent et le Super Admin tranche les désaccords.

- Viser WCAG 2.2 niveau AA et vérifier si les obligations RGAA s’appliquent à
  l’organisme. Le cas échéant, évaluer la conformité selon les exigences
  applicables avant mise en production.

---

## 11. État des arbitrages

### 11.1 Décisions intégrées

Les décisions fonctionnelles confirmées sont intégrées aux sections
correspondantes. Les points dépendant de la tâche pilote ou de la conception
technique restent à préciser en section 12.

---

## 12. Prochaines étapes

### 12.1 Travaux à définir avant la réalisation

- Détailler les livrables, jalons et critères d’entrée en production de la
   phase pilote retenue.

- Décrire un parcours d’usage complet pour l’étudiant et le mentor, dans la
   structure cursus → projets → tâches.

- Définir une première tâche pilote de type exercice avec son dépôt modèle, son
   contrat de fichiers (noms du dépôt, dossiers et fichiers), ses cas de test
   et les langages/environnements du lancement.

- Transformer les règles de gestion des cohortes, de progression, de calendrier
   et de peer-to-peer en scénarios et critères de réalisation.

- Définir les cibles de disponibilité, sauvegarde, confidentialité,
   conservation et la politique RGPD.

- Choisir l’architecture d’exécution isolée du checker et du terminal Linux,
   leurs limites de ressources et les mesures de sécurité avant tout
   lancement de code étudiant.

- Transformer les besoins validés en maquettes, modèle de données, architecture
   et backlog priorisé.

### 12.2 Exigences techniques à préciser

Les cibles détaillées seront arrêtées pendant la conception technique pour :

- La capacité, sur la base de 100 à 500 étudiants et plusieurs milliers
  d’exécutions du checker par jour.

- La disponibilité.
- Les sauvegardes et la restauration.
- La sécurité.

---

## 13. Références officielles de cadrage réglementaire et technique

### 13.1 Références réglementaires et techniques

Les sources ci-dessous ont été vérifiées le 26 novembre 2026. Les règles
applicables devront être vérifiées de nouveau pendant la conception et avant le
lancement.

- [Ministère du Travail, guide de lecture Qualiopi, version de novembre
2026](https://travail-emploi.gouv.fr/sites/travail-emploi/files/2026-10/Guide%20lecture%20Qualiopi_novembre2026.pdf). Le guide détaille les indicateurs et les éléments de preuve attendus selon
  la catégorie et le contexte de l’action.

- [Ministère du Travail, Qualiopi, indicateur 19 sur les ressources et la
  formation à
distance](https://travail-emploi.gouv.fr/sites/travail-emploi/files/2026-10/Guide%20lecture%20Qualiopi_novembre2026.pdf)
. Précise notamment le suivi effectif des activités à distance, la
  traçabilité de l’accompagnement et le suivi de l’assiduité et de la
progression.

- [Code du travail, article R.
6313-3](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038014103/2026-10-31). La réalisation de l’action de formation doit être justifiée par tout
  élément probant.

- [Code du travail, article D.
6313-3-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038022323/2026-07-07). Encadre les éléments constitutifs de la formation mise en œuvre en tout ou
  partie à distance, dont l’assistance et les évaluations.

- [Code du travail, article L.
6313-1](https://www.legifrance.gouv.fr/codes/id/LEGIARTI000006904130/2026-08-08). Les catégories légales comprennent notamment les actions de formation, les
  bilans de compétences, la VAE et l’apprentissage. Une formation préparant à
  une certification n’est pas une catégorie légale autonome dans cette liste.

- [Code du travail, article L.
  6316-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048600506/)
. L’obligation de certification qualité dépend notamment des financements
  visés par cet article, à vérifier selon le mode de financement et la
  situation de l’organisme.

- [CNIL, les premières étapes
  RGPD](https://www.cnil.fr/fr/passer-laction/rgpd-les-premieres-etapes). Le registre, minimisation, habilitations, durées de conservation, information
  des personnes, exercice des droits et sécurité.

- [RGAA, rappel du champ
d’application](https://accessibilite.numerique.gouv.fr/obligations/champ-application/). L’obligation dépend notamment du statut et de la situation de l’organisme,
  elle ne s’applique pas automatiquement à toute plateforme privée.

- [GitHub Docs, choix des permissions d’une GitHub
App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
. Choisir les permissions minimales requises.

- [MDN, API Page
Visibility](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
. Le navigateur peut signaler qu’une page passe en arrière-plan ou qu’une
  fenêtre est minimisée, mais ce signal ne mesure pas l’attention effective de
  l’étudiant.

- [MDN, événement
pointerleave](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerleave_event)
. Un navigateur peut signaler que le pointeur quitte une zone de contenu,
  sans que cela indique nécessairement une sortie volontaire.
