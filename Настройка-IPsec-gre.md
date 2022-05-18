Построение защищённого канала связи может быть реализовано на разных уровнях модели. IPsec реализован на [сетевом уровне]. В вопросе выбора уровня реализации защищённого канала несколько противоречивых аргументов: с одной стороны, за выбор верхних уровней говорит их независимость от вида транспортировки (выбора протокола сетевого и канального уровней), с другой стороны, для каждого приложения необходима отдельная настройка и конфигурация. Плюсом в выборе нижних уровней является их универсальность и наглядность для приложений, минусом — зависимость от выбора конкретного протокола (например, [PPP] или [Ethernet]. То, что IPsec располагается на сетевом уровне, является компромиссом в выборе уровня OSI. IPsec использует самый распространённый протокол сетевого уровня — [IP], что делает применение IPsec гибким — он может использоваться для защиты любых протоколов, базирующихся на IP ([TCP] [UDP] и другие). В то же время он прозрачен для большинства приложений



interface Tunne 1

ip address адрес маска

tunnel mode gre ip

tunnel source адрес источника

tunnel destination адрес назначения

router eigrp 6500

и расписываем сети



crypto isakmp policy 1

encr aes

authentication pre-share

hash sha256

group 14


crypto isakmp key TheSecretMustBeAtLeast13bytes address адрес назначения

crypto isakmp nat keepalive 5


crypto ipsec transform-set название esp-aes 256 esp-sha256-hmac

mode tunnel


crypto ipsec profile название

set transform-set название


interface Tunnel1

tunnel mode ipsec ipv4

tunnel protection ipsec profile название

проверка шифрования

show crypto isakmp sa

show crypto ipsec sa
