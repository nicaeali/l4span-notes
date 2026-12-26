# Experiment Notes

In this set of experiments, we will use different path RTTs.

- To check if BBRv2 is in kernel:
```
uname -r
sysctl net.ipv4.tcp_available_congestion_control
modinfo -F filename tcp_bbr2
modinfo -F filename tcp_bbr
```

- If not, boot the kernel to use BBRv2:
```
mkdir -p "$HOME/bbr2-kernel"
cd "$HOME/bbr2-kernel"

curl -fLO https://github.com/L4STeam/linux/releases/download/mainline-build/l4s-mainline.zip 
printf '%s\n' 'be4675a481b658588368bf8f33ed7ebe95190d3125c5638548b91bb832989627  l4s-mainline.zip' | sha256sum -c -
unzip -n l4s-mainline.zip
sudo apt install ./debian_build/linux-image-5.15.72-1a2b04b59-prague-92_1_amd64.deb
sudo update-grub
```

I had to reboot the node and pick the kernel from the GRUB menu on the POWDER node console.

- Verify the kernel and BBRv2:
```
uname -r
sudo modprobe tcp_bbr2
sudo modprobe tcp_prague
sysctl net.ipv4.tcp_available_congestion_control
```

- Make that kernel the GRUB default:
```
sudoedit /etc/default/grub
```
replace the existing `GRUB_DEFAULT` line with:
```
GRUB_DEFAULT="Advanced options for Ubuntu>Ubuntu, with Linux 5.15.72-1a2b04b59-prague-92"
```
```
sudo update-grub
```
Then reboot. Then load them:
```
sudo modprobe tcp_prague
sudo modprobe tcp_bbr2
sysctl net.ipv4.tcp_available_congestion_control
```

---

## Idle RTT

### Baseline RAN

- To bring up the baseline RAN:
```
sudo /local/l4span/build-baseline/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-baseline/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```

- Ping the UE:
```
docker exec open5gs_5gc ping -c 30 10.45.1.2
```

```
Results:
PING 10.45.1.2 (10.45.1.2) 56(84) bytes of data.
64 bytes from 10.45.1.2: icmp_seq=1 ttl=64 time=36.0 ms
64 bytes from 10.45.1.2: icmp_seq=2 ttl=64 time=26.4 ms
64 bytes from 10.45.1.2: icmp_seq=3 ttl=64 time=32.1 ms
64 bytes from 10.45.1.2: icmp_seq=4 ttl=64 time=31.5 ms
64 bytes from 10.45.1.2: icmp_seq=5 ttl=64 time=22.1 ms
64 bytes from 10.45.1.2: icmp_seq=6 ttl=64 time=25.1 ms
64 bytes from 10.45.1.2: icmp_seq=7 ttl=64 time=25.1 ms
64 bytes from 10.45.1.2: icmp_seq=8 ttl=64 time=29.7 ms
64 bytes from 10.45.1.2: icmp_seq=9 ttl=64 time=30.9 ms
64 bytes from 10.45.1.2: icmp_seq=10 ttl=64 time=29.5 ms
64 bytes from 10.45.1.2: icmp_seq=11 ttl=64 time=32.6 ms
64 bytes from 10.45.1.2: icmp_seq=12 ttl=64 time=42.6 ms
64 bytes from 10.45.1.2: icmp_seq=13 ttl=64 time=35.1 ms
64 bytes from 10.45.1.2: icmp_seq=14 ttl=64 time=40.0 ms
64 bytes from 10.45.1.2: icmp_seq=15 ttl=64 time=42.6 ms
64 bytes from 10.45.1.2: icmp_seq=16 ttl=64 time=33.0 ms
64 bytes from 10.45.1.2: icmp_seq=17 ttl=64 time=23.2 ms
64 bytes from 10.45.1.2: icmp_seq=18 ttl=64 time=41.5 ms
64 bytes from 10.45.1.2: icmp_seq=19 ttl=64 time=32.9 ms
64 bytes from 10.45.1.2: icmp_seq=20 ttl=64 time=23.9 ms
64 bytes from 10.45.1.2: icmp_seq=21 ttl=64 time=25.1 ms
64 bytes from 10.45.1.2: icmp_seq=22 ttl=64 time=24.9 ms
64 bytes from 10.45.1.2: icmp_seq=23 ttl=64 time=36.4 ms
64 bytes from 10.45.1.2: icmp_seq=24 ttl=64 time=30.0 ms
64 bytes from 10.45.1.2: icmp_seq=25 ttl=64 time=33.9 ms
64 bytes from 10.45.1.2: icmp_seq=26 ttl=64 time=30.5 ms
64 bytes from 10.45.1.2: icmp_seq=27 ttl=64 time=38.3 ms
64 bytes from 10.45.1.2: icmp_seq=28 ttl=64 time=40.6 ms
64 bytes from 10.45.1.2: icmp_seq=29 ttl=64 time=40.5 ms
64 bytes from 10.45.1.2: icmp_seq=30 ttl=64 time=34.9 ms

--- 10.45.1.2 ping statistics ---
30 packets transmitted, 30 received, 0% packet loss, time 29037ms
rtt min/avg/max/mdev = 22.082/32.357/42.611/6.069 ms
```

