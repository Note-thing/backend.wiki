# JWT
Chaque requête d'un utilisateur (à l'exception de quelques routes, tel que le signup/signin/reset de mot de passe) doit être accompagné d'un [token JWT](https://jwt.io/).
Le JWT est signé avec le secret présent dans le fichier [.env](https://github.com/Note-thing/backend/blob/main/.env.example).
Les routes suivantes permettent de générer un nouveau token :
- `signin`, qui permet de se connecter
- `signup`, qui permet de se créer un compte

Les quelques points suivants sont à prendre en considération : 
- Toute requête contenant un token incorrect, expiré ou manquant générera une erreur http de type 4.X.X.
- Nous garantissons l'identité de l'utilisateur en stockage le champ `user_id` dans le token. Ceci nous permet de retrouver le contenu apparetenant à l'utilisateur effectuant la requête.
- Un token a une durée de vie de 24. Après ça, un nouveau `sign in` est nécessaire.
- le secret du token est haché grâce via `SHA-256`
- le token doit être présent dans les `headers` d'une requête, nommé `token:<token>`

Nous utilisons la `gem` ruby [jwt](https://github.com/jwt/ruby-jwt) pour créer et valider nos tokens.
