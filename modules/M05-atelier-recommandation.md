# M05 — Atelier fil rouge : recommander un environnement pour Adhéo

*Dernière séquence de la journée. Format **atelier** : pas de banque d'exercices. Les groupes travaillent sur le cas Keralan (`CAS-KERALAN.md`, distribué en début d'atelier) et produisent une **note de recommandation de deux pages**. Le QCM de fin de journée se fait à la maison, après le cours : aucun temps d'évaluation dans l'atelier.*

## Objectifs

- Trancher une décision d'hébergement réelle en appliquant la méthode de comparaison du M03 : éliminer avant de pondérer, chiffrer à périmètre constant, argumenter une pondération.
- Chiffrer l'ordre de grandeur d'une option — énergie, PUE (*Power Usage Effectiveness*, rapport entre l'énergie totale d'une salle et celle qui alimente réellement l'informatique), fabrication, coût complet à trois ans — avec les faits du cas, les prix de la **fiche prix de l'atelier** et des hypothèses explicitées.
- Écrire une **recommandation défendable en une phrase**, assortie de conditions de réussite et de risques nommés.
- Tenir un rôle contradictoire — coût, conformité, empreinte, disponibilité — et produire une décision qui dit ce que chaque partie gagne et ce qu'elle concède.
- Soutenir la note devant la salle en trois minutes, en résistant à la question qui attaque le critère qu'on a sous-pondéré.

## Consigne

> **La situation.** Marc Hellio, DSI du Groupe Keralan, doit lancer le marché d'hébergement d'Adhéo avant l'été. Le directeur général, Yann Le Goff, ne signera rien qui ne tienne pas trois ans sur le coût, et la DPO, Sophie Vaugelas, ne signera aucune dérogation sur la conformité. Vous êtes le groupe de travail qui remet la recommandation.
>
> **La question à trancher.** Où et comment faire tourner **Adhéo** en 2028, et pourquoi ? Le périmètre est Adhéo seul — l'application cœur, sa base SQL Server et les environnements qui la servent. Le portail adhérent, le POC détection de fraude et le parc de postes sont **hors périmètre** : nommez-les pour les exclure explicitement, ne les chiffrez pas.
>
> **Ce que vous produisez.** Une **note de recommandation de deux pages** (forme exacte ci-dessous) qui tranche entre les **quatre options figées du comparatif** — statu quo (la salle actuelle), rénovation sur site, colocation (louer une baie et son énergie chez un hébergeur, en gardant ses propres machines) et IaaS (*Infrastructure as a Service* : louer des machines virtuelles chez un tiers) — en écartant d'abord celles qui ne passent pas, en comparant ensuite celles qui restent. Le PaaS n'est pas une option de ce comparatif : il imposerait de refondre Adhéo, c'est une trajectoire contractuelle, pas une cible 2028.
>
> **Les règles du jeu.** Les faits du cas sont vos seules données : `CAS-KERALAN.md` ne se complète pas, il s'interprète. Ce que le cas ne dit pas, vous le posez en **hypothèse explicite** (« nous supposons un PUE de 2,1 ») et vous l'appliquez **identiquement à toutes les options**. Un chiffre de marché n'est acceptable que daté et sourcé ; sinon, il se dit « ordre de grandeur, à vérifier » et il ne pèse pas dans la conclusion.
>
> **Les prix, et pourquoi ils sont fournis.** Un comparatif de coût sans prix n'est pas un comparatif : la fiche prix ci-dessous vous donne les fourchettes de l'atelier. Ce ne sont pas des données de marché mais des **hypothèses de cas**, du même statut que les 310 MWh/an et les 135 €/MWh : vous les citez sans avoir à les sourcer — leur adossement à des grilles réelles est donné sous le tableau, pour l'exercice et non pour la note —, vous dites **laquelle des deux bornes vous retenez et pourquoi**, et vous les appliquez identiquement à toutes les options. Aucun autre prix ne peut peser dans la conclusion.
>
> **La règle qui décide de tout.** La conformité n'est pas un critère que l'on pondère : c'est une **porte**. Une option qui ne peut pas héberger des données de santé chez un hébergeur certifié HDS (*hébergeur de données de santé*) est éliminée avant le premier calcul, quel que soit son prix.
>
> **La seconde porte, ajoutée le 26 septembre 2026 : la localisation.** L'article **R.1111-9-1** du Code de la santé publique (décret n° 2026-209 du 24 mars 2026, sur le fondement de l'article 32 de la loi SREN) impose que les données de santé soient **stockées exclusivement dans un État membre de l'Union européenne ou partie à l'EEE**, et traite un **accès à distance depuis un pays tiers** comme un transfert, à encadrer par une décision d'adéquation ou des garanties RGPD ; l'hébergeur publie une **cartographie de ses transferts et de ses accès distants hors UE/EEE**. Une option qui ne garantit pas cela ne se note pas : elle s'écarte, comme l'HDS. C'est pourquoi la localisation ne figure pas parmi les critères pondérés ci-dessous. **Attention à la pièce** : la cartographie décrit des flux, pas des lieux — elle ne prouve jamais où sont stockées vos données. Ce qui le prouve, c'est la **clause de localisation** du contrat et la **description des prestations**, qui nomment le site de la production, des sauvegardes et des répliques.
>
> **Ce que les portes n'éliminent pas.** Elles éliminent ce qui ne *peut pas* être conforme. Elles n'éliminent pas, à elles seules, la rénovation sur site : Keralan héberge ses **propres** données pour son propre compte, elle n'est donc pas dans la situation d'un hébergeur à certifier, et la salle de Rennes n'est pas condamnée par l'HDS. Si elle sort du comparatif, c'est par une **décision de financement** du cas — la direction a acté qu'elle ne paierait ni les travaux ni l'engagement pluriannuel, et elle y ajoute la fin de vie d'un matériel de 2014-2018 et la prudence. Deux motifs, deux phrases différentes : la soutenance vous les demandera séparément.

