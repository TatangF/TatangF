# Tatang F.
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=0:0D1117,50:1E1B4B,100:312E81&height=180&section=header&text=Tatang%20F.&fontSize=42&fontColor=E5E7EB&desc=AI%20Engineer%20%C2%B7%20Agentic%20AI%20%C2%B7%20LLMOps%20%C2%B7%20Cloud%20Security&descSize=16&descAlign=center&descAlignY=68" alt="Tatang F.  AI Engineer, Agentic AI, LLMOps et Cloud Security" />

<br>

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-61DAFB?style=for-the-badge&logo=react&logoColor=black)

![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FF6F00?style=for-the-badge&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB_Atlas-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-7C3AED?style=for-the-badge&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-38BDF8?style=for-the-badge&logoColor=white)

![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![Amazon S3](https://img.shields.io/badge/Amazon_S3-569A31?style=for-the-badge&logo=amazons3&logoColor=white)
![AWS CloudTrail](https://img.shields.io/badge/AWS_CloudTrail-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Railway](https://img.shields.io/badge/Railway-0B0D0E?style=for-the-badge&logo=railway&logoColor=white)

![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-635BFF?style=for-the-badge&logo=stripe&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Agile](https://img.shields.io/badge/Agile-0052CC?style=for-the-badge&logo=jira&logoColor=white)

</div>


## AI Engineer Architecte Systèmes Agentiques & LLMOps

Je conçois des systèmes d’IA générative pensés pour fonctionner en conditions réelles : avec des contraintes de fiabilité, de sécurité, de coût, de latence et de maintenance.

Mon travail ne s’arrête pas à l’appel d’un modèle. Je m’intéresse à l’architecture autour du modèle : orchestration des agents, accès aux outils, gestion du contexte, récupération documentaire, résilience multi-fournisseurs, observabilité et sécurité.

Je construis actuellement des agents IA appliqués à l’analyse des logs d’audit AWS CloudTrail, avec une attention particulière portée à la sécurité des agents, aux permissions et à l’exploitation des signaux d’audit.

---

## Ce que je fais

Je travaille sur des systèmes où l’IA doit produire une action utile, traçable et contrôlable.

Concrètement, cela comprend :

- Concevoir des architectures LLM capables de continuer à fonctionner lorsqu’un fournisseur rencontre une erreur, une limite de quota ou une indisponibilité.
- Mettre en place des agents qui utilisent des outils métiers de manière structurée, notamment via MCP et Function Calling.
- Construire des pipelines RAG : ingestion documentaire, segmentation, embeddings, recherche vectorielle et génération augmentée.
- Sécuriser les applications IA : gestion des permissions, protection des secrets, limitation des surfaces d’attaque et validation humaine des actions sensibles.
- Industrialiser les systèmes : APIs, streaming, tests, logs structurés, CI/CD et observabilité.
- Analyser les limites des modèles : mauvaise récupération de contexte, hallucinations, prompt injection, décisions agentiques instables et dépendance excessive aux outils.

---

## Projets

### PROF_MathsCPGE AI — Tutorat IA en production

[profmathscpge-ai.fr](https://www.profmathscpge-ai.fr/)

PROF_MathsCPGE AI est une plateforme de tutorat en mathématiques destinée aux élèves du collège jusqu’aux classes préparatoires. J’y travaille principalement sur la partie IA et l’architecture du produit.

Le système repose sur une architecture agentique : le modèle ne répond pas seulement à partir de son contexte, il peut également mobiliser des outils métiers selon le besoin de l’utilisateur.

Les outils exposés au modèle couvrent notamment :

- La recherche d’exercices.
- La consultation de la progression de l’élève.
- L’obtention d’une correction.
- La fourniture d’un indice sans donner directement la réponse.

L’architecture intègre une cascade multi-LLM entre Anthropic Claude, Groq avec Llama 3.3 70B et Google Gemini. En cas d’erreur de quota, de crédit ou d’indisponibilité, le système peut basculer vers un autre fournisseur afin de préserver la continuité du service.

J’ai également travaillé sur le streaming SSE, le prompt caching Anthropic, l’optimisation du temps de première réponse, le suivi de la consommation de tokens et la journalisation des erreurs.

La sécurité fait partie de la conception : authentification JWT, rate limiting, prompt système côté serveur et parcours conforme au RGPD.

**Stack :** Node.js, Express, MongoDB Atlas, React Native / Expo, Stripe, SSE, Anthropic API, MCP.

---

### EnterpriseRAG-Ollama — Pipeline RAG local

[EnterpriseRAG-Ollama](https://github.com/TatangF/EnterpriseRAG-Ollama)

Ce projet est un pipeline RAG local et open source, conçu dans le prolongement de mon expérience sur PROF_MathsCPGE AI.

L’objectif était de construire un système capable de répondre à partir de documents locaux, sans envoyer les données vers une infrastructure externe.

Le pipeline utilise LangChain, les embeddings HuggingFace `all-MiniLM-L6-v2`, ChromaDB comme base vectorielle et Ollama avec `llama3.2:3b` comme modèle local.

La récupération s’appuie sur une stratégie MMR, afin de privilégier des contextes à la fois pertinents et suffisamment diversifiés. Le projet comprend 18 tests automatisés avec pytest, couvrant notamment l’ingestion, le chunking, les embeddings et le retrieval.

**Stack :** Python, LangChain, ChromaDB, Ollama, Pytest.

---

## Mission en cours

### AI Engineering & Cloud Security — Autonomous Agents for AWS Audit Monitoring

**Statut : en cours**

Je travaille actuellement sur la conception d’agents IA autonomes et sécurisés appliqués à l’analyse des logs d’audit AWS CloudTrail.

L’idée est de ne pas considérer les logs CloudTrail comme un simple stockage d’événements, mais comme une source d’information exploitable pour comprendre l’activité d’un environnement AWS, détecter des comportements inhabituels et faciliter le suivi de contrôles de sécurité.

Le projet combine plusieurs dimensions :

- Collecte et structuration des événements CloudTrail.
- Configuration multi-région.
- Protection et chiffrement des journaux.
- Vérification de l’intégrité des fichiers de logs.
- Contrôle des politiques d’accès aux buckets S3.
- Analyse automatisée des événements d’audit par des agents spécialisés.
- Identification d’anomalies et de dérives de sécurité.
- Contribution au suivi des exigences de conformité, notamment SOC 2.

L’objectif n’est pas de remplacer l’analyse humaine, mais de réduire le temps nécessaire pour parcourir, comprendre et prioriser des événements techniques. Les agents doivent rester limités dans leurs permissions, traçables dans leurs actions et soumis à une validation humaine lorsqu’une opération devient sensible.

Ce projet est toujours en construction. Je ne présente pas la conformité SOC 2 comme acquise : il s’agit d’un axe de suivi et d’amélioration continue.

**Stack :** AWS CloudTrail, S3 Audit Logging, IAM, S3 Bucket Policies, Agents IA, Function Calling, MCP, AIOps, AI Security, Agile.

---

## Approche technique

### Agents et MCP

Un agent utile n’est pas un modèle qui « discute ». C’est un système capable de choisir une action, l’exécuter dans un périmètre contrôlé, observer le résultat, puis décider de la suite.

J’accorde une importance particulière à la boucle Plan – Action – Observation. Un agent doit savoir quand s’arrêter, quand demander une validation humaine et quand refuser une action qui dépasse son périmètre.

MCP permet de standardiser l’accès d’un agent à des outils et à des sources de données. Cela ne remplace pas la sécurité : un outil exposé à un modèle doit rester soumis à des permissions explicites, une validation des entrées et une traçabilité des appels.

### RAG et limites du RAG

Le RAG permet de ancrer une réponse dans des documents ou des données disponibles, mais il ne garantit pas l’exactitude.

Une mauvaise segmentation documentaire, un embedding peu pertinent ou une recherche vectorielle mal paramétrée peut produire un contexte incomplet. Le modèle peut alors donner une réponse fausse avec assurance.

C’est pourquoi je considère le RAG comme un système d’ingénierie, pas comme une simple intégration de base vectorielle. La qualité du chunking, la stratégie de récupération, l’évaluation des résultats et la gestion des cas sans réponse sont aussi importantes que le choix du modèle.

### Sécurité des agents

Le prompt injection direct ou indirect est un risque central des systèmes agentiques. Un contenu malveillant peut tenter de détourner le comportement d’un agent, notamment lorsqu’il accède à des outils, des fichiers, des API ou des données externes.

Un simple filtre ne suffit pas. Une architecture sécurisée combine plusieurs niveaux :

- Le principe du moindre privilège.
- Le sandboxing et l’isolation des environnements.
- La validation des entrées et des sorties.
- La limitation des outils accessibles.
- La validation humaine pour les actions sensibles.
- La protection des clés API, tokens et identifiants.
- La surveillance des appels d’outils et des actions exécutées.

### Sécurité web et API

Je m’intéresse également au parcours complet d’une requête web : DNS, CDN, serveur, rendu navigateur, authentification, tokens, webhooks et systèmes de paiement.

Cette vision permet de mieux comprendre où se trouvent les surfaces d’attaque : exposition d’API, fuite de secrets, mauvaise gestion des tokens, webhooks non vérifiés ou confiance excessive accordée au client.

---

## Stack technique

| Domaine | Technologies et concepts |
|---|---|
| **IA générative** | LLM, Transformers, Prompt Engineering, Prompt Caching, Anthropic API, Groq, Google Gemini |
| **Agents & MCP** | Function Calling, MCP, LangGraph, CrewAI, AutoGen, Plan – Action – Observation |
| **RAG** | LangChain, Embeddings, ChromaDB, MMR, Ollama |
| **Optimisation modèle** | LoRA, Fine-Tuning, évaluation de modèles — en exploration |
| **Sécurité IA** | Prompt Injection Safety, Sandboxing, Least Privilege, Human-in-the-loop, API Security |
| **Software Engineering** | Python, TypeScript, Node.js, Express, FastAPI, REST APIs, SSE, Pytest |
| **Cloud & Data** | MongoDB Atlas, Docker, Railway, CI/CD, Git, Kubernetes — en apprentissage |
| **AWS & Audit** | CloudTrail, S3 Audit Logging, IAM, S3 Bucket Policies, AIOps — mission en cours |
| **Méthodologie** | Agile, architecture logicielle, observabilité, tests automatisés |

---

## Ce sur quoi je travaille

- Architecture d’agents pour l’analyse des événements AWS CloudTrail.
- Sécurisation des agents : permissions, isolation, traçabilité et validation humaine.
- Industrialisation LLMOps : observabilité, résilience, coûts et qualité des réponses.
- Approfondissement de Kubernetes et des architectures cloud-native.
- Étude de LoRA et du fine-tuning, afin de mieux choisir entre prompting, RAG et adaptation de modèle.

---

## GitHub

<div align="center">

[![GitHub followers](https://img.shields.io/github/followers/TatangF?style=flat-square&label=Followers&logo=github)](https://github.com/TatangF)
[![Public repositories](https://img.shields.io/badge/dynamic/json?style=flat-square&label=Public%20repos&query=%24.public_repos&url=https%3A%2F%2Fapi.github.com%2Fusers%2FTatangF&logo=github)](https://github.com/TatangF?tab=repositories)

</div>

---

## Contact

- GitHub : [TatangF](https://github.com/TatangF)
- Site : [Ferol-Portfolio](https://portfolio-ferol-tatang.up.railway.app/#contact)
- LinkedIn : [LinkedIn ](https://www.linkedin.com/in/ferol-tatang/)
- Email : tatang.ferol@yahoo.fr
