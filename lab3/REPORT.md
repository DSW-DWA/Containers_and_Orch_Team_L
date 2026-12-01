# Отчет по лабораторной работе № 3

## Kubernetes: PostgreSQL и Nextcloud

**Команда:** Team L 

## 1. Цель работы

Установить локальный кластер Kubernetes на macOS с помощью Minikube и развернуть приложение Nextcloud с базой PostgreSQL. Настроить ConfigMap, Secret, Service, Deployment, а также пробы Liveness и Readiness.

## 2. Среда выполнения

- Mac: `Mac17,9`, Apple M5 Pro (`arm64`)
- macOS: `27.2.1`
- Docker Desktop: `4.92.0`
- Minikube: `v1.39.0`, драйвер Docker
- Kubernetes: `v1.37.0`, клиент `kubectl v1.37.3`
- PostgreSQL: `14.25`, Nextcloud с Apache: `33.0.11`

Запустили профиль `minikube` в Docker. Узел в состоянии `Ready`. Класс хранения `standard`.

Скриншоты 1-4, 6 сделаны из Terminal на macOS при выполнении команд. Скриншоты 5 и 7 сделаны в Chrome.

**Скриншот 1. Контекст `minikube`.**

![Кластер Minikube запущен](screenshots/2026-12-01/01-cluster.png)

## 3. Выполнение работы

### 3.1. Создание ресурсов Kubernetes

Развернули манифесты в новом namespace `lab3`. Имя базы хранится в `postgres-configmap`. PostgreSQL и Nextcloud получают `POSTGRES_USER` и `POSTGRES_PASSWORD` из общего `postgres-secret`. Настройки приложения находятся в `nextcloud-configmap`, а учетные данные для входа в `nextcloud-secret`. Nextcloud выполняет `SELECT 1` через `postgres-service` и пропускает запуск приложения после успешного подключения.

Nextcloud сохраняет конфигурацию и файлы в PVC `nextcloud-data` и обновляется по `Recreate`. БД PostgreSQL хранится в `emptyDir`, срок жизни которого равен сроку жизни pod. Сервис PostgreSQL работает внутри кластера как `ClusterIP`, а сервис Nextcloud доступен через `NodePort`.

Команды из каталога `lab3`.

```sh
kubectl --context=minikube create namespace lab3
kubectl --context=minikube -n lab3 apply -f manifests/
```

**Скриншот 2. ConfigMap, Secret, Service, PVC, Deployment и pod в namespace `lab3`.**

![Созданные ресурсы Kubernetes](screenshots/2026-12-01/02-resources.png)

Оба Deployment завершили rollout. У каждого pod был статус `1/1 Running` и `0` перезапусков. PVC `nextcloud-data` получил статус `Bound`.

**Скриншот 3. Оба pod в состоянии `1/1 Running`.**

![Готовность PostgreSQL и Nextcloud](screenshots/2026-12-01/03-pods-ready.png)

### 3.2. Проверка проб

Проверки используют `/status.php`. Startup даёт установке время на запуск Apache. Liveness проверяет HTTP-ответ. Readiness читает JSON и проверяет, что Nextcloud установлен, вышел из режима обслуживания и не ждёт миграций базы. Во время проверки сервис вернул `installed: true`, `maintenance: false` и `needsDbUpgrade: false`.

**Скриншот 4. Пробы в выводе `kubectl --context=minikube -n lab3 describe pod -l app=nextcloud`.**

![Настройки проб Nextcloud](screenshots/2026-12-01/04-probes.png)

### 3.3. Проверка веб-интерфейса

Открыли Nextcloud через локальный туннель Minikube. После входа под учётной записью лабораторной открыли раздел «Файлы».

```sh
minikube -p minikube service nextcloud -n lab3 --url
```

**Скриншот 5. Раздел «Файлы» в Nextcloud после входа.**

![Веб-интерфейс Nextcloud](screenshots/2026-12-01/05-nextcloud.png)

### 3.4. Масштабирование PostgreSQL

В отдельном namespace `lab3-scale-anexst` развернули копию приложения с теми же манифестами. Страница входа возвращала HTTP `200`, в базе были таблица `oc_migrations` и роль `oc_admin`.

Уменьшили число реплик PostgreSQL до `0` и дождались удаления pod. Затем вернули `1` реплику и дождались готовности нового pod. PVC Nextcloud остался в состоянии `Bound`. Запрос вернул `NULL` в столбцах таблицы миграций и роли `oc_admin`. При повторном открытии страницы входа сервер вернул HTTP `500`.

**Скриншот 6. Состояние базы и ответ Nextcloud до и после масштабирования.**

![Вывод эксперимента с PostgreSQL](screenshots/2026-12-01/06-scale-experiment.png)

**Скриншот 7. Ошибка при открытии Nextcloud после создания пустой базы.**

![Ошибка HTTP 500 в тестовом Nextcloud](screenshots/2026-12-01/07-nextcloud-after-scale.png)

## 4. Ответы на вопросы

### 4.1. Важен ли порядок применения манифестов? Почему?

Порядок влияет на готовность, даже если Kubernetes принял все манифесты. Для запуска pod нужны ConfigMap и Secret, на которые он ссылается. Nextcloud также ждёт выделения тома и доступности базы.

### 4.2. Что происходит при масштабировании PostgreSQL до 0 и обратно до 1?

При масштабировании до нуля Kubernetes удаляет pod PostgreSQL вместе с `emptyDir`. Новый pod инициализирует пустую базу. Nextcloud хранит в PVC параметры прежней установки, включая подключение от имени `oc_admin`. В новой базе этой роли и таблиц нет, поэтому открытие страницы входа закончилось HTTP `500`.

## 5. Итог

В Minikube на macOS развернули PostgreSQL и Nextcloud, передали настройки через ConfigMap и Secret и проверили три пробы Nextcloud. Доступность основного экземпляра подтвердили входом в раздел «Файлы». Эксперимент показал, что готовый pod с новой пустой базой не восстанавливает данные прежней установки Nextcloud.

## 6. Файлы проекта

- [`README.md`](README.md) — инструкция по выполнению лабораторной на macOS.
- [`manifests/`](manifests/) — Kubernetes-манифесты.
- [`screenshots/2026-12-01/`](screenshots/2026-12-01/) — скриншоты этого запуска и эксперимента.