**Matériel** : `CAS-KERALAN.md`, **la fiche prix de l'atelier ci-dessous** (distribuée avec le cas), un document partagé par groupe, la grille de critères du M03 sous les yeux.

## Fiche prix de l'atelier — hypothèses de cas *(document distribué avec le cas)*

Ces montants ne sont **pas des données de marché** : ce sont des **hypothèses de cas**, du même statut que la consommation de 310 MWh/an et le prix de 135 €/MWh. Des ordres de grandeur d'atelier, identiques pour tous les groupes, **adossés depuis le 3 décembre 2026 à des grilles publiques** (encadré sous le tableau) : cet adossement confirme l'ordre de grandeur, il ne transforme pas l'hypothèse en prix de marché. Un groupe qui retient une autre fourchette doit dire pourquoi, et l'appliquer aux trois colonnes.

| Poste | Sur site rénové | Colocation HDS | IaaS HDS |
|---|---|---|---|
| Investissement initial *(une fois)* | Travaux d'isolation, confinement, refroidissement gratuit, onduleurs : **300–500 k€** | Migration, consolidation, connectivité redondante : **100–200 k€** | Migration et adaptation : **100–200 k€** |
| Loyer ou abonnement *(sur 3 ans)* | — | 2 baies : **72–108 k€ sur 3 ans**, **+ second site de reprise : 30–40 k€** | 45 instances équivalentes : **240–360 k€ sur 3 ans** |
| Énergie *(par an → × 3)* | **45–55 k€ les trois ans** — 121 MWh/an à 135 €/MWh, soit 16,3 k€/an | **35–40 k€ les trois ans** — 94 MWh/an refacturée, soit 12,7 k€/an | incluse dans l'abonnement |
| Renouvellement du pare-feu et sortie de SQL Server 2016 *(une fois)* | **80–150 k€** | idem | idem — **poste commun aux trois options, à ne pas oublier** |
| Exploitation interne *(donnée sur 5 ans)* | **150 k€ sur 5 ans, soit 90 k€ sur 3 ans** (0,4 ETP, astreintes, infogérance) | **150 k€ sur 5 ans, soit 90 k€ sur 3 ans** | allégée, compétence cloud à acquérir |
| Coût de sortie *(une fois, à la sortie)* | nul | faible : on emporte ses machines | **30–80 k€** |

