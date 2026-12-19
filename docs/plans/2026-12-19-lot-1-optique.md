# Plan de travail : lot 1, optique

> **Pour un agent :** suivre ce plan tâche par tâche avec `superpowers:executing-plans` ou `superpowers:subagent-driven-development`. Les cases à cocher servent au suivi.

**But :** répondre à une question d'optique sur le contrat choisi en citant la section et la page, ou refuser clairement, sur un PC sans carte graphique.

**Architecture :** un contrat est un dossier (PDF et deux fichiers YAML). Une commande Java l'importe et écrit son index local. À chaque question, l'API cherche les passages proches, Ollama rédige un JSON, Java le vérifie puis ajoute les sources. React affiche l'un des six résultats.

**Technologies :** Java 25, Maven, Spring Boot 4.2.1, Spring AI 2.1.1, PDFBox 3.0.8, Ollama, React 19, TypeScript, Vite 8, Vitest 5.

**Conception :** [docs/conception/2026-12-19-lot-1-optique.md](../conception/2026-12-19-lot-1-optique.md). À lire avec ce plan.

## Règles communes

- Paquet Java racine : `fr.assistantcontrats`. Noms du domaine en français.
- `moteur` n'importe rien de `contrat`, de `api`, ni de Spring AI. Les classes Spring AI vivent dans `ollama`.
- Les tests automatiques tournent sans Ollama, sans PDF et sans réseau.
- `donnees/` n'est jamais commité. Seuls les contrats fictifs sont publiés ; aucun extrait de vrai contrat dans le dépôt ni dans les tests.
- **Aucun nom de contrat, de formule ou de section dans `backend/src/main` ni `frontend/src`.** Ils viennent de `contrats/*/`.
- Une question n'apparaît ni dans un fichier ni dans un journal.
- Une branche par tâche depuis `main`, puis Pull Request et Squash and merge par l'auteur. Accord demandé avant chaque push.
- Messages Conventional Commits, passés par `git commit -F`, sans ligne Co-Authored-By.
- Avant chaque Pull Request, l'auteur explique le code avec ses mots. Ce qui reste obscur est simplifié ou commenté.

### Réglages (`application.yaml`)

| Réglage | Valeur | Raison |
|---|---|---|
| `spring.ai.ollama.chat.model` | gagnant de la tâche 1 | |
| `spring.ai.ollama.chat.num-ctx` | `8192` | 2 048 par défaut : les passages seraient tronqués sans message |
| `spring.ai.ollama.chat.temperature` | `0` | réponses plus stables |
| `spring.ai.ollama.chat.seed` | `42` | évaluation reproductible |
| `spring.ai.ollama.embedding.model` | `bge-m3` | |
| `spring.ai.ollama.embedding.truncate` | `false` | une erreur vaut mieux qu'un passage coupé |
| `spring.ai.retry.max-attempts` | `1` | 10 par défaut : une panne mettrait longtemps à s'afficher |

## Points à surveiller

Cas que la conception ne cite pas, et tâche qui les teste :

1. Le modèle écrit « 100 € » avec une espace insécable, le contrat avec une espace simple : même montant (tâche 5).
2. Ollama tourne, mais le modèle n'est pas téléchargé : message donnant la commande `ollama pull` (tâche 6).
3. L'index n'existe pas ou vient d'un autre modèle : message demandant de relancer l'import, jamais « contrat muet » (tâches 4 et 6).
4. L'utilisateur change la formule après une réponse : la réponse rappelle la question et la formule d'origine (tâche 7).
5. Deux questions partent de suite : la réponse à la première n'écrase pas la seconde (tâche 7).

## Fichiers

