# Share with you : assistant conversationnel IA dans Snowflake

Application de chat développée avec Streamlit in Snowflake. Elle interroge un LLM (Mistral Large 2) via Snowflake Cortex et enregistre chaque échange dans une table Snowflake : les données ne quittent jamais la plateforme.

Projet réalisé dans le cadre du MBA Big Data & IA (MBA ESG).

## Fonctionnalités

- Chat avec mémoire : tout l'historique de la discussion est renvoyé au modèle à chaque question
- Réglages dans la barre latérale : choix du modèle et de la température
- Persistance : chaque message (rôle, contenu, modèle, horodatage) est enregistré dans la table DB_LAB.CHAT_APP.CONVERSATIONS
- Bouton pour effacer la discussion

## Fonctionnement

1. Le message de l'utilisateur est affiché puis enregistré dans Snowflake.
2. L'historique est reconstruit dans l'ordre attendu par Cortex : un message système en premier, puis les messages utilisateur et assistant.
3. La conversation est envoyée au modèle par une requête SQL (SNOWFLAKE.CORTEX.COMPLETE) exécutée via Snowpark, plus stable que l'appel Python sur un compte d'essai.
4. La réponse est extraite du JSON renvoyé, affichée, puis enregistrée à son tour.

## Stack

Snowflake (Cortex, Snowpark, Streamlit in Snowflake), Python, SQL, Mistral Large 2

## Lancer le projet

1. Dans une feuille de calcul Snowflake, exécuter setup_queries.sql : il crée l'entrepôt WH_LAB, la base DB_LAB, le schéma CHAT_APP et la table CONVERSATIONS, puis teste l'appel à Cortex.
2. Dans Snowsight, créer une application Streamlit dans DB_LAB.CHAT_APP avec l'entrepôt WH_LAB, puis y coller le code de app_streamlit.py.

Cortex doit être disponible dans la région du compte Snowflake.

## Aperçu

<img width="1539" height="897" alt="Interface de chat" src="https://github.com/user-attachments/assets/435a4ac2-aeee-48f7-abf2-62f38cc88d54" />

<img width="1531" height="859" alt="Échange avec l'assistant" src="https://github.com/user-attachments/assets/fd6ba11b-0759-4a4e-abc7-4b741250cf46" />

## Structure

```
app_streamlit.py     application Streamlit (interface, appel à Cortex, enregistrement)
setup_queries.sql    création de l'environnement Snowflake et de la table
```

## Pistes d'amélioration

- Remplacer la construction des requêtes SQL par concaténation par des requêtes paramétrées
- Proposer plusieurs modèles Cortex dans la liste de choix
