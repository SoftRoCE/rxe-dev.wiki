**Test types and their tested status:**

Test type | Covered |	Descrption
--- | --- | ---
RDMA |	V |	RDMA Traffic
RDMACM	|V	|RDMACM Traffic
MPI	|X	|Open MPI
PerfTests|	V	|Perftests (BW, LAT)
MTU	|X	|Change MTU
Utils	|X	|Run ibv* utils
GID	|X	|GID Table


**List of existing tests:**

Test Name	|Test Description
--- | ---
srq_test	|Check all of the operations that the SRQ supports.
multi_ts	|Test to send messages over RC and UD QPs in parallel.
flush_test	|check error qp states
fork_test	|Check that the kernel/driver can work with code that perform fork.
locking_test	|Test that perform stress on the C/I together with massive data transfer.
max_msg_test	|Test for checking if the device is able to send and receive msgs with max_size(supported by the device).
mem_lock_check	|Check the double lock mechanism of the driver.
operations	|Perform all available operation on every IB resource (resources: qp,cq, etc) (Operations: create,destroy, modify, etc ).
poll cq	|Check that polling CQ from several threads is safe.
sqe_test	|Test that check all of the SQE (Send queue Error) flows.
ud_qp_echo_msg	| Tests whether a UD QP can return a received message back to the sender, by using its completion to create the address handle of the returned message.
multicast_test	|Basic test that transfer messages over InfiniBand multicast.
verbs_examples	|IB code examples for userspace verbs lib (ibdevs,query_dev, qp_att, rdma_write, rdma_read, multicast)
pingpong	|Uses ibv_*_pingpong examples that comes with libibverbs.
rdma_cm_bw	|RDMA CM bandwidth test
rdma_cm_lat	|RDMA CM latency test
rping	 |Establishes a reliable RDMA connection between two nodes using the librdmacm
udaddy|	RDMA CM datagram setup and simple ping-pong test.
ucmatose 	|RDMA CM connection and simple ping-pong test
cma_test	|Test for the rdma_ca
qperf	|Uses the test qperf, which comes with the OFED package.
perf_test	|Uses ib_* performance tests that comes with the OFED package.
