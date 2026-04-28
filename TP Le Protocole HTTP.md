Chapitre 6 : Le Protocole HTTP - Travaux Pratiques


TP 1 : Exploration avec les DevTools


    • Quel est le code de statut ?
	--> Le code de status est 200 ok 
    • Quels headers de requête sont envoyés ?
	- accept-encoding 
	- accept-language  
	- priority 
	- sec-ch-ua 
	- sec-ch-ua-mobile 
	- sec-ch-ua-platform 
    • Quel est le Content-Type de la réponse ?
	--> application/json


     1.3 Tester différentes méthodes

        Dans la console des DevTools, j’ai exécuté :
        // GET
        fetch('https://httpbin.org/get')
          .then(r => r.json())
          .then(console.log);

        // POST
        fetch('https://httpbin.org/post', {
           method: 'POST',
           headers: {'Content-Type': 'application/json'},
           body: JSON.stringify({name: 'John', age: 30})
        })
       .then(r => r.json())
       .then(console.log);

    Résultat :
    GET → reçoit les paramètres envoyés
    POST → la réponse contient l’objet {name: "John", age: 30} dans json

   
    1.4 Observer les codes de statut

    https://httpbin.org/status/200  :	200 OK
    https://httpbin.org/status/404  :	404 Not Found
    https://httpbin.org/status/500  :	500 Internal Server Error
    https://httpbin.org/redirect/3  :	302 Found 

    
    Exercice – Tableau à remplir

     URL	             | Méthode	| Code	| Content-Type
     ---------------------------------------------------------------                 
     httpbin.org/get	     | GET	| 200	| application/json
     httpbin.org/post	     | POST	| 200	| application/json
     httpbin.org/status/201  | GET	| 201	| 


TP 2 : Maîtrise de cURL
 
    Exercices

    2.1 Requête GET simple
    curl https://httpbin.org/get
    curl -i https://httpbin.org/get
    curl -v https://httpbin.org/get
    • L’option -i affiche les headers de la réponse avec le contenu. 
    • L’option -v (verbose) affiche des informations détaillées de debug : les headers de la requête, de la réponse, et les détails de connexion.

    2.2 Requête POST avec données
    # Form data
    curl -X POST -d "name=John&email=john@example.com" \
      https://httpbin.org/post
    # JSON
    curl -X POST \
      -H "Content-Type: application/json" \
      -d '{"name": "John", "email": "john@example.com"}' \
      https://httpbin.org/post
 
    
    2.3 Headers personnalisés 
    curl -H "Authorization: Bearer mon-token-secret" \
      -H "Accept: application/json" \
      https://httpbin.org/headers

    2.4 Suivre les redirections
    curl https://httpbin.org/redirect/3
    curl -L https://httpbin.org/redirect/3

    2.5 Télécharger un fichier
    curl -o image.png https://httpbin.org/image/png
    curl -O https://example.com/fichier.pdf


    Exercice avancé : Réponse

    curl -i -X POST \
     -H "Content-Type: application/json" \
     -H "X-Custom-Header: MonHeader" \
     -d '{"action": "test", "value": 42}' \
     https://httpbin.org/post



TP 3 : API REST avec JavaScript

    #Exercice pratique

	async function fetchWithRetry(url, options, maxRetries) {
  	   let lastError;
  	   for (let i = 0; i <= maxRetries; i++) {
    	      try {
       		 const response = await fetch(url, options);
  	         if (response.ok) {
        	    return response;
      		 }
                 if (response.status >= 500 && response.status < 600 && i < maxRetries) {
                    console.log(`Tentative ${i + 1}/${maxRetries} échouée (${response.status}). Nouvel essai dans 1s...`);
                    await new Promise(resolve => setTimeout(resolve, 1000));
                    continue;
                 }
                 throw new Error(`HTTP ${response.status}`);
             } catch (error) {
                 lastError = error;
                 if (i < maxRetries) {
                    console.log(`Erreur tentative ${i + 1}/${maxRetries}. Nouvel essai dans 1s...`);
                    await new Promise(resolve => setTimeout(resolve, 1000));
                 } else {
                    throw lastError;
                 }  
             }
        }

        throw lastError;
     }

     // Exemple d'utilisation
     fetchWithRetry('https://jsonplaceholder.typicode.com/users', {}, 3)
        .then(response => response.json())
        .then(data => console.log('Succès :', data))
        .catch(error => console.error('Échec final :', error));


TP 4 : Analyse des Headers de Sécurité

     4.1 Vérifier les headers d'un site
     # Voir tous les headers
     curl -I https://google.com

     # Headers importants à chercher
     curl -s -D - https://github.com -o /dev/null | grep -i "strict\|x-frame\|x-content\|content-security"

     Exercice :
     Analysez 3 sites de votre choix et remplissez le tableau 


     Site	    | HSTS	       | X-Frame      |	CSP  |	Note
     --------------------------------------------------------------------
     github.com	    | max-age=31536000 | DENY	      | Non  |	A
     google.com	    | max-age=31536000 | SAMEORIGIN   | Non  |  C
     linkedin.com   | max-age=31536000 | SAMEORIGIN   | Non  |	A
    

