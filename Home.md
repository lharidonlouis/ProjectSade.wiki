# Projet Sade
## Système d'esquive d'obstacle pour fauteuil roulant électrique
![](http://tylt-codeworld.olympe.in/VFINALEVERT.jpg)

### Préambule
Ce projet est distribué sous licence 
![](https://i.creativecommons.org/l/by-nc-nd/4.0/88x31.png)

Licence Creative Commons 
Projet Sade de KISIELA Tom RADOLANIRINA Yaël L'HARIDON Louis -TYLT {code the wold} est mis à disposition selon les termes de la licence Creative Commons Attribution - Pas d'Utilisation Commerciale - Pas de Modification 4.0 International


### Introduction au projet

Dans le cadre de notre spécialité ISN, nous nous sommes réunis en un groupe de trois amis. Après quelques séances nous avons trouvé le thème de notre projet à partir d’une plaisanterie. Nous avons décidé d’améliorer le fauteuil roulant électrique de Yaël en l’automatisant. Nous avons donc débuté ce projet vers octobre. Nous avons réalisé 16 versions alpha et 3 betas, ainsi que 11 versions de tests divers. Constatant notre avancement rapide, notre professeur Mme Delattre nous proposa de participé à la finale académique des Olympiades des sciences de l’ingénieur. C’est avec une certaine appréhension mais néanmoins la volonté de réussir que nous avons accepté en axant notre production sur la composante principale de ce qui devait être notre projet d’automatisation d’un fauteuil roulant, le projet Sade. Ce dernier a pour but la création et l’adaptation à différents fauteuils roulants, d’un système de détection et d’esquive d’obstacle. Le principe est simple, le système équipé de huit capteurs (deux devant, deux à l’arrière, et deux de chaque côté, va détecter tout obstacle autour de lui et va, en fonction de leur proximité, rediriger le fauteuil pour esquiver ces obstacles. Mais par manque de moyens techniques et financiers, nous n’avons pas pu réaliser l’adaptation réelle et nous nous sommes donc contentés d’un prototype, un ShieldBot Arduinio 1.0. Cependant, sa puissance et l’espace disponible ne nous a permis de l’équiper que de deux capteurs et d’un module Bluetooth permettant une conduite à distance.

### Présentation du projet

Nous avons donc appelé notre projet : Projet Sade (Système d’assistance à la Détection et à l’Esquive). L’enjeu de notre projet est avant tout de faciliter la vie des personnes en fauteuil roulant et de limiter le risque d’accident. Notre problématique est donc : Comment diminuer le risque d’accident durant un moment d’inattention ? 
Ce besoin car existe l’utilisateur étant humain et ayant des rapports sociaux, il lui est difficile de ne se concentrer que sur sa conduite. Ce besoin pourrait disparaître grâce à la réhabilitation totale de l’environnement ou un remaniement génétique qui supprimerait les handicaps physiques, ce qui n’est pas envisageable pour le moment. Ce besoin est donc réel et notre projet doit répondre aux contraintes suivantes : Nous devons réussir à créer un système efficace d’esquive des obstacles, créer un système alternatif de commande pour fauteuil et nous devons également réussir à maintenir la sécurité de l’usager de notre système au cours de son utilisation. 
Pour réaliser ce projet nous avons choisi de ne pas être trop influencés par des projets déjà existants afin d’avoir notre propre approche de la problématique. Nous avons cependant étudié les projets concernant l’esquive des obstacles sur différents véhicules et le travail effectué par les étudiants de l’université de Montpellier (projet Astar). 
Nous rappelons que n’ayant pas les moyens financiers de travailler sur un vrai fauteuil roulant au début de notre projet nous avons choisi d’illustrer notre système sur un ShieldBot. 
Le but visé est donc de créer un système d’esquive des obstacles qui permettrait, à l’aide de 8 capteurs ultrasons, de recalculer la trajectoire du fauteuil roulant en fonction de la distance de ces capteurs. Concrètement, sur le ShieldBot, nous recalculons la trajectoire en fonction de deux capteurs ultrasons.

Nous avons choisi deux modes de commandes pour le fauteuil : un manuel et un à distance avec un smartphone. Nous avons donc choisi de travailler avec une application Android afin de contrôler notre ShieldBot.

Pour la partie robotique de notre projet nous avons travaillé avec une carte arduino uno que nous avons codé en C++ à l’aide de l’IDE Arduino. Nous avons branché cette carte sur un Shieldbot 1.0. Pour l’application Android qui contrôle le robot nous avons d’abord choisi de travailler sur l’outil du MIT AppInventor ou nous ne gérions que l’algorithmique. Mais nous avons finalement créé une application en Java et XML sur l’IDE de Google Android Studio. 
### Code
Vous trouverez ici l'intégralité du code utilisé dans la présentation finale au bac d'ISN. 
* Le code l'application Android
* le code Arduino
* le code html de notre site web

Nous mettons également à votre disposition nos présentations au format PDF de:

* Olympiades des Sciences de l'Ingénieur de Polytechnique 2015
* Bac d'ISN session 2015