# lesson-storage-Yevhen-Marholin 10

---

## 1. Аналіз StorageClass

Для перевірки доступних StorageClass було виконано:

```bash
kubectl get nodes
```

```bash
NAME                           STATUS   ROLES           AGE   VERSION
lesson-storage-control-plane   Ready    control-plane   82s   v1.30.0
```

```bash
kubectl get sc
```

```bash
NAME                 PROVISIONER             RECLAIMPOLICY   VOLUMEBINDINGMODE
standard (default)   rancher.io/local-path   Delete          WaitForFirstConsumer
```

У кластері вже є дефолтний StorageClass `standard`.

---

## 2. Redis StatefulSet

Файл:

k8s/redis-statefulset.yaml

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: redis
spec:
  serviceName: redis
  replicas: 1
  selector:
    matchLabels:
      app: redis
  template:
    metadata:
      labels:
        app: redis
    spec:
      containers:
        - name: redis
          image: redis:7-alpine
          ports:
            - containerPort: 6379
          command: ["redis-server", "--appendonly", "yes"]
          volumeMounts:
            - name: redis-data
              mountPath: /data
  volumeClaimTemplates:
    - metadata:
        name: redis-data
      spec:
        accessModes:
          - ReadWriteOnce
        resources:
          requests:
            storage: 1Gi
```

---

## 3. Redis Service

Файл:

k8s/redis-service.yaml

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
spec:
  selector:
    app: redis
  ports:
    - protocol: TCP
      port: 6379
      targetPort: 6379
```

Redis доступний за адресою:

redis://redis:6379

---

## 4. Оновлення ConfigMap

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: course-app-config
data:
  APP_STORE: "redis"
  APP_REDIS_URL: "redis://redis:6379"
  APP_ENV: "production"
  APP_VERSION: "1.0.0"
```


---

## 5. Застосування manifests

```bash
kubectl apply -f configmap.yaml
kubectl apply -f k8s/redis-service.yaml
kubectl apply -f k8s/redis-statefulset.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
configmap/course-app-config created
service/redis created
statefulset.apps/redis created
deployment.apps/course-app created
service/course-app-service created
```

---

## 6. Перевірка

```bash
kubectl get pods
kubectl get statefulset
kubectl get pvc
kubectl get svc
NAME                          READY   STATUS              RESTARTS   AGE
course-app-5489d4cb4b-4rm4n   0/1     ContainerCreating   0          9s
course-app-5489d4cb4b-5zx5n   0/1     ContainerCreating   0          9s
course-app-5489d4cb4b-8sdjx   0/1     Running             0          9s
course-app-5489d4cb4b-jd566   0/1     Running             0          9s
course-app-5489d4cb4b-q284j   0/1     Running             0          9s
course-app-5489d4cb4b-r24xm   0/1     ContainerCreating   0          9s
course-app-5489d4cb4b-t6rz4   0/1     ContainerCreating   0          9s
course-app-5489d4cb4b-vfd9w   0/1     ContainerCreating   0          9s
course-app-5489d4cb4b-w7vxl   0/1     ContainerCreating   0          9s
course-app-5489d4cb4b-zsq9h   0/1     Running             0          9s
redis-0                       0/1     ContainerCreating   0          9s
NAME    READY   AGE
redis   0/1     9s
NAME                 STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
redis-data-redis-0   Bound    pvc-f15c568c-1a4c-45f2-8317-95daea01a656   1Gi        RWO            standard       <unset>                 9s
NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
course-app-service   ClusterIP   10.96.56.106    <none>        8080/TCP   10s
kubernetes           ClusterIP   10.96.0.1       <none>        443/TCP    37m
redis                ClusterIP   10.96.148.224   <none>        6379/TCP   10s
```

Очікувано:

- redis-0 → Running  
- redis-data-redis-0 → Bound  

---

## 7. Перевірка Redis

```bash
kubectl exec -it redis-0 -- redis-cli ping
```

```
PONG
```

---

## 8. Перевірка course-app

```bash

kubectl rollout status deployment/course-app
deployment "course-app" successfully rolled out
```

```bash
kubectl port-forward service/course-app-service 8080:8080
![alt text](image.png)
```

```bash
curl http://localhost:8080/healthz
```

```json
{"status":"ok"}
```

---

## 9. Висновок

- використано StorageClass `standard`
- створено Redis як StatefulSet
- використано PVC через volumeClaimTemplates
- змонтовано volume у /data
- створено Service для Redis
- оновлено ConfigMap
- Redis працює (PONG)
- застосунок працює з Redis