# Pre-Requisites
1. Configure the following repos on all the 3 nodes (Generate your own custom build using 'main' branch of all components)
   1. s3server-uploads
       >
       >`$yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/uploads/centos/centos-7.8.2003/s3server_uploads/` 
       >       
   2. lustre (for cortx-motr)
       >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/`
       > 
   3. cortx iso
       >
       >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/cortx_iso/`
       >
### Install below packages/services on all 3 nodes
2. cortx-py-utils
   >
   >`$yum install cortx-py-utils --nogpgcheck -y`
   >
   >`$pip3 install cryptography==2.8`
   >

3. Rabbitmq-server
   >
   >`$yum localinstall https://bintray.com/rabbitmq-erlang/rpm/download_file?file_path=erlang%2F23%2Fel%2F7%2Fx86_64%2Ferlang-23.1.5-1.el7.x86_64.rpm`
   >
   >`$curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash`
   >
   >`$yum install rabbitmq-server`
   >
   > Add VM IP address and FQDN in the /etc/hosts file
   >
   >`$systemctl start rabbitmq-server`
   >
   >`$systemctl enable rabbitmq-server`
   >
4. haproxy
   >
   >`yum install haproxy --nogpgcheck`
   >
5. openldap server and client
   >
   >`$yum install openldap-servers openldap-clients`
   >
6. Kafka (Future, needed when rabbit-mq dependency is removed)
   > 
   >`$sh scripts/kafka/install-kafka.sh -c 1 -i $hostname`
   >
   >`$sh scripts/kafka/create-topic.sh -c 1 -i $hos`
   >
7. S3 Server rpm
   >
   >`$yum install -y --nogpgcheck cortx-s3server`
   >
8. JSON configuration file, which will act as py-utils:confstore back-end.
   >
   > Example config file:
   >
   >`{
  "openldap": {
    "root": {
      "user": "admin",
      "secret": "gAAAAABgEkdW341Gf2PvQ_N27_bS-v4fFhbslRWewdoKC8SYaHrOAlh1VZTMQ-lZ6HrGTCMVToO_374HsrwAbg9P5uBs3PRjig=="
    },
    "sgiam": {
      "user": "sgiamadmin",
      "secret": "gAAAAABgEkZoZUIkJQFQdiFO5bvpZjVivkyHBmpQtzM0HvU1wld8pzv8_Sy6bHhjcyIHPHEIaZyy89hhanNnE_oRgLe64OkQ7Q=="
    }
  },
  "cluster": {
    "env_type": "VM",
    "cluster_id": "123e4567-e89b-12d3-a456-426614174000",
    "cluster_ip": "127.0.0.1",
    "dns_servers": [ "8.8.8.8" ],
    "mgmt_vip": "127.0.0.1",
    "server_nodes": {
      "7c4fd75dfedd7662e6a39b0a53274928": "srvnode_1",
      "7c4fd75dfedd7662e6a39b0a53274929": "srvnode_2",
      "7c4fd75dfedd7662e6a39b0a53274925": "srvnode_3"
    },
    "srvnode_3": {
      "s3_instances": "11",
      "machine_id": "7c4fd75dfedd7662e6a39b0a53274925",
      "hostname": "ssc-vm-2188.colo.seagate.com",
      "network": {
        "data": {
          "gateway": "255.255.255.0",
          "interfaces": [
            "eth1", "eth2"
          ],
          "netmask": "255.255.255.0",
          "public_ip": "10.230.244.161",
          "private_ip": "192.168.47.238",
          "roaming_ip": "127.0.0.1"
        }
      }
    },
    "srvnode_2": {
      "s3_instances": "11",
      "machine_id": "7c4fd75dfedd7662e6a39b0a53274929",
      "hostname": "ssc-vm-2187.colo.seagate.com",
      "network": {
        "data": {
          "gateway": "255.255.255.0",
          "interfaces": [
            "eth1", "eth2"
          ],
          "netmask": "255.255.255.0",
          "public_ip": "10.230.247.65",
          "private_ip": "192.168.48.227",
          "roaming_ip": "127.0.0.1"
        }
      }
    },
    "srvnode_1": {
      "s3_instances": "11",
      "machine_id": "7c4fd75dfedd7662e6a39b0a53274928",
      "hostname": "ssc-vm-2186.colo.seagate.com",
      "network": {
        "data": {
          "gateway": "255.255.255.0",
          "interfaces": [
            "eth1", "eth2"
          ],
          "netmask": "255.255.255.0",
          "public_ip": "10.230.248.36",
          "private_ip": "192.168.51.43",
          "roaming_ip": "127.0.0.1"
        }
      }
    }
  }
}`
   >
   >
   * Replace correct values of **cluster.network.data.private_ip, cluster.network.data.public_ip, cluster.server_nodes, cluster.srvnode_n.s3_instances** and **cluster.srvnode_n.hostname** accordingly as per your VM information, in the above json config file, on all the 3 nodes.

       * "openldap>admin>secret" and "openldap>sgiam>secret" above are created using below commands, and added to above confstore config file.

       * Note: please make sure to have same "cluster_id" value in /opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml and above confstore config file.
       > 
       > 1. $s3cipher generate_key --const_key openldap
       >
       > 2. $s3cipher encrypt --data 'IAM password of your choice' --key 'key received from generate_key command'
       >
       > 3. $s3cipher encrypt --data 'rootdn password of your choice' --key 'key received from generate_key command'
       >
   * If found, comment the lines containing "PROFILE=SYSTEM" from /etc/haproxy/haproxy.cfg file on all the nodes
9. If not existing, create /etc/ssl/stx/stx.pem file and copy contents from here : [stx.pem](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/srv/components/misc_pkgs/ssl_certs/files/stx.pem) on all the 3 nodes.

# Provisioning
* Follow below steps on all the 3 nodes
### S3:Post_Install
    $/opt/seagate/cortx/s3/bin/s3_setup post_install --config "json:///path/to/confstore.json"
### S3:Config
    $/opt/seagate/cortx/s3/bin/s3_setup config --config "json:///path/to/confstore.json"
### S3:init
    $/opt/seagate/cortx/s3/bin/s3_setup init --config "json:///path/to/confstore.json"

# Validation
1. Install s3iamcli on all the 3 nodes
    >
    > $yum install cortx-s3iamcli --nogpgcheck -y
    >
2. Create s3 account on one of the 3 nodes
    >
    > $s3iamcli createaccount -n "my-acc" -e "my-email@gmail.com" --no-ssl
    >
3. From any of the remaining 2 nodes, list the account to validate if the ldap-replication is configured correctly or not
    >
    > $s3iamcli listaccounts --no-ssl
    >
4. the s3 account created at step 2 should be listed.