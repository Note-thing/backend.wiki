## CI / CD 
Le pipeline CI/CD se compose de deux github actions :

### CI rails 
L'action CI rails sera exécutée automatiquement sur les branches main, test et deploy. Cette action va venir exécuter tous les tests
à l'aide de [rspec](https://rspec.info/). Afin de pouvoir lancer les tests, on setup une base de donnée mysql avant l'exécution des tests.

Cette action va : 
1. Installer mysql
2. Télécharger le commit depuis github
3. Faire un ```bundle install``` afin d'installer les différentes dépendances nécessaires
4. Lancer le service mysql
5. Exécuter ```rails db:create```, ```rails db:schema:load``` et ```rails db:migrate```
6. Lancer les tests avec ```rspec```

### CD rails
L'action CD rails elle est automatiquement exécutée sur la branche deploy. On peut également l'exécuter manuellement sur n'import
quelle branche. Cette action va venir déployer sur l'infrastructure AWS la branche concernée. Elle s'occupe également de gérer
l'arrêt et le redémarrage afin d'avoir un déploiement totalement automatique sans interaction humaine.

Cette action va : 
1. Télécharger le commit depuis github
2. Se connecter en SSH sur le serveur de production
3. Stopper le service
4. Télécharger les fichiers sur le serveur via [rsync](https://doc.ubuntu-fr.org/rsync)
5. Exécuter un [script](https://github.com/Note-thing/backend/blob/main/scripts/script.sh) sur le serveur qui va installer les dépendances via ```bundle install```, faire les migrations de la database avec ```rails db:migrate``` et relancer le service