# Konan Gervais N'GUESSAN
### Portfolio Data Scientist & AI Engineer

## À propos de moi
Passionné par les mathématiques appliquées, je suis titulaire de deux masters : Probabilités et Statistiques (Côte d'Ivoire) et Modélisation Statistique & Science des Données (Université Claude Bernard Lyon 1, France).

Mon parcours a d'abord pris la forme de la recherche académique. J'ai entamé une thèse portant sur la stabilisation d'équations différentielles stochastiques rétrogrades fortement couplées appliquées à l'optimisation de portefeuilles. Après presque deux années de recherche fructueuses, la disparition tragique de mon directeur de thèse a malheureusement interrompu ce projet.

Face à cette épreuve, j'ai fait le choix de la résilience en pivotant vers un domaine qui m'a toujours fasciné : la Data Science, puis l'ingénierie de l'IA.

Aujourd'hui, je combine la rigueur mathématique issue de la recherche avec la conception de systèmes d'IA qui tournent en production. Lors de mon stage chez EODD Ingénieurs Conseils, j'ai développé et déployé sur Google Cloud un outil de vision par ordinateur pour l'audit énergétique de bâtiments. Je suis aujourd'hui Teacher AI Assistant chez Jedha, où j'accompagne des apprenants sur les LLM, le RAG et les agents IA.

Mon expertise couvre :

- Le Machine Learning classique & l'analyse statistique

- La Vision par Ordinateur (Computer Vision)

- Le NLP et l'IA Générative : RAG, agents IA, orchestration avec LangGraph

- Le MLOps & l'industrialisation : API, conteneurisation, déploiement cloud, tâches planifiées

- L'évaluation des systèmes à base de LLM : protocoles d'annotation, métriques, calibration

Vous trouverez ci-dessous une sélection de mes projets récents. N'hésitez pas à me contacter si vous souhaitez échanger sur ces réalisations ou sur d'éventuelles opportunités de collaboration.


## 🚀 Projets Réalisés

### 🤖 Agent IA de veille concurrentielle — LangGraph, en production
Un agent qui suit chaque jour l'actualité de sept entreprises de l'IA (OpenAI, Anthropic, Mistral AI, Google DeepMind, Meta AI, Hugging Face, Cohere), qualifie chaque information et m'envoie chaque matin un e-mail avec les actualités importantes et des propositions de posts LinkedIn.

Le projet associe deux approches, chacune là où elle est la plus pertinente :
* **Un workflow pour la partie prévisible** : collecte de flux RSS, rattachement de chaque article à une entreprise, filtre de fraîcheur, dédoublonnage exact puis **sémantique par embeddings**, exclusion des articles déjà analysés. Tout est piloté par une configuration en base (Supabase) : changer de secteur revient à changer des lignes, pas du code.
* **Un agent pour la partie qui demande du jugement** : pour chaque article, un agent LLM choisit lui-même ses outils (consulter l'historique de l'entreprise, lire l'article complet, enregistrer son analyse) puis attribue un type d'événement, un score d'importance et un résumé. Il repère ainsi les articles où l'entreprise n'est que citée, ce qu'une recherche par mots-clés ne peut pas voir.
* **Une évaluation face au jugement humain**, sur 23 articles annotés à la main : **77 %** de types corrects, **0,6 point** d'écart moyen sur le score (échelle de 1 à 5), et **88 %** des simples mentions correctement repérées. Le seuil de la dédup sémantique a été calibré sur les données réelles.
* **Une mise en production** : code découpé en modules testables (25 tests unitaires sans réseau), exécution quotidienne automatique avec **GitHub Actions**, digest envoyé par e-mail.

🔗 **[Consulter le projet complet sur GitHub](https://github.com/Gervais-59/gent-veille-concurrentielle)** *(Inclut le schéma du graphe, la base de données et les résultats d'évaluation).*


### 🔍 Détecteur d'images générées par IA — Vision Transformer & explicabilité
Un classifieur qui distingue une photographie réelle d'une image générée par IA (Midjourney, Flux, SD3, DALL·E), et surtout une investigation sur les raisons de ses échecs.

* **Modélisation** : fine-tuning d'un Vision Transformer pré-entraîné (`google/vit-base-patch16`, 86 M de paramètres) sur un corpus de 14 000 images haute résolution, rééquilibré pour éviter un modèle qui répondrait toujours « réel ».
* **Mesurer la vraie généralisation** : **99,2 %** d'accuracy sur le jeu de test interne, mais **85 %** sur un corpus externe constitué à la main avec des générateurs récents. Toutes les erreurs vont dans le même sens (des images générées classées « réelles »), avec une confiance élevée : ce n'est pas un problème de seuil mais de couverture du corpus.
* **Diagnostic par explicabilité (Grad-CAM adapté au ViT)** : sur une image de moutons roses classée « réelle » à 99,9 %, le modèle regarde les textures (visage, laine, tissu) et ignore l'anomalie évidente. Il a appris un critère de **qualité photographique**, pas de **plausibilité de la scène**.
* **Expériences** : passage en résolution 384 (rappel des images générées de 53 % à 79 % hors distribution, tendance non significative au test de McNemar) et analyse spectrale de Fourier, documentée comme piste non concluante plutôt que comme fausse victoire.
* **Mise en production** : API d'inférence conteneurisée, déployée sur **Google Cloud Run**, modèle publié sur Hugging Face Hub.

🔗 **[Consulter le projet complet sur GitHub](https://github.com/Gervais-59/Projet_detection_fake_images)** — *[Démo en ligne](https://detecteur-ia-377340475077.europe-west1.run.app).*


### 📊 Prédiction de Churn Client — Pipeline MLOps de bout en bout
Projet complet de mise en production d'un modèle de Machine Learning, du preprocessing jusqu'au déploiement cloud. L'objectif : prédire le départ (churn) de clients télécom pour permettre des actions de rétention ciblées, sur le dataset **Telco Customer Churn** (~7 000 clients).

Ce projet illustre un **cycle MLOps complet**, au-delà du simple notebook :
* **Modélisation rigoureuse** : gestion du déséquilibre par SMOTE + undersampling (appliqué uniquement sur le train), comparaison de 3 modèles (Logistic Regression, Random Forest, XGBoost), sélection automatique du meilleur selon le F1-score.
* **Tracking d'expériences** avec MLflow : paramètres, métriques, artefacts et courbes ROC versionnés à chaque run.
* **Interprétabilité (SHAP)** : identification des facteurs de churn (ancienneté, type de contrat, écart entre facture actuelle et charge moyenne historique) avec lecture métier.
* **Industrialisation** : API de serving FastAPI, logging des prédictions en PostgreSQL avec endpoints de monitoring (détection de *model drift*), le tout orchestré par Docker Compose.
* **Déploiement cloud** : API conteneurisée déployée sur **Google Cloud Run**, avec une interface **Streamlit** publique pour la démonstration.

🔗 **[Consulter le projet complet sur GitHub](https://github.com/Gervais-59/Churn_client_ia)** — *Démo API (Swagger) et interface Streamlit en ligne.*


### 📈 Prédiction de l'évolution de l'action Apple (AAPL) via Temporal Fusion Transformer (TFT)
Face au bruit boursier, ce projet démontre comment le modèle TFT surpasse les modèles classiques (comme les LSTM) pour la prévision financière. Le modèle s'appuie sur 4 forces majeures : 
* La fusion de données hétérogènes.
* La sélection dynamique des variables.
* La prévision probabiliste par quantiles (idéal pour la gestion du risque).
* Une haute interprétabilité (mécanisme d'attention limitant l'effet "boîte noire").

🔗 **[Consulter le projet complet sur GitHub](https://github.com/Gervais-59/Projet_Bourse_Apple/tree/main/Projet_bourse_Apple)** *(Inclut le code source et le rapport PDF explicatif).*


### 🔍 Exploration et Réduction de Dimension : ACP & ACM appliquées
Ce dépôt regroupe deux projets d'analyse de données multivariées, démontrant comment les méthodes factorielles permettent d'extraire le signal pertinent et de pallier les limites du Machine Learning classique face à des données complexes ou restreintes.

* **Détection d'anomalies réseau par ACP (Cybersécurité) :** Modélisation du trafic d'un réseau à commutation optique par rafales (OBS) pour identifier des attaques par inondation de type *BHP Flooding*. Face au manque de données nécessaires à un apprentissage supervisé classique, l'ACP a permis de caractériser le comportement "normal" du réseau et d'isoler géométriquement la "signature de l'attaque" (anomalies de latence), indépendamment de la simple saturation volumétrique.
* **Prédiction de faillite d'entreprises par ACM (Finance) :** Évaluation du risque de défaillance d'entreprises à partir de critères purement qualitatifs (compétitivité, flexibilité financière, risques de gestion définis par des experts). L'Analyse des Correspondances Multiples a permis de synthétiser ces données complexes et de démontrer une dichotomie quasi-parfaite sur le premier axe factoriel entre les entreprises saines et celles en faillite.

🔗 **[Consulter le projet complet sur GitHub](https://github.com/Gervais-59/ACP_python)** *(Inclut les scripts R/Python et le rapport d'étude).*


### ⚖️ Assistant juridique RAG — Droit du travail ivoirien

> Un assistant documentaire qui répond à des questions en langage naturel sur le droit du travail ivoirien, avec citations d'articles vérifiables et abstention explicite hors du corpus.

**Corpus indexé** : Code du travail (loi n°2015-532), 27 décrets d'application, 3 arrêtés, 1 ordonnance, 2 lois annexées (traite des enfants, délais), Convention collective interprofessionnelle du 19 juillet 1977 — soit **516 pages, 1 093 articles** structurés en chunks citables.

🔗 **[Consulter le projet complet sur GitHub](https://github.com/Gervais-59/RAG_Jurisprudence)**

#### 🎯 Le problème

Le droit ivoirien est numériquement peu doté : textes dispersés, jurisprudence difficile d'accès, aucun dataset propre, aucun modèle spécialisé. Un simple LLM généraliste, questionné sur ce droit, hallucine des règles empruntées au droit français ou invente des chiffres. Pour un domaine où la citation exacte fait la valeur du produit, c'est rédhibitoire.

#### 💡 La solution

Un système **RAG** (Retrieval-Augmented Generation) qui sépare la connaissance (dans le corpus contrôlé) du rédacteur (LLM). Chaque question déclenche : (1) une recherche des passages pertinents, (2) leur transmission au LLM avec des règles strictes, (3) une réponse sourcée article par article — avec obligation de s'abstenir quand la réponse n'est pas dans le corpus.


#### 🏗️ Architecture

Chaîne de traitement en 6 étages, chaque composant justifié par un test qui l'a rendu nécessaire :

| Étage | Rôle | Choix technique |
|---|---|---|
| 1. Extraction | PDF 516 pages → texte propre | `pdfplumber` (après comparaison avec pypdf/PyMuPDF) |
| 2. Chunking structurel | Texte → 1 093 articles + métadonnées | Regex multi-format (`Art. X.Y`, `ARTICLE PREMIER`...) |
| 3. Indexation dense | Chunks → vecteurs 768d | `intfloat/multilingual-e5-base`, ChromaDB |
| 4. Indexation lexicale | Chunks → index BM25 | `rank-bm25`, tokens nombres-pointés |
| 5. Retrieval hybride | Question → 8 passages | Fusion RRF + routeur de références exactes |
| 6. Génération | Passages → réponse sourcée | Llama 3.3 70B via Groq (API OpenAI-compatible) |


#### 📊 Résultats mesurés

Évaluation sur un jeu de 15 questions annotées à la main (5 couvertes, 5 difficiles, 5 hors-corpus) :

| Métrique | Score | Interprétation |
|---|---|---|
| **Recall@8** — questions couvertes | **100%** (5/5) | L'article pertinent est toujours dans les 8 passages transmis au LLM |
| **Recall@8** — questions difficiles | **80%** (4/5) | 4/5 — l'échec restant appelle une reformulation LLM (voir *Limites*) |
| **Recall@1** — global | **60%** | Le meilleur passage est souvent le bon dès le premier rang |
| **Abstention** — hors-corpus prononcée | **5/5** | La phrase d'abstention exacte est produite |
| **Abstention** — hors-corpus pure | **5/5** | Aucune tergiversation ni hallucination avant l'abstention |
| **Fidélité** des réponses | **6/10 fidèles**, 4/10 approximatives, **0/10 fausses** | Zéro invention, approximations liées majoritairement au retrieval |
| **Latence** | **1 à 4 s / réponse** | Compatible avec un usage interactif |

**Comparaison de LLM sur les mêmes 3 questions de test** :

| Modèle | Latence | Fidélité | Abstention |
|---|---|---|---|
| Llama 3.2 3B (local, Ollama) | ~5 min/réponse | Correcte | Hallucine des taux inventés sur la TVA |
| Llama 3.1 8B (local, Ollama) | ~8 min/réponse | S'abstient à tort quand la réponse est en position 1 | Correcte |
| **Llama 3.3 70B (Groq)** | **~2 s/réponse** | **Nuancée, hiérarchisée, complète** | **Parfaite** |

Enseignement transposable : dans un RAG, le LLM n'est pas interchangeable — un même retrieval donne des réponses de qualité radicalement différente selon le rédacteur. Le compromis coût/qualité/confidentialité est un vrai choix d'architecture.


#### 🔧 Décisions de design (les choix non triviaux et pourquoi)

##### 1. Chunking structurel par article

**Pourquoi** : le découpage naïf par blocs de N caractères est le défaut des tutoriels. Un texte juridique a une unité naturelle — l'article — qui est à la fois sémantiquement cohérente et directement citable. Résultat : chunks de 250-860 caractères médians selon la section, chacun accompagné de son texte parent (décret d'origine) pour une citation exacte comme *« Art. 2, Décret n°96-195 du 7 mars 1996 »*.

##### 2. Recherche hybride (dense + BM25 + routeur)

**Pourquoi trois moteurs** : une batterie de tests a révélé trois familles d'échecs du retrieval dense seul :
- « Article 14.5 » remontait 14.4, 14.1, 14.2 — les identifiants exacts sont l'angle mort des embeddings.
- « Virer sans préavis » ne remontait aucun article pertinent dans le top 10 — l'argot est absent du corpus.
- « TVA » (hors-corpus) obtenait une similarité *supérieure* à des questions légitimes — la similarité ne détecte pas le hors-sujet.

**Remèdes** : BM25 pour les termes exacts, routeur avec consultation directe par métadonnées pour les références (« article X.Y »), désambiguïsation sémantique quand plusieurs textes ont un « article 2 » (44 candidats dans le corpus).

##### 3. Enrichissement des passages avec leur référence

Chaque passage indexé est préfixé de sa référence : `« Code du travail, Art. 14.5 — [contenu] »`. La référence devient du texte indexable : BM25 matche « 14.5 » littéralement, le dense gagne le contexte du texte d'appartenance.

##### 4. Métadonnées honnêtes contre citations mensongères

Le corpus contient des lois annexées après le code (loi 2010-272 sur le travail des enfants, loi 96-670 sur les délais) dont les articles étaient initialement étiquetés « Code du travail ». Correction : reconnaissance de « LOI N° … » comme texte parent, champ `reference` calculé au chunking. Sur un outil juridique, citer le mauvais texte est le péché capital.

##### 5. Abstention côté LLM, pas côté similarité

Un seuil sur les scores de similarité aurait rejeté des questions légitimes et accepté la TVA (score plus élevé). L'abstention est donc confiée au LLM, avec une phrase d'abstention exacte imposée par le system prompt. Mesuré : 5/5 sur hors-corpus, pas de faux négatifs sur les questions couvertes.


#### ⚠️ Limites connues et améliorations futures

Un projet portfolio honnête nomme ses limites — et donne le remède pour chacune :

| Limite constatée | Cause | Amélioration prioritaire |
|---|---|---|
| Question « télétravail encadré ? » sort du top 10 | Question abstraite, articles concrets → mots-clés ne matchent pas | Reformulation de la question par le LLM avant retrieval |
| Recall@1 à 60% (mais R@8 à 100%) | Le système trouve, mais classe imparfaitement | Ajout d'un re-ranker cross-encoder sur le top 20 |
| Réponse au calcul de l'indemnité de licenciement basée sur un décret abrogé (96-201) | Le corpus contient l'ancien ET le nouveau texte sans hiérarchie temporelle | Enrichir les chunks avec un champ `en_vigueur` / `abroge_par` |
| Registre argotique partiellement problématique | Le corpus n'a pas ce registre | Reformulation LLM (même remède que la limite 1) |

**Hors périmètre V1 mais souhaitable** : élargissement à la jurisprudence de la CCJA, aux Actes uniformes OHADA, à la Constitution ivoirienne.

**Avertissement d'usage** : cet outil fournit de l'information documentaire et non un conseil juridique. Les textes indexés sont ceux publiés jusqu'à 2022 — vérifier les évolutions récentes avant toute décision. Consulter un professionnel du droit pour toute situation réelle.
