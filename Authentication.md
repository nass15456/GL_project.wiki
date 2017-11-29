Pour s'authentifier l'utilisateur doit spécifier l'url de l'Api et le nom d'utilisateur et le mot de passe , ces donnée vont être transféré à l'API sous format  : 

<pre>
login=value1&password=value2
</pre>

Il faut donc envoyer les données sous cette format au service Authentification 


<pre>

 loginDb(){

    this.authenticationService.loginDb(this.model.url,`login=${this.model.login}&password=${this.model.password}`,this.loading).subscribe(
        data => {
     
          this.appcomp.connected = true;
          this.appcomp.lgout = true;
          this.appcomp.logged = false;
        },
        error => {
        

          this.alertService.error('wrong password or username', true);
        });
  }
</pre>

La fonction **loginDb** récupère les valeurs des input grâce à **NgModel** et les envoie à l'API via le service Authentification 


A la réception des données le service envoie ces dernières à l'API et stock les données reçu dans localeStorage pour garder la session d'utilisateur ouverte: 

<pre>

  loginDb(url :string, loginss : string, loading :boolean) {
 
    return this.http.post(url+'/api/users/login',  loginss)
      .map((response: Response) => {
        // login successful if there's a jwt token in the response
        let user = response.json();
        if (user && user.token) {
          // store user details and jwt token in local storage to keep user logged in between page refreshes

          localStorage.setItem('currentUser', JSON.stringify(user) );
          localStorage.setItem('currentUrl', url);
            console.log("userid =", user.userid);

          this.alertService.success('user connected ', true);
          loading = true;

          this.router.navigate(['item']);
        }else {
      
          this.alertService.error('wrong password or username', true);
        }
      });
  }

</pre>


Si la connexion a réussie , les données reçu vont être de la format suivante : 


<pre>
{token: "erhpbi7f8a392do1rvtvbjv4i", userid: "158BE6F0-6BA1-4EE1-A754-5701EC6E8BEC"}
</pre>


