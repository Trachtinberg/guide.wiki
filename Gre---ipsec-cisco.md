Тапология: pc - router - internet(router) -router - pc
Настройка ip на vpcs:
	PC1: ip 192.168.1.2 192.168.1.1 24 	(ip шлюз маска)
Первым шагом является создание нашего туннельного интерфейса на R1:
R1(config)# interface Tunnel0
R1(config-if)# ip address 10.10.10.1 255.255.255.0
R1(config-if)# ip mtu 1400
R1(config-if)# ip tcp adjust-mss 1360
R1(config-if)# tunnel source 1.1.1.1
R1(config-if)# tunnel destination 2.2.2.2
Как только мы завершим настройку R1, маршрутизатор подтвердит создание туннеля и сообщит о его состоянии:
R1#
*May 21 16:33:27.321: %LINEPROTO-5-UPDOWN: Line protocol on Interface Tunnel0, changed state to up
Далее мы должны создать интерфейс Tunnel 0 на R3:
R3(config)# interface Tunnel0
R3(config-if)# ip address 10.10.10.2 255.255.255.0
R3(config-if)# ip mtu 1400
R3(config-if)# ip tcp adjust-mss 1360
R3(config-if)# tunnel source 2.2.2.2
R3(config-if)# tunnel destination 1.1.1.1
Интерфейс туннеля R3 настроен с соответствующим IP-адресом источника и назначения туннеля. Как и в случае с R1, маршрутизатор R3 сообщит нам, что интерфейс Tunnel0 работает:
R3#
*May 21 16:45:30.442: %LINEPROTO-5-UPDOWN: Line protocol on Interface Tunnel0, changed state to up
МАРШРУТИЗАЦИЯ СЕТЕЙ ЧЕРЕЗ ТУННЕЛЬ GRE
На этом этапе обе конечные точки туннеля готовы и могут «видеть» друг друга. Echo icmp от одного конца подтвердит это:

R1# ping 10.10.10.2
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to10.10.10.2, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/2/4 ms
R1#
Опять же, этот результат означает, что две конечные точки туннеля могут видеть друг друга. Рабочие станции в любой сети по-прежнему не смогут достичь другой стороны, если на каждой конечной точке не установлен статический маршрут:
R1(config)# ip route 192.168.2.0 255.255.255.0 10.10.10.2

Та же конфигурация должна быть повторена для R3:
R3(config)# ip route 192.168.1.0 255.255.255.0 10.10.10.1
НАСТРОЙКА ISAKMP

Первым шагом является настройка политики ISAKMP Phase 1:
R1(config)# crypto isakmp policy 1
R1(config-isakmp)# encr 3des
R1(config-isakmp)# hash md5
R1(config-isakmp)# authentication pre-share

R1(config-isakmp)# group 2
R1(config-isakmp)# lifetime 86400

Далее мы собираемся определить Pre Shared Key (PSK) для аутентификации с партнером R1, 2.2.2.2:
R1(config)# crypto isakmp key merionet address 2.2.2.2

PSK ключ партнера установлен на merionet. Этот ключ будет использоваться для всех переговоров ISAKMP с партнером 2.2.2.2 (R3).

СОЗДАНИЕ IPSEC TRANSFORM (ISAKMP PHASE 2 POLICY)
Теперь нам нужно создать набор преобразований, используемый для защиты наших данных. Мы назвали это TS:
R1(config)# crypto ipsec transform-set TS esp-3des esp-md5-hmac
R1(cfg-crypto-trans)# mode transport

Вышеуказанные команды определяют следующее:
•	SP-3DES - метод шифрования
•	MD5 - алгоритм хеширования
•	Установите IPSec в транспортный режим.

Наконец, мы создаем профиль IPSec для соединения ранее определенной конфигурации ISAKMP и IPSec. Мы назвали наш профиль IPSec protect-gre:
R1(config)# crypto ipsec profile protect-gre
R1(ipsec-profile)# set security-association lifetime seconds 86400
R1(ipsec-profile)# set transform-set TS

Теперь мы готовы применить шифрование IPSec к интерфейсу туннеля:
R1(config)# interface Tunnel 0
R1(config-if)# tunnel protection ipsec profile protect-gre

Ну и наконец пришло время применить ту же конфигурацию на R3:
R3(config)# crypto isakmp policy 1
R3(config-isakmp)# encr 3des
R3(config-isakmp)# hash md5
R3(config-isakmp)# authentication pre-share
R3(config-isakmp)# group 2
R3(config-isakmp)# lifetime 86400
 
R3(config)# crypto isakmp key merionet address 1.1.1.1
R3(config)# crypto ipsec transform-set TS esp-3des esp-md5-hmac
R3(cfg-crypto-trans)# mode transport

R3(config)# crypto ipsec profile protect-gre
R3(ipsec-profile)# set security-association lifetime seconds 86400
R3(ipsec-profile)# set transform-set TS

R3(config)# interface Tunnel 0
R3(config-if)# tunnel protection ipsec profile protect-gre

ПРОВЕРКА GRE OVER IPSEC ТУННЕЛЯ
Наконец, наш туннель был зашифрован с помощью IPSec, предоставляя нам столь необходимый уровень безопасности. Чтобы проверить и проверить это, все, что требуется, это попинговать другой конец и заставить туннель VPN IPSec подойти и начать шифрование/дешифрование наших данных:
R1# ping 192.168.2.1
Type escape sequence to abort.
Sending 5, 100-byte ICMP Echos to 192.168.2.1, timeout is 2 seconds:
!!!!!
Success rate is 100 percent (5/5), round-trip min/avg/max = 1/3/4 ms

Используя команду show crypto session, мы можем быстро убедиться, что шифрование установлено и выполняет свою работу:
R1# show crypto session
Crypto session current status
Interface: Tunnel0
Session status: UP-ACTIVE
Peer: 2.2.2.2 port 500
IKE SA: local 1.1.1.1/500 remote 2.2.2.2/500 Active
IPSEC FLOW: permit 47 host 1.1.1.1 host 2.2.2.2
Active SAs: 2, origin: crypto map
