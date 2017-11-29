**Installer git**

<pre>

sudo apt-get install git  
mkdir git  
git config --global user.name “alice”  
git config --global user.email alice@mail.com  
git config --global core.editor gedit  
git config --global merge.tool kdiff3  
git config --global credential.helper cache  
git config --global push.default simple  
git config --list  
</pre>

Télécharger le projet sur github, ou utiliser $ git clone :


<pre>
$ git clone https://github.com/nass15456/GL_project.git
</pre>


**lanncer la GUI**

Avant de pouvoir commencer, vous devez vous assurer que vous avez installé quelques dépendances.

Node.js avec NPM (Node Package Manager)
Angular-CLI (Interface de ligne de commande)


Pour installer Node.js : 

Visitez la page de [téléchargement Node.js](https://nodejs.org/en/download/) et choisissez l'installateur Windows ou Mac en fonction de votre système d'exploitation.
Acceptez le contrat, choisissez un dossier d'installation et appuyez sur Suivant  sur la page Installation personnalisée. Par défaut, il faut installer le gestionnaire de paquets npm  dont nous aurons besoin.
Après son installation, fermez votre console / ligne de commande et rechargez-le. Vous pouvez maintenant exécuter la  commande node -v  et vous obtiendrez le numéro de version actuel.

Ensuite, nous devons installer l'Angular-CLI . Cet outil vous permet de créer des projets Angular ainsi que de vous aider avec diverses tâches de développement.

Sur la console, tapez:

<pre>
> npm install -g @angular/cli



</pre>


une fois npm est installé et on lance l'application 
 <pre>
> cd /GL_project
> ng serve 



</pre>

**Lancer l' API**

Pour lancer l'API sous Windows il faut utiliser un IDE qui supporte Grade tel-que : Eclipse,IntillijIdea,il suffit juste de faire build puis run   


Si vous rencontrer des problèmes de sécurité avec le navigateur Chrome lancer la fenêtre éxecuter de Windows et tapez : 
<pre>
chrome.exe --user-data-dir="C:/Chrome dev session" --disable-web-security
</pre> 

**Pour lancer l'API sous linux veuillez consulter le lien suivant :** [API](https://github.com/pja35/SXP/wiki/Installation).

