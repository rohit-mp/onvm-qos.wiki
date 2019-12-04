These steps are what worked for me on ubuntu-18.04.

Check if your system has a NIC supported by Intel DPDK. Run
```bash
lspci | awk '/[nN]et/ {print $1}' | xargs -i% lspci -ks %
```
and check if your NIC is present in the list of ![supported NICs](http://core.dpdk.org/supported/).
If it isn't present, you'll need to setup a Virtual Machine and continue.

Then we need to install few packages: 
```bash
sudo apt-get update
sudo apt-get install build-essential linux-headers-$(uname -r) git
sudo apt-get install libnuma-dev
```

Now your system should be ready to setup the rest of the stuff.

Clone the DPDK repository by
```bash 
git clone https://github.com/DPDK/dpdk.git
```
openNetVM works with DPDK 8.11, so checkout to that version and then set up dpdk.
```bash
cd dpdk
git checkout -b v18.11 v18.11
echo export RTE_SDK=$(pwd) >> ~/.bashrc
echo export RTE_TARGET=x86_64-native-linuxapp-gcc  >> ~/.bashrc
source ~/.bashrc
./usertools/dpdk-setup.sh
```
Here, we'll need to provide the options to setup dpdk:
- Press [15] to compile x86_64-native-linuxapp-gcc version
- Press [18] to install igb_uio driver for Intel NICs
- Press [21] or [22] based on your system and setup 1024 2MB hugepages
- Press [35] to quit the tool

With that done,
```bash
make config T=$RTE_TARGET
sed -ri 's,(PMD_PCAP=).*,\1y,' build/.config
make
make examples #optional
```
At this point, dpdk should be setup and you can try running any example to test it out.