### L4Span RAN

- To bring up the L4Span RAN:
```
sudo /local/l4span/build-l4span/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-l4span/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```

- Ping the UE:
```
docker exec open5gs_5gc ping -c 30 10.45.1.2
```

```
PING 10.45.1.2 (10.45.1.2) 56(84) bytes of data.
64 bytes from 10.45.1.2: icmp_seq=1 ttl=64 time=41.4 ms
64 bytes from 10.45.1.2: icmp_seq=2 ttl=64 time=33.3 ms
64 bytes from 10.45.1.2: icmp_seq=3 ttl=64 time=32.7 ms
64 bytes from 10.45.1.2: icmp_seq=4 ttl=64 time=34.9 ms
64 bytes from 10.45.1.2: icmp_seq=5 ttl=64 time=43.1 ms
64 bytes from 10.45.1.2: icmp_seq=6 ttl=64 time=40.3 ms
64 bytes from 10.45.1.2: icmp_seq=7 ttl=64 time=25.4 ms
64 bytes from 10.45.1.2: icmp_seq=8 ttl=64 time=28.0 ms
64 bytes from 10.45.1.2: icmp_seq=9 ttl=64 time=33.9 ms
64 bytes from 10.45.1.2: icmp_seq=10 ttl=64 time=27.2 ms
64 bytes from 10.45.1.2: icmp_seq=11 ttl=64 time=37.5 ms
64 bytes from 10.45.1.2: icmp_seq=12 ttl=64 time=23.0 ms
64 bytes from 10.45.1.2: icmp_seq=13 ttl=64 time=24.8 ms
64 bytes from 10.45.1.2: icmp_seq=14 ttl=64 time=28.9 ms
64 bytes from 10.45.1.2: icmp_seq=15 ttl=64 time=36.0 ms
64 bytes from 10.45.1.2: icmp_seq=16 ttl=64 time=22.7 ms
64 bytes from 10.45.1.2: icmp_seq=17 ttl=64 time=41.6 ms
64 bytes from 10.45.1.2: icmp_seq=18 ttl=64 time=40.2 ms
64 bytes from 10.45.1.2: icmp_seq=19 ttl=64 time=30.6 ms
64 bytes from 10.45.1.2: icmp_seq=20 ttl=64 time=41.5 ms
64 bytes from 10.45.1.2: icmp_seq=21 ttl=64 time=40.0 ms
64 bytes from 10.45.1.2: icmp_seq=22 ttl=64 time=39.3 ms
64 bytes from 10.45.1.2: icmp_seq=23 ttl=64 time=38.7 ms
64 bytes from 10.45.1.2: icmp_seq=24 ttl=64 time=37.3 ms
64 bytes from 10.45.1.2: icmp_seq=25 ttl=64 time=23.5 ms
64 bytes from 10.45.1.2: icmp_seq=26 ttl=64 time=24.5 ms
64 bytes from 10.45.1.2: icmp_seq=27 ttl=64 time=24.9 ms
64 bytes from 10.45.1.2: icmp_seq=28 ttl=64 time=23.8 ms
64 bytes from 10.45.1.2: icmp_seq=29 ttl=64 time=35.8 ms
64 bytes from 10.45.1.2: icmp_seq=30 ttl=64 time=44.0 ms

--- 10.45.1.2 ping statistics ---
30 packets transmitted, 30 received, 0% packet loss, time 29029ms
rtt min/avg/max/mdev = 22.727/33.289/44.036/6.958 ms
```

