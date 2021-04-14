## Upgrading ELK to 7.12.0

* Disable shard allocation.

````
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": "primaries"
  }
}
````
* Stop non-essential indexing and perform a synced flush. (Optional)
````
POST _flush/synced
````
* Stop all services
````
sudo systemctl stop elasticsearch
sudo systemctl stop kibana
sudo systemctl stop logstash
sudo systemctl stop metricbeat
sudo systemctl stop filebeat
sudo systemctl stop heartbeat
````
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

    sudo apt-get update
    sudo apt list --upgradeable
````
check the version of jdk used by elastic
/usr/share/elasticsearch/jdk/bin/java -version
Note:
keep the jvm.options file that come with package
````
````
* upgrade all services
````
sudp apt --only-upgrade install <serviceName>
keep the current version of configuration file when asked
````
* Upgrade any plugins
if you have elasticsearch plugins you must upgrade them
 check for plugins:
````
sudo /usr/share/elasticsearch/bin/elasticsearch-pluhgin list
````
upgrade them
````
sudo bin/elasticsearch-plugin remove [pluginname]
sudo bin/elasticsearch-plugin install [pluginname]

````
* reboot
````
sudo reboot
````
* Reenable shard allocation
````
PUT _cluster/settings
{
  "persistent": {
    "cluster.routing.allocation.enable": null
  }
}
````
* Wait for the node to recover
````
GET _cat/health?v=true
````
* make sure that all service running with no error
````
sudo systemctl status [servicename]
````
* open kibana and make sure that you have index with upgraded version
````
kibana ->stack amanagemnet-> index management
````
* if one of index not found you have to re setup it
````
sudo index setup
````
befor that make sure that the output is elasticsearch
* if you have this error
````
index"=>"metricbeat-7.12.0-2021.04.10", "_type"=>"_doc", "_id"=>"JRrxu3gBn0-tORWIkzf-", "status"=>400,>"error"=>{"type"=>"illegal_argument_exception", "reason"=>"Limit of total fields [1000] has been exceeded"}}}}
````
solving
````
PUT metricbeat-7.12.0-2021.04.10/_settings
{
  "index.mapping.total_fields.limit": 150000
}

````
* if you have this error


![error](https://user-images.githubusercontent.com/81975354/114301214-8b89c580-9acc-11eb-8151-c4de53acce17.png)


solving
````
PUT metricbeat-7.12.0-2021.04.10/_mapping
{
  "properties":{
    "host.name":{
      "type":"text",
      "fielddata":true
      
    }
  
}
}

````