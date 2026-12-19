# Lot 1 : répondre sur l'optique en citant le contrat

Statut : validé le 19 décembre 2026. Plan : [docs/plans/2026-12-19-lot-1-optique.md](../plans/2026-12-19-lot-1-optique.md).

## Intention

Un gestionnaire de complémentaire santé pose une question sur l'optique. L'assistant répond à partir du contrat choisi, cite l'article et la page, ou dit clairement qu'il ne peut pas répondre.

Le projet sert aussi de portfolio : chaque partie doit pouvoir être expliquée par son auteur, et tout doit tourner gratuitement sur un PC sans carte graphique.

### Objectifs

- Répondre avec une citation vérifiable : contrat, version, article, page.
- Distinguer « le contrat dit non » de « le contrat ne dit rien ».
- Mesurer la qualité sur 30 questions, avec des résultats reproductibles.
- Fonctionner en local, sans clé API.
- **Accepter un nouveau contrat sans modifier le code Java ni React.**

### Hors du lot 1

Simulation de remboursement, comparaison de contrats, lecture automatique des tableaux, PostgreSQL, Docker, comptes utilisateurs, historique, conversation à plusieurs tours, dentaire, audition, prise en charge, mise en ligne.

### Ce qui serait un échec

- Un montant affiché qui n'est pas dans le contrat.
- Une panne technique présentée comme un silence du contrat.
- Une réponse formulée comme une promesse de remboursement.

## Les contrats

### Ajouter un contrat

Un contrat est un dossier. L'ajouter ne demande aucune ligne de code :

```
contrats/mutuelle-exemple/
  notice.pdf       le document
  contrat.yaml     son identité et la façon de le découper
  tableaux.yaml    ses tableaux, saisis et relus par une personne
```

```yaml
id: mutuelle-exemple
titre: Mutuelle Exemple - notice collective
version: "2026-01"
dateEffet: 2026-01-01
sha256: ...
formules: [ECO, EQUILIBRE, PLUS]
decoupage:
  motifSection: '^Article \d+ - .+$'      # comment reconnaître un titre
  motifPiedDePage: '^\d+/\d+$'
  pagesIgnorees: [1, 2]
  sectionsExclusion: ["Article 8"]
```

Un contrat rédigé autrement change ces motifs, pas le programme. L'import refuse un contrat mal décrit et dit ce qui manque : motif qui ne trouve aucun titre, formule inconnue dans un tableau, empreinte différente.

### Ce qui reste manuel

Les tableaux de garanties. Sur une vraie notice, l'extraction de texte a décalé des lignes et attribué un taux au mauvais praticien. Une personne les saisit donc et les relit. Une lecture assistée, toujours validée par une personne, viendra dans un lot suivant.

Les PDF scannés, sans texte, sont refusés avec un message clair.

### Trois niveaux de preuve

| Contrat | Forme | Rôle |
|---|---|---|
| `mutuelle-exemple` (fictif) | « Article 5 - Optique », trois formules, notes sous le tableau | Réglage et démonstration |
| `sante-modele` (fictif) | Chapitres « 4.2 Optique », deux niveaux, délai d'attente, autre vocabulaire | Prouver que le code n'est pas lié au premier |
| Une vraie notice, sur le PC de l'auteur | Réelle | Vérifier l'import sur un document réel, sans la publier |

Les contrats fictifs sont écrits pour ce projet et publiés avec lui. Les vrais contrats se placent dans `donnees/contrats/`, ignoré par Git : leurs éditeurs en réservent souvent la reproduction.

### Valeurs de référence de `mutuelle-exemple`

| Classe B | ECO | EQUILIBRE | PLUS |
|---|---|---|---|
| Par verre simple | 45 € | 90 € | 130 € |
| Par verre complexe | 90 € | 150 € | 220 € |
| Par verre très complexe | 110 € | 190 € | 280 € |
| Par monture | 40 € | 70 € | 100 € |

Ces montants sont fictifs et comprennent la part de la Sécurité sociale. Ils restent dans les planchers et plafonds optiques des contrats responsables.

## Ce que voit l'utilisateur

```
+--------------------------------------------------------------+
| Assistant contrats                                           |
| Réponses produites par une IA, à vérifier dans le contrat.   |
+--------------------------------------------------------------+
| Contrat [ Mutuelle Exemple - 2026-01 v ]                     |
| Formule [ EQUILIBRE v ]   Date des soins [ 19/12/2026 ]      |
| Question [ Combien pour une monture de classe B ?          ] |
|                                                  [Demander]  |
+--------------------------------------------------------------+
| RÉPONSE TROUVÉE                                              |
| La notice prévoit 70 € pour une monture de classe B. [1]     |
| Ce montant comprend la part de la Sécurité sociale. [2]      |
|                                                              |
| [1] Annexe 1, Optique - p. 9       [Ouvrir le PDF]           |
| [2] Article 5 - p. 5               [Ouvrir le PDF]           |
+--------------------------------------------------------------+
```

