# Redis Network Asynchronization Feature Guide

<!-- md-trans-meta sourceCommit=9e87a717ce572d8cb767b4d736aa84b7310009a6 translatedAt=2026-11-19T07:46:31.794Z pushedAt=2026-11-24T07:33:56.992Z nl=2 -->

This document describes the Redis network asynchronization feature. The feature implements the Kunpeng Redis Asynchronous I/O (KRAIO) algorithm in open-source Redis via patch files and the KRAIO library, and configures the KRAIO affinity kernel to enable non-blocking execution of Redis services for higher throughput. This document is intended for users who deploy Redis and verify Redis performance on new Kunpeng 920 processor models or Kunpeng 950 processors running the openEuler OS.

## Feature Description<a name="EN-US_TOPIC_0000002518399378"></a>

This document describes how to enable the Redis network asynchronization feature and test its performance on new Kunpeng 920 processor models and Kunpeng 950 processors running the openEuler OS.

KRAIO is a batch asynchronous I/O algorithm developed by Kunpeng. The Redis network asynchronization feature enhances performance by offloading network I/O operations to KRAIO for asynchronous batch processing. This reduces system calls and context switching, enabling non-blocking Redis operations and improving throughput. When the submission queue polling (sqpoll) mode is enabled, KRAIO utilizes a dedicated kernel thread to automatically handle network I/O events, eliminating the need for system calls during I/O operations.

The Redis network asynchronization feature implements the KRAIO algorithm via patch files and the KRAIO library to enhance the open-source Redis database. It configures the KRAIO affinity kernel and utilizes the innovative batch asynchronous I/O algorithm for improved performance.

## Setting Up the Environment and Networking<a name="EN-US_TOPIC_0000002549759227"></a>

### Environment Requirements<a name="EN-US_TOPIC_0000002518239452"></a>

This document provides guidance based on the Kunpeng server and openEuler OS. Before performing operations, ensure that your hardware and software meet the requirements.

**Table 1** Hardware requirements<a id="hardware-requirements"></a>

| Item  | Specification                  |
| --- | ------------------- |
| CPU | New Kunpeng 920 processor model or Kunpeng 950 processor |
| NIC  | 2 × 25GE NIC           |

**Table 2** OS and software requirements<a id="os-and-software-requirements"></a>

