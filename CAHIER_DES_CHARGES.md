# Cahier des charges : plateforme d’apprentissage du développement web

**Version :** 0.1, cadrage initial
**Statut :** document de travail
**Date :** 26 novembre 2026

## 1. Présentation du projet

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

## 2. Objectifs

Permettre aux étudiants de suivre un cursus organisé en projets et tâches,
  dans un ordre défini.
Donner aux mentors les moyens de créer, planifier et administrer les activités
  pédagogiques.
Évaluer automatiquement des dépôts GitHub selon des conventions de dépôt, de
  dossiers et de fichiers définies par la plateforme.
Vérifier la correction, la robustesse et la polyvalence des scripts sur
  plusieurs cas de test.
Favoriser l’entraide et l’évaluation entre étudiants, sans remplacer les
  retours des mentors.
Rendre visibles la progression, les résultats et les prochaines étapes de
  chaque étudiant.

### Vision pédagogique et expérience cible

La plateforme doit donner envie d’apprendre en pratiquant dès le début. Les
projets apportent les notions nécessaires au moment où l’étudiant en a besoin,
puis invitent à les appliquer dans des tâches concrètes. La
difficulté progresse par étapes, avec des défis accessibles qui développent
progressivement l’autonomie et la capacité à résoudre des problèmes.

Proposer des exercices interactifs et des mini-projets liés à des situations
  visibles ou motivantes, notamment des interfaces, animations, jeux simples
  et outils web.
Découper les explications en séquences courtes, illustrées par des exemples de
  code et suivies rapidement d’une mise en pratique.
Fournir des retours compréhensibles en langage clair, des indices graduels et
  des pistes de réflexion. L’aide doit guider l’étudiant sans lui donner
  directement la solution.
Quand l’environnement d’exercice le permet, visualiser l’exécution du code et
  permettre de revoir les étapes ou les changements d’état pour aider à
  comprendre le comportement du programme.
Marquer les réussites et les étapes de progression de façon encourageante.
  Permettre de valoriser les projets réalisés dans un portfolio étudiant, sous
  réserve des règles de publication et de confidentialité.
Donner une identité visuelle accueillante, énergique et ludique, tout en
  gardant une interface lisible et professionnelle pour les cours, le suivi et
  l’administration.
Définir une identité graphique originale et cohérente pour la plateforme :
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
  pastilles ou boutons arrondis ; les contenus détaillés peuvent s’appuyer sur
  un fil d’Ariane et des onglets lorsque cela facilite le repérage. Les cartes,
  filtres, onglets et autres contrôles doivent partager des formes, espacements
  et comportements cohérents dans toute l’interface. Ces principes sont une
  orientation à adapter à la plateforme, sans copier les pages, illustrations,
  textes ou éléments distinctifs d’un autre site.
La structure générale de l’interface peut reprendre les repères d’un logiciel
  de développement comme VS Code : navigation latérale persistante, zone
  centrale de travail et panneaux contextuels clairement organisés. Dans
  l’espace d’exercice, les consignes, l’éditeur, le terminal et les résultats
  du checker doivent pouvoir cohabiter dans un espace de travail cohérent. Ces
  panneaux s’adaptent aux petits écrans et peuvent se réduire ou se réorganiser.
  Cette organisation sert de référence structurelle, sans reproduire
  l’interface, les icônes ou l’identité visuelle de VS Code.
Maintenir une présentation visuelle cohérente pour tous les projets et toutes
  les tâches : mêmes repères, hiérarchie de l’information, composants et
  dispositions pour les contenus de même type. Les différences d’apparence
  servent à signaler le type de contenu ou son état, sans donner à chaque projet
  ou tâche une interface sans rapport avec les autres.
Garder une navigation latérale claire et persistante qui regroupe les zones
  principales, par exemple parcours, défis, concepts, guides, communauté et
  progression. Dans chaque zone, présenter les contenus sous forme de cartes
  illustrées avec titre, catégorie, résumé court et état d’accès. Ajouter une
  recherche et des filtres par thème lorsque le catalogue le justifie.
Réserver les pages dédiées aux projets et aux tâches qui nécessitent une
  vraie surface de travail. Utiliser les modals pour les actions secondaires
  et courtes, conformément à la règle de navigation définie dans les exigences
  transverses.

Cette vision complète le checker GitHub : les tâches interactives peuvent
servir à l’apprentissage guidé, tandis que le checker valide les tâches de
projet dans le dépôt attendu, selon le contrat défini pour chacune.

## 3. Utilisateurs et rôles

### 3.1 Étudiant (Student)

L’étudiant doit pouvoir :

activer et utiliser le compte qui lui est attribué par l’Admin, se connecter
  et modifier uniquement les informations de profil et paramètres qui lui sont
  autorisés ;
consulter son cursus, les projets et tâches accessibles et les activités à
  venir ;
accéder aux contenus autorisés selon le calendrier et les prérequis ;
consulter les supports (texte, images, liens vers la documentation) ;
réaliser les tâches de contenu, quiz et exercice ;
relier ou soumettre le dépôt GitHub attendu ;
consulter les résultats du checker, les erreurs et les retours reçus ;
consulter les documents administratifs demandés, leur statut et les échéances,
  puis déposer les pièces autorisées ;
consulter son historique de présence, retards et absences, ainsi que les
  éventuelles demandes de justification ;
suivre sa progression et participer aux revues de projets peer-to-peer
  lorsqu’elles sont activées dans le cursus ;
gérer ses préférences de notification et, si plusieurs langues sont proposées,
  sa langue d’affichage.

### 3.2 Mentor

Le mentor doit pouvoir :

créer de manière autonome un cursus à partir du catalogue pédagogique,
  l’organiser en projets et définir les tâches de chaque projet dans leur ordre
  de réalisation ;
enregistrer un cursus en brouillon, le prévisualiser comme un étudiant, puis
  le soumettre à validation ; le cursus ne peut être publié qu’après validation
  indépendante, sauf publication forcée par le Super Admin ;
ne pas valider lui-même un cursus, projet ou une tâche qu’il a créé ; après ses
  propres tests, transmettre la version à un autre mentor ou au Super Admin pour
  un test indépendant et une validation ;
tester en conditions réelles les projets et tâches des seuls cursus qu’il a
  lui-même créés, dans un mode étudiant isolé, avec accès aux contenus, quiz,
  exercices, critères de correction, scores, échéances et règles de progression
;
réinitialiser en détail les données de ce test (états de validation,
  progression, scores, tentatives de quiz et résultats du checker), soit pour
  tout le cursus, soit pour un projet ou une tâche sélectionnée, sans modifier
la progression, les
  résultats ni l’historique des étudiants ;
réutiliser un cursus ou ses éléments dans plusieurs cohortes sans mélanger
  leurs calendriers ;
modifier un cursus en cours de préparation et créer une nouvelle version
  lorsqu’il est déjà publié ;
créer, modifier, organiser et publier des projets et leurs tâches ;
ajouter aux projets et tâches du texte, des images et des liens vers la
  documentation ;
définir des tâches de type contenu pédagogique, quiz ou exercice, avec leurs
  consignes, objectifs, critères, échéances et modalités de correction ;
définir et modifier l’ordre des projets dans le cursus, ainsi que l’ordre des
  tâches et QCM dans chaque projet ;
planifier, pour chaque cohorte, les dates et heures d’ouverture et de fin prévue
  de chaque projet, tâche et QCM ;
générer un calendrier de formation pour une cohorte à partir d’une date de
  début et d’une durée (par exemple neuf mois), en plaçant les jours de
  formation selon le rythme hebdomadaire défini et en excluant les week-ends,
  jours fériés officiels et fermetures du campus ;
ajuster manuellement les journées générées et préciser, pour les étudiants en
  alternance, si chaque journée est en formation à l’école ou en entreprise ;
gérer les activités dont il est responsable au moment où elles sont prévues ;
consulter les progrès, soumissions, résultats du checker et éventuels retours
  des étudiants ;
consulter les présences des activités de sa cohorte et signaler une erreur de
  pointage selon les droits accordés ;
rédiger et consulter des feedbacks individuels pour les étudiants de ses
  cohortes, par exemple un suivi d’absence, un retard ou un conseil de fin de
  trimestre ;
utiliser des étiquettes et modèles de feedback prédéfinis, ou saisir un
  feedback libre ;
corriger ou compléter les évaluations automatiques lorsque nécessaire.
documenter, pour leurs cohortes, la progression à distance, les activités
  réalisées, l’accompagnement, les évaluations et les éléments de preuve
  pédagogique utiles au suivi qualité.

L’Admin prend en charge le suivi administratif des étudiants, notamment leurs
comptes, inscriptions, dossiers et présences. Il gère les retards et corrections
d’émargement, mais ne modifie aucun retard ni aucune pénalité d’activité
pédagogique ; ces décisions relèvent du mentor ou du Super Admin. Le Super Admin
est le responsable pédagogique et dispose de tous les droits sur la plateforme :
il peut accéder à tous les espaces et toutes les données, gérer tous les
comptes, effectuer toute action administrative ou pédagogique et intervenir sur
tout automatisme. Les mentors gèrent l’ensemble des activités pédagogiques des
cohortes qui leur sont confiées, notamment les cursus, projets, tâches,
échéances, évaluations et revues peer-to-peer. En cas de bug ou de blocage de la
plateforme, un mentor peut forcer manuellement le résultat ou l’étape de tout
automatisme, avec motif et journalisation. Cette intervention exceptionnelle ne
retire pas à l’Admin la gestion normale des présences.

### 3.3 Admin (administratif)

