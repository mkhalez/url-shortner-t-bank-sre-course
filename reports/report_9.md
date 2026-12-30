# Домашнее задание №9. Балансировка

## 1. Цель

Развернуть в minikube две версии приложения `url-service` и распределить HTTP-трафик
между ними через Gateway API в пропорции **90% на v1 / 10% на v2**, а затем проверить
фактическое распределение на 150 запросах.

## 2. Архитектура

| Компонент | Назначение |
|---|---|
| Deployment `url-service-deployment` | версия v1, 2 реплики |
| Deployment `url-service-v2` | версия v2, 2 реплики|
| Service `url-service` | ClusterIP, selector `app=url-service` |
| Service `url-service-v2` | ClusterIP, selector `app=url-service-v2` |
| GatewayClass `eg` + Gateway `eg` | точка входа Gateway API, HTTP-листенер на порту 80 |
| HTTPRoute `url-service` | веса 90/10 между `url-service` и `url-service-v2` |

Обе версии используют один и тот же образ `mkhalez/url-service:v1`; версия задаётся
переменной окружения `APP_VERSION` и отображается в ответе `/api/version`.
Это позволяет видеть, какой релиз обработал конкретный запрос.

## 3. Манифесты

Полные манифесты находятся в каталоге `k8s/load-balancer-hw`:

- `url-service-deployment.yaml` — Deployment v1 + Service `url-service`;
- `url-service-v2.yaml` — Deployment v2 + Service `url-service-v2`;
- `00-gateway.yaml` — GatewayClass `eg` и Gateway `eg`;
- `http-route-90-10.yaml` — HTTPRoute с весами 90/10;
- `10-url-service-network-policy.yaml` — доступ Envoy к обеим версиям;
- `gateway-traffic.sh` — скрипт проверки на 150 запросов.

### 3.1. Deployment v1

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: url-service-deployment
  namespace: url-shortener-namespace
spec:
  replicas: 2
  selector:
    matchLabels:
      app: url-service
  template:
    metadata:
      labels:
        app: url-service
    spec:
      containers:
        - name: url-service
          image: mkhalez/url-service:v1
          ports:
            - name: url-http
              containerPort: 80
          env:
            - name: APP_VERSION
              value: "v1"
```

Полный манифест с probes, resources и `envFrom`:
`k8s/load-balancer-hw/url-service-deployment.yaml`.

### 3.2. Deployment v2

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: url-service-v2
  namespace: url-shortener-namespace
spec:
  replicas: 2
  selector:
    matchLabels:
      app: url-service-v2
  template:
    metadata:
      labels:
        app: url-service-v2
    spec:
      containers:
        - name: url-service
          image: mkhalez/url-service:v1
          ports:
            - name: url-http
              containerPort: 80
          env:
            - name: APP_VERSION
              value: "v2"
```

Полный манифест: `k8s/load-balancer-hw/url-service-v2.yaml`.

### 3.3. ClusterIP Services

```yaml
apiVersion: v1
kind: Service
metadata:
  name: url-service
  namespace: url-shortener-namespace
spec:
  type: ClusterIP
  selector:
    app: url-service
  ports:
    - protocol: TCP
      port: 80
      targetPort: url-http
---
apiVersion: v1
kind: Service
metadata:
  name: url-service-v2
  namespace: url-shortener-namespace
spec:
  type: ClusterIP
  selector:
    app: url-service-v2
  ports:
    - name: http
      port: 80
      targetPort: url-http
```

### 3.4. Gateway

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: GatewayClass
metadata:
  name: eg
spec:
  controllerName: gateway.envoyproxy.io/gatewayclass-controller
---
apiVersion: gateway.networking.k8s.io/v1
kind: Gateway
metadata:
  name: eg
  namespace: url-shortener-namespace
spec:
  gatewayClassName: eg
  listeners:
    - name: http
      protocol: HTTP
      port: 80
      allowedRoutes:
        namespaces:
          from: Same
```

### 3.5. HTTPRoute 90/10

```yaml
apiVersion: gateway.networking.k8s.io/v1
kind: HTTPRoute
metadata:
  name: url-service
  namespace: url-shortener-namespace
spec:
  parentRefs:
    - name: eg
  rules:
    - backendRefs:
        - name: url-service
          port: 80
          weight: 90
        - name: url-service-v2
          port: 80
          weight: 10
```

## 4. Конфигурация в кластере

Оба Service созданы как `ClusterIP`; для каждой версии используется отдельный Service.

![Конфигурация: ClusterIP-сервисы и запуск проверки на 150 запросов](hw-load-balancer-conf.png)


## 5. Методика проверки

Тест выполняется через Envoy-прокси, а не напрямую через Service приложения, —
именно так проверяется распределение на уровне Gateway API.

Скрипт `k8s/load-balancer-hw/gateway-traffic.sh`:

1. находит Envoy Service по метке `gateway.envoyproxy.io/owning-gateway-name=eg`;
2. поднимает `kubectl port-forward` на `localhost:8888`;
3. отправляет 150 запросов на `/api/version` с интервалом `0.05s`;
4. считает, сколько ответов пришло от `v1` и `v2`.

Команда:

```bash
./k8s/load-balancer-hw/gateway-traffic.sh | tee /tmp/hw9-150.log
```

Ожидаемое распределение: примерно 135 ответов v1 и 15 ответов v2.

## 6. Результаты

![Результат: 134 ответа от v1 и 16 ответов от v2](hw-load-balancer-result.png)


| Версия | Количество ответов | Фактическая доля | Заданный вес |
|---|---:|---:|---:|
| v1 | 134 | 89.3% | 90% |
| v2 | 16 | 10.7% | 10% |
| **Всего** | **150** | **100%** | — |

## 7. Вывод

Фактическое распределение — **89.3% на v1 и 10.7% на v2** — практически совпадает
с заданными весами **90/10**. Отклонение объясняется вероятностным характером взвешенной
маршрутизации Gateway API.