TP 5 : Cache HTTP

     5.1 Observer le cache
     # Première requête
     curl -i https://httpbin.org/cache/60
     # Vérifier les headers
     # Cache-Control, ETag, Expires
 
     5.2 Requête conditionnelle
     # Obtenir l'ETag
     curl -i https://httpbin.org/etag/test123
     # Requête avec If-None-Match
     curl -i -H "If-None-Match: test123" https://httpbin.org/etag/test123
     # Devrait retourner 304 Not Modified
     
     La première requête retourne 200 OK avec ETag et la deuxième retourne 304 Not Modified


     Exercice :
       index.html
	<!DOCTYPE html>
	<html lang="fr">
	<head>
  	  <meta charset="UTF-8">
  	  <title>Cache HTTP</title>
  	  <link rel="stylesheet" href="style.css">
	</head>
	<body>
  	  <img src="image.png" alt="Test">
  	  <script src="app.js"></script>
	</body>
	</html>

       Headers de cache :
       # HTML - cache court (5 minutes)
       <FilesMatch "\.html$">
       Header set Cache-Control "max-age=300, must-revalidate"
       </FilesMatch>
       # CSS/JS - cache moyen (1 jour)
       <FilesMatch "\.(css|js)$">
       Header set Cache-Control "max-age=86400, public"
       </FilesMatch>
       # Images - cache long (1 mois)
       <FilesMatch "\.(png|jpg|jpeg|gif|svg)$">
       Header set Cache-Control "max-age=2592000, public"
       </FilesMatch>


Exercices Récapitulatifs
     Exercice 1 : Client HTTP minimaliste

     Créez un script JavaScript qui :
     1. Affiche un formulaire avec URL, méthode, body
     2. Envoie la requête
     3. Affiche le statut, headers et corps de la réponse
     
     Solution : 
     <!DOCTYPE html>
     <html>
     <head>
     <title>Client HTTP Minimaliste</title>
     </head>
     <body>
     <div class="container">
        <form id="httpForm">
          <input type="text" id="url" value="https://jsonplaceholder.typicode.com/posts/1" size="50">
          <select id="method">
                <option value="GET">GET</option>
                <option value="POST">POST</option>
                <option value="PUT">PUT</option>
                <option value="DELETE">DELETE</option>
           </select>
           <textarea id="body" rows="4" cols="50" placeholder='{"title": "test", "body": "contenu"}'></textarea>
           <button type="submit">Envoyer la requête</button>
        </form>
        <div class="section">
            <h2>Réponse HTTP</h2>
            <h3>Statut :</h3>
            <pre id="status">-</pre>
            <h3>Headers :</h3>
            <pre id="headers">-</pre>
            <h3>Corps :</h3>
            <pre id="bodyResponse">-</pre>
        </div>
     </div>
    <script>
        const form = document.getElementById('httpForm');
        form.addEventListener('submit', async (e) => {
            e.preventDefault();
            const url = document.getElementById('url').value;
            const method = document.getElementById('method').value;
            const body = document.getElementById('body').value;
            if (!url) {
                alert('Veuillez entrer une URL');
                return;
            }
            const options = {
                method: method,
                headers: {
                    'Content-Type': 'application/json'
                }
            };
            if (body && (method === 'POST' || method === 'PUT')) {
                try {
                    JSON.parse(body);
                    options.body = body;
                } catch (e) {
                    alert('Body JSON invalide');
                    return;
                }
            }
            try {
                const response = await fetch(url, options);
                const statusColor = response.ok ? 'green' : 'red';
                document.getElementById('status').innerHTML = 
                    `<span style="color: ${statusColor}">${response.status} ${response.statusText}</span>`;
                    const headersObj = {};
                for (const [key, value] of response.headers.entries()) {
                    headersObj[key] = value;
                }
                document.getElementById('headers').textContent = 
                    JSON.stringify(headersObj, null, 2);
                
                const responseBody = await response.text();
                document.getElementById('bodyResponse').textContent = responseBody;
                    
            } catch (error) {
                document.getElementById('status').innerHTML = 
                    `<span style="color: red"> Erreur : ${error.message}</span>`;
                document.getElementById('headers').textContent = '-';
                document.getElementById('bodyResponse').textContent = '-';
            }
        });
      </script>
    </body>
    </html>

    Exercice 2 : Questions théoriques
    
    1. Quelle est la différence entre no-cache et no-store ?
    no-cache peut stocker la réponse, mais doit la valider avec le serveur avant chaque utilisation (requête conditionnelle) et le no-store ne jamais                                             stocker la réponse, ni en cache, ni sur disque. Utilisé pour les données sensibles
    
    2. Pourquoi POST n'est-il pas idempotent ?
    POST n'est pas idempotent car chaque appel peut créer une nouvelle ressource ou déclencher une nouvelle action côté serveur. Envoyer deux fois le  même POST peut donc créer deux ressources distinctes.

    3. Que se passe-t-il si le serveur renvoie un code 301 ?
    301 signifie que la ressource a été déplacée de façon permanente vers une nouvelle URL 

    4. À quoi sert le header Origin ?
    Le header Origin est envoyé par le navigateur dans les requêtes cross-origin pour indiquer l'origine depuis laquelle la requête est émise.

    5. Pourquoi utiliser HttpOnly sur les cookies de session ?
    L'attribut HttpOnly sur un cookie empêche JavaScript (côté client) d'y accéder via `document.cookie


    