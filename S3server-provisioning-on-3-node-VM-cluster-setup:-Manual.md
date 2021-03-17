# Pre-Requisites
1. Install 3rd part packages on all the 3 nodes
    >`curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash`   
2. Add below repositories on all the 3 VMs (Generate your own [jenkins custom build](http://eos-jenkins.colo.seagate.com/job/GitHub-custom-ci-builds/job/centos-7.8/job/cortx-custom-ci/)) using 'main' branch of all components
   1. lustre (for cortx-motr)
       >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/`
   2. cortx iso
       >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/cortx_iso/`
3. Install cortx-py-utils on all the 3 nodes
   >`$yum install cortx-py-utils --nogpgcheck -y`
4. Install S3 Server rpm on all the 3 nodes
   >`$yum install -y --nogpgcheck cortx-s3server`
5. JSON confstore configuration file, which will act as py-utils:confstore back-end.
   * Run below commands on all the 3 nodes to generate the confstore configuration file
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
* If not existing, create /etc/ssl/stx/stx.pem file and copy contents from here : [stx.pem](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/srv/components/misc_pkgs/ssl_certs/files/stx.pem) on all the 3 nodes.
* If found, comment the lines containing "PROFILE=SYSTEM" from /etc/haproxy/haproxy.cfg file on all the 3 nodes

# Provisioning
* Follow below steps on all the 3 nodes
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