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
    > yum install openldap-servers openldap-clients

# Install cortx-s3server and cortx-motr packages
### Use appropriate build paths. We have used custom build 319 has been used
1. Add S3 server dependencies repository
    > $yum-config-manager --add-repo=http://cortx-storage.colo.seagate.com/releases/cortx/uploads/centos/centos-7.8.2003/s3server_uploads/
2. Add repository for luster
    > $yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-399/3rd_party/lustre/custom/tcp/
3. Add repository for CORTX
    > yum-config-manager --add-repo http://cortx-storage.colo.seagate.com/releases/cortx/github/integration-custom-ci/release/centos-7.8.2003/custom-build-399/cortx_iso/
4. Install MOTR and S3 Server
    > $yum install -y --nogpgcheck cortx-motr cortx-s3server
5. 