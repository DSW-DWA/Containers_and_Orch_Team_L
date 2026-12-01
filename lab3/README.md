# ЛР 3. Kubernetes, PostgreSQL и Nextcloud

[Задание](lab3.pdf) · [Отчёт со скриншотами](REPORT.md)

Нужны [Minikube](https://minikube.sigs.k8s.io/docs/start/), `kubectl` и поддерживаемый драйвер Minikube, например Docker.

Перед первым запуском задайте учебные учётные данные в `manifests/*-secret.yaml`. Выполните из каталога `lab3`:

```sh
minikube start
kubectl --context=minikube create namespace lab3
kubectl --context=minikube -n lab3 apply -f manifests/
kubectl --context=minikube -n lab3 rollout status deployment/nextcloud-deployment --timeout=20m
kubectl --context=minikube -n lab3 get pods,pvc
kubectl --context=minikube -n lab3 port-forward service/nextcloud 8080:80
```

Пока работает `port-forward`, откройте [Nextcloud](http://127.0.0.1:8080) и войдите с данными из [`05-nextcloud-secret.yaml`](manifests/05-nextcloud-secret.yaml). Для остановки кластера выполните `minikube stop`.
