<h2>Fichier de configuration et installation</h2>
<ul>
  <li><a href="https://github.com/sebiba/adminReseaux/tree/master/siteWeb">Configuration Web</a></li>
  <li>Étapes d’installation
    <ul>
      <li> Télécharger le docker-compose au lien ci-dessus</li>
      <li> Créer un dossier data puis à l'intérieur db puis mysql ou si vous avez déjà ce fichier mettez le avec les autres dossier</li>
      <li>Lancer le container : <pre><code>sudo docker-compose up -d</code></pre></li>
      <li>Vos sites web tournent. Vérifier aux adresses
        <ol><br>
          <li><a href="http://www.wt9.ephec-ti.be">wt9.ephec-ti.be</a></li>
          <li><a href="http://b2b.wt9.ephec-ti.be">b2b.wt9.ephec-ti.be</a> (Permet d'ajouter des utilisateurs)</li>
          <li><a href="http://intranet.wt9.ephec-ti.be">intranet.wt9.ephec-ti.be</a> (Attention il y a une authentification)</li><br>
        </ol>
      </li>
    </ul>
  </li>
  <li>Fichiers importants
    <ul>
      <li>etc/nginx/*.conf (sert à configurer les trois sites) </li>
      <li>web/* (page html ou php pour programmer leprogrammer les sites) </li>
      <li>data/db/mysql/ (Fichiers relatifs à la base de données qu'il faudra créer vide) </li>
    </ul>
  </li>
</ul>

<h2>Validation</h2>
<p>Pour les sites nous avons vérifié que nous arrivions bien à les atteindre aux adresses respectives. Le site vitrine ne devait afficher que du texte mais pour b2b nous avons vérifié que lors d’un insert la base de données ajoutait bien l’utilisateur demandé. Pour l’intranet, nous avons testé un utilisateur étant dans la base de données et permettant d’entrer dans l’intranet alors qu’une autre personne sera refusée. Il est important que pour les sites web le port 80 soit ouvert sinon cela ne marchera pas. </p>

<h2>Troubleshooting </h2>
<ol> 
<li>Faire un ping vers l'adresse IP => vérifier si le serveur est UP </li>
<li>Faire un dig vers l'adresse du site => vérifier que le DNS est correct </li>
<li>nmap adresse IP du serveur => vérifier que le port 80 est ouvert </li>
<li>Dans le container nginx -t => vérifier la configuration</li>
</ol>