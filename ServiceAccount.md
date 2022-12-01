
create the script **ns_pyapp.yaml**

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: pyapp-ns-pnh
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: pyapp-sa
  namespace: pyapp-ns-pnh
```

run that script with `kubectl apply –f ns_pyapp.yaml`, then check with `kubectl get secret -n pyapp-ns-pnh` to confirm that secret have been created in namespace
```cmd
azureuser@master:~/serviceaccount$ kubectl get secret -n pyapp-ns-pnh
NAME                   TYPE                                  DATA   AGE
default-token-btwzn    kubernetes.io/service-account-token   3      16s
pyapp-sa-token-gwszh   kubernetes.io/service-account-token   3      16s
```

check ServiceAccount in in namespace:
```cmd
azureuser@master:~/serviceaccount$ kubectl get sa  -n pyapp-ns-pnh
NAME       SECRETS   AGE
default    1         14m
pyapp-sa   1         14m
azureuser@master:~/serviceaccount$ kubectl get sa -o yaml default -n pyapp-ns-pnh
apiVersion: v1
kind: ServiceAccount
metadata:
  creationTimestamp: "2022-12-01T11:38:23Z"
  name: default
  namespace: pyapp-ns-pnh
  resourceVersion: "23520"
  uid: 5ed6a526-5ac7-4b92-9787-990fa7be27bd
secrets:
- name: default-token-btwzn
```

create new secret
```
kubectl create secret docker-registry registry-pnh-secret  --docker-server=registry.gitlab.com --docker-username=hattori_v2 --docker-password=XXX --docker-email=levtienbk56@gmail.com -n pyapp-ns-pnh
```
then check new create have been created
```cmd
azureuser@master:~/serviceaccount$ kubectl get secret -n pyapp-ns-pnh
NAME                   TYPE                                  DATA   AGE
default-token-btwzn    kubernetes.io/service-account-token   3      46m
pyapp-sa-token-gwszh   kubernetes.io/service-account-token   3      46m
registry-pnh-secret    kubernetes.io/dockerconfigjson        1      12s

azureuser@master:~/serviceaccount$ kubectl describe secret registry-pnh-secret -n pyapp-ns-pnh
Name:         registry-pnh-secret
Namespace:    pyapp-ns-pnh
Labels:       <none>
Annotations:  <none>

Type:  kubernetes.io/dockerconfigjson

Data
====
.dockerconfigjson:  193 bytes
```

let create a script `deploypython.yaml` to deploy a python app 
```
apiVersion: apps/v1
kind: Deployment
metadata:
  name: pyapp-deployment
  namespace: pyapp-ns-pnh
spec:
  selector:
    matchLabels:
      app: pyapp
  replicas: 2
  template:
    metadata:
      labels:
        app: pyapp
    spec:
#      imagePullSecrets:
 #       - name: registry-pnh-secret
      containers:
      - name: pyapp
        image: gitlab.pnh.vn:5050/tuannh/devops:latest
        ports:
        - containerPort: 8000
```

when run with secret is being commented out, it went to fault 'ImagePullBackOff'
```cmd
azureuser@master:~/serviceaccount$ kubectl apply -f deploypython.yaml
deployment.apps/pyapp-deployment created

azureuser@master:~/serviceaccount$ kubectl get pod -o wide  -n pyapp-ns-pnh
NAME                                READY   STATUS             RESTARTS   AGE   IP           NODE      NOMINATED NODE   READINESS GATES
pyapp-deployment-589bbdd9cc-9s8fl   0/1     ImagePullBackOff   0          21s   10.244.1.6   worker1   <none>           <none>
pyapp-deployment-589bbdd9cc-wpwn9   0/1     ImagePullBackOff   0          21s   10.244.1.5   worker1   <none>           <none>
azureuser@master:~/serviceaccount$
```

remove comment out in that script then run again
```cmd
azureuser@master:~/serviceaccount$ kubectl apply -f deploypython.yaml
deployment.apps/pyapp-deployment created

azureuser@master:~/serviceaccount$ kubectl get pod -o wide  -n pyapp-ns-pnh
NAME                                READY   STATUS    RESTARTS   AGE   IP           NODE      NOMINATED NODE   READINESS GATES
pyapp-deployment-8555d5bccd-bht2z   1/1     Running   0          33s   10.244.1.7   worker1   <none>           <none>
pyapp-deployment-8555d5bccd-njnrk   1/1     Running   0          30s   10.244.1.8   worker1   <none>           <none>
```


### ServiceAccount


check ServiceAccount(sa) has been in `default`  and  `pyapp-ns-pnh` namespace
```cmd
azureuser@master:~/serviceaccount$ kubectl get sa 
NAME      SECRETS   AGE
default   1         45h

