<h2>Installation et configuration</h2>
Pour lancer la VoIp, télécharger les fichiers ci dessous
<pre><a href="https://github.com/sebiba/adminReseaux/tree/master/voip" target="_blank">Configuration voip</a></pre>
Il faut absolument changer l'adresse IP dans le fichier sip.conf avec votre adresse IP du serveur.

Ensuite si besoin vous pouvez faire des modifications dans les fichiers :
<ul>
<li>users.conf : changer les utilisateurs de la VoIp</li>
<li>Voicemail.conf : changer la boite vocale des utilisateurs</li>
<li>extension.conf : changer le dial-plan</li>
<li>iax.conf : permet de faire un lien direct vers un autre serveur Asterisk
</ul>
<br>
Pour ajouter des options ou fonctionnalités, n'hésitez pas à aller voir sur ce site-là : 

<pre><a href="https://www.networklab.fr/configuration-basique-dasterisk/" target="_blank">Configurations supplémentaires</a></pre>
Ensuite lancer la commande
<pre>docker-compose up -d</pre>

Pour utiliser VoIp vous pouvez utiliser X-Lite 
<pre><a href="https://www.counterpath.com/x-lite-download/" target="_blank">Téléchargement X-Lite</a></pre>

Pour configurer X-Lite voici deux images explicatives<br>
<img src="https://github.com/sebiba/adminReseaux/blob/master/voip/xlite.PNG" alt="X-Lite">
<img src="https://github.com/sebiba/adminReseaux/blob/master/voip/Conf.PNG" alt="conf">

<h2>Validation</h2>
<p>Pour la VoIP, la grande partie s’est fait avec des tests d’appel d’une personne vers une autre. Nous sommes aller dans la console Asterisk (asterisk –rvvvv) pour voir les appels passés. Grâce à certaines commandes nous avons vérifié quelques configurations (iax2 show peers, sip show peers). C’est également la que nous voyons quand quelqu’un essaye d’utiliser mon serveur Asterisk. </p>

<h2>Troubleshooting</h2>
<ol>
<li>Commande asterisk -rvvvv => Permet de voir l'activité sur le serveur Asterisk</li> 
<li>Commande sip show peers => Permet de voir si les utilisateurs sont bien présents et connectés</li>
<li>Commande iax2 show peers => Permet de voir la connexion iax vers un autre serveur Asterisk</li>
<li>Voir le fichier de log</li>
<li>Voir si le port 5060 est ouvert</li>
</ol>
