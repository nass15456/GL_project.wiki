Lors du développement d'une application Angular, vous allez probablement rencontrer un scénario dans lequel vous devez utiliser le même code sur plusieurs composants. Vous pouvez même avoir besoin de partager des données entre des composants, ou vous devrez peut-être récupérer des données d'une sorte de base de données.

Ce sont ces moments où la création d'un service Angulaire a du sens. Un service angulaire est simplement une fonction qui vous permet d'accéder à ses propriétés et méthodes définies. Cela aide aussi à garder votre code organisé.


**Exemple : Service Alert**

Dans notre application on a utilisé le service alert qui permet d'indiquer à l'utilisateur la validité des fonctionnalité comme l'authentification , l'ajout d'item ...etc. 

On va créer donc notre service avec deux fonction : message sucées et message d'erreur : 

<pre>
import { Injectable } from '@angular/core';
import { Router, NavigationStart } from '@angular/router';
import { Observable } from 'rxjs';
import { Subject } from 'rxjs/Subject';
import { Alert, AlertType } from './alert';
@Injectable()
export class AlertService {
  private subject = new Subject<any>();
  private keepAfterNavigationChange = false;
  constructor(private router: Router) {

    // clear alert message on route change
    router.events.subscribe(event => {
      if (event instanceof NavigationStart) {
        if (this.keepAfterNavigationChange) {
          // only keep for a single location change
          this.keepAfterNavigationChange = false;
        } else {
          // clear alert
          this.subject.next();

        }
      }
    });
  }

  success(message: string, keepAfterNavigationChange = false) {
    this.keepAfterNavigationChange = keepAfterNavigationChange;
    this.subject.next({ type: 'success', text: message });
  }





  error(message: string, keepAfterNavigationChange = false) {
    this.keepAfterNavigationChange = keepAfterNavigationChange;
    this.subject.next({ type: 'error', text: message });
  }

  getMessage(): Observable<any> {
    return this.subject.asObservable();
  }

}

</pre> 


'une fois le service est appelé un message est envoyé a notre Component Alert , et l'Alert sera affichée selon le message reçu : 
<pre>

&lt; div class="fix" *ngIf="message" [ngClass]="{ 'alert': message, 'alert-success': message.type === 'success', 'alert-danger': message.type === 'error' }"&gt;{{message.text}}&lt;/div&gt;


</pre >


Pour injecter le service on doit l'ajouter dans la liste des provider dans AppModules



<pre>

  providers: [AlertService],

</pre>

pour injecter le service dans un Component on doit d'abord l'importer dans le Componenet  : 

<pre>

import { AlertService } from './alert.service';
</pre>


Puis on l’instancie dans le constructeur : 


<pre>
 constructor(   private alertService:AlertService, );
</pre>