azureuser@master:~/serviceaccount$ kubectl get sa  -n pyapp-ns-pnh
NAME       SECRETS   AGE
default    1         65m
pyapp-sa   1         65m

```

there is `default` sa in both namespace, and it was  automatically  created each time we create a new namespace. <br>
When we create new Pod, a serviceAccount will be linked with that pod, and mounted with Pod by path `/var/run/secrets/kubernetes.io/serviceaccount`.
there are 3 file that include sa info in this path. They are `namespace`, `public key(token)`, `certificate (ca.crt)`. <br>
- `ca.crt` is certificate, prove owner of `public key (token)`
- if there is no custom define, sa `default` of namespace will be mounted to its pod

let access pod and see those info
```cmd
azureuser@master:~/serviceaccount$ kubectl exec -it pyapp-deployment-8555d5bccd-bht2z -n pyapp-ns-pnh /bin/sh
kubectl exec [POD] [COMMAND] is DEPRECATED and will be removed in a future version. Use kubectl exec [POD] -- [COMMAND] instead.
/code # ls /var/run/secrets/kubernetes.io/serviceaccount
ca.crt     namespace  token

/code # cat /var/run/secrets/kubernetes.io/serviceaccount/token
eyJhbGciOiJSUzI1NiIsImtpZCI6IjMyV1V4NEZOQVh5Z0FLWmVGbV8weXN3Mkh6Q21BLVFOeDNKcVBpVHRhQm8ifQ.eyJpc3MiOiJrdWJlcm5ldGVzL3NlcnZpY2VhY2NvdW50Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9uYW1lc3BhY2UiOiJweWFwcC1ucy1wbmgiLCJrdWJlcm5ldGVzLmlvL3NlcnZpY2VhY2NvdW50L3NlY3JldC5uYW1lIjoiZGVmYXVsdC10b2tlbi1idHd6biIsImt1YmVybmV0ZXMuaW8vc2VydmljZWFjY291bnQvc2VydmljZS1hY2NvdW50Lm5hbWUiOiJkZWZhdWx0Iiwia3ViZXJuZXRlcy5pby9zZXJ2aWNlYWNjb3VudC9zZXJ2aWNlLWFjY291bnQudWlkIjoiNWVkNmE1MjYtNWFjNy00YjkyLTk3ODctOTkwZmE3YmUyN2JkIiwic3ViIjoic3lzdGVtOnNlcnZpY2VhY2NvdW50OnB5YXBwLW5zLXBuaDpkZWZhdWx0In0.Tih5D7Wb4z_G84LtcFUx_r-_3ADlR-PVnOyO1r5ca4teNqM_oXIJY7ke-9ytSOPISMaRZ57bPHVIRHsywO26_lWM-uopLtiPtn9VWlUC4kghaCSWnTqqtVZT7j_h9MqcdBxFmY7lSWGrt5XMxcn8FXSxGXt364fFe7Vf86EeVVUGncA9kd8CGB-WK1kLRPkwpxbRTNt3_xPeHHLhyQ8ZCwRuOEG4wX2X3JpdRjQs3pfpvQKXtOdakjZmgT_xQgkpiFXnmeE5-ZSXzJwmKnHQGwSnPVmVlV7CFjuR_rYxr8f0zra6j4KvPoxquNxYUKICn_DzSZq-7VDw/

