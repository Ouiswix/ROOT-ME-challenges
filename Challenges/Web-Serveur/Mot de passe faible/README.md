# Mot de passe faible

En commençant le challenge, on arrive sur une page web qui nous demande de saisir un nom d'utilisateur et le mot de passe associé au compte afin de se connecter.

![ecran de connexion](img1.png)

Le titre et le commentaire de ce challenge sont important.  
On sait que le mot de passe est faible donc rien de compliquer.  
Ensuite le commentaire "Si si, ca arrive" nous informe que cela doit etre quelque chose de vraiment stupide.

  

Alors j'ai testé, pas longtemps mais j'ai testé.  
D'abord nom d'utilisateur test et mot de passe test.  
(Spoiler ça n'a pas marché)  
  
Après j'ai mis admin et password.  
Ensuite admin et 1234.  
Et enfin admin et admin.  
  
ET ÇA A MARCHÉ !!!


![Mot de passe](img2.png)


<details>
  <summary>Cliquez pour révéler le Flag</summary>
  
  `admin`
</details>

  
P-S : Avec du recul je pense que la méthode de résolution attendu était de brute force le mot de passe avec des bases de données de mot de passe type comme rockyou.txt