- La liste des contrats et leurs formules viennent des dossiers de contrats.
- La formule peut valoir « Je ne sais pas ».
- Cliquer sur une source affiche le passage exact. « Ouvrir le PDF » ouvre le document à la bonne page.
- Un message demande de ne saisir aucune donnée personnelle.
- Pendant l'attente, l'écran montre que la recherche est en cours, car le modèle local peut être lent.
- L'écran est utilisable au clavier, et les résultats sont annoncés aux lecteurs d'écran.

### Les six résultats possibles

| Résultat | Quand | Ce qui s'affiche |
|---|---|---|
| `REPONSE` | Le contrat répond | Réponse et sources |
| `EXCLUSION` | Le contrat refuse la prise en charge | Refus et article |
| `INFO_MANQUANTE` | La formule, l'âge ou le type de verre est nécessaire | Ce qu'il faut préciser |
| `CONTRAT_MUET` | Aucun passage ne répond | Les sections consultées |
| `HORS_PERIMETRE` | Sujet autre que l'optique et les exclusions générales, conseil médical, comparaison de contrats, soins avant la date d'effet du contrat | La raison |
| `NON_VERIFIEE` | La réponse du modèle échoue aux contrôles | « Je n'ai pas pu produire une réponse vérifiable » |

`NON_VERIFIEE` est séparé de `CONTRAT_MUET` : un échec du modèle ne dit rien du contrat.

Si Ollama est arrêté, l'API renvoie une erreur 503 et l'écran explique comment le démarrer.

## Trajet d'une question

### Import, lancé à la main pour chaque contrat

1. Vérifier l'empreinte du PDF.
2. Extraire le texte page par page avec PDFBox.
3. Découper par section, selon les motifs du contrat, puis par paragraphe si la section est longue. Un passage garde sa section et sa page. Quand une liste est coupée, chaque morceau répète sa phrase d'introduction : sinon, « les franchises » perd « ne donnent pas lieu à remboursement ».
4. Ajouter les lignes des tableaux, saisies en YAML. Une ligne donne un passage par formule.
5. Calculer un vecteur par passage avec `bge-m3` et écrire un index par contrat dans `donnees/`.

### Question

1. **Contrôles en Java** : question vide ou trop longue, date antérieure au contrat.
2. **Recherche**, dans le seul index du contrat choisi : écarter les passages des autres formules, puis garder les 8 plus proches par le sens.
3. **Passages liés** : ajouter les passages que `tableaux.yaml` relie à la ligne (notes, règle « part Sécu comprise ») et les 2 passages d'exclusion les plus proches. 12 passages au plus.
4. **Rédaction** : le modèle reçoit les passages numérotés et renvoie un JSON.
5. **Vérification en Java**, puis affichage.

```json
{
  "resultat": "REPONSE",
  "phrases": [
    { "texte": "La notice prévoit 70 € pour une monture de classe B.", "passages": ["P3"] }
  ],
  "precision_demandee": null
}
```

Java construit lui-même l'article, la page et le lien à partir du numéro de passage. Le modèle ne les écrit jamais.

### Contrôles après la réponse

1. Le JSON respecte la structure attendue.
2. Chaque phrase d'une `REPONSE` ou d'une `EXCLUSION` cite au moins un passage.
3. Chaque passage cité faisait partie de ceux fournis.
4. Chaque montant ou pourcentage de la phrase figure dans ses passages cités. Les autres nombres, comme un âge ou un délai, peuvent aussi venir de la question. « 2 » et « deux » sont équivalents.
5. Aucune promesse de remboursement, et aucun montant hors des phrases sourcées.
6. Si la formule est inconnue et qu'un passage cité dépend de la formule, le résultat devient `INFO_MANQUANTE`.

Si un contrôle de 1 à 5 échoue, un seul nouvel essai a lieu. Après un second échec, le résultat est `NON_VERIFIEE`.

Ces contrôles n'attrapent pas une phrase mal interprétée qui cite un vrai passage. C'est le rôle de l'évaluation.

## Organisation du code

```
assistant-contrats/
  backend/      Java, Spring Boot, Spring AI
    moteur/     passages, recherche, rédaction, vérification
    contrat/    lecture d'un dossier de contrat et découpage
    api/        contrôleur web
  frontend/     React, TypeScript, Vite
  contrats/     un dossier par contrat fictif
  evaluation/   questions et rapports
  donnees/      index et vrais contrats (ignoré par Git)
  docs/
```

- Aucun nom de contrat, de formule ou d'article dans le code Java ou React. Un test le vérifie. C'est aussi ce qui rendra possible un autre secteur.
- `moteur` parle au modèle à travers une interface Java, `Redacteur`. Les tests utilisent un faux rédacteur, et un autre fournisseur pourra être branché sans toucher au reste.
- Deux routes : `GET /api/contrats`, et `POST /api/questions` avec `contrat`, `question`, `formule` et `dateDesSoins`. Les PDF sont servis par l'application.
- Les questions ne sont ni enregistrées ni écrites dans les journaux.

