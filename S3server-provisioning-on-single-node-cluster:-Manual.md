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

## Confstore keys accessed by s3server provisioning
1. cluster>cluster_id
2. cluster>env_type
3. cluster>server_nodes
4. cluster>{server_node}>hostname
5. cluster>{server_node}>network>data>public_ip
6. cluster>{server_node}>network>data>provate_ip
7. cluster>{server_node}>s3_instances
8. openldap>root>secret
9. openldap>sgiam>secret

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
  "haproxy": {
    "backend": {
      "s3authserver": {
        "ssl_enabled": false
      },
      "s3server": {
        "ssl_enabled": false
      }
    },
    "frontend": {
      "s3authserver": {
        "ssl_enabled": true
      },
      "s3server": {
        "ssl_enabled": true
      }
    },
    "nbproc": 12
  },
  "openldap": {
    "root": {
      "user": "admin",
      "secret": "gAAAAABgDlLHF9PDux-QXGqhODj_FHlQYxDGBQiQhkvKvnCMpok9VcmOotG41pPrGDNPt7a2MHITnSQHhhA58j4LrayOgKVVpQ=="
    },
    "sgiam": {
      "user": "sgiamadmin",
      "secret": "gAAAAABgDlKiFZ9HTnmufHXq0aTxv1NJV23M8el4eAwMjo6Ke4VLCMvo7-dJ0tbEUnB6vLX77vB1HJQXkHCUjC36n8Bc4TMHsg=="
    }
  },
  "cluster": {
    "env_type": "VM",
    "cluster_id": "123e4567-e89b-12d3-a456-426614174000",
    "cluster_ip": "127.0.0.1",
    "dns_servers": [
      "8.8.8.8"
    ],
    "mgmt_vip": "127.0.0.1",
    "server_nodes": {
      "7c4fd75dfedd7662e6a39b0a53274922": "srvnode_1"
    },
    "storage_sets": {
      "storageset_1": [
        "srvnode_1", "srvnode_2", "srvnode_3"
      ],
      "storageset_2": [
        "srvnode_4", "srvnode_5", "srvnode_6"
      ]
    },
    "search_domains": [
      "seagate.com"
    ],
    "srvnode_1": {
      "roles": [
        "primary",
        "openldap_master"
      ],
      "s3_instances": "11",
      "site_id": "DC01",
      "rack_id": "RC01",
      "node_id": "SN01",
      "storage_set_id": "ST01",
      "machine_id": "7c4fd75dfedd7662e6a39b0a53274922",
      "bmc": {
        "ip": "127.0.0.1",
        "secret": "gAAAAABf_olR3fuoopQX3EnCduAjWchcVSRKp19eXI8D817Y0U8jq4ai4EE_7EpR9kwdwaFVe3vf-lPVgsHy5Uf7-ZdDO1CQmA==",
        "user": "root"
      },
      "hostname": "ssc-vm-2135.colo.seagate.com",
      "network": {
        "data": {
          "gateway": "255.255.255.0",
          "interfaces": [
            "eth1",
            "eth2"
          ],
          "netmask": "255.255.255.0",
          "public_ip": "127.0.0.1",
          "private_ip": "192.168.50.246",
          "roaming_ip": "127.0.0.1"
        },
        "mgmt": {
          "gateway": "127.0.0.1",
          "interfaces": [
            "eth0"
          ],
          "netmask": "255.255.255.0",
          "public_ip": "127.0.0.1"
        }
      },
      "storage": {
        "enclosure_id": "enclosure_1",
        "data_devices": [
          "/dev/sde"
        ],
        "metadata_devices": [
          "/dev/sdd"
        ]
      }
    }
  }
}
`
    >
    >
    * Replace correct values of **cluster.network.data.private_ip, cluster.server_nodes, cluster.{server_nodeN}.s3instance_count** and **cluster.{server_nodeN}.hostname** accordingly as per your VM information.

    * "sgiampassword" and "rootdnpassword" above are created using below commands, and added to above confstore config file.

    * Note: please make sure to have same "cluster_id" value in /opt/seagate/cortx/s3/s3backgrounddelete/s3_cluster.yaml and above confstore config file.
    > 
    > $s3cipher --generate_key --const_key openldap
    >
    > $s3cipher --encrypt --data 'IAM password of your choice' --key 'key received from above command'
    >
    > $s3cipher --encrypt --data 'rootdn password of your choice' --key 'key received from above command'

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
    > $yum-config-manager --add-repo https://rpm.releases.hashicorp.com/RHEL/hashicorp.repo
    >
    > $yum -y install consul-1.7.8
    >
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