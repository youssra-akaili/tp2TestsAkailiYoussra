# Utilisation de l'IA — TP 2 (tests LangChain4j) — Youssra Akaili

Outil utilisé : Claude (Anthropic).

---

## 1. Test 1 : poser des questions à Gemini avec LangChain4j

**Problème rencontré :** écrire la classe Test1 avec GoogleGenAiChatModel, puis une erreur
« Cannot resolve symbol 'googlegenai' » sur l'import.

**Raison de l'utilisation de l'IA :** manque de temps ; puis je ne comprenais pas l'erreur d'import.

**Prompt utilisé :** « ecrit test 1 », puis une capture d'IntelliJ avec l'erreur.

**Réponse de l'IA (extrait) :** code complet de Test1 (builder avec apiKey, modelName
"gemini-3.5-flash", temperature 0.7, puis modele.chat(question)). Pour l'erreur :
« le bon package est dev.langchain4j.model.google.genai (avec un point entre google et genai),
et non googlegenai ».

**Ce que j'ai appris :** J'ai compris que chaque appel à `modele.chat(question)` envoie seulement
la question du moment. Quand j'ai demandé « Comment je m'appelle ? », Gemini n'avait donc pas le
message précédent où j'avais donné mon prénom. J'ai aussi appris à chercher le nom exact du package
dans la dépendance LangChain4j affichée dans IntelliJ.

---

## 2. Test 2 : coût en tokens

**Problème rencontré :** afficher le nombre de tokens d'une requête et calculer son coût
et le nombre de requêtes pour dépenser 1 dollar.

**Raison de l'utilisation de l'IA :** manque de temps.

**Prompt utilisé :** « fait » (après le commit du test 1, pour passer au test suivant).

**Réponse de l'IA (extrait) :** code complet de Test2Couts, avec
`ChatResponse reponse = modele.chat(UserMessage.from(question));`,
`TokenUsage tokens = reponse.tokenUsage();`, `inputTokenCount()`, `outputTokenCount()`,
coût = tokensInput × prixInput / 1 000 000 + tokensOutput × prixOutput / 1 000 000,
nombre de requêtes = 1 / coût.

**Ce que j'ai appris :** J'ai compris qu'avec `modele.chat(String)`, je récupère directement le
texte de la réponse, tandis qu'avec `modele.chat(UserMessage)`, je récupère un `ChatResponse` qui
me donne aussi le nombre de tokens utilisés. Je calcule séparément le coût des tokens d'entrée et
celui des tokens de sortie, car leurs tarifs peuvent être différents, puis j'additionne les deux.

---

## 3. Test 3 : traducteur avec PromptTemplate et Prompt

**Problème rencontré :** utiliser les classes PromptTemplate et Prompt avec une variable,
puis avec 2 variables (langue et texte).

**Raison de l'utilisation de l'IA :** manque de temps.

**Prompt utilisé :** « ensuite »

**Réponse de l'IA (extrait) :** code complet de Test3Traducteur, avec
`PromptTemplate.from("Traduis le texte suivant en {{langue}} : {{texte}}")`,
une Map pour les valeurs des variables, `Prompt prompt = template.apply(variables);`
puis `modele.chat(prompt.text())`.

**Ce que j'ai appris :** J'ai compris que `PromptTemplate` est un modèle de texte avec des variables
comme `{{langue}}` et `{{texte}}`. Je mets la valeur de chaque variable dans une `Map`, puis
`apply(...)` remplit le modèle et me donne le `Prompt` final que j'envoie à Gemini.

---

## 4. Test 4 : embeddings

**Problème rencontré :** calculer la similarité de couples de phrases avec le modèle intégré
BgeSmallEnV15EmbeddingModel, puis avec un modèle de Google. Erreur Maven :
« Dependency 'dev.langchain4j:langchain4j-embeddings-bge-small-en-v15:1.22.0-beta32' not found ».

**Raison de l'utilisation de l'IA :** manque de temps pour le code ; je ne comprenais pas
l'erreur de dépendance.

**Prompt utilisé :** « apres » (pour passer au test 4), puis j'ai collé l'erreur Maven.

**Réponse de l'IA (extrait) :** code complet de Test4Embeddings, avec
`modele.embed(phrase).content()` et `CosineSimilarity.between(e1, e2)`, puis le modèle
GoogleGenAiEmbeddingModel avec `.modelName("gemini-embedding-001")` et
`.taskType(GoogleGenAiEmbeddingModel.TaskTypeEnum.SEMANTIC_SIMILARITY)`.
Pour l'erreur : l'IA a proposé la version 1.23.0-beta33 ; finalement la version
1.22.0-beta32 a été trouvée après la synchronisation Maven.

**Ce que j'ai appris :** J'ai compris qu'un embedding représente une phrase par une liste de nombres,
et que la similarité cosinus compare l'orientation de deux vecteurs pour estimer la proximité de leur
sens. Le score de 0,91 pour « chaud » et « froid » m'a montré que deux mots opposés peuvent être
proches parce qu'ils parlent tous les deux de température. Dans mon test, le modèle de Google s'en
sortait mieux en français parce qu'il est multilingue, alors que le modèle intégré est surtout conçu
pour l'anglais.

---

## 5. Test 5 : RAG 1 avec infos.txt

