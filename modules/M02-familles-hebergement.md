# M02 — Cinq façons d'héberger, cinq partages de responsabilité

*M01 a radiographié ce dont un environnement est fait ; ce module répond à une autre question : **qui tient chaque couche** quand vous ne la tenez plus vous-même — et **qui porte l'empreinte** qui va avec. La carte produite ici est celle que M03 chiffrera et que M05 utilisera pour recommander une solution pour Adhéo.*

## Objectifs

- Placer les cinq familles d'hébergement — sur site, colocation, IaaS, PaaS, SaaS — sur une même carte à sept lignes et dire, pour chacune, ce que l'organisation garde et ce qu'elle délègue.
- Distinguer ce que le prestataire **exploite** de ce qu'il **mesure**, et nommer qui peut réellement réduire l'empreinte dans chaque famille.
- Décider, pour une charge donnée, entre machine virtuelle, conteneur et serverless en sachant quel gaspillage chaque modèle crée ou déplace.
- Utiliser le monolithe Adhéo comme contrainte de choix : repérer la famille qu'il interdit, celle qu'il rend chère, celle qu'il tolère.
- Démontrer trois idées reçues qui font signer un marché d'hébergement sur le seul prix.

## Contenu

### 1. Cinq familles, sept lignes : la carte du partage de responsabilité

Les modèles de service et de déploiement sont ceux du cours *Typologies d'architectures* (module 4) : on ne les redéfinit pas, on regarde **où passe la frontière, couche par couche**, et ce que ce déplacement fait à l'exploitation et à l'empreinte. Les cinq familles d'hébergement :

- **Sur site** (*on-premise*) — le bâtiment, le matériel et son exploitation sont à vous. La salle de Rennes de Keralan en est une : 45 m², 28 serveurs physiques livrés entre 2014 et 2018.
- **Colocation** — vous louez une baie et un raccordement dans un datacenter qui n'est pas le vôtre : il fournit l'énergie, le froid, la sécurité physique et la connectivité. **Le matériel reste à vous**, à vos frais et sous votre responsabilité.
- **IaaS** — vous louez la machine, vous gardez le système.
- **PaaS** — vous gardez l'application, le système est fourni.
- **SaaS** — vous gardez les données et les usages.