| Item  | Version  | How to Obtain  |
| ------| ----- | -------- |
| OS        | openEuler 22.03 LTS SP4                              | [openEuler 22.03 LTS SP4 archive download page](https://www.openeuler.org/en/download/archive/detail/?version=openEuler%252022.03%2520LTS%2520SP4)                                                                                                |
| Container | openEuler-docker.aarch64.tar.xz| [openEuler-docker.aarch64.tar.xz](https://dl-cdn.openeuler.openatom.cn/openEuler-22.03-LTS-SP4/docker_img/aarch64/openEuler-docker.aarch64.tar.xz)    |
| Redis| 6.0.20  | [redis-6.0.20.tar.gz](https://download.redis.io/releases/redis-6.0.20.tar.gz)  |
| Redis | 7.0.15 | [redis-7.0.15.tar.gz](https://download.redis.io/releases/redis-7.0.15.tar.gz)|
| KRAIO affinity kernel   | kernel-5.10.0-275.0.0.178.oe2203sp4.aarch64.rpm or later | Click the [`Packages` directory of the openEuler 22.03 LTS SP4 update repository](https://repo.openeuler.org/openEuler-22.03-LTS-SP4/update/aarch64/Packages/), search for `kernel-5.10.0` on the page, and download the latest kernel version. The kernel file name is in the format of `kernel-5.10.0-xxx.0.0.xxx.oe2203sp4.aarch64.rpm`, where a larger `xxx` indicates a later version. |
| KRAIO patch | 0001-adapt-iouring.patch                  | Only adapts to Redis 6.0.20.<br>[`0001-adapt-iouring.patch` source file for Redis 6.0.20](https://gitcode.com/boostkit/Redis/blob/master/src/Redis-6.0.20/feature-patches/0001-adapt-iouring.patch)                                                                                                  |
| KRAIO patch | 0001-adapt-iouring.patch                    | Only adapts to Redis 7.0.15.<br>[`0001-adapt-iouring.patch` source file for Redis 7.0.15](https://gitcode.com/boostkit/Redis/blob/master/src/Redis-7.0.15/feature-patches/0001-adapt-iouring.patch)  |
| KRAIO library  | libkraio.so and kraio.h| Adapts to Redis 7.0.15 and Redis 6.0.20.<br>[`kraio.zip` containing `libkraio.so` and `kraio.h` of the KRAIO library](https://gitcode.com/boostkit/Redis/releases/download/BoostDB_Redis_2026630_with_kraio/kraio.zip)|

> ![](public_sys-resources/icon-note.gif) **NOTE:**
>
> - This document verifies Redis performance optimization in a Docker-based environment with bond4 and IPVLAN configurations.
> - This document uses Redis 7.0.15 as an example to describe how to install and enable this feature, as well as how to test its functions and performance. For Redis 6.0.20, you may follow the same instructions, but be sure to update the version number accordingly in all commands.
> - If the OS uses the openEuler kernel, kernel-5.10.0-275.0.0.178 or later is required. If this requirement is not met, you need to apply targeted patches for features such as affinity and timer wakeup, as well as bugfix patches.
> - If the OS uses a non-openEuler kernel, the kernel version must be 5.10 or later, and you need to apply targeted patches for features such as affinity and timer wakeup, as well as bugfix patches.

### Replacing the Affinity Kernel<a name="EN-US_TOPIC_0000002549759231"></a>

The network asynchronization feature requires a specific kernel version. Therefore, you need to install an OS kernel compatible with this feature in advance. After the kernel is installed, you can use the OS GRUB tool to change the default kernel boot entry, or use the iBMC remote management interface to replace the default kernel with the kernel that supports the feature.

**Using the CLI<a name="section9307191317373"></a>**

1. Refer to [Table 2](#os-and-software-requirements) to download the KRAIO affinity kernel RPM package to the target environment. In the directory where the affinity kernel is located, run the following command to install it:

   ```bash
   rpm -ivh kernel-5.10.0-275.0.0.178.oe2203sp4.aarch64.rpm --force
   ```

2. Check the installed kernel and find the index of the KRAIO affinity kernel. Assume that the index is 0.

   ```bash
   grubby --info=ALL | egrep -i 'index|title'
   ```

3. Replace the default kernel boot entry with the index number 0 of the KRAIO affinity kernel.

   ```bash
   grubby --set-default-index=0
   ```

4. Check and confirm that the default kernel has been replaced with the KRAIO affinity kernel.

   ```bash
   grubby --default-kernel 
   ```

   ![Screenshot of the terminal output after running grubby --default-kernel, showing that the current default boot kernel is the KRAIO affinity kernel](figures/en-us_image_0000002518399390.png)
5. Reboot the server.

   ```bash
   reboot
   ```

**Using the iBMC<a name="section1987503243710"></a>**

1. Download the KRAIO affinity kernel RPM package to the target environment and run the following command in the affinity kernel directory:

   ```bash
   rpm -ivh kernel-5.10.0-275.0.0.178.oe2203sp4.aarch64.rpm --force
   ```

2. Log in to the iBMC.

   ![Login page of the iBMC server management platform, where you need to enter the iBMC management IP address in the address bar and then enter the username and password to log in](figures/en-us_image_0000002549879237.png)
3. Open the virtual console.

   ![Virtual console (KVM) entry under the iBMC remote control menu; click this entry to open the remote desktop ](figures/en-us_image_0000002549879235.png)
4. Forcibly restart the server.

   ![Forced restart (power off and power on) button and confirmation dialog box on the iBMC power control page](figures/en-us_image_0000002549759237.png)
5. Select the KRAIO affinity kernel and wait until the restart is complete.

   ![Screenshot of the virtual console startup screen (GRUB menu) showing the KRAIO affinity kernel entry selected and waiting for restart to complete](figures/en-us_image_0000002518239466.png)

### (Optional) Configuring Bond4<a name="EN-US_TOPIC_0000002518239448"></a>

If you need to set up a Docker-based environment with bond4 and IPVLAN configurations, configure bond4 as instructed in this section. Otherwise, skip this section.

Bond4 refers to mode 4 in network interface bonding, technically designated as IEEE 802.3ad Link Aggregation Control Protocol (LACP). This configuration enhances bandwidth capacity and ensures redundancy by aggregating multiple physical network interfaces into a single logical interface.

Implementing bond4 requires coordinated configuration on both the server and network switch, with prerequisite knowledge of the physical ports of the switch corresponding to the two NICs of the server designated for bonding, and the switch IP address.

**Configuring Dynamic LACP on the Switch<a name="section673713294454"></a>**

1. Log in to the switch.
2. Check all available physical ports on the switch.

   ```bash
   display interface brief
   ```

   ![Screenshot of the switch output after running display interface brief, showing that ports 25GE 1/0/33 and 1/0/34 are up and not in an Eth-Trunk](figures/en-us_image_0000002518399386.png)

   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > As shown in the preceding figure, the switch ports corresponding to the two NICs (`eth1` and `eth2`) used to form a bond4 group on the server are in the `up` state and not part of any Eth-Trunk group. The following uses ports `25GE 1/0/33` and `25GE 1/0/34` as an example to demonstrate bond4 configuration.
3. Create an Eth-Trunk 12 group and add `25GE 1/0/33` and `25GE 1/0/34` to the group.

   ```bash
   system-view 
   interface Eth-Trunk 12 
   mode lacp-dynamic 
   trunkport 25GE 1/0/33 
   trunkport 25GE 1/0/34 
   commit 
   quit 
     
   interface 25GE 1/0/33 
   eth-trunk 12 
   commit 
   quit 
     
   interface 25GE 1/0/34 
   eth-trunk 12 
   commit 
   quit
   ```

   ![Screenshot of the command-line output when configuring Eth-Trunk 12 on the switch, showing the result of adding trunk ports and member interfaces to the aggregation group](figures/en-us_image_0000002518239464.png)

**Configuring the Server<a name="section10576182552614"></a>**

To configure NICs `eth1` and `eth2` as a bond4 interface, log in to the server and follow the steps below.

1. Log in to the server.
2. Disable network connectivity for `eth1` and `eth2`.

   ```bash
   nmcli con down eth1 
   nmcli con down eth2
   ```

3. Back up the `/etc/sysconfig/network-scripts/ifcfg-eth1` and `/etc/sysconfig/network-scripts/ifcfg-eth2` configuration files for `eth1` and `eth2`, and delete the original files.

   ```bash
   cd /etc/sysconfig/network-scripts 
   cp ifcfg-eth1 ifcfg-eth1.bak 
   cp ifcfg-eth2 ifcfg-eth2.bak
   rm -rf ifcfg-eth1
   rm -rf ifcfg-eth2
   ```

4. Create an 802.3ad-compliant bond4 interface using `eth1` and `eth2`.

   ```bash
   nmcli con add type bond con-name bond4 ifname bond4 mode 802.3ad 
   nmcli con add type bond-slave ifname eth1 master bond4 
   nmcli con add type bond-slave ifname eth2 master bond4 
   nmcli con up bond-slave-eth1 
   nmcli con up bond-slave-eth2 
   nmcli con up bond4
   ```

5. Modify the bond4 interface configuration file.

   ```bash
   vi /etc/sysconfig/network-scripts/ifcfg-bond4
   ```

   Add an IP address and change `BOOTPROTO=dhcp` to `BOOTPROTO=none`.

   ```txt
   IPADDR=192.168.xx.xx 
   NETMASK=255.255.255.0 
   BOOTPROTO=none
   ```

   ![Screenshot of the ifcfg-bond4 configuration file editing interface, showing that IPADDR and NETMASK are added and BOOTPROTO is changed to none](figures/en-us_image_0000002518239460.png)
6. Restart the network service and bond4 interface.

   ```bash
   service NetworkManager restart 
   nmcli con down bond4 
   nmcli con up bond4
   ```

7. Check network information about the bond4 interface.

   ```bash
   ip a | grep -C 5 bond4  
   ip a
   ```

   ![Screenshot of the address and status output of the bond4 NIC after running the ip a command, showing that bond4 has obtained the configured IP address](figures/en-us_image_0000002518399384.png)
8. Check the bond4 interface status.

   ```bash
   cat /proc/net/bonding/bond4
   ```

   ![Screenshot of the /proc/net/bonding/bond4 file content, showing that Bonding Mode is 802.3ad Dynamic link aggregation and MII Status is up](figures/en-us_image_0000002549879231.png)

   The bond4 configuration is correct if the following conditions are met:
   - `Bonding Mode` is `IEEE 802.3ad Dynamic link aggregation`.
   - `MII Status` is `up`.
   - The servers use the bond4 IP address and can connect to each other.

**Checking the Bond4 Configuration on the Switch<a name="section143079151714"></a>**

Following successful server-side bond4 setup, verify the `Eth-Trunk 12` configuration on the switch.

```bash
display eth-trunk 12
```

![Screenshot of the switch output after running display eth-trunk 12, showing that Working Mode is Dynamic, Operating Status is up, and the number of up ports is 2](figures/en-us_image_0000002518239462.png)

The bond4 configuration is correct if the following conditions are met:

- `Working Mode` is `Dynamic`.
- `Operating Status` is `up`.
- `Number Of Up Ports In Trunk` is `2`, and the command output contains information about `25GE1/0/33` and `25GE1/0/34`.

### (Optional) Creating an IPVLAN<a name="EN-US_TOPIC_0000002549759229" id="optional-creating-an-ipvlan"></a>

If you need to set up a Docker-based environment with bond4 and IPVLAN configurations, create an IPVLAN as instructed in this section. Otherwise, skip this section.

IPVLAN is a Linux networking driver that enables multiple logical interfaces to share a single physical network interface with minimal overhead. This architecture reduces MAC address conflicts in large-scale deployments and lowers switch resource consumption by minimizing MAC table entries.

**Common Commands<a name="title343mcpsimp"></a>**

- Check the Docker version.

  ```bash
  docker --version
  ```

- Load an image.

  ```bash
  docker load -i openEuler-docker.aarch64.tar.xz
  ```

- View loaded images.

  ```bash
  docker images
  ```

  ![Screenshot of the image list output after running the docker images command, showing that the openEuler-docker image and its version tag have been loaded successfully](figures/en-us_image_0000002549759233.png)
- View running Docker containers.

  ```bash
  docker ps
  ```

- View all containers, including stopped ones.

  ```bash
  docker ps -a
  ```

- Stop a container.

  ```bash
  docker stop <container_ID>
  ```

- Remove a container.

  ```bash
  docker rm  (-f) <container_ID>
  ```

- View container networks.

  ```bash
  docker network ls
  ```

  ![Screenshot of the network list output after running docker network ls, showing the newly created ipvlan_network and its driver type as ipvlan](figures/en-us_image_0000002549879233.png)

**Creating a Docker IPVLAN<a name="title363mcpsimp"></a>**

1. Check whether the loaded kernel modules contain the IPVLAN module.

   ```bash
   lsmod | grep ipvlan
   ```

   If no command output is displayed, load the IPVLAN kernel module.

   ```bash
   sudo modprobe ipvlan
   ```

2. If the Docker service is not started after the environment is restarted, restart the Docker service. Otherwise, skip this step.

   ```bash
   sudo systemctl restart docker
   ```

3. Create a Docker IPVLAN network. The following are examples of the configuration commands. Change the parameters according to the actual situation. For details, see [Table 3](#parameter-description).

   ```bash
   docker network create -d ipvlan \
    --subnet=192.168.***.0/24 \
    --ip-range=192.168.***.128/25 \
    --gateway=192.168.***.1 \
    -o ipvlan_mode=l2 \
    -o parent=bond4 ipvlan_network
   ```

   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > This operation needs to be performed each time the environment is restarted.  
   
**Table 3** Parameter description<a id="parameter-description"></a>

| Parameter           | Description                                  | Value                                                                                             |
| ------------ | ----------------------------------- | ---------------------------------------------------------------------------------------------- |
| subnet       | Indicates the subnet.                                  | Change the value of this parameter to the network segment of the environment. The network segment must be the same as that of the NIC IP address.                                                              |
| ip-range     | Indicates the range of IP addresses allocated by Docker to containers.                  | In the preceding example, the start IP address of Docker containers is <code>192.168.\*\*\*.128</code>. If this line is deleted, the start IP address of Docker containers is <code>192.168.\*\*\*.2</code> by default. |
| gateway      | Indicates the gateway.                                  | Change the value of this parameter to the network segment of the environment. The network segment must be the same as that of the NIC IP address.                                                              |
| ipvlan\_mode | Indicates the IPVLAN mode.                            | `l2`                                                                                             |
| parent       | Indicates the name of the network device that functions as the parent interface, which is usually a logical interface that aggregates multiple physical NICs. | Set <code>parent</code> to the name of the network device, which can be a bond4 NIC or a single NIC, for example, <code>enp24s0f0np0 ipvlan_network</code>. The network name is <code>ipvlan_network</code>.            |

![Screenshot of the output after restarting the Docker service to view the IPVLAN network and container NIC, which is used to confirm that the Docker service has started after the environment restart](figures/en-us_image_0000002506216367.png)

### (Optional) Creating Docker Containers<a name="EN-US_TOPIC_0000002549879223"></a>

If you need to set up a Docker-based environment, create Docker containers as instructed in this section. Otherwise, skip this section.

This document uses four instances in a Docker-based environment with bond4 and IPVLAN configurations for testing and verification. Create four Docker containers with the following specifications: 2 CPU cores and 10 GB memory, with one container allocated per NUMA node. Create Docker containers based on the actual number of instances.

1. Install Docker as instructed in [Docker Installation Guide](https://www.hikunpeng.com/document/detail/en/kunpengcpfs/ecosystemEnable/Docker/kunpengdocker_03_0001.html).
2. Create Docker containers.

   ```bash
   docker run --cpus=2 --cpuset-cpus=0-79 --cpuset-mems=0 -m 10g --net=ipvlan_network --cap-add CAP_SYS_ADMIN \ 
   --privileged=true -itd --name redis-docker-ipvlan-numa0-1 \ 
   -v /home:/home -v /usr:/usr -v /mnt:/mnt -v /lib/modules:/lib/modules -v /data:/data -v /etc:/etc \ 
   openeuler-22.03-lts-sp4 /bin/bash 
     
   docker run --cpus=2 --cpuset-cpus=80-159 --cpuset-mems=1 -m 10g --net=ipvlan_network --cap-add CAP_SYS_ADMIN \ 
   --privileged=true -itd --name redis-docker-ipvlan-numa1-1 \ 
   -v /home:/home -v /usr:/usr -v /mnt:/mnt -v /lib/modules:/lib/modules -v /data:/data -v /etc:/etc \ 
   openeuler-22.03-lts-sp4 /bin/bash 
     
   docker run --cpus=2 --cpuset-cpus=160-239 --cpuset-mems=2 -m 10g --net=ipvlan_network --cap-add CAP_SYS_ADMIN \ 
   --privileged=true -itd --name redis-docker-ipvlan-numa2-1 \ 
   -v /home:/home -v /usr:/usr -v /mnt:/mnt -v /lib/modules:/lib/modules -v /data:/data -v /etc:/etc \ 
   openeuler-22.03-lts-sp4 /bin/bash 
     
   docker run --cpus=2 --cpuset-cpus=240-319 --cpuset-mems=3 -m 10g --net=ipvlan_network --cap-add CAP_SYS_ADMIN \ 
   --privileged=true -itd --name redis-docker-ipvlan-numa3-1 \ 
   -v /home:/home -v /usr:/usr -v /mnt:/mnt -v /lib/modules:/lib/modules -v /data:/data -v /etc:/etc \ 
   openeuler-22.03-lts-sp4 /bin/bash
   ```

   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > Container creation parameters:
   >
   > - `cpus`: number of CPU cores used by a container. In this document, two cores are used for testing.
   > - `cpuset-cpus`: core ID range on each NUMA node. For example, each NUMA node of the test machine in this document has 80 cores. A Redis instance is created on each NUMA node.
   > - `cpuset-mems`: NUMA node where container running memory is located. In this document, the running memory is located in the NUMA node where the CPU is running.
   > - `m`: maximum memory size used by the container. The value is 10 GB in this document.
   > - `net`: container network type. In this document, an IPVLAN is used. For details, see [(Optional) Creating an IPVLAN](#optional-creating-an-ipvlan). If the networking environment is not IPVLAN, change the value based on the site requirements.

## Compiling and Enabling the Feature<a name="EN-US_TOPIC_0000002518239458"></a>

To enable the network asynchronization feature on Redis, install the related dependency libraries, compile the SO file, and apply the patch. This section uses Redis 7.0.15 as an example.

1. Download the required dependencies.

   ```bash
   yum -y install wget git vim tar make gcc gcc-c++ libatomic texinfo libtool
   ```

2. Install the liburing.a library.

   ```bash
   git clone https://atomgit.com/src-openeuler/liburing.git
   cd liburing
   tar -xjf liburing-2.14.tar.bz2
   cd liburing-2.14
   make -j
   make install libdir=/usr/lib64
   ```

3. Install the libconfig library.

   ```bash
   git clone https://atomgit.com/src-openeuler/libconfig.git
   cd libconfig
   tar -zxvf v1.8.2.tar.gz
   cd libconfig-1.8.2
   autoreconf --install --force
   ./configure --prefix=/usr/local
   make -j
   make install
   cp /usr/local/lib/libconfig.so.15 /usr/lib64
   ```

4. See [Table 2](#os-and-software-requirements) to download the patch package for the network asynchronization feature that matches Redis 7.0.15.
5. See [Table 2](#os-and-software-requirements) to download the KRAIO library and decompress it.
6. Create a `/etc/kraio` folder and copy the `kraio.conf` file in `kraio` to `/etc/kraio`.

   ```bash
   cd kraio
   mkdir /etc/kraio 
   cp conf/kraio.conf /etc/kraio
   ```

7. Place the downloaded SO file and `kraio.h` file in the corresponding paths and configure environment variables.

   ```bash
   cp ./libkraio/libkraio.so /usr/lib64 
   cp ./include/kraio.h /usr/include
   export PATH=/usr/local/include:$PATH 
   export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/usr/lib64:/usr/lib
   ```

8. Move `src/Redis-7.0.15/feature-patches/0001-adapt-iouring.patch` in `Redis` to the Redis source code directory, and apply the patch.
   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > Redis 7.0.15 is used as an example. For Redis 6.0.20, move the `0001-adapt-iouring.patch` file to the Redis source code directory and then apply the patch. In the subsequent operations, replace the version numbers in commands.

   ```bash
   git clone https://gitcode.com/boostkit/Redis.git
   cd Redis
   cp src/Redis-7.0.15/feature-patches/0001-adapt-iouring.patch path/redis-7.0.15/
   cd path/redis-7.0.15
   patch -p1 < 0001-adapt-iouring.patch
   ```

9. Recompile Redis.

   ```bash
   cd path/redis-7.0.15
   make distclean
   make -j
   ```

10. To enable the poll function, modify the `/etc/kraio/kraio.conf` file.
    1. Go to `/etc/kraio`.

       ```bash
       cd /etc/kraio
       ```

    2. Open the `kraio.conf` file.

       ```bash
       vim kraio.conf
       ```

    3. Press `i` to enter the insert mode and set `epoll=true`.
    4. Press `Esc`, type `:wq!`, and press `Enter` to save the file and exit.
11. During the testing, run the following command on the server. If any `iou-sqp-*` thread is displayed, the feature is successfully enabled.

    ```bash
    top -Hp <redis-server_instance_PID>
    ```

    ![Screenshot of the thread list after running the top -Hp command, where iou-sqp-* threads appear, proving that the network asynchronization feature has been enabled successfully](figures/en-us_image_0000002518239470.png)

## Verifying the Feature<a name="EN-US_TOPIC_0000002549759225"></a>

### Testing Functions (Single-Node System)<a name="EN-US_TOPIC_0000002549879225"></a>

1. On the server, access the four Docker containers, and start a redis-server instance with network asynchronization enabled in each Docker container.

   ```bash
   docker exec -it {container_name} bash 
   ```

   - For Redis 6.0.20:

     ```bash
     cd path/redis-6.0.20
     ./src/redis-server ./redis.conf --bind 0.0.0.0 --port 6379
     ```

   - For Redis 7.0.15:

     ```bash
     cd path/redis-7.0.15
     ./src/redis-server ./redis.conf --bind 0.0.0.0 --port 6379
     ```

2. Go to the Redis directory on the client and prepare the stress test script. You can use the following script and modify parameters as needed.
   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > The client and server can be deployed on the same machine, but the performance will be affected. You are advised to remotely perform the stress test. That is, install Redis 6.0.20 of the standard edition on a remote machine for the test. For details about the installation, see [Redis Porting Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/Redis/kunpengredis_02_0001.html).
   > Modify the following parameters as required:
   >
   > - `REDIS_SERVER_IP_PREFIX` is the IP address network segment.
   > - `redis_server_ip_suffix` is the start IP address suffix.
   > - `instances` is the number of instances. The value `4` is used in this section.
   > - `client` is a parameter of `-c`, indicating the optimal number of concurrent connections. The default value is `200`, which can be changed as required.
   > - `size` is a parameter of `-d`, which is `3` (bytes) by default and can be changed to `256` or other values.

   ```bash
   #!/bin/bash 
    
   REDIS_PATH="xxx1" # Directory where Redis is located
   REDIS_PORT=6379 
   REDIS_SERVER_IP_PREFIX="192.168.xx" 
   redis_server_ip_suffix=128 # Start IP address suffix on the server side 
   instances=4 # Number of instances 
   client=200 # -c parameter 
   size=3  # -d parameter, which defaults to 3 
    
   # Stop the redis-benchmark process and clear the test data logs. 
   pkill redis-benchmark 
   DATA_LOG="xxx2" # Performance data result storage directory
   mkdir -p $DATA_LOG 
    
   # Perform the redis-benchmark stress test on the client. 
   job_ids="" 
   for (( instance=1; instance<=instances; instance++ )); do 
       REDIS_SERVER_IP="${REDIS_SERVER_IP_PREFIX}.${redis_server_ip_suffix}" 
       echo "Running redis-benchmark on ${REDIS_SERVER_IP}:$REDIS_PORT" 
       echo "${REDIS_PATH}/src/redis-benchmark -h ${REDIS_SERVER_IP} -p $REDIS_PORT" 
       ${REDIS_PATH}/src/redis-benchmark -h ${REDIS_SERVER_IP} -p $REDIS_PORT -c $client -d $size -n 10000000 -r 10000000 -t set,get --threads 20 -q >> ${DATA_LOG}/${instances}_c${client}_d${size}_${REDIS_SERVER_IP}_${REDIS_PORT}.log & 
       job_ids="$job_ids $!" 
       ((redis_server_ip_suffix++)) 
   done 
    
   # Wait for redis-benchmark to complete. 
   echo "Waiting for the $instances jobs: SET, GET" 
   wait $job_ids
   ```

3. Run the stress test script to perform the redis-benchmark test on the four instances simultaneously.

   The performance test results are recorded in the `DATA_LOG` directory. Run the `cat ./*` command to view the results. The average performance of the four instances is the four-instance performance.

   If no error is reported, the function verification is successful.

### Testing Functions (Primary/Secondary Replication Mode)<a name="EN-US_TOPIC_0000002549879229"></a>

1. Start a Docker container in the server environment and deploy the container in primary/secondary replication mode as instructed in [Redis Deployment Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/Redis/kunpengredis_04_0001.html).
2. Start redis-benchmark on the client to perform the test. Replace `$HOST` in the command with the IP address of the server, `$PORT` with the port number of the primary Redis, and `redis-benchmark` with the actual path.

   ```bash
   redis-path/src/redis-benchmark -h $HOST -p $PORT -c 200 -n 10000000 -r 10000000 -t set,get --threads 20
   ```

   If no error is reported and the primary Redis does not exit abnormally, the function verification is successful.

### Testing Performance<a name="EN-US_TOPIC_0000002549879221"></a>

#### Non-Local Loopback Stress Test Scenario<a name="EN-US_TOPIC_0000002600000011"></a>

This section describes how to prepare for and perform a performance stress test in the existing environment, including basic environment configuration, service instance startup, stress test script preparation and execution, and optional cleanup operations after the test is complete.

1. Run the following commands on the server to configure the basic environment.

   ```bash
   systemctl stop firewalld.service
   systemctl disable firewalld.service
   sed -i 's/SELINUX=enforcing/SELINUX=disabled/g' /etc/sysconfig/selinux
   setenforce 0
   systemctl stop irqbalance.service
   systemctl disable irqbalance.service
   swapoff -a
   systemctl start irqbalance
   ```

2. Set firewalld to clear kernel modules when it exits.

   ```bash
   sed -i "s/CleanupModulesOnExit=no/CleanupModulesOnExit=yes/g" /etc/firewalld/*.conf
   ```

3. Restart the firewalld service.

   ```bash
   systemctl restart firewalld
   ```

4. Stop the firewalld service.

   ```bash
   systemctl stop firewalld
   ```

5. <a id="li324mcpsimp"></a>On the server, access the four Docker containers, and start a redis-server instance with network asynchronization enabled in each Docker container.
   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > For Redis 6.0.20, replace the directory in the command in [step 5](#li324mcpsimp) with the directory of Redis 6.0.20. Other operations are the same as those of Redis 7.0.15.

   ```bash
   docker exec -it {container_name} bash 
   cd path/redis-7.0.15 
   ./src/redis-server ./redis.conf --bind 0.0.0.0 --port 6379
   ```

6. Go to the Redis directory on the client and prepare the stress test script. You can use the following script and modify parameters as needed.
   > ![](public_sys-resources/icon-note.gif) **NOTE:**
   > The client and server can be deployed on the same machine, but the performance will be affected. You are advised to remotely perform the stress test. That is, install Redis 7.0.15 of the standard edition on a remote machine for the test. For details about the installation, see [Redis Porting Guide](https://www.hikunpeng.com/document/detail/en/kunpengdbs/ecosystemEnable/Redis/kunpengredis_02_0001.html).
   > Modify the following parameters as required:
   >
   > - `REDIS_SERVER_IP_PREFIX` is the IP address network segment.
   > - `redis_server_ip_suffix` is the start IP address suffix.
   > - `instances` is the number of instances.
   > - `client` is a parameter of `-c`, indicating the optimal number of concurrent connections.
   > - `size` is a parameter of `-d`, which is `3` (bytes) by default and can be changed to `256` or other values.

   ```bash
   #!/bin/bash 
    
   REDIS_PATH="xxx1" # Directory where Redis is located
   REDIS_PORT=6379 
   REDIS_SERVER_IP_PREFIX="192.168.xx" 
   redis_server_ip_suffix=128 # Start IP address suffix on the server side 
   instances=4 # Number of instances 
   client=200 # -c parameter 
   size=3  # -d parameter, which defaults to 3 
    
   # Stop the redis-benchmark process and clear the test data logs. 
   pkill redis-benchmark 
   DATA_LOG="xxx2" # Performance data result storage directory
   mkdir -p $DATA_LOG 
    
   # Perform the redis-benchmark stress test on the client. 
   job_ids="" 
   for (( instance=1; instance<=instances; instance++ )); do 
       REDIS_SERVER_IP="${REDIS_SERVER_IP_PREFIX}.${redis_server_ip_suffix}" 
       echo "Running redis-benchmark on ${REDIS_SERVER_IP}:$REDIS_PORT" 
       echo "${REDIS_PATH}/src/redis-benchmark -h ${REDIS_SERVER_IP} -p $REDIS_PORT" 
       ${REDIS_PATH}/src/redis-benchmark -h ${REDIS_SERVER_IP} -p $REDIS_PORT -c $client -d $size -n 10000000 -r 10000000 -t set,get --threads 20 -q >> ${DATA_LOG}/${instances}_c${client}_d${size}_${REDIS_SERVER_IP}_${REDIS_PORT}.log & 
       job_ids="$job_ids $!" 
       ((redis_server_ip_suffix++)) 
   done 
    
   # Wait for redis-benchmark to complete. 
   echo "Waiting for the $instances jobs: SET, GET" 
   wait $job_ids
   ```

7. Run the stress test script to perform the redis-benchmark test on the four instances simultaneously.

   The performance test results are recorded in the `DATA_LOG` directory. Run the `cat ./*` command to view the results. The average performance of the four instances is the four-instance performance.
8. After all tests are complete, cancel bond4 configuration as instructed in [(Optional) Canceling Bond4 Configuration](#EN-US_TOPIC_0000002518399380).

#### Local Loopback Stress Test Scenario<a name="EN-US_TOPIC_0000002600000010"></a>

Test environment:

- Hardware: Kunpeng 950 processor
- Kernel: Debian 5.15.152
- Redis: 7.0.15

Test the performance of a single Redis instance in the local loopback cross-NUMA scenario. For example, set the server (redis-server) to NUMA node 1 and the client (redis-benchmark) to NUMA node 3.

Command for starting the server:

```bash
numactl --cpunodebind=$numa_code redis-server --maxmemory 8G --maxmemory-policy allkeys-lru --port $port --protected-mode no --appendonly no --save ""
```

Command for performing a stress test on the client:

```bash
numactl --cpunodebind=$numa_code redis-benchmark -h 127.0.0.1 -p $port -P 1 -c $client -d 3 -n 10000000 -r 10000000 -t set,get --threads 20 -q
```

#### Performance Testing of Zero-Copy Optimization for Redis Large-Packet Scenarios

The test environment consists of Redis 7.0.15, a 100GE NIC, and a 2U8G server container. First complete the KRAIO installation and enablement described earlier, and verify that the client can access the server container's IP address. The following tests are intended only for isolated environments and must not be run against production instances.

The default value of `zero_copy` in `/etc/kraio/kraio.conf` is `1`. The baseline is set to `0`, and the optimization test is set to `1`. After each modification, the old Redis instance must be stopped and then restarted for the configuration to take effect. The two groups of tests must keep the server, client, CPU binding, data size, and concurrency conditions consistent.

1. In the server container, edit the configuration, set `zero_copy` to `0`, and then start the baseline instance. CPU 94 and 95 are only examples. Replace them according to the actual available CPUs of the container.

   ```bash
   vi /etc/kraio/kraio.conf
   # Modify the existing zero_copy configuration item to 0 and save it.
   cd redis-7.0.15
   LD_LIBRARY_PATH=/usr/lib64 taskset -c 94,95 src/redis-server redis.conf --save ""
   ```

2. On another terminal of the server, execute SET to prepare data. This step is not counted in the GET performance statistics.

   ```bash
   cd redis-7.0.15
   src/redis-benchmark -h 127.0.0.1 -p 6379 -d 256000 -n 3000000 -r 10000 -t set
   ```

3. On two remote clients, execute the GET test simultaneously. Replace the server container IP address with the actual address, and record the throughput respectively.

   ```bash
   cd redis-7.0.15
   src/redis-benchmark -h <server_container_IP_address> -p 6379 -c 500 -n 10000000 -r 10000 -t get --threads 20
   ```

4. Wait for the test to complete, and stop the test instance on another terminal of the server. If authentication is configured, add the corresponding authentication parameters.

   ```bash
   src/redis-cli -h 127.0.0.1 -p 6379 shutdown nosave
   ```

5. Change `zero_copy` to `1`, restart the instance, and repeat step 2 and step 3. Perform multiple rounds of tests for the baseline and optimization configurations respectively, and compare the multi-round average of the sum of the throughput on the two clients. The improvement ratio is calculated as `(Optimized average throughput – Baseline average throughput)/Baseline average throughput × 100%`.

The commands above only validate the GET workload. SET is used solely to preload data, so no conclusion about SET performance improvement can be drawn from these results. This documentation revision did not include a new run on actual hardware. The performance gains in the target environment should be determined by retesting under the same workload.

If the results are unstable, check for network packet capture jobs and other sources of interference. Stop non-essential tasks only after confirming that doing so will not affect the business and after obtaining approval, and then retest under the same conditions. Modifying the NetworkManager management policy or restarting network services may disrupt connectivity. Such changes should be evaluated separately in an isolated environment and are not default steps for this test.

## Maintaining the Feature<a name="EN-US_TOPIC_0000002518399374"></a>

### (Optional) Canceling Bond4 Configuration<a id="EN-US_TOPIC_0000002518399380"></a>

After all tests are complete, cancel bond4 configuration and restore the environment.

**Canceling Bond4 Configuration on the Switch<a name="section527765410133"></a>**

1. Log in to the switch.
2. Delete the `eth-trunk 12` interface.

   ```bash
   system-view 
   interface eth-trunk 12 
   undo trunkport 25GE 1/0/33 
   undo trunkport 25GE 1/0/34 
   commit 
   quit 
     
   undo interface eth-trunk 12 
   commit 
   quit
   ```

**Canceling Bond4 Configuration on the Server<a name="section1651045721613"></a>**

1. Log in to the server.
2. Disable the bound connections.

   ```bash
   nmcli con down bond-slave-eth1 
   nmcli con down bond-slave-eth2 
   nmcli con down bond4
   ```

3. Remove physical ports from the bond.

   ```bash
   nmcli con delete bond-slave-eth1 
   nmcli con delete bond-slave-eth2
   ```

4. Delete the bond4 connection.

   ```bash
   nmcli con delete bond4
   ```

5. Restore the backup configuration files of the `eth1` and `eth2` NICs.

   ```bash
   cd /etc/sysconfig/network-scripts 
   mv ifcfg-eth1.bak ifcfg-eth1 
   mv ifcfg-eth2.bak ifcfg-eth2 
   ifup eth1 
   ifup eth2
   ```

## Troubleshooting<a name="EN-US_TOPIC_0000002549759223"></a>

### Message "plugin 'ipvlan' not found" Is Displayed After the Docker IPVLAN Creation Commands Are Executed<a name="EN-US_TOPIC_0000002549879227"></a>

**Symptom<a name="section642124153116"></a>**

After the Docker IPVLAN creation commands are executed, the message "Error response from daemon: plugin 'ipvlan' not found" is displayed.

**Key Process and Cause Analysis<a name="section145813300553"></a>**

IPVLAN is still marked as an experimental function in Docker.

**Conclusion and Solution<a name="section142121051103112"></a>**

1. Open the `daemon.json` file.

   ```bash
   vi /etc/docker/daemon.json
   ```

2. Press `i` to enter the insert mode and modify the field (if the file already contains content, add the following content to the top).

   ```json
   { 
      "experimental": true 
   }
   ```

3. Press `Esc`, type `:wq!`, and press `Enter` to save the file and exit.
4. Restart the Docker service.

   ```bash
   sudo systemctl restart docker
   ```

## FAQs<a name="EN-US_TOPIC_0000002518239456"></a>

**Table 4** Redis network asynchronization FAQs<a id="redis-network-asynchronization-faqs"></a>

| No. | Question                                                                                                            | Answer                                               |
| -- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| 1  | In high-concurrency scenarios where multiple instances (the number of instances is equal to the number of CPUs) run on a Redis server, if the AOF function is enabled for testing, the Redis log outputs "Asynchronous AOF fsync is taking too long (disk is busy?)". | The Redis log indicates that the redis-server is experiencing insufficient drive bandwidth. You can increase the drive bandwidth to resolve the issue. |
| 2  | In high-concurrency scenarios where multiple instances (the number of instances is equal to the number of CPUs) run on a Redis server, the throughput decreases as the number of connections increases during stress tests.                                                             | The <code>htop</code> command output shows that the system bottleneck lies in insufficient NIC queues. You can add NIC queues or NICs to resolve the issue.            |

## Security Check and Hardening<a name="EN-US_TOPIC_0000002518239450"></a>

Address space layout randomization (ASLR) is a security technology against buffer overflow. It randomizes the layout of linear areas such as heap, stack, and shared library mapping to make it difficult for attackers to predict target addresses and directly locate code, thereby preventing overflow attacks.

```bash
echo 2 >/proc/sys/kernel/randomize_va_space
```

![ASLR security hardening operation screenshot: running the echo command in the command line to write 2 to randomize_va_space to enable ASLR](figures/en-us_image_0000002518399388.png)

## Acronyms and Abbreviations<a name="EN-US_TOPIC_0000002518399382"></a>

| **Acronym/Abbreviation** | **Full Spelling**                           |
| ------- | ---------------------------------- |
| KRAIO   | Kunpeng Redis Asynchronous I/O     |
| LACP    | Link Aggregation Control Protocol  |
| AE      | asynchronous event                 |
| ASLR    | address space layout randomization |

## Change History

| Version | Date | Description |
| --- | --- | --- |
| 01 | 2026-12-30 | This is the first official release. |
