## Upgrading ELK to 7.12.1
* Preparing the repository<br>
  import the Elasticsearch PGP Key<br>
````
    _wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add <br>
````
  Save the repository definition to /etc/apt/sources.list.d/elastic-7.x.list:<br>
````
    echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list<br>
````
  check the upgradeable packages:<br>
````
    sudo apt list --upgradeable<br>
````