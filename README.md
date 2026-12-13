# Лабораторная работа № 1. Классификация ирисов в Kubernetes

Сервис определяет вид ириса по четырём измерениям цветка. При сборке образа [train.py](train.py) обучает случайный лес из 50 деревьев на наборе Iris и сохраняет модель в model.joblib. При запуске [приложение FastAPI](app/main.py) загружает модель один раз и принимает запросы через веб-форму и API.

**Образ** — [a1lina/iris-s02:v1 на Docker Hub](https://hub.docker.com/r/a1lina/iris-s02/tags).  
**Манифест** — [k8s/app.yaml](k8s/app.yaml).  
**Пространство имён** — `itmo-student-02`.

## Проверка работающего сервиса

Команды приведены для PowerShell. Для доступа к кластеру нужен выданный преподавателем kubeconfig. Файл хранится вне репозитория.

```powershell
$env:KUBECONFIG = Read-Host 'Полный путь к kubeconfig'
kubectl config current-context
kubectl -n itmo-student-02 get pods,svc -l app.kubernetes.io/instance=s02-iris
kubectl -n itmo-student-02 port-forward svc/s02-iris 18084:80
```

Пока работает перенаправление порта, по адресу [localhost:18084](http://localhost:18084/) доступна форма. Для проверки достаточно нажать «Определить вид». Закрытие туннеля не останавливает приложение в кластере.

Во втором окне PowerShell можно проверить API напрямую.

```powershell
$base = 'http://localhost:18084'
Invoke-RestMethod "$base/health"
Invoke-RestMethod "$base/predict" -Method Post -ContentType application/json -Body '{"features":[5.1,3.5,1.4,0.2]}'
```

В массиве `features` по порядку передаются длина и ширина чашелистика, затем длина и ширина лепестка в сантиметрах.

| Запрос | Ожидаемый ответ |
| --- | --- |
| `GET /live` | `{"status":"alive"}` |
| `GET /health` | `{"status":"ready","model_version":"iris-v1"}` |
| `POST /predict` для примера выше | `{"class_id":0,"model_version":"iris-v1"}` |

Классы модели — 0 для Setosa, 1 для Versicolor и 2 для Virginica. Например, для `[6.3,3.3,6.0,2.5]` модель возвращает класс 2.

## Локальный запуск

Для запуска готового образа достаточно Docker.

```powershell
docker run --rm -p 127.0.0.1:8000:8000 a1lina/iris-s02:v1
```

Форма откроется по адресу [localhost:8000](http://localhost:8000/). Для повторной сборки из корня репозитория используется команда `docker build -t iris-s02:local .`.

## Развёртывание и исправления

В [манифесте](k8s/app.yaml) описаны ConfigMap, Deployment и Service типа ClusterIP. Для развёртывания из корня репозитория в учебном контексте выполняются команды

```powershell
kubectl -n itmo-student-02 apply -f k8s/app.yaml
kubectl -n itmo-student-02 rollout status deployment/s02-iris
```

При первом запуске Pod перешёл в состояние `CreateContainerConfigError`. В кластере отсутствовал ConfigMap, на который ссылался контейнер. После применения полного манифеста Pod перешёл в `1/1 Running`. Предсказание проверено через веб-форму с перенаправлением порта Service.

| Что исправлено | Как это работает |
| --- | --- |
| Имя ConfigMap и путь к модели | Контейнер получает из `s02-iris-config` путь `/app/model.joblib`, совпадающий с местом сохранения модели. |
| Селекторы | Deployment и Service выбирают Pod по одинаковым меткам приложения и экземпляра. |
| Порты | Service принимает запрос на порту 80 и передаёт его на именованный порт `http` контейнера (8000). |
| Проверки состояния | `/live` проверяет работу процесса, а `/health` подтверждает готовность модели к предсказанию. |