* So, idle RTTs are almost the same for both baseline and L4Span RTTs.

## TCP CUBIC Downlink Comparison

### Baseline RAN

- To bring up the baseline RAN:
```
sudo /local/l4span/build-baseline/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-baseline/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```
- Start the `iperf3` server:
```
docker exec open5gs_5gc iperf3 -s -B 10.45.1.1
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  docker exec open5gs_5gc ss -tin 'sport = :5201'
  sleep 0.2
done | tee /local/l4span/results/baseline-01-ss.txt
```
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -R -t 300 | tee /local/l4span/results/baseline-01-iperf.txt
```
- Ping UE:
```
docker exec open5gs_5gc ping -D -c 300 10.45.1.2 | tee /local/l4span/results/baseline-01-ping.txt
```


*Issue:* To be able to kill `iperf`:
```
docker exec open5gs_5gc pgrep -a -x iperf3
docker exec open5gs_5gc kill -TERM <PID>
```

- To keep the queue occupancy log:
```
sudo cp /tmp/du.log /local/l4span/results/baseline-01-du.log
grep -m 5 'queued_bytes=' /local/l4span/results/baseline-01-du.log
```

* Transfer experiment results:
```
scp -r gulec@pc720.emulab.net:/local/l4span/results .
```

### L4Span RAN

- To bring up the L4Span RAN:
```
sudo /local/l4span/build-l4span/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-l4span/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```
- Start the `iperf3` server:
```
docker exec open5gs_5gc iperf3 -s -B 10.45.1.1
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  docker exec open5gs_5gc ss -tin 'sport = :5201'
  sleep 0.2
done | tee /local/l4span/results/l4span-01-ss.txt
```
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -R -t 300 | tee /local/l4span/results/l4span-01-iperf.txt
```
- Ping UE:
```
docker exec open5gs_5gc ping -D -c 300 10.45.1.2 | tee /local/l4span/results/l4span-01-ping.txt
```

*Issue:* To be able to kill `iperf`:
```
docker exec open5gs_5gc pgrep -a -x iperf3
docker exec open5gs_5gc kill -TERM <PID>
```
- To keep the queue occupancy log:
```
sudo cp /tmp/du.log /local/l4span/results/l4span-01-du.log
grep -m 5 'queued_bytes=' /local/l4span/results/l4span-01-du.log
```

* Transfer experiment results:
```
scp -r gulec@pc720.emulab.net:/local/l4span/results .
```

* To run and analyze the logs of this downlink 300-seconds TCP CUBIC runs, run the following:
```
python3 summarize.py cubic-downlink-300s
```

## TCP Prague Downlink Comparison

- First, run the following to see if Prague is actually used:
```
uname -r
docker exec open5gs_5gc sysctl net.ipv4.tcp_available_congestion_control net.ipv4.tcp_ecn
sudo ip netns exec ue1 sysctl net.ipv4.tcp_available_congestion_control net.ipv4.tcp_ecn
modinfo tcp_prague
```

