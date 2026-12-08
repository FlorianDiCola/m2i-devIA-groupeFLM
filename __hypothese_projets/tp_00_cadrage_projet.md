# TP 0 — Cadrage du projet

**Du 01/12 au 15/12 · huit séances d'une heure en fin de journée · compétence C3.1**

**Dans le projet :** tout le TP.

## Objectif

Au 15/12, le groupe est constitué, le sujet est choisi, les sources de données sont identifiées et qualifiées, et le projet est validé par un formateur. Les réponses s'écrivent dans la partie 1 de la [fiche directrice](../fiche_directrice.md), dont ce TP est le déroulé.

## Prérequis

Aucun. Ce TP commence le premier jour de la formation ; les notions techniques viennent avec les modules.

## Organisation

Le TP compte huit séances d'une heure, en fin de journée. Les séances 1 et 2 sont individuelles ; les suivantes se déroulent en groupe.

| Séance | Date | Objet |
|---|---|---|
| 1 | mar. 01/12 | Présentation du projet, domaines d'intérêt |
| 2 | mer. 02/12 | Veille : usages réels de l'IA dans ces domaines |
| 3 | jeu. 03/12 | Constitution des groupes |
| 4 | mar. 08/12 | Problème à traiter |
| 5 | mer. 09/12 | Recherche de sources de données |
| 6 | jeu. 10/12 | Qualification des sources, choix du sujet |
| 7 | lun. 14/12 | Périmètre et contrôle des données |
| 8 | mar. 15/12 | Présentation et validation |

## Travail à réaliser

### Séance 1 (01/12) — Domaines d'intérêt

Le formateur présente le projet fil rouge et la fiche directrice : un projet par groupe, choisi par le groupe, développé à chaque séance de projet jusqu'à la certification. Chacun note ensuite deux ou trois domaines dans lesquels il souhaite travailler (santé, commerce, environnement, transport, culture, sport, logement…).

### Séance 2 (02/12) — Veille

Individuellement, chacun relève des usages réels de l'IA dans ces domaines : produits, services, entreprises, publications. Pour chaque usage, il note la source, ce que fait le système et pour quel utilisateur. Un relevé large facilite le choix du sujet et alimente l'étude comparative (benchmark) du TP 5.

### Séance 3 (03/12) — Constitution des groupes

Chacun présente en une minute ses domaines et l'usage le plus marquant de sa veille. Le formateur présent aide à constituer des groupes de deux ou trois personnes aux centres d'intérêt proches. Le groupe note ses membres en tête de la fiche et tient désormais une fiche unique.

### Séance 4 (08/12) — Problème à traiter

En groupe, les membres formulent deux ou trois problèmes concrets du domaine et précisent, pour chacun, qui le rencontre et quelle décision ou quelle tâche un système d'IA pourrait appuyer (prédire une valeur, classer une image, interpréter un texte, recommander). Le choix se fait à la séance 6.

*Exemple de rendu :*

```text
Problème : un gestionnaire de stations de vélos en libre-service ne sait pas combien de vélos
réapprovisionner chaque matin. Tâche visée : prédire le nombre de locations par station et par heure.
```

### Séance 5 (09/12) — Sources de données

Pour chaque problème, le groupe identifie des données réelles auprès de producteurs officiels ou de bases collaboratives à grande échelle :

