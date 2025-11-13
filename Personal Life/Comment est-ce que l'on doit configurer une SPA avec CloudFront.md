# Le problème de voir la page d'accueil (/) mais pas les autres pages d'une SPA
CloudFront est un CDN (Content Delivery Network) qui récupère les fichiers depuis un “origin” pour les distribuer plus rapidement.
Lorsque l'on accède à une URL, CloudFront effectue une requête vers l’origin (S3 potentiellement) pour récupérer le fichier correspondant. Si S3 refuse l’accès ou si le fichier n’existe pas, CloudFront affiche une erreur.

Il peut arriver que la page d'accueil fonctionne (/) tandis que les autre pages de l'application (/new-board) ne fonctionnent pas.
- Quand on va sur https://staging.gebio.app/, CloudFront va chercher un fichier **index.html** sur le bucket S3. Il le trouve et tout se passe bien.
## Pourquoi la page (/new-board) ne fonctionne pas ?
Lorsque l'on navigue vers https://staging.gebio.app/new-board, voici ce qu’il se passe :
1. CloudFront cherche un fichier **/new-board** dans le bucket S3.
2. Mais dans un **SPA (Single Page Application) en Angular**, ce fichier **n’existe pas** physiquement dans S3.
3. Comme le fichier /new-board est introuvable, CloudFront tente de lister le contenu du bucket ou de renvoyer une erreur.
4. Or, par défaut, un bucket S3 **bloque** l’accès aux fichiers non spécifiés dans sa policy, et il **bloque aussi la liste des fichiers**.
5. Résultat : CloudFront reçoit une réponse **403 - Access Denied** au lieu d’un fichier.

**Solution**: Il faut configurer **CloudFront Error Pages** pour rediriger les erreurs 403 vers index.html.

# Comment 
Comment faire 
