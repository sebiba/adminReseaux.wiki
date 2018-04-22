<h2>Fichier de configuration et installation</h2>
<ul>
<li><a href="https://github.com/sebiba/adminReseaux/tree/master/siteWeb">Configuration Web</a></li>
<li>Étapes d’installation</li>
</ul>
→ Télécharger le docker-compose au lien ci-dessus<br><br>
→ Lancer le container : <pre><code>sudo docker-compose up -d</code></pre>
→ Entrer dans le container : <pre><code> sudo docker exec -it <i>numero container</i> sh </code></pre>
→  Copier-coller deux fois le fichier de config et faites les modifications pour que les avoir ceux identiques que dans le lien<pre><code>cp default.conf statique.conf</code></pre><pre><code>cp default.conf intranet.conf</code></pre>
→ Relancer le container depuis le VPS <pre><code>sudo docker stop <i>numero container</i></code></pre><pre><code>sudo docker start <i>numero container</i></code></pre>