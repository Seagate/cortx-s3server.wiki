# Pre-Requisites
* Follow **Pre-Requisites** section on all the 3 nodes, available [here](https://github.com/Seagate/cortx-s3server/wiki/S3server-provisioning-on-3-node-VM-cluster-setup:-Manual)
### Sample confstore config file (JSON):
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
          "public_ip": "127.0.0.1",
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
          "public_ip": "127.0.0.1",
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
          "public_ip": "127.0.0.1",
          "private_ip": "192.168.51.43",
          "roaming_ip": "127.0.0.1"
        }
      }
    }
  }
}`