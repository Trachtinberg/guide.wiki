curl -sfL https://get.k3s.io | sh - 
sudo k3s kubectl get node 


 Create kubectl




kubectl
@@ -0,0 +1,12 @@
kubectl run "name" --image="image" #запуск пода
kubectl run hello --image=tomcat
kubectl run hello --image=tomcat --port=80 #Открываем 80 порт в нашем поде
kubectl get pods #просмотр подов
kubectl delete pods "name" #Удаление пода
kubectl delete pods hello
kubectl describe pods hello #Полная информация о поде
kubectl exec hello "command" #Выполнение определённой команды на нашем поде
kubectl exec hello date
kubectl exec -it hello shell#Интерактивный запуск термианала нашего пода
kubectl logs hello #просмотр логов пода
kubectl port-forward hello 123:80 #Проброс портов

deployment #Сет дубликатов подов
deployment #Сет дубликатов подов. Грубо говоря, деплоймент распределяет наргрузку между нашими подами. Если нода с рабочим подом сдохнет, деплой создаст копию пода на другой ноде. 
kubectl create deployment first-deployment --image tomcat #создание деплоя
Scaling deploy#создание дубликата пода
kubectl scale deploy first-deployment --replicas 4 
#При удалении пода, будет мгновенно запускаться заместо него ещё один под. Т.е реплика сет постоянно будет держать запущенными 4 пода. Если удаляем один под, сразу же запускается другой под.
kubectl autoscale deploy first --min=4 --max=6 --cpu=80
kubectl rollout status deploy/first #Просмотр статуса нашего деплоя
kubectl rollout undo deploy/firs #возврат нашего деплоя на предыдущую версию (если был апдейт)
kubectl set image deploy/first tomcat=tomcat:latest --record #Обновление наших подов. 
kubectl rollout undo deploy/first #возврат нашего деплоя на предыдущую версию (если был апдейт)
kubectl rollout history deploy/first #История обновлений подов.
kubectl rollout undo deploy/first --to-revision=2 #Откат нашего пода на 2 версию

nano NAME.yaml

Traefic-Ingress


apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
        name: wordpress
spec:
        rules:
                - host: wordpress.lol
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
ExternalName - открывает доступ к сервису с указанным именем (определённое в поле externalName в спецификации) и возвращает запись CNAME. Прокси не используется. Для этого типа требуется версия kube-dns 1.7 или выше0
#####################################
kubectl expose deploy first --type=ClusterIP --port 80 #Добавляем сервис ClusterIP в деплой
kubectl get servisec
NAME         TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
first        ClusterIP   10.99.180.221   <none>        80/TCP    8s
kubernetes   ClusterIP   10.96.0.1       <none>        443/TCP   5m35s
kubectl delete services first #Удаление сервиса
kubectl expose deploy first --type=NodePort --port 80
kubectl expose deploy first --type=LoadBalancer --port 80









kubectl create deployment slave --image nginx --replicas=8
kubectl expose deploy slave --type=NodePort --port 80
nano /etc /hosts
	192.168.0.27 slave.cum


nano sl.yaml

Traefic-Ingress


apiVersion: networking.k8s.io/v1nano etc 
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
