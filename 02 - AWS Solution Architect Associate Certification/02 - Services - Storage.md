## EBS
### EBS Volumes Type
1. General purpose SSD gp2/gp3;
2. Provisioned IOPS SSD volumes, a little bit more performant;
3. Throughput Optimzed HDD volumes;
4. Cold HDD volumes;
5. Magnetic volumes;

### general purpose SSD (gp2/gp3)
General purpose are volumes that are backed bu solid-state drives. So they balance price and performance, and thy're great for a wide variety of transactional workloads. And so that includes things like virtual desktops, meium-sized single-instance databases, latency-sensitive interactive applications, as well as development an test environments. These are recommended for most workloads.

GP3 volumes are the latest generation of general purpose SSD volumes and the lowest-cost SSD volumes offered by Amazon EBS.

### Provisioned IOPS SSD (io1 and io2)
provisioned IOPS SSD, also backed by solid-state drivers, and they would be classified as the highest-performance Amazon EBS storage volumes, which are designed for critical IOPS-intensive, throughput-intensive workloads that require low latency.

Different versions that we have available
1. Provisioned IOPS SSD (io2) volumes;
2. Provisioned IOPS SSD (io2) Block Express volumes;
3. Provisioned IOPS SSD (io1) volumes;

### Throughput-Optimized HDD and Cold HDD volumes
So these are going to be, intead of solid-state drives, these are hard disk drives, which means that they have moving parts, which means that they're going to be slower than, traditional SSD-based volume types.

Different versions that we have available
1. Throughput Optimizes HDD;
2. Cold HDD;

### EBS pricing
Elastic Block Storage, you pay for only what you provision. So you're charged per gigabyte per month. Volumes types with faster IOPS will obviously cost more.

EBS Snapshots are also charged per gigabyte per month. Keep in mind that these are full snapshots and not just incremental snapshots that only track changes.

### Summary
1. Block storage breaks up data into blocks and then stores these blocks as separate pieces, each with a unique identifier;
2. A collection of blocks can be presented to your operating system as a volume;
3. You can boot and mount from block storage;
4. Elastic Block Storage (EBS) provides block-level storage volumes for use with EC2 instances;
5. EBS volume is provisioned in an availability zone;
6. To copy data from an EBS volume to another AZ, you can create an EBS snapshot, followed by creating a volume from snapshot in the desired AZ;
7. EBS offers different volume types for different storage needs;
8. You pay for only what you are provisioned - charges are per GB per month;


## Instance Store
An Inatance Store provides temporary block level storage for EC2 instances. Depending on the EC2 Instance type, AWS may provide an instance store using a temporary block level storage. These instance stores are located physically on disks attached to the hosts computer. So it's not like EBS volumes, where the EBS data is stored on a separate machine, and then you connect to it remotely through some protocol like iSCASI. it's phisically on the host computer that yout EC2 instance runs. Instance storage is meant to be only ysed for temporary storage or information that changes frequently, like temporary content or scratch data.

### Summary
1. Instance Stores should only be used for temporary data;
2. If an EC2 instance is moved from one host to another, then it will lose all the data from the original Instance Store;


## Elastic File System (EFS) Storage
Amazon Elastic File System Storage is the first of tow file system  storage services provided by Amazon, the other one being Amazon FSx.

EFS supports the Network File System protocol, NFS (Network File System v4 protocol NFSv4), you create a file system for EC2 instances and other computer services can remotely connect to that file system and mount it. EFS does not work with Windows-based EC2 instances, only Linux.

### EFS Storage Classes
1. Standard Storage Classes
  * EFS Standard
  * EFS Standard-Infrequent Access (Standard-IA)
  * Multi-AZ resilience and the highest levels od durability and availability
2. One Zone Storage Classes
  * EFS One Zone
  * RFS One Zone-Infrequent Access (EFS One Zone-IA)
  * The coice of additional saving by choosing to save your data in a single Availability Zone

