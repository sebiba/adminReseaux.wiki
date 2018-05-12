<ol>
<li>Serveur web</li>
<ul>
<li>Vérifier la configuration</li>
<pre>sudo nginx -t</pre>
Il faut que la réponse renvoie "syntax is OK et "test is succesful". Dans le cas contraire il faut vérifier dans les fichiers correspondant à l'erreur.
<li>Est-ce que Nginx tourne ?</li>
<pre>systemctl status nginx.service</pre>
Il faut que le service soit active.
<li>Vérifier si le port est ouvert</li>

