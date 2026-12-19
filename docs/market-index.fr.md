# Indice de marché InferIndex — méthode

*Version 1.4, appliquée à partir de la publication du lundi 30/11/2026. Les publications antérieures gardent la
version avec laquelle elles ont été calculées (1.1 le 05/10/2026, 1.2 à partir du 12/10/2026, 1.3 à partir du
26/10/2026) et ne sont pas recalculées.*
[English version](market-index.md)

L'indice de marché InferIndex suit, semaine après semaine, le prix d'un million de tokens de LLM pour chaque
famille de modèles. Cette page décrit précisément son calcul, pour que chaque valeur publiée puisse être comprise
et vérifiée.

## Ce qui est mesuré

- **Unité** : le prix d'un million de tokens, en dollars américains, **mixte** 3:1, soit trois tokens d'entrée pour
  un token de sortie : `(3 × entrée + sortie) / 4`.
- **Regroupement** : une valeur par **famille de modèles** (voir plus bas).
- **Fréquence** : publié chaque **lundi**, à la valeur de **00:00 UTC** ce jour-là. Première publication :
  **05/10/2026** (les deux séries).
- **Données** : uniquement les relevés de prix d'InferIndex, collectés depuis le début du suivi le **14/09/2026**.
  Aucune donnée antérieure, ni aucune donnée d'un autre indice ou jeu de données, n'y entre. Chaque valeur est
  reproductible à partir de nos relevés.

## Deux séries, jamais mélangées

1. **Série de marché** (`series=market`) : calculée à partir des offres que nous relevons chez les fournisseurs et
   revendeurs, c'est-à-dire ce que l'on paie réellement pour un modèle.
2. **Série officielle** (`series=official`) : calculée à partir des **prix de liste** que nous relevons sur les pages
   de tarifs des labs eux-mêmes.
   - Une remise annoncée n'est pas un prix de liste : c'est le prix avant remise qui compte.
   - Seul le niveau de service standard est retenu.
   - Quand un lab publie des prix pour plusieurs régions, on prend la moins chère.

Les deux séries démarrent le 14/09/2026, avec les mêmes familles et le même minimum de 3 modèles par famille. **À partir de
la version 1.4**, une famille de la série officielle demande aussi au moins 2 labs distincts pour avoir une valeur. Elles répondent à deux
questions différentes, « que fait payer le marché ? » et « quels prix affichent les labs ? », et ne sont jamais
combinées.

## Prix de référence d'un modèle (série de marché)

On part des offres **en vigueur à l'instant du calcul** (même règle que `/history?at=`), puis on **exclut** :

- les offres en promotion, annoncée ou probable, y compris une promotion terminée. **À partir de la version 1.2**, une
  remise déclarée par un fournisseur, sans date de fin annoncée depuis 14 jours ou plus, compte comme un prix normal ;
  les remises plus récentes, celles dont la fin est annoncée et les baisses seulement déduites de l'historique des prix
  restent exclues ;
- les prix convertis depuis des points ou des crédits ;
- le prix unique d'une passerelle pour plusieurs fournisseurs non nommés ;
- les offres périmées à cet instant (non revérifiées depuis plus de trois fois la fréquence de collecte de leur
  source, avec un minimum de six heures) ;
- **À partir de la version 1.2**, les offres dont nous n'avons pas encore confirmé le changement de prix à cet instant ;
- les offres signalées comme revendues sous le prix de liste du lab (`below_official_list`) ;
- les niveaux de service non standard (flex, batch, spot, priority) ;
- **À partir de la version 1.3**, les modèles dont le retrait par leur propre lab est effectif à cet instant, avec
  toutes leurs offres, revendeurs compris (dans les deux séries) ;
- **À partir de la version 1.4**, les offres en quantization 4 bits (`fp4`, `int4`) ;
- les identifiants de modèle que le lab a redirigés vers un autre modèle ;
- les revendeurs non officiels d'accès aux modèles fermés, qu'InferIndex ne référence jamais ;
- les modèles récemment ajoutés, encore en cours de vérification au moment du calcul ;
- les prix dont la devise n'a pas de taux de change.

Pour un modèle fermé, tous les revendeurs comptent, pas seulement le lab.

On garde ensuite **un seul prix par fournisseur** (son plus bas), et le prix de référence du modèle est la **médiane
des trois fournisseurs les moins chers**. **Un modèle qui a moins de 3 fournisseurs n'a pas de prix de référence.**

