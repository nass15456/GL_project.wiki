Les composants constituent le bloc de construction le plus élémentaire d'une interface utilisateur dans une application angulaire. Une application angulaire est un arbre de composants angulaires. Les composants angulaires sont un sous-ensemble de directives. Contrairement aux directives, les composants ont toujours un modèle et un seul composant peut être instancié par un élément dans un modèle.

Chaque Component contient une Template la ou on met le code HTML. Les Template peuvent être déclaré à ou bien l’intérieur
ou bien à l’extérieur et on les appelle par URL  : 

<pre>

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
</pre>

Chaque component est définie par son propre sélecteur, si on souhaite afficher le component dans un autre component il suffit juste des placer le sélecteur dans le component concerné : 
<pre>

&lt;nom_du_selecteur&gt;&lt;/nom_du_selecteur&gt;
</pre>


**AppComponent**

Le père (root) des components , et celui qu'on vois au démarrage  de l'application


Lors du développement d'une application Angular, vous allez probablement rencontrer un scénario dans lequel vous devez utiliser le même code sur plusieurs composants. Vous pouvez même avoir besoin de partager des données entre des composants, ou vous devrez peut-être récupérer des données d'une sorte de base de données.

Ce sont ces moments où la création d'un service Angulaire a du sens. Un service angulaire est simplement une fonction qui vous permet d'accéder à ses propriétés et méthodes définies. Cela aide aussi à garder votre code organisé.