L’espace Admin est réservé au suivi administratif : comptes étudiants,
inscriptions, campus, cohortes, dossiers administratifs, présences et éléments
administratifs de suivi qualité. L’Admin gère les retards de présence, mais ne
peut pas modifier les pénalités de retard des quiz, exercices, projets ou autres
tâches pédagogiques. Il n’accède pas à l’espace pédagogique des mentors, aux
brouillons de projets et de tâches, aux tentatives de quiz, aux soumissions
détaillées ni aux feedbacks pédagogiques. Son seul accès aux résultats
pédagogiques est un relevé de notes
en lecture seule, disponible après la clôture des échéances et la validation
finale par le mentor ou le Super Admin. Pour les exports qualité, l’Admin ne
consulte que les pièces administratives et les résultats pédagogiques validés
auxquels il a accès ; les éléments pédagogiques détaillés restent réservés aux
mentors de leurs cohortes et au Super Admin. Le Super Admin, responsable
pédagogique, dispose de tous les droits sur la plateforme. Les restrictions
définies pour le rôle Admin ne s’appliquent pas au Super Admin.

### 3.4 Super Admin

Le Super Admin est le responsable pédagogique et possède un accès complet à
toutes les parties de la plateforme. Il peut consulter et modifier toutes les
données, gérer les comptes et les permissions, et effectuer toute action
administrative ou pédagogique, y compris celles normalement réservées à l’Admin
ou aux mentors.

## 4. Cohortes, cursus et règles d’accès

Une cohorte regroupe des étudiants qui suivent un cursus pédagogique commun
sur une période donnée. Son nom comprend l’année et le campus. La clôture et
l’archivage sont effectués manuellement par l’Admin. Plusieurs cohortes peuvent
suivre les mêmes projets et tâches, mais à des dates différentes. Le calendrier
est donc défini pour chaque cohorte et ne doit pas être imposé globalement à
tous les étudiants.

### Structure pédagogique

Le modèle retenu est : Cursus → Projet(s) → Tâche(s) et QCM.

Un cursus contient un ou plusieurs projets. Chaque projet contient des tâches
  ordonnées selon la progression pédagogique et peut aussi contenir directement
  un ou plusieurs QCM. Une tâche peut présenter un contenu ou demander un
  exercice. Un QCM est un élément d’évaluation du projet au même niveau qu’une
  tâche : il compte dans la note et la progression du projet comme une tâche
  notée, avec son propre coefficient.
Le mentor définit l’ordre des projets dans le cursus, puis l’ordre des tâches
  et QCM dans chaque projet. Cet ordre fait partie de la structure pédagogique.
Pour chaque cohorte, le planning attribue séparément à chaque projet, tâche et
  QCM une date et une heure d’ouverture ainsi qu’une date et une heure de fin
  prévue. Le même cursus peut donc conserver son ordre pédagogique tout en
  ayant des dates différentes selon la cohorte. La date de fin prévue constitue
  l’échéance : elle déclenche la pénalité de retard, mais ne ferme pas à elle
  seule l’activité, qui reste accessible jusqu’à la fin de la période du cursus
  selon les règles de fermeture déjà définies.
La cohorte peut consulter et ajuster ce planning dans des vues calendrier,
  Gantt ou chronologie. Un recalcul de planning doit présenter les changements
  proposés et préserver les modifications manuelles, sauf confirmation
  explicite de leur remplacement par un rôle habilité.
Une cohorte est associée à un seul cursus commun, à une période de formation et
  à un ou plusieurs mentors. Plusieurs cohortes peuvent suivre le même cursus
  à des dates différentes.
Chaque cohorte est rattachée à un seul campus. Le campus définit son fuseau
  horaire, le calendrier officiel des jours fériés correspondant à sa
  localisation et ses périodes de fermeture, qui sont pris en compte dans le
  calendrier de ses cohortes.
Chaque étudiant est inscrit dans une seule cohorte à la fois. Un changement de
  cohorte passe par le processus de transfert décrit dans cette section.
L’Admin gère les inscriptions des étudiants et les autres opérations
  administratives. Un mentor explicitement autorisé peut aussi inscrire des
  étudiants dans les cohortes qui lui sont confiées et en modifier le
  calendrier, sans accéder aux autres opérations administratives. Les
  inscriptions et changements de calendrier sont historisés.
Les dates d’ouverture, échéances et éventuelles dates de fermeture des
  activités sont configurables indépendamment pour chaque cohorte.
Un même contenu pédagogique peut être réutilisé dans plusieurs cohortes avec
  des calendriers distincts. Une mise à jour du contenu ne doit pas écraser
  les dates propres à une cohorte.
Avant la date d’ouverture prévue pour sa cohorte, un étudiant ne peut pas
  consulter ni soumettre l’activité concernée. Les étudiants d’une autre
  cohorte peuvent avoir accès au même contenu si leur propre calendrier le
  permet.
À la date et à l’heure d’ouverture de la cohorte, l’accès est accordé selon le
  fuseau horaire du campus associé à la cohorte.
La plateforme doit afficher clairement la cohorte de l’étudiant, les contenus
  verrouillés et la date ou le prérequis manquant.
Les changements de calendrier doivent être traçables et leurs effets sur les
  étudiants déjà inscrits doivent être maîtrisés.
Un transfert d’étudiant vers une autre cohorte conserve sa progression et les
  résultats acquis pour les activités correspondantes ; il ne réinitialise pas
  ces données. Les activités équivalentes sont rapprochées dans la cohorte
  d’arrivée. Les activités sans équivalent sont soumises à la validation du
  Super Admin. Le transfert et ses effets sont historisés.
La date d’échéance déclenche la pénalité de retard sans fermer automatiquement
  l’activité. L’étudiant peut soumettre jusqu’à la fin de la période d’accès,
  sauf un exercice dont le score brut du checker atteint 100 %, qui est alors
  clôturé.

## 5. Cursus, projets et tâches

Les formations sont hybrides : les étudiants réalisent des projets et leurs
  tâches en autonomie et participent à des séances planifiées par cohorte.

Les cursus sont composés de projets, eux-mêmes composés de tâches et pouvant
  contenir directement des QCM. Lors de la création ou de la modification d’un
  cursus, le mentor choisit pour chaque tâche un mode de correction :
**Auto-validation**, **Correcteur** ou **Manual
Review**. L’Auto-validation s’appuie sur des critères vérifiables
automatiquement, par exemple le checker. Le mode Correcteur permet à un mentor
ou correcteur habilité d’évaluer la soumission et de consigner une note et un
retour. En Manual Review, le mentor définit une grille de critères et les points
associés avant publication ; la note est calculée à partir des points attribués
pour chaque critère. Si une tâche combine évaluation automatique et évaluation
humaine, le mentor en configure les pondérations, dont le total fait 100 %. Le
Le mentor attribue un coefficient à chaque tâche notée et à chaque QCM ajouté
directement dans un projet. Ces coefficients déterminent le poids de chaque
élément dans la note globale du cursus et sont normalisés à 100 % à la
publication. Les pénalités s’appliquent au résultat
de l’activité notée selon les règles ci-dessous.

### 5.1 Projets et contenus pédagogiques

Un projet comporte un titre, un résumé, ses objectifs, ses prérequis, sa durée
indicative et ses échéances. Il regroupe les tâches à réaliser et peut inclure
des sections de contenu, des images, des liens de documentation et des pièces
jointes. Une tâche de contenu pédagogique peut présenter des explications et
des ressources utiles à sa réalisation.

### 5.2 QCM intégrés aux projets

Le mentor peut ajouter directement un QCM à un projet, à la place d’une tâche.
  Ce QCM est comptabilisé dans la note du projet comme une tâche notée et peut
  recevoir son propre coefficient dans le cursus. Il compte aussi dans la
  progression du projet selon le critère de validation configuré. Chaque
quiz est effectué une seule fois par défaut. Un mentor peut accorder plusieurs
tentatives supplémentaires à un étudiant ; chacune requiert une autorisation
tracée. Le score retenu est celui de la dernière tentative effectuée. Le mentor
configure la durée maximale du quiz ; le compte à rebours démarre au lancement
et, à l’échéance, les réponses déjà enregistrées sont soumises automatiquement ;
les questions sans réponse valent zéro. À la fin d’une tentative, la plateforme
affiche le score et la correction. Au lancement, les quiz utilisent uniquement
des QCM. Une question peut avoir plusieurs bonnes réponses. Pour une question à
réponses multiples, le score partiel est calculé selon la formule validée :
score maximal × (bonnes options sélectionnées / bonnes options attendues) ×
(bonnes options sélectionnées / total d’options sélectionnées), avec zéro si
aucune option n’est sélectionnée. Les choix erronés réduisent donc le score et
cocher toutes les options ne donne pas le maximum. L’ordre des questions et des
choix est mélangé lors de cette tentative. Le quiz annonce avant le démarrage sa
durée et la règle de pénalité. Pendant la tentative, la plateforme journalise la
sortie du pointeur hors de la fenêtre du quiz ainsi que le passage de la page en
arrière-plan (changement d’onglet ou fenêtre minimisée), lorsque le navigateur
expose ces événements. Ces signaux ne mesurent pas l’attention réelle de
l’étudiant. Le score diminue selon un taux configurable en points par minute et
par quiz, sans pouvoir descendre sous zéro. En cas de sortie involontaire ou de
perte de connexion, l’étudiant peut fournir une justification ; le mentor peut
annuler la pénalité avec motif et trace dans l’historique. Prévoir des
aménagements lorsque les outils d’accessibilité de l’étudiant nécessitent de
quitter la fenêtre du quiz.

### 5.3 Tâches de type exercice

Chaque tâche de type exercice doit pouvoir décrire :

la consigne et les objectifs d’apprentissage ;
le langage, les outils et l’environnement attendus ;
le dépôt GitHub attendu et les conventions de nommage ;
les fichiers et chemins requis ;
les critères de validation et les cas de test ;
les modalités de soumission, délais et retours du checker.

**Soumissions et clôture :** l’étudiant peut soumettre l’exercice au checker
autant de fois qu’il le souhaite, sous réserve de la pénalité de retard. La note
de l’exercice est celle de la dernière soumission. L’exercice est clôturé dès
que le score brut du checker atteint 100 %. La pénalité de retard est calculée
selon l’horodatage de cette soumission ; un exercice clôturé après l’échéance
peut donc avoir une note finale de 65 %.

