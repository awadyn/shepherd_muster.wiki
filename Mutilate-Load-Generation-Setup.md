```
sudo apt install -y libevent-dev gengetopt libzmq3-dev
sudo apt install -y python2.7

wget -P ~/.local/lib https://bootstrap.pypa.io/pip/2.7/get-pip.py
python2.7 ~/.local/lib/get-pip.py --user	
python2.7 -m pip install --user scons				

git clone https://github.com/awadyn/mutilate.git
cd mutilate && python2.7 ~/.local/bin/scons

sudo rmmod mlx4_ib
sudo rmmod mlx4_core
```

On agent nodes:
```
 ~/mutilate/mutilate --agentmode --threads=16
```

On leader node:
```
taskset -c 0 ~/mutilate/mutilate --binary -s 10.10.1.2:11211 --noload --agent=10.10.1.X --threads=1 --keysize=fb_key --valuesize=fb_value --iadist=fb_ia --update=<%SETS> --qps=<QPS> --depth=64 --measure_connections=64 --measure_qps=2000 --time=<T> &

taskset -c 8 ~/mutilate/mutilate --binary -s 10.10.1.2:11212 --noload --agent=10.10.1.Y --threads=1 --keysize=fb_key --valuesize=fb_value --iadist=fb_ia --update=<%SETS> --qps=<QPS> --depth=64 --measure_connections=64 --measure_qps=2000 --time=<T> &
```