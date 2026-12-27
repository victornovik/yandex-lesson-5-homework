# Управление трафиком в Minikube

## 1. Запустить кластер с Calico

Установите `minikube` и `kubectl`, как описано в [задании 4](../Task4/README.md#1-подготовить-minikube-и-kubectl).

Для запуска с нуля выберите имя, которое раньше не использовали для Minikube.
Если `propdevelopment-traffic` уже использовалось, задайте новое имя профиля в `PD_PROFILE`.
**Calico** — сетевой плагин Kubernetes. Он подключает поды к сети кластера и применяет правила `NetworkPolicy`, задающие, какие поды могут подключаться друг к другу.

```cmd
set "PD_PROFILE=propdevelopment-traffic-1"
if not exist "%USERPROFILE%\.kube\%PD_PROFILE%" mkdir "%USERPROFILE%\.kube\%PD_PROFILE%"
set "KUBECONFIG=%USERPROFILE%\.kube\%PD_PROFILE%\admin.kubeconfig"
minikube start -p %PD_PROFILE% --driver=docker --cni=calico --kubernetes-version=v1.36.1 --cpus=2 --memory=4096
```

После успешного запуска кластера дождитесь готовности всех нод и CoreDNS:

```cmd
kubectl config use-context %PD_PROFILE%
kubectl wait --for=condition=Ready node/%PD_PROFILE% --timeout=120s
kubectl -n kube-system rollout status deployment/coredns --timeout=120s
```

## 2. Развернуть четыре сервиса

Создайте пространство имён `task5`.
Каждая команда `kubectl run` создаёт под на основе образа `nginx:alpine` с меткой `role` и одноимённый `service`, слушающий порт 80.

```cmd
kubectl create namespace task5
kubectl config set-context --current --namespace=task5
kubectl run front-end-app --image=nginx:alpine --labels role=front-end --expose --port 80
kubectl run back-end-api-app --image=nginx:alpine --labels role=back-end-api --expose --port 80
kubectl run admin-front-end-app --image=nginx:alpine --labels role=admin-front-end --expose --port 80
kubectl run admin-back-end-api-app --image=nginx:alpine --labels role=admin-back-end-api --expose --port 80
kubectl wait --for=condition=Ready pod --all --timeout=180s
kubectl get pods,services
```

## 3. Применить сетевые политики

Сетевые политики разрешают TCP-соединения на порт 80 в обоих направлениях внутри каждой пары: `front-end` ↔ `back-end-api` и `admin-front-end` ↔ `admin-back-end-api`.

```cmd
kubectl apply -f non-admin-api-allow.yaml
kubectl get networkpolicy
```

## 4. Проверить трафик

Образ `nginx:alpine` содержит `wget` для проверки HTTP-соединений изнутри самих подов.
Из каждого пода обратитесь к сервису своей пары. Все команды должны вывести корневую страницу Nginx.

```cmd
kubectl exec front-end-app -- wget -qO- -T 2 http://back-end-api-app
kubectl exec back-end-api-app -- wget -qO- -T 2 http://front-end-app
kubectl exec admin-front-end-app -- wget -qO- -T 2 http://admin-back-end-api-app
kubectl exec admin-back-end-api-app -- wget -qO- -T 2 http://admin-front-end-app
```

Затем проверьте **запрещенные** обращения между парами. Они не должны сработать.

```cmd
kubectl exec front-end-app -- wget -qO- -T 2 http://admin-back-end-api-app
kubectl exec back-end-api-app -- wget -qO- -T 2 http://admin-front-end-app
kubectl exec admin-front-end-app -- wget -qO- -T 2 http://back-end-api-app
kubectl exec admin-back-end-api-app -- wget -qO- -T 2 http://front-end-app
```

## 6. Удаление кластера

Чтобы остановить кластер с сохранением данных

```cmd
minikube -p %PD_PROFILE% stop
```

Чтобы полностью удалить кластер вместе с Docker-контейнером и его томами

```cmd
minikube delete -p %PD_PROFILE%
```