**Trois horizons, une seule règle : tout ce qui entre dans une addition est ramené à trois ans.** M03 chiffre la **méthode sur cinq ans** — c'est l'horizon de sa démonstration, celui où un coût complet de 810–960 k€ a un sens. L'atelier, lui, tranche **sur trois ans**, parce que c'est l'exigence du directeur général : rien qui ne tienne pas trois ans sur le coût. La fiche ci-dessus est donc entièrement à trois ans, et chaque poste porte son unité d'origine pour qu'on ne mélange pas :

| Poste | Unité d'origine | Ramené à 3 ans |
|---|---|---|
| Investissement initial, renouvellement pare-feu et SQL | une fois | inchangé |
| Loyer ou abonnement | déjà donné sur 3 ans | inchangé |
| Énergie | **par an** (121 ou 94 MWh/an) | **× 3** |
| Exploitation interne | **150 k€ sur 5 ans** | **90 k€** (× 3/5) |
| Coût de sortie | une fois, en fin de contrat | inchangé, mais il compte |

Une note qui additionne un poste sur cinq ans et un poste sur un an ne compare rien : c'est l'erreur la plus fréquente sur cette fiche, et elle suffit à faire perdre la démonstration du coût. Un groupe qui retient un autre horizon que trois ans le dit en une ligne et applique **la même conversion aux trois colonnes** — jamais à une seule.

**Deux règles d'usage, et elles seules.** Un poste présent dans une colonne et absent des autres fausse le comparatif : s'il est commun — le pare-feu, le socle SQL — il figure dans les trois colonnes ou dans aucune. Et le second site de reprise n'est pas une option qu'on ajoute si le budget le permet : sans lui, le RTO et le RPO ne s'écrivent pas. Il se paie dans la colonne qui promet une reprise.

**Troisième règle — le second site se paie en duplication du poste primaire, pas en pourcentage de remise.** On le reconstitue poste par poste sur la **même grille** que le site principal — baies, énergie, connectivité —, à une dimension réduite que l'on assume et que l'on justifie par le RTO exigé. Ce n'est jamais un rabais négocié sur les 72–108 k€ du site primaire : un fournisseur qui accorde « 40 % sur le second site » vend une remise, pas une capacité de reprise, et la note ne peut pas démontrer la seconde avec la première. Les 30–40 k€ de la fiche s'obtiennent ainsi — des baies de capacité réduite, chiffrées sur la grille publique ci-dessous — et non par abattement ; c'est au groupe qui les emploie de dire **quelle capacité il achète et pourquoi son RTO l'autorise**.

**Adossement des fourchettes à des grilles publiques, consultées le 3 décembre 2026.** Les fourchettes de l'atelier tiennent ; voici sur quoi elles s'appuient, pour qu'un groupe puisse les défendre :

| Poste | Grille réelle | Recalcul sur trois ans | Lecture de la fourchette de l'atelier |
|---|---|---|---|
| Baie dédiée 42U en colocation | **2 kVA ≈ 975 €/mois**, **4 kVA ≈ 1 350 €/mois** — RedHeberg, grille 2026 (redheberg.fr/pro/colocation-baie-paris) | Deux baies : **70,2 k€** (2 kVA) à **97,2 k€** (4 kVA) | La fourchette **72–108 k€** tient ; elle couvre la baie 4 kVA avec une marge de connectivité |
| Énergie de la baie, hors forfait | **150 à 260 € par kVA et par mois** — DataColoc, 2026 | 4 kVA (deux baies de 2 kVA) : 600–1 040 €/mois, soit **21,6–37,4 k€** ; 8 kVA : **43,2–74,9 k€** | La ligne **35–40 k€** se lit donc au **haut** de la grille pour deux baies de 2 kVA — et **du simple au double** si la puissance souscrite ou le forfait changent |
| Machine virtuelle 4 à 8 vCPU, France | **87 €/mois** (4 vCPU / 16 Go) à **173 €/mois** (8 vCPU / 32 Go) — OVHcloud, gamme B3, France (blog.ovhcloud.com/fr/posts/public-cloud-pricing-update-october-2026/) | 45 instances × 36 mois : **141 k€ à 280 k€** | La fourchette **240–360 k€** se situe au-dessus : elle porte les postes qu'une fiche de VM nue ne contient pas — qualification HDS, stockage, réseau, sauvegarde, support. Un groupe qui part de la grille publique doit donc **nommer ces postes**, pas conclure sur les 141 k€ |

