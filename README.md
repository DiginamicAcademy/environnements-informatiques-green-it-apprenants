# Environnements informatiques et green IT — pack apprenants (1 jour)

Supports du cours **« Environnements informatiques et green IT »**, dispensé au CFA Diginamic (EISI Data, session 26-D11, cours planifié le 14/12/2026).

## Public et place dans le parcours

**Public** : apprentis **EISI Data** — développeurs expérimentés, déjà à l'aise avec Git, Docker, les architectures applicatives et le cadre normatif. Aucun prérequis d'infrastructure : le cours part de zéro sur la salle serveur et le datacenter.

**Place** : après « Typologies d'architectures » et « Numérique responsable & Éco-conception du SI », avant les cours de développement et de CI/CD.

**Ce que ce cours n'est pas** : une deuxième journée de numérique responsable. La promotion a déjà vu, le 29/10, la mesure de l'empreinte d'un SI, les leviers à l'échelle du SI, l'éco-conception applicative et la gouvernance. Ce cours-ci prend le point de vue de celui qui doit **choisir et défendre un environnement d'exécution** : de quoi il est fait, comment il consomme, comment on compare des options, comment on l'exploite sobrement.

## Objectif

Savoir **recommander un environnement informatique** — c'est-à-dire choisir où et comment une application tourne — en explicitant les interactions entre composants d'infrastructure et composants applicatifs, et en justifiant ce choix par des **critères comparatifs argumentés**, dont l'impact écologique. C'est la compétence du référentiel RNCP 40573 (bloc BC03).

À la fin de la journée, vous savez : nommer les composants d'un environnement et dire ce qu'ils consomment ; situer les familles d'hébergement et leur partage de responsabilité ; construire un tableau de décision pondéré et le chiffrer ; proposer trois gestes d'exploitation qui réduisent réellement la consommation ; et défendre une recommandation devant un directeur général, une déléguée à la protection des données et une responsable RSE.

## Les six séquences

| Séquence | Sujet | Ce que vous en retirez |
|---|---|---|
| **M00** | L'environnement informatique, une décision d'architecture | Nommer les six couches d'un environnement d'exécution et repérer ce que le cas ne dit pas — donc ce qu'il faut aller mesurer |
| **M01** | Anatomie d'un environnement informatique | Lire la facture d'énergie d'une salle serveur, poser les quatre indicateurs d'efficacité, reconnaître une estimation d'un relevé |
| **M02** | Cinq façons d'héberger, cinq partages de responsabilité | Situer les familles d'hébergement et dire qui tient chaque couche — et qui porte l'empreinte |
| **M03** | Comparer et argumenter : la méthode du choix | Construire un comparatif chiffré, pondérer des critères, écrire une recommandation défendable |
| **M04** | Exploiter sobrement : GreenOps, achats et fin de vie | Choisir trois gestes d'exploitation rentables, achats et fin de vie compris |
| **M05** | Atelier fil rouge : recommander un environnement pour Adhéo | Produire une note de recommandation de deux pages, en groupes, sur le cas complet |

Le cœur du cours est **M03** : c'est là que la comparaison devient une décision. **M05** ne s'improvise pas — il réutilise tout ce que M00 à M04 ont posé.

## Comment se déroule la journée

Six séquences, dans l'ordre du tableau. Les cinq premières alternent un temps de cours — exposé court et exemple chiffré — et une activité courte sur le cas fil rouge ; chacune se termine par une banque d'exercices, dont certains sont marqués **(optionnel)** : ils se traitent après la journée, si le temps le permet. La sixième séquence est entièrement un atelier : en groupes de trois à quatre, vous répartissez quatre mandats et produisez la note de recommandation.

Le format est distanciel : les temps collectifs se tiennent en classe virtuelle, les activités se font en binômes ou en groupes. Gardez sous la main le cas et les tableaux : la journée s'appuie dessus en permanence.

## Comment travailler

1. **Lisez le cas d'abord** (`CAS-KERALAN.md`) : il tient en quelques pages et tous les modules y renvoient, mêmes noms et mêmes faits. Sans lui, les chiffres des modules ne veulent rien dire.
2. **Notez ce que le cas ne dit pas.** C'est un réflexe du cours, pas un détail : la première activité consiste à remplir deux colonnes, « ce qu'on sait » et « ce qu'on ne sait pas ». Un chiffre absent du cas ne s'invente pas.
3. **Faites les calculs à la main** dans les exemples chiffrés : les ordres de grandeur du cours se retrouvent en trois opérations, et c'est en les refaisant qu'on repère une hypothèse douteuse.
4. **Traitez les exercices après la séance** : ils prolongent chaque module sur le même cas, ou sur un cas secondaire quand c'est précisé. Les premiers s'adressent à tous ; ceux marqués **(optionnel)** servent si vous voulez aller plus loin.
5. **Écrivez la phrase de recommandation avant le tableau.** Si elle est impossible à écrire, c'est la pondération qui est fausse, pas la décision — le cours y revient en M03 puis en M05.

## Ce que contient ce dossier

- `modules/` — les six séquences de la journée (M00 à M05), avec pour chacune ses objectifs, son exemple chiffré et sa banque d'exercices
- `CAS-KERALAN.md` — le cas fil rouge : l'entreprise, son système d'information, sa conformité, ses acteurs et ses tensions
- `README.md` — ce document
- `diginamic.config.json` — la configuration de production des documents

Ce dossier est un **pack apprenants** : il ne contient ni les corrigés des ateliers et des exercices, ni les diapositives, ni le QCM. Les corrigés sont présentés en séance ; le QCM vous est remis séparément.

## Évaluation

Le QCM de fin de journée se fait chez vous et se rend quelques jours après le cours. Il porte uniquement sur ce qui a été travaillé en séance.

## Sources et références

Les références mobilisées dans la journée, citées dans les modules :

- **ASHRAE** — consignes de température et d'hygrométrie des salles informatiques
- **ISO/IEC 30134** — indicateurs d'efficacité des datacenters (PUE = partie 2, ERF = partie 6, CUE = partie 8, WUE = partie 9)
- **EN 50600** et **ISO/IEC 22237** — conception et exploitation des datacenters
- **The Green Grid**, **Uptime Institute** — efficacité énergétique et pratiques d'exploitation ; c'est de The Green Grid que vient l'**ERE** (Energy Reuse Effectiveness), dont l'équivalent normalisé est l'**ERF** de la partie 6 de l'ISO/IEC 30134 — l'ERE n'est pas elle-même un indicateur de cette série
- **Climate Neutral Data Centre Pact**, **directive européenne sur l'efficacité énergétique** — engagements et obligations de déclaration
- **NIST SP 800-88** — effacement des supports de stockage
- **EPEAT**, **TCO Certified**, **Energy Star** — labels d'achat
- **Indice de réparabilité** et **indice de durabilité**, **directive DEEE 2012/19/UE** — allongement de la durée de vie et fin de vie
- **Boavizta**, **Cloud Carbon Footprint**, **Scaphandre**, **Kepler** — estimation et mesure de l'empreinte d'un environnement
- **GHG Protocol** (scopes 1, 2, 3), **The Green Web Foundation**, **ADEME** — comptabilité carbone et facteurs d'émission
- **Référentiel de certification HDS**, Agence du numérique en santé — ce que couvre un certificat d'hébergement de données de santé, activité par activité

## Auteurs

Contenu pédagogique : **Valentin** (formateur, Diginamic). Production et outillage : **Yuto-digischool**.
