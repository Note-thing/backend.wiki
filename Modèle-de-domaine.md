# Modèle de domaine
Notre application étant faite en RoR, nous utilisons l'ORM [Active Record](https://guides.rubyonrails.org/active_record_basics.html), modélisant en objets les tables présentent sur notre SGBDR, qui est MySQL.
![model](https://github.com/Note-thing/backend/blob/main/docs/uml.png)

## Brève description des modèles
On constate qu'il existe de nombreux liens de compositions entre les entités. En effet, les tags ne peuvent exister sans notes, qui ne peuvent exister sans dossiers, qui ne peuvent exister sans utilisateur.
La suppression d'un utilisateur engendrera la suppression en cascade de ses dossiers, notes, tags ou encore notes partagées. Ceci nous évite d'avoir des éléments errants.
### User
Modélise un utilisateur. Le champ email est unique. La gestion d'authentification se fait au travers de la gem [devise](https://github.com/heartcombo/devise).
### Folder
Un utilisateur possède 0 ou plusieurs dossiers, dans lequels y sont présents ses notes.
### Note
Les notes sont les éléments essentiels de l'application. Une note possède un titre, et un body et ne peut exister sans dossier.
La notion de partage complexifie le modèle : reference_note est une `référence` sur le même modèle, signifiant que la note a été créé à partir de la note `reference_id`. Ansi, si `reference_id != nil`, alors il s'agit d'une note partagée. La suppression de la note parente casse le lien, rendant la note indépendante (et donc met `reference_id` à `nil`).
On distingue 3 types de partages : 
- **mirror**: le contenu mis à jour du parent va se répercuter sur la note enfant, et symétriquement, une màj de l'enfant va également se faire sur le parent. Les deux notes sont donc constamment synchronisés. Pour éviter les problèmes d'éditions concurrents, un système de lock est mis en place. Quand un utilisateur écrit une note, il *acquiert le lock*. De ce fait, les utilisateurs ayant une note ayant un lien avec cette dernière (parent ou enfant**s**) ne pourront pas éditer leur note. L'utilisateur peut *relacher le lock*, ouvrant l'édition aux autres utilisateur. Une note non-utilisée pendant plus d'une minute *relache le lock **automatiquement***, évitant des vérouillages sans fins.
- **read_only**: le contenu est mis à jour de la note parente à la note enfante, qui ne peut éditer la note. L'édition de la note enfant est impossible.
- **copy content**: le contenu de la note est copié au moment de la génération du lien. La note nouvellement créée est indépendante, et donc sans parent. Son contenu n'est pas synchronisé avec le parent. Dans le cas d'une note copiée via `copy content`, `reference_id` de la note nouvellement créee vaut donc `nil`.
  
Prenons l'exemple suivant :   
![dagram note](https://github.com/Note-thing/backend/blob/main/docs/diagram.note.drawio.png)
*note 1* est la note parente, depuis laquelle 3 enfants sont crées.
- `note 2` est une note copiée en mirroir. Le contenu écrit par l'utilisateur dans la `note 1` sera écrit dans la note 2. Une personne accédant en même temps à la note 2 pourra lire le contenu mais pas l'éditer. Quand l'utilisateur termine avec la note 1 (en la fermant ou en restant inactif 1 minute ou en la dévérouillant explicitement), alors l'utilisateur possédant la note 2 pourra l'éditer, avec le contenu mis à jour. L'attribut `lock` nous informe si la note est vérouillée par un autre utilisateur ou non. L'attribut `has_mirror` nous indique qu'une note possède une autre note (enfante ou parente) en copie, de type mirroir et qu'elle peut donc être vérouillée par un autre utilisateur. 
- `note 3`. Cette note est en lecture seule, et sera impossible à éditer par l'utilisateur la possédant. lock reste toujours à false.
- `note 4`. Est une copie indépendante de la note 1. Le contenu de l'utilisateur sur la note 1 n'aura aucun impact sur la note 4.

### SharedNote
Ce modèle représente le partage d'une note. Dans le cas d'une note en partage `copy_content`, l'instant où le partage a été effectué défini l'état (et donc le contenu) de la note qui a être créée pour un utilisateur accédant au partage, d'où les attributs `title` et `body`. 
Les constantes statiqus `READ_ONLY`, `MIRROR` et `COPY_CONTENT` définissent tout simplement les types de partages disponibles.
Le uuid est un chaine de caractère utilisé dans le lien du partage pour retrouver la note partagée. 
Il est important de comprendre que le modèle **SharedNote représente uniquement un partage, une fois que la note sera reçue par un autre utilisateur, ShareNote crééra une nouvelle Note et SharedNote est détruit**.  
Prenons l'exemple suivante :  
![sharing](https://github.com/Note-thing/backend/blob/main/docs/sharing.drawio.png)
- `user 1` effectue un partage, qui va créé un nouveau SharedNote à partir de `note 1`, avec son contenu au moment du partage.
- quand `user 2` récupère le partage envoyé par `user 1`, la note `note 2` est créé, avec le contenu de ShareNode. S'il s'agit d'un partage de type `mirror` ou `read only`, alors le contenu de `note 2` sera synchronisé avec `note 1`.

### Tag
Les tags sont des données ajoutées aux notes, afin de les catégoriser. Une note possède 0 ou plusieurs Tags. la suppression d'une note supprime ses tags.
