### **Rapport sur l’utilisation des outils d’IA**

Dans le cadre du développement du programme de gestion d'inventaire, l'outil principal utilisé pour accélérer le processus a été **ChatGPT**. Cet outil a été particulièrement utile pour générer du code, fournir des explications techniques et résoudre des problèmes spécifiques rencontrés au cours du projet.

#### **Outil utilisé**

1. **ChatGPT (OpenAI)**  
   ChatGPT a été utilisé tout au long du projet pour répondre à divers besoins techniques. Par exemple, il m’a aidé à :
   - Générer des extraits de code pour interagir avec la base de données (SQLite).
   - Proposer des solutions pour l'importation et la manipulation des fichiers CSV.
   - Fournir des explications sur des concepts de programmation tels que la gestion des arguments en ligne de commande et les requêtes SQL.
   - Créer des exemples pour le fichier README.md afin d’illustrer les commandes d’utilisation du programme.
   - Résoudre des problèmes liés à des erreurs de logique ou de syntaxe rencontrées durant le développement.

   **Exemple d’utilisation :**  
   Lors de la mise en place de la fonctionnalité d'importation de fichiers CSV dans la base de données, j'ai demandé à ChatGPT de générer un modèle de code. ChatGPT a suggéré une structure qui permettait d’ouvrir et de lire le fichier CSV, puis d’insérer les données dans la base de données SQLite. Cette suggestion m’a permis de gagner un temps considérable dans l’écriture du code, bien qu’il ait fallu l’adapter à la structure précise de mon fichier CSV.

#### **Ce qui a bien fonctionné**

- **Génération rapide de code** : L’outil a grandement facilité la rédaction de code pour des tâches courantes, comme la gestion des requêtes SQL et le traitement des fichiers CSV. ChatGPT a permis de générer rapidement des solutions techniques adaptées aux besoins du projet.
  
- **Explications claires** : ChatGPT a fourni des explications claires sur des concepts techniques complexes, ce qui a été particulièrement utile lors de l’utilisation des bases de données et de la gestion des erreurs. Par exemple, il a expliqué comment structurer les requêtes SQL et éviter les erreurs courantes lors de l’insertion de données.

- **Résolution rapide des erreurs** : Lors de l’apparition de bugs ou de problèmes de syntaxe, ChatGPT a été efficace pour identifier des erreurs dans le code et proposer des solutions, souvent avec des explications sur la manière de corriger le problème.

#### **Ce qui a posé problème**

- **Dépendance excessive à l'IA** : Parfois, il y a eu une tendance à trop dépendre des suggestions générées par ChatGPT. Par exemple, certaines solutions proposées étaient génériques et nécessitaient des ajustements pour être parfaitement adaptées à la structure spécifique du projet.

- **Manque de contexte dans certaines situations** : Bien que ChatGPT soit excellent pour générer du code et fournir des solutions, il ne possède pas toujours le contexte complet du projet. Cela a parfois entraîné des suggestions qui n'étaient pas optimales ou qui ne tenaient pas compte de la logique globale du programme. Il a fallu un travail d'adaptation pour intégrer certaines propositions au projet en cours.

- **Gestion des erreurs** : Les suggestions générées par ChatGPT pour la gestion des erreurs étaient parfois insuffisantes ou trop simplistes. Il a fallu compléter ces propositions en ajoutant des vérifications supplémentaires et des traitements d’exception manuellement pour garantir une gestion robuste des erreurs (par exemple, lors de l’importation de fichiers CSV avec des données incorrectes).

- **"Rabbit Hole"** : De temps en temps, ChatGPT se contredisait lui même et entrait dans une sorte de boucle sans fin où il corrigeait une erreur, qui créait une nouvelle erreur, qui elle même était corrigée par une autre erreur etc,... causant parfois de gros problèmes de code à rallonge.

#### **Conclusion**

L’utilisation de ChatGPT a été un atout considérable tout au long du développement du programme de gestion d'inventaire. Il a facilité la génération de code, permis de résoudre rapidement des erreurs et fourni des explications techniques précieuses. Cependant, bien que l’outil soit puissant, il est essentiel de compléter ses suggestions par une analyse humaine pour garantir l’adaptabilité et la robustesse du code, en particulier lorsqu’il s’agit d’implémenter des fonctionnalités complexes ou de gérer des erreurs. 

En résumé, ChatGPT a été un excellent assistant de développement, mais son efficacité dépend largement du jugement humain pour finaliser et adapter les solutions générées.