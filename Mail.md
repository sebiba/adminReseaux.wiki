<h1>Mail</h1>
<h2>configuration</h2>
<p>Les fichiers nécessaire à l'installation d'un container mail avec notre configuration sont disponible a cette adresse</p>
<pre><a href="https://github.com/sebiba/adminReseaux/tree/master/mail">repository mail</a></pre>
<p>le fichier en racine <i>.env</i> est le plus important car c'est dans ce fichier que vous pouvez modifier la configuration du serveur et activer ou désactiver certaine fonctions.</p><br>
<p>affin de configurer les adresses mails, les principales commandes sont:</p><br>
<ul>
    <li>ajouter un email</li>
<pre>./setup.sh email add email password</pre>
    <li>retirer un email</li>
<pre>./setup.sh email del email</pre>
    <li>lister les emails du serveur</li>
<pre>./setup.sh email list</pre>
    <li>afficher les logs du serveur</li>
<pre>./setup.sh debug show-mail-logs</pre>
</ul>
<h2>composition</h2>
<u>postfix-accounts.cf</u><span>list des adresses mails avec une clé de cryptage sha512 associée</span>
<u>chksum</u><span>clé de cryptage sha512</span>
<u>TrustedHosts</u><span>lists des adresses de confiance</span>
<u>SigningTable</u><span>nom de domaine</span>
<u>KeyTable</u><span>lien vers la clé privée rsa dans le fichier mail.private</span>
<u>mail.private</u><span>clé privée rsa pour securiser</span>
<u>mail.txt</u><span>clé DKIM devant etre inscrite dans le dns</span>