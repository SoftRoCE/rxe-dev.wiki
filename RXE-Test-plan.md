**List of features:**

Test type |	Descrption
--- | ---
RDMA  |	RDMA Traffic
RDMACM	|RDMACM Traffic
MPI	|Open MPI
Multicast | Mutlicast Traffic
VLan| Send and receive vlan tagged traffic

**List of public tests/tools that can be used to check RXE driver:**

Test Name	|Test Description
--- | ---
pingpong	|Uses ibv_*_pingpong examples that comes with libibverbs.
rdma_cm_bw	|RDMA CM bandwidth test
rdma_cm_lat	|RDMA CM latency test
rping	 |Establishes a reliable RDMA connection between two nodes using the librdmacm
udaddy|	RDMA CM datagram setup and simple ping-pong test.
ucmatose 	|RDMA CM connection and simple ping-pong test
mckey | RDMA CM multicast setup and simple data transfer test.
qperf	|Uses the test qperf, which comes with the OFED package.
perftests	|Uses ib_* performance tests that comes with the OFED package.