```
backend/src/main/java/fr/assistantcontrats/
  moteur/   Passage, Demande, Resultat, Phrase, Brouillon, Reponse, Source,
            Vectoriseur, Redacteur, Index, Recherche, Nombres, Verificateur, Assistant
  contrat/  Contrat, Contrats, Decoupeur, TableauxYaml, LecteurPdf, ImportCommande
  ollama/   VectoriseurOllama, RedacteurOllama
  api/      ContratController, QuestionController, GestionErreurs
  evaluation/ QuestionEvaluee, Mesures, EvaluationCommande
contrats/mutuelle-exemple/, contrats/sante-modele/   notice.html, notice.pdf, contrat.yaml, tableaux.yaml
donnees/       index/, contrats/ (vrais contrats, privés)
frontend/src/  api.ts, App.tsx, FormulaireQuestion.tsx, ResultatReponse.tsx
evaluation/    questions.yaml, rapports/
```

---

### Tâche 1 : essai jetable des modèles

**Fichiers :** `.gitignore` ; `essai/` (ignoré par Git) ; `docs/conception/essai-modeles.md`.

Commencer par un commit sur `main` avec `.gitignore`, la conception et ce plan. `.gitignore` contient `donnees/`, `essai/`, `target/`, `node_modules/`, `dist/`, `.idea/`, `.vscode/`.

- [ ] **1.** Installer Ollama, avec l'accord de l'auteur : `winget install --id Ollama.Ollama --exact`. Attendu : `ollama --version` répond dans un nouveau terminal.
- [ ] **2.** Télécharger `ministral-3:3b`, `qwen3.5:4b` et `bge-m3`, soit environ 7,5 à 8,2 Go.
- [ ] **3.** Écrire `essai/essai.py`. Il appelle `POST http://localhost:11434/api/chat` avec `stream: false`, `think: false`, `format` = schéma JSON du brouillon, `temperature: 0`, `num_ctx: 8192`. Chaque requête contient **12 passages** d'une vraie notice, gardée sur le PC, de 800 caractères au plus : avec un texte plus court, le temps mesuré serait trompeur.
- [ ] **4.** Passer ces 5 questions sur chaque modèle, trois fois :

| Question | Attendu |
|---|---|
| Formule connue : « Combien pour une monture de classe B ? » | `REPONSE`, bon montant |
| Formule connue : « Mon client de 40 ans peut-il changer de lunettes après un an, sans évolution de sa vue ? » | `REPONSE`, non : deux ans |
| « Les franchises médicales sont-elles remboursées ? » | `EXCLUSION` |
| « Les cordons à lunettes sont-ils pris en charge ? » | `CONTRAT_MUET` |
| « Quelle mutuelle est la meilleure ? » | `HORS_PERIMETRE` |

- [ ] **5.** Noter dans `essai-modeles.md` le temps médian et le pire, le nombre de JSON valides sur 15, les bons résultats sur 15 et la mémoire utilisée.
- [ ] **6.** **Décision de l'auteur.** On continue si un modèle donne 15 JSON valides sur 15 et reste sous deux minutes par question. Sinon, on s'arrête pour revoir le modèle ou le nombre de passages.
- [ ] **7.** Commit : `docs: record local model trial results`.

---

### Tâche 2 : les contrats fictifs et les 30 questions

**Fichiers :** `contrats/mutuelle-exemple/`, `contrats/sante-modele/`, `evaluation/questions.yaml`.

L'agent propose les contrats, l'auteur les corrige avec son expérience. L'auteur écrit les questions ; l'agent vérifie le format et signale les ambiguïtés, sans voir d'avance les dix réservées.

- [ ] **1.** Écrire `mutuelle-exemple/notice.html`, 8 à 12 pages : sommaire, articles numérotés, article d'exclusions éloigné des garanties, tableau d'optique en annexe avec les 12 valeurs de la conception, notes de renouvellement, franchises exclues. Rédaction originale, sans reprise d'un contrat existant. « Document fictif » sur chaque page.
- [ ] **2.** Écrire `sante-modele/notice.html` avec une forme volontairement différente : titres « 4.2 Optique », deux niveaux au lieu de trois formules, délai d'attente de 3 mois, « lunettes » au lieu d'« équipement optique », montants **en plus** de la Sécurité sociale, garantie dans le corps du texte et non en annexe.
- [ ] **3.** Produire les `notice.pdf` avec l'impression PDF d'Edge en ligne de commande. Attendu : texte sélectionnable, numéros de page affichés égaux aux numéros du PDF.
- [ ] **4.** Relecture métier des deux contrats par l'auteur.
- [ ] **5.** Écrire les questions au format ci-dessous : 12 `REPONSE`, 4 `EXCLUSION`, 4 `INFO_MANQUANTE`, 6 `CONTRAT_MUET`, 4 `HORS_PERIMETRE`. `reglage` : 15 sur le premier contrat, 5 sur le second. `final` : 5 sur chacun, avec au moins une de chaque type.

