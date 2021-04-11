## Upgrading ELK to 7.12.0
* Preparing the repository


  import the Elasticsearch PGP Key
````
    wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add 

````
  Save the repository definition to /etc/apt/sources.list.d/elastic-7.x.list:
````
    echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list

````
  check the upgradeable packages:
````
    sudo apt list --upgradeable

````