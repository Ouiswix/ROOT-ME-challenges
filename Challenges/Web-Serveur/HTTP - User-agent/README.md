# HTTP - User-agent

Le challenge n’est pas très dur mais nécessite une bonne compréhension pour comprendre ce qu’il faut faire.  
Le user-agent est comme une étiquette qui permet au navigateur de connaitre votre système d’exploitation (pour savoir si vous êtes sur ordinateur ou téléphone par exemple) ou la langue de votre appareil.  
L’indication « L’admin manque réellement d’imagination... » nous donne l’étiquette qu’il faut porter pour réussir ce challenge : celle de l’administrateur.  
Cette hypothèse est confirmée au lancement du challenge sur le site :


![page challenge](img1.png)

Maintenant la question que l’on se pose c’est comment changer notre user agent.  
Il y a pleins de méthode pour cela des simples des plus compliqués.  
J’ai opté pour une extension chrome : Modify Header Value (HTTP Headers)  
Je l’ai choisi car elle est simple d’utilisation mais surtout car c’est la première que j’ai testée et elle a marché.  
On rentre donc l’url du site du challenge, la valeur du header qu’on veut changer : user agent, et la valeur que le user agent va prendre : admin


![extension chrome](img2.png)

On actualise le site et on obtient le flag :

![flag](img3.png)

<details>
  <summary>Cliquez pour révéler le Flag</summary>
  `rr$Li9%L34qd1AAe27`
