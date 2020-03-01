## Milestone 0

### Create an NF chain to check for a string in packets.  

For this, we created two NFs called `pkt_gen` and `pkt_recv`. As the name suggests, `pkt_gen` generates packets at a particular rate with random text as data in the packet and `pkt_recv` would receive the packets and extract the text data in the packets (Instead of performing any checks or unnecessary computation, we decided to just print the packet data onto the screen). The NFs can be found [here](https://github.com/rohit-mp/openNetVM/tree/examples/examples).

### Modify the speed tester NF to take two destinations as input and send 50% packets to destination 1 NF and 50% to destination 2.

For this, we created a NF called `speed_tester_2_dest` in which, we made use of the already present variable `counter` (used to count number of packets processed for displaying stats). Based on a modulo 2 condition, we either forward the packet or drop it. This way, in each 'iteration', half the packets are lost. The code for the same can be found [here](https://github.com/rohit-mp/openNetVM/tree/examples/examples/speed_tester_2_dest).

---

## Milestone 1

### Implement a token bucket queue for the simple forward NF. [WIP]

We created a NF called `simple_forward_tb`. We introduced 5 new variables, namely: 
- `tb_rate` : The rate at which tokens are produced, i.e., 1 token is produced every `tb_rate` microseconds (-R flag)
- `tb_depth` : The capacity of the token bucket (-D flag)
- `tb_tokens` : Number of tokens in the bucket (max. value if `tb_depth`)
- `cur_cycles` : To store the return value of `rte_get_tsc_cycles()`
- `last_cycle` : To store the last time of token generation

Whenever the tokens become insufficient, the time elapsed since the last produced packet (`(cur_cycles - last_cycle) / rte_get_timer_hz()`), is calculated and the number of tokens produced is updated accordingly using `tb_rate`. The code can be found [here](https://github.com/rohit-mp/openNetVM/tree/token_bucket/examples/simple_forward_tb).

#### Screenshots
1. R = 10000

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/R10000.png]]

2. R = 1000

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/R1000.png]]

3. R = 100

[[https://github.com/rohit-mp/onvm-qos/blob/master/img/R100.png]]
