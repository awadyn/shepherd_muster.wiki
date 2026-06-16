Given cluster of nodes node1, node2, ..., node N, complete the following steps.

From your host machine, setup ssh connections between all cluster nodes:

`./shepherd_muster/cloudlab_setup_ssh_conn.sh node1 node2 ...`


On all nodes of a cluster, install Kubernetes dependencies:

```
sudo apt update && sudo apt upgrade -y

# turn off swap (otherwise, Kubelet fails to start)
sudo swapoff -a 
sudo sed -i '/ swap / s/^/#/' /etc/fstab

# load required modules
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

# setup network tables
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system

# install docker/containerd 
sudo apt-get install -y apt-transport-https ca-certificates curl
sudo apt install -y docker.io
sudo mkdir /etc/containerd
sudo sh -c "containerd config default > /etc/containerd/config.toml"
sudo sed -i 's/ SystemdCgroup = false/ SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl stop apparmor
sudo systemctl disable apparmor 

sudo systemctl restart containerd.service
#sudo systemctl status containerd.service

# install Kubernetes
sudo mkdir /etc/apt/keyrings
echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.33/deb/ /" | sudo tee /etc/apt/sources.list.d/kubernetes.list
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.33/deb/Release.key | sudo gpg --yes --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
sleep 1
sudo apt-get update -y
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubeadm kubelet kubectl
sudo systemctl enable kubelet.service
sudo systemctl restart kubelet.service

sudo kubeadm config images pull


# here, init control plane or join worker + start benchmark

# after this step completes, rebuild linux kernel with currently loaded modules

# re-build linux kernel 6.15.1 with per-interrup logger available in ixgbe driver code
sudo apt install -y fakeroot dwarves flex bison libssl-dev libelf-dev

git clone git@github.com:awadyn/ixgbe.git
wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.15.1.tar.gz
tar -xzf linux-6.15.1.tar.gz
cp -r ixgbe/ linux-6.15.1/drivers/net/ethernet/intel/

cd ~/linux-6.15.1/
sudo modprobe overlay
sudo modprobe br_netfilter
sudo modprobe ip_tables
sudo modprobe ip_vs
sudo modprobe ip_vs_rr
sudo modprobe nf_conntrack
make olddefconfig
make localmodconfig
scripts/config --disable SYSTEM_TRUSTED_KEYS
scripts/config --disable SYSTEM_REVOCATION_KEYS
scripts/config --set-str CONFIG_SYSTEM_TRUSTED_KEYS ""
scripts/config --set-str CONFIG_SYSTEM_REVOCATION_KEYS ""
scripts/config --enable CONFIG_X86_MSR
fakeroot make -j10
sudo make modules_install
sudo make install
sudo reboot
```
Now, log in to control plane and worker nodes, re-disable swap, and Kubernetes should be running correctly on Linux 6.15.1 with logs accumulating in /proc/ixgbe_stats/core/