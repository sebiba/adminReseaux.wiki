<h2>Fichier de configuration et installation</h2>
<ul>
<li><a href="https://github.com/sebiba/adminReseaux/tree/master/bind">Configuration DNS</a></li>
<li>Étapes d'installation</li>
<p>              Télécharger la dernière version de l'image : `sudo docker pull goostry/bind`</p>
<p>              Supprimer le container déjà en cours : `sudo docker rm -f bind`</p>
<p>              Démarrer à nouveau le container : `sudo docker run -d -p 53:53 -p 53:53/udp --name bind goostry/bind`
</ul>
```ruby
  def foo
    puts 'bar'
  end
```


