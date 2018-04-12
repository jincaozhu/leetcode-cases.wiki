What is RDMA

Remote Direct Memory Access (RDMA) is a technology that allows computers in a network to exchange data in main memory without involving the processor, cache or operating system of either computer.
RDMA implementing a transport protocol in the network interface card (NIC) so it can directly move data between computers. If the computers on both side of the network support RDMA, it will enable the conversation much quicker than non-RDMA network systems. Because RDMA supports zero-copy networking. There is no need to copy data between application memory and data buffers in the operating system and cause no workload to CPUs, caches, context switches.

in summary, following are the benifits with RDMA:

* Zero-copy - applications can perform data transfer without the network software stack involvement and data is being send received directly to the buffers without being copied between the network layers.
* Kernel bypass - applications can perform data transfer directly from userspace without the need to perform context switches.
* No CPU involvement - applications can access remote memory without consuming any CPU in the remote machine. The remote memory machine will be read without any intervention of remote process (or processor). The caches in the remote CPU(s) won't be filled with the accessed memory content.
* Message based transactions - the data is handled as discrete messages and not as a stream, which eliminates the need of the application to separate the stream into different messages/transactions.
* Scatter/gather entries support - RDMA supports natively working with multiple scatter/gather entries i.e. reading multiple memory buffers and sending them as one stream or getting one stream and writing it to multiple memory buffers


reference