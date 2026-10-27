# How to use Wireguard 
Drop a .conf file from your VPN provider into `/config/wireguard` and start the container. The file must have the name `wg0.conf`, or it will fail to start. In the qBittorrent web UI, go to `Tools -> Options -> Advanced` and set `Network Interface` to `wg0`. This instructs qBittorrent to only use the Wireguard network connection. This is important to prevent IP leaks.

# DNS
This software does not offer a suggestion about which DNS resolver service you should use, but you must specify at least one in your `wg0.conf` file in order for name resolution to function. My experience has been that when you save a copy of your Wireguard config file from a VPN provider, it comes with at least one specified in the DNS line, but you can choose more by adding them (separated by commas in order of priority) to the same line. Here is an example `wg0.conf` file that spells it all out:

```
[Interface]
PrivateKey = <your private key goes here>
Address = <IP in CIDR notation>
DNS = <comma-separated list of IPs>

[Peer]
PublicKey = <your public key goes here>
AllowedIPs = <whatever you want to be able to connect, or 0.0.0.0/0 for anything>
Endpoint = <IP>:<port>
```

If you're missing any of these lines odds are you're going to have a problem, but the line starting with `DNS = ` is necessary for name resolution. If the config file you downloaded from your VPN provider doesn't have it, add it in manually before attempting to use it with this software. This isn't a recommendation, but if, for example, you wanted to use Quad9 with Cloudflare as your backup, your DNS line would be `DNS = 9.9.9.9,1.1.1.1`.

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
