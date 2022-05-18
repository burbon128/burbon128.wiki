systemctl restart bind9
RL
Настраиваем трансляцию DNS (53 порт - DNS)
ip nat inside source static tcp IPадрес днссервера 53 4.4.4.100 53
ip nat inside source static udp IPадрес днссервера 53 4.4.4.100 53