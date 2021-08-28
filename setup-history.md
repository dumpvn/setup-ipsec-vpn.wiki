
```bash
yum update
yum repolist
amazon-linux-extras install epel -y
yum repolist
yum update
wget https://git.io/vpnsetup-amzn -O vpn.sh
vim vpn.sh
VPN_IPSEC_PSK='12345678901234567890' VPN_USER='xuser' VPN_PASSWORD='xpassword' sh vpn.sh
# dec XvMi1SZfkQheEfuaUlalrXWeOmA31VX/9zCtBW23tavGJdvgUT+30//HFV2BvqnTh9fe0LvlL4onSFc1DqEJjfwljwtmzKtUOskvjI31FqnSklntlZFcK1zatI+ghBtK
cd /opt/src
vim ikev2.sh
cat ikev2.sh
./ikev2.sh --auto
cat /root/vpnclient.sswan
cat /root/vpnclient.mobileconfig
cat /root/vpnclient.p12
```