**Pénalité de retard :** toute activité notée soumise après sa date limite
reçoit 65 % du score obtenu, soit un coefficient de 0,65 appliqué au score. Par
exemple, un score de 80 sur 100 devient 52 sur 100. Si une pénalité de quiz
s’applique également, les deux pénalités se cumulent : la baisse liée à la
sortie d’écran est intégrée au score du quiz, puis le coefficient de retard est
appliqué au résultat concerné. L’interface indique le score avant et après
chaque pénalité. Les dates limites sont définies dans le calendrier de la
cohorte. Une activité notée reste accessible jusqu’à la fin de la période
d’accès au cursus, sauf exercice clôturé plus tôt lorsque le score brut du
checker atteint 100 % et quiz dont le nombre de tentatives est épuisé. Aucune
période de grâce n’est prévue. Toute exception à la pénalité relève du mentor ou
du Super Admin, avec motif et historique. L’Admin ne gère pas les pénalités de
retard des activités pédagogiques, qui relèvent du mentor ou du Super Admin.
Cette règle s’applique à toutes les activités notées.

**Seuil de réussite et rattrapage :** un cursus est réussi si son score global
atteint au moins 80 %. Ce seuil s’applique au cursus dans son ensemble et non
séparément à chaque quiz ou exercice. La plateforme affiche également la moyenne
générale de l’étudiant, distincte du score de chaque cursus. Le score global de
chaque cursus et la moyenne générale sont calculés par moyenne pondérée des
activités. Le mentor définit les coefficients des tâches notées et des QCM
ajoutés
directement aux projets, selon les règles globales fixées par le Super Admin.
Toute activité notée
non remise à la fin de la période d’accès au cursus compte pour zéro dans le
score global. L’étudiant peut corriger et soumettre à nouveau ses exercices
notés autant de fois qu’il le souhaite pendant la période d’accès au cursus.
Chaque quiz ne peut être effectué qu’une seule fois par défaut ; le mentor peut
autoriser plusieurs tentatives supplémentaires, chacune enregistrée dans
l’historique. Les dates de fermeture et la fin de la période d’accès sont
définies pour la cohorte.

**Redoublement de trimestre :** lorsqu’un étudiant redouble un trimestre,
réinitialiser uniquement ses scores et validations pour le trimestre concerné.
Ne pas modifier les résultats des autres trimestres. Conserver les résultats
précédents du trimestre redoublé dans l’historique et enregistrer la nouvelle
tentative séparément.

### 5.4 Fonctions pédagogiques à prévoir

Les fonctions ci-dessous traduisent les besoins retenus et précisent leur
application dans les principaux parcours de la plateforme.

**Tableau de bord du cursus :** afficher les projets, les tâches à réaliser,
  leurs échéances et un indicateur de progression pour chaque projet.
**Calendrier pédagogique :** proposer une vue mensuelle des activités, un
  agenda pour la date sélectionnée, une légende par parcours et une navigation
  entre les mois. Pour notre plateforme, les événements et leurs dates restent
  propres à chaque cohorte.
**Fiche projet structurée :** séparer le contexte, les ressources, les
  objectifs d’apprentissage, les prérequis, les exigences techniques, les
  règles de dépôt GitHub, la compilation et les consignes de test.
**Tâches de projet :** présenter chaque projet comme une liste ordonnée de
  tâches, avec leur état, leur barème, leur consigne et leurs critères de
  validation. Réutiliser une même structure visuelle pour les projets et tâches
  de même type : titre, consignes, état, échéances, progression et actions
  disponibles gardent les mêmes repères d’un contenu à l’autre.
**Contrat technique explicite :** préciser l’environnement cible, les
  commandes de compilation ou d’exécution, les fichiers obligatoires, les
  conventions et les sorties attendues.
**Bibliothèque de concepts :** organiser des fiches pédagogiques en sections
  courtes (explication, usage, exemple de code, ressources externes) et
  permettre de les réutiliser depuis plusieurs projets ou tâches.
**Défis facultatifs :** proposer des projets ou tâches d’approfondissement en
  dehors du chemin obligatoire. Afficher leurs prérequis et leur état de
  déverrouillage, permettre d’y revenir et de les recommencer, sans empêcher la
  progression dans le cursus requis.
**Aide contextuelle :** rendre accessibles depuis les projets et tâches une
  base d’aide consultable, des réponses aux questions fréquentes et des
  ressources associées au sujet étudié.
**Évaluation mixte :** combiner les résultats automatiques avec une revue
  humaine du mentor lorsque l’objectif nécessite une appréciation qualitative.
**Revue par les pairs organisée :** offrir une file de projets à relire et
  équilibrer les rôles lorsque le mentor active cette fonction dans le cursus
  ou le projet. Le mentor en configure le nombre, les modalités, les critères
  à partir d’un modèle pédagogique et le caractère obligatoire. L’attribution
  est automatique si elle est activée. Les mentors modèrent les revues ; le
  Super Admin tranche les désaccords et signalements.
**Quiz avec historique :** afficher les quiz passés, leur durée, leur résultat
  et l’accès à un détail de correction. Chaque quiz est effectué une seule
  fois par défaut ; le mentor peut accorder une ou plusieurs tentatives
  supplémentaires avec historique. Après chaque tentative, l’étudiant voit le
  score et la correction.
**Environnement de pratique isolé :** proposer dès le lancement un bac à sable
  Linux avec terminal web pour coder et exécuter les exercices. Cette fonction
  est distincte du runner automatique du checker ; les deux doivent être
  isolés et soumis à des limites de ressources.
**Suivi daté :** conserver un historique des validations, retours et
  événements de progression, avec leur date et leur type, visible à l’étudiant
  et aux mentors autorisés.
**Entraînement oral :** permettre de planifier par cohorte les entretiens
  blancs prévus dans le cursus, avec durée, retour et résultat. Ils sont
  obligatoires lorsque le cursus les prévoit.

Avant la soumission, l’étudiant voit les consignes et critères, sans exemple ni
cas de test. Une fois l’exécution du checker terminée, il voit le résultat par
test accompagné d’indices limités, sans révélation directe de la correction.

### 5.5 Administration de la plateforme

Les fonctions d’administration suivantes sont proposées pour gérer les
utilisateurs, les cohortes et le contenu pédagogique :

**Administration distincte :** prévoir un rôle Admin pour les opérations
  administratives des étudiants, des cohortes, des campus, des documents et
  des présences. L’Admin crée, invite, modifie et désactive les comptes
  étudiants ; le Super Admin gère les comptes des mentors et la supervision
  pédagogique globale ; les mentors gèrent le catalogue et les activités
  pédagogiques.
**Espace administratif organisé :** regrouper les fonctions et informations
  administratives dans un espace dédié, structuré par catégories clairement
  nommées (étudiants, cohortes, documents, présences, plannings, feedbacks,
  suivi qualité et exports). Permettre d’accéder à une vue d’ensemble, puis de
  retrouver rapidement chaque élément depuis la fiche étudiant ou la cohorte
  concernée. Proposer recherche, filtres, statuts lisibles et raccourcis vers
  les actions courantes. Chaque rubrique, fiche, document et action est
  visible uniquement aux rôles et membres explicitement habilités ; les
  données confidentielles ont des permissions spécifiques.
**Séparation Admin et Mentor :** maintenir des espaces, menus et permissions
  distincts. Le rôle Admin ne peut pas ouvrir l’espace Mentor ni consulter les
  brouillons de projets et de tâches, les tentatives de quiz, les soumissions
  détaillées ou
  les feedbacks pédagogiques. Son seul accès aux résultats pédagogiques est un
  relevé de notes en lecture seule, visible uniquement lorsque toutes les
  échéances du cursus sont closes et que le mentor ou le Super Admin a validé
  les résultats finaux. Ces restrictions ne s’appliquent pas au Super Admin,
  qui dispose d’un accès complet. Toute correction ultérieure entraîne une
  nouvelle validation et la mise à jour tracée du relevé.
**Gestion opérationnelle des cohortes :** filtrer les cohortes selon leur état
  (à venir, en cours, terminées, sans cursus), rechercher et consulter les
  informations utiles telles que le lieu, les effectifs et les cursus associés.
Proposer des exports de suivi aux Admins et aux mentors, ces
  derniers étant limités aux cohortes qui leur sont confiées.
**Gestion des campus :** gérer les campus selon les mêmes principes
  opérationnels que les cohortes, avec liste, recherche, filtres, fiche
  détaillée, statuts et actions de création, modification ou archivage. Un
  campus peut regrouper plusieurs cohortes et porter les paramètres communs
  définis par l’administration, notamment son nom, son adresse, son fuseau
  horaire et son calendrier de jours fériés.
**Génération et affectation du planning pédagogique :** permettre à l’Admin
  ou à un mentor autorisé de définir, pour chaque cohorte, une date de début,
  une durée et ses jours de formation de la semaine. L’ordre des projets est
  défini dans le cursus. Dans le planning de cohorte, attribuer à chaque projet,
  tâche et QCM ses dates et heures d’ouverture et de fin prévue, sans modifier
  l’ordre du cursus ni le calendrier des autres cohortes. Appliquer les jours
fériés officiels
  et les fermetures du campus auquel la cohorte est rattachée. Générer les
  journées de formation jusqu’à la fin de la période, sans planifier de
  journées les week-ends, les jours fériés ni les fermetures du campus.
  L’Admin ou le mentor autorisé peut ensuite modifier, ajouter ou supprimer
  manuellement des journées générées.
**Présence école ou entreprise :** pour les parcours en alternance, permettre
  de définir par cohorte le lieu prévu pour chaque journée ou période, avec
  les valeurs école et entreprise. Le planning doit afficher clairement cette
  affectation. L’administration peut corriger le lieu prévu. Cette affectation
  décrit le lieu de formation et reste distincte du statut d’émargement
  (présent, en retard, absent ou absence justifiée).
**Association datée cohorte-cursus :** traiter le cursus comme un modèle
  réutilisable et son affectation à une cohorte comme une donnée distincte,
  avec dates de début et de fin propres à cette cohorte. Ainsi, plusieurs
  cohortes peuvent suivre un même cursus avec des calendriers différents sans
  modifier le modèle global.
