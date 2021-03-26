# Pre-Requisites
1. Install 3rd part packages on all the 3 nodes
    >`curl -s http://cortx-storage.colo.seagate.com/releases/cortx/third-party-deps/rpm/install-cortx-prereq.sh | bash`   
2. Add below repositories on all the 3 VMs (Generate your own [jenkins custom build](http://eos-jenkins.colo.seagate.com/job/GitHub-custom-ci-builds/job/centos-7.8/job/cortx-custom-ci/)) using 'main' branch of all components
   1. lustre (for cortx-motr)
       >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/`
   2. cortx iso
       >`$yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/centos-7.8.2003/custom-build-399/cortx_iso/`
3. Install S3 Server rpm on all the 3 nodes
   >`$yum install -y --nogpgcheck cortx-s3server`
4. Machine-ID of all 3 VMs
   >`rm -f /etc/machine-id && systemd-machine-id-setup && cat /etc/machine-id`
   * This will ensure uniqueness of machine-id. else just 'cat' is sufficient  
5. FQDN of all 3 VMs
   >`$hostname`
6. Cluster-ID
   >Note down cluster-id from file: `/opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml`.
   * uniqueness of FQDN is assumed
7. Openldap credentials. Execute below commands on any of the 3 VMs
   1. `$s3cipher generate_key --const_key 'cortx'`
   2. `$s3cipher encrypt --data "**any-string-of-your-choice as LDAP root secret key**" --key '**output of 7(i) step**'`
   3. `$s3cipher encrypt --data "**any-string-of-your-choice as SGIAM secret key**" --key '**output of 7(i) step**'`
8. Update following confstore config template files on all 3 VMs
   1. `/opt/seagate/cortx/s3/conf/s3.config.tmpl.3-node`
       1. Replace TMPL_MACHINE_ID_1 with machine-id of VM-1. Similarly update TMPL_MACHINE_ID_2 and TMPL_MACHINE_ID_3 with respective machine-ids of other 2 VMs
       2. Replace TMPL_CLUSTER_ID with cluster-ID from **step 6**
       3. Replace TMPL_HOSTNAME_1 with FQDN of VM-1. Similarly update TMPL_HOSTNAME_2 and TMPL_HOSTNAME_2 with respective FQDNs of other 2 VMs.
       4. Replace TMPL_ROOT_SECRET_KEY with output of step 7(ii)
       5. Replace TMPL_SGIAM_SECRET_KEY with output of step 7(iii)
   2. `/opt/seagate/cortx/s3/conf/s3.init.tmpl.1-node`
       1. Replace TMPL_MACHINE_ID with machine-id of the current VM.
       2. Replace TMPL_CLUSTER_ID with cluster-ID from **step 6**
       3. Replace TMPL_HOSTNAME with FQDN of current VM.
       4. Replace TMPL_ROOT_SECRET_KEY with output of step 7(ii)
       5. Replace TMPL_SGIAM_SECRET_KEY with output of step 7(iii)
   3. `/opt/seagate/cortx/s3/conf/s3.test.tmpl.1-node`
       1. Replace TMPL_SGIAM_SECRET_KEY with output of step 7(iii)
   4. `/opt/seagate/cortx/s3/conf/s3.reset.tmpl.1-node`
       1. Replace TMPL_SGIAM_SECRET_KEY with output of step 7(iii)
   5. `/opt/seagate/cortx/s3/conf/s3.cleanup.tmpl.1-node`
       1. Replace TMPL_SGIAM_SECRET_KEY with output of step 7(iii)
   * Add/Set **srvnode-1.data.public** as `Public IP` of VM-1 and **srvnode-1.data.private** as `Private IP` of VM-1 in `/etc/hosts` file of VM-1
   * Add/Set **srvnode-2.data.public** as `Public IP` of VM-2 and **srvnode-2.data.private** as `Private IP` of VM-2 in `/etc/hosts` file of VM-2
   * Add/Set **srvnode-3.data.public** as `Public IP` of VM-3 and **srvnode-3.data.private** as `Private IP` of VM-3 in `/etc/hosts` file of VM-3

* If not existing, create /etc/ssl/stx/stx.pem file and copy contents from here : [stx.pem](https://github.com/Seagate/cortx-prvsnr/blob/pre-cortx-1.0/srv/components/misc_pkgs/ssl_certs/files/stx.pem) on all the 3 nodes.
* If found, comment the lines containing "PROFILE=SYSTEM" from /etc/haproxy/haproxy.cfg file on all the 3 nodes
* Follow all the **pre-requisite** steps for [cortx-py-utils](https://github.com/Seagate/cortx-utils/wiki/cortx-py-utils-multi-node-provisioning:-Manual#pre-requisites) on all 3 nodes
* Generate cortx-py-utils config json file (/tmp/cortx-config-new) Refer wiki [cortx-py-utils-multi-node-manual-provisioning](https://github.com/Seagate/cortx-utils/wiki/cortx-py-utils-multi-node-provisioning:-Manual#sample-json-file-representing-confstore-keys) on all 3 nodes.

# S3server Mini Provisioning 
* Follow below steps on all the 3 nodes
### S3:Post_Install
    $/opt/seagate/cortx/utils/bin/utils_setup post_install --config "json:///tmp/cortx-config-new"
    $/opt/seagate/cortx/s3/bin/s3_setup post_install --config "yaml:///opt/seagate/cortx/s3/conf/s3.post_install.tmpl.1-node"
### S3:Prepare
    $/opt/seagate/cortx/utils/bin/utils_setup prepare --config "json:///tmp/cortx-config-new"
    $/opt/seagate/cortx/s3/bin/s3_setup prepare --config "yaml:///opt/seagate/cortx/s3/conf/s3.prepare.tmpl.1-node"
### S3:Config
* All 3rd party services are expected to be run before config stage as per [CORTX Components Mini Provisioning Deliverables](https://seagate-systems.atlassian.net/wiki/spaces/PRIVATECOR/pages/84803862/CORTX+Components+Mini+Provisioner+Deliverables) 
* Use below script to run required 3rd party services
    >`$sh /opt/seagate/cortx/s3/bin/s3prov_start_services.sh haproxy slapd rabbitmq-server rsyslog sshd`
* >`/opt/seagate/cortx/utils/bin/utils_setup config --config "json:///tmp/cortx-config-new"`
* >`$/opt/seagate/cortx/s3/bin/s3_setup config --config "yaml:///opt/seagate/cortx/s3/conf/s3.config.tmpl.3-node"`
### S3:Init
    $/opt/seagate/cortx/utils/bin/utils_setup init --config "json:///tmp/cortx-config-new"
    $/opt/seagate/cortx/s3/bin/s3_setup init --config "yaml:///opt/seagate/cortx/s3/conf/s3.init.tmpl.1-node.sample"

# Validation
1. Install s3iamcli on all the 3 nodes
    >
    >$yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/uploads/centos/centos-7.8.2003/s3server_uploads/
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

# Optional Test and Teardown (Mini-Provisioning) steps (To be run all 3 nodes)
### S3:Test
   1. Install test RPM if not already installed
   2. $/opt/seagate/cortx/s3/bin/s3_setup test --config "yaml:///opt/seagate/cortx/s3/conf/s3.test.tmpl.1-node" --plan "test_plan"
### S3:Reset
   >$/opt/seagate/cortx/s3/bin/s3_setup reset --config "yaml:///opt/seagate/cortx/s3/conf/s3.reset.tmpl.1-node"
### S3:Cleanup
   >$/opt/seagate/cortx/s3/bin/s3_setup cleanup --config "yaml:///opt/seagate/cortx/s3/conf/s3.cleanup.tmpl.1-node"
   
