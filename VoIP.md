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
Pour ajouter des options ou focntionnalités, n'hésitez pas à aller voir sur ce site-là : 

<pre><a href="https://www.networklab.fr/configuration-basique-dasterisk/" target="_blank">Configurations supplémentaires</a></pre>
Ensuite lancer la commande
<pre>docker-compose up -d</pre>

Pour utiliser VoIp vous pouvez utiliser X-Lite 
<pre><a href="https://www.counterpath.com/x-lite-download/" target="_blank">Téléchargement X-Lite</a></pre>

Pour configurer X-Lite voici deux images explicatives<br>
<img src="https://github.com/sebiba/adminReseaux/blob/master/voip/xlite.PNG" alt="X-Lite">
<img src="https://github.com/sebiba/adminReseaux/blob/master/voip/Conf.PNG" alt="conf">