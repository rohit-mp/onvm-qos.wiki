## Milestone 0

### Create an NF chain to check for a string in packets.  

For this, we created two NFs called `pkt_gen` and `pkt_recv`. As the name suggests, `pkt_gen` generates packets at a particular rate with random text as data in the packet and `pkt_recv` would receive the packets and extract the text data in the packets (Instead of performing any checks or unnecessary computation, we decided to just print the packet data onto the screen). The NFs can be found [here](https://github.com/rohit-mp/openNetVM/tree/examples/examples).

Update: 'load_generator` and `payload_scan` NFs can be used to achieve the same instead of these two NFs.

### Modify the speed tester NF to take two destinations as input and send 50% packets to destination 1 NF and 50% to destination 2.

For this, we created a NF called `speed_tester_2_dest` in which, we made use of the already present variable `counter` (used to count number of packets processed for displaying stats). Based on a modulo 2 condition, we either forward the packet or drop it. This way, in each 'iteration', half the packets are lost. The code for the same can be found [here](https://github.com/rohit-mp/openNetVM/tree/examples/examples/speed_tester_2_dest).

---

## Milestone 1

### Implement a token bucket queue for the simple forward NF.

We created a NF called `simple_forward_tb`. We introduced 5 new variables, namely: 
- `tb_rate` : The rate at which tokens are produced (in mbps)
- `tb_depth` : The capacity of the token bucket (in bytes)
- `tb_tokens` : Current number of tokens in the bucket
- `cur_cycles` : To store the current time
- `last_cycle` : To store the last time of token generation

The algorithm:
```
for each pkt:
  while available tokens are insufficient:
      generate tokens corresponding to rate
  process pkt
  update tokens
```

If tokens are insufficient when a packet is ready to be processed, the packet is stalled until sufficient tokens are generated. This ofcourse leads to buildup in the queue and once the queue is full, the excess packets are dropped.

The code can be found [here](https://github.com/rohit-mp/openNetVM/tree/token_bucket/examples/simple_forward_tb).

#### Screenshots [To be updated with pktgen results]
##### Varying R with D = 10,000.
1. R = 1,000

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/R=1000.png]]

2. R = 100

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/R=100.png]]

3. R = 10

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/R=10.png]]

##### Varying D with R = 1,000.
1. D = 1,000

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/D=1000.png]]

2. D = 10,000

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/D=10000.png]]

3. D = 100,000

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/D=100000.png]]

---

## Milestone 2

### Implement a fair queue for the simple forward application. The parameters that the queue should take are - Qlength, Number of buckets [WIP]