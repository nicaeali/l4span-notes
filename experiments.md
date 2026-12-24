# Experiment Notes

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

## TCP Downlink Comparison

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
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -R -t 300 | tee /local/l4span/results/baseline-01-iperf.txt
```
- Ping UE:
```
docker exec open5gs_5gc ping -D -c 300 10.45.1.2 | tee /local/l4span/results/baseline-01-ping.txt
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  docker exec open5gs_5gc ss -tin 'sport = :5201'
  sleep 0.2
done | tee /local/l4span/results/baseline-01-ss.txt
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
- UE start one 300-second TCP download:
```
sudo ip netns exec ue1 iperf3 -c 10.45.1.1 -R -t 300 | tee /local/l4span/results/l4span-01-iperf.txt
```
- Ping UE:
```
docker exec open5gs_5gc ping -D -c 300 10.45.1.2 | tee /local/l4span/results/l4span-01-ping.txt
```
- Sample the sender’s TCP stats once per 0.2 second:
```
while true; do
  date +%T.%3N
  docker exec open5gs_5gc ss -tin 'sport = :5201'
  sleep 0.2
done | tee /local/l4span/results/l4span-01-ss.txt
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