curl -sfL [https://get.k3s.io](https://vk.com/away.php?utf=1&to=https%3A%2F%2Fget.k3s.io) | sh -

sudo k3s kubectl get node





Create kubectl









kubectl

@@ -0,0 +1,12 @@

kubectl run "name" —image="image" [#запуск](https://vk.com/im?sel=386861292&st=%23%D0%B7%D0%B0%D0%BF%D1%83%D1%81%D0%BA) пода

kubectl run hello —image=tomcat

kubectl run hello —image=tomcat —port=80 [#Открываем](https://vk.com/im?sel=386861292&st=%23%D0%9E%D1%82%D0%BA%D1%80%D1%8B%D0%B2%D0%B0%D0%B5%D0%BC) 80 порт в нашем поде

kubectl get pods [#просмотр](https://vk.com/im?sel=386861292&st=%23%D0%BF%D1%80%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80) подов

kubectl delete pods "name" [#Удаление](https://vk.com/im?sel=386861292&st=%23%D0%A3%D0%B4%D0%B0%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5) пода

kubectl delete pods hello

kubectl describe pods hello [#Полная](https://vk.com/im?sel=386861292&st=%23%D0%9F%D0%BE%D0%BB%D0%BD%D0%B0%D1%8F) информация о поде

kubectl exec hello "command" [#Выполнение](https://vk.com/im?sel=386861292&st=%23%D0%92%D1%8B%D0%BF%D0%BE%D0%BB%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5) определённой команды на нашем поде

kubectl exec hello date

kubectl exec -it hello shell[#Интерактивный](https://vk.com/im?sel=386861292&st=%23%D0%98%D0%BD%D1%82%D0%B5%D1%80%D0%B0%D0%BA%D1%82%D0%B8%D0%B2%D0%BD%D1%8B%D0%B9) запуск термианала нашего пода

kubectl logs hello [#просмотр](https://vk.com/im?sel=386861292&st=%23%D0%BF%D1%80%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80) логов пода

kubectl port-forward hello 123:80 [#Проброс](https://vk.com/im?sel=386861292&st=%23%D0%9F%D1%80%D0%BE%D0%B1%D1%80%D0%BE%D1%81) портов



deployment [#Сет](https://vk.com/im?sel=386861292&st=%23%D0%A1%D0%B5%D1%82) дубликатов подов

deployment [#Сет](https://vk.com/im?sel=386861292&st=%23%D0%A1%D0%B5%D1%82) дубликатов подов. Грубо говоря, деплоймент распределяет наргрузку между нашими подами. Если нода с рабочим подом сдохнет, деплой создаст копию пода на другой ноде.

kubectl create deployment first-deployment —image tomcat [#создание](https://vk.com/im?sel=386861292&st=%23%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5) деплоя

Scaling deploy[#создание](https://vk.com/im?sel=386861292&st=%23%D1%81%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5) дубликата пода

kubectl scale deploy first-deployment —replicas 4

[#При](https://vk.com/im?sel=386861292&st=%23%D0%9F%D1%80%D0%B8) удалении пода, будет мгновенно запускаться заместо него ещё один под. Т.е реплика сет постоянно будет держать запущенными 4 пода. Если удаляем один под, сразу же запускается другой под.

kubectl autoscale deploy first —min=4 —max=6 —cpu=80

kubectl rollout status deploy/first [#Просмотр](https://vk.com/im?sel=386861292&st=%23%D0%9F%D1%80%D0%BE%D1%81%D0%BC%D0%BE%D1%82%D1%80) статуса нашего деплоя

kubectl rollout undo deploy/firs [#возврат](https://vk.com/im?sel=386861292&st=%23%D0%B2%D0%BE%D0%B7%D0%B2%D1%80%D0%B0%D1%82) нашего деплоя на предыдущую версию (если был апдейт)

kubectl set image deploy/first tomcat=tomcat:latest —record [#Обновление](https://vk.com/im?sel=386861292&st=%23%D0%9E%D0%B1%D0%BD%D0%BE%D0%B2%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5) наших подов.

kubectl rollout undo deploy/first [#возврат](https://vk.com/im?sel=386861292&st=%23%D0%B2%D0%BE%D0%B7%D0%B2%D1%80%D0%B0%D1%82) нашего деплоя на предыдущую версию (если был апдейт)

kubectl rollout history deploy/first [#История](https://vk.com/im?sel=386861292&st=%23%D0%98%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F) обновлений подов.

kubectl rollout undo deploy/first —to-revision=2 [#Откат](https://vk.com/im?sel=386861292&st=%23%D0%9E%D1%82%D0%BA%D0%B0%D1%82) нашего пода на 2 версию



nano NAME.yaml



Traefic-Ingress





apiVersion: [networking.k8s.io/v1](https://vk.com/away.php?utf=1&to=http%3A%2F%2Fnetworking.k8s.io%2Fv1)

kind: Ingress

metadata:

name: wordpress

spec:

rules:

- host: [wordpress.lol](https://vk.com/away.php?utf=1&to=http%3A%2F%2Fwordpress.lol)

http:

paths:

- pathType: Prefix

path: /

backend:

service:

name: wordpress

port:

number: 80















Хотя у каждого пода есть уникальный IP-адрес, эти IP-адреса не доступны за пределами кластера без использования сервиса. Сервисы позволяют приложениям принимать трафик. Сервисы могут быть по-разному открыты, в зависимости от указанного поля type в ServiceSpec:



ClusterIP (по умолчанию) - открывает доступ к сервису по внутреннему IP-адресу в кластере. Этот тип делает сервис доступным только внутри кластера.

NodePort - открывает сервис на одном и том же порту каждого выбранного узла в кластере с помощью NAT. Делает сервис доступным вне кластера, используя <NodeIP>:<NodePort>. Является надмножеством ClusterIP.

LoadBalancer - создает внешний балансировщик нагрузки в текущем облаке (если это поддерживается) и назначает фиксированный внешний IP-адрес для сервиса. Является надмножеством NodePort.

ExternalName - открывает доступ к сервису с указанным именем (определённое в поле externalName в сп
[Blog Tool, Publishing Platform, and CMS - WordPress.org](https://vk.com/away.php?to=http%3A%2F%2Fwordpress.lol&el=snippet)
Blog Tool, Publishing Platform, and CMS - WordPress.org
[wordpress.org](https://vk.com/away.php?to=http%3A%2F%2Fwordpress.lol&el=snippet)
ецификации) и возвращает запись CNAME. Прокси не используется. Для этого типа требуется версия kube-dns 1.7 или выше0

#####################################

kubectl expose deploy first —type=ClusterIP —port 80 [#Добавляем](https://vk.com/im?sel=386861292&st=%23%D0%94%D0%BE%D0%B1%D0%B0%D0%B2%D0%BB%D1%8F%D0%B5%D0%BC) сервис ClusterIP в деплой

kubectl get servisec

NAME TYPE CLUSTER-IP EXTERNAL-IP PORT(S) AGE

first ClusterIP 10.99.180.221 <none> 80/TCP 8s

kubernetes ClusterIP 10.96.0.1 <none> 443/TCP 5m35s

kubectl delete services first [#Удаление](https://vk.com/im?sel=386861292&st=%23%D0%A3%D0%B4%D0%B0%D0%BB%D0%B5%D0%BD%D0%B8%D0%B5) сервиса

kubectl expose deploy first —type=NodePort —port 80

kubectl expose deploy first —type=LoadBalancer —port 80



















kubectl create deployment slave —image nginx —replicas=8

kubectl expose deploy slave —type=NodePort —port 80

nano /etc /hosts

192.168.0.27 slave.cum





nano sl.yaml



Traefic-Ingress





apiVersion: [networking.k8s.io/v1nano](https://vk.com/away.php?utf=1&to=http%3A%2F%2Fnetworking.k8s.io%2Fv1nano) etc

kind: Ingress

metadata:

name: gfjhf

spec:

rules:

- host: slave.con

http:

paths:

- pathType: Prefix

path: /

backend:

service:

name: slave

port:

number: 80