- Download and verify the kernel package:
```
mkdir -p "$HOME/prague-kernel"
cd "$HOME/prague-kernel"

curl -fLO https://github.com/L4STeam/linux/releases/download/l4steam-6.12.y-build/l4s-l4steam-6.12.y.zip

printf '%s\n' 'f1912e43c25183d8a91c4d5306c55855c994453b03f7ceee5333d640e3da9166  l4s-l4steam-6.12.y.zip' |
  sha256sum -c - &&
  unzip -n l4s-l4steam-6.12.y.zip
```

- Install the kernel and update GRUB:
```
(
  cd "$HOME/prague-kernel" || exit 1
  mapfile -t images < <(find . -type f -name 'linux-image-*_amd64.deb' ! -name '*-dbg_*')

  if [ "${#images[@]}" -ne 1 ]; then
    printf 'Expected one kernel image; found %s\n' "${#images[@]}"
    find . -type f -name '*.deb' -print
    exit 1
  fi

  sudo apt install "${images[0]}" && sudo update-grub
)
```
```
sudo reboot
```

- Verify TCP Prague after reconnecting
```
uname -r
sudo modprobe tcp_prague
sysctl net.ipv4.tcp_available_congestion_control
sysctl net.ipv4.tcp_ecn_option
```

- After reboot, create `ue1` namespace again:
```
sudo ip netns add ue1
```

- Bring up the core network again:
```
cd /opt/ocudu/docker
docker compose up 5gc
```

- Enable Prague and AccECN:
```
docker exec open5gs_5gc sysctl -w net.ipv4.tcp_ecn=3 net.ipv4.tcp_congestion_control=prague
sudo ip netns exec ue1 sysctl -w net.ipv4.tcp_ecn=3 net.ipv4.tcp_congestion_control=prague
```

- To bring up the baseline RAN:
```
sudo /local/l4span/build-baseline/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-baseline/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```

- Create the Prague results folder:
```
mkdir -p /local/l4span/results/prague-downlink-300s
```

### Baseline RAN

- To bring up the baseline RAN:
```
sudo /local/l4span/build-baseline/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-baseline/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```
- Start the `iperf3` server:
```
docker exec open5gs_5gc iperf3 -s -B 10.45.1.1
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  docker exec open5gs_5gc ss -tin 'sport = :5201'
  sleep 0.2
done | tee /local/l4span/results/prague-downlink-300s/baseline-01-ss.txt
```
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -R -t 300 | tee /local/l4span/results/prague-downlink-300s/baseline-01-iperf.txt
```
- Ping UE:
```
docker exec open5gs_5gc ping -D -c 300 10.45.1.2 | tee /local/l4span/results/prague-downlink-300s/baseline-01-ping.txt
```

*Issue:* To be able to kill `iperf`:
```
docker exec open5gs_5gc pgrep -a -x iperf3
docker exec open5gs_5gc kill -TERM <PID>
```

- To keep the queue occupancy log:
```
sudo cp /tmp/du.log /local/l4span/results/prague-downlink-300s/baseline-01-du.log
grep -m 5 'queued_bytes=' /local/l4span/results/prague-downlink-300s/baseline-01-du.log
```

* Transfer experiment results:
```
scp -r gulec@pc720.emulab.net:/local/l4span/results/prague-downlink-300s .
```

### L4Span RAN

- To bring up the L4Span RAN:
```
sudo /local/l4span/build-l4span/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-l4span/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```
- Start the `iperf3` server:
```
docker exec open5gs_5gc iperf3 -s -B 10.45.1.1
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  docker exec open5gs_5gc ss -tin 'sport = :5201'
  sleep 0.2
done | tee /local/l4span/results/prague-downlink-300s/l4span-01-ss.txt
```
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -R -t 300 | tee /local/l4span/results/prague-downlink-300s/l4span-01-iperf.txt
```
- Ping UE:
```
docker exec open5gs_5gc ping -D -c 300 10.45.1.2 | tee /local/l4span/results/prague-downlink-300s/l4span-01-ping.txt
```