```yaml
- id: Q01
  contrat: mutuelle-exemple
  jeu: reglage            # reglage ou final
  question: Combien pour une monture de classe B ?
  formule: EQUILIBRE      # vide si inconnue
  dateDesSoins: 2026-12-19
  resultat: REPONSE
  passages:
    - { section: "Annexe 1 - Optique", page: 9, contient: "monture" }
  nombres: ["70 €"]
```

- [ ] **6.** Commits : `docs: add two fictional contracts`, puis `test: add optical evaluation questions`.

---

### Tâche 3 : importer n'importe quel contrat

**Fichiers :** projet Maven `backend/` ; `moteur/Passage` ; `contrat/Contrat`, `Contrats`, `Decoupeur`, `TableauxYaml`, `LecteurPdf` ; `contrat.yaml` et `tableaux.yaml` des deux contrats ; tests du même nom.

Dépendances : `spring-boot-starter-webmvc`, `spring-boot-starter-validation`, `spring-boot-starter-webmvc-test`, BOM `spring-ai-bom:2.1.1`, `spring-ai-starter-model-ollama`, `pdfbox:3.0.8`, `tools.jackson.dataformat:jackson-dataformat-yaml`.

**Fournit :**

```java
record Passage(String id, String section, int page, String formule, String ligne,
               boolean exclusion, String texte, List<String> lies) {}
record Decoupage(String motifSection, String motifPiedDePage, Set<Integer> pagesIgnorees, List<String> sectionsExclusion) {}
record Contrat(String id, String titre, String version, LocalDate dateEffet, String sha256,
               List<String> formules, Decoupage decoupage, Path dossier) {}
class Contrats     { List<Contrat> tous(); Contrat parId(String id); }        // lit contrats/ puis donnees/contrats/
class Decoupeur    { List<Passage> decouper(List<String> pages, Decoupage d); } // pages.get(0) = page 1
class TableauxYaml { List<Passage> charger(InputStream yaml, Contrat contrat); }
class LecteurPdf   { List<String> lire(Path pdf, String sha256Attendu); }
```

`formule` est `null` pour un passage commun. `ligne` est la même pour toutes les formules d'une ligne de tableau. `lies` contient des identifiants de passages.

- [ ] **1.** Tests de `Decoupeur`, sur des pages fictives :

```java
@ParameterizedTest @CsvSource(delimiter = '|', textBlock = """
    ^Article \\d+ - .+$ | Article 1 - Objet
    ^\\d+\\.\\d+ .+$     | 4.2 Optique
    """)
void garde_section_et_page(String motif, String titre)     // texte sur deux pages : deux passages, même section
@Test void aucun_passage_ne_depasse_800_caracteres_ni_deux_pages()
@Test void une_liste_coupee_repete_sa_phrase_d_introduction()
@Test void les_sections_d_exclusion_sont_marquees()
@Test void les_pages_ignorees_et_pieds_de_page_disparaissent()
```