- [data.gouv.fr](https://www.data.gouv.fr) : données publiques françaises (INSEE, Météo-France, ADEME, ministères) ;
- [OpenStreetMap](https://www.openstreetmap.org) : données géographiques collaboratives (lieux, commerces, voirie) ;
- [GBIF](https://www.gbif.org) et [iNaturalist](https://www.inaturalist.org) : observations naturalistes avec photos ;
- [Wikidata](https://www.wikidata.org) et [Wikimedia Commons](https://commons.wikimedia.org) : données structurées et images libres.

Les jeux de données prêts à l'emploi des plateformes de compétition sont à écarter : souvent synthétiques, réduits ou déjà nettoyés, ils ne permettent pas de démontrer les compétences du titre. Les deux exemples de projets de la fiche directrice (partie 1) donnent l'ampleur attendue.

### Séance 6 (10/12) — Qualification et choix

Pour chaque source, le groupe relève le volume, les variables disponibles, le format et la licence, puis renseigne le tableau des sources de la partie 2 de la fiche. Il retient le problème dont les données sont les plus riches et formule le projet en deux phrases.

La licence décide si une source est utilisable. Le projet nettoie et transforme les données, puis les affiche dans une application en ligne à une adresse publique (TP 25) : la licence doit permettre ces trois usages.

| Cas | Licences | Ce que le groupe doit faire |
|---|---|---|
| Acceptées | Licence Ouverte 2.0 (Etalab), CC0 ou domaine public, CC BY | Citer la source dans l'application et dans le README |
| Acceptées, avec obligations | ODbL, CC BY-SA | Citer la source ; partager toute base dérivée sous la même licence |
| À valider avec le formateur | CC BY-NC, « usage pédagogique », « recherche » | Vérifier que l'application reste non commerciale et que les conditions permettent l'affichage public |
| Refusées | Aucune licence (« tous droits réservés » par défaut), CC BY-ND ou CC BY-NC-ND, conditions qui interdisent l'extraction automatique, la rediffusion ou l'affichage public | Changer de source |

Le groupe lit les conditions d'utilisation en entier, pas seulement le nom de la licence. Le Yelp Open Dataset, par exemple, se dit destiné à un usage éducatif, mais ses conditions interdisent d'afficher publiquement ses données et de s'en servir pour concurrencer Yelp : il est refusé pour ce projet. Sur iNaturalist ou Wikimedia Commons, la licence change d'une image à l'autre : seules les images sous une licence acceptée sont retenues.

*Exemple de rendu (ligne du tableau des sources) :*

| Source | Lien | Licence | Contenu | Volume |
|---|---|---|---|---|
| Comptages horaires des stations | data.gouv.fr/… | Licence Ouverte 2.0 | station, horodatage, locations, retours | 1 fichier CSV par mois, environ 500 000 lignes par an |

### Séance 7 (14/12) — Périmètre et contrôle

Le groupe renseigne la partie 1 : utilisateurs et mode d'usage, ce que le système prédit ou reconnaît, ce qui est hors périmètre. Il passe ensuite la liste de contrôle des données de la partie 2. Tout critère non satisfait se traite avec le formateur avant le 15/12 : changer de données à ce stade coûte une heure ; en février, cela coûte plusieurs semaines.

### Séance 8 (15/12) — Validation

Chaque groupe présente son projet en trois minutes : problème et utilisateurs, ce que le système prédit ou reconnaît, données, hors périmètre. Chaque membre intervient ; chaque autre groupe pose au moins une question. Après corrections, le formateur renseigne la ligne « Projet validé le … par … » de la partie 2.

## Critères de validation

- [ ] Groupe de deux ou trois personnes constitué et noté en tête de la fiche.
- [ ] Partie 1 de la fiche renseignée (séances 1 à 7).
- [ ] Tableau des sources renseigné : lien, licence, contenu, volume ; chaque licence est acceptée, ou validée avec le formateur.
- [ ] Liste de contrôle des données passée ; les écarts ont été traités avec le formateur.
- [ ] Présentation de trois minutes effectuée, chaque membre ayant pris la parole.
- [ ] Ligne « Projet validé le … par … » renseignée.

## Problèmes fréquents

- **Sujet formulé comme un domaine (« la santé », « le sport ») et non comme un problème.** Le problème n'a pas été rattaché à un utilisateur ni à une décision. Le groupe reprend la séance 4 avec la question « qui décide quoi, à partir de quelle information ? ».
- **Source identifiée sans licence ni volume.** La page de la source n'a pas été lue au-delà du titre. Le groupe cherche la mention de licence et le nombre de lignes ou de fichiers avant de retenir la source.
- **Données issues d'une plateforme de compétition.** Le jeu est déjà nettoyé ou synthétique, et la consigne l'écarte. Le groupe remonte au producteur d'origine des données ou change de source.

## Pour aller plus loin

- identifier une deuxième source complémentaire (météo, démographie, géographie) et l'ajouter au tableau ;
- télécharger un premier fichier et en vérifier la lisibilité ;
- formuler trois questions auxquelles les données devraient permettre de répondre.

## Compétence travaillée

| Code | Compétence | Preuve |
|---|---|---|
| C3.1 | Repérer les opportunités grâce à la veille | Partie 1 de la fiche directrice : veille, sources, choix du sujet |

Grille de la fiche directrice : C3.1 passe « en cours ».

---

## Pour le formateur

Ce TP se déroule sur huit séances d'une heure en fin de journée, du 01/12 au 15/12, et vise la compétence C3.1 : chaque groupe de deux ou trois personnes repart le 15/12 avec un projet validé et des sources de données réelles, qualifiées selon la liste de contrôle de la fiche directrice. La séance 1 présente le projet et la fiche, la séance 3 constitue les groupes et la séance 8 valide.
