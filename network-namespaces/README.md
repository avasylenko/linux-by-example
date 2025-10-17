# 🧩 WSL2 Network Namespaces with Bridge and NAT

This guide demonstrates how to create **two fully isolated Linux network namespaces** on **WSL2 Ubuntu**, connect them via a bridge, and enable **Internet access through NAT**.  
It’s a **100% working minimal example** — tested on WSL2.

---

## 🧠 Overview

This setup lets you:
- Simulate multiple hosts or Kubernetes nodes inside WSL2.
- Route traffic between namespaces.
- Provide Internet access via NAT on the WSL host.

The configuration uses:
- `ip netns` for namespaces
- `veth` pairs for virtual interfaces
- `bridge` for L2 connectivity
- `iptables` for NAT and forwarding

---

## ⚙️ Setup Commands

```bash
# Enable IP forwarding
sudo sysctl -w net.ipv4.ip_forward=1
echo "net.ipv4.ip_forward = 1" | sudo tee /etc/sysctl.d/99-forward.conf

# Create namespaces
sudo ip netns add net1
sudo ip netns add net2

# Create veth pairs
sudo ip link add veth-net1 type veth peer name veth-net1-br
sudo ip link add veth-net2 type veth peer name veth-net2-br

# Move one end of each veth into its namespace
sudo ip link set veth-net1 netns net1
sudo ip link set veth-net2 netns net2

# Create bridge on host
sudo ip link add br0 type bridge
sudo ip link set br0 up
sudo ip addr add 10.200.0.1/24 dev br0

# Attach host veth ends to bridge
sudo ip link set veth-net1-br master br0
sudo ip link set veth-net2-br master br0
sudo ip link set veth-net1-br up
sudo ip link set veth-net2-br up

# Configure IPs inside namespaces
sudo ip -n net1 addr add 10.200.0.11/24 dev veth-net1
sudo ip -n net1 link set lo up
sudo ip -n net1 link set veth-net1 up

sudo ip -n net2 addr add 10.200.0.12/24 dev veth-net2
sudo ip -n net2 link set lo up
sudo ip -n net2 link set veth-net2 up

# Allow bridged traffic (WSL workaround)
sudo sysctl -w net.bridge.bridge-nf-call-iptables=0
sudo sysctl -w net.bridge.bridge-nf-call-ip6tables=0
sudo iptables -P FORWARD ACCEPT 2>/dev/null || true
sudo ip6tables -P FORWARD ACCEPT 2>/dev/null || true

# Add default routes
sudo ip -n net1 route replace default via 10.200.0.1
sudo ip -n net2 route replace default via 10.200.0.1

# NAT both namespaces to allow Internet access
sudo iptables -t nat -A POSTROUTING -s 10.200.0.0/24 -o eth0 -j MASQUERADE
```

---

## 🧪 Run Two Shells

Open two separate WSL terminal windows and run:

```bash
# In window 1:
sudo ip netns exec net1 bash

# In window 2:
sudo ip netns exec net2 bash
```

You can now:
- `ping 10.200.0.12` from `net1`
- `ping 8.8.8.8` to verify Internet access

---

## 🧹 Cleanup

To remove all created resources:

```bash
sudo ip netns del net1 2>/dev/null
sudo ip netns del net2 2>/dev/null
sudo ip link set br0 down 2>/dev/null || true
sudo ip link del br0 2>/dev/null || true
```

---

## 🧾 Notes

- Works on **WSL2 Ubuntu 24.04+**
- If you lose Internet connectivity, make sure your `eth0` interface matches the WSL default adapter (`ip route | grep default`).
- You can expand this setup for Kubernetes or container simulation inside WSL2.

---

## 🧰 Example Topology

```
   net1 (10.200.0.11)        net2 (10.200.0.12)
         |                         |
         veth-net1 --- br0 --- veth-net2
                          |
                    (10.200.0.1)
                          |
                        eth0 (NAT to WSL host)
```

---

**Author:** [Oleksandr Vasylenko]  
**License:** MIT  
**Tested on:** WSL2 Ubuntu 24.04 / Kernel 6.6+

