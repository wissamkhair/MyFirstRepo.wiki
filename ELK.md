
## ELK Server
[Elasticsearch](https://www.elastic.co/elasticsearch/) is the distributed search and analytics engine at the heart of the [Elastic Stack](https://www.elastic.co/elastic-stack). [Logstash](https://www.elastic.co/logstash) and [Beats](https://www.elastic.co/downloads/beats) facilitate collecting, aggregating, and enriching your data and storing it in Elasticsearch. [Kibana](https://www.elastic.co/kibana) enables you to interactively explore, visualize, and share insights into your data and manage and monitor the stack. Elasticsearch is where the indexing, search, and analysis magic happen.
When installing the Elastic Stack, you must use the same version across the entire stack. following are the installation steps (please follow in order).
### OpenJDK 11 installation
create a bash script file and add the following code, then run it,
````
touch jdk_install.sh
chmod +x jdk_install.sh
nano jdk_install.sh
sudo ./jdk_install.sh
````

````
#!/bin/bash
set -e

wget https://corretto.aws/downloads/latest/amazon-corretto-11-x64-linux-jdk.tar.gz
mkdir -p /usr/lib/jvm
tar -xf amazon-corretto-11-x64-linux-jdk.tar.gz -C /usr/lib/jvm
ln -s /usr/lib/jvm/amazon-corretto-11.0.10.9.1-linux-x64 /usr/lib/jvm/openjdk-11
update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/openjdk-11/bin/java" 1
update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/openjdk-11/bin/javac" 1
chmod a+x /usr/bin/java
chmod a+x /usr/bin/javac

update-alternatives --config java
update-alternatives --config javac

echo 'export JAVA_HOME="/usr/lib/jvm/openjdk-11"' | sudo tee -a  /etc/profile
echo 'export PATH=$JAVA_HOME/bin:$PATH' | sudo tee -a  /etc/profile

source /etc/profile
````
**N.B.** the JDK version could be changed on the time you execute the script, be careful to correct the folder "amazon-corretto-11.0.10.9.1-linux-x64" name.
### Nginx installation 
The Nginx will be used as a reverse proxy for Kibana, and the following are the installation steps,

````
sudo apt update
sudo apt install nginx
````
Next, we will create an Nginx server block file.
````
sudo nano /etc/nginx/sites-available/elk.fmsi.safee.xyz
sudo ln -s /etc/nginx/sites-available/elk.fmsi.safee.xyz /etc/nginx/sites-enabled/elk.fmsi.safee.xyz
````
the `/etc/nginx/sites-available/elk.fmsi.safee.xyz` file content.
````
server {
    listen 80;
    server_name elk.fmsi.safee.xyz;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
````
to enable SSL connections we used Certbot, Run this command to install it:
````
sudo snap install core; sudo snap refresh core
sudo snap install --classic certbot
sudo ln -s /snap/bin/certbot /usr/bin/certbot
````
Run this command to get a certificate and have Certbot edit your Nginx configuration automatically to serve it, turning on HTTPS access in a single step.
````
sudo certbot --nginx
````
The Certbot packages on your system come with a cron job or systemd timer that will renew your certificates automatically before they expire. You will not need to run Certbot again, unless you change your configuration. You can test automatic renewal for your certificates by running this command
````
sudo certbot renew --dry-run
````
the `/etc/nginx/sites-available/elk.fmsi.safee.xyz` file content should look like this.

````
server {
    server_name elk.fmsi.safee.xyz;

    location / {
        proxy_pass http://localhost:5601;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    listen 443 ssl; # managed by Certbot
    ssl_certificate /etc/letsencrypt/live/elk.fmsi.safee.xyz/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/elk.fmsi.safee.xyz/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}

server {
    if ($host = elk.fmsi.safee.xyz) {
        return 301 https://$host$request_uri;
    } # managed by Certbot


    listen 80;
    server_name elk.fmsi.safee.xyz;
    return 404; # managed by Certbot
}
````
Add the following server block, it will be needed later for monitoring Nignx service.
````
server {
        listen 127.0.0.1:8000;
        server_name localhost;

        location /nginx_status {
                stub_status on;
                server_tokens off;
                access_log off;
                allow 127.0.0.1;
                deny all;
    }
}
````
uncomment the following line from the Nginx config file `/etc/nginx/nginx.conf`

     server_names_hash_bucket_size 64;

test Nginx configration and start it.
````
sudo nginx -t
sudo systemctl enable nginx
sudo service nginx restart
````

### ElasticSearch
The Debian package for Elasticsearch can be [downloaded from ELK website](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/deb.html#install-deb) or from our [APT repository](https://www.elastic.co/guide/en/elasticsearch/reference/7.10/deb.html#deb-repo). It can be used to install Elasticsearch on any Debian-based system such as Debian and Ubuntu, the version we will isntall is 7.10.2.

First, import the Elasticsearch PGP Key
````
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
````
You may need to install the apt-transport-https package on Debian before proceeding:
````
sudo apt-get install apt-transport-https
````
Save the repository definition to /etc/apt/sources.list.d/elastic-7.x.list:
````
echo "deb https://artifacts.elastic.co/packages/7.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-7.x.list
````
You can install the Elasticsearch Debian package with:
````
sudo apt-get update && sudo apt-get install elasticsearch
````
update the config file `/etc/elasticsearch/elasticsearch.yml` and set `network.host`:
````
network.host:
  - _local_
  - _eth1_
````

and add the following:
````
xpack.security.enabled: true
xpack.security.transport.ssl.enabled: true

discovery.type: single-node

````
after that , you can enable and start the elastsearch service:
````
sudo systemctl daemon-reload
sudo systemctl enable elasticsearch.service
sudo systemctl start elasticsearch
````
The Elasticsearch security features provide [built-in users](https://www.elastic.co/guide/en/elasticsearch/reference/current/built-in-users.html) to help you get up and running. The elasticsearch-setup-passwords command is the simplest method to set the built-in users' passwords for the first time.
````
sudo /usr/share/elasticsearch/bin/elasticsearch-setup-passwords interactive
````
**N.B.** save the users' passwords, you will need them for sure. 
### Kibana
Kibana is:
* **An open-source analytics and visualization platform**. Use Kibana to explore your Elasticsearch data, and then build beautiful visualizations and dashboards.
* **UI for managing the Elastic Stack**. Manage your security settings, assign user roles, take snapshots, roll up your data, and more — all from the convenience of a Kibana UI.
* **centralized hub for Elastic’s solutions**. From log analytics to document discovery to SIEM, Kibana is the portal for accessing these and other capabilities.
You can install the Kibana Debian package with:
````
sudo apt-get update && sudo apt-get install kibana
````
update the config file ' /etc/kibana/kibana.yml' and set the Kibana username and password from the last step:
````
server.host: "0.0.0.0"

elasticsearch.username: "kibana_system"
elasticsearch.password: "<password>"
````
After that, enable and start Kibana service.
````
sudo systemctl enable kibana
sudo systemctl start kibana
````
**N.B.** we already prepared Nginx as a reverse proxy, so you can check the Kibana site be requesting the URL  [https://elk.fmsi.safee.xyz/status](https://elk.fmsi.safee.xyz/status), or you can check elasticsearch and kiaban services from command line.
````
curl -X GET "localhost:9200"
wget  localhost:5601

sudo service elasticsearch status
sudo service kibana status
````
### Install Filebeat
Filebeat is a lightweight shipper for forwarding and centralizing log data. Installed as an agent on servers, Filebeat monitors the log files or locations that you specify, collects log events, and forwards them either to Elasticsearch or Logstash for indexing.
Open the [Home page](https://elk.fmsitrack.om/app/kibana#/home), and choose ["add log data"](https://elk.fmsitrack.om/app/kibana#/home/tutorial_directory/logging), you can find here the needed steps to install and setup filebeat and following are the main steps.

First, download and install Filebeat
````
curl -L -O https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.10.2-amd64.deb
sudo dpkg -i filebeat-7.10.2-amd64.deb
````
then, modify `/etc/filebeat/filebeat.yml` to set the connection information and log level.
````
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "<password>"

setup.kibana:
  host: "localhost:5601"

logging.level: error
````
Enable and configure the needed modules
````
sudo filebeat modules enable elasticsearch
sudo filebeat modules enable system
sudo filebeat modules enable nginx
```` 
and finally, start the filebeat.
````
sudo systemctl enable filebeat.service
sudo filebeat setup
sudo service filebeat start
````

**N.B.** The `setup` command loads filebeat Kibana dashboards. If the dashboards are already set up, omit this command.

### Install Metricbeat 
[Metricbeat](https://www.elastic.co/beats/metricbeat) is a lightweight shipper that you can install on your servers to periodically collect metrics from the operating system and from services running on the server. Metricbeat takes the metrics and statistics that it collects and ships them to the output that you specify, such as Elasticsearch or Logstash.
First, download and install Metricbeat
````
curl -L -O https://artifacts.elastic.co/downloads/beats/metricbeat/metricbeat-7.10.2-amd64.deb
sudo dpkg -i metricbeat-7.10.2-amd64.deb
````
then, modify /etc/metricbeat/metricbeat.yml to set the connection information and log level:
````
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "<password>"

setup.kibana:
  host: "localhost:5601"

logging.level: error
````
after that, enable and configure the needed modules:
````
sudo metricbeat modules enable system
sudo metricbeat modules enable nginx
sudo metricbeat modules enable elasticsearch
sudo metricbeat modules enable elasticsearch-xpack
sudo metricbeat modules enable kibana-xpack
````
and here are the configuration for each module
* `/etc/metricbeat/modules.d/elasticsearch-xpack.yml`
````
- module: elasticsearch
  metricsets:
    - ccr
    - cluster_stats
    - enrich
    - index
    - index_recovery
    - index_summary
    - ml_job
    - node_stats
    - shard
  period: 20s
  hosts: ["http://localhost:9200"]
  username: "elastic"
  password: "<password>"
  xpack.enabled: true
````
* `/etc/metricbeat/modules.d/elasticsearch.yml'
````
- module: elasticsearch
  metricsets:
    - node
    - node_stats
  period: 20s
  hosts: ["http://localhost:9200"]
  username: "elastic"
  password: "<password>"
````
* `/etc/metricbeat/modules.d/kibana-xpack.yml`
````
- module: kibana
  metricsets:
    - stats
  period: 10s
  hosts: ["localhost:5601"]
  username: "kibana"
  password: "<password>"
  xpack.enabled: true
````
* `/etc/metricbeat/modules.d/nginx.yml`
````
- module: nginx
  period: 20s
  # Nginx hosts
  hosts: ["http://127.0.0.1:8000"]
  # Path to server status. Default server-status
  server_status_path: "nginx_status"
````
* `/etc/metricbeat/modules.d/system.yml`
````
- module: system
  period: 20s
  metricsets:
    - cpu
    - load
    - memory
    - network
    - process
    - process_summary
    - socket_summary
    - diskio
    - socket
  process.include_top_n:
    by_cpu: 5      # include top 5 processes by CPU
    by_memory: 5   # include top 5 processes by memory

- module: system
  period: 1m
  metricsets:
    - filesystem
    - fsstat
  processors:
  - drop_event.when.regexp:
      system.filesystem.mount_point: '^/(sys|cgroup|proc|dev|etc|host|lib)($|/)'

- module: system
  period: 15m
  metricsets:
    - uptime

- module: system
  metricsets: [cpu]
  cpu.metrics: [percentages, normalized_percentages]
````
** N.B.** the configuration for `system` module is the same for all servers.

and finally, start the Metricbeat.
````
sudo systemctl enable metricbeat.service
sudo metricbeat setup
sudo service metricbeat start
````
**N.B.** The `setup` command loads metricbeat Kibana dashboards. If the dashboards are already set up, omit this command.
### Install ElastAlert
ElastAlert is a simple framework for alerting on anomalies, spikes, or other patterns of interest from data in Elasticsearch.
we clone the ElastAlert repository and install the module.
````
sudo apt install python3-pip
sudo python3 -m pip install --upgrade pip PyYAML
sudo python3 -m pip install --upgrade pip setuptools wheel

git clone https://github.com/Yelp/elastalert.git
cd ./elastalert
`````
edit the `setup.py` file and add the package `tzlocal<3.0`, and after that:

````
sudo python3 setup.py install
````

and add the `/etc/elastalert/auth.yaml` file, which contains username/password needed for SMTP service authentication as below:
````
user: <username>
password: <passowrd>
```` 

[Download](https://github.com/UgaritTech/Safee-Devops/tree/master/ELK/fmsi/elastalert-rules) the config files and rules from DevOps Repo to this path `/etc/elastalert/`.

ElastAlert saves information and metadata about its queries and its alerts back to Elasticsearch. This is useful for auditing, debugging, and it allows ElastAlert to restart and resume exactly where it left off. This is not required for ElastAlert to run, but highly recommended. We only need to run `elastalert-create-index`:
````
sudo elastalert-create-index --config /etc/elastalert/elastalert.cpu.config.yaml
sudo elastalert-create-index --config /etc/elastalert/elastalert.memory.config.yaml
sudo elastalert-create-index --config /etc/elastalert/elastalert.storage.config.yaml
sudo elastalert-create-index --config /etc/elastalert/elastalert.systemhealth.config.yaml
````
after that, we need to enable and start the 4 elastalert serivces:
````
sudo mv /etc/elastalert/*.service /etc/systemd/system/
sudo systemctl enable elastalert.cpu.service
sudo systemctl enable elastalert.memory.service
sudo systemctl enable elastalert.storage.service
sudo systemctl enable elastalert.systemhealth.service

service elastalert.cpu start
service elastalert.memory start
service elastalert.storage start
service elastalert.systemhealth start
````

### Heartbeat 

````
sudo apt-get update && sudo apt-get install heartbeat-elastic
sudo systemctl enable heartbeat-elastic
````

and modify the config file:
````
output.elasticsearch:
  hosts: ["localhost:9200"]
  username: "elastic"
  password: "<password>"

setup.kibana:
  host: "localhost:5601"

logging.level: error
````