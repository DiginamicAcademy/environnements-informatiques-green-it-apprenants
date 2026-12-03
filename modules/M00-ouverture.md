# M00 — L'environnement informatique, une décision d'architecture

*Ouverture du cours : la question posée ici est reprise telle quelle par l'atelier fil rouge de fin de journée (M05).*

## Objectifs

- Nommer les six couches qui font tourner une application — de l'énergie aux données — et situer un choix sur l'une d'elles.
- Distinguer une décision d'architecture d'un choix technique par ce qu'elle coûte à défaire.
- Identifier ce qu'un choix d'hébergement engage au-delà du prix : empreinte, sécurité, conformité, réversibilité, compétences, dépendance fournisseur.
- Poser les cinq questions qui obligent un fournisseur — ou une DSI — à répondre sur pièces.
- Formuler, pour Keralan, la question de la journée : « où et comment faire tourner Adhéo en 2028, et comment le justifier ? »

## Contenu

### 1. Un environnement d'exécution, c'est six couches

Une application ne tourne pas « quelque part » : elle tourne à travers une pile de couches, chacune pouvant être possédée, louée ou déléguée séparément — c'est le sujet de la journée.

| Couche | Ce qu'elle contient | Ce qu'elle pèse | Chez Keralan, en 2026 |
|---|---|---|---|
| **Énergie et bâtiment** | Électricité, onduleurs, climatisation, surface, sécurité physique | La facture, les pertes de conversion, une part d'empreinte que personne ne refacture | 45 m², onduleurs 2015, froid 2011, 310 MWh/an pour 42 k€/an |
| **Matériel** | Serveurs, stockage, réseau, leur âge | La fabrication — **part dominante dès que le mix électrique est décarboné** : à charge et durée de vie égales, sa part du cycle de vie passe d'environ **12 %** à environ **45 %** selon le mix (détail ci-dessous) — et le poids de la durée de vie (M03) ; puis la fin de support | 28 serveurs physiques de 2014 à 2018 |
| **Virtualisation** | L'hyperviseur (logiciel qui découpe un serveur physique en machines virtuelles, ou VM) et le découpage en VM | Le taux d'utilisation, donc le gaspillage | 180 VM sur 8 hôtes, 12 % d'utilisation CPU |
| **Orchestration** | Ordonnancement, réseau et stockage au-dessus de la virtualisation, politiques de déploiement, environnements | Le nombre d'environnements allumés et leur durée de vie | Aucune conteneurisation, deux livraisons par mois ; six runners de CI toujours allumés, dont deux jamais sollicités |
| **Applicatif** | Runtime, dépendances, version déployée, configuration | Le dimensionnement demandé, ce qui est consommé à vide | Monolithe ASP.NET Web Forms + SQL Server 2016 |
| **Données** | Bases, sauvegardes, journaux, caches, copies de recette | Le stockage allumé quand personne ne travaille | Bandes LTO quotidiennes, externalisation hebdomadaire à Vannes |

**La fabrication pèse d'autant plus que l'électricité est décarbonée.** À charge et durée de vie égales — même serveur, même consommation, même nombre d'années —, la part de la fabrication dans le cycle de vie passe d'environ **12 %** avec un mix à **420 g CO₂e/kWh** à environ **45 %** avec un mix à **60 g** : l'usage baisse, la fabrication ne bouge pas. ⚠️ **Ce que Boavizta publie n'est pas cette comparaison** : ses **20 %** et ses **45 %** portent sur des **parcs de machines différents** — durées de vie retenues de 4,65 ans d'un côté, de 2,2 ans de l'autre, configurations distinctes — et ne décrivent donc pas le même serveur ; on les cite comme l'ordre de grandeur que l'on retrouve à parc comparable, jamais comme une mesure. C'est l'argument chiffré de l'allongement de la durée de vie. Ordre de grandeur : **900 kg CO₂e** pour un rack 2U — un châssis de baie de deux unités de hauteur, **1 U = 44,45 mm** — de 460 à 2 087 kg selon la configuration, fin de vie exclue ; la journée arrondit à **1 t** (M01).