/code # cat /var/run/secrets/kubernetes.io/serviceaccount/ca.crt
-----BEGIN CERTIFICATE-----
MIIC5zCCAc+gAwIBAgIBADANBgkqhkiG9w0BAQsFADAVMRMwEQYDVQQDEwprdWJl
cm5ldGVzMB4XDTIyMTEyOTE0NTQxN1oXDTMyMTEyNjE0NTQxN1owFTETMBEGA1UE
AxMKa3ViZXJuZXRlczCCASIwDQYJKoZIhvcNAQEBBQADggEPADCCAQoCggEBALzy
cIOpDHrhLx/QNQNn8DGpLwsSN1g+q60okZj1tm92X3l4pmI1uzacivqBE6nR11Hb
k2oS17cPh82/iQ19XImIxll6kxQjkDCdsfI+lYGUGM1GYW7Mzho7UE24yDOzRLjD
wqzeoQ6Hh+NWvbI2Lh+8/FwB8xHedsB2EuLuk2g7mCuCzWnoeeOyC/kdP7m89V2R
aWAsC9FZJTYdgLgnZe0jJ/7S7/A23WM3G53rBEXNKFox8JCSgTqJjGrOxw++EBY2
l896O2O7COl5VeWCGfbF9Y6Li8rv78wE5uV0WVSqKEmJuQ1cVNKbgHSDa0ol+3re
WKG5FmswkIN6l/TquwcCAwEAAaNCMEAwDgYDVR0PAQH/BAQDAgKkMA8GA1UdEwEB
/wQFMAMBAf8wHQYDVR0OBBYEFKeoNaDYMB2JryrSHpzV8zfOX2vzMA0GCSqGSIb3
DQEBCwUAA4IBAQA38YgXIOwE23vMr1MGVD14J+YouVIJYEcNi4PEoX5Ehc7M/q3y
TMHT+pQMz/wJdjEQeN1bswPOiiVk4ASY/UBIXtZtKOvVB+rqApjxCYmtoELT3yYm
zf4K4eEG/mllOLkdwG28fOoKWrhVjmddTy031rLZ/kCDSzqBZm3G7nEWF40u5cYq
RK+fuELu1KILnAs242mTKdZjMHsK+Nb16+GOr4U8pSkeLz9OZMaFkQQpS6BclaUp
szdCxiGQzhZCBbSh2FY3yn1ZWJU0rdBaUCLG832MdZk+73MBMmgqS8XckBv7eBtS
hYwITwBYN7dE0DIcpy
-----END CERTIFICATE-----
```

check which serviceAccount is mounted to that pod
```cmd
azureuser@master:~/serviceaccount$ kubectl get pod -n pyapp-ns-pnh -o yaml pyapp-deployment-8555d5bccd-bht2z | grep serviceAccount
  serviceAccount: default
  serviceAccountName: default
```
<details>

<summary> click here for detail </summary>

```cmd
azureuser@master:~/serviceaccount$ kubectl get pod -n pyapp-ns-pnh -o yaml
apiVersion: v1
items:
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2022-12-01T12:37:19Z"
    generateName: pyapp-deployment-8555d5bccd-
    labels:
      app: pyapp
      pod-template-hash: 8555d5bccd
    managedFields:
    - apiVersion: v1
      fieldsType: FieldsV1
      fieldsV1:
        f:metadata:
          f:generateName: {}
          f:labels:
            .: {}
            f:app: {}
            f:pod-template-hash: {}
          f:ownerReferences:
            .: {}
            k:{"uid":"74589482-280b-4e79-961a-1203821a18a0"}:
              .: {}
              f:apiVersion: {}
              f:blockOwnerDeletion: {}
              f:controller: {}
              f:kind: {}
              f:name: {}
              f:uid: {}
        f:spec:
          f:containers:
            k:{"name":"pyapp"}:
              .: {}
              f:image: {}
              f:imagePullPolicy: {}
              f:name: {}
              f:ports:
                .: {}
                k:{"containerPort":8000,"protocol":"TCP"}:
                  .: {}
                  f:containerPort: {}
                  f:protocol: {}
              f:resources: {}
              f:terminationMessagePath: {}
              f:terminationMessagePolicy: {}
          f:dnsPolicy: {}
          f:enableServiceLinks: {}
          f:imagePullSecrets:
            .: {}
            k:{"name":"registry-pnh-secret"}:
              .: {}
              f:name: {}
          f:restartPolicy: {}
          f:schedulerName: {}
          f:securityContext: {}
          f:terminationGracePeriodSeconds: {}
      manager: kube-controller-manager
      operation: Update
      time: "2022-12-01T12:37:19Z"
    - apiVersion: v1
      fieldsType: FieldsV1
      fieldsV1:
        f:status:
          f:conditions:
            k:{"type":"ContainersReady"}:
              .: {}
              f:lastProbeTime: {}
              f:lastTransitionTime: {}
              f:status: {}
              f:type: {}
            k:{"type":"Initialized"}:
              .: {}
              f:lastProbeTime: {}
              f:lastTransitionTime: {}
              f:status: {}
              f:type: {}
            k:{"type":"Ready"}:
              .: {}
              f:lastProbeTime: {}
              f:lastTransitionTime: {}
              f:status: {}
              f:type: {}
          f:containerStatuses: {}
          f:hostIP: {}
          f:phase: {}
          f:podIP: {}
          f:podIPs:
            .: {}
            k:{"ip":"10.244.1.7"}:
              .: {}
              f:ip: {}
          f:startTime: {}
      manager: kubelet
      operation: Update
      time: "2022-12-01T12:37:22Z"
    name: pyapp-deployment-8555d5bccd-bht2z
    namespace: pyapp-ns-pnh
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicaSet
      name: pyapp-deployment-8555d5bccd
      uid: 74589482-280b-4e79-961a-1203821a18a0
    resourceVersion: "28267"
    uid: c698d0e6-dc55-448f-ba1e-47b4936021e9
  spec:
    containers:
    - image: registry.gitlab.com/levtienbk56/pythonapp:latest
      imagePullPolicy: Always
      name: pyapp
      ports:
      - containerPort: 8000
        protocol: TCP
      resources: {}
      terminationMessagePath: /dev/termination-log
      terminationMessagePolicy: File
      volumeMounts:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
        name: default-token-btwzn
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    imagePullSecrets:
    - name: registry-pnh-secret
    nodeName: worker1
    preemptionPolicy: PreemptLowerPriority
    priority: 0
    restartPolicy: Always
    schedulerName: default-scheduler
    securityContext: {}
    serviceAccount: default
    serviceAccountName: default
    terminationGracePeriodSeconds: 30
    tolerations:
    - effect: NoExecute
      key: node.kubernetes.io/not-ready
      operator: Exists
      tolerationSeconds: 300
    - effect: NoExecute
      key: node.kubernetes.io/unreachable
      operator: Exists
      tolerationSeconds: 300
    volumes:
    - name: default-token-btwzn
      secret:
        defaultMode: 420
        secretName: default-token-btwzn
  status:
    conditions:
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:19Z"
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:22Z"
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:22Z"
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:19Z"
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://d663a70cc256870f883c5ffffa44fe9c20cf8fe9aa40b49fc4128b90164395ab
      image: registry.gitlab.com/levtienbk56/pythonapp:latest
      imageID: registry.gitlab.com/levtienbk56/pythonapp@sha256:8c1d38362216098325b10b490064a706b72a85af63635f49f5be9a47547a3f34
      lastState: {}
      name: pyapp
      ready: true
      restartCount: 0
      started: true
      state:
        running:
          startedAt: "2022-12-01T12:37:21Z"
    hostIP: 10.0.1.4
    phase: Running
    podIP: 10.244.1.7
    podIPs:
    - ip: 10.244.1.7
    qosClass: BestEffort
    startTime: "2022-12-01T12:37:19Z"