Les prix en devise étrangère sont convertis en dollars au dernier taux de référence de la BCE publié avant l'instant
mesuré (daté au plus tard la veille ; pour une publication du lundi 00:00 UTC, le taux du vendredi précédent).

Dans la série officielle, la référence d'un modèle est son prix de liste chez le lab (voir *Deux séries*) : hors
remise, niveau standard, région la moins chère. Si la page de tarifs du labo ne peut plus être lue, son dernier prix
de liste compte 14 jours au plus ; ensuite, le modèle sort de la série jusqu'à ce que la page soit de nouveau lue. Les exclusions de la série de marché et le minimum de 3 fournisseurs
ne s'appliquent pas. Les modèles en cours d'examen sont exclus dans les deux séries.

## Familles

Chaque modèle est placé dans une famille par une règle écrite, appliquée dans cet ordre :

1. **Usage spécial** (modération, embeddings, reranking, voix, OCR) : hors indice.
2. **Code** (`code`) : le nom désigne un modèle de code (coder, codestral, devstral, codex, « -code »), qu'il soit
   ouvert ou fermé.
3. **Modèles fermés** : modèles dont le labo ne publie pas les poids, d'après une liste écrite (par exemple Claude,
   GPT, Gemini, Grok, Qwen Max et Plus, Amazon Nova, Mistral Medium 3). Chaque entrée est justifiée par la page
   officielle du modèle (le modèle est servi par API) et par son absence de l'organisation Hugging Face officielle du
   labo. Un modèle dont le statut est incertain reste non classé :
   - **Fermés compacts** (`compact_closed`) : un modèle fermé est compact quand son nom porte l'un des mots de
     gamme compacte du labo, ou quand le labo lui-même le présente comme léger ou le compare à des modèles compacts —
     jamais d'après son prix. Voir [Modèles fermés compacts](#modèles-fermés-compacts) ;
   - **Fermés frontier** (`frontier_closed`) : tous les autres modèles fermés.

   **Frontier top 15** (`frontier_top`, à partir de la version 1.4) est un sous-indice des modèles `frontier_closed` :
   les 15 premiers du classement tendance à l'instant mesuré. La série `frontier_closed` elle-même ne change pas.
4. **Modèles à poids ouverts**, selon le nombre total de paramètres affiché sur la page Hugging Face du modèle (relevé,
   daté et sourcé par nous) :
   - **Grands** (`open_large`) : 200 milliards de paramètres ou plus ;
   - **Moyens** (`open_medium`) : de 40 à 200 milliards ;
   - **Petits** (`open_small`) : moins de 40 milliards.
5. **Sinon, non classé** : hors indice et listé comme tel, sans jamais deviner sa famille. C'est le cas, par
   exemple, d'un modèle ouvert dont la taille n'est pas encore relevée, ou d'un modèle dont le statut des poids
   n'est pas établi.

### Modèles fermés compacts

**(A) Mots de gamme dans le nom** : mini, nano, micro, lite, flash (y compris flash-lite et flashx), haiku, luna, air,
small, tiny. « turbo » n'en fait pas partie : GPT-4 Turbo était un modèle haut de gamme.

**(B) Le positionnement écrit du labo lui-même**, pour les modèles dont le nom ne porte aucun de ces mots :

| Modèle | Ce qu'écrit le labo | Source, lue le |
|---|---|---|
| Perplexity Sonar | « Lightweight, cost-effective search model with grounding » (modèle de recherche léger et économique) | docs.perplexity.ai, 22/09/2026 |
| Inception Mercury 2.5 | « Comparable to cost-optimized frontier models like GPT-5.6 Luna (Low), Gemini 3.5 Flash-Lite, and Claude Haiku 4.5 » (comparable aux modèles frontier optimisés pour le coût, comme GPT-5.6 Luna (Low), Gemini 3.5 Flash-Lite et Claude Haiku 4.5 ; annonce de lancement) | inceptionlabs.ai, 22/09/2026 |

Le raisonnement n'est pas une famille : la plupart des modèles récents sont hybrides, et une famille à part ne serait
ni stable ni exclusive.

Le nombre de paramètres des nouveaux modèles ouverts est relevé à chaque calcul du lundi.

## Valeur d'une famille

La valeur d'une famille est la **médiane, non pondérée, des prix de référence de ses modèles**. **Une famille qui a
moins de 3 modèles n'a pas de valeur cette semaine-là** (`value: null`).

**Pourquoi pas de pondération** : nous n'observons pas les volumes réellement consommés, toute pondération serait donc
une hypothèse. La médiane reste robuste aux cas extrêmes et facile à vérifier. Chaque publication donne la liste des
modèles comptés dans chaque famille : n'importe qui peut refaire le calcul.