**Le vocabulaire, une fois pour toutes.**

- **Environnement d'exécution** : ces six couches assemblées, à un instant donné, pour faire tourner un service.
- **Hébergement** : la partie de ces couches que vous ne possédez pas.
- **Exploitation** : le maintien en état au quotidien — correctifs, sauvegardes, supervision, astreinte.
- **Empreinte d'exécution** : ce que pèsent ces six couches, fabrication comprise — à distinguer de l'empreinte du service lui-même (requêtes, poids des pages), traitée le 29/10.
- **Partage de responsabilité** : la répartition écrite de qui répond de quelle couche et de quelle part de l'empreinte.

**Exemple — Reconstituer l'environnement de Keralan à partir de trois indices**

Ce que le cas dit, et ce qu'il ne dit pas : la colonne « on sait » se remplit pour le matériel, la virtualisation et l'applicatif ; elle reste vide pour l'énergie et le bâtiment — quelle part des 310 MWh part en froid, en pertes d'onduleurs, en éclairage ? Le **PUE** (*Power Usage Effectiveness* : énergie totale de la salle ÷ énergie qui alimente réellement l'informatique) n'a jamais été mesuré. Vide pour l'orchestration — quel environnement tourne la nuit, pour qui ? Vide pour les données — quels volumes sont conservés, quand le dernier test de restauration complète date de 2022 ?

180 VM à 12 % sur huit hôtes ne dit pas que l'informatique coûte cher, mais que la virtualisation a été dimensionnée pour un besoin que personne n'a vérifié — et que sans mesure de l'énergie et du bâtiment, les 310 MWh ne peuvent être attribués à rien. **Le premier geste d'architecture n'est pas de choisir un hébergeur : c'est de rendre l'existant lisible.** Une note qui s'ouvre sur « voici ce que nous savons, voici ce que nous ne savons pas » est plus solide qu'une note qui affirme.

### 2. Pourquoi c'est une décision d'architecture

Un **choix technique** se défait : une version, une taille de machine, un paramètre. Une **décision d'architecture** engage une durée, un contrat, une migration de données, une compétence à recruter. Le test est simple — *combien de mois pour revenir en arrière, et qui devrait signer ?*

Ce que la décision engage, et à quelle échéance elle se paie :

| Ce qu'elle engage | La question à laquelle elle oblige | Quand la note arrive |
|---|---|---|
| **Coût complet** | Combien sur trois à cinq ans, sortie incluse ? | À la signature, puis chaque année |
| **Empreinte** | Fabrication et usage : quelle part, mesurée comment, par qui ? | À chaque renouvellement |
| **Sécurité** | Quelle surface d'attaque reste la vôtre une fois la couche déléguée ? | Au premier incident |
| **Conformité** | Quelles données, où, chez quels sous-traitants ? | Au premier contrôle |
| **Réversibilité** | Comment on part, en combien de temps, avec quelles données ? | Le jour où l'on veut partir |
| **Compétences** | Qui saura exploiter cela dans deux ans ? | Au premier départ |
| **Dépendance fournisseur** | Que se passe-t-il s'il change de prix ou de propriétaire ? | Au renouvellement |

Le cas de Keralan est l'illustration exacte : **la sortie de salle** n'est pas un déménagement, c'est le choix d'un assemblage différent des six couches, à tenir jusqu'en 2028 et au-delà. Rénover sur site, colocation, IaaS, PaaS — les quatre options du marché d'hébergement de Keralan, auxquelles M02 ajoute le SaaS — ne délèguent pas les mêmes couches, ne laissent pas les mêmes responsabilités et ne se défont pas au même prix. Cela se documente, sinon cela se décide sans vous.

### 3. Les cinq questions à poser

Elles ne demandent aucun diplôme technique, seulement d'exiger une preuve.

1. **Où tourne le service, physiquement — et qui peut le prouver ?** Pas « en Europe » : un pays, un bâtiment, et la pièce qui l'atteste, sous-traitants ultérieurs compris.
2. **Combien coûte-t-il sur trois à cinq ans, tout compris, sortie incluse ?** Investissement, énergie, licences, exploitation, formation, migration de sortie : un prix mensuel par machine ne répond pas.
3. **Que pèse-t-il, fabrication et usage, et qui le mesure ?** Un engagement « 100 % renouvelable » sans méthode n'est pas une réponse ; c'est un argument.
4. **Qui est responsable de quoi ?** Y compris de mesurer et de réduire l'empreinte — « nous gérons tout » sans périmètre écrit est une réponse commerciale, pas un partage.
5. **Comment sort-on, et en combien de temps ?** Formats exportables, données, délais et frais : « vous êtes libres » n'est pas une clause.

**Encadré méthode — deux conventions de facteur d'émission, à ne pas mélanger.**

- **Directe** — la production seule, sans amont : **France 22 à 41 g CO₂e/kWh** selon la source et l'année (RTE, SDES ou Ember), **Allemagne 332 à 363 g**, **UE 198 g**.
- **Cycle de vie (ACV)** — amont et parc de production compris : **France ≈ 60 g**, **Europe 420 g** (ADEME, reprise par Boavizta).
- **Le cours retient l'ACV** : plus prudente, et cohérente avec la fabrication comptée par ailleurs (M03). ⚠️ **Piège allemand** : l'Allemagne a **importé 24,4 TWh de plus qu'elle n'en a exporté en 2024** (Umweltbundesamt) — une partie de ces imports est du nucléaire français, qui décarbone donc la consommation allemande sans figurer dans son facteur de production.

### 4. Qui décide, qui subit

Sept acteurs, sept rôles dans la décision — et aucun ne la porte seul.

| Acteur (Keralan) | Ce qu'il décide | Ce qu'il ne décidera pas seul | La question qu'il porte |
|---|---|---|---|
| **Yann Le Goff**, directeur général | Le coût à trois ans, l'image, l'arbitrage final | La faisabilité technique | « Combien, et que dira-t-on de nous ? » |
| **Marc Hellio**, DSI | Le dossier, l'arbitrage dette / coûts / risque | La conformité | « Quelle option tient cinq ans ? » |
| **Nolwenn Priou**, infrastructure | Ce qui tourne, comment, avec quelles astreintes | Le budget pluriannuel | « Qui paiera l'astreinte à 3 h du matin ? » |
| **Karim Benali**, développement | Le besoin d'environnements, le rythme de livraison | L'hébergement | « Puis-je livrer sans demander une machine ? » |
| **Sophie Vaugelas**, DPO | La ligne rouge de conformité, la documentation | Le prix | « Où sont les données, et qui les sous-traite ? » |
| **Ingrid Tavares**, achats et RSE | Les critères du marché | Le choix final | « Avec quel chiffre je négocie ? » |
| **Hervé Danet**, RSSI externalisé | Ce qui n'est pas patchable est refusé | Le reste | « Quelle surface d'attaque reste-t-il ? » |

### 🔒 Cybersécurité

- **Déléguer une couche, c'est changer de surface d'attaque.** Le tiers retire du travail et de la visibilité : il vous reste l'identité des utilisateurs, la classification des données, la segmentation et les correctifs de votre périmètre. Le partage se signe, il ne se suppose pas.
- **La conformité élimine des options avant de les comparer.** Adhéo traite des données de santé : seul un hébergeur certifié HDS pour l'activité concernée est retenu. La salle de Rennes ne l'est pas et ne pourrait l'être sans travaux ni engagement pluriannuel, que la direction a décidé de ne pas financer : la rénovation sur site est écartée par une décision de financement, **pas par une interdiction légale**, et la colocation reste éligible si l'hébergeur est certifié. Un filtre, pas un critère à pondérer (M03).
- **La souveraineté n'est pas un slogan.** C'est la réponse à une question précise : quel droit, et quelle autorité, peut exiger qu'on lui remette ces données ?
- **Partir, c'est aussi effacer.** Un hébergement muet sur la destruction de vos données à la sortie ne vous rend pas réversible : il vous laisse un risque résiduel.
- **La fin de support rend un matériel dangereux avant de le rendre inutile.** Le renouvellement de la salle est un choix de sécurité autant que d'empreinte, et il se prend avec le RSSI.

## Atelier — « Ce que je sais, ce que je ne sais pas » *(10 min)*

**Consigne.** Reprenez le tableau des six couches ci-dessus. Complétez ses deux colonnes — « ce qu'on sait », « ce qu'on ne sait pas » — couche par couche, en vous interdisant une seule chose : **combler un trou par une estimation**. Un chiffre qui n'est pas dans le cas n'existe pas.



**Ce que produit l'atelier.** La colonne « on ne sait pas » compte plus que la colonne « on sait » : c'est la spécification des premières décisions — elle ouvre M01 (que mesurer), alimentera la contrainte de partage de responsabilité en M02, et deviendra la section « hypothèses » de la note de recommandation en M05. Savoir dire *« nous ne savons pas où part notre énergie, et c'est ça qu'il faut corriger avant de choisir un hébergeur »* a atteint l'objectif du module.

## Banque d'exercices

**1. Les cinq questions contre une plaquette commerciale** *(10 min, en binômes)*

*Énoncé d'exercice : fournisseur fictif, chiffres de fiction, aucun rapport avec une offre réelle.* L'extrait suivant est adressé à la DSI de Keralan par un hébergeur imaginaire, « Nordia Cloud » :

> « Nos datacenters sont alimentés à 100 % en énergies renouvelables. Notre PUE de 1,15 nous place parmi les infrastructures les plus efficaces d'Europe. Vos données restent hébergées en Europe. La réversibilité est garantie contractuellement. Nous sommes certifiés ISO 27001. »

Pour chacune des cinq questions, dites si la plaquette y répond, et nommez le document exact que vous exigeriez avant de signer.

**2. Trois couches décidées, trois couches oubliées** *(8 min, individuel — **hors Keralan**)*

*Cas secondaire.* L'association **Traits d'Union** accompagne des publics en insertion : 40 salariés, quinze ans de photos d'ateliers, un site vitrine sur un hébergement mutualisé sans engagement de performance, et une archive photographique posée sur un NAS (stockage en réseau) rangé sous un bureau du siège. Un bénévole administre l'ensemble. Une subvention arrive pour « moderniser le numérique ».

Pour chacune des six couches : qui décide aujourd'hui, et quelle question doit être tranchée avant de signer quoi que ce soit ? Quelle couche n'a jamais été décidée par personne ?

**3. Qui décide, qui subit** — *(optionnel · 10 min, binômes)*

Quatre situations de Keralan. Pour chacune : nommez l'acteur qui décide, celui qui en porte la conséquence, et la question des cinq qui n'a pas été posée.

a. La facture du GPU cloud du POC est reconduite tacitement depuis six mois.
b. Le pare-feu de la salle est en fin de support.
c. Le portail adhérent n'a aucun engagement de performance.
d. Le renouvellement des 280 postes de travail est prévu en 2027.

**4. Trois phrases à réécrire** — *(optionnel · 8 min, binômes)*

Réécrivez ces trois phrases d'une note interne, qui confondent environnement, hébergement, exploitation et empreinte :

a. « Nous allons migrer notre environnement dans le cloud pour réduire notre empreinte. »
b. « L'exploitation de la salle est assurée par nos soins, donc nous maîtrisons l'hébergement. »
c. « Le fournisseur mesure notre consommation, nous n'avons donc plus rien à faire. »

## Pour aller plus loin

- **ISO/IEC 22237 et EN 50600** — conception et exploitation des datacenters : la structure de référence qui organise les couches d'infrastructure de ce module — énergie et bâtiment, matériel, virtualisation, orchestration.
- **Référentiel de certification HDS (hébergement de données de santé)**, Agence du numérique en santé — ce qu'un hébergeur doit démontrer, et ce que la salle de Keralan ne peut pas démontrer.
- **Règlement (UE) 2023/2854, dit « Data Act »** — dispositions sur le changement de fournisseur de services de cloud : le cadre naissant de la réversibilité, question 5.

