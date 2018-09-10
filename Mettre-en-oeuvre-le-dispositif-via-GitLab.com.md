Welcome to the gitlabFirstTest wiki!  
jcv - 10/209/2019  
  
# Mettre en oeuvre le dispositif CI/CD via GitLab.com  
  
.../...
  
__Question : d'où intervient le fichier .gitlab-ci.yml ?__  
> Le fichier .gitlab.yml permet de configurer ce que le CI va faire avec le projet. Il se situe à la racine du dépôt.  
> A chaque push sur le dépôt distant, GitLab va chercher le fichier .gitlab-ci.yml et démarrer les travaux (jobs) dans les Runners en fonction du contenu du fichier du commit concerné.  
  
_Remarque : il existe un outil Lint dans la page /ci/lint dans l'espace de nommage du projet. Il y aussi un bouton "Ci Lint" qui permet d'aller sur la page CI/CD -> Pipelines et Pipelines->Jobs dans le projet._  
  
__Question : comment faire intervenir et comment intervient un exécuteur (Runner) ?__  
> Dans GitLab, les Runners exécutent les travaux (jobs) défini dans .gitlab-ci.yml. Un Runner peut être une machine virtual, un VPS, une machine réel, un container Docker ou même un cluster de containers. GitLab et les exécuteurs communiquent avec une API. Ainsi, la seul contrainte est que l'exécuteur dipose d'un réseau pour accéder au serveur GitLab. Un exécuteur peut être affecté à un projet ou plusieurs (Shared Runner).  
> Pour faire fonctionner l'exécuteur, il faut [l'installer](https://docs.gitlab.com/runner/install/) et le [configurer](https://docs.gitlab.com/ee/ci/runners/README.html#registering-a-specific-runner). Ensuite, il est possible de voir l'exécuteur dans la page des excuteurs du projet, soit Settings -> CI/CD.  
  
## GitLab Runner  
  
> GitLab Runner est un projet opensource écrit en Go pour exécuter les travaux (jobs) et envoyer les résultats à GitLab. Il est exécuté selon des exigences sans langage spécifique et binaire simple.  
  
> Veiller au compatibilité GitLab Runner / GitLab  
  
> __# Inscrire votre Runner sur Gitlab__  
> Sur GitLab.com plusieurs exécuteurs sont déjà mis à disposition. Ils permettent de lancer plusieurs pipelines en parallèle pour avoir les retours plus rapidement. Ce sont des Shared Runners. S'il y a beaucoup d'activités sur un projet, les pipelines des autres projets seront alors en attente qu'ils soient à nouveau disponibles.  
__# Source :__ https://guillaumebriday.fr/installer-et-utiliser-les-gitlab-runners  
  
> __# Installer GitLab Runner on GNU/Linux__  
> 3 façons d'installer GitLab Runner : Docker, chargement d'un binaire en manuel, ou utiliser un dépôt pour rpm/debpackages. Je présente l'installation manuelle ci-dessous :  
> __A faire ...__
  
> __# Utiliser Gitlab CI sans docker__  
__# Source :__ https://gitlab.com/gitlab-org/gitlab-runner/blob/master/docs/executors/shell.md  
  
__# Sources__  
- https://docs.gitlab.com/ee/ci/quick_start/README.html  
- https://docs.gitlab.com/runner/    