**Variation à mêmes modèles.** À partir de la deuxième publication, chaque famille donne aussi la variation en %,
depuis la publication précédente, du prix médian des modèles comptés dans les deux publications : l'entrée ou la
sortie d'un modèle ne fait pas bouger le chiffre. Aucune variation n'est donnée quand moins de 3 modèles sont
communs aux deux publications. Les modèles entrés et sortis sont listés à côté.

## Limites

- **Ce n'est pas un indice à panier constant.** La composition d'une famille change quand un modèle arrive,
  disparaît ou n'a plus assez de fournisseurs. Chaque publication donne le nombre de modèles comptés, et une
  variation d'une semaine sur l'autre peut venir d'un changement de composition autant que d'un changement de prix.
- L'indice reflète les prix de liste et d'offre tels que publiés, pas les remises négociées ou de volume.
- Les prix viennent d'informations publiques et peuvent contenir des erreurs ; voir les
  [conditions d'utilisation](https://api.inferindex.dev/terms).

## Versions

La méthode est figée avant la première publication. Toute modification ultérieure reçoit un nouveau numéro de version,
avec sa date et sa raison, dans l'historique ci-dessous. Chaque publication indique la `method_version` utilisée.
**Les valeurs déjà publiées ne sont jamais recalculées en silence.**

**Corrections.** Une semaine publiée n'est jamais recalculée en silence. Si une erreur de données est corrigée après
publication, la semaine est recalculée par une correction explicite, avec un motif obligatoire : chaque famille dont la
valeur ou la composition change garde sa valeur précédente, et `GET /index` liste les corrections de cette date (valeur
précédente, nouvelle valeur, motif, date de la correction). Le motif est donné en anglais, et en français quand un texte
français existe. Une correction garde la version de méthode de la semaine
corrigée : elle change les données, jamais la méthode (une semaine publiée en 1.1 reste en 1.1, même corrigée après
l'entrée en vigueur de la 1.2).

| Version | Date | Changement |
|---|---|---|
| 1.0 | 18/09/2026 | Première version |
| 1.1 | 22/09/2026 | Définition écrite de « compact » pour les modèles fermés (mot de gamme du labo ou positionnement écrit du labo lui-même, jamais le prix) ; trois modèles passent en compacts : GLM-5.3 FlashX, Perplexity Sonar, Inception Mercury 2.5. Dans la série officielle, un prix de liste qui ne peut plus être relu compte 14 jours au plus. Appliquée dès la première publication |
| 1.2 | 05/10/2026 (adoptée) ; s'applique à partir de la publication du 12/10/2026 | Une remise déclarée par un fournisseur, sans date de fin annoncée depuis 14 jours ou plus, compte comme un prix normal dans la série de marché : un prix qui dure sans fin annoncée n'est plus une promotion. Mesuré sur la publication du 05/10/2026, qui n'est pas recalculée : aucune médiane de famille ne change, et cinq prix de référence baissent, tous dans `open_large`. À partir de la même publication, une offre dont nous n'avons pas encore confirmé le changement de prix à l'instant mesuré n'est pas comptée. Aucune valeur publiée n'est modifiée. Seconde règle ajoutée le 10/10/2026, avant sa première application. |
| 1.3 | 24/10/2026 (adoptée) ; s'applique à partir de la publication du 26/10/2026 | Un modèle dont le retrait par son propre lab est effectif à l'instant mesuré sort entièrement des deux séries, avec toutes ses offres (Azure, revendeurs). La fin d'offre d'un vendeur ne retire que ses propres offres, dans toutes les versions. Les semaines antérieures ne sont pas recalculées |
| 1.4 | 29/11/2026 (adoptée) ; s'applique à partir de la publication du 30/11/2026 | (a) Série de marché : les offres en quantization 4 bits (`fp4`, `int4`) sont exclues. (b) Série officielle : une famille demande au moins 2 labs distincts pour avoir une valeur. (c) Nouveau sous-indice `frontier_top` : les 15 premiers modèles `frontier_closed` du classement tendance à l'instant mesuré ; la série `frontier_closed` ne change pas. Les semaines antérieures ne sont pas recalculées |

## Accès

`GET https://api.inferindex.dev/index?series=market` (ou `official`), avec éventuellement `&at=AAAA-MM-JJ` pour un
lundi passé. Voir [`GET /index`](api.md#get-index) dans la référence de l'API (en anglais).