*Issue:* To be able to kill `iperf`:
```
docker exec open5gs_5gc pgrep -a -x iperf3
docker exec open5gs_5gc kill -TERM <PID>
```
- To keep the queue occupancy log:
```
sudo cp /tmp/du.log /local/l4span/results/prague-downlink-300s/l4span-01-du.log
grep -m 5 'queued_bytes=' /local/l4span/results/prague-downlink-300s/l4span-01-du.log
```

* Transfer experiment results:
```
scp -r gulec@YOUR-NODE:/local/l4span/results/prague-downlink-300s .
```

* To run and analyze the logs of this downlink 300-seconds TCP CUBIC runs, run the following:
```
python3 summarize.py prague-downlink-300s
```


## TCP Prague Uplink Comparison

- Create the Prague results folder:
```
mkdir -p /local/l4span/results/prague-uplink-300s
```

- Add RLC logging to `ue.conf`.
```
[log]
rlc_level = debug
rlc_hex_limit = 0
filename = /tmp/ue.log
```

### Baseline RAN

- To bring up the baseline RAN:
```
sudo /local/l4span/build-baseline/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-baseline/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```
- Start the `iperf3` server:
```
docker exec open5gs_5gc iperf3 -s -B 10.45.1.1
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  sudo ip netns exec ue1 ss -tin 'dport = :5201'
  sleep 0.2
done | tee /local/l4span/results/prague-uplink-300s/baseline-01-ss.txt
```
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -t 300 | tee /local/l4span/results/prague-uplink-300s/baseline-01-iperf.txt
```
- Ping UE:
```
sudo ip netns exec ue1 ping -D -c 300 10.45.1.1 | tee /local/l4span/results/prague-uplink-300s/baseline-01-ping.txt
```

*Issue:* To be able to kill `iperf`:
```
docker exec open5gs_5gc pgrep -a -x iperf3
docker exec open5gs_5gc kill -TERM <PID>
```

<!-- - To keep the queue occupancy log:
```
sudo cp /tmp/du.log /local/l4span/results/prague-downlink-300s/baseline-01-du.log
grep -m 5 'queued_bytes=' /local/l4span/results/prague-downlink-300s/baseline-01-du.log
``` -->
- To keep the queue occupancy log:
```
sudo cp /tmp/ue.log /local/l4span/results/prague-uplink-300s/baseline-01-ue.log
```

* Transfer experiment results:
```
scp -r gulec@pc720.emulab.net:/local/l4span/results/prague-uplink-300s .
```

### L4Span RAN

- To bring up the L4Span RAN:
```
sudo /local/l4span/build-l4span/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-l4span/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```
- Start the `iperf3` server:
```
docker exec open5gs_5gc iperf3 -s -B 10.45.1.1
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  sudo ip netns exec ue1 ss -tin 'dport = :5201'
  sleep 0.2
done | tee /local/l4span/results/prague-uplink-300s/l4span-01-ss.txt
```
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -t 300 | tee /local/l4span/results/prague-uplink-300s/l4span-01-iperf.txt
```
- Ping UE:
```
sudo ip netns exec ue1 ping -D -c 300 10.45.1.1 | tee /local/l4span/results/prague-uplink-300s/l4span-01-ping.txt
```

*Issue:* To be able to kill `iperf`:
```
docker exec open5gs_5gc pgrep -a -x iperf3
docker exec open5gs_5gc kill -TERM <PID>
```
<!-- - To keep the queue occupancy log:
```
sudo cp /tmp/du.log /local/l4span/results/prague-downlink-300s/l4span-01-du.log
grep -m 5 'queued_bytes=' /local/l4span/results/prague-downlink-300s/l4span-01-du.log
``` -->

- To keep the queue occupancy log:
```
sudo cp /tmp/ue.log /local/l4span/results/prague-uplink-300s/l4span-01-ue.log
```

* Transfer experiment results:
```
scp -r gulec@pc720.emulab.net:/local/l4span/results/prague-uplink-300s .
```

* To run and analyze the logs of this downlink 300-seconds TCP CUBIC runs, run the following:
```
python3 summarize.py prague-uplink-300s
```
