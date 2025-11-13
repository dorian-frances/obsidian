# La notion de cluster, services et tasks
Dans un cluster AWS, on va trouver les notions suivantes :
- **cluster** : c'est ce qui gère l'ensemble de nos conteneurs qui tournent
- **service** : ce qui permet de gérer le déploiement de tâches
- **tâches** : c'est plus ou moins un conteneur qui tourne. On peut avoir plusieurs tâches (plusieurs instances de notre application) qui tournent dans un même service pour faire ce que l'on appelle du [[Rolling Update AWS|rolling update]].