**Création autonome de cursus par les mentors :** permettre aux mentors
  autorisés de composer un cursus depuis le catalogue, d’y ajouter des projets,
  puis de définir et ordonner les tâches de chaque projet. Pour chaque tâche, le
mentor sélectionne le mode de correction (Auto-validation,
  Correcteur ou Manual Review), configure les critères requis et attribue un
  coefficient dans le cursus. En Manual Review, il définit les critères
  d’évaluation et les points correspondants avant publication. Le mentor peut
  enregistrer un brouillon, prévisualiser et gérer la publication du cursus
  dans son périmètre. Le mentor peut tester en conditions réelles les projets
  et tâches de ses propres cursus dans un mode étudiant isolé, puis
réinitialiser
  les données de test pour tout le cursus, un projet ou une tâche. Il ne peut
pas
  lancer ces tests ni réinitialiser la progression de test d’un cursus créé par
  un autre mentor. Ces tests ne modifient jamais les données réelles des
  étudiants. Le Super Admin définit les règles globales et peut intervenir en
  supervision.
**Versionnement des cursus publiés :** conserver la version utilisée par
  chaque cohorte. Une modification d’un cursus publié crée une nouvelle
  version et ne change pas silencieusement les cohortes qui suivent déjà une
  version antérieure. Seul le Super Admin peut décider qu’une cohorte en cours
  adopte la nouvelle version, avec historisation de la décision.
**Catalogue pédagogique réutilisable :** organiser les cursus, projets,
  compétences, diplômes, concepts et ressources.
  Prévoir des étiquettes, niveaux, durées indicatives, tâches, modalités
  d’évaluation, visibilité et indicateurs de réutilisation.
**Cycle de publication et validation indépendante :** distinguer brouillon, en
  validation, approuvé et publié pour les cursus, projets et tâches. L’auteur
  peut créer, tester et soumettre son contenu, mais ne peut pas l’approuver
  lui-même. Après soumission, un autre mentor réalise un test indépendant en
  mode étudiant et peut valider ou renvoyer le contenu à son auteur avec un
  motif. Le Super Admin peut également réaliser le test et approuver le contenu.
  Seul un contenu approuvé peut être publié. Le Super Admin peut
exceptionnellement
  forcer la publication sans test préalable ; l’intervention est historisée avec
  son motif, son auteur et sa date.
**Planification contextualisée :** rattacher les séances, rappels, tâches de
  quiz, journées de revue peer-to-peer et entretiens blancs à une cohorte et à
  une date. Permettre de programmer, pour chaque cohorte, un quiz d’évaluation
  hebdomadaire le vendredi sur les concepts étudiés pendant la semaine, avec une
  heure d’ouverture précise. À l’heure prévue, le quiz s’ouvre automatiquement
  dans la plateforme pour les étudiants connectés. Il est obligatoire et ne peut
  pas être ignoré pour poursuivre le cursus. Si l’étudiant n’est pas connecté à
  l’heure d’ouverture, le quiz obligatoire lui est présenté à sa prochaine
  connexion, dans le respect de son échéance et des règles de retard. Les
  corrections et soumissions restent consultables
  dans le contexte de l’activité et selon les droits d’accès.
**Gestion de l’organisation :** gérer les campus/lieux, jours fériés et
  fermetures, congés de cohorte, rôles internes et journaux d’activité selon
  les permissions définies.
**Dossier administratif étudiant :** centraliser dans la fiche de chaque
  étudiant les pièces demandées et les informations administratives
  nécessaires au suivi de la formation. Un rôle habilité peut importer un ou
  plusieurs fichiers, les associer à la fiche de l’étudiant et les classer par
  type de document. Configurer les types de documents, leur caractère
  obligatoire, leur date de réception et, le cas échéant, leur échéance. Gérer
  les états à traiter, accepté, refusé ou expiré, avec motif de refus et
  demandes de complément. Permettre à l’étudiant de déposer ou remplacer les
  documents autorisés et de voir le nouveau statut dès son enregistrement.
  Réserver la consultation des dossiers administratifs à l’Admin ; le Super
  Admin dispose de son accès complet ; chaque étudiant ne peut consulter que
  ses propres pièces. Les mentors n’y ont pas accès. Limiter les types et
  tailles de fichiers, analyser les fichiers déposés, les stocker en espace
  privé et tracer les accès, imports, téléchargements et changements.
  Conserver le dossier jusqu’à la fin de la période d’étude de l’étudiant,
  puis rappeler à l’administration de l’archiver manuellement selon la
  politique de conservation applicable.
**Pièces exigées par formation :** permettre de définir pour chaque formation
  la liste des documents administratifs attendus et leurs échéances. L’Admin
  vérifie et valide les documents déposés, avec statut, date de vérification
  et historique.
**Feedback individuel étudiant :** permettre aux mentors d’ajouter au dossier
  de suivi d’un étudiant de leurs cohortes une note datée, associée à une
  catégorie ou étiquette pédagogique prédéfinie, ou rédigée librement. Le
  Super Admin peut tout gérer. Les étiquettes administratives relèvent de
  l’Admin, les étiquettes pédagogiques du mentor ou du Super Admin. Les
  feedbacks sont internes et invisibles aux étudiants dans l’usage courant de
  la plateforme. Chaque entrée indique son auteur, sa date et sa cohorte ; les
  modifications conservent la version précédente, l’auteur et la date de
  modification. La politique d’accès aux données doit aussi permettre de
  traiter une éventuelle demande formelle d’accès ou de rectification selon
  les règles applicables.
**Export PDF par l’administration :** permettre aux Admins de sélectionner un
  étudiant, prévisualiser et générer un PDF mis en page à partir de modèles
  préconfigurés, par exemple un relevé de notes validé, un diplôme ou titre
  effectivement délivré par l’organisme ou son certificateur, une attestation
  ou un récapitulatif de données non confidentielles. Le Super Admin dispose
  également de cette capacité. Le document précise son titre, l’identité de
  l’étudiant, la période ou cohorte concernée, la date d’émission, l’émetteur
  autorisé et, si nécessaire, son statut ou ses mentions de validation. Les
  champs exportables sont définis par type de document. Les documents
  administratifs, justificatifs, feedbacks internes et autres champs
  confidentiels sont exclus par défaut.
**Présences, retards et absences :** enregistrer une séance ou journée de
  formation, sa cohorte, sa date et les étudiants attendus. Pour chaque
  étudiant, permettre les statuts présent, en retard, absent ou absence
  justifiée, avec heure d’arrivée et durée de retard si applicable,
  commentaire et justificatif selon les catégories d’absence et règles
  configurées par l’Admin. Autoriser la saisie par un rôle habilité. Après
  clôture, l’Admin ou un mentor habilité peut corriger le statut en indiquant
  un motif obligatoire ; la correction est historisée. Permettre la
  consultation d’un historique par étudiant et par cohorte. Les changements
  doivent apparaître sans rechargement manuel dans les vues autorisées.
  Prévoir filtres, synthèses et exports accessibles à l’Admin et aux mentors
  pour leurs cohortes respectives, ainsi qu’une alerte adressée à l’Admin
  lorsqu’un seuil fixe d’absence défini par l’Admin est atteint.
**Émargement automatique matin et après-midi :** afficher automatiquement dans
  la plateforme une demande d’émargement aux étudiants aux horaires configurés
  pour le début de matinée et le début d’après-midi, sous forme de modal ou de
  contrôle clairement visible. Pour chaque séance et demi-journée, enregistrer
  la modalité (présentiel ou distance), éventuellement différente selon
  l’étudiant en cas de dispositif hybride. Les Admins et mentors autorisés
  peuvent définir les jours de semaine concernés, heures d’ouverture et durée
  des fenêtres par cohorte ; les horaires suivent le fuseau du campus. Sur
  site, l’étudiant répond au contrôle affiché dans la plateforme. À distance,
  le mode de preuve dépend du format : pour une séance synchrone, associer le
  pointage à la présence à la réunion Meet ; en phase pilote, le mentor peut
  vérifier et enregistrer cette présence manuellement, puis l’intégration
  Google pourra l’importer dans une phase ultérieure. Pour une activité
  asynchrone, associer le pointage à la réalisation horodatée d’une ou
  plusieurs activités pédagogiques de la cohorte pendant la demi-journée :
  tâche de contenu dont le critère de validation est atteint, quiz terminé,
  exercice soumis ou revue peer-to-peer achevée. Une simple connexion ou
  un onglet laissé ouvert ne suffit pas. Le système conserve le mode, l’heure,
  l’étudiant et les éléments de preuve associés, selon les droits d’accès. Les
  données Meet sont une preuve complémentaire et ne modifient pas
  automatiquement le statut de présence. Aucune réponse étudiante n’est
  acceptée après clôture. Une correction après clôture relève d’un rôle
  habilité, avec motif obligatoire et historique. Une tolérance fixe de 3
  minutes après l’heure prévue permet de répondre sans être marqué en retard.
  À la clôture du créneau du matin, l’absence de validation entraîne le statut
  absent pour la matinée et bloque temporairement l’accès au cursus jusqu’à
  régularisation par l’administration. L’émargement de l’après-midi reste
  affiché et peut être effectué normalement. Les jours fériés configurés sont
  des jours de repos : aucun émargement n’est demandé et la deadline d’un
  projet est décalée d’un jour ouvré par jour férié compris entre l’ouverture
  du projet et sa deadline initiale. Les réponses et corrections sont
  historisées et mises à jour en temps réel dans les vues autorisées.
