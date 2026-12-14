# Fiche directrice du projet fil rouge

**Groupe :** _(nom du groupe)_
**Membres :** _(prénoms et noms)_
**Dépôt Git :** _(adresse, à partir du 05/01)_
**Dernière mise à jour :** _(date)_

---

## 0. Mode d'emploi

Pendant toute la formation, le groupe développe **un seul projet d'intelligence artificielle**, qu'il choisit. Ce projet constitue le support de preuve des compétences du titre devant le jury de certification.

Cette fiche est le document de pilotage du groupe : elle rassemble les étapes, l'état d'avancement et la preuve de chaque compétence.

- **Elle se remplit partie par partie**, au rythme des modules. Les termes techniques sont définis dans le [glossaire](../competences/competences_RNCP38603.md#glossaire).
- **Elle est mise à jour à chaque séance de projet** et présentée au formateur présent.
- **Elle est versionnée dans le dépôt Git du groupe**, créé au premier TP (05/01).

**Trois règles :**

1. **Les données d'abord.** Aucun projet ne démarre sans données réelles, gratuites, utilisables légalement et assez riches pour toutes les étapes.
2. **Chaque compétence a sa preuve.** Pour chacune, le groupe peut montrer où elle apparaît dans le projet.
3. **Un incrément fonctionnel par séance.** Chaque séance de projet se termine par un livrable exécutable, versionné dans le dépôt.

**Projet, compréhension, facultatif.** En tête de chaque TP, la ligne « Dans le projet » indique ce qui reste dans la version présentée au jury.

- **Projet :** le travail reste dans le dépôt et dans l'application. Il sert de preuve à une compétence ou de base aux TP suivants.
- **Compréhension :** l'étape fait découvrir une technique à la main, puis un TP suivant la remplace dans le projet. Elle reste obligatoire. Son code est rangé dans le dossier `apprentissage/` du dépôt : `src/` ne l'importe jamais, et il n'entre ni dans l'application ni dans la chaîne d'intégration continue. Le jury peut ainsi vérifier que chaque membre du groupe sait aussi le faire à la main.
- **Facultatif :** aucune compétence du titre ne l'exige. Les groupes en avance le réalisent ; les autres utilisent la séance pour terminer les TP précédents.

---

## 1. Cadrage du projet (du 01/12 au 15/12)

Le déroulé, séance par séance, figure dans le [TP 0](tp/tp_00_cadrage_projet.md). Cette partie reçoit les réponses du groupe.

**Séance 1 — Domaines d'intérêt**

> _Réponse_
> Ce domaine d’intérêt recoupe la santé publique, la sécurité des usagers et la protection de l’environnement

**Séance 2 — Veille : usages réels de l'IA dans ces domaines** (fonction, utilisateurs, sources)

> _Relevé de veille_

**Séance 3 — Ce qui réunit le groupe**

> _Réponse_

**Séance 4 — Problèmes envisagés** (qui les rencontre, ce qu'un système d'IA pourrait appuyer)

> _Pistes_

Problèmes à solutionner :  
  - Baignade autorisée selon qualité de l'eau
  - Risque cutanée pour les personnes sensibles
  - Impact environnemental de la pollution

Qui le rencontre :  
  - Touristes
  - Baigneurs 
  - Sports en mer
  - Pouvoirs publiques (recherche, impact de politique environnementale)

Tâche de l'IA :  
  - Analyser les taux de différents irritants/polluants et certaines algues selon les relevés publiques
  - Analyser la couleur des bords des images satellites  (pollution et/ou présence de baïnes)
  - Utiliser les précédentes données pour prédire la futures interdiction selon ce qui avait déjà été décidé  

**Séances 5 et 6 — Sources de données et sujet retenu** (les sources figurent aussi dans le tableau de la partie 2)

> _Les sources, avec leurs liens, et le projet en deux phrases_
> Copernicus Data Space Ecosystem (compte créé avec token)
> Quadrige (GraphQL)
> Surval (CSV)

**Séance 7 — Périmètre du projet**

- Qui utilise le système, et comment
  Touristes, surveillance de baignade, service public
- Ce que le système prédit ou reconnaît
  Niveau de toxicité (biologique ou polluant) associé à la couleur de l'eau
- Ce qui reste hors du périmètre
  Présence de prédateurs

> _Réponses_


**Séance 8 — Retours de la présentation**

> _Corrections apportées_

### Deux exemples de projets

Deux exemples donnent l'ampleur attendue. Chacun couvre l'ensemble des compétences de la certification, avec des données réelles et volumineuses. Ils servent de repère et non de modèle à reproduire.

**Exemple 1 — Collections des musées de Paris**

| Étape | Ce qu'on y fait |
|---|---|
| Données | Les données viennent des [collections de Paris Musées](https://www.parismuseescollections.paris.fr) : les fiches de plus de 400 000 œuvres des musées de la Ville de Paris (technique, date, dimensions, sujet, artiste, musée) et plus de 150 000 images d'œuvres du domaine public, en licence CC0. Elles sont complétées par les artistes de [Wikidata](https://www.wikidata.org) (dates, nationalité, mouvement ; licence CC0). |
| Apprentissage automatique (machine learning) | Estimer la date d'une œuvre à partir de sa fiche (technique, dimensions, sujet, artiste) ; regrouper les œuvres qui se ressemblent ; recommander à un visiteur des œuvres proches de celles qu'il a aimées. |
| Apprentissage profond (deep learning) | Reconnaître la technique d'une œuvre sur son image (peinture, dessin, estampe, photographie). |
| Application | Un site où l'on dépose la photo d'une œuvre : il en donne la technique et une date estimée, puis propose des œuvres proches à voir dans les musées de la Ville. |
| Données personnelles | Les fiches nomment parfois des donateurs encore vivants, et les œuvres aimées par un visiteur révèlent ses goûts : ces données sont réduites au strict nécessaire. |

**Exemple 2 — Identification d'espèces**

| Étape | Ce qu'on y fait |
|---|---|
| Données | Les données viennent des observations de plantes et d'animaux de [GBIF](https://www.gbif.org) et des photos d'[iNaturalist](https://registry.opendata.aws/inaturalist-open-data/) (licences Creative Commons ou domaine public selon l'image), complétées par les données météo de Météo-France ([data.gouv.fr](https://www.data.gouv.fr), Licence Ouverte). |
| Apprentissage automatique | Prévoir le nombre d'observations d'une espèce selon la saison et la météo ; regrouper les espèces qui partagent les mêmes milieux. |
| Apprentissage profond | Reconnaître une espèce sur une photo. |
| Application | Un site où l'on dépose une photo : il donne l'espèce et les endroits où l'observer. |
| Données personnelles | Les observations géolocalisent leurs auteurs : la précision doit être dégradée. |

---

## 2. Contrôle des données

Cette liste est passée en revue pendant le cadrage (TP 0). Un projet dont les données ne satisfont pas ces critères change de données.

- [ ] **Données réelles**, ni synthétiques ni prénettoyées.
- [ ] **Accès gratuit** au téléchargement.
- [ ] **Licence acceptée** (tableau du [TP 0](tp/tp_00_cadrage_projet.md), séance 6) : Licence Ouverte, CC0, CC BY, ODbL ou CC BY-SA. Une licence non commerciale ou « pédagogique » se valide avec le formateur. Une source sans licence, ou qui interdit la modification (ND) ou l'affichage public, est refusée.
- [ ] **Volume suffisant** : plusieurs dizaines de milliers de lignes au moins, et plusieurs milliers d'images.
- [ ] **Variable cible** identifiée et bien renseignée (prix, note, catégorie…).
- [ ] **Données image** en plus des données tabulaires : le réseau de neurones du TP 15 est entraîné sur ces images.
- [ ] **Deuxième source** complémentaire disponible.
- [ ] **Résultats publiés** sur ce type de données (articles, démonstrations, publications) attestant de leur exploitabilité.

**Sources de données :**

| Source | Lien | Licence | Ce qu'elle contient | Taille |
|---|---|---|---|---|
| _Source 1_ | | | | |
| _Source 2_ | | | | |

**Projet validé le** _(date)_ **par** _(formateur)_.

---

## 3. Étapes du projet

Chaque séance de projet applique le module qui la précède. Les codes (C1.1, C2.3…) renvoient au [document des compétences](../competences/competences_RNCP38603.md).

| TP | Date | Format | Livrable | Compétences | Fait |
|---|---|---|---|---|---|
| [0](tp/tp_00_cadrage_projet.md) | 01/12 → 15/12 | Huit heures en fin de journée | Projet cadré, sources de données qualifiées (partie 1) | C3.1 | [ ] |
| [1](tp/tp_01_demarrage_projet.md) | 05/01 | Journée | Dépôt Git créé ; données récupérées et analysées (structure, qualité, variable cible) | C2.2 | [ ] |
| [2](tp/tp_02_git_flow.md) | 07/01 | Demi-journée | Flux de travail Git : `main` protégée, `develop`, demandes de fusion (pull requests) relues, conventions | — | [ ] |
| [3](tp/tp_03_base_de_donnees.md) | 12/01 | Demi-journée | Base de données : schéma, DDL, chargement, requêtes de contrôle | C1.2 | [ ] |
| [4](tp/tp_04_parties_prenantes.md) | 19/01 | Demi-journée | Commanditaire, parties prenantes, profils types d'utilisateur (personas), trame d'entretien | C1.1 | [ ] |
| [5](tp/tp_05_existant_et_faisabilite.md) | 21/01 | Demi-journée | Étude comparative (benchmark), proposition de valeur, ressources, faisabilité | C2.1, C3.1 | [ ] |
| [6](tp/tp_06_cahier_des_charges.md) | 27/01 | Demi-journée | Cahier des charges d'une page : besoin, livrables, KPI, coûts et gains, risques, impacts | C1.1, C4.1 | [ ] |
| [7](tp/tp_07_planning_et_collecte.md) | 04/02 | Journée | Carnet de produit (backlog), planification, outil de suivi ; script de collecte, licence et RGPD | C6.5, C7.5, C2.2 | [ ] |
| [8](tp/tp_08_nettoyage_et_exploration.md) | 11/02 | Demi-journée | Module de nettoyage mesuré ; analyse exploratoire graphique | C3.2, C5.2 | [ ] |
| [9](tp/tp_09_analyse_statistique.md) | 16/02 | Demi-journée | Analyse statistique, réduction de dimension, graphiques de restitution | C6.2, C4.2, C5.2 | [ ] |
| [10](tp/tp_10_pipeline_donnees.md) | 18/02 | Demi-journée | Chaîne de traitement (pipeline) des données en une commande, export de modélisation | C2.2, C3.2, C1.2 | [ ] |
| [11](tp/tp_11_premier_modele.md) | 25/02 | Journée | Partition, modèle de référence (baseline), premier modèle en chaîne de traitement scikit-learn | C1.3, C4.3 | [ ] |
| [12](tp/tp_12_mesurer_les_modeles.md) | 03/03 | Demi-journée | Métriques justifiées, deuxième modèle, comparaison, analyse d'erreurs | C3.3 | [ ] |
| [13](tp/tp_13_meilleur_modele.md) | 08/03 | Demi-journée | Méthode d'ensemble, validation croisée, hyperparamètres, sélection documentée | C2.3, C5.3, C6.3, C7.3 | [ ] |
| [14](tp/tp_14_regroupements_et_rapport.md) | 11/03 | Journée | Segmentation interprétée ; rapport d'étonnement du bloc 3 | C7.2, C8.2, bloc 3 | [ ] |
| [15](tp/tp_15_reseau_de_neurones.md) | 22/03 | Journée | Réseau de référence, apprentissage par transfert (transfer learning), amélioration mesurée ; rapport d'étonnement du bloc 4 | C1.4, C2.4, C3.4 | [ ] |
| [16](tp/tp_16_premier_assistant.md) | 30/03 | Journée | Assistant cadré, consigne système (prompt système), deux outils sur le projet ; assistant écrit à la main (compréhension) | — | [ ] |
| [17](tp/tp_17_rag.md) | 05/04 | Journée | Corpus, index, chaîne RAG avec sources, évaluation | — | [ ] |
| [18](tp/tp_18_orchestration.md) | 07/04 | Demi-journée | Assistant du projet : trois outils, multi-tours, journalisation | — | [ ] |
| [19](tp/tp_19_garde_fous.md) | 12/04 | Demi-journée | Consigne système définitive, tests adverses automatisés, décision sur l'ajustement fin (fine-tuning) | C5.5 | [ ] |
| [20](tp/tp_20_api.md) | 14/04 | Demi-journée | API REST documentée et testée | C1.5 | [ ] |
| [21](tp/tp_21_application.md) | 22/04 | Journée | Application cliente de l'API, test utilisateur | C1.5 | [ ] |
| [22](tp/tp_22_docker.md) | 03/05 | Journée | Conteneurisation : images, Compose, configuration par environnement | — | [ ] |
| [23](tp/tp_23_ci_cd.md) | 04/05 | Journée | CI/CD : lint et tests bloquants, publication des images | — | [ ] |
| [24](tp/tp_24_conformite.md) | 05/05 | Journée | Dossier de conformité : RGPD, RGAA, AI Act, sécurité | C4.5, C5.5 | [ ] |
| [25](tp/tp_25_mise_en_ligne.md) | 12/05 | Journée | Production cloud en HTTPS, déploiement continu | C2.5 | [ ] |
| [26](tp/tp_26_monitoring.md) | 18/05 | Journée, facultatif | Supervision : santé, journaux, tableau de bord, suivi des modèles ; sinon, rattrapage des TP précédents | — | [ ] |
| [27](tp/tp_27_biais_et_limites.md) | 24/05 | Journée (module 9.2) | Biais par segment, explicabilité, empreinte, note sur les limites | C4.1, C5.5 | [ ] |
| [28](tp/tp_28_documentation.md) | 25/05 | Journée (module 9.2) | Documentation finale, revue croisée, `v1.0` | Toutes | [ ] |
| [29](tp/tp_29_demonstration.md) | 26/05 | Journée (module 9.2) | Soutenance préparée : support, démonstration, plan de secours, répétition | Toutes | [ ] |
| [30](tp/tp_30_soutenance_blanche.md) | 27/05 | Journée (module 9.2) | Soutenance blanche, retours écrits, `v1.1-blanche` | Toutes | [ ] |
| [31](tp/tp_31_dossiers_certification.md) | 12/07 | Journée | Dossiers de certification par bloc, apport du stage, `v1.2` | Toutes | [ ] |
| [32](tp/tp_32_repetition_generale.md) | 13/07 | Journée | Répétition générale, logistique, `v1.3-certification` | Toutes | [ ] |

Ce calendrier peut être ajusté selon l'avancement ; chaque compétence doit être couverte avant la fin du mois de mai.

La mission en entreprise, son rapport et sa soutenance constituent une épreuve distincte du projet fil rouge, organisée par le centre de formation ; le stage de six semaines du planning n'en tient pas lieu, et la question de la durée (trois mois au moins selon le référentiel) relève du centre et du certificateur. Les épreuves de certification ont lieu du 20 au 22/07/2027. Le référentiel exige au moins 10/20 à chaque bloc, aucune note sous 7/20 sur une compétence, et au moins 10/20 pour l'ensemble rapport et soutenance de la mission en entreprise.

---

## 4. Grille de compétences

*Cette grille se renseigne au fil des séances.* Pour chaque compétence, le groupe indique où elle apparaît dans le projet et la preuve présentable au jury (fichier, notebook, capture d'écran…).

**État :** ⬜ à faire · 🟡 en cours · ✅ fait

### Bloc 1 — Identifier l'univers métiers et la problématique projet

| Code | Compétence | Où dans le projet | Preuve | État |
|---|---|---|---|---|
| C1.1 | Comprendre l'entreprise et son environnement | | | ⬜ |
| C2.1 | Définir les ressources techniques nécessaires | | | ⬜ |
| C3.1 | Repérer les opportunités grâce à la veille | | | ⬜ |
| C4.1 | Mesurer l'impact de l'IA et agir de façon éthique | | | ⬜ |

### Bloc 2 — Acquérir, stocker et analyser des données

| Code | Compétence | Où dans le projet | Preuve | État |
|---|---|---|---|---|
| C1.2 | Mettre en place le stockage des données | | | ⬜ |
| C2.2 | Collecter et intégrer les données en sécurité | | | ⬜ |
| C3.2 | Nettoyer et préparer les données | | | ⬜ |
| C4.2 | Réduire le nombre de variables | | | ⬜ |
| C5.2 | Explorer les données avec des graphiques | | | ⬜ |
| C6.2 | Faire une analyse statistique | | | ⬜ |
| C7.2 | Appliquer des modèles mathématiques pour aider à décider | | | ⬜ |
| C8.2 | Modéliser les données pour aider à décider | | | ⬜ |

### Bloc 3 — Implémenter des algorithmes d'apprentissage automatique

| Code | Compétence | Où dans le projet | Preuve | État |
|---|---|---|---|---|
| C1.3 | Entraîner un modèle de machine learning | | | ⬜ |
| C2.3 | Comparer et choisir le bon algorithme | | | ⬜ |
| C3.3 | Mesurer les performances du modèle | | | ⬜ |
| C4.3 | Choisir et créer les bonnes variables | | | ⬜ |
| C5.3 | Éviter le sur-apprentissage | | | ⬜ |
| C6.3 | Vérifier la fiabilité avec la validation croisée | | | ⬜ |
| C7.3 | Optimiser les réglages du modèle | | | ⬜ |

### Bloc 4 — Implémenter des algorithmes d'apprentissage profond

| Code | Compétence | Où dans le projet | Preuve | État |
|---|---|---|---|---|
| C1.4 | Construire et entraîner un réseau de neurones | | | ⬜ |
| C2.4 | Mesurer les performances du réseau | | | ⬜ |
| C3.4 | Améliorer le réseau | | | ⬜ |

### Bloc 5 — Déployer un projet de développement IA

| Code | Compétence | Où dans le projet | Preuve | État |
|---|---|---|---|---|
| C1.5 | Mettre le modèle à disposition grâce à une API | | | ⬜ |
| C2.5 | Déployer à grande échelle dans le cloud | | | ⬜ |
| C4.5 | Protéger les données personnelles | | | ⬜ |
| C5.5 | Intégrer le droit et l'éthique au projet | | | ⬜ |
| C6.5 | Comprendre le travail en mode projet | | | ⬜ |
| C7.5 | Gérer les délais et les ressources | | | ⬜ |

---

## 5. Journal de bord

*Le groupe y écrit trois lignes par séance de projet.*

| Date | Réalisé | Blocages | Prochaine étape |
|---|---|---|---|
| | | | |
