# Rendu - Yahia Mabrouk

Interface : http://ec2-54-234-27-54.compute-1.amazonaws.com (l'adresse change au redémarrage de l'instance)

## Étape 1 - Repartir de zéro

```
$ aws sts get-caller-identity --query Account --output text
693214247158
$ aws cloudformation describe-stacks --stack-name llm-lab --query "Stacks[0].StackStatus" --output text
An error occurred (ValidationError) when calling the DescribeStacks operation: Stack with id llm-lab does not exist
$ aws ecr describe-repositories --query "repositories[].repositoryName" --output text
(vide)
```

## Étape 2 - Lab 4 : CloudFormation

Sortie de `describe-stacks` :

<img width="1190" height="937" alt="etape-2-describe-stacks" src="https://github.com/user-attachments/assets/7e7ef462-66e6-4d60-a238-3c29cc81d10f" />

Interface qui répond à une question :

CAPTURE À AJOUTER

## Étape 3 - Lab 5 : pipeline CI/CD

Historique de l'onglet Actions :

<img width="1190" height="937" alt="etape-3-historique-actions" src="https://github.com/user-attachments/assets/bfca5167-785b-426b-b101-b7efb52b3ec9" />

Exécution rouge de la tâche 4 (`test` en échec, `deploy` ignoré) :

<img width="1190" height="937" alt="etape-3-test-rouge" src="https://github.com/user-attachments/assets/1b3d59b2-ca31-41bf-8df2-5c72a596f6fe" />

```
FAILED tests/test_api.py::test_message_trop_long - AssertionError: assert 200 == 422
1 failed, 11 passed
```

## Étape 4 - Lab 6 : modèle affiné

Rappel des deux modèles (tâche 5) :

```
llama3.2:3b       rappel moyen  40.7 % · réponses à plus de 80 % : 0/5 · 3.0 tokens/s · 151 s
eps-assistant     rappel moyen 100.0 % · réponses à plus de 80 % : 5/5 · 3.1 tokens/s · 65 s
```

En-tête « eps-assistant · modèle prêt » :

CAPTURE À AJOUTER

## Étape 5 - Lab 7 : RAG

Réponse avec ses sources (question envoyée à l'API de l'application depuis l'instance, modèle llama3.2:3b) :

```
Q: Combien coûte le cycle ingénieur pour un étudiant tunisien ?
R: Pour l'année 2026/2027, le cycle ingénieur coûte 7 849 DT par an pour un étudiant tunisien.
Sources: [24] 0.818, [23] 0.727, [26] 0.727
```

Les quatre rappels (tâche 6) :

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| llama3.2:3b | 42.5 % | 75.3 % |
| eps-assistant | 100 % | 100 % |

Session TEF après le commit de la tâche 7 (54 passages, version 9e2b53b) :

```
Q: Quand a lieu la session TEF Canada organisée à l'école ?
R: La session TEF Canada se tiendra le 14 novembre 2026, de 8 h à 16 h.
Sources: [54] 0.723, [40] 0.599
```

Capture de l'interface avec la ligne « Sources » :

CAPTURE À AJOUTER

## Parties 1 et 2 - Registre S3 et modèle v1

Sortie de `get-bucket-versioning`, puis de `aws s3 ls` :

<img width="1190" height="937" alt="parties-1-2-registre-s3" src="https://github.com/user-attachments/assets/cb63c564-da6f-4677-a679-2c65a016faa5" />

Empreinte SHA-256 de v1 :

```
08cf3dd18ab37ae4392fb490059ac1f1e30cf8935749f8a8d4a341b1cbf86d36  /opt/llm/v1.gguf
```

## Parties 3 à 5 - Déploiement du modèle v1 par le pipeline

Étape « Déployer le modèle » (exécution 10, commit d436273) :

<img width="1190" height="937" alt="partie-5-deployer-le-modele" src="https://github.com/user-attachments/assets/e8e9c5a5-1245-4585-beca-fab4fd4434b5" />

```
Version d436273, modèle eps-assistant:v1 en service
```

En-tête « eps-assistant:v1 · modèle prêt » :

CAPTURE À AJOUTER

### Questions de la partie 4

**Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ?** Le nom contient la version (`eps-assistant:v1`) : si elle est déjà installée, télécharger 2 Go serait inutile. Un retour en arrière se résume donc à changer le modèle dans `.env` et à redémarrer l'application, ce qui prend quelques secondes.

**Que se passe-t-il si `MODEL_SHA256` ne correspond pas ?** Le script supprime le fichier, affiche « Empreinte différente » et s'arrête avec une erreur : le job `deploy` échoue. Le `.env` n'est pas modifié, car il ne change qu'à la fin du script. L'ancienne version reste en service.

**Pourquoi le nom `eps-assistant:v1` et non `eps-assistant` ?** Chaque version garde sa propre étiquette. Plusieurs versions coexistent dans Ollama sans s'écraser, on sait laquelle est en service, et on peut revenir à l'une d'elles.