**Rituels obligatoires en visioconférence :** permettre aux mentors de planifier
  les réunions récurrentes par cohorte, avec jours, horaires, durée et lien
  Google Meet. En phase pilote, le lien est associé manuellement ; la création
  et la synchronisation via Google Calendar/Meet sont prévues dans une phase
  ultérieure, avec le compte Google de l’organisation et une connexion autorisée
  par l’Admin. Pour chaque étudiant et chaque séance, consigner séparément le
  statut de participation (présent, en retard, absent), les heures d’arrivée et
  de départ, la durée, les départs anticipés et les interruptions détectées.
  Enregistrer également les périodes où la caméra est désactivée ou indisponible
  lorsque cette information est fournie par l’intégration. Ces événements sont
  des indicateurs distincts du statut de présence : la caméra désactivée ne
  produit pas à elle seule une absence automatique. En phase pilote, le mentor
  peut saisir et vérifier ces éléments manuellement. L’import automatique est
  limité aux données effectivement exposées par Google Meet ; les informations
  non disponibles restent saisissables manuellement. L’Admin ou un mentor
  habilité peut corriger le suivi après la séance avec motif obligatoire et
  historique de modification. La participation au rituel reste distincte de
  l’émargement matin/après-midi : elle peut constituer une preuve complémentaire
  pour la séance synchrone, sans modifier automatiquement le statut
  d’émargement. Prévoir l’échec ou l’expiration d’un lien, ainsi que la
  modification ou l’annulation d’une séance.
**Vue de pilotage :** fournir aux personnes autorisées une vue des prochaines
  activités et des indicateurs par cohorte, avec recherche, filtres et
  historique des changements importants. Les changements de données doivent se
  répercuter automatiquement dans les tableaux de bord et compteurs concernés.

#### Suivi administratif et éléments de preuve qualité

La plateforme doit faciliter l’application et la démonstration des processus
qualité de l’organisme de formation. Elle organise les informations et éléments
de preuve utiles par action de formation, cohorte et bénéficiaire, avec leur
date, leur auteur, leur statut et un historique des modifications. Elle facilite
la présentation et l’amélioration continue des preuves, sans garantir à elle
seule la conformité ou la certification de l’organisme. Les indicateurs
applicables doivent être paramétrables selon la catégorie d’action concernée et
la version en vigueur du référentiel. Le périmètre opérationnel envisagé
comprend la formation continue, l’apprentissage en CFA et les formations
préparant à une certification.

L’accès aux preuves qualité suit les permissions des données sources : l’Admin
gère et exporte les pièces administratives et résultats finaux autorisés ; les
mentors gèrent les preuves pédagogiques de leurs cohortes ; seul le Super Admin
peut consulter et exporter l’ensemble des preuves pédagogiques et
administratives.

Maintenir une matrice versionnée reliant les catégories d’action, les
  indicateurs qualité applicables, les éléments de preuve, leurs responsables,
  leur état et leur date de mise à jour. La matrice doit pouvoir suivre
  l’évolution du référentiel national qualité.
Permettre de tracer les qualifications et le développement des compétences des
  intervenants, l’adaptation des parcours et évaluations aux besoins des
  bénéficiaires, ainsi que les aménagements d’accessibilité convenus, avec
  accès restreint aux informations individuelles sensibles.
Pour les formations à distance, tracer le suivi effectif des projets et des
  tâches, les travaux réalisés, évaluations, accompagnements et relances liées
  à l’inactivité, afin que l’assiduité ne repose pas uniquement sur les
  connexions ou sur un clic de déclaration.

Conserver les informations publiées sur chaque formation : objectifs, public
  concerné, prérequis, durée, modalités, délais et modalités d’évaluation,
  afin de retrouver la version présentée au bénéficiaire.
Relier au dossier du bénéficiaire les éléments de positionnement, les
  objectifs de formation, les documents administratifs pertinents, les
  évaluations, les résultats, les attestations et les justificatifs de
  réalisation.
Tracer les présences, retards, absences, activités à distance, progression,
  relances et actions d’accompagnement. Permettre aux personnes habilitées de
  documenter les difficultés repérées, les actions entreprises et leur suivi.
Gérer les appréciations, difficultés, réclamations et aléas : date de
  réception, partie concernée, accusé de réception, responsable, traitement,
  réponse, résolution et éventuelle action d’amélioration. Restreindre les
  informations sensibles aux rôles autorisés.
Permettre le signalement confidentiel d’une situation de violence, de
  harcèlement ou de discrimination, avec accès réservé au Super Admin et aux
  référents nommément désignés. Journaliser chaque consultation,
  téléchargement et changement de statut ; tenir les signalements hors de
  l’espace pédagogique et des dossiers administratifs ordinaires. La
  plateforme doit pouvoir référencer les mesures de prévention communiquées
  aux apprenants et aux équipes.
Relier les retours et résultats aux actions d’amélioration continue, avec
  responsable, échéance, état d’avancement et bilan de l’efficacité de
  l’action.
Pour les parcours relevant de l’apprentissage en CFA, permettre de recueillir
  séparément l’évaluation des contenus et des enseignements par les apprentis,
  d’en partager les résultats avec l’équipe pédagogique et de tracer les
  améliorations décidées et leur efficacité. Permettre également de tracer les
  contacts et actions de suivi avec l’apprenti et l’entreprise lorsque ces
  éléments s’appliquent.
Permettre une recherche et un export de preuves avec filtres par période,
  formation, cohorte, bénéficiaire et catégorie d’élément, sans exporter les
  données confidentielles hors des droits accordés.
L’archivage manuel déclenché en fin de période d’étude respecte une durée de
  conservation paramétrable par type de document. Le rappel d’archivage ne
  supprime pas automatiquement les documents et l’accès aux archives reste
  limité aux personnes habilitées.

Les rôles sont Student, Mentor, Admin (administratif) et Super Admin
(responsable pédagogique). Les droits du Student, du Mentor et de l’Admin sont
distincts et limités à leur périmètre ; le Super Admin dispose de tous les
droits. Les actions sensibles sont journalisées.

## 6. Checker automatique et intégration GitHub

### 6.1 Fonctionnement attendu

L’étudiant associe un dépôt GitHub ou soumet l’URL attendue au moyen de
   l’intégration autorisée.
Le checker d’une tâche de type exercice est lancé uniquement à la demande de
   l’étudiant depuis la plateforme.
La plateforme vérifie que le dépôt, la branche, les répertoires et les
   fichiers respectent le contrat défini pour la tâche de type exercice.
Le checker récupère une version identifiée et immuable du code (commit SHA)
   et exécute les vérifications configurées.
Les résultats sont enregistrés et présentés à l’étudiant et au mentor.

### 6.2 Contrat de dépôt

Les étudiants créent leur dépôt selon le contrat défini pour chaque tâche de
  type exercice. Chaque contrat déclare explicitement le nom ou motif accepté du
dépôt, la branche, les
chemins attendus, les noms de fichiers, les commandes d’exécution et la version
du checker. Les consignes et critères d’évaluation sont visibles avant la
soumission ; aucun exemple ni cas de test complet n’est communiqué. Le contrat
propre à chaque tâche de type exercice est versionné afin qu’une modification
ultérieure ne change pas silencieusement les critères d’une évaluation déjà
effectuée.

### 6.3 Vérifications

Selon la tâche de type exercice, le checker pourra combiner :

contrôles de structure et de nommage ;
contrôles statiques de motifs, syntaxe ou conventions ;
tests fonctionnels sur plusieurs entrées représentatives ;
cas limites et entrées invalides ;
contrôles de polyvalence afin de repérer les solutions qui ne fonctionnent que
  pour un exemple donné ;
retour détaillé indiquant le résultat de chaque test réussi, échoué ou non
  exécuté, accompagné d’indices limités sans révéler directement la
  correction.

Chaque tâche de projet porte le mode de correction défini dans le cursus :
Auto-validation
par critères automatiques, correction par un mentor ou correcteur habilité, ou
Manual Review selon une grille de critères et de points rédigée par le mentor.
Le résultat distingue les critères automatiques des appréciations humaines. Si
les deux modes d’évaluation sont combinés pour une tâche, leurs pondérations
sont définies par le mentor et totalisent 100 %. Le coefficient attribué à
chaque tâche détermine ensuite sa part dans la note globale du cursus ; les
coefficients sont normalisés à 100 % à la publication, selon les règles globales
établies par le Super Admin.

L’intégration GitHub ne demande que les permissions minimales nécessaires. Pour
récupérer le code, privilégier l’accès en lecture au contenu des dépôts
sélectionnés par l’étudiant ; aucune permission d’écriture n’est requise pour le
checker.

### 6.4 Sécurité et fiabilité

Le code étudiant est non fiable. Son analyse et son exécution devront être
isolées dans un environnement temporaire et fortement limité (réseau sortant
bloqué par défaut, durée, mémoire, CPU, stockage, accès aux fichiers et
secrets). Les jetons GitHub devront appliquer le moindre privilège, être
conservés hors du runner et ne jamais être transmis au processus exécutant le
code. Chaque résultat est associé au commit SHA, à la version de l’image
d’exécution et à la configuration de test pour assurer sa traçabilité et sa
reproductibilité. La conception technique devra définir les protections contre
les boucles infinies, accès réseau, lecture de fichiers, exécution de processus
non autorisés, dépendances malveillantes, déni de service et abus de ressources.
Le checker et le terminal Linux devront appliquer quotas, durée maximale,
limites de concurrence, nettoyage des environnements et journaux d’exécution
sans secret.

## 7. Progression et peer-to-peer

La plateforme doit afficher au minimum les projets terminés, tâches en cours,
tâches à venir et résultats des QCM et tâches d’exercice, dans le contexte
de la cohorte de l’étudiant. Les mentors doivent pouvoir consulter la
progression par cohorte et par étudiant. La progression d’un projet correspond
au nombre de ses éléments obligatoires
validés, divisé par le nombre total d’éléments obligatoires. Les QCM
obligatoires
comptent comme des tâches dans ce calcul et doivent atteindre leur critère de
validation configuré. Elle présente l’avancement
réellement effectué ; le passage de la deadline ne marque pas automatiquement le
projet comme terminé.

Le chemin obligatoire et les défis facultatifs doivent être visuellement
distincts. Lorsqu’un contenu est verrouillé, l’interface indique la date ou le
prérequis manquant. Un défi facultatif ne bloque pas le parcours requis. Les
étudiants peuvent consulter leurs réussites, les étapes franchies et
l’historique de leurs tentatives. Les badges et certificats sont souhaités, mais
leur conception et leurs critères seront définis après le lancement du socle.

