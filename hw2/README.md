# ИРВС, ДЗ №2. FastAPI и PostgreSQL в Kubernetes

Команды выполняются из корня репозитория `irvs`. Переменная `KUBECONFIG` указывает на учебный kubeconfig, а `namespace` уже создан.

~~~sh
export namespace=ivanchenko
~~~

При первом развёртывании создай пароль базы и передай в кластер SQL-схему из ДЗ №1. При повторном запуске с существующим томом используй тот же Secret.

~~~sh
openssl rand -hex 32 | tr -d '\n' | kubectl -n "$namespace" create secret generic notes-db --from-file=password=/dev/stdin
kubectl -n "$namespace" create configmap notes-schema --from-file=init.sql=hw1/db/init.sql
~~~

Разверни PostgreSQL и проверь состояние базы и тома.

~~~sh
kubectl -n "$namespace" apply -f hw2/postgres.yaml
kubectl -n "$namespace" rollout status statefulset/postgres
kubectl -n "$namespace" get pod/postgres-0 pvc/data-postgres-0
kubectl -n "$namespace" exec postgres-0 -- psql -U notes -d notes -c 'SELECT count(*) FROM notes;'
~~~

Внутри этого же пространства имён приложение может подключаться к базе `notes` по адресу `postgres:5432` под пользователем `notes`. Пароль хранится в ключе `password` секрета `notes-db`. Данные PostgreSQL находятся на томе `data-postgres-0` класса `local-path`; при пересоздании Pod StatefulSet подключает тот же том.

Разверни FastAPI и открой доступ к приложению на локальном порту 8000.

~~~sh
kubectl -n "$namespace" apply -f hw2/app.yaml
kubectl -n "$namespace" rollout status deployment/notes-api
kubectl -n "$namespace" port-forward service/notes-api 8000:8000
~~~

Оставь команду `port-forward` запущенной. В другом терминале выполни `curl -fsS http://localhost:8000/health`. Если сервис подключился к PostgreSQL и выполнил `SELECT 1`, он вернёт `{"status":"ok","db":"ok"}`. Интерактивная документация FastAPI доступна по адресу `http://localhost:8000/docs`.

## Проверка сохранности заметки

28.11 через `POST /notes` создана заметка №1. До и после удаления Pod PostgreSQL запрос `GET /notes/1` вернул одну и ту же запись:

~~~json
{"id":1,"title":"test","body":"test","created_at":"2026-11-28T09:51:50.176822Z"}
~~~

StatefulSet восстановил Pod с именем `postgres-0`. Его UID сменился с `a12cb3ee-6d27-42ac-b320-c6a6940b4095` на `f2f8b4cf-4f97-475d-94e2-f6ffeb9d3fc5`, и новый Pod перешёл в состояние Ready. До и после пересоздания PVC `data-postgres-0` был связан с одним и тем же томом `pvc-2f4c8fb0-f120-4214-8005-f5efb5a0c260`.
