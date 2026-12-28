# Ролевой доступ в Minikube

## 1. Подготовить `minikube` и `kubectl`

```cmd
winget install --id Kubernetes.minikube --exact --version 1.39.0 --source winget
winget install --id Kubernetes.kubectl --exact --version 1.36.1 --source winget
```

После установки закройте и снова откройте терминал, чтобы обновился `PATH`.
Откройте `cmd.exe`, перейдите в папку `Task4` и проверьте инструменты.

```cmd
minikube version
kubectl version --client
```

## 2. Запустить кластер Minikube

Для запуска с нуля выберите имя, которое раньше не использовали для Minikube.
Ниже используется `propdevelopment-rbac-1`.
Если имя уже занято профилем (`minikube profile list`) или оставшимся томом Docker (`docker volume ls`), задайте другое имя в переменной окружения `PD_PROFILE`.

```cmd
set "PD_PROFILE=propdevelopment-rbac-1"
if not exist "%USERPROFILE%\.kube\%PD_PROFILE%" mkdir "%USERPROFILE%\.kube\%PD_PROFILE%"
set "KUBECONFIG=%USERPROFILE%\.kube\%PD_PROFILE%\admin.kubeconfig"
minikube start -p %PD_PROFILE% --driver=docker --kubernetes-version=v1.36.1 --cpus=2 --memory=4096
```

После успешного запуска проверьте ноду `propdevelopment-rbac-1` — она должна перейти в состояние `Ready`.

```cmd
kubectl get nodes
```

## 3. Создать пространства имён и применить RBAC

При повторном запуске пропустите создание уже существующих пространств имён и учётных записей.

```cmd
kubectl create ns pd-sales
kubectl create ns pd-housing
kubectl create ns pd-finance
kubectl create ns pd-data
kubectl create ns pd-integrations
kubectl create ns pd-rbac-users
kubectl apply -f role.yaml -f role-binding.yaml
```

## 4. Создать четыре учётные записи

В кластере создаются 4 аккаунта для [четырех ролей](roles.md) с временными токенами.

```cmd
kubectl -n pd-rbac-users create sa victor
kubectl -n pd-rbac-users create sa anna
kubectl -n pd-rbac-users create sa dmitry
kubectl -n pd-rbac-users create sa olga
```

Следующая команда создаёт отдельный контекст для каждой учётной записи с токеном на один час.
Если токены истекут, выполните блок заново.

```cmd
for %U in (victor anna dmitry olga) do (
    for /f "delims=" %T in ('kubectl --context=%PD_PROFILE% -n pd-rbac-users create token %U --duration=1h') do @kubectl config set-credentials %U --token=%T
    kubectl config set-context %U --cluster=%PD_PROFILE% --user=%U
    kubectl --context=%U auth whoami
)
```

## 5. Проверить настроенные права

В каждом блоке первая проверка должна вернуть `yes`, остальные — `no`.

```cmd
kubectl --context=victor auth can-i list nodes
kubectl --context=victor auth can-i list secrets -A

kubectl --context=anna auth can-i list pods -n pd-sales
kubectl --context=anna auth can-i list pods -n pd-housing

kubectl --context=dmitry auth can-i patch limitranges -n pd-sales
kubectl --context=dmitry auth can-i patch limitranges -n kube-system

kubectl --context=olga auth can-i get secrets/smart-home-partner-api -n pd-integrations
kubectl --context=olga auth can-i get secrets/another-secret -n pd-integrations
kubectl --context=olga auth can-i list secrets -n pd-integrations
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