Au lancement, les échanges entre étudiants se limitent aux revues de projets
peer-to-peer. Il n’y a pas de forum général ni de messagerie d’entraide. Les
revues peer-to-peer ne sont pas activées par défaut. Le mentor peut les activer
et les paramétrer dans un cursus ou un projet, en définissant leur nombre, leurs
critères, leur caractère obligatoire et leur prise en compte dans le cursus.
L’attribution est automatique lorsqu’elles sont activées et requises ; leur
réalisation est notée selon un critère binaire. Les mentors modèrent les revues
et les étudiants peuvent signaler un retour ou un comportement inapproprié. Le
Super Admin tranche les désaccords et signalements.

## 8. Exigences transverses

**Architecture maintenable :** concevoir la plateforme sous forme de modules
  clairement délimités par grands domaines fonctionnels (comptes et droits,
  cursus, cohortes et planning, évaluations, présences, administration et
  checker). Séparer les responsabilités de présentation, de règles métier,
  d’accès aux données et d’intégration avec les services externes. Les
  dépendances entre modules doivent rester explicites afin qu’une évolution
  d’une fonction ne provoque pas de régressions inutiles dans les autres.
  Documenter les conventions de structure, de nommage, de gestion des erreurs
  et les règles de contribution ; éviter les duplications de logique métier.
**Composants et règles partagés :** créer et réutiliser une bibliothèque de
  composants d’interface pour les éléments communs, notamment boutons,
  formulaires, champs, modals, tableaux, filtres, cartes, messages d’état et
  indicateurs de progression. Les composants prennent en charge les états de
  chargement, erreur, désactivation, validation et accessibilité de manière
  cohérente. Centraliser les styles, couleurs, espacements, typographies et
  règles visuelles dans un système graphique partagé. Mutualiser les règles
  métier qui doivent produire le même résultat dans les différentes
  interfaces, sans dupliquer leur implémentation.
**Évolutivité et qualité du code :** privilégier des modules lisibles,
  faiblement couplés et faciles à faire évoluer. Définir une stratégie de
  versions des interfaces entre modules et services. Fournir une documentation
  technique minimale pour l’installation, la configuration, l’architecture et
  les opérations courantes. La conception technique précisera les contrôles
  automatisés de qualité et les critères de revue du code avant intégration.
**Performance et capacité :** concevoir l’application pour des temps de réponse
  rapides et stables sur ordinateur et mobile, y compris lors des périodes de
  forte activité. Les pages et interactions courantes doivent rester réactives ;
  les traitements longs, notamment les exécutions du checker et les exports,
  s’effectuent en arrière-plan avec un état d’avancement et un résultat
  consultable sans bloquer l’interface. Le checker doit absorber plusieurs
  milliers d’exécutions par jour pour 100 à 500 étudiants, gérer les pointes de
  soumissions avec une file d’attente et des limites de concurrence, et ne pas
  dégrader les autres fonctions de la plateforme. Surveiller les temps de
  réponse, files d’attente, erreurs et ressources consommées. La conception
  technique fixera les objectifs mesurables de performance, les scénarios de
  charge, les seuils d’alerte et les stratégies de montée en charge.
Interface en français au lancement ; l’ajout d’autres langues est hors du
  périmètre de la phase pilote.
Aide en ligne consultable par recherche et catégories, avec des articles
  maintenus et datés, des liens contextuels depuis les activités et un moyen
  de contacter l’équipe ou de signaler un problème.
Interface utilisable sur ordinateur et mobile.
**Navigation et fenêtres modales :** privilégier les modals pour les actions
  courtes réalisées dans le contexte d’une liste ou d’une fiche (ajout,
  modification rapide, confirmation, consultation d’un détail), afin d’éviter
  la multiplication des pages. Garder une page dédiée pour les parcours longs,
  les formulaires complexes, les contenus riches ou les tâches qui nécessitent
  une URL partageable. Les modals doivent être accessibles au clavier,
  clairement fermables, conserver le contexte à la fermeture et s’adapter aux
  petits écrans.
Authentification sécurisée et séparation nette des droits Student, Mentor,
  Admin et Super Admin.
Toutes les fonctionnalités prévues sont accessibles selon les rôles et
  permissions définis. La plateforme ne comporte ni niveaux d’offre ni options
  payantes.
Organisation claire de l’espace administratif : les informations sont classées
  par fonction et reliées aux fiches étudiant, cohortes et formations
  concernées. La navigation, la recherche et les filtres facilitent l’accès
  aux données autorisées sans exposer les dossiers confidentiels aux autres
  rôles.
Contrôle d’accès aux données et journalisation des actions d’administration,
  notamment les changements de cohorte, calendrier, permissions et publication
  de contenus.
Protection renforcée des pièces administratives et justificatifs : accès selon
  le rôle et stockage sécurisé. La politique de confidentialité et de
  conservation définira les durées applicables et les règles de suppression.
Traçabilité des changements de contenus, des soumissions et des résultats de
  vérification.
Mise à jour en temps réel des données et vues ouvertes : une modification
  enregistrée (présence, document, calendrier, progression, correction ou
  résultat du checker) est propagée aux utilisateurs autorisés sans
  actualisation manuelle. Cible initiale : affichage dans les 5 secondes en
  fonctionnement normal. En cas de perte de connexion, signaler que les
  données peuvent être périmées et synchroniser l’affichage au retour du
  réseau.
Messages d’erreur compréhensibles et états de chargement visibles.
Tout automatisme peut être forcé manuellement par un mentor en cas de bug ou
  de blocage de la plateforme ; le forçage exige un motif et laisse une trace
  dans l’historique.
La conception technique définira la sauvegarde des contenus et données, la
  politique de conservation et la procédure de restauration.
Avant la mise en production, documenter les traitements de données, finalités,
  fondements juridiques, catégories de données, destinataires et prestataires,
  durées de conservation par catégorie, information des personnes, gestion de
  leurs droits, mesures de sécurité, sauvegardes et gestion des violations. La
  politique RGPD et la conception technique devront préciser les règles
  applicables au territoire d’exploitation ; la conservation ne peut être
  fixée globalement à la seule fin de la période d’étude.
Accessibilité : viser WCAG 2.2 niveau AA dès la conception, avec navigation
  clavier, focus visible, libellés accessibles, contrastes suffisants et
  compatibilité avec les lecteurs d’écran. Vérifier les obligations légales
  applicables à l’organisme avant lancement et, si le RGAA s’applique, prévoir
  son évaluation formelle et les informations publiques requises. La
  conformité WCAG visée ne vaut pas automatiquement conformité réglementaire
  RGAA.

## 9. Périmètre de la phase pilote et feuille de route

Le périmètre retenu pour la première mise en production est un cursus complet,
organisé en projets et tâches, sur une cohorte pilote :

comptes Student, Mentor, Admin et Super Admin avec droits distincts ;
gestion des campus et rattachement des cohortes ;
création de cohortes, inscription des étudiants et association des mentors ;
gestion des documents administratifs demandés, de leur dépôt et de leur
   statut ;
saisie et consultation des présences, retards et absences par séance et par
   cohorte ;
création de cursus organisés en projets et tâches par un mentor, avec les quiz,
   exercices et entretiens blancs prévus dans les tâches ;
calendrier par cohorte, avec publication programmée et verrouillage avant
   ouverture ;
progression visible par étudiant et par cohorte ;
association d’un dépôt GitHub à une tâche de type exercice ;
checker initial limité à un langage/environnement convenu, avec contrôle de
    structure et tests fonctionnels isolés ;
affichage des résultats et retours au student et au mentor ;
émargements automatiques matin et après-midi par cohorte, avec jours et
    modalités (présentiel/distanciel) configurables, preuves associées et
    tolérance de 3 minutes ;
réunions journalières par cohorte avec création ou association d’un lien
    Google Meet ;
suivi des preuves qualité, appréciations, difficultés et réclamations, avec
    traitement tracé et export filtré pour les contrôles qualité de
    l’organisme ;
transfert de cohorte avec conservation de la progression et des résultats
    des activités correspondantes.

La possibilité d’activer les revues peer-to-peer de projets décrites dans ce
cahier fait partie du lancement ; leur utilisation dépend de la configuration du
mentor pour chaque projet ou cursus. Les fonctions peer-to-peer plus élaborées,
les
badges/certificats, les notifications multicanales et les analytics détaillés
peuvent être planifiés après validation du socle. Le terminal Linux intégré fait
partie du lancement.

**Phasage de livraison validé :** la première mise en production doit permettre
un parcours complet sur une cohorte pilote, tout en reposant dès le départ sur
un modèle de données compatible avec plusieurs campus et cohortes. Elle comprend
les rôles et permissions, la création de cursus par les mentors, les projets
et tâches, dont les quiz, exercices et entretiens blancs prévus au cursus, la
progression et les règles de notation, un checker GitHub pour la première tâche
pilote de type exercice, le
terminal Linux isolé, les présences et documents administratifs essentiels, les
preuves qualité de base, les exports PDF requis et les revues peer-to-peer
lorsqu’un cursus les prévoit. Le lien Google Meet est associé manuellement dans
cette première phase ; la création et la synchronisation automatisées via Google
Calendar/Meet, les badges, notifications multicanales et analyses avancées sont
réservés à une phase ultérieure. Les jalons, délais et critères précis d’entrée
en production seront établis dans le plan de réalisation.

## 10. Critères d’acceptation initiaux

Un Admin peut créer des cohortes et y inscrire des étudiants ; les mentors
  explicitement autorisés peuvent aussi inscrire des étudiants dans leurs
  cohortes et gérer leur planning.
Un Admin peut créer et gérer des campus, puis y rattacher les cohortes
  concernées.
Un Admin peut créer, inviter, modifier et désactiver un compte étudiant ; un
  étudiant ne peut pas créer un compte ou modifier lui-même ses droits et son
  inscription.
Un mentor autorisé peut créer un cursus en brouillon, y ajouter des projets,
  définir et ordonner les tâches de chaque projet, puis le prévisualiser avant
  publication.