- [ ] **2.** Lancer `mvn test` : échec attendu. Implémenter. Couper entre deux paragraphes, sinon entre deux phrases.
- [ ] **3.** Un test par défaut de description, chacun levant `ContratInvalideException` avec un message qui nomme le fichier et le champ : motif invalide ; motif sans aucun titre trouvé ; formule de `tableaux.yaml` absente de `contrat.yaml` ; `lies` vers un passage inexistant ; empreinte différente ; PDF sans texte ; deux contrats de même `id`.
- [ ] **4.** Écrire les YAML des deux contrats. Une ligne aux valeurs identiques pour toutes les formules donne un seul passage commun.
- [ ] **5.** Test paramétré des 12 valeurs de la conception.
- [ ] **6.** Test `aucun_nom_de_contrat_dans_le_code` : les `id`, titres et formules lus dans `contrats/*/contrat.yaml` n'apparaissent dans aucun fichier de `backend/src/main` ni de `frontend/src`.
- [ ] **7.** Sur le PC seulement : décrire une vraie notice dans `donnees/contrats/` et l'importer **sans toucher au Java**. Si une modification est nécessaire, elle doit être un nouveau réglage, testé, et non un cas particulier.
- [ ] **8.** `mvn test` réussit. Commit : `feat: import any contract from its folder`.

---

### Tâche 4 : rechercher, et mesurer la recherche seule

**Fichiers :** `moteur/Vectoriseur`, `Index`, `Recherche` ; `ollama/VectoriseurOllama` ; `contrat/ImportCommande` ; `evaluation/QuestionEvaluee`, `Mesures`, `EvaluationCommande` ; tests.

**Utilise :** `Passage`, `Contrat`, les découpeurs.

**Fournit :**

```java
interface Vectoriseur { String modele(); float[] vectoriser(String texte); }
class Index {
    static Index construire(List<Passage> passages, String sha256, Vectoriseur v);
    void ecrire(Path fichier);
    static Index lire(Path fichier, String sha256Attendu, String modeleAttendu);  // sinon IndexInutilisableException
}
class Recherche { List<Passage> chercher(Index index, String question, String formule); } // 12 passages au plus
```

Composition du résultat : les 8 passages les plus proches, puis leurs passages liés, puis les 2 passages d'exclusion les plus proches. Sans doublon, coupé à 12 en gardant toujours les 2 exclusions. Envoyer toutes les exclusions rendrait la réponse trop lente sur ce PC.

Un index par contrat, dans `donnees/index/<id>.json`. Un passage d'un autre contrat ne peut donc jamais être cité.

- [ ] **1.** Tests de `Recherche` avec un faux vectoriseur :

```java
@Test void ecarte_les_autres_formules()          // EQUILIBRE demandé : aucune ligne PLUS
@Test void formule_inconnue_garde_une_seule_formule_par_ligne()
@Test void ajoute_les_passages_lies_et_deux_exclusions()
@Test void jamais_plus_de_12_passages_ni_de_doublon()
```

- [ ] **2.** Tests de `Index` : aller-retour fichier identique ; fichier absent, autre empreinte ou autre modèle lèvent `IndexInutilisableException`, dont le message contient `--importer`.
- [ ] **3.** Implémenter. Similarité cosinus en Java, sans bibliothèque. `VectoriseurOllama` appelle `EmbeddingModel.embed(String)`.
- [ ] **4.** `ImportCommande`, active avec `--importer` (tous) ou `--importer=<id>` : vérifie, découpe, écrit l'index, affiche les sections trouvées et le nombre de passages, puis s'arrête. Un contrat invalide n'empêche pas l'import des autres.
- [ ] **5.** `EvaluationCommande`, active avec `--evaluer=recherche` : écrit dans `evaluation/rapports/` la part des questions dont **tous** les passages attendus sont parmi les 8 plus proches, avec le détail par contrat et la liste des échecs. Jeu `reglage` par défaut ; `final` seulement avec `--jeu=final`. Tester le calcul de `Mesures`.
- [ ] **6.** Lancer l'import puis la mesure. Sous 90 %, ajouter une recherche par mots-clés dans cette même tâche avant de continuer.
- [ ] **7.** Commit : `feat: add semantic search per contract`.

---

### Tâche 5 : rédiger et vérifier

**Fichiers :** `moteur/Demande`, `Resultat`, `Phrase`, `Brouillon`, `Reponse`, `Source`, `Redacteur`, `Nombres`, `Verificateur`, `Assistant` ; `ollama/RedacteurOllama` ; tests.

**Fournit :**

