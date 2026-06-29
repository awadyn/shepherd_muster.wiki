1. Install Docker and Containerd dependencies.
```
sudo apt update && sudo apt upgrade -y

sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo apt-get install -y apt-transport-https ca-certificates curl
sudo apt install -y docker.io
sudo mkdir /etc/containerd
sudo sh -c "containerd config default > /etc/containerd/config.toml"
sudo sed -i 's/ SystemdCgroup = false/ SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl stop apparmor
sudo systemctl disable apparmor 

sudo systemctl restart containerd.service
```
2. Download OS docker image (e.g. Ubuntu 22.04).
```
sudo docker pull ubuntu:22.04
```
3. Start a container that sleeps indefinitely.
```
sudo docker run -d --name sleeping-container --network host \
                --cpus="$(nproc)" --memory="$(awk '/^MemTotal:/ {printf "%dk", $2}' /proc/meminfo)" \
                ubuntu:22.04 sleep infinity
```
4. Access container shell and build Memcached.
```
apt update && apt upgrade -y
apt install -y libevent-dev build-essential wget
wget http://memcached.org/latest	
mkdir -p memcached
tar -xf latest -C memcached --strip-components=1
cd memcached
./configure && make && make test && make install 
cd ~/
```
5. Exit container shell to commit changes and save new container image.
```
sudo docker commit --author "awadyn" --message "Ubuntu 22.04 with Memcached installed" sleeping-container ubuntu-memcached:1.0
sudo docker images     # confirm that ubuntu-memcached:1.0 exists
sudo docker save --output ubuntu-memcached-1.0.tar ubuntu-memcached:1.0
```
6. Load image at a later time
```
sudo docker load --input ubuntu-memcached-1.0.tar
sudo docker run -d --network host --name memcached-server ubuntu-memcached:1.0 sleep infinity
```