Un mentor peut tester comme un étudiant un cursus qu’il a lui-même créé,
  notamment réaliser ses tâches, essayer les quiz et exercices et vérifier les
  scores, échéances et règles de progression dans un environnement de test
isolé.
Il peut réinitialiser les validations, la progression, les scores, les
tentatives
  de quiz et les résultats du checker dans l’environnement de test, pour tout le
  cursus ou uniquement pour un projet ou une tâche sélectionnée. La
réinitialisation
  de test est historisée. Il ne peut pas tester ni
réinitialiser
  les données de test d’un cursus appartenant à un autre mentor. Aucune
opération
  de test ou de réinitialisation ne modifie les données réelles des étudiants.
Pour chaque tâche d’un cursus, le mentor peut choisir Auto-validation,
  Correcteur ou Manual Review. Il peut aussi ajouter un QCM directement à un
  projet ; ce QCM compte comme une tâche notée dans le score et la progression
  du projet et reçoit son propre coefficient. En Manual Review, il définit les
  critères et les points avant publication. Les coefficients des tâches notées
  et des QCM sont configurés dans le cursus et normalisés à 100 %.
L’auteur ne peut pas valider lui-même un cursus, un projet ou une tâche qu’il a
  créé. Un autre mentor doit tester la version soumise en mode étudiant puis la
  valider, ou le Super Admin peut effectuer ce test et cette validation. Seul un
  contenu approuvé peut être publié, sauf si le Super Admin force la publication
  sans test préalable ; cette action est journalisée.
Un autre mentor peut tester en mode étudiant une version soumise pour
  validation, sans modifier le contenu ni les données de test de son auteur.
Le mentor auteur ne peut pas approuver sa propre version ; l’approbation
requiert
  le test et la validation d’un autre mentor ou du Super Admin.
Le Super Admin peut forcer la publication d’un cursus sans test préalable ; la
  publication forcée est enregistrée dans l’historique.
Un cursus publié peut être affecté à plusieurs cohortes avec des calendriers
  indépendants.
La modification d’un cursus publié crée une nouvelle version et ne change pas
  le contenu suivi par une cohorte sans décision explicite d’un rôle autorisé.
Le mentor peut modifier l’ordre des projets dans le cursus et l’ordre des
  tâches et QCM dans chaque projet ; la modification suit le versionnement et le
  circuit de validation des contenus.
Un Admin ou mentor autorisé peut attribuer, dans le planning d’une cohorte, une
  date d’ouverture et une date de fin prévue à chaque projet, tâche et QCM.
Deux cohortes suivant le même cursus peuvent avoir des dates différentes.
La fin prévue déclenche la pénalité de retard sans fermer automatiquement le
  contenu ; les règles de fermeture de la période du cursus restent applicables.
Le planning peut être consulté en calendrier, Gantt ou chronologie. Un
  recalcul montre les changements proposés et ne remplace pas des dates
  modifiées manuellement sans confirmation.
Un mentor peut programmer le même projet à des dates différentes pour deux
  cohortes.
Un étudiant ne peut pas ouvrir un projet ou une tâche avant la date prévue pour
  sa cohorte et peut y accéder après celle-ci.
Modifier le calendrier d’une cohorte ne modifie pas celui des autres cohortes.
Un Admin autorisé peut associer un même cursus à plusieurs cohortes avec des
  dates indépendantes pour chacune.
Lors d’un transfert, les activités terminées et les résultats acquis de
  l’étudiant sont conservés pour les activités correspondantes dans la cohorte
  d’arrivée. Les activités sans équivalent sont soumises au Super Admin pour
  décision, et le transfert ainsi que ses effets sont historisés.
Lors d’un redoublement, seuls les scores et validations du trimestre redoublé
  sont réinitialisés pour le nouveau suivi ; les résultats des autres
  trimestres restent inchangés et l’historique du trimestre antérieur reste
  consultable par les rôles autorisés.
Un Admin ou mentor explicitement autorisé peut générer le calendrier d’une
  cohorte à partir d’une date de début, d’une durée, des jours de formation
  hebdomadaires et des jours fériés configurés ; les week-ends, jours fériés
  officiels et fermetures du campus ne reçoivent pas de journée de formation.
L’administration peut corriger pour une cohorte les journées générées et leur
  affectation école ou entreprise ; cette affectation est commune à la
  cohorte. Les journées excluent les week-ends, les jours fériés officiels et
  les fermetures du campus.
Le lieu prévu (école ou entreprise) est affiché séparément du statut
  d’émargement et ne marque pas automatiquement l’étudiant présent ou absent.
Un Admin peut rechercher et filtrer les cohortes selon leur statut et
  consulter les cursus qui leur sont associés.
L’Admin peut consulter les dossiers administratifs des étudiants ; le Super
  Admin dispose aussi de cet accès complet. Chaque étudiant peut uniquement
  consulter ses propres documents, et les mentors n’y ont pas accès.
Un Admin ne peut pas accéder à l’espace pédagogique des mentors ni aux
  brouillons, tentatives de quiz, soumissions détaillées ou feedbacks
  pédagogiques ; le Super Admin peut accéder à tous ces espaces et éléments.
Un utilisateur Admin ne peut consulter le relevé de notes qu’en lecture seule,
  après la clôture de toutes les échéances du cursus et sa validation finale
  par un mentor ou le Super Admin ; le Super Admin conserve un accès complet
  aux résultats et à leur gestion.
Toute modification d’un résultat après validation est historisée et nécessite
  une nouvelle validation avant mise à jour du relevé accessible à
  l’administration.
Les contenus peuvent être réutilisés dans plusieurs cursus sans dupliquer
  leur définition ni confondre leur calendrier de cohorte.
Un Admin peut configurer un document requis, examiner les pièces déposées par
  un étudiant, changer leur statut et, si nécessaire, demander un complément
  avec un motif.
Un rôle administratif habilité peut importer un document et le retrouver dans
  la fiche de l’étudiant concerné, classé selon son type.
À la fin de la période d’étude d’un étudiant, l’administration reçoit un
  rappel pour archiver manuellement son dossier administratif.
Un mentor autorisé peut ajouter un feedback interne au dossier d’un étudiant
  en choisissant une étiquette prédéfinie ou en rédigeant une note libre ; le
  feedback indique son auteur, sa date et sa cohorte, et n’est pas visible par
  l’étudiant.
Les feedbacks internes sont invisibles aux étudiants et leurs modifications
  conservent la version antérieure, l’auteur et la date dans l’historique.
L’Admin et le Super Admin peuvent sélectionner un étudiant, prévisualiser et
  générer un export PDF à partir des modèles préconfigurés.
Les exports PDF standards excluent les documents administratifs,
  justificatifs, feedbacks internes et autres champs confidentiels ; seuls les
  champs prévus pour le type de document sont inclus.
Une personne habilitée peut retrouver et exporter les éléments de preuve de
  son périmètre : l’Admin pour les pièces administratives et résultats finaux
  autorisés, les mentors pour les preuves pédagogiques de leurs cohortes, et
  le Super Admin pour l’ensemble, avec dates, statuts et historique de
  modification.
Une difficulté ou réclamation enregistrée possède un responsable, un état de
  traitement, une réponse ou résolution et, si nécessaire, une action
  d’amélioration associée.
L’archivage en fin de période d’étude déclenche un rappel à l’administration
  sans supprimer automatiquement les documents.
Un étudiant peut consulter le statut de ses documents et déposer une pièce
  demandée sans accéder aux dossiers des autres étudiants.
Un quiz configuré avec cette règle applique la pénalité annoncée au score
  lorsqu’une sortie de fenêtre est détectée, et enregistre l’événement dans
  l’historique de tentative.
Les scores des quiz contribuent au score global du cursus ; le seuil de
  réussite de 80 % est évalué sur l’ensemble du cursus, pas sur chaque quiz
  isolément.
Un étudiant ne peut effectuer chaque quiz qu’une seule fois par défaut et voit
  le score et la correction à la fin ; un mentor peut autoriser plusieurs
  tentatives supplémentaires, chacune avec historique.
Lorsqu’un quiz comporte plusieurs tentatives, la dernière tentative détermine
  le score retenu.
Un mentor peut fixer une durée maximale par quiz ; à l’échéance, les réponses
  enregistrées sont soumises automatiquement.
Un mentor peut ajouter directement un QCM à un projet sans créer de tâche
  séparée. Le QCM est compté comme une tâche notée pour le score et la
  progression du projet, et son coefficient est configurable dans le cursus.
Un QCM à réponses multiples applique le calcul partiel validé : score maximal
  × (bonnes options sélectionnées / bonnes options attendues) × (bonnes
  options sélectionnées / total d’options sélectionnées), avec zéro si aucune
  option n’est sélectionnée.
Le taux de pénalité de sortie d’écran est paramétrable par quiz et calculé en
  points par minute.
En cas de problème technique pendant un quiz, le mentor peut annuler la
  pénalité et, séparément, autoriser une tentative supplémentaire ; les deux
  actions sont tracées.
Un rôle habilité peut enregistrer la présence, le retard ou l’absence d’un
  étudiant pour une séance. Après clôture, l’Admin ou un mentor habilité peut
  corriger le statut avec un motif obligatoire et une trace de l’action.
Un mentor peut programmer pour chaque cohorte un quiz obligatoire le vendredi
  sur les concepts de la semaine, avec une heure d’ouverture précise. Pour les
  étudiants connectés, le quiz s’ouvre automatiquement à cette heure ; il est
  présenté à la prochaine connexion des étudiants absents et bloque la poursuite
  du cursus jusqu’à sa soumission.
Pour chaque cohorte, un Admin ou mentor autorisé peut configurer les jours de
  semaine et heures des émargements du matin et de l’après-midi.
Aux horaires configurés, la plateforme affiche une demande d’émargement dans
  son interface aux étudiants concernés ; ils peuvent répondre pendant la
  période de disponibilité définie et voient un accusé de prise en compte.
Le mode présentiel ou à distance est conservé par séance et la preuve de
  présence est adaptée ; en formation à distance, la plateforme rattache les
  traces d’activité et de progression pertinentes.
