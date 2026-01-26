# vyos commands

## basic commands
- `configure to enter configure mode`
- `commit` applies changes
- `save` saves changes
- `exit` exits configure mode

### set hostname
- `set system host-name {hostname}` to set hostname

### set interfaces
- `set interfaces ethernet ethX address {ip/mask}` to set interface ip
- `set interfaces ethernet ethX description {desc}` to set interface description

### routing config
- `set protocols static route 0.0.0.0/0 next-hop {gateway ip}` to route all traffic to def gateway
- `set system name-server {ip}` to set DNS server ip


# syslog config and commands

### rsyslog server side
- rsyslog installed on log server (`sudo dnf install rsyslog -y`)
- configure firewall rules (`sudo firewall-cmd --add-port=514/udp --permanent` and `sudo firewall-cmd --add-port=514/tcp --permanent`)
- edit /etc/rsyslog.conf by uncommenting 'module' and 'input' lines for both UDP and TCP reception
- `sudo systemctl restart rsyslog`
- confirm listeners with `ss -tupan | grep 514`

### rsyslog client side
- rsyslog installed on client (`sudo dnf install rsyslog -y`)
- `sudo touch /etc/rsyslog.d/sec350.conf` and add line "user.notice @172.16.50.5"
- `sudo systemctl restart rsyslog`

# net diagram
<img width="361" height="711" alt="netdiagram1" src="https://github.com/user-attachments/assets/4276e55d-7994-4142-9d2b-6824e31f33fc" />