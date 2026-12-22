# HTTP - Directory indexing
## « La source te donnera l’indice... »  

Je démarre le challenge et il n’y a rien.  
Le directory indexing désigne une fonctionnalité d’un serveur à nous lister le nom des fichiers et de dossiers.  
J’inspecte la page et je vois :  
" include("admin/pass.html") "

![](img0.png)

Alors j’ajoute à l’url actuelle /admin/pass.html  
Mais bien évidemment c’était beaucoup trop simple !

![](img1.png)

Alors j’ai laissé que /admin.  
Cela semblait logique puisque si une page existe comme pass.html alors il existe surement une autre page qui a la même source (c’est-à-dire admin).  
Un autre indice est le nom du challenge : directory indexing  
Il ne suffit plus qu’à trouver quel est le nom du dossier qui nous permettra de naviguer dans les fichiers et trouver le flag.  
/admin/ donne ça :

![](img2.png)

Je clique sur backup :

![](img3.png)

Le fichier admin.txt semble être la solution !  
On l’ouvre et on trouve le flag :

![flag](img4.png)

<details>
  <summary>Cliquez pour révéler le Flag</summary>
  `LINUX`
