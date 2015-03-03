### To validate the RXE driver is working need to do the following steps:

#### Validate that kernel modules are loaded using lsmod:
1- Check that RXE drive is loaded:

    # lsmod | grep rxe
    ib_rxe_net             30440  1 
    ib_rxe                100870  2 ib_rxe_net

2- Check that ib_uverbs is loaded:

    # lsmod | grep ib_uverbs
    ib_uverbs              47211  0

* If the RXE driver is not loaded use rxe_cfg script that comes with librxe (userspace library) to load it.

#### Validate that userspace applications are working:

1- Check that RXE devices are available using ibv_devices (included in libibvers-utils):

    # ibv_devices
    device          	   node GUID
    ------          	----------------
    rxe0            	0202c9fffe07d511

2- Check that RXE device can be accessed using ibv_devinfo (included in libibverbs-utils) and need to see that port state is in PORT_ACTIVE:

    # ibv_devinfo -d rxe0
    hca_id:	rxe0
	transport:			InfiniBand (0)
	fw_ver:				0.0.0
	node_guid:			0202:c9ff:fe07:d511
	sys_image_guid:			0000:0000:0000:0000
	vendor_id:			0x0000
	vendor_part_id:			0
	hw_ver:				0x0
	phys_port_cnt:			1
		port:	1
			state:			PORT_ACTIVE (4)
			max_mtu:		4096 (5)
			active_mtu:		1024 (3)
			sm_lid:			0
			port_lid:		0
			port_lmc:		0x00
			link_layer:		Ethernet

#### Validate that traffic over RXE device is working:

Send traffic using ibv_*_pingpong tests (included in libibverbs-utils):

    server:
    # ibv_rc_pingpong -g 0 -d rxe0 -i 1
      local address:  LID 0x0000, QPN 0x000011, PSN 0x660fec, GID fe80::202:c9ff:fe07:d511
      remote address: LID 0x0000, QPN 0x000011, PSN 0x1c8285, GID fe80::202:c9ff:fe07:d411
    8192000 bytes in 0.03 seconds = 1894.16 Mbit/sec
    1000 iters in 0.03 seconds = 34.60 usec/iter

    Client:
    # ibv_rc_pingpong -g 0 -d rxe0 -i 1 10.7.17.88
      local address:  LID 0x0000, QPN 0x000011, PSN 0x1c8285, GID fe80::202:c9ff:fe07:d411
      remote address: LID 0x0000, QPN 0x000011, PSN 0x660fec, GID fe80::202:c9ff:fe07:d511
    8192000 bytes in 0.03 seconds = 1888.59 Mbit/sec
    1000 iters in 0.03 seconds = 34.70 usec/iter