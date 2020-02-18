## Milestone 0

### Create an NF chain to check for a string in packets.  

For this, we created two NFs called `pkt_gen` and `pkt_recv`. As the name suggests, `pkt_gen` generates packets at a particular rate with random text as data in the packet and `pkt_recv` would receive the packets and extract the text data in the packets (Instead of performing any checks or unnecessary computation, we decided to just print the packet data onto the screen). The NFs can be found [here](https://github.com/rohit-mp/openNetVM/tree/examples/examples).

### Modify the speed tester NF to take two destinations as input and send 50% packets to destination 1 NF and 50% to destination 2.

For this, we created a NF called `speed_tester_2_dest` in which, we made use of the already present variable `counter` (used to count number of packets processed for displaying stats). Based on a modulo 2 condition, we either forward the packet or drop it. This way, in each 'iteration', half the packets are lost. The code for the same can be found [here](https://github.com/rohit-mp/openNetVM/tree/examples/examples/speed_tester_2_dest).

---

## Milestone 1

### Implement a token bucket queue for the simple forward NF.