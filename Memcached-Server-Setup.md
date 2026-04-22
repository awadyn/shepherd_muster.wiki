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

# start single Memcached (N = $(nproc))
taskset -c 0-<N-1> ~/memcached/memcached -u nobody -t N -m 32G -c 8192 -b 8192 -l 10.10.1.2 -B binary > mcd_dump 2>&1 < /dev/null

# start multiple Memcached (M = N/2)
taskset -c 0-A, M-B ~/memcached/memcached -p 11211 -u nobody -t N/2 -m 32G -c 8192 -b 8192 -l 10.10.1.2 -B binary > mcd_dump 2>&1 < /dev/null &
taskset -c <A+1>-<M-1>, <B+1>-<N-1> ~/memcached/memcached -p 11212 -u nobody -t N/2 -m 32G -c 8192 -b 8192 -l 10.10.1.2 -B binary > mcd_dump 2>&1 < /dev/null &

```