### install helm

```
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

### install IngressController NGINX

```
helm upgrade --install ingress-nginx ingress-nginx \
  --repo https://kubernetes.github.io/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

check all resources in that `ingress-nginx` namespace
```
azureuser@master:~$ kubectl get all --namespace=ingress-nginx
NAME                                            READY   STATUS    RESTARTS   AGE
pod/ingress-nginx-controller-7477967988-lrtps   1/1     Running   0          5m33s

NAME                                         TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
service/ingress-nginx-controller             LoadBalancer   10.111.141.41   <pending>     80:30260/TCP,443:31960/TCP   5m33s
service/ingress-nginx-controller-admission   ClusterIP      10.111.61.55    <none>        443/TCP                      5m33s

NAME                                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/ingress-nginx-controller   1/1     1            1           5m33s

NAME                                                  DESIRED   CURRENT   READY   AGE
replicaset.apps/ingress-nginx-controller-7477967988   1         1         1       5m33s
```

### create service in a new namespace
create new namespace<br>
````azureuser@master:~$ kubectl create ns webphp````

create deployment use image=httpd in `webphp` namespace<br>
```kubectl create deployment demo --image=httpd --port=80 -n webphp````

create service svc with <br>
```kubectl expose deployment demo -n webphp```

check all resource in `webphp` namespace
```
azureuser@master:~/pythonapp$ kubectl get all -o wide -n webphp
NAME                        READY   STATUS    RESTARTS   AGE    IP            NODE      NOMINATED NODE   READINESS GATES
pod/demo-654c477f6d-chwrc   1/1     Running   0          2m5s   10.244.1.14   worker1   <none>           <none>

NAME           TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/demo   ClusterIP   10.110.177.5   <none>        80/TCP    92s   app=demo

NAME                   READY   UP-TO-DATE   AVAILABLE   AGE    CONTAINERS   IMAGES   SELECTOR
deployment.apps/demo   1/1     1            1           2m5s   httpd        httpd    app=demo

NAME                              DESIRED   CURRENT   READY   AGE    CONTAINERS   IMAGES   SELECTOR
replicaset.apps/demo-654c477f6d   1         1         1       2m5s   httpd        httpd    app=demo,pod-template-hash=654c477f6d
```

### create Ingress Rule in namespace `webphp`

create script `ingressdemo.yaml`
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: python-ingress
  namespace: webphp
spec:
  ingressClassName: nginx
  rules:
  - host: "www.jennydaojp.com"
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: demo
            port:
              number: 80
```

then run this script to create ingress
```
azureuser@master:~/ingress$ kubectl apply -f ingressdemo.yaml
ingress.networking.k8s.io/python-ingress created

azureuser@master:~/ingress$ kubectl get svc -A
NAMESPACE       NAME                                 TYPE           CLUSTER-IP      EXTERNAL-IP   PORT(S)                      AGE
default         kubernetes                           ClusterIP      10.96.0.1       <none>        443/TCP                      47h
ingress-nginx   ingress-nginx-controller             LoadBalancer   10.111.141.41   <pending>     80:30260/TCP,443:31960/TCP   35m
ingress-nginx   ingress-nginx-controller-admission   ClusterIP      10.111.61.55    <none>        443/TCP                      35m
kube-system     kube-dns                             ClusterIP      10.96.0.10      <none>        53/UDP,53/TCP,9153/TCP       47h
webphp          demo                                 ClusterIP      10.110.177.5    <none>        80/TCP                       14m
```

access service with `curl`. (on DNS management page, create A record `www` that point to `20.193.137.159`)
```
curl -i http://20.193.137.159:30260 -H 'Host: www.jennydaojp.com'
```




