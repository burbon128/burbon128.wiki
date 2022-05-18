ISP
apt-cdrom add
apt install -y bind9

создаём папку в которой будут хранится наши DNS записи
копируем в неё db.local, чтоб использовать как шаблон
рекурсивно меняем владельца папки dns

mkdir /opt/dns
cp /etc/bind/db.local /opt/dns/demo.db
chown -R bind:bind /opt/dns

прописываем разрешение для папки dns в apparmor
nano /etc/apparmor.d/usr.sbin.named
	    /opt/dns/** rw,

![image](https://user-images.githubusercontent.com/105817116/169146862-35cf2124-6a64-4d36-8c73-5d4a09d6f99e.png)