- apiVersion: v1
  kind: Pod
  metadata:
    creationTimestamp: "2022-12-01T12:37:22Z"
    generateName: pyapp-deployment-8555d5bccd-
    labels:
      app: pyapp
      pod-template-hash: 8555d5bccd
    managedFields:
    - apiVersion: v1
      fieldsType: FieldsV1
      fieldsV1:
        f:metadata:
          f:generateName: {}
          f:labels:
            .: {}
            f:app: {}
            f:pod-template-hash: {}
          f:ownerReferences:
            .: {}
            k:{"uid":"74589482-280b-4e79-961a-1203821a18a0"}:
              .: {}
              f:apiVersion: {}
              f:blockOwnerDeletion: {}
              f:controller: {}
              f:kind: {}
              f:name: {}
              f:uid: {}
        f:spec:
          f:containers:
            k:{"name":"pyapp"}:
              .: {}
              f:image: {}
              f:imagePullPolicy: {}
              f:name: {}
              f:ports:
                .: {}
                k:{"containerPort":8000,"protocol":"TCP"}:
                  .: {}
                  f:containerPort: {}
                  f:protocol: {}
              f:resources: {}
              f:terminationMessagePath: {}
              f:terminationMessagePolicy: {}
          f:dnsPolicy: {}
          f:enableServiceLinks: {}
          f:imagePullSecrets:
            .: {}
            k:{"name":"registry-pnh-secret"}:
              .: {}
              f:name: {}
          f:restartPolicy: {}
          f:schedulerName: {}
          f:securityContext: {}
          f:terminationGracePeriodSeconds: {}
      manager: kube-controller-manager
      operation: Update
      time: "2022-12-01T12:37:22Z"
    - apiVersion: v1
      fieldsType: FieldsV1
      fieldsV1:
        f:status:
          f:conditions:
            k:{"type":"ContainersReady"}:
              .: {}
              f:lastProbeTime: {}
              f:lastTransitionTime: {}
              f:status: {}
              f:type: {}
            k:{"type":"Initialized"}:
              .: {}
              f:lastProbeTime: {}
              f:lastTransitionTime: {}
              f:status: {}
              f:type: {}
            k:{"type":"Ready"}:
              .: {}
              f:lastProbeTime: {}
              f:lastTransitionTime: {}
              f:status: {}
              f:type: {}
          f:containerStatuses: {}
          f:hostIP: {}
          f:phase: {}
          f:podIP: {}
          f:podIPs:
            .: {}
            k:{"ip":"10.244.1.8"}:
              .: {}
              f:ip: {}
          f:startTime: {}
      manager: kubelet
      operation: Update
      time: "2022-12-01T12:37:25Z"
    name: pyapp-deployment-8555d5bccd-njnrk
    namespace: pyapp-ns-pnh
    ownerReferences:
    - apiVersion: apps/v1
      blockOwnerDeletion: true
      controller: true
      kind: ReplicaSet
      name: pyapp-deployment-8555d5bccd
      uid: 74589482-280b-4e79-961a-1203821a18a0
    resourceVersion: "28298"
    uid: 754e757c-ba3a-43d9-a147-8b83bae79db1
  spec:
    containers:
    - image: registry.gitlab.com/levtienbk56/pythonapp:latest
      imagePullPolicy: Always
      name: pyapp
      ports:
      - containerPort: 8000
        protocol: TCP
      resources: {}
      terminationMessagePath: /dev/termination-log
      terminationMessagePolicy: File
      volumeMounts:
      - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
        name: default-token-btwzn
        readOnly: true
    dnsPolicy: ClusterFirst
    enableServiceLinks: true
    imagePullSecrets:
    - name: registry-pnh-secret
    nodeName: worker1
    preemptionPolicy: PreemptLowerPriority
    priority: 0
    restartPolicy: Always
    schedulerName: default-scheduler
    securityContext: {}
    serviceAccount: default
    serviceAccountName: default
    terminationGracePeriodSeconds: 30
    tolerations:
    - effect: NoExecute
      key: node.kubernetes.io/not-ready
      operator: Exists
      tolerationSeconds: 300
    - effect: NoExecute
      key: node.kubernetes.io/unreachable
      operator: Exists
      tolerationSeconds: 300
    volumes:
    - name: default-token-btwzn
      secret:
        defaultMode: 420
        secretName: default-token-btwzn
  status:
    conditions:
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:22Z"
      status: "True"
      type: Initialized
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:25Z"
      status: "True"
      type: Ready
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:25Z"
      status: "True"
      type: ContainersReady
    - lastProbeTime: null
      lastTransitionTime: "2022-12-01T12:37:22Z"
      status: "True"
      type: PodScheduled
    containerStatuses:
    - containerID: containerd://5078e6a3dbcc8ae5cf01613e541e4c4a1c5589314b31d5e123849b3d30b00169
      image: registry.gitlab.com/levtienbk56/pythonapp:latest
      imageID: registry.gitlab.com/levtienbk56/pythonapp@sha256:8c1d38362216098325b10b490064a706b72a85af63635f49f5be9a47547a3f34
      lastState: {}
      name: pyapp
      ready: true
      restartCount: 0
      started: true
      state:
        running:
          startedAt: "2022-12-01T12:37:24Z"
    hostIP: 10.0.1.4
    phase: Running
    podIP: 10.244.1.8
    podIPs:
    - ip: 10.244.1.8
    qosClass: BestEffort
    startTime: "2022-12-01T12:37:22Z"
