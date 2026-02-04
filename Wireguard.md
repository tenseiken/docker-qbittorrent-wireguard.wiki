# How to use Wireguard 
Drop a .conf file from your VPN provider into `/config/wireguard` and start the container. The file must have the name `wg0.conf`, or it will fail to start. In the qBittorrent web UI, go to `Tools -> Options -> Advanced` and set `Network Interface` to `wg0`. This instructs qBittorrent to only use the Wireguard network connection. This is important to prevent IP leaks.

# Wireguard IPv6 issues
If you use Wireguard and also have IPv6 enabled, it is necessary to add the IPv6 range to the `LAN_NETWORK` environment variable.  
Additionally the parameter `--sysctl net.ipv6.conf.all.disable_ipv6=0` also must be added to the `docker run` command.

If you want IPv6 _disabled_, use the parameter `--sysctl net.ipv6.conf.all.disable_ipv6=1`, but also make sure that your wg0.conf file doesn't reference IPv6 in the AllowedIPs line. For example, if you generate a Proton VPN config right now, your allowed IPs line will look something like this:

```
AllowedIPs = 0.0.0.0/0, ::/0
```

To properly disable IPv6, change that line to this:

```
AllowedIPs = 0.0.0.0/0
```
