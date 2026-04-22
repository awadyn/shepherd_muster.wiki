```
sudo apt install -y libevent-dev
wget http://memcached.org/latest	
mkdir -p memcached
tar -xf latest -C memcached --strip-components=1
cd memcached
./configure && make && make test && sudo make install 
cd ~/

sudo apt install -y fakeroot dwarves flex bison libssl-dev libelf-dev
wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.15.1.tar.gz
tar -xzf linux-6.15.1.tar.gz

git clone git@github.com:awadyn/ixgbe.git
cp -r ixgbe/ linux-6.15.1/drivers/net/ethernet/intel/

cd linux-6.15.1/
cp -v /boot/config-$(uname -r) .config 
yes "" | make localmodconfig
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str CONFIG_SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str CONFIG_SYSTEM_REVOCATION_KEYS ""
scripts/config --enable CONFIG_X86_MSR
fakeroot make -j10
sudo make modules_install
sudo make install
sudo reboot

sudo rmmod ixgbe
echo off | sudo tee /sys/devices/system/cpu/smt/control
echo "1" | sudo tee /sys/devices/system/cpu/intel_pstate/no_turbo
sudo killall irqbalance
sudo modprobe ixgbe
sudo ip link set dev <net_if> up
sudo ip addr add 10.10.1.X/24 dev <net_if>
sudo ./intel_set_irq_affinity.sh <net_if>
```