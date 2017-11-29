Après l'authentification on stocke une variable **token** dans **localeStorage** , c'est cette variable qui va nous permettre de récupérer les informations spécifique à cet utilisateur , pour ce faire on dois ajouter la variable **token** à notre requette  comme suit : 

<pre>
 private jwt4() {
    // create authorization header with jwt token
    let currentUser = JSON.parse(localStorage.getItem('currentUser'));
    if (currentUser && currentUser.token) {
      let headers = new Headers({ 'Auth-Token':currentUser.token});
      headers.set('Content-Type','application/json;charset=UTF-8');
      return new RequestOptions({ headers: headers });
    }
  }
</pre>

cette  fonction permet d’ajouter la variable token à notre entente de requette sous le nom Auth-Token.

il suffit juste d'envoyer une requette **GET** à l'API en intégrant cette fonction dans notre code : 


<pre>
getAll(url : string) {
    return this.http.get(url+'/api/items', this.jwt4()).map((response: Response) => response.json());
  }
</pre> 