| Ligne | Sur site | Colocation | IaaS | PaaS | SaaS |
|---|---|---|---|---|---|
| Bâtiment, énergie, froid | Vous | Prestataire | Prestataire | Prestataire | Prestataire |
| Matériel (serveurs, stockage, réseau) | Vous | **Vous** | Prestataire | Prestataire | Prestataire |
| Hyperviseur / orchestrateur | Vous | Vous | Prestataire | Prestataire | Prestataire |
| Système d'exploitation | Vous | Vous | **Vous** | Prestataire | Prestataire |
| Runtime (moteur d'exécution : .NET, JVM, serveur web) | Vous | Vous | **Vous** | Prestataire | Prestataire |
| Application (code, version, correctifs) | Vous | Vous | Vous | **Vous** | Prestataire |
| Données (contenu, sauvegardes, effacement) | Vous | Vous | Vous | Vous | **Vous** |

Cette carte est un **repère de travail, pas une norme** : aucun référentiel n'énumère les couches de cette façon.

Trois choses que cette carte apprend, et qu'aucune plaquette commerciale ne dit :

1. **La frontière n'est pas un escalier.** Elle se déplace ligne par ligne : en colocation vous déléguez le bâtiment mais gardez le matériel ; en IaaS vous déléguez le matériel mais gardez le système, donc les correctifs, donc la dette de mise à jour.
2. **La ligne « données » ne se délègue jamais.** Le prestataire est **sous-traitant**, au sens de l'**article 4 §8 du RGPD** ; **Keralan reste responsable de traitement**. Ce n'est pas une nuance de vocabulaire : le sous-traitant agit sur instruction documentée, ne décide ni des finalités ni des durées, et répond de ce qu'il fait des données — il ne les possède pas, et il ne les gouverne pas.
3. **La carte ne dit pas tout.** Elle ne dit ni qui est tenu de rétablir le service et en combien de temps (disponibilité et reprise sont des critères de M03), ni qui a le droit d'auditer, ni par quel chemin on sort. Ces trois-là sont contractuels, pas techniques — c'est l'objet de l'encadré cybersécurité.

**La sixième case, celle qui n'est jamais classée.** Ce n'est pas une sixième famille : c'est une **famille sans nom, donc sans engagement**. Le portail adhérent de Keralan est de l'hébergement mutualisé chez un prestataire régional, à 30 €/mois, sans mesure ni engagement de performance, et il n'entre proprement dans aucune des cinq familles d'hébergement. Peu importe la case où on le range — le plus souvent dans la descendance du PaaS : ce qui compte est qu'**aucun contrat ne dit ce qu'il délègue, ni ce qu'il mesure**. C'est la case la moins gouvernée de toutes, parce que personne ne l'a jamais nommée dans un marché.

**La région n'est plus un confort de réglage — et c'est nouveau.** Depuis le **26 septembre 2026**, l'article **R.1111-9-1** du Code de la santé publique — décret n° 2026-209 du **24 mars 2026**, sur le fondement de l'article 32 de la loi SREN — impose que les données de santé soient **stockées exclusivement dans un État membre de l'Union européenne ou partie à l'EEE**, et traite un **accès à distance depuis un pays tiers** comme un **transfert** de données (adéquation ou garanties RGPD), l'hébergeur devant publier une **cartographie de ses transferts et de ses accès distants hors UE/EEE**. Ce que cela change, famille par famille :

| Famille | Ce que le choix de région décide désormais |
|---|---|
| Sur site, colocation en France | La localisation est acquise par construction — mais les accès d'administration à distance se vérifient quand même |
| IaaS | La région est un paramètre de commande : une région hors UE/EEE est **éliminatoire**, et un support ou une administration depuis un pays tiers est un **transfert à encadrer** |
| PaaS | Idem, plus le piège des services managés qui répliquent hors région par défaut — sauvegardes, journaux, files de messages |
| SaaS | La localisation dépend des sous-traitants ultérieurs et des sauvegardes : la **clause de localisation** et la **description des prestations** sont les pièces à exiger — la cartographie ne décrit que les transferts et les accès distants |
| Le portail mutualisé | Personne ne sait où il est — et c'est exactement le problème |

Conséquence de méthode : **la localisation ne se pondère pas, elle se vérifie avant de comparer.** C'est un critère de porte, au même titre que l'HDS (*hébergement de données de santé*) — une option qui ne peut pas garantir le stockage dans l'UE/EEE ne se note pas, elle s'écarte (voir M05, où la localisation entre dans la porte éliminatoire et non dans la grille pondérée).

**La preuve du stockage n'est pas la cartographie, et l'on confond souvent les deux pièces.** La **cartographie** publiée par l'hébergeur décrit ses **transferts et ses accès distants hors UE/EEE** : c'est une carte des flux, pas une carte des lieux. Le **lieu de stockage** se prouve autrement — par la **clause de localisation** du contrat et par la **description des prestations**, qui nomment le site où tournent la production, les sauvegardes et les répliques. Demander une cartographie pour répondre à « où sont mes données ? » revient à demander un plan des routes pour savoir où l'on habite.

**Ce que le contrat doit contenir, la loi le fixe déjà.** L'article **R.1111-11** du Code de la santé publique impose au contrat d'hébergement de préciser, dès qu'un accès depuis un pays tiers est possible : les **législations étrangères susceptibles d'imposer un tel accès** — ou l'absence de législation applicable —, l'existence d'une **décision d'adéquation** ou, à défaut, les **garanties de l'article 46** du RGPD, les **mesures d'atténuation** mises en œuvre par l'hébergeur, et l'**évaluation des risques résiduels**. Autrement dit : les clauses que l'atelier fait rédiger ne s'inventent pas, elles se recopient — un marché qui ne les reprend pas est incomplet avant d'être discutable.

**Exemple DevOps.** Karim Benali veut livrer sans demander une machine à chaque fois. Sur site, cette demande devient un ticket pour Nolwenn Priou, et le refus implicite se paie en délai de livraison. En IaaS ou PaaS, la même demande devient un libre-service qui répond sans passer par l'exploitation — et personne ne supprime ce qui a été créé. La famille ne change pas le besoin ; elle change **qui peut dire oui**, et **qui doit dire non** plus tard.

**Exemple — La carte des quatre options de Keralan**

Placez les quatre options du marché d'hébergement de Keralan sur la matrice du §1 — **(A) rénovation sur site**, **(B) colocation chez un hébergeur tiers**, **(C) IaaS**, **(D) PaaS** — en cochant ligne par ligne qui tient quoi. À chaque option, posez deux fois la même question : « qui mesure l'énergie de cette ligne ? » puis « qui peut encore l'éteindre ? ».

Le curseur de responsabilité descend d'une colonne à l'autre. Une seule ligne refuse de bouger dans les quatre cas — les **données**, qui restent à Keralan ; et deux lignes quittent la carte en (D) — le système et le runtime, qui ne passent pas à un autre responsable : ils cessent purement et simplement d'être de votre ressort.

En (D), la ligne « système d'exploitation » et la ligne « runtime » quittent la colonne de Keralan — donc la ligne où Nolwenn Priou agit aujourd'hui, celle qu'elle patche, celle dont elle connaît les chiffres par cœur. La question de la journée cesse alors d'être « qui héberge ? » pour devenir « **qui peut encore éteindre quelque chose, et qui peut le prouver ?** » — ce que le plan de sobriété de la direction rend légitime, et ce qu'aucun prix ne mesure.

⚠️ Ne concluez pas ici sur (A) et (B) : leur éligibilité au regard de l'**HDS** est traitée en §4 et en atelier — cet exemple montre la frontière, l'atelier **filtre par conditions** : une option ne tombe que sur une contrainte nommée, jamais sur une impression. Et l'on n'y demande pas un logo : on y demande un **certificat**, ses **activités couvertes** et ses **sites**, vérifiés sur la liste publiée par l'Agence du numérique en santé.

### 2. L'empreinte entre dans le partage de responsabilité

Un contrat d'hébergement répartit trois choses : le travail, le risque et **la mesure**. Les deux premières sont toujours négociées ; la troisième, presque jamais — et c'est pourtant celle qui décide si une organisation peut encore tenir son propre plan de sobriété.

| Famille | Qui mesure l'énergie | Qui peut la réduire | Qui porte la fabrication du matériel |
|---|---|---|---|
| Sur site | Vous — un compteur dédié (Keralan : 310 MWh/an, facture 42 k€/an) et un PUE **jamais mesuré** | Vous : éteindre, redimensionner, fermer la salle | Vous — et la durée de vie décide de l'amortissement |
| Colocation | Le prestataire (sous-compteur de baie, PUE global) — à exiger dans le contrat | Vous : nombre de serveurs, extinction, remplacement | Vous aussi : le matériel reste le vôtre |
| IaaS | Le prestataire, à la facturation — rarement par machine virtuelle dans le contrat | Vous : taille, nombre, région, extinction | Le prestataire, sur un parc mutualisé — donc diluée et invisible pour vous |
| PaaS | Le prestataire, à l'unité de service | Vous : plan, région, volumes | Le prestataire |
| SaaS | Le prestataire seul | Vous : presque rien, sinon le volume et le choix de l'offre | Le prestataire |

**La règle à retenir : plus vous montez dans les familles, plus vous perdez la capacité de mesurer l'empreinte — et vous ne perdez jamais la responsabilité de la porter.** Déléguer l'exploitation n'a jamais délégué la responsabilité : celle qu'Ingrid Tavares devra porter devant la direction quand le plan de sobriété passera la revue budgétaire. D'où la contrepartie obligatoire, la même pour les quatre options du marché : **la clause de mesure**. Sans elle, Ingrid Tavares n'a — comme aujourd'hui — aucun chiffre à opposer à un fournisseur.

**Exemple Data.** Le POC de détection de fraude tourne sur GPU en cloud public : 5 000 €/mois depuis six mois, résultat non concluant. La famille choisie rend son empreinte **invisible pour Keralan** : pas un kilowattheure, pas une heure de GPU dans les mains de Nolwenn, une ligne de facture et rien d'autre. L'**AIPD** (analyse d'impact sur la protection des données) en cours sur ce même traitement ne demande pas une consommation — elle documente les **risques que le traitement fait peser sur les personnes** : quelles données, qui peut y accéder, chez quels sous-traitants, avec quels transferts, et quelles mesures les ramènent à un niveau acceptable. C'est précisément ce que cette famille met hors de portée : personne, chez Keralan, ne sait où tourne le GPU ni qui y accède. Le levier n'est donc pas technique ici, il est **contractuel** (une métrique de consommation et la chaîne de sous-traitants au contrat) et **de périmètre** (ce qu'on autorise à tourner).

**Exemple DevOps.** Les deux livraisons mensuelles d'Adhéo tournent aujourd'hui sur des machines que Nolwenn connaît une par une. Passer en IaaS ne change ni le nombre de livraisons ni le code : cela change le fait que la machine soit créée par un développeur, sans que personne ne la voie apparaître. Le gaspillage n'a pas disparu, il a changé de famille — d'un capital visible dans une salle à une ligne variable que personne ne relit en fin de mois.

### 3. VM, conteneur, serverless : trois façons de gaspiller

Trois unités d'exécution — machine virtuelle, conteneur, serverless (FaaS) — vues dans *Typologies d'architectures* ; ici, on ne regarde qu'une chose : **la forme du gaspillage que chacune crée**. Le tableau se lit donc en gaspillage, pas en fiche technique.

| Modèle | Ce qui tourne quand il n'y a aucune charge | Ce qu'il évite | Ce que ça ajoute en gaspillage |
|---|---|---|---|
| Machine virtuelle | Un système complet : noyau invité, agents, mises à jour — mémoire et processeur restent réservés | Rien, sauf à l'éteindre | La dette de correctifs sur chaque système, y compris ceux qui ne servent à personne ; c'est le modèle de Keralan aujourd'hui |
| Conteneur | L'hôte, plus les images stockées | La multiplication des systèmes complets, et la survie d'un environnement après sa tâche : on le détruit | Un orchestrateur — l'outil qui place et redémarre les conteneurs — et un registre d'images à tenir : une charge d'exploitation déplacée, pas supprimée |
| Serverless | Rien : on ne paie qu'à l'exécution | Le serveur allumé à vide, et le dimensionnement à préparer d'avance | L'invocation appelée pour rien, et le temps de réveil payé à chaque appel ; la dépendance à l'éditeur se paie à la sortie, pas en kilowattheures |

**Le gaspillage ne disparaît jamais : il se déplace.** Sur site, il s'appelle 180 machines virtuelles à 12 % d'utilisation. En conteneur, il s'appelle un registre d'images qui grossit et un orchestrateur que personne n'administrait avant. En serverless, il s'appelle une fonction appelée sans arrêt pour trois lignes de calcul. Choisir un modèle, c'est choisir **la forme du gaspillage qu'on saura surveiller**.

**Exemple Data.** L'entraînement du modèle de fraude de Keralan est une charge **par vagues** — quelques heures, puis plus rien — et le score une opération quotidienne. Une machine GPU allumée en continu pour un entraînement qui ne tourne que quelques heures par mois est le gaspillage type du modèle « VM » ; un conteneur GPU créé pour la vague puis détruit, ou une fonction déclenchée à l'arrivée des données, décident d'un tout autre profil de consommation. Le modèle ne rend pas la charge plus sobre : il rend le **temps mort** facturable ou non.

**Exemple DevOps.** Un environnement de test créé pour une branche et détruit après la fusion : en conteneur il ne laisse rien, en machine virtuelle il laisse un système à patcher que personne ne supprime, en PaaS il laisse une ligne de facture qui ne s'arrête pas d'elle-même. Ce n'est pas une question d'outil, c'est une question de **qui possède la fin de vie** de l'environnement.

### 4. Le monolithe Adhéo comme critère de choix — et trois idées reçues

Adhéo, c'est un monolithe **ASP.NET Web Forms** sur **SQL Server 2016**, trois développeurs et un alternant, deux livraisons par mois, aucune conteneurisation. Ce n'est pas un détail de mise en œuvre : c'est **un critère de choix d'hébergement**, et il élimine plus d'options que le prix.

| Question à se poser | Réponse pour Adhéo |
|---|---|
| Peut-on le découper en fonctions ? | Sans une refonte que trois développeurs et un alternant ne porteront pas avant l'échéance du marché : le serverless n'est pas une option d'hébergement pour Adhéo, c'est un **projet**. |
| Peut-on le pousser tel quel en PaaS ? | Le langage n'est pas l'obstacle : une offre managée peut encore héberger du .NET Framework 4.8 sans réécriture. Ce qui bloque est ailleurs — **SQL Server 2016**, hors support depuis le 14 juillet 2026, dont une base managée ne laisse pas choisir la version du moteur, et le modèle économique par instance appliqué à un bloc qu'on ne découpe pas. |
| Peut-on le poser en IaaS sans rien changer ? | Oui — et c'est le piège : on transporte 180 machines à 12 % dans un datacenter plus efficace. Le gain viendra du dimensionnement et de l'extinction, pas du déménagement. |
| Peut-on rester sur site ou en colocation ? | Pas de la même façon. La **colocation** est éligible : elle correspond à l'**activité 1** du référentiel HDS — « la mise à disposition et le maintien en condition opérationnelle des **sites physiques** permettant d'héberger l'infrastructure matérielle du système d'information » — que le site d'accueil doit détenir. Mais **la certification ne se transfère pas** : « chacun est certifié pour les activités qu'il réalise lui-même ». En baie dédiée, Keralan continue d'opérer l'infrastructure matérielle (activité 2), l'infrastructure virtuelle (3), la plateforme applicative (4), l'administration et l'exploitation (5) et la sauvegarde (6) : il en reste responsable couche par couche, et il devrait être certifié pour celles qu'il exerce **pour le compte d'un tiers** — ce qui n'est pas son cas, puisqu'il traite ses propres données pour son propre compte. Le **sur site** n'est donc pas écarté par l'HDS : il est écarté par une **décision de financement** de la direction — travaux et engagement pluriannuel refusés —, à laquelle s'ajoutent la fin de vie d'un matériel de 2014-2018 et la prudence. |

**Trois idées reçues à démonter.**

1. **« Le cloud est toujours plus sobre. »** Rien dans le cas ne permet de l'affirmer : ni le PUE de la salle (jamais mesuré), ni la consommation réelle des offres ne sont connus. Ce que l'on sait, c'est que la salle tourne à 12 % — et que la mutualisation ne change pas ce taux chez vous, elle le rend invisible. La sobriété d'une famille **se mesure**, elle ne se présume pas.
2. **« Le sur site est toujours plus cher. »** Keralan paie 42 k€/an d'énergie pour 12 % d'utilisation, avec des onduleurs de 2015, deux groupes de froid de 2011, et vingt-huit serveurs à renouveler. Ce coût-là n'est pas bas : il est **inconnu**. Sans PUE, sans mesure par application, personne ne sait ce que coûte une machine virtuelle ici. Un coût non mesuré n'est pas un coût faible — c'est un coût non arbitrable.
3. **« Mutualiser suffit. »** Le portail adhérent est déjà mutualisé, à 30 €/mois, sans mesure ni engagement de performance : mutualisé, donc pas cher, et pourtant impossible à prouver devant la DPO. La mutualisation améliore le rendement d'un datacenter ; elle ne corrige pas le dimensionnement d'une application.

Pour la suite : c'est cette carte, complétée des contraintes d'Adhéo, qui devient la grille de comparaison de M03 — et la matière de la recommandation de M05.

### 🔒 Cybersécurité

Le partage de responsabilité est d'abord un partage de **sécurité** : le prestataire protège la couche qu'il tient, vous gardez vos identités, vos accès, votre application et vos données. Ce qu'une délégation fait perdre n'est jamais la responsabilité — c'est la **preuve** : d'où la nécessité de dessiner la frontière avant de signer, pas après.

- **Responsabilité partagée, explicitement.** Un hébergeur qui « assure la sécurité » sans dire de quoi ne s'engage à rien. La question utile est ligne par ligne, celle de la carte du §1 : qui applique les correctifs du système, qui durcit l'hyperviseur, qui protège l'interface d'administration, qui notifie un incident et dans quel délai. Chez Keralan, Hervé Danet segmentera et refusera ce qui n'est pas patchable — cela se traduit en clauses, pas en bonnes intentions.
- **HDS et localisation.** Adhéo traite des données de santé : l'hébergement doit relever d'un hébergeur **certifié HDS**, pour l'**activité** qu'il exerce — la certification porte sur le prestataire et sur l'activité qu'il réalise, elle ne couvre ni ne certifie votre système d'information, et **elle ne se transfère pas** (détail ci-dessous). Deux conséquences que l'on confond : elle ne dit rien de la sécurité d'Adhéo, dont les identités, le code et la segmentation restent chez Keralan ; et elle ne couvre pas les composants qu'on a oubliés dans le périmètre — chez Keralan, les sauvegardes (prestataire à Vannes), l'environnement de recette s'il contient des données réelles, et le POC de fraude s'il touche à des dossiers. Un composant oublié défait la conformité de l'ensemble. Depuis le **26 septembre 2026**, la localisation s'ajoute à cette porte : stockage exclusivement dans l'UE ou l'EEE, accès distant depuis un pays tiers traité comme un transfert (art. R.1111-9-1 CSP, cf. §1).
- **Chiffrement et détention des clés.** Chiffrer au repos ne protège de rien si le prestataire détient la clé : **qui détient la clé décide qui peut lire**. C'est un arbitrage explicite entre confort d'exploitation et maîtrise, à trancher dans le marché, avec la rotation et la séparation des rôles. Sophie Vaugelas ne signera pas une clause qui laisse la clé sans titulaire nommé.
- **Réversibilité et sortie.** Vue dans *Typologies d'architectures* comme un enjeu de choix ; ici, elle devient une clause — formats, délais, sort des sauvegardes et des images, effacement certifié à la sortie (méthode en M04, NIST SP 800-88). Ce qui n'est pas écrit au contrat ne se négocie plus à la sortie, précisément au moment où l'on n'a plus de levier.
- **Sous-traitants ultérieurs.** La DPO exige de documenter localisation, sous-traitants ultérieurs, réversibilité et durée de conservation. Le socle est à l'**article 28 §2 du RGPD**, et ce n'est pas une clause de notification : le sous-traitant ne peut recruter un autre sous-traitant qu'avec l'**autorisation écrite préalable** du responsable de traitement, **générale ou spécifique** ; si l'autorisation est **générale**, le responsable doit être **informé des changements envisagés** et disposer d'un **droit d'opposition**. Une simple clause de « notification » ne satisfait donc pas le texte : il faut une autorisation, et la porte de sortie qui va avec. Un hébergeur certifié dont vous ignorez la chaîne de sous-traitance n'est pas un hébergeur gouverné.

**HDS : ce que la certification couvre, ce qu'elle ne transfère pas.** Le référentiel est aujourd'hui en **version 2.0**, approuvé par l'**arrêté du 26 avril 2024**, publié au *Journal officiel* du **16 mai 2024**, et cet arrêté **modifie l'arrêté du 11 juin 2018** — il ne le remplace pas. Un certificat délivré au titre de la **version 1.1 n'est plus valable depuis le 16 mai 2026**. Une version 2.1 était annoncée pour octobre 2026 : elle n'était **pas publiée au 3 décembre 2026** — à revérifier avant la séance.

Le référentiel énumère **six activités certifiables**, et c'est cette numérotation qui fait la nuance. Voici les intitulés, dans les termes du Code de la santé publique (art. L.1111-8) et non en abrégé — un marché qui cite « infrastructure matérielle » sans dire ce que l'activité couvre ne peut pas se vérifier :

1. **La mise à disposition et le maintien en condition opérationnelle des sites physiques** permettant d'héberger l'infrastructure matérielle du système d'information. **C'est l'activité de la colocation** : elle est certifiable, et un site d'accueil peut l'être.
2. La mise à disposition et le maintien en condition opérationnelle de l'**infrastructure matérielle** du système d'information.
3. La mise à disposition et le maintien en condition opérationnelle de l'**infrastructure virtuelle**.
4. La mise à disposition et le maintien en condition opérationnelle de la **plateforme d'hébergement d'applications**.
5. L'**administration et l'exploitation du système d'information** contenant les données de santé.
6. La **sauvegarde des données de santé, notamment leur conservation dans le cadre d'un archivage électronique** — la précision de l'archivage vient du décret de mars 2026, qui la rattache à cette sixième activité.

**La certification ne se transfère pas** : « chacun est certifié pour les activités qu'il réalise lui-même ». Un hébergeur certifié pour l'activité 1 vous garantit un site ; il ne certifie rien des activités 2 à 6 dès lors que c'est **vous** qui les exercez. En baie dédiée, un client qui coloque ses propres serveurs reste donc **responsable** de l'infrastructure matérielle, de l'infrastructure virtuelle, de la plateforme applicative, de l'administration et de l'exploitation et de la sauvegarde — et il doit être **certifié pour celles qu'il exerce pour le compte d'un tiers**. C'est la phrase que la plaquette commerciale ne dit jamais : *l'hébergeur est certifié, donc c'est conforme* est faux ; la bonne formulation est *l'hébergeur est certifié pour le site, et je réponds des couches que j'opère*.

**Keralan n'est pas dans cette situation.** La mutuelle héberge ses propres données pour son propre compte, pas pour le compte de tiers : elle n'exerce pas une activité d'hébergement au sens du référentiel et n'a donc pas à être certifiée pour cela. La salle de Rennes n'est pas certifiée, mais ce n'est pas l'HDS qui la condamne. Si la direction en sort, c'est pour d'autres motifs, qui sont des faits du cas : le **financement des travaux** et de l'engagement pluriannuel a été refusé, le **matériel de 2014-2018 arrive en fin de vie**, et la **prudence** commande de ne pas fonder une conformité sur un budget non voté.

**La sanction, et la pièce qu'on exige d'un candidat.** Héberger des données de santé sans la certification est puni par l'**article L.1115-1 du Code de la santé publique** : **trois ans d'emprisonnement et 45 000 € d'amende**. La sanction ne vise pas Keralan, qui n'héberge pas pour autrui — elle explique en revanche pourquoi « nous ne sommes pas certifiés mais nous sommes très sérieux » ne se discute pas dans un marché. Et la pièce à exiger d'un candidat n'est pas un logo sur une plaquette : c'est son **certificat**, rapproché de la **liste des hébergeurs certifiés publiée par l'Agence du numérique en santé**, avec les **activités couvertes** et les **sites** concernés, dans la **version** du référentiel en vigueur. Un certificat qui ne couvre pas l'activité utilisée ne vaut pas pour cette activité ; un logo sans numéro d'activité ne prouve rien, et il ne se vérifie pas.

## Atelier

**« Quelle famille pour Adhéo ? »** · *15 min, en binômes*

Marc Hellio doit arrêter la liste des options qu'il mettra au marché d'hébergement avant l'été. Trois contraintes, toutes tirées du cas :

- **le monolithe** — ASP.NET Web Forms et SQL Server 2016, aucune conteneurisation, trois développeurs et un alternant, deux livraisons par mois ;
- **la conformité** — Adhéo traite des données de santé : l'hébergement doit relever d'un hébergeur certifié HDS **pour l'activité qu'il exerce** (activité 1, les sites physiques, pour une colocation ; activité 1 et au-delà pour un IaaS). Ni la colocation ni l'IaaS ne sont écartées d'avance : chacune doit démontrer que son hébergeur est certifié pour l'activité qu'elle utilise, **et dire quelles activités restent à la charge de Keralan**. La rénovation de la salle de Rennes n'est pas financée par la direction — c'est une **décision**, pas une impossibilité ;
- **le gaspillage** — 180 machines virtuelles à 12 % d'utilisation : l'objectif n'est pas de transporter le problème dans un datacenter plus efficace.

**Consigne.** Deux exigences, et rien de plus :

1. **Placez** les quatre options de Keralan sur la carte du §1 et **surlignez les deux lignes seules** — le système et le runtime d'un côté, la mesure de l'autre.
2. **Écartez** celles qui ne passent pas, en nommant à chaque fois **la contrainte qui écarte** et non le prix. Pour la colocation, n'écrivez pas son élimination : écrivez **la condition d'éligibilité HDS** que vous exigez du site d'accueil, avec la pièce qui la prouve — le certificat et ses activités couvertes, vérifiés sur la liste de l'Agence du numérique en santé.

**La clause de mesure de l'empreinte** (quelle métrique, à quelle granularité, à quelle fréquence, et la question au fournisseur qui la rend vérifiable) se rédige **collectivement, en restitution** — chaque binôme repart avec la même. **La cinquième ligne**, le portail adhérent, s'ajoute de la même façon : c'est ce que le marché n'a pas nommé, et cela se dit une fois pour le groupe, pas quatre fois en salle.

**Livrable par binôme :** la grille des quatre options (option × ce qu'elle délègue × ce qu'elle garde × la condition de maintien ou le motif d'écartement) et une phrase par option écartée.

## Banque d'exercices

*Modalité : en binômes ou en sous-groupes ; les exercices marqués (optionnel) sont à traiter après la journée, si le temps le permet.*

**1. Les quatre clauses à exiger avant de signer** · *15 min* — Keralan

Rédigez quatre clauses à faire figurer dans le marché d'hébergement d'Adhéo : (a) **mesure de l'empreinte** (quelle métrique, à quelle granularité, à quelle fréquence), (b) **localisation et sous-traitants** (déclaration, information des changements), (c) **réversibilité** (formats, délai, coût de sortie), (d) **effacement à la sortie** (méthode, attestation). Pour chacune, écrivez la question dont la réponse est **vérifiable** — pas une promesse commerciale. Puis désignez celle que vous refuseriez de retirer du marché, même si elle coûte. **Deux garde-fous avant de rédiger** : la clause (b) n'est pas libre — l'**article 28 §2 du RGPD** impose une **autorisation écrite** des sous-traitants ultérieurs et, si elle est générale, l'information des changements et le droit d'opposition ; et les clauses d'accès depuis un pays tiers non plus — l'**article R.1111-11 du Code de la santé publique** impose au contrat de nommer les législations étrangères susceptibles d'imposer un accès, la décision d'adéquation ou les garanties de l'article 46, les mesures d'atténuation et les risques résiduels. Le reste est à vous : n'inventez pas ce que la loi écrit déjà, recopiez-le et exigez-le.

**2. Quatre charges, trois modèles** · *20 min* — hors Keralan

> **Cas secondaire — Kervig** *(hypothèses d'exercice)* : éditeur d'une application de gestion d'interventions pour des entreprises de maintenance. Aucune donnée de santé. Deux environnements de production, une équipe de six développeurs, une livraison par semaine, un service commercial qui vend à l'année.

Pour chacune de ces quatre charges, choisissez **machine virtuelle, conteneur ou serverless**, et justifiez en deux lignes — dont une sur le gaspillage que votre choix crée : (a) l'API consultée en continu par les techniciens sur le terrain ; (b) la facturation mensuelle des abonnements, lancée le 1er de chaque mois ; (c) la génération à la demande des rapports PDF, avec des pointes en fin de mois ; (d) un environnement de démonstration créé pour chaque proposition commerciale, utilisé trois jours puis abandonné. Pour (d), dites **qui doit posséder sa fin de vie** et comment on le vérifie.

**3. Trois phrases à corriger** *(optionnel)* · *10 min* — Keralan

Trois propos tenus en comité de direction : (a) Yann Le Goff — « le cloud, c'est plus sobre, tout le monde le dit » ; (b) Marc Hellio — « rester sur site nous coûte déjà 42 k€ d'électricité, donc c'est éliminé » ; (c) Ingrid Tavares — « notre portail est mutualisé, il est donc déjà optimisé ». Corrigez chacune en une phrase, et ajoutez à chaque fois **le chiffre ou la mesure qui manque** pour que l'affirmation devienne défendable.

**4. Le prestataire répond** *(optionnel)* · *15 min* — hors Keralan, cas court

Un hébergeur vous écrit : « Nous sommes certifiés, plus sobres que le marché, et vous n'avez plus rien à gérer. » Rédigez les cinq questions dont les réponses sont vérifiables — sur le **périmètre exact** de la certification, la **détention des clés de chiffrement**, la **chaîne de sous-traitants**, la **notification d'incident**, et la **sortie**. Pour chacune, dites ce que vous faites si la réponse est « nous ne communiquons pas ce détail ».

## Pour aller plus loin

*Références vérifiées en ligne le 03/12/2026 ; les URL sont citées ci-dessous telles que contrôlées.*

- **NIST SP 800-145 — *The NIST Definition of Cloud Computing*** : la définition de référence des modèles de service et de déploiement, utile pour ne pas confondre « mutualisé », « privé » et « IaaS » (csrc.nist.gov/pubs/sp/800/145/final).
- **Référentiel de certification HDS** — Agence du Numérique en Santé (esante.gouv.fr) : ce que la certification des hébergeurs de données de santé couvre exactement, et donc ce qu'elle ne couvre pas chez vous. **Version 2.0**, approuvée par l'**arrêté du 26 avril 2024** et publiée au *Journal officiel* du **16 mai 2024** ; cet arrêté **modifie** l'arrêté du 11 juin 2018, il ne le remplace pas. Un certificat de version 1.1 n'est plus valable depuis le **16 mai 2026**. À lire en gardant la règle du référentiel en tête : la **colocation relève de l'activité 1, les sites physiques**, et **chacun n'est certifié que pour les activités qu'il réalise lui-même**. La **liste des hébergeurs certifiés** publiée par l'ANS est la pièce à consulter : elle nomme les activités couvertes et les sites. *(Référentiel et périmètre des activités vérifiés auprès de l'ANS et de l'AFNOR le 3 décembre 2026.)*
- **NIST SP 800-88 Rev. 2 — *Guidelines for Media Sanitization*** : la méthode d'effacement des supports à exiger en fin de contrat (csrc.nist.gov/pubs/sp/800/88/r2/final).

