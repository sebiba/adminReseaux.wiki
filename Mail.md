<h2>configuration</h2>
<p>Les fichiers nécessaires à l'installation d'un container mail avec notre configuration sont disponibles à cette adresse</p>
<pre><a href="https://github.com/sebiba/adminReseaux/tree/master/mail">repository mail</a></pre>
<p>le fichier en racine <i>.env</i> est le plus important car c'est dans ce fichier que vous pouvez modifier la configuration du serveur et activer ou désactiver certaines fonctions.</p><br>
<p>Afin de configurer les adresses mails, les principales commandes sont:</p><br>
<u>email</u>
<ul>
    <li>ajouter un email</li>
<pre>./setup.sh email add /email\ /password\</pre>
    <li>retirer un email</li>
<pre>./setup.sh email del /email\</pre>
    <li>lister les emails du serveur</li>
<pre>./setup.sh email list</pre>
</ul>
<u>alias</u>
<ul>
    <li>ajouter un alias</li>
<pre>./setup.sh alias add /alias\ /email\</pre>
    <li>retirer un alias</li>
<pre>./setup.sh alias del /alias\ /email\</pre>
    <li>lister les alias du serveur</li>
<pre>./setup.sh alias list</pre>
</ul>
<h3>le fichier .env</h3>
<p>le fichier .env present dans le même dossier que le fichier setup.sh contient la configuration de tout les modules disponible.</p>
<h2>Composition</h2>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/postfix-accounts.cf">postfix-accounts.cf</a><span> : liste des adresses mails avec une clé de cryptage sha512 associée</span><br>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/chksum">chksum</a><span> : clé de cryptage sha512</span><br>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/opendkim/TrustedHosts">TrustedHosts</a><span> : lists des adresses de confiance</span><br>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/opendkim/SigningTable">SigningTable</a><span> : nom de domaine</span><br>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/opendkim/KeyTable">KeyTable</a><span> : lien vers la clé privée rsa dans le fichier mail.private</span><br>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/opendkim/keys/wt9.ephec-ti.be/mail.private">mail.private</a><span> : clé privée rsa pour securiser</span><br>
<a href="https://github.com/sebiba/adminReseaux/blob/master/mail/config/opendkim/keys/wt9.ephec-ti.be/mail.txt">mail.txt</a><span> : clé DKIM devant etre inscrite dans le dns</span>

<h2>portail internet</h2>
<p>Nous avons choisis d'intégrer à notre image <a href="https://roundcube.net/">roundCube</a>. Afin d'accéder au portail, l'url est la suivante <i>webmail.wt9.ephec-ti.be</i> il est possible de modifier de multiples paramètres du portail à adresse <i>webmail.wt9.ephec-ti.be/installer</i>. roundcube a besoin de apache avec extensions php et d'une base de données mysql, fournis dans l'image.</p>

<h2>Validation</h2>
<p>Afin de vérifier le bon fonctionement du service mail, nous avons envoyé et reçu plusieurs mails d'une adresse du serveur vers une adresse local. Ensuite nous avons testé vers des adresses externes tels que gmail. Nous avons aussi pu tester nous même le portail internet qui fonctionne parfaitement. En observant le fichier de log nous n’avons vu aucune erreur particulière.</p>

<h2>troubleshoot</h2>
<p>Plusieurs outils sont à la disposition pour diagnostiquer un problème dans le container mail. Dans le dossier contenant le fichier setup.sh, cette commande permet d'afficher les logs du serveur.</p>
<pre>./setup.sh debug show-mail-logs</pre>
<p>Une fois le service mail bien opérationnel, un outil pratique pour juger sont travail est ce site internet.</p>
<pre><a href="https://www.mail-tester.com/">www.mail-tester.com/</a></pre>