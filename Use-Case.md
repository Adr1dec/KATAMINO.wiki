# Use Case

<img src="image/Use Case SAE 2.01.png" alt="Image 1" width=90% height=14%>
<br>
<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Choisir la difficulté</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Choisir la difficulté du jeu pour pouvoir lancer une partie</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- L'utilisateur doit avoir cliquer sur "Jouer" pour pouvoir choisir la difficulté</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur doit choisir entre les difficultés petit chelem et grand chelem <br>
        - L'utilisateur choisi donc petit chelem et une partie se lance dans ce mode (condition fin 2). <br>
        - L'utilisateur choisi grand chelem et une partie se lance (condition fin 1).
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>- 1) La partie se lance car l'utilisateur a choisi la difficulté grand chelem <br>
         - 2) La partie se lance car l'utilisateur a choisi la difficulté petit chelem</td>
  </tr>
</table>

<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Jouer la partie</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Jouer une partie complète de Katamino</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- L'utilisateur doit avoir choisi la difficulté de la partie qu'il veut jouer</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur joue la partie et arrive jusqu’à la fin du jeu (conditions fin 1)<br>
        - L'utilisateur joue la partie mais décide de la quitter a un moment (condition fin 2)
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>-  1) L'utilisateur a fini sa partie cela lui propose alors de rejouer <br>
         - 2) L'utilisateur a décidé de quitter la partie </td>
  </tr>
</table>

<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Quitter la partie</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Quitter la partie en cour si l'utilisateur le souhaite</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- L'utilisateur doit être en tain de jouer une partie pour pouvoir la quitter</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur est en pleine partie de Katamino lorsque qu'il souhaite quitter la partie, il clique alors sur la fonctionnalité quitter la partie et se retrouve sur la page d'accueil <br>
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>- L'utilisateur a cliqué sur quitter la partie, cela le renvoie alors sur la page d'accueil<br>
  </tr>
</table>

<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Rejouer la partie</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Pouvoir rejouer une partie si l'utilisateur le souhaite</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- L'utilisateur doit avoir terminer sa partie pour pouvoir la rejouer</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur choisi de rejouer, il y a alors une partie de la même difficulté qui se lance (conditions fin 1) <br>
        - L'utilisateur choisi de ne pas rejouer, il est alors redirigé sur la page d'accueil (condition fin 2)
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>- 1)Une partie se relance car l'utilisateur a choisi de rejouer <br>
        -2)L'utilisateur se retrouve sur la page d'accueil car il n'a pas choisi de rejouer
 </td>
  </tr>
</table>

<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Régler le volume</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Pouvoir régler le volume des musiques de l'application</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- L'utilisateur doit avoir cliquer sur la focntionnalité des paramètres, disponible sur toute les pages, pour pouvoir accéder aux rélages du son</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur qui se situe dans les paramètres clique sur activé on désactivé le son
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>- L'utilisateur a fait ses réglages son, il quitte donc cette fonctionnalité
        </td>
  </tr>
</table>

<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Lire les règles du jeu</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Pouvoir lire les règles du jeu</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- La fonctionnalité des règles du jeu se trouve sur toute les pages, il suffit de cliquer sur le bouton</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur souhaite regardé les règles du jeu, il clique donc sur cette fonctionnalité et accéde donc a une page ou son  <br>
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>- L'utilisateur a vu ce qu'il voulait voir, il quitte donc ces règles et revient sur la page ou il était <br>
	</td>
  </tr>
</table>

<br>
<table border="1">
  <tr>
    <th>Use Case</th>
    <th>Régler le thème</th>
  </tr>
  <tr>
    <td>Objectifs</td>
    <td>Pouvoir régler le thème de l'application en clair ou en sombre</td>
  </tr>
  <tr>
    <td>Acteurs principaux</td>
    <td>L'utilisateur</td>
  </tr>
  <tr>
    <td>Conditions initiales</td>
    <td>- L'utilisateur doit se situé dans les paramètres pour pouvoir changer le thème</td>
  </tr>
    <tr>
    <td>Scénarios d'utilisation</td>
    <td>- L'utilisateur qui se situe dans les paramètres choisi de changer le thème en clair <br>
        - L'utilisateur qui se situe dans les paramètres choisi de changer le thème en sombre
     </td>
  </tr>
    <tr>
    <td> Conditions de fin
        </td>
    <td>- L'utilisateur a changer le thème comme il le voulait, il quitte donc cette fonctionnalité<br>
  </tr>
</table>