In addition to that, EFS provides different performance modes that handle different `Thoughput`, `IOPS` and `Low latency`:
1. General Purpose Performance Mode
  * Latency-Sensitive Application
  * Web-Serving environments
  * Content-management systems
  * Home directories
  * General file serving
2. Elastic Throughput Mode
  * Automatically Scale Throughput performance up or down to meet the needs of your workload activity
3. Max I/O Performace Mode
  * Higher levels of aggregate throughput and operations per second
4. Provisioned Throughput Mode
  * Level of throughput the file system can drive independent of the file system's size or bust credit balance
5. Bursting Thoughput Mode
  * Scales with the amount of storage in your file system and supports bursting to higher levels for up to 12 hours per day

### Installing amazon-efs-utils
```shell
sudo dnf install amazon-efs-utils
```

for mount
```shell
sudo mount.efs efs:id /directory
```

### Summary
1. Filesystem storage services provides by Amazon;
2. EFS supports the Network File System v4 protocol NFSv4. So, application that use the protocol can seamlessly work with EFS;
3. EFS dows not support Windows-based EC2 instances, only Linux based;
4. EFS filesystem can be mounted onto multiple EC2 instances at the same time;
5. EFS filesystem is made available inside a VPC via mount targets. Mount targets get IP addresses from the subnets they are deplyed in;
6. EFS offers two storage classes, Standard Storage Classes and One Zone Storage Classes;
7. EFS has two different modes, General Purpose Performance Mode and Elastic Throughput Mode;
8. EFS can be mounted but connot be booted, can't install an operating system;


## FSx for Windows / Lustre / NetApp / OpenZFS
FSx is a fully managed service that provides high-performance file storage for a wide range of workloads, designed to make it easier for businesses and organization to set up and manage file storage in the cloud.

FSx Versions
### Amazon FSx for Windows File Server
* It supports the Server Message Block (SMB) protocol;
* You can easily integrate it with Microsoft Active Directory;
* It supports data deduplication;
* You can set quotas;

### Amazon FSx for Lustre
* It provides low-latency, high-throughput access to data;
* It is built on the Lustre file system;
* Amazon FSx for Lustre integrates seamlessly with other AWS service like Amazon S3, AWS DataSync and AWS Batch;
* You can easily scale the file system's capacity and throughput;

### Amazon FSx for NetAPP ONTAP
* It offers high-performance storage that's accessible from Linux, Windows, and macOS via NFS, SMB, and iSCASI protocols;
* It can scale you file system up or down in response to workload demands;
* it can perform
  * snapshots,
  * clones,
  * Replication
  * much more

### Amazon FSx for OpenZFS
* it is build on top of the open-source OpenZFS file system;
* It supports access from Linux, Windows, and macOS via industry standard NFS Protocol;
* It utilizes power OpenZFS capabilities including data compression, snapshots, and data cloning;
* It offers built-in data protection and security features;

### Deplyments Options
* `FSx` (Windows | Ontap | OpenZFS): Single-AZ and Multi-AZ Deployments
* `FSx for Lustre`: Single-AZ

### Summary
1. Amazon FSx is a fully managed service that provides high-performance file storage for a wide range of workloads;
2. Amazon FSx comes in 3 flavors - FSx for Windows, FSx for Lustre, and FSx for ONTAP;
3. Amazon FSx for Windows provides a fully managed windows file server;
4. Amazon FSx for Windows is bases on SMB protocol and integrates with Windows Active Directory for authentication;
5. Amazon FSx for Lustre - Optimized for high-performance and parallel file processing, greate for scientific computing and machine learning;
6. Amazon FSx for Lustre is based on the Lustre file system;
7. Amazon FSx for ONTAP - Built on top of NetApps ONTAP file system;
8. Amazon FSx for ONTAP - Utilizes NFS, SMB, and iSCSI protocol;
9. Amazon FSx for OpenZFS - Built on top os the open-source OpenZFS file system;
10. Amazon FSx for OpenZFS - Accesible from Linux, Windows and macOS compute instances by utilizing NFS protocol;