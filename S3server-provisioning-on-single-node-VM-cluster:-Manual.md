# Pre-Requisites:
1. Install third-party packages
    >
    >`curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash`
    >
2. Add below repositories on the test VM (Generate your own [jenkins custom build](http://eos-jenkins.colo.seagate.com/job/GitHub-custom-ci-builds/job/centos-7.8/job/cortx-custom-ci/)) using 'main' branch of all components 
    1. lustre (for cortx-motr)
      >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/`
    2. cortx iso
      >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/cortx_iso/` 
3. cortx-py-utils
    >
    >`$yum install cortx-py-utils --nogpgcheck -y`
    >
4. S3 Server rpm
    >`$yum install -y --nogpgcheck cortx-s3server`
8. JSON confstore configuration file, which will act as py-utils:confstore back-end.
    * Use below commands to generate the values, to be put in confstore file
    >
    1. Get machine-id of the VM
        >`$cat /etc/machine-id`
    2. Get _cluster-id_ from file: `/opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml`
    3. Generate cipher key using s3cipher cmdline
        >`$s3cipher generate_key --const_key openldap`
    4. Generate encrypted ldap password for admin user. We have used password (_--data_) as _'seagate'_ below, you can use password of your choice.
       Use output of **step iii** above, as value for option '--key'. 
        >`s3cipher encrypt --data 'seagate' --key 'BC8_-doSFvjY-XOgJk7vvAuJeSwOFbeDokenTJlMp2o='`
    5. Generate encrypted ldap password for sgiamadmin user. We have used password(_--data_) as _'ldapadmin'_ below, you can use password of your choice.
       Use output of **step iii** above, as value for option '--key'.
        >`s3cipher encrypt --data 'ldapadmin' --key 'BC8_-doSFvjY-XOgJk7vvAuJeSwOFbeDokenTJlMp2o='`
    * Use `conf` cmdline to generate confstore config file: `s3confstore` as below
    >
    1. Set openldap user: admin and secret key, generated above at **step iv**
        >`conf "json:///root/s3confstore" set "cortx>software>openldap>root>user=admin"`
        >
        >`conf "json:///root/s3confstore" set "cortx>software>openldap>root>secret=gAAAAABgT0YrbmmaIBHQLrPH5X0GEGUhWOcl2XFPZDqy_xmIuGCSpANJ7maP_cYSjRTI1k-kv6U7Fg89A_M7JgtZfgeRuEmXnA=="`
     2. Set openldap user: sgiamadmin and its secret key, generated above at **step v**
        >`conf "json:///root/s3confstore" set "cortx>software>openldap>sgiam>user=sgiamadmin"`
        >
        >`conf "json:///root/s3confstore" set "cortx>software>openldap>sgiam>secret=gAAAAABgT0YfdNeObNWEGwfJ-x3wFWmPuna5mQssaYnkJ4FDmthpOFjfjfS7s75lM9RRnYMmlmauQYYnaMMbSfQmgeKidez70Q=="`
     3. Set storage set count. `3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6` is the cluster_id in below command
        >`conf "json:///root/s3confstore" set "cluster>3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6>site>storage_set_count=1"` 
     4. Set machine-id of node in the storage-set
        >`conf "json:///root/s3confstore" set "cluster>3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6>storage_set[0]>server_nodes=['7c4fd75dfedd7662e6a39b0a53274922']"`
     5. Set hostname
        >`conf "json:///root/s3confstore" set "server_node>7c4fd75dfedd7662e6a39b0a53274922>hostname=ssc-vm-xxxx.colo.seagate.com"`
     6. Set s3 instance count
        >`conf "json:///root/s3confstore" set "server_node>7c4fd75dfedd7662e6a39b0a53274922>s3_instances=1"`
     7. Set public_ip FQDN. Make sure to add the public_ip FQDN in `/etc/hosts` file using localhost IP address
        >`conf "json:///root/s3confstore" set "server_node>7c4fd75dfedd7662e6a39b0a53274922>network>data>public_fqdn=srvnode-1.data.public"`
     8. Set private_ip FQDN. Make sure to add private_ip FQDN in `/etc/hosts` file, uisng IP address of eth1 interface
        >`conf "json:///root/s3confstore" set "server_node>7c4fd75dfedd7662e6a39b0a53274922>network>data>private_fqdn=srvnode-1.data.private"` 
     9. Set cluster-id
        >`conf "json:///root/s3confstore" set "server_node>7c4fd75dfedd7662e6a39b0a53274922>cluster_id=3f670dd0-17cf-4ef3-9d8b-e1fb6a14c0f6"` 
     10. Validate that all keys are set, by opening and reading the confstore config file: `s3confstore`

### Confstore keys accessed by s3server provisioning
1. server_node>{machine-id}>cluster_id
2. cluster>{cluster-id}>site>storage_set_count
3. cluster>{cluster-id}>storage_set[N]>server_nodes
4. server_node>{machine-id}>hostname
5. server_node>{machine-id}>network>data>public_fqdn
6. server_node>{machine-id}>network>data>private_fqdn
7. server_node>{machine-id}>s3_instances
8. cortx>software>openldap>root>user
9. cortx>software>openldap>root>secret
10. cortx>software>openldap>sgiam>user
11. cortx>software>openldap>sgiam>secret

* If found, comment the lines containing "PROFILE=SYSTEM" from /etc/haproxy/haproxy.cfg file
* If not existing, create /etc/ssl/stx/stx.pem file and copy contents from here : [stx.pem](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/srv/components/misc_pkgs/ssl_certs/files/stx.pem)

# S3server Mini Provisioning 
(IOs will work after post_install, config, prepare and init steps. Test, cleanup and reset steps are disruptive and will cleanup the system)
### S3:Post_Install
    $/opt/seagate/cortx/s3/bin/s3_setup post_install --config "json:///path/to/confstore.json"
### S3:Prepare
    $/opt/seagate/cortx/s3/bin/s3_setup prepare --config "json:///path/to/confstore.json"
### S3:Config
    $/opt/seagate/cortx/s3/bin/s3_setup config --config "json:///path/to/confstore.json"
### S3:Init
    $/opt/seagate/cortx/s3/bin/s3_setup init --config "json:///path/to/confstore.json"
### S3:Test
    $/opt/seagate/cortx/s3/bin/s3_setup test --config "json:///path/to/confstore.json"
### S3:Reset
    $/opt/seagate/cortx/s3/bin/s3_setup reset --config "json:///path/to/confstore.json"
### S3:Cleanup
    $/opt/seagate/cortx/s3/bin/s3_setup cleanup --config "json:///path/to/confstore.json"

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