The guide can be found ![here](https://github.com/sdnfv/openNetVM/blob/master/docs/Install.md)

## Check System
They ask us to check if the NIC we have is supported by Intel DPDK, however running 
```bash
lspci | awk '/net/ {print $1}' | xargs -i% lspci -ks %
```
gave no output to me.
It took a bit of looking around in stackoverflow (including the comments) to realize it should've been
```bash
lspci | awk '/[nN]et/ {print $1}' | xargs -i% lspci -ks %
```
which gives me the Network Controller present in my system. And it wasn't supported by DPDK, so the journey of VM starts.
Rest of the instructions(2-5) in check system are needed and worked fine