**Ce que cet adossement apprend, et qui vaut plus que les chiffres** : le même objet — une baie, une instance — varie **du simple au double** selon ce qu'on souscrit (puissance, énergie forfaitaire ou refacturée, engagement, qualification HDS). Un comparatif qui compare des prix sans comparer les **périmètres de contrat** ne compare rien. Et les 240–360 k€ de l'IaaS ne sont pas contredits par les 141–280 k€ calculés : l'écart entre les deux est exactement la liste des postes que la fiche publique ne facture pas séparément.

**Une précision de lecture sur la ligne IaaS.** Les « 45 instances équivalentes » sont le **dimensionnement de l'offre** — des instances calibrées sur la charge réelle — et non le nombre de machines virtuelles de la salle, qui reste 180 : on ne loue pas 180 instances tournant à 12 % d'utilisation. C'est la politique de dimensionnement du piège n°6 du M03, appliquée à une facture.

## Rôles — le conflit est le sujet

Chaque groupe répartit **quatre mandats** — coût et dette technique, conformité, empreinte, disponibilité. **Aucune option ne satisfait ces quatre mandats, auxquels s'ajoute le RSSI** : le livrable doit dire ce que chacun gagne et ce que chacun concède. Un groupe de trois fusionne les rôles **DSI** et **exploitation** — jamais la **conformité** et l'**empreinte** : ce sont les deux pôles du conflit.

Le cinquième rôle du tableau est le **RSSI**, et il doit avoir un porteur : dans un groupe de quatre, la sécurité est rattachée à l'**exploitation** et le groupe l'annonce en soutenance (« le RSSI, c'est moi ») ; dans un groupe de cinq, elle se tient à part. **Un critère à 10 points sans porteur explicite est un critère que personne ne remplit** — c'est le cas le plus fréquent.

| Rôle | Ce qu'il défend | Ce qu'il ne peut pas accepter | Ce qu'il apporte au livrable |
|---|---|---|---|
| **DSI — coût et dette technique** (Marc Hellio) | Le coût complet à trois ans, la tenue du calendrier du marché, la capacité de l'équipe à exploiter ce qu'on choisit | Une option dont le coût de sortie n'est pas chiffré, ou qui exige une refonte que trois développeurs ne porteront pas | Les hypothèses de coût et la section « conditions de réussite » |
| **DPO — conformité HDS** (Sophie Vaugelas) | La certification de l'hébergeur **pour les activités qu'il exerce réellement**, la localisation des données et des sauvegardes au sens de l'art. R.1111-9-1 CSP, les sous-traitants ultérieurs, la réversibilité, la durée de conservation | Toute dérogation, tout certificat de version 1.1 (périmé depuis le 16 mai 2026), tout hébergement hors UE/EEE, et toute option dont la conformité dépend de travaux non financés | La porte éliminatoire et la section « options écartées » |
| **RSE — empreinte** (Ingrid Tavares) | La fabrication autant que l'usage, le taux d'utilisation, le PUE réel contre le PUE annoncé, le réemploi du matériel existant | Un achat neuf de matériel quand le parc de 2014–2018 peut encore servir | Le critère empreinte et ses hypothèses chiffrées |
| **Exploitation — disponibilité** (Nolwenn Priou) | L'astreinte, les fenêtres de maintenance, le RTO et le RPO (*Recovery Time Objective* / *Recovery Point Objective* : durée d'interruption et perte de données acceptables), le test de restauration | Une option à site unique qui laisse le RTO et le RPO non écrits, ou qui l'oblige à tout réapprendre | La section « risques » et le critère disponibilité |
| **RSSI — sécurité** (Hervé Danet, RSSI externalisé, deux jours par mois) | La surface d'attaque, la patchabilité, les fins de support (pare-feu, SQL Server 2016), la segmentation entre environnements | Un environnement dont personne ne peut dire qui le patche ni quand le support s'arrête — c'est exactement l'état du pare-feu et de la base aujourd'hui | La ligne Sécurité de la grille et le risque « fin de support » de la section 5 |