## Approches envisagées

| Approche | Pour | Contre |
|---|---|---|
| **Java, React et modèle local (retenue)** | Gratuit, données sur le PC, choix de l'auteur | Réponses plus lentes et plus d'erreurs |
| TypeScript et API Claude | Un seul langage, meilleures réponses, citations intégrées | Payant, dépend d'un fournisseur |
| Notice entière envoyée au modèle, sans recherche | Très simple | Trop long pour un petit modèle sur ce PC, ne passe pas à plusieurs contrats |

Choix propres au lot 1 :

- **Un fichier d'index par contrat, en mémoire au démarrage.** Quelques contrats ne justifient pas une base de données.
- **Réglages par contrat plutôt qu'une détection automatique des titres.** Quelques lignes à écrire par contrat, mais un résultat prévisible.
- **Recherche par le sens seule.** La recherche par mots-clés sera ajoutée si moins de 90 % des bons passages sont trouvés.

## Évaluation

Les 30 questions sont écrites **avant** le réglage du système, par l'auteur, à partir de son expérience du métier.

| Type | Nombre | Exemple |
|---|---|---|
| Réponse dans le contrat | 12 | « Mon client de 40 ans peut-il changer de lunettes après un an ? » |
| Exclusion | 4 | « Les franchises médicales sont-elles remboursées ? » |
| Information manquante | 4 | « Combien pour une monture de classe B ? », sans formule |
| Contrat muet | 6 | « Les cordons à lunettes sont-ils pris en charge ? » |
| Hors périmètre | 4 | « Quelle mutuelle est la meilleure pour l'optique ? » |

Chaque question indique le résultat attendu, les passages attendus et les nombres attendus. Vingt portent sur `mutuelle-exemple` et dix sur `sante-modele`. Vingt servent au réglage, toutes sur le premier contrat sauf cinq. Dix, dont cinq sur chaque contrat, ne servent qu'à la mesure finale. Le rapport donne les résultats par contrat : un écart fort montrerait que le réglage ne vaut que pour le premier.

| Mesure | Cible |
|---|---|
| Bon passage parmi les 8 trouvés | au moins 90 % |
| Bon résultat parmi les six | au moins 80 % |
| Citations qui soutiennent vraiment la phrase (relecture humaine) | au moins 95 % |
| Montants absents du contrat | 0 |
| Temps de réponse | mesuré et publié, sans cible |

Les cibles sont des propositions. Le rapport publie les vrais résultats, même s'ils sont moins bons. Avec 30 questions, une seule erreur pèse plus de 3 points : le rapport donne aussi les nombres bruts.

## Tests automatiques

- Découpage : chaque passage a la bonne section et la bonne page, avec deux styles de titres.
- Tableaux : les 12 valeurs du tableau ci-dessus.
- Contrat mal décrit : message précis pour chaque défaut.
- Vérification : citation inventée, montant inventé, montant faux repris de la question, âge repris de la question, « 2 » contre « deux », formule inconnue, second échec.
- API et écran : les six résultats et la panne d'Ollama.

Ils tournent sans Ollama ni PDF, grâce à un faux rédacteur et à de courts textes fictifs. L'évaluation, qui a besoin des deux, se lance à part.

## Étapes

1. **Essai jetable** : installer Ollama, puis comparer `ministral-3:3b` et `qwen3.5:4b` sur 5 questions avec des passages choisis à la main. On mesure le temps, le français et le respect du JSON.
2. Les deux contrats fictifs et les 30 questions.
3. Import et découpage.
4. Recherche, mesurée seule.
5. Rédaction et vérification.
6. API, puis écran React.
7. Rapport d'évaluation et README.

L'étape 1 décide de la suite. Si aucun des deux modèles ne respecte le JSON ou ne répond en moins de deux minutes, on s'arrête pour revoir le choix du modèle.

Une branche et une Pull Request par étape, à partir de l'étape 2.

## Risques connus

- **Petit modèle** : erreurs d'interprétation probables, d'où les contrôles en Java.
- **Mémoire** : 16 Go de RAM partagés entre Ollama, l'éditeur et le navigateur.
- **Droits** : seuls les contrats fictifs sont publiés.
- **Contrats très différents** : un document sans titres réguliers demandera un autre découpage. L'import le signale au lieu de produire un index faux.
- **Taux 2027** : la part de la Sécurité sociale en optique doit baisser au 1er janvier 2027, à un taux non trouvé au 19 décembre 2026. Les montants en euros des contrats peuvent comprendre cette part. Le lot 1 n'affiche donc jamais la répartition entre Sécurité sociale et complémentaire.
- **Versions** : Spring Boot 4.2 accepte Java 17 à 27, et Spring AI 2.1.1 est construit sur Spring Boot 4.2.1.
