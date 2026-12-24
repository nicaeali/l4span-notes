# L4Span Notes

- After copying the disk image, `docker` was not opened. OpenCode recommended this:
```
getent group docker
```
```
sudo groupadd --system docker  # Only if getent printed nothing
sudo systemctl start docker.socket docker.service
sudo docker ps
```

- Add user to the `docker` group:
```
sudo usermod -aG docker gulec
```

Log out after that.

- List the named network namespaces, and create namespace for `ue1` if it does not exist:
```
ip netns list
sudo ip netns add ue1
```

- Bring up the 5G core:
```
cd /opt/ocudu/docker
sudo docker compose up 5gc
```

- Get the route for the AMF:
```
ip route get 10.53.1.2
```
This is AMF's IP address. Host bridge's address is 10.53.1.1

---

## Deployment Notes - skip if you are using already deployed profile

- Create a directory on the node:
```
sudo mkdir /local/l4span
sudo chown "$(id -un)" /local/l4span
cd /local/l4span
mkdir results
```

- Clone and build baseline srsRAN:
```
cd /local/l4span
git clone https://github.com/srsran/srsRAN_Project.git srsran-baseline
git -C srsran-baseline checkout 9d5dd742a70e82c0813c34f57982f9507f1b6d5d
cmake -S srsran-baseline -B build-baseline -DENABLE_ZEROMQ=ON
cmake --build build-baseline --target srscu srsdu
```

- Clone and build L4Span srsRAN:
```
git clone https://github.com/PrincetonUniversity/L4Span.git srsran-l4span
git -C srsran-l4span checkout 8b39e8c53a304191a8dc9e528ab22460a6e4e344
cmake -S srsran-l4span -B build-l4span -DENABLE_ZEROMQ=ON
cmake --build build-l4span --target srscu srsdu
```

- Create CU/DU yaml files. They will be different from the L4Span repository since we are doing simulated RF experiments.
```
cd /local/l4span
cat > cu.yml <<'YAML'
cu_cp:
  amf:
    addr: 10.53.1.2
    bind_addr: 10.53.1.1
    supported_tracking_areas:
      - tac: 7
        plmn_list:
          - plmn: "00101"
            tai_slice_support_list:
              - sst: 1
  f1ap:
    bind_addr: 127.0.10.1
cu_up:
  nru:
    bind_addr: 127.0.10.1
  upf:
    bind_addr: 10.53.1.1
YAML

cat > du.yml <<'YAML'
f1ap:
  cu_cp_addr: 127.0.10.1
  bind_addr: 127.0.10.3
nru:
  bind_addr: 127.0.10.3
ru_sdr:
  device_driver: zmq
  device_args: tx_port=tcp://127.0.0.1:2000,rx_port=tcp://127.0.0.1:2001
  srate: 11.52
cell_cfg:
  dl_arfcn: 368500
  band: 3
  channel_bandwidth_MHz: 10
  common_scs: 15
  plmn: "00101"
  tac: 7
  pdcch:
    common:
      ss0_index: 0
      coreset0_index: 6
    dedicated:
      ss2_type: common
      dci_format_0_1_and_1_1: false
  prach:
    prach_config_index: 1
log:
  rlc_level: info
YAML

cp cu.yml cu-mark.yml
cat >> cu-mark.yml <<'YAML'
log:
  mark_level: info
YAML
```

---

## Copying into persistent storage notes

```
df -h / /opt /local/l4span
findmnt -T /opt
findmnt -T /local/l4span
du -sh /local/l4span/build-l4span
find /local/l4span/build-l4span -type f \( -name srscu -o -name srsdu \) -executable -print
```

--- 

## Experiment Notes

- Bring up the CU and DU:
```
sudo /local/l4span/build-l4span/apps/cu/srscu -c /local/l4span/cu.yml
sudo /local/l4span/build-l4span/apps/du/srsdu -c /local/l4span/du.yml
```

- Bring up the UE:
```
sudo /opt/srsRAN_4G/build/srsue/src/srsue /etc/srsran/ue.conf
```

- Change the inactivity timer of UE (default is 120 seconds):
```
cu_cp:
  inactivity_timer: 600  
```
