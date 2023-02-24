![TO DO LIST](https://user-images.githubusercontent.com/77583125/221150245-8dec749a-89e5-448b-bb2b-81c665b369b1.jpg)
# Contribuer à Todo List & Co

Cette application est basée sur le framework symfony 6.1, PHP et Twig (template).


Pour contribuer au projet, il est indispensable de savoir utiliser Git et le client GitHub (le projet étant hébergé sur Github).


Pour en savoir plus sur Git, vous pouvez vous rendre sur la [documentation officielle](https://git-scm.com/doc) ou sur la [documentation proposée par GitHub](https://help.github.com/en/github/using-git) .


Pour en savoir plus sur GitHub, rien de mieux que [la documentation officielle](https://help.github.com/en) !


Pour contribuer à ce projet, vous devez respecter les étapes suivantes  


## 1- Cloner le projet


La première étape consiste à cloner notre projet sur votre espace de travail local. Faites donc la commande suivante :


https://github.com/LeaVc11/P8_ToDo.git

## 2- Créer une branche


Pour créer une branche, faites, à la racine du projet :


git checkout -b <branch-name>


git push -u origin <branch-name>

## 3- Code


Développez ce que vous souhaitez mettre en place. 


Il faut que votre travail ne sera pas accepté s'il ne respecte pas les règles suivantes :


•	Respecter les standards PSR-1, PSR-2, PSR-12 du langage PHP. Ces recommandations font partie des [normes de codage](https://www.php-fig.org/) à respecter.


•	Respecter les bonnes pratiques de Symfony 6.1


•	Respectez la structure des fichiers mis en place ainsi que la logique de l'application. Par exemple, ne communiquez pas directement avec la base de données dans un contrôleur.


## 4- Exécutez les tests


Dernière chose avant de soumettre votre travail, veuillez vérifier que votre code ne casse pas notre application. Pour vérifier, exécutez PHPUnit :


**php bin/console doctrine:fixtures:load et php bin/phpunit**

Si les tests vous montrent des erreurs, veuillez les corriger. Dans tous les cas, notre équipe teste votre travail. S'il contient des erreurs, il les ignorera.


## 5- Soumettre une pull request


Pour pouvoir soumettre une pull request, assurez-vous d'avoir suivi l'étape 2 et d'avoir envoyé vos modifications locales au dépôt, par la branche de développement.


Ensuite dans la section Pull Requests du projet et créez votre pull request.


Pour plus d'informations sur la façon d'ouvrir la demande de tirage, vous pouvez aller sur le [lien suivant](https://help.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)



