apt install -y chrony

nano /etc/chrony/chrony.conf
local stratum 4
allow 4.4.4.0/24
allow 3.3.3.0/24

![image](https://user-images.githubusercontent.com/105817116/169158566-cb20d8b9-ee3a-4980-ad00-94c1a7eb9f45.png)

systemctl restart chronyd

Win + R

mmc

![image](https://user-images.githubusercontent.com/105817116/169158599-549d899c-20cd-45af-91ec-9460b1b093eb.png)


![image](https://user-images.githubusercontent.com/105817116/169158625-412f0a4d-b9c2-4c8d-9586-9837d14b310b.png)

![image](https://user-images.githubusercontent.com/105817116/169158633-3eede084-b334-4d95-99d1-417f35a48a74.png)


![image](https://user-images.githubusercontent.com/105817116/169158661-b5b209a3-cbdb-4be8-8ae0-2442dc1beea5.png)


![image](https://user-images.githubusercontent.com/105817116/169158675-56c506ba-a58c-42f3-bd4f-d9f56471a937.png)


Включаем всё что тут есть (потому что не жалко)
![image](https://user-images.githubusercontent.com/105817116/169158699-0f8e241d-7fd8-4163-8d12-fb96e4ea9b26.png)


![image](https://user-images.githubusercontent.com/105817116/169158725-d3e11ccc-dce6-45f6-93c8-4ffac26c208f.png)

![image](https://user-images.githubusercontent.com/105817116/169158817-be31b8ed-def1-490c-a9d4-c97ced6013ce.png)


![image](https://user-images.githubusercontent.com/105817116/169158838-a0fc9776-ffb4-49bd-b487-1d6edaabd6bc.png)


![image](https://user-images.githubusercontent.com/105817116/169158872-70b3a039-c2f1-4e4b-9ff2-7d1e6386f536.png)

![image](https://user-images.githubusercontent.com/105817116/169158896-3294c89e-46d1-4f0a-87f4-13e240489f6a.png)

В самом низу

![image](https://user-images.githubusercontent.com/105817116/169158924-dfaea307-34fa-4ec0-9c11-85715dd38968.png)

![image](https://user-images.githubusercontent.com/105817116/169158946-a50f6656-987a-4eb0-9e21-dcfc8432b5b6.png)

И дополнительно синхронизируем в ручную

![image](https://user-images.githubusercontent.com/105817116/169158971-494c234a-e1cd-4ded-b462-874e96b8e09b.png)

![image](https://user-images.githubusercontent.com/105817116/169158985-74f35a1a-f0e1-4c5b-a1d2-d962366224d0.png)

![image](https://user-images.githubusercontent.com/105817116/169159002-5ac454a9-1b08-4eda-b6b5-d10862c9c762.png)

CLI
На клиенте всё тоже самое

![image](https://user-images.githubusercontent.com/105817116/169159022-5f1885bb-05d1-40b7-9218-0aa4eddf3e06.png)

Cisco router

ip domain name int.demo.wsr

ip name-server 192.168.100.200

ntp server ntp.int.demo.wsr

Cisco router

ip domain name int.demo.wsr

ip name-server 192.168.100.200

ntp server ntp.int.demo.wsr


Настройка синхронизации на любом веб серваке
apt install -y chrony

nano /etc/chrony/chrony.conf

закомментируем старый пул «#» 
pool ntp.int.demo.wsr iburst
allow 192.168.100.0/24

![image](https://user-images.githubusercontent.com/105817116/169159081-e3b52fb1-bf19-4fdd-8473-e91fed151517.png)


systemctl restart chrony
















