Un étudiant qui n’a pas effectué l’émargement du matin est marqué absent pour
  la matinée et ne peut pas accéder au cursus jusqu’à régularisation par
  l’administration ; la demande d’émargement de l’après-midi reste accessible.
Une réponse reçue dans les 3 minutes suivant l’heure prévue est enregistrée
  comme à l’heure ; une réponse ultérieure reçue avant la clôture est
  enregistrée comme en retard.
Une réponse d’émargement et toute correction autorisée sont historisées et
  visibles en temps réel par les rôles habilités.
Aucun émargement n’est demandé les jours fériés configurés ; la deadline d’un
  projet est décalée d’un jour ouvré par jour férié compris entre son
  ouverture et sa deadline initiale.
En phase pilote, un mentor ou Admin autorisé peut associer manuellement un
  lien Google Meet à chaque séance ; la création et synchronisation
  automatisées Google Calendar/Meet sont prévues dans une phase ultérieure.
Les étudiants de la cohorte peuvent retrouver le lien de la séance dans leur
  calendrier ou leur espace du cursus, selon les droits d’accès définis.
Pour chaque rituel Meet obligatoire, la plateforme conserve par étudiant le
  statut présent, en retard ou absent, les heures d’arrivée et de départ, la
  durée de participation, les départs anticipés et interruptions, ainsi que
  les périodes caméra désactivée lorsque cette donnée est disponible. En phase
  pilote, le mentor peut saisir ces informations manuellement ; toute
  correction par l’Admin ou un mentor habilité exige un motif et laisse une
  trace historisée. L’import automatique ultérieur ne porte que sur les données
  exposées par Google Meet. Une caméra désactivée est un indicateur distinct et
  ne crée pas automatiquement un statut d’absence. La présence à une réunion
  Meet ne modifie pas automatiquement le statut d’émargement dans la plateforme.
Un étudiant autorisé peut consulter son propre historique de présence ; les
  vues par cohorte ne sont accessibles qu’aux rôles habilités.
Après enregistrement d’une présence, d’une correction ou d’un changement de
  statut d’un document, les utilisateurs autorisés qui consultent la donnée
  voient la mise à jour sans recharger la page, dans un délai maximal de 5
  secondes en fonctionnement normal.
Une mise à jour de progression ou de résultat du checker se reflète dans les
  vues concernées dans le même délai cible, avec un état visible lorsque le
  traitement est encore en cours.
En cas de perte de connexion, l’interface indique que les données affichées
  peuvent être périmées et se resynchronise au retour du réseau.
Un mentor peut publier une tâche de type exercice avec un contrat de dépôt
  explicite.
Un étudiant peut soumettre un dépôt GitHub conforme et obtenir un résultat
  associé à cette soumission.
Toute activité notée soumise après l’échéance reçoit 65 % du score brut
  obtenu, selon le coefficient 0,65 ; l’étudiant peut consulter le score brut,
  la pénalité appliquée et le résultat final. L’Admin ne peut pas modifier
  cette pénalité sur les activités pédagogiques ; les exceptions relèvent du
  mentor ou du Super Admin.
Les scores de toutes les tâches notées et des QCM ajoutés directement aux
  projets contribuent au score global pondéré du cursus. Les tâches et QCM
  obligatoires jamais remis à la fin de la période comptent pour zéro. Le seuil
  de réussite de 80 % est évalué sur le cursus entier après pénalités.
Chaque tâche de projet utilise le mode de correction choisi par le mentor
  (Auto-validation, Correcteur ou Manual Review). Une grille Manual Review
  contient les critères et points définis avant publication. Si une tâche
  combine correction automatique et humaine, les pondérations totalisent 100 %
  ; les coefficients des tâches notées et des QCM, configurés dans le cursus,
  déterminent le score global et sont normalisés à 100 %.
Un étudiant peut soumettre une tâche de type exercice au checker autant de fois
  qu’il le souhaite jusqu’à l’obtention de 100 % au score brut du checker,
  moment où la tâche est clôturée. Le score final de cette soumission tient
compte de
  la pénalité de retard.
Avant cette clôture, le score retenu est celui de la dernière soumission ; le
  coefficient de retard applicable est déterminé à partir de l’horodatage de
  cette soumission.
Une structure de dépôt incorrecte produit un retour compréhensible sans lancer
  les tests du code.
Les tests couvrent plusieurs cas normaux et limites définis pour la tâche de
  type exercice.
  Après leur exécution, l’étudiant voit le résultat de chaque test accompagné
  d’indices limités, sans exemple ni cas de test complet révélé avant la
  soumission.
Le code soumis est exécuté de manière isolée et les résultats sont
  consultables par les rôles autorisés.
En cas de bug ou de blocage de la plateforme, un mentor peut forcer
  manuellement un automatisme en enregistrant un motif et une trace de
  l’intervention.
La progression affichée correspond aux règles de validation définies pour le
  parcours.
Un étudiant peut distinguer les projets obligatoires des défis facultatifs ;
  un défi facultatif non commencé ne bloque pas la suite du cursus.
Tout contenu verrouillé indique à l’étudiant la date ou le prérequis
  nécessaire pour y accéder.
Le mentor peut activer et paramétrer les revues peer-to-peer par cursus ou
  projet ; quand elles sont requises, elles sont attribuées automatiquement,
  leur réalisation peut être notée selon un critère binaire, les mentors les
  modèrent et le Super Admin tranche les désaccords.
Viser WCAG 2.2 niveau AA et vérifier si les obligations RGAA s’appliquent à
  l’organisme ; le cas échéant, évaluer la conformité selon les exigences
  applicables avant mise en production.

## 11. État des arbitrages

Les arbitrages fonctionnels ont été confirmés et intégrés aux sections
correspondantes. Les éléments qui dépendent de la première tâche pilote ou de la
conception technique sont listés en section 12 et ne bloquent pas le cadrage
fonctionnel.

## 12. Prochaines étapes

Détailler les livrables, jalons et critères d’entrée en production de la
   phase pilote retenue.
Décrire un parcours d’usage complet pour l’étudiant et le mentor, dans la
   structure cursus → projets → tâches.
Définir une première tâche pilote de type exercice avec son dépôt modèle, son
   contrat de fichiers (noms du dépôt, dossiers et fichiers), ses cas de test
   et les langages/environnements du lancement.
Transformer les règles de gestion des cohortes, de progression, de calendrier
   et de peer-to-peer en scénarios et critères de réalisation.
Définir les cibles de disponibilité, sauvegarde, confidentialité,
   conservation et la politique RGPD.
Choisir l’architecture d’exécution isolée du checker et du terminal Linux,
   leurs limites de ressources et les mesures de sécurité avant tout
   lancement de code étudiant.
Transformer les besoins validés en maquettes, modèle de données, architecture
   et backlog priorisé.

Les exigences de capacité, disponibilité, restauration et sécurité détaillées
seront fixées durant la conception technique, en tenant compte de la cible de
100 à 500 étudiants et de plusieurs milliers d’exécutions du checker par jour.

## 13. Références officielles de cadrage réglementaire et technique

Sources vérifiées le 26 novembre 2026. Les règles applicables devront être
revérifiées au moment de la conception et du lancement.

[Ministère du Travail, guide de lecture Qualiopi, version de novembre
2026](https://travail-emploi.gouv.fr/sites/travail-emploi/files/2026-10/Guide%20lecture%20Qualiopi_novembre2026.pdf)
  ; le guide détaille les indicateurs et les éléments de preuve attendus selon
  la catégorie et le contexte de l’action.
[Ministère du Travail, Qualiopi, indicateur 19 sur les ressources et la
  formation à
distance](https://travail-emploi.gouv.fr/sites/travail-emploi/files/2026-10/Guide%20lecture%20Qualiopi_novembre2026.pdf)
  ; précise notamment le suivi effectif des activités à distance, la
  traçabilité de l’accompagnement et le suivi de l’assiduité et de la
progression.
[Code du travail, article R.
6313-3](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038014103/2026-10-31)
  ; la réalisation de l’action de formation doit être justifiée par tout
  élément probant.
[Code du travail, article D.
6313-3-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000038022323/2026-07-07)
  ; encadre les éléments constitutifs de la formation mise en œuvre en tout ou
  partie à distance, dont l’assistance et les évaluations.
[Code du travail, article L.
6313-1](https://www.legifrance.gouv.fr/codes/id/LEGIARTI000006904130/2026-08-08)
  ; les catégories légales comprennent notamment les actions de formation, les
  bilans de compétences, la VAE et l’apprentissage. Une formation préparant à
  une certification n’est pas une catégorie légale autonome dans cette liste.
[Code du travail, article L.
  6316-1](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000048600506/)
  ; l’obligation de certification qualité dépend notamment des financements
  visés par cet article, à vérifier selon le mode de financement et la
  situation de l’organisme.
[CNIL, les premières étapes
  RGPD](https://www.cnil.fr/fr/passer-laction/rgpd-les-premieres-etapes) ;
  registre, minimisation, habilitations, durées de conservation, information
  des personnes, exercice des droits et sécurité.
[RGAA, rappel du champ
d’application](https://accessibilite.numerique.gouv.fr/obligations/champ-application/)
  ; l’obligation dépend notamment du statut et de la situation de l’organisme,
  elle ne s’applique pas automatiquement à toute plateforme privée.
[GitHub Docs, choix des permissions d’une GitHub
App](https://docs.github.com/en/apps/creating-github-apps/registering-a-github-app/choosing-permissions-for-a-github-app)
  ; choisir les permissions minimales requises.
[MDN, API Page
Visibility](https://developer.mozilla.org/en-US/docs/Web/API/Page_Visibility_API)
  ; le navigateur peut signaler qu’une page passe en arrière-plan ou qu’une
  fenêtre est minimisée, mais ce signal ne mesure pas l’attention effective de
  l’étudiant.
[MDN, événement
pointerleave](https://developer.mozilla.org/en-US/docs/Web/API/Element/pointerleave_event)
  ; un navigateur peut signaler que le pointeur quitte une zone de contenu,
  sans que cela indique nécessairement une sortie volontaire.
