## What is RDMA

Remote Direct Memory Access (RDMA) is a technology that allows computers in a network to exchange data in main memory without involving the processor, cache or operating system of either computer. Just like DMA(direct memory access), RDMA can improve network throughput and decrease lattency in many enviroment such as HPC, computer clusters.
![](http://forum.huawei.com/huaweiconnect/data/attachment/forum/201706/21/20170621161152455002.png)

RDMA implementing a transport protocol in the network interface card (NIC) so it can directly move data between computers. If the computers on both side of the network support RDMA, it will enable the conversation much quicker than non-RDMA network systems. Because RDMA supports zero-copy networking. There is no need to copy data between application memory and data buffers in the operating system and cause no workload to CPUs, caches, context switches.

in summary, There are following benifits with RDMA[1]:

* Zero-copy - RDMA provides CPU bypass networking, that means no need to have data copy in buffers of Operation System. Application can send and recived data directly without data copy between the network lyaers.
* Kernel bypass - applications can perform data transfer directly from userspace without the need to perform context switches.
* No CPU involvement - applications can access remote memory direclty, due to kernel bypass, there is no remote process involved and will not consuming any CPU usage at the remote side and also no need to write to the cache of the remote computers.
* Scatter/gather entries support - RDMA supports natively working with multiple scatter/gather entries i.e. reading multiple memory buffers and sending them as one stream or getting one stream and writing it to multiple memory buffers

## RDMA supported network protocols:

Today, there are several network protocols which support RDMA:

* InfiniBand (IB) - a new generation network protocol which supports RDMA natively from the beginning and it requires NICs and switches which supports this technology. It is usually used in HPC environment for inter-systems communication. It also speed the network connection between computer clusters, so it is also used in big data, data base and highly virtulised cloud enviroments.
* RDMA Over Converged Ethernet (RoCE) - a network protocol which allows performing RDMA over Ethernet network. 
Ethernet headers and InfiniBand headers are lower network headers and its upper network headers respectively.
This allows using RDMA over standard Ethernet infrastructure (switches). Only the NICs should be special and support RoCE.
* Internet Wide Area RDMA Protocol (iWARP) - IWARP is a network protocol that enable performing RDMA over TCP. iWARP use the TCP/SCTP for data transmiting. Its developed by IETF and all iWARP stacks are implemented in SW. It allows application to access directly to read/write on another server without OS involving.

![](http://img.mp.itc.cn/upload/20170621/23ce36a12f9c407788bfdb03ea0b4d0e_th.jpg)


reference

[1]http://www.rdmamojo.com/2014/03/31/remote-direct-memory-access-rdma/
[2]https://en.wikipedia.org/wiki/Remote_direct_memory_access