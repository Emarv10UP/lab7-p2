# Лабораторная работа 7 (часть 1). ToDo backend в minikube

Студент: ФИО, группа

## Задание 1. Запуск minikube

![Скрин 1](img/screen1.png)

- **Сколько узлов в кластере?** Один узел — `minikube`, он одновременно control plane и рабочий узел.
- **Компоненты control plane в kube-system:** `kube-apiserver-minikube` (API кластера), `etcd-minikube` (хранилище состояния), `kube-scheduler-minikube` (выбирает узел для Pod), `kube-controller-manager-minikube` (контроллеры).

## Задание 2. Pod без Deployment

![Скрин 2](img/screen2.png)

- **Появился ли Pod снова после удаления? Почему?** Нет. Pod создан напрямую, им не управляет ни один контроллер (ReplicaSet/Deployment), поэтому восстанавливать его некому.

## Задание 3. Deployment + Service

![Скрин 3 — kubectl get all](img/screen3.png)

![Скрин 4 — ответ backend](img/screen4.png)

## Задание 4. Самовосстановление

![Скрин 5 — kubectl get pods -w](img/screen5.png)

- **Совпадает ли имя нового Pod со старым?** Нет. Имя состоит из имени Deployment, хеша ReplicaSet и нового случайного суффикса.
- **Кто создал новый Pod и почему? Отличие от задания 2?** Новый Pod создал ReplicaSet, которым управляет Deployment: он видит, что Pod-ов 1 вместо `replicas: 2`, и создаёт недостающий. В задании 2 у Pod не было контроллера, поэтому он не вернулся.
