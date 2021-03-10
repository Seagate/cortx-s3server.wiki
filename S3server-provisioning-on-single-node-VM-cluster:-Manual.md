# Pre-Requisites:
1. Below repositories configured on the VM (Generate your own custom build using 'main' branch of all components)
    1. S3server uploads
      > 
      >`$yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/uploads/centos/centos-7.8.2003/s3server_uploads/`
      >
    2. lustre (for cortx-motr)
      >
      >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/`
      >
    3. cortx iso
      >
      >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/cortx_iso/` 
2. cortx-py-utils
    >
    >`$yum install cortx-py-utils --nogpgcheck -y`
    >
    >`$pip3 install cryptography==2.8`
    >
3. Rabbitmq-server:
    >`$yum localinstall https://bintray.com/rabbitmq-erlang/rpm/download_file?file_path=erlang%2F23%2Fel%2F7%2Fx86_64%2Ferlang-23.1.5-1.el7.x86_64.rpm`
    >
    >`$curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash`
    >
    > `$yum install rabbitmq-server`
    >
    > add host entry in the /etc/hosts file
    >
    >`$systemctl start rabbitmq-server`
    >
    >`$systemctl enable rabbitmq-server`
4. haproxy
    >`$yum install haproxy --nogpgcheck`
5. openldap server and client
    >`$yum install openldap-servers openldap-clients`
6. Kafka (Future, needed when rabbit-mq dependency is removed)
    >`$sh scripts/kafka/install-kafka.sh -c 1 -i $hostname`
    >
    >`$sh scripts/kafka/create-topic.sh -c 1 -i $hostname`
7. S3 Server rpm
    >`$yum install -y --nogpgcheck cortx-s3server`
8. JSON confstore configuration file, which will act as py-utils:confstore back-end.
    > Example config file:
    >
    `{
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
    "cluster_id": "123e4567-e89b-12d3-a456-426614174000",
    "cluster_ip": "127.0.0.1",
    "dns_servers": [ "8.8.8.8" ],
    "mgmt_vip": "127.0.0.1",
    "server_nodes": {
      "7c4fd75dfedd7662e6a39b0a53274928": "srvnode_1"
    },
    "srvnode_1": {
      "s3_instances": "4",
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
### Confstore keys accessed by s3server provisioning
1. cluster>cluster_id
3. cluster>server_nodes
4. cluster>{server_node}>hostname
5. cluster>{server_node}>network>data>public_ip
6. cluster>{server_node}>network>data>private_ip
7. cluster>{server_node}>s3_instances
8. openldap>root>secret
9. openldap>sgiam>secret

    >
    >
    * Replace correct values for following confstore config keys
        1. cluster>network>data>private_ip   `(Give value as eth1 network interface IP)`
        2. cluster>network>data>public_ip    `(Give value as eth0 network interface IP)`
        3. cluster>server_nodes              `(Give value from '/etc/machine_id' file)`
        4. cluster>srvnode_1>s3_instances    `(Give value as 4 for VM and 11 for HW)`
        5. cluster>srvnode_1>hostname        `(Give value as FQDN of your VM)`
        6. openldap>admin>secret             `(Use below s3cipher command usage)`
        7. openldap>sgiam>secret             `(Use below s3cipher command usage)` 

    * **Make sure to have same "cluster_id" value in /opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml and above confstore config file.**
    > 
    * Generate cipher key
        >
        >`const_key=$(s3cipher generate_key --const_key openldap)`
        >
    * Encrypt the password as shown below, using the $const_key. Provide your own value to '--data' option. Below we have used value: 'ldapadmin'.
        >
        > `s3cipher encrypt --data 'ldapadmin' --key $const_key`
        >
    * Use the above encrypted password, in the confstore config file, for keys: **openldap>root>secret** and **openldap>sgiam>secret.**

6. If found, comment the lines containing "PROFILE=SYSTEM" from /etc/haproxy/haproxy.cfg file
7. If not existing, create /etc/ssl/stx/stx.pem file and copy contents from here : [stx.pem](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/srv/components/misc_pkgs/ssl_certs/files/stx.pem)
# S3server Mini Provisioning 
### S3:Post_Install
    $/opt/seagate/cortx/s3/bin/s3_setup post_install --config "json:///path/to/confstore.json"
### S3:Config
    $/opt/seagate/cortx/s3/bin/s3_setup config --config "json:///path/to/confstore.json"
### S3:init
    $/opt/seagate/cortx/s3/bin/s3_setup init --config "json:///path/to/confstore.json"

# Start s3server and motr for I/O
1. Install Hare
    >
    >`$yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo`
    >
    >`$yum -y install consul-1.7.8`
    >
    >`$yum install -y --nogpgcheck cortx-hare`
    > 
2. Set hostname as node name
    >
    >`$hostname > /var/lib/hare/node-name`
    >
3. Create virtual devices
    >
    >`$m0setup`
4. Configure lnet
    * Create file: /etc/modprobe.d/lnet.conf
    * Add below line in the file:
        > options lnet networks=tcp(eth0) config_on_load=1
    * Start lnet service
        >`$service lnet start`
5. Create CDF file: /tmp/singlenode.yaml as below
    https://seagatetechnology.sharepoint.com/:u:/r/sites/gteamdrv1/tdrive1224/Shared%20Documents/Components/S3/mini-provisioning/singlenode.yaml?csf=1&web=1&e=bwNpy8
    * Note: please mention confstore config file's 's3_instances' value for 'm0_clients:s3' in above CDF file
6. bootstrap hctl
    > 
    >`$hctl bootstrap --mkfs /tmp/singlenode.yaml`
    >
7. Check status
    >
    >`$hctl status`
    >
8. Start s3authserver
    >
    >`$systemctl restart s3authserver.service`
    >
9. Start s3background services
    >
    >`$systemctl start s3backgroundproducer`
    >
    >`$systemctl start s3backgroundconsumer`
    >
10. Add below entries in /etc/hosts file of the client node
    > iam.seagate.com
    > s3.seagate.com
    * Sample entry in /etc/hosts:
    > \<public IP of Server node\>  iam.seagate.com s3.seagate.com
    >
11. To install s3iamcli:
    >
    >`$yum install --nogpgcheck cortx-s3iamcli`
    >
    > iamadmin password would be the one which we set above in confstore config file (in decrypted format)
    >
12. If you want to use SSL, please copy [ca.crt](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/srv/components/s3clients/files/ca.crt) file to /etc/ssl/stx-s3-clients/s3/ on the VM.
    >
    > Add the path to ca.crt file in s3-clients config files, like aws (/root/.aws/config), s3iamcli(/root/.sgs3iamcli/config.yaml) etc.
    >
# Troubleshooting
1. Note s3_setup is not Idempotent as of now.
    >
    > In case of configuration failure or re-configuration, cleanup the configurations by running - /opt/seagate/cortx/s3/reset/clean_open_ldap_by_s3.sh.
    >
    > Install openldap server and client -> $yum install openldap-servers openldap-clients
    >
    > Follow the "S3server Mini Provisioning" section again.
    >