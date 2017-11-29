Le Routing Permet de faire le routage entre les pages ( Component ) 
Pour ce faire on doit importer le service de routage : 

<pre>
import { RouterModule, Routes } from '@angular/router';
</pre>


puis on définie le lien vers la page dans **Appmodule** : Exemple ajouter une route vers la page **Acount** 

<pre>
   RouterModule.forRoot([
        
 {
        path: 'acount',
        component :AcountComponent
      },
]

</pre>


une fois la route est défini on ajoute la balise router-outlet, lorsque l'URL du navigateur pour cette application devient /acount, le routeur associe cette URL au chemin /acount de la route et affiche AcountComponent après le RouterOutlet que vous avez placé dans le code HTML de la vue hôte.

<pre>
&lt;router-outlet&gt;&lt;/router-outlet&gt;
Le contenu de la page acount est affiché ici.
</pre>


