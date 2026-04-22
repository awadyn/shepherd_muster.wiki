Given cluster of nodes node1, node2, ..., node N, complete the following steps.

From your host machine:

`./shepherd_muster/cloudlab_setup_ssh_conn.sh node1 node2 ...`


On all nodes of a cluster:

```
sudo apt update && sudo apt upgrade -y
sudo apt install -y fakeroot dwarves flex bison libssl-dev libelf-dev
git clone git@github.com:awadyn/shepherd_muster.git
git clone git@github.com:awadyn/ixgbe.git
wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.15.1.tar.gz
tar -xzf linux-6.15.1.tar.gz
cp -r ixgbe/ linux-6.15.1/drivers/net/ethernet/intel/
cp -v ~/shepherd_muster/k8s-setup/.config ~/linux-6.15.1/.config
cd ~/linux-6.15.1/
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str CONFIG_SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str CONFIG_SYSTEM_REVOCATION_KEYS ""
fakeroot make -j10
sudo make modules_install
sudo make install
sudo reboot
```