**Problème rencontré :** écrire le code du RAG avec easy-rag (je n'avais pas le code donné
par le prof), puis une erreur de compilation « package dev.langchain4j.model.embedding.onnx.bgesmallenv15
does not exist » dans Test4Embeddings, après avoir mis en commentaire la dépendance du modèle intégré.

**Raison de l'utilisation de l'IA :** manque de temps ; puis je ne comprenais pas pourquoi
le test 5 ne compilait pas alors que l'erreur était dans le test 4.

**Prompt utilisé :** « apres » (pour passer au test 5), puis j'ai collé l'erreur de build.

**Réponse de l'IA (extrait) :** code complet de Test5Rag1 avec
`FileSystemDocumentLoader.loadDocument("infos.txt")`, `InMemoryEmbeddingStore`,
`EmbeddingStoreIngestor.ingest(document, embeddingStore)`, et un assistant AiServices avec
`.contentRetriever(EmbeddingStoreContentRetriever.from(embeddingStore))`.
Pour l'erreur : « IntelliJ compile toutes les classes du projet avant de lancer un test »,
donc il fallait aussi mettre en commentaire les lignes du modèle intégré dans Test4Embeddings.

**Ce que j'ai appris :** J'ai compris que le `contentRetriever` cherche les passages d'`infos.txt`
liés à ma question et les ajoute au contexte envoyé à Gemini, ce qui lui a permis de répondre
« Felix ». Avec le test « Marseille », j'ai vu que Gemini a suivi l'information du fichier même si
elle contredisait ce qu'il avait appris pendant son entraînement, et j'ai compris qu'une entreprise
peut ainsi s'appuyer sur ses documents vérifiés pour réduire les hallucinations. J'ai aussi compris
que l'erreur du test 4 bloquait le test 5 parce qu'IntelliJ compilait les deux classes avant de
lancer mon test.

---

## 6. Test 6 : RAG 2 avec un PDF et une conversation

**Problème rencontré :** adapter le RAG à un PDF et permettre plusieurs questions dans la
même exécution. Je ne savais pas non plus quel PDF utiliser, car l'énoncé ne donnait pas de lien.

**Raison de l'utilisation de l'IA :** manque de temps ; je ne trouvais pas le PDF demandé.

**Prompt utilisé :** « fait » (pour passer au test 6), puis « quelle pdf? ».

**Réponse de l'IA (extrait) :** code complet de Test6Rag2 : comme Test5Rag1 mais avec
`FileSystemDocumentLoader.loadDocument("ml.pdf")` et une boucle avec un Scanner pour lire
les questions jusqu'à « fin ». Pour le PDF : prendre le support de cours du lien
« Support de cours » en haut de la page du TP 2.

**Ce que j'ai appris :** J'ai compris que je découpe le PDF en petits passages pour que le RAG puisse
retrouver ceux qui sont pertinents pour chaque question. Quand Gemini m'a dit que l'apprentissage
supervisé n'était pas dans le document, j'ai compris que les passages récupérés ne lui avaient pas
donné l'information nécessaire. J'ai aussi compris que l'historique lui permettait de savoir de
quelle information je parlais dans ma question sur la diapo, et qu'il pouvait donner son numéro si
le contexte le contenait.

---

## 7. Test 7 : utilisation d'outils (météo et géolocalisation)

**Problème rencontré :** adapter la classe MeteoTool fournie à mon package, écrire TestMeteo,
l'interface AssistantMeteo et Test7Outils, écrire les annotations @Tool et @P de la méthode
getCoordonnees, activer le logging, puis comprendre et expliquer les échanges JSON du logging.

**Raison de l'utilisation de l'IA :** manque de temps ; et je ne savais pas lire les longs
messages du logging pour repérer les parties liées aux outils.

**Prompt utilisé :** j'ai collé le code de MeteoTool et de la méthode de géolocalisation donnés
par le prof, puis la sortie de la console avec le logging.

**Réponse de l'IA (extrait) :** code de TestMeteo, AssistantMeteo et Test7Outils
(`AiServices.builder(AssistantMeteo.class).chatModel(model)
.chatMemory(MessageWindowChatMemory.withMaxMessages(20)).tools(new MeteoTool()).build()`),
annotations `@Tool("Retourne les coordonnées géographiques d'une ville…")` et
`@P(value = "Nom de la ville…", name = "ville")`, et `.logRequests(true)` / `.logResponses(true)`.
Pour le logging : 3 requêtes de l'application et 3 réponses du LLM ; le LLM demande
d'abord getCoordonnees, puis isPluiePrevue avec les coordonnées reçues, puis donne la réponse finale.
Remarque : l'IA avait retiré un import inutilisé (JsonArray) du code fourni par le prof ; il a été remis.

**Ce que j'ai appris :** J'ai compris que Gemini choisit l'outil et indique les arguments à utiliser,
puis mon application exécute la méthode Java et lui renvoie le résultat. Avec `@Tool`, je décris à
quoi sert l'outil, et avec `@P`, j'explique ce que chaque paramètre doit contenir. Pour Ouarzazate,
j'ai vu trois appels à Gemini, un pour demander les coordonnées, un pour demander la météo avec ces
coordonnées et un pour formuler la réponse finale. Je pourrais économiser des tokens en regroupant
les deux opérations dans un seul outil qui prend le nom de la ville, et le cas de Tokyo m'a montré
qu'après une erreur 503, Gemini peut quand même annoncer de la pluie sans avoir reçu de prévision.