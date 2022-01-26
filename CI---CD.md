## CI / CD 
Le pipeline CI/CD se compose de deux github actions :

### CI rails 
L'actions CI rails sera exécutée automatiquement sur les branches main et test. Cette action va venir exécuter tous les tests
à l'aide de [rspec](https://rspec.info/).

### CD rails
L'action CD rails elle est automatiquement exécutée sur la branche deploy. On peut également l'exécuter manuellement sur n'import
quelle branche. Cette action va venir déployer sur l'infrastructure AWS la branche concernée. Elle s'occupe également de gérer
l'arrêt et le redémarrage afin d'avoir un déploiement totalement automatique sans interaction humaine.