kind: List
metadata:
  resourceVersion: ""
  selfLink: ""
```
</details>

### attach secret info to default sa

insert secret info `registry-pnh-secret`  into sa `default` of namespace `pyapp-ns-pnh` 
```yaml
azureuser@master:~/serviceaccount$ kubectl patch serviceaccount default -p '{"imagePullSecrets":[{"name":"registry-pnh-secret"}]}' -n pyapp-ns-pnh

azureuser@master:~/serviceaccount$ kubectl get sa default -o yaml -n pyapp-ns-pnh
apiVersion: v1
imagePullSecrets:
- name: registry-pnh-secret
kind: ServiceAccount
metadata:
  creationTimestamp: "2022-12-01T11:38:23Z"
  name: default
  namespace: pyapp-ns-pnh
  resourceVersion: "31808"
  uid: 5ed6a526-5ac7-4b92-9787-990fa7be27bd
secrets:
- name: default-token-btwzn
```

then delete running deployment `kubectl delete -f deploypython.yaml`, comment out `imagePullSecrets` line
```yaml
#      imagePullSecrets:
#      - name: registry-pnh-secret
```
run deployment again, and check Pod created successfully
```
azureuser@master:~/serviceaccount$ kubectl apply -f deploypython.yaml
deployment.apps/pyapp-deployment created 

azureuser@master:~/serviceaccount$ kubectl get pod -n pyapp-ns-pnh
NAME                                READY   STATUS    RESTARTS   AGE
pyapp-deployment-589bbdd9cc-2vnv8   1/1     Running   0          16s
pyapp-deployment-589bbdd9cc-lw5dw   1/1     Running   0          16s
```


