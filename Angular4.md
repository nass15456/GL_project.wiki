**### -- Angularjs vs Angular2/4 --**

-Angularjs est basé sur les MVC.
-Angular2/4 sont basés sur les services/ controlleurs.


-Angularjs utilise javascript pour créer l'application.
-Angular2/4 utilisent typescript pour créer l'application.



**### --typescript vs java script -- **

TypeScript : est un sur-ensemble de JavaScript qui fournit principalement un typage, des classes et des interfaces statiques optionnels. L'un des grands avantages est de permettre aux IDE de fournir un environnement plus riche pour repérer les erreurs courantes lorsque vous tapez le code.

JavaScript :C'est un langage orienté objet à prototype, c'est-à-dire que les bases du langage et ses principales interfaces sont fournies par des objets qui ne sont pas des instances de classes.

TypeScript a  été créé pour  «identifier systématiquement les constructions susceptibles d'être des erreurs». Cela nous permet de faire des hypothèses sûres sur l'état pendant l'exécution. Comparons les fonctions JavaScript et TypeScript suivantes:

`// Fonction JavaScript de base getPassword ( clearTextPassword ) { if ( clearTextPassword ) { return 'mot de passe' ; } return '********' ; }
 
     
         
    
     


laissez password = getPassword ( 'faux' ); // "mot de passe" `


Rien en JavaScript n'empêchera un script d'appeler getPassword (...) avec des paramètres invalides (non booléens) qui entraîneront une erreur silencieuse lors de l'exécution. Cela peut être entièrement évité au moment de la compilation en utilisant les annotations de type de TypeScript:


`// Écrit avec la fonction TypeScript getPassword ( clearTextPassword : booléen ) : string { if ( clearTextPassword ) { return 'mot de passe' ; } return '********' ; }
    
     
         
    
     


laissez password = getPassword ( 'faux' ); // throws: erreur TS2345: L'argument de type '' false '' n'est pas assignable au paramètre de type 'boolean'. `



**### --Angular4 vs Angular2--**

Angular4 est compatible avec les versions plus récentes typeScript 2.1 et typeScript 2.2 Cela aide à mieux vérifier le type


