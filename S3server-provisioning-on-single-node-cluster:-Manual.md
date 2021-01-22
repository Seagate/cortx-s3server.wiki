# Baseline to be made available:
1. CentOS7.8 network/storage stack
2. Cortx-py-utils
3. Cortx-motr service installed and configured.

# Pre-Requisites:
1. cortx-py-utils
    > - [Install Steps](https://github.com/Seagate/cortx-utils/tree/main/py-utils)
2. Rabbitmq-server:
    > $yum localinstall https://bintray.com/rabbitmq-erlang/rpm/download_file?file_path=erlang%2F23%2Fel%2F7%2Fx86_64%2Ferlang-23.1.5-1.el7.x86_64.rpm
    >
    > $curl -s https://packagecloud.io/install/repositories/rabbitmq/rabbitmq-server/script.rpm.sh | sudo bash
    >
    > $yum install rabbitmq-server
    >
    > add host entry in the /etc/hosts file
    >
    > $systemctl start rabbitmq-server
    >
    > $systemctl enable rabbitmq-server
3. Install haproxy
    > $yum install haproxy
4. Install openldap server and client
    > $yum install openldap-servers openldap-clients
5. Install and configure Kafka (Will be required after cortx-message-bus integration)

# Install cortx-s3server and cortx-motr packages
### Use appropriate build paths. We have used custom build 399 below, just for referecne. Use s3server branch: "mini-provisioner" for creating custom builds, till further notice.
1. Add S3 server dependencies repository
    > $yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/uploads/centos/centos-7.8.2003/s3server_uploads/
2. Add repository for luster
    > $yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/
3. Add repository for CORTX
    > $yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-399/cortx_iso/
4. Install MOTR and S3 Server
    > $yum install -y --nogpgcheck cortx-motr cortx-s3server
5. Create a JSON configuration file, which will act as py-utils:confstore back-end.
    > Example config file:
    >
    `{
       "cluster": {
         "cluster_id": "353f5ad1-afa8-4a3f-b55f-cbae4a687107",
         "node_count": "1",
         "server": [{
           "hostname": "ssc-vm-1997.colo.seagate.com",
           "roles": "primary,openldap_master",
           "network": {
             "data": {
               "private_ip": "10.20.345.678"
             }
           }
         }],
         "openldap": {
           "sgiampassword": "gAAAAABf_SlQI9dLENG65yPaM-6inlGmJxlA0iV-7mPTIqW5Ftm9pjJfadPgQTcApPJ7VbYkDblQpPRkoZhQPRVuCpOGqKeGxg==",
           "rootdnpassword": "gAAAAABf_SmK0mbcA1zqNbbhKGK0U4lCmnFX97w-fNWsnPDLu1Puzac1gWrT8G3E4RpTx3H9kKBi5dZAGmW_skUesXSsH_0gwQ=="
         }
       }
    }`
    >
    >
    * "sgiampassword" and "rootdnpassword" above are created using below commands, and added to above confstore config file:
    * Note: please make sure to have same "cluster_id" value in /opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml and above confstore config file.
    > 
    > $s3cipher --generate_key --const_key openldap
    >
    > $s3cipher --encrypt --data 'IAM password of your choice' --key 'key received from above command'
    >
    > $s3cipher --encrypt --data 'rootdn password of your choice' --key 'key received from above command'

# S3server Mini Provisioning 
### S3:Post_Install
    No-Op
### S3:Config
    $/opt/seagate/cortx/s3/bin/s3_setup --updateclusterid --createauthjkspassword --configldap --confighaproxy --confurl "json:///path/to/confstore.json"
### S3:init
    $/opt/seagate/cortx/s3/bin/s3_setup --s3backgrounddelete --s3recoverytool --confurl "json:///path/to/confstore.json"

# Start s3server and motr for I/O
1. Install Hare
    >
    > $yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
    >
    > $yum -y install consul-1.7.8 
    > $yum install -y --nogpgcheck cortx-hare
    > 
2. Set hostname as node name
    >
    > $hostname > /var/lib/hare/node-name
    >
3. Create virtual devices
    >
    > $m0setup
4. Configure lnet
    * Create file: /etc/modprobe.d/lnet.conf
    * Add below line in the file:
        > options lnet networks=tcp(eth0) config_on_load=1
    * Start lnet service
        > $service lnet start   
5. Create CDF file: /tmp/singlenode.yaml
    > Sample CDF file to be added
6. bootstrap hctl
    > 
    > $hctl bootstrap --mkfs /tmp/singlenode.yaml
    >
7. Check status
    >
    > $hctl status
    >
8. Start s3authserver
    >
    > $ systemctl restart s3authserver.service
    >
9. Add below entries in /etc/hosts file of the client node
    > iam.seagate.com
    > s3.seagate.com
    * Sample entry in /etc/hosts:
    > 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4 iam.seagate.com s3.seagate.com
    >
10. To install s3iamcli:
    >
    > $ yum install --nogpgcheck cortx-s3iamcli
    >
    > iamadmin password would be the one which we set above in confstore config file (in decrypted format)
    >

# Troubleshooting
1. Note s3_setup is not Idempotent as of now.
    > In case of configuration failure or re-configuration, cleanup the configurations by running - /opt/seagate/cortx/s3/reset/clean_open_ldap_by_s3.sh.
    >
    > Install openldap server and client -> $yum install openldap-servers openldap-clients
    >
    > Follow the "S3server Mini Provisioning" section again.