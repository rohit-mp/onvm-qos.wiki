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

#### Testing Rate  

The flow used for the run was:

```Pktgen -> simple_forward -> simple_forward_tb -> drop```

Each packet was set to be of size 1000bytes and the rate was set to 1000MBps. We can see that simple_forward has an input bandwidth of 1225MBps, and that simple_fwd_tb has an output bandwidth (denoted by tx_drop_pps) of 1003MBps thus effectively controlling the output bandwidth to the set rate.

![tb_nf_rate](https://github.com/rohit-mp/onvm-qos/blob/master/img/tb_nf_rate.png)

#### Testing Depth  

To test the depth, we made use of another NF named [bursty_forward](https://github.com/rohit-mp/openNetVM/tree/bursty_forward_nf/examples/bursty_forward). It uses two parameters:
- PKT_BURST_SIZE - how many pkts to enqueue at once, and
- SLEEP_TIME - after how many seconds do I start processing the pkts again after one enqueue operation

This was done solely to let the token_bucket get filled again before receiving the next burst and thus, a large amount of pkts get dropped.

The flow used was:

```Pktgen -> bursty_forward -> simple_forward_tb ->drop```

Though the result can't effectively be displayed here, by using a rate much smaller than the depth and by sending large bursts of packets, we could observe that the output burst allowed by simple_fwd_tb was never more than the set depth.

---

## Milestone 2

### Implement a fair queue for the simple forward application. The parameters that the queue should take are - Qlength, Number of buckets [WIP]