**Cartographie des conflits à faire apparaître** — chaque ligne est une phrase attendue en soutenance :

| Tension | Le conflit | Ce qu'une bonne note fait |
|---|---|---|
| Réemploi contre fiabilité | La RSE veut **réemployer les 28 machines** — 7 en production, les autres en réserve, en pièces ou dans les environnements non productifs — plutôt que d'acheter 7 machines neuves ; l'exploitation objecte que 8 à 12 ans sans garantie, c'est une panne sans recours | Réemploi **des machines conservées**, avec un plan de remplacement échelonné et un stock de pièces — pas un maintien des 28 en production : le premier geste d'économie du dossier, c'est la consolidation, et il retire 21 machines de la salle |
| Conformité contre coût | La DPO impose un hébergeur certifié, le DSI paie la certification dans le loyer | Le surcoût HDS se compare au coût d'une non-conformité, pas au prix le plus bas |
| Reprise contre empreinte | L'exploitation veut un second site ; la RSE voit du matériel et de l'énergie en double | Un site de reprise proportionné au RTO exigé, pas une copie de la production |
| Refonte contre délai | Le PaaS supprimerait l'exploitation mais suppose une refonte du monolithe | Le PaaS se garde comme trajectoire contractuelle, pas comme cible 2028 |

## Livrable attendu — la note de recommandation

**Deux pages A4 maximum, tableaux compris**, déposées dans le document partagé du groupe **à 17h00**. Chaque chiffre porte son hypothèse ; les données manquantes sont signalées comme telles, pas comblées.

| Section | Contenu exigé |
|---|---|
| **1. Contexte et contraintes** | 10 lignes : ce qui est décidé (Adhéo sort de la salle), ce qui contraint (HDS, monolithe, effectif de développement, calendrier), ce qui est **hors périmètre** et pourquoi |
| **2. Options retenues et écartées** | Tableau : option \| compatible oui/non \| **la raison en une phrase**, adossée à un fait du cas ou à la porte HDS |
| **3. Tableau comparatif pondéré** | Tableau : critère \| poids (somme = 100) \| note par option \| note pondérée \| **total par option**. Une ligne de justification par poids choisi |
| **3 bis. Test de sensibilité** | Une ligne sous le tableau : ±10 points sur les deux critères les plus lourds — **le classement tient / ne tient pas**, et ce que cela change pour celui qui décide |
| **4. Recommandation** | **Une seule phrase**, au format imposé ci-dessous. Aucune deuxième phrase |
| **5. Conditions de réussite et risques** | Trois conditions de réussite et trois risques, **chacun avec le rôle qui le porte** parmi les acteurs du cas |
| **6. Révision de l'AIPD et du registre (art. 30)** | Cinq lignes, pas une AIPD refaite : la liste des **entrées qui changent** — le sous-traitant hébergeur et sa chaîne, la localisation du stockage et des sauvegardes, les mesures de sécurité, la durée de conservation — et qui les met à jour, avec quelle échéance. Un changement d'hébergeur impose cette révision : le registre décrit *qui* traite *où*, et l'AIPD décrit les risques réévalués ; signer la migration sans les réviser laisse les deux documents faux le jour de la mise en service |

**Format imposé de la recommandation** :

> « Nous recommandons **[option]** pour **[périmètre]** à l'horizon **[échéance]**, parce que **[raison chiffrée 1]** et **[raison chiffrée 2]**, à condition que **[condition éliminatoire]** et que **[condition de réussite]**. »

Le format oblige à nommer le périmètre (Adhéo seul), l'échéance, deux preuves, et la condition sans laquelle la décision s'effondre. Une phrase qui ne contient pas de chiffre n'est pas recevable.

