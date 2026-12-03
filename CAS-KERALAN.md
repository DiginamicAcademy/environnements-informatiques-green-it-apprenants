# CAS KERALAN — Groupe Keralan (fil rouge du cours « Environnements informatiques et green IT »)

*Source de vérité du cas fil rouge. Mêmes noms, mêmes faits dans tous les modules, l'atelier et le QCM. Les chiffres du cas sont des **hypothèses de cas** — ils sont fictifs et assumés comme tels : ils servent à raisonner, pas à être cités comme des données de marché.*

## L'entreprise

Le **Groupe Keralan** est une mutuelle santé interprofessionnelle régionale : **320 salariés**, **210 000 adhérents**, trois sites (**Rennes** — siège et salle serveur, **Brest**, **Lorient**). Métier : affiliation des adhérents, gestion des ayants droit, cotisations, et instruction des dossiers de remboursement — donc des **données de santé**. Croissance faible, marge sous pression, et une direction qui a signé un plan de sobriété énergétique dont personne, côté informatique, n'a encore traduit la part.

## Le système d'information

| Domaine | État en 2026 |
|---|---|
| **Application cœur — « Adhéo »** | Monolithe **ASP.NET Web Forms** + **SQL Server 2016** : affiliations, ayants droit, cotisations, dossiers de remboursement. 3 développeurs et 1 alternant en interne, 2 livraisons par mois. Aucune conteneurisation. *Le support étendu de SQL Server 2016 s'achève le 14 juillet 2026 : la base est déjà hors support.* |
| **Portail adhérent** | Site public et espace personnel hébergés chez un prestataire régional en mutualisé (30 €/mois), sans mesure ni engagement de performance. |
| **Salle serveur (Rennes)** | 45 m², **28 serveurs physiques** (2014–2018), **180 machines virtuelles**, **taux d'utilisation CPU moyen 12 %**, **onduleurs de 2015**, **2 groupes de climatisation de précision de 2011**, consigne à **19 °C**, aucune isolation, **aucun refroidissement gratuit possible**. **PUE jamais mesuré.** |
| **Composition du parc** | Sur les 28 serveurs : **8 hôtes de virtualisation** portent les 180 machines virtuelles (22 à 23 VM par hôte) ; **20 serveurs dédiés** assurent base de données, stockage, sauvegarde et services applicatifs et réseau hors virtualisation. |
| **Énergie de la salle** | Compteur dédié : **310 MWh/an** ; facture **42 k€/an** (hypothèse 135 €/MWh) ; puissance souscrite 120 kVA. Les serveurs et le stockage représentent l'essentiel de la puissance informatique, le reste part en froid, onduleurs et pertes. |
| **Sauvegarde et reprise** | Bandes LTO quotidiennes, externalisation hebdomadaire chez un prestataire à Vannes. **Dernier test de restauration complète : 2022.** Aucun PRA formalisé, RTO et RPO non écrits. |
| **Réseau** | MPLS 100 Mbit/s entre les trois sites (contrat 2019), accès internet 1 Gbit/s symétrique, **firewall en fin de support**, pas de SD-WAN. |
| **Parc** | 280 postes de travail (âge moyen 5 ans, renouvellement envisagé en 2027), 190 écrans, **45 imprimantes dont 22 individuelles**, 130 smartphones (renouvelés tous les 3 ans), 3 copieurs multifonctions. |
| **POC détection de fraude** | Modèle sur **GPU cloud public**, 5 000 €/mois depuis 6 mois, résultat non concluant à ce stade. |
| **Prestataires** | ESN d'appui en TMA (25 personnes, contrat 2023), RSSI externalisé, hébergeur du portail, opérateur télécom, prestataire de sauvegarde. |

## Conformité — la contrainte qui décide de tout

