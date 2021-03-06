#####  2021年3月5日

##### k8s 数据包从一个节点的一个POD到另一个节点的一个POD的经过那些设备？虚拟的物理的都算。

简单的说flannel做了三件事情：

1. 数据从源容器中发出后，经由所在主机的docker0虚拟网卡转发到flannel0虚拟网卡，这是个P2P的虚拟网卡，flanneld服务监听在网卡的另外一端。 Flannel也是通过修改Node的路由表实现这个效果的。

2. 源主机的flanneld服务将原本的数据内容UDP封装后根据自己的路由表投递给目的节点的flanneld服务，数据到达以后被解包，然后直接进入目的节点的flannel0虚拟网卡，然后被转发到目的主机的docker0虚拟网卡，最后就像本机容器通信一样由docker0路由到达目标容器。 

3. 使每个结点上的容器分配的地址不冲突。Flannel通过Etcd分配了每个节点可用的IP地址段后，再修改Docker的启动参数。“--bip=X.X.X.X/X”这个参数，它限制了所在节点容器获得的IP范围。

![flannel](https://github.com/freedom-snow/images/raw/main/flannel.png)

##### k8s组件有哪些？

控制节点：kube-apiserver kube-controller-manager kube-scheduler

负载节点：kube-proxy kubelet cni网络插件：flannel calico

##### file存储到ceph的过程

一个file写入到实际的磁盘需要3步：file->object、object->pg、pg->osd

1 File -> object映射

将用户实际写入的文件file，映射为RADOS能够处理的object。本质上就是将文件file按照固定对象大小（默认是4M）进行切片，类似于条带化。
每一个切分后产生的object将获得唯一的oid，即object id。结合上图(oid=ino+ono)中实际分析，ino是文件file的元数据，可以简单理解为该file的唯一id。ono则是由该file切分产生的某个object的序号。而oid就是将这个序号简单加在该file id之后得到的。举例，假设一个id为filename的file被切分成了三个object，则其object序号依次为0、1和2，而最终得到的oid就依次为filename0、filename1和filename2。

2 Object -> PG映射

在文件file在rados底层被分为为一个或多个object之后，就需要将每个object（oid唯一）独立地映射到一个PG（作用是对object的存储进行组织和位置映射，1个pg中包含多个对象）中去。
其计算公式是：
hash(oid) & mask -> pgid
首先是使用Ceph系统指定的一个静态hash函数计算oid的哈希值，将oid映射成为一个近似均匀分布的伪随机值。然后，将这个伪随机值和mask按位相与，得到最终的PG序号（pgid）。根据RADOS的设计，给定PG的总数为m（m应该为2的整数幂），则mask的值为m-1。因此，哈希值计算和按位与操作的整体结果事实上是从所有m个PG中近似均匀地随机选择一个。

3 PG -> OSD映射

将PG映射到数据的实际存储磁盘OSD中。如上图所示，RADOS采用一个名为CRUSH的算法，将pgid代入其中，然后得到一组共n个OSD。
这n个OSD即共同负责存储和维护一个PG中的所有object。这里的n之前也介绍过，由实际环境冗余决定，若副本数为2，则这里的n为2，也就是说pg被复制2份且分别存储到由crush计算得出的2个osd中实现冗余。

File ：file就是用户需要存储或者访问的实际文件。
Ojbect ：object是ceph底层分布式存储系统RADOS所看到的“对象”。File写入到ceph是由object-size(4M)决定客户端实际写入的file被分片多少个rados识别的object对象。
PG：PG的用途是对object的存储进行组织和位置映射。PG（ placement group）是一个放置策略组，它是对象的集合，该集合里的所有对象都具有相同的放置策略；简单点说就是相同PG内的对象都会放到相同的硬盘上； PG是 ceph的核心概念， 服务端数据均衡和恢复的最小粒度就是PG；
OSD ：即客户写入的文件file分成若干个object之后，分配到不同的pg中，然后pg被分配到不同的磁盘上（冗余决定）进行实际存储,osd实际上是对物理磁盘进行管理的一个进程，也被称之为物理磁盘。

##### ceph osd pool pg object关系

Pool是存储对象的逻辑分区，它规定了数据冗余的类型和对应的副本分布策略；支持两种类型：副本（replicated）和 纠删码（ Erasure Code）；目前我们公司内部使用的Pool都是副本类型（3副本）；

PG（ placement group）是一个放置策略组，它是对象的集合，该集合里的所有对象都具有相同的放置策略；简单点说就是相同PG内的对象都会放到相同的硬盘上； PG是 ceph的核心概念， 服务端数据均衡和恢复的最小粒度就是PG；

OSD是负责物理存储的进程，一般配置成和磁盘一一对应，一块磁盘启动一个OSD进程；

这张图形象的描绘了它们之间的关系：

- 一个Pool里有很多PG
- 一个PG里包含一堆对象；一个对象只能属于一个PG；
- PG有主从之分，一个PG分布在不同的OSD上（针对三副本类型）

![opo](https://github.com/freedom-snow/images/raw/main/opo.jpg)

##### pg 和 osd的对应关系，1对多，多对1，还是多对多？

多对多

##### cicd的流程

拉代码（确定分支）→代码校验→单元测试→编译打包→打镜像→推送镜像→推送反馈→下载yaml/chart模板→替换版本项目等参数→将yaml/chart应用到集群→验证发布结果

#### 2021年3月4日

Kubernetes解决了Docker使用中的哪些问题？

1 基于容器的应用部署、维护和滚动升级
2. 网络，建立容器之间的通信子网如隧道、路由等，解决容器的跨节点通信问题。
3. 内置DNS服务和kube-proxy用于服务发现及负载均衡
4. 资源管理，包括容器使用的资源限制，以及将容器调度到对用的集群节点上
5. Docker 也有Volume的概念，但是相对简单，而且目前的支持很有限，Kubernetes对Volume则有着清晰定义和广泛的支持。
6. 对容器运行状态的监控

##### cni网络插件解决了一个什么问题？

打通了POD网络



##### prometheus一条告警怎么触发的？

![alert](https://github.com/freedom-snow/images/raw/main/alert.png)



##### 容器交付流程：

![container](https://github.com/freedom-snow/images/raw/main/container.png)

##### 名词解释：

CRUSH：Controlled Replication Under Scalable Hashing
OSD：Object Storage Device
PG：Placement Group
MDS：Metadata Server
RadowsGW：Reliable Autonomic Distributed Object Storage Gateway
RBD：Rados Block Device
Ceph FS：Ceph File System
COW：Copy On Write

##### kubernetes 1.20版本 cri

![contain](https://github.com/freedom-snow/images/raw/main/contain.png)



##### 自我介绍

面试官：   您好！

​    我叫蔡键鹏，毕业于首都师范大学计算机科学与技术专业。在上一份工作中我主要负责：

1. 参与项目开发前期的评审，根据业务提出可扩展、可监控、可配置的需求。
2. 开发自动化运维脚本、工具，配合监控、日志分析，优化整个运维的流程。
3. 系统线上业务的日常运维工作，故障处理，协助开发定位问题，协助解决。
4. 负责生产环境业务的部署、管理和优化，对业务系统的整体运行情况进行性能分析和风险分析，提出改进方案。
5. 对数据进行备份，集群备份，代码备份，配置文件备份，上传目录备份，数据库备份。

技术栈方面：擅长以kubernetes/docker为中心的生态技术，可以基于k8s进行环境部署、管理、优化和排障。

分布式存储：基于cephrbd、cephfs、radosgateway、minio集群的部署，管理和排障。

自动化运维：擅长基于jenkins的pipline，ansible，gitlab，helm、spinnaker等技术的实现的自动化集成和部署。

监控报警：擅长prometheus、grafana、zabbix部署、配置和优化。

日志收集：擅长ELK、filebeat、kafka、logstash、elasticsearch、kiabana部署、配置和优化。

编程语言：除了shell比较熟，对go语言也有比较全面的了解，go语言基础、http内置包、go语言操作mysql、etcd、nsq、kafka、redis、文件、gin框架有所的了解。可以阅读kubernetes、prometheus、alertmanager、etcd等go语言的源代码。