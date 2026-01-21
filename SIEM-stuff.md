# Wazuh Installation:D

Going to install all on one host (indexer, server, dashboard)

## Wazuh Indexer
### Cert Creation
sudo su

curl -sO https://packages.wazuh.com/4.14/wazuh-certs-tool.sh

curl -sO https://packages.wazuh.com/4.14/config.yml

#EDIT CONFIG.YML

    nodes:

    #Wazuh indexer nodes

    indexer:

    - name: node-1

      ip: "<indexer-node-ip>"

    #-name: node-2

    #ip: "<indexer-node-ip>"

    #-name: node-3

    #ip: "<indexer-node-ip>"

    #Wazuh server nodes

    #If there is more than one Wazuh server

    #node, each one must have a node_type

    server:

    - name: wazuh-1

      ip: "<wazuh-manager-ip>"

    #node_type: master

    #-name: wazuh-2

    #ip: "<wazuh-manager-ip>"

    #node_type: worker

    #-name: wazuh-3

    #ip: "<wazuh-manager-ip>"

    #node_type: worker

    #Wazuh dashboard nodes

    dashboard:

    - name: dashboard

      ip: "<dashboard-node-ip>"

./wazuh-certs-tool.sh -A

tar -cvf ./wazuh-certificates.tar -C ./wazuh-certificates/ .

rm -rf ./wazuh-certificates

#SCP THE WAZUH-CERTIFICATES.TAR TO ALL THE NODES, COULD USE SCP UTIL

### Indexer Nodes Installation

apt-get-install debconf adduser procps

apt-get install gnupg apt-transport-https

curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import && chmod 644 /usr/share/keyrings/wazuh.gpg

echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | tee -a /etc/apt/sources.list.d/wazuh.list

apt-get update

apt-get -y install wazuh-indexer

#EDIT /ETC/WAZUH-INDEXER/OPENSEARCH.YML:

    


## Wazuh Server

## Wazuh Dashboard