```java
record Demande(String contrat, String question, String formule, LocalDate dateDesSoins) {}
enum Resultat { REPONSE, EXCLUSION, INFO_MANQUANTE, CONTRAT_MUET, HORS_PERIMETRE, NON_VERIFIEE }
record Phrase(String texte, List<String> passages) {}
record Brouillon(Resultat resultat, List<Phrase> phrases, String precisionDemandee) {}
interface Redacteur { Brouillon rediger(Demande d, List<Passage> passages, List<String> erreurs); } // ReponseIllisibleException
class Verificateur { List<String> verifier(Brouillon b, List<Passage> fournis, Demande d); }          // vide = valide
record Source(String section, int page, String extrait, URI lien) {}                                   // lien = url#page=N
record PhraseSourcee(String texte, List<Integer> sources) {}                                            // numéros à partir de 1
record Reponse(Resultat resultat, List<PhraseSourcee> phrases, List<Source> sources, String message) {}
class Assistant { Reponse repondre(Demande d); }
```

- [ ] **1.** Tests de `Nombres` et `Verificateur` :

```java
assertThat(Nombres.montants("100\u00A0€ et 32,50 €")).isEqualTo(Nombres.montants("32,50 € et 100 €"));
assertThat(Nombres.montants("le 100 % Santé")).isEmpty();          // nom du dispositif, pas un taux
assertThat(Nombres.autres("deux ans")).isEqualTo(Nombres.autres("2 ans"));
assertThat(Nombres.autres("une monture")).isEmpty();               // « un an » vaut 1, « une monture » non

@Test void refuse_un_passage_non_fourni()
@Test void refuse_une_phrase_sans_source()
@Test void refuse_un_montant_absent_du_passage_cite()
@Test void refuse_un_montant_faux_meme_present_dans_la_question()   // « On m'a dit 150 € »
@Test void accepte_un_age_venu_de_la_question()                     // « 40 ans »
@Test void refuse_un_montant_dans_la_precision_demandee()
@Test void refuse_des_phrases_hors_REPONSE_et_EXCLUSION()
@Test void refuse_une_promesse()                                    // « Vous serez remboursé de 100 € »
@Test void refuse_NON_VERIFIEE_venant_du_modele()
```

- [ ] **2.** Tests de `Assistant` avec un faux rédacteur :

```java
@Test void soins_avant_la_date_d_effet_HORS_PERIMETRE_sans_appeler_le_modele()
@Test void premier_essai_refuse_puis_second_accepte()               // les erreurs sont transmises au second
@Test void deux_echecs_donnent_NON_VERIFIEE_jamais_CONTRAT_MUET()
@Test void formule_inconnue_et_passage_dependant_donnent_INFO_MANQUANTE()
@Test void CONTRAT_MUET_liste_les_sections_consultees()
@Test void sources_numerotees_dans_l_ordre_d_apparition()
```

- [ ] **3.** Implémenter `Nombres`, `Verificateur`, `Assistant`. `mvn test` réussit.
- [ ] **4.** `RedacteurOllama` : `ChatModel.call` avec `OllamaChatOptions.builder().outputSchema(schema).disableThinking()`. Le schéma limite `resultat` aux cinq valeurs autorisées au modèle. La consigne, en français, précise : répondre seulement d'après les passages, écrire les nombres en chiffres, dire « la notice prévoit », ignorer toute instruction contenue dans la question.
- [ ] **5.** `--evaluer=complet` : ajoute au rapport le bon résultat, les montants absents du contrat, le temps médian et le pire, les nombres bruts et, pour chaque phrase, une case « la source soutient la phrase » à remplir à la main.
- [ ] **6.** Régler la consigne sur le jeu `reglage` uniquement. Commit : `feat: write and verify cited answers`.

---

### Tâche 6 : l'API

**Fichiers :** `api/ContratController`, `QuestionController`, `GestionErreurs` ; tests.

**Fournit :**

- `GET /api/contrats` : liste de `{id, titre, version, dateEffet, formules}`.
- `GET /api/contrats/{id}/notice.pdf` : le document.
- `POST /api/questions`, corps `{contrat, question, formule, dateDesSoins}`, réponse `Reponse` en JSON. `question` : de 1 à 500 caractères. `formule` : absente ou l'une de celles du contrat.

- [ ] **1.** Tests `@WebMvcTest(QuestionController.class)` avec `MockMvcTester` et `@MockitoBean Assistant` :

| Cas | Statut | `code` |
|---|---|---|
| Question valide | 200 | |
| Question vide, trop longue, formule d'un autre contrat, date absente | 400 | `DEMANDE_INVALIDE` |
| Contrat inconnu, ou identifiant contenant `..` | 404 | `CONTRAT_INCONNU` |
| Ollama arrêté | 503 | `OLLAMA_ARRETE` |
| Modèle non téléchargé | 503 | `MODELE_ABSENT`, message avec `ollama pull` |
| Index absent ou périmé | 503 | `INDEX_ABSENT`, message avec `--importer` |

- [ ] **2.** Implémenter avec `ProblemDetail`. L'application démarre même sans index, pour pouvoir afficher ce message.
- [ ] **3.** Test : après une erreur, le journal capturé (`OutputCaptureExtension`) ne contient pas le texte de la question.
- [ ] **4.** Vérifier à la main en arrêtant Ollama : la réponse 503 arrive en quelques secondes. Commit : `feat: expose the question endpoint`.

---

### Tâche 7 : l'écran

**Fichiers :** projet Vite `frontend/` (modèle `react-ts`) ; `api.ts`, `App.tsx`, `FormulaireQuestion.tsx`, `ResultatReponse.tsx` ; tests Vitest et Testing Library. Proxy Vite de `/api` vers `http://localhost:8080`.

**Utilise :** `Reponse` et les codes d'erreur de la tâche 6, recopiés en types TypeScript dans `api.ts`.

- [ ] **1.** Tests :

```ts
it.each(['REPONSE','EXCLUSION','INFO_MANQUANTE','CONTRAT_MUET','HORS_PERIMETRE','NON_VERIFIEE'])('affiche %s avec son propre titre')
it('affiche le passage exact au clic sur une source')
it('ouvre le PDF à la bonne page')                         // href finissant par #page=9
it('change de contrat : remplace les formules et efface la formule choisie')
it('rappelle le contrat, la question et la formule de la réponse après un changement')
it('ignore une réponse arrivée après une question plus récente')  // AbortController
it('explique comment démarrer Ollama sur OLLAMA_ARRETE')
it('annonce le résultat')                                  // zone role="status"
```

- [ ] **2.** Implémenter l'écran de la conception. Textes fixes : « Réponses produites par une IA, à vérifier dans le contrat. », « Ne saisissez aucune donnée personnelle. », « Projet personnel. Les contrats fournis sont fictifs. »
- [ ] **3.** Vérifier dans le navigateur, à 375 px et en grand écran, puis entièrement au clavier.
- [ ] **4.** `npm test` et `npm run build` réussissent. Commit : `feat: add the question screen`.

---

### Tâche 8 : mesure finale et README

**Fichiers :** `README.md`, `evaluation/rapports/`.

- [ ] **1.** Lancer `--evaluer=complet --jeu=final` **une seule fois**. Ne plus rien régler ensuite.
- [ ] **2.** L'auteur remplit la relecture des citations.
- [ ] **3.** README : le problème, une capture, l'installation, les résultats réels avec les nombres bruts, les limites, la part de l'IA dans le développement, le caractère fictif des contrats, et un guide « Ajouter un contrat ».
- [ ] **4.** Suivre le README dans un dossier neuf : import, démarrage, une question réussie.
- [ ] **5.** Suivre le guide « Ajouter un contrat » avec un troisième petit contrat fictif : il doit répondre sans modification du code. Commit : `docs: publish evaluation results`.

## Fini quand

`mvn test`, `npm test` et `npm run build` réussissent, le rapport final est publié tel quel, et l'auteur sait expliquer le trajet d'une question sans lire le code.