- Adhéo traite des **données de santé** (dossiers de remboursement, arrêts de travail) : l'hébergement doit relever d'un **hébergeur certifié HDS**, pour l'activité d'hébergement concernée.
- **La salle serveur de Rennes n'est pas certifiée HDS.** Elle pourrait l'être — ce n'est pas une impossibilité légale — mais il faudrait des travaux lourds et un engagement pluriannuel que **la direction a acté qu'elle ne financera pas**. La rénovation sur site est donc **écartée par une décision de l'organisation, pas par une interdiction** : la nuance est décisive, à aucun moment la loi n'est en cause.
- **La colocation est une option conforme** : elle correspond à l'**activité 1** du référentiel HDS — « la mise à disposition et le maintien en condition opérationnelle des sites physiques permettant d'héberger l'infrastructure matérielle du système d'information ». Le matériel peut donc rester la propriété de Keralan. **Mais la certification ne se transfère pas** : chaque prestataire n'est certifié que pour les activités qui constituent **son offre**, y compris lorsqu'il les exécute en sous-traitance. Keralan, qui héberge ses propres données pour son propre compte et non pour des tiers, n'a pas à être certifiée hébergeuse — elle doit exiger de son prestataire le certificat pour l'activité 1. Un prestataire qui n'administre qu'**à distance** exerce l'**activité 5** et pas les sites physiques : c'est le périmètre de son offre qui délimite les activités qu'il doit couvrir, et ses sous-traitants n'ont pas tous à être certifiés séparément (FAQ ANS). Ce qui ne se délègue pas, en revanche, c'est la responsabilité : Keralan reste responsable de traitement et doit vérifier que la couverture certifiée correspond bien à la prestation achetée.
- Une **AIPD** est en cours sur le POC détection de fraude.
- La DPO exige que toute solution retenue documente : localisation des données, sous-traitants ultérieurs, réversibilité, et durée de conservation.

## Les acteurs

- **Yann Le Goff** — Directeur général. Regarde le coût à trois ans et l'image de la mutuelle ; a signé le plan de sobriété. Décide.
- **Marc Hellio** — DSI depuis 2021. Porte le dossier, arbitre entre dette technique, coûts d'exploitation et risque de conformité.
- **Nolwenn Priou** — Responsable infrastructure et exploitation. Connaît ses chiffres par cœur : consomme, sauvegarde, redémarre. Porte les astreintes.
- **Karim Benali** — Responsable développement (Adhéo). Veut pouvoir livrer sans demander une machine à chaque fois.
- **Sophie Vaugelas** — DPO et conformité. La conformité HDS est sa ligne rouge ; elle ne signera pas une dérogation.
- **Ingrid Tavares** — Achats et RSE. Doit intégrer des critères environnementaux dans les marchés ; n'a aujourd'hui aucun chiffre à opposer aux fournisseurs.
- **Hervé Danet** — RSSI externalisé (prestataire, 2 jours par mois). Segmentera, documentera, et refusera ce qui n'est pas patchable.

## Les tensions (ce que la journée va travailler)

1. **Il faut sortir Adhéo de la salle serveur** — la direction a acté qu'elle ne financera pas les travaux de mise en conformité de la salle, ce qui écarte la rénovation sur site sans qu'aucune loi ne l'interdise — mais personne n'a comparé les façons de le faire autrement qu'au prix.
2. **28 serveurs pour 12 % d'utilisation CPU et 310 MWh/an** : l'infrastructure est surdimensionnée et personne ne sait où part l'énergie, faute de mesure du PUE et de mesure par application.
3. **Le matériel a 8 à 12 ans** : le prochain renouvellement est l'occasion unique d'arbitrer fabrication contre exploitation.
4. **Le POC IA consomme** sans résultat démontré — le premier poste où la sobriété se décide par un périmètre, pas par une technologie.
5. **Aucun critère environnemental n'entre dans les appels d'offres** : le marché d'hébergement qui vient sera signé sur le seul prix si personne ne propose une grille.
6. **Deux matériels sont déjà hors support** — le pare-feu et SQL Server 2016 depuis le 14 juillet 2026 — ce qui fait de la migration une échéance de sécurité autant que de sobriété.

## Faits d'exploitation

- **Une journée type de la salle** : rien ne s'arrête. Il n'existe aucun arrêt planifié, aucune extinction nocturne, aucun calendrier d'exploitation. Ce qui tourne à 3 h du matin tourne pour personne.
- **Six runners d'intégration continue** allumés en permanence sur l'infrastructure, dont deux jamais sollicités depuis leur mise en service.
- **Deux environnements de revue** ouverts en mars pour un projet clôturé en juin — toujours allumés.
- **Environ 40 % des postes de travail** restent allumés hors plage ouvrée (hypothèse d'exercice, à vérifier sur le terrain).
- **22 imprimantes individuelles** pour 320 salariés.

## Vocabulaire du cas

- **« Le marché d'hébergement »** : l'appel d'offres que Marc Hellio doit lancer avant l'été — quatre familles de solutions sont sur la table (rénovation sur site, colocation, IaaS, PaaS). L'horizon du dossier est **2028**.
- **« Le plan de sobriété »** : l'engagement de la direction, qui porte sur les bâtiments et les déplacements — l'informatique n'y figure pas encore.
- **« La sortie de salle »** : le nom que Nolwenn donne au projet de fermeture de la salle serveur de Rennes.
