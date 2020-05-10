## Packet Pipeline  

```
.
└── onvm_nflib_run (Runs the OpenNetVM container library)
    └── onvm_nflib_thread_main_loop (Entry point of the NF main loop)
        ├── onvm_nflib_dequeue_packets (Check if there are packets in this NF's RX Queue and process them)
        |   ├── rte_ring_dequeue_burst (Dequeue multiple objects from a ring up to a maximum number)
        |   ├── onvm_get_pkt_meta (Get meta of packet)
        |   └── onvm_pkt_enqueue_tx_thread (Give packets to TX thread so it can do useful work)
        |       └── rte_ring_enqueue_bulk (Enqueue several objects on a ring)
        └── onvm_pkt_process_tx_batch (Interface to process packets in a given TX queue)
```

## Default Callback mode API vs Advanced rings API  

Default Callback | Advanced
--- | ---
Uses `onvm_nf_function_table` to inform about packet handler | Responsible for their own packets and also responsible for managing their own cores
Packets are processed 1 by 1 | Can use pthread to handle multiple packets 
Packets just need to be processed at the callback function | Need to handle enqueuing and dequeuing from the rings (`rte_ring`), along with processing them

## About `pkt_handlers`  

```
/* Function prototype for NF packet handlers */
typedef int (*nf_pkt_handler_fn)(struct rte_mbuf *pkt, struct onvm_pkt_meta *meta,
                                 __attribute__((unused)) struct onvm_nf_local_ctx *nf_local_ctx);

```
`pkt_handler` is of the type `nf_pkt_handler_fn`. The `pkt_handler` of the function table is assigned the value of the `packet_handler` function which is of the type `static int`.  

- `rte_mbuf` : DPDK wraps packet data inside this structure
- `onvm_pkt_meta` : Packet meta
- `onvm_nf_local_ctx` : Pointer to the struct of the NF

While the rte_mbuf struct contains the actual packet data, the onvm_pkt_meta contains the information necessary for the onv_mgr to decide what to do next with the packet. It includes the next destination NF, the action to be performed on the packet, eg: forward or drop, etc.