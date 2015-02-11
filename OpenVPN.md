####OpenVPN config with CentOS 7

Instructions on how to connect to INFN network through OpenVPN. The objective is that only traffic to a particular server is routed through the VPN, while the rest remains un-tunneled.


Command:
```
sudo openvpn --config config.ovpn
```


config.ovpn
```
[root@tecno6 VPN]# more config.ovpn 
#OpenVPN Server conf
tls-client
client
dev tun
proto udp
tun-mtu 1500
remote 193.206.208.169 5000
pkcs12 ManuelRP.p12
cipher AES-256-CBC
comp-lzo
verb 5
ns-cert-type server
script-security 2

#up /etc/openvpn/update-resolv-conf
#down /etc/openvpn/update-resolv-conf

route-nopull # no trafic is routed through VPN when conection is stablished
route 193.206.208.135  255.255.255.255 vpn_gateway  #just route traffic to INFN
```

Problem in CentOS 7 with MD5 certificates
http://software-engineer.gatsbylee.com/centos7openvpn-verify-error-depth0-errorcertificate-signature-failure/
