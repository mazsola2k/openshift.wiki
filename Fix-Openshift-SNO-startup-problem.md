You may encountered that intalled Openshift either through assisted install method your own cli agent method - openshift worked well until the first restart. Regardless you gracefully restart or accuidentally, the current Openshift SNO not starting up.

Let's review some recovery steps:

ssh core@host.domain.com

By default within the openshift host the oc client won't work until you setup the location for the kubeconfig:
export KUBECONFIG=/etc/kubernetes/static-pod-resources/kube-apiserver-certs/secrets/node-kubeconfigs/lb-int.kubeconfig

Optional chekcs:
oc get nodes
oc get csr
oc get csr --no-headers | awk '/Pending/ && /kubelet-serving/ {print $1}' | xargs -n1 oc adm certificate approve
oc get csr

Steps for debug:

oc get pods -n openshift-ingress -owide

[root@openshift core]# **oc get pods -n openshift-ingress -owide**
NAME                              READY   STATUS    RESTARTS   AGE   IP       NODE     NOMINATED NODE   READINESS GATES
router-default-5df8d99fbb-n54fb   **0/1     Pending **  0          19h   <none>   <none>   <none>           <none>

Mandatory steps:

[root@openshift core]# **oc adm uncordon openshift**
node/openshift **uncordoned**

[root@openshift core]# **oc get nodes**
NAME        STATUS   ROLES                         AGE     VERSION
openshift   **Ready    **control-plane,master,worker   2d23h   v1.31.

[root@openshift core]# **oc get clusteroperators**
NAME                                       VERSION   AVAILABLE   PROGRESSING   DEGRADED   SINCE   MESSAGE
authentication                             4.18.11   True        False         False      16s     
baremetal                                  4.18.11   True        False         False      2d23h   
cloud-controller-manager                   4.18.11   True        False         False      2d23h   
cloud-credential                           4.18.11   True        False         False      2d23h   
cluster-autoscaler                         4.18.11   True        False         False      2d23h   
config-operator                            4.18.11   True        False         False      2d23h   
console                                    4.18.11   True        False         False      2d22h   
control-plane-machine-set                  4.18.11   True        False         False      2d23h   
csi-snapshot-controller                    4.18.11   True        False         False      18s     
dns                                        4.18.11   True        False         False      2d22h   
etcd                                       4.18.11   True        False         False      2d23h   
image-registry                             4.18.11   True        False         False      2d22h   
ingress                                    4.18.11   True        True          False      2d23h   ingresscontroller "default" is progressing: IngressControllerProgressing: One or more status conditions indicate progressing: DeploymentRollingOut=True (DeploymentRollingOut: Waiting for router deployment rollout to finish: 0 of 1 updated replica(s) are available......
insights                                   4.18.11   True        False         False      80s     
kube-apiserver                             4.18.11   True        False         False      2d22h   
kube-controller-manager                    4.18.11   True        False         False      2d22h   
kube-scheduler                             4.18.11   True        False         False      2d22h   
kube-storage-version-migrator              4.18.11   True        False         False      16s     
machine-api                                4.18.11   True        False         False      2d23h   
machine-approver                           4.18.11   True        False         False      2d23h   
machine-config                             4.18.11   True        False         False      2d23h   
marketplace                                4.18.11   True        False         False      2d23h   
monitoring                                 4.18.11   False       True          True       47h     UpdatingMetricsServer: reconciling MetricsServer Deployment failed: updating Deployment object failed: waiting for DeploymentRollout of openshift-monitoring/metrics-server: context deadline exceeded: got 1 unavailable replicas
network                                    4.18.11   True        False         False      2d23h   
node-tuning                                4.18.11   True        False         False      2d23h   
olm                                        4.18.11   True        False         False      10s     
openshift-apiserver                        4.18.11   True        False         False      11s     
openshift-controller-manager               4.18.11   True        False         False      10s     
openshift-samples                          4.18.11   True        False         False      2d22h   
operator-lifecycle-manager                 4.18.11   True        False         False      2d23h   
operator-lifecycle-manager-catalog         4.18.11   True        False         False      2d23h   
operator-lifecycle-manager-packageserver   4.18.11   True        False         False      15s     
service-ca                                 4.18.11   True        False         False      2d23h   
storage                                    4.18.11   True        False         False      2d23h   

[root@openshift core]# **oc describe node openshift | grep -i taint**
Taints:             <none>

[root@openshift core]# **oc describe pod -n openshift-ingress router-default-5df8d99fbb-n54fb**
Name:                 router-default-5df8d99fbb-n54fb
Namespace:            openshift-ingress
Priority:             2000000000
Priority Class Name:  system-cluster-critical
Service Account:      router
Node:                 openshift/192.168.128.130
Start Time:           Sun, 18 May 2025 16:03:14 +0000
Labels:               ingresscontroller.operator.openshift.io/deployment-ingresscontroller=default
                      ingresscontroller.operator.openshift.io/hash=d6bc995
                      pod-template-hash=5df8d99fbb
Annotations:          openshift.io/required-scc: hostnetwork
                      openshift.io/scc: hostnetwork
Status:               Running
IP:                   192.168.128.130
IPs:
  IP:           192.168.128.130
Controlled By:  ReplicaSet/router-default-5df8d99fbb
Containers:
  router:
    Container ID:   cri-o://99814f548e3039715ff95447e2a7e8b65132574b687f228782c498d7136e63a7
    Image:          quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:dcd5c10d7cf8eaf23ff656fe49423c9e56db8e446250ce5c0d649993edd5374d
    Image ID:       quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:dcd5c10d7cf8eaf23ff656fe49423c9e56db8e446250ce5c0d649993edd5374d
    Ports:          80/TCP, 443/TCP, 1936/TCP
    Host Ports:     80/TCP, 443/TCP, 1936/TCP
    State:          Running
      Started:      Sun, 18 May 2025 16:08:09 +0000
    Last State:     Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Sun, 18 May 2025 16:04:51 +0000
      Finished:     Sun, 18 May 2025 16:08:08 +0000
    Ready:          True
    Restart Count:  1
    Requests:
      cpu:      100m
      memory:   256Mi
    Liveness:   http-get http://localhost:1936/healthz delay=0s timeout=1s period=10s #success=1 #failure=3
    Readiness:  http-get http://localhost:1936/healthz/ready delay=0s timeout=1s period=10s #success=1 #failure=3
    Startup:    http-get http://localhost:1936/healthz/ready delay=0s timeout=1s period=1s #success=1 #failure=120
    Environment:
      DEFAULT_CERTIFICATE_DIR:                   /etc/pki/tls/private
      DEFAULT_DESTINATION_CA_PATH:               /var/run/configmaps/service-ca/service-ca.crt
      RELOAD_INTERVAL:                           5s
      ROUTER_ALLOW_WILDCARD_ROUTES:              false
      ROUTER_CANONICAL_HOSTNAME:                 router-default.apps.openshift.modernhackers.com
      ROUTER_CIPHERS:                            ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
      ROUTER_CIPHERSUITES:                       TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
      ROUTER_DISABLE_HTTP2:                      true
      ROUTER_DISABLE_NAMESPACE_OWNERSHIP_CHECK:  false
      ROUTER_DOMAIN:                             apps.openshift.modernhackers.com
      ROUTER_IDLE_CLOSE_ON_RESPONSE:             true
      ROUTER_LOAD_BALANCE_ALGORITHM:             random
      ROUTER_METRICS_TLS_CERT_FILE:              /etc/pki/tls/metrics-certs/tls.crt
      ROUTER_METRICS_TLS_KEY_FILE:               /etc/pki/tls/metrics-certs/tls.key
      ROUTER_METRICS_TYPE:                       haproxy
      ROUTER_SERVICE_HTTPS_PORT:                 443
      ROUTER_SERVICE_HTTP_PORT:                  80
      ROUTER_SERVICE_NAME:                       default
      ROUTER_SERVICE_NAMESPACE:                  openshift-ingress
      ROUTER_SET_FORWARDED_HEADERS:              append
      ROUTER_TCP_BALANCE_SCHEME:                 source
      ROUTER_THREADS:                            4
      SSL_MIN_VERSION:                           TLSv1.2
      STATS_PASSWORD_FILE:                       /var/lib/haproxy/conf/metrics-auth/statsPassword
      STATS_PORT:                                1936
      STATS_USERNAME_FILE:                       /var/lib/haproxy/conf/metrics-auth/statsUsername
    Mounts:
      /etc/pki/tls/metrics-certs from metrics-certs (ro)
      /etc/pki/tls/private from default-certificate (ro)
      /var/lib/haproxy/conf/metrics-auth from stats-auth (ro)
      /var/run/configmaps/service-ca from service-ca-bundle (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-hb784 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  default-certificate:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  router-certs-default
    Optional:    false
  service-ca-bundle:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      service-ca-bundle
    Optional:  false
  stats-auth:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  router-stats-default
    Optional:    false
  metrics-certs:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  router-metrics-certs-default
    Optional:    false
  kube-api-access-hb784:
    Type:                     Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:   3607
    ConfigMapName:            kube-root-ca.crt
    ConfigMapOptional:        <nil>
    DownwardAPI:              true
    ConfigMapName:            openshift-service-ca.crt
    ConfigMapOptional:        <nil>
QoS Class:                    Burstable
Node-Selectors:               kubernetes.io/os=linux
                              node-role.kubernetes.io/master=
Tolerations:                  kubernetes.io/e2e-evict-taint-key=evictTaintVal:NoExecute
                              node.kubernetes.io/memory-pressure:NoSchedule op=Exists
                              node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Topology Spread Constraints:  topology.kubernetes.io/zone:ScheduleAnyway when max skew 1 is exceeded for selector ingresscontroller.operator.openshift.io/hash in (d6bc995)
Events:
  Type     Reason            Age                   From               Message
  ----     ------            ----                  ----               -------
  Warning  FailedScheduling  19h                   default-scheduler  0/1 nodes are available: 1 node(s) were unschedulable. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
  Warning  FailedScheduling  10m (x24 over 19h)    default-scheduler  0/1 nodes are available: 1 node(s) were unschedulable. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
  Normal   Scheduled         5m44s                 default-scheduler  Successfully assigned openshift-ingress/router-default-5df8d99fbb-n54fb to openshift
  Normal   Pulled            4m18s                 kubelet            Container image "quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:dcd5c10d7cf8eaf23ff656fe49423c9e56db8e446250ce5c0d649993edd5374d" already present on machine
  Normal   Created           4m6s                  kubelet            Created container: router
  Normal   Started           4m5s                  kubelet            Started container router
  Warning  ProbeError        3m59s (x5 over 4m4s)  kubelet            Startup probe error: Get "http://localhost:1936/healthz/ready": dial tcp [::1]:1936: connect: connection refused
body:
  Warning  Unhealthy   3m59s (x5 over 4m4s)   kubelet  Startup probe failed: Get "http://localhost:1936/healthz/ready": dial tcp [::1]:1936: connect: connection refused
  Warning  ProbeError  3m54s (x6 over 3m58s)  kubelet  Startup probe error: HTTP probe failed with statuscode: 500
body: [-]backend-http failed: reason withheld
[-]has-synced failed: reason withheld
[+]process-running ok
healthz check failed
  Warning  Unhealthy  3m54s (x6 over 3m58s)  kubelet  Startup probe failed: HTTP probe failed with statuscode: 500
[root@openshift core]# oc logs router-default-5df8d99fbb-n54fb -n openshift-ingress
I0518 16:08:09.473979       1 template.go:560] "msg"="starting router" "logger"="router" "version"="majorFromGit: \nminorFromGit: \ncommitFromGit: d8058949aaf91dcdea050c58e6a34ef5f6670c67\nversionFromGit: 4.0.0-563-gd8058949\ngitTreeState: clean\nbuildDate: 2025-04-15T19:57:29Z\n"
I0518 16:08:09.476774       1 metrics.go:156] "msg"="router health and metrics port listening on HTTP and HTTPS" "address"="0.0.0.0:1936" "logger"="metrics"
I0518 16:08:09.494524       1 router.go:217] "msg"="creating a new template router" "logger"="template" "writeDir"="/var/lib/haproxy"
I0518 16:08:09.494679       1 router.go:302] "msg"="router will coalesce reloads within an interval of each other" "interval"="5s" "logger"="template"
I0518 16:08:09.495275       1 router.go:372] "msg"="watching for changes" "logger"="template" "path"="/etc/pki/tls/private"
I0518 16:08:09.495331       1 router.go:283] "msg"="router is including routes in all namespaces" "logger"="router"
I0518 16:08:09.516665       1 reflector.go:359] Caches populated for *v1.Route from github.com/openshift/router/pkg/router/controller/factory/factory.go:124
I0518 16:08:09.519343       1 reflector.go:359] Caches populated for *v1.EndpointSlice from github.com/openshift/router/pkg/router/controller/factory/factory.go:124
I0518 16:08:09.522766       1 reflector.go:359] Caches populated for *v1.Service from github.com/openshift/router/pkg/router/template/service_lookup.go:33
E0518 16:08:09.602908       1 haproxy.go:418] can't scrape HAProxy: dial unix /var/lib/haproxy/run/haproxy.sock: connect: no such file or directory
I0518 16:08:09.662671       1 router.go:669] "msg"="router reloaded" "logger"="template" "output"=" - Checking http://localhost:80 ...\n - Health check ok : 0 retry attempt(s).\n"
[root@openshift core]# oc logs router-default-5df8d99fbb-n54fb -n openshift-ingress
I0518 16:08:09.473979       1 template.go:560] "msg"="starting router" "logger"="router" "version"="majorFromGit: \nminorFromGit: \ncommitFromGit: d8058949aaf91dcdea050c58e6a34ef5f6670c67\nversionFromGit: 4.0.0-563-gd8058949\ngitTreeState: clean\nbuildDate: 2025-04-15T19:57:29Z\n"
I0518 16:08:09.476774       1 metrics.go:156] "msg"="router health and metrics port listening on HTTP and HTTPS" "address"="0.0.0.0:1936" "logger"="metrics"
I0518 16:08:09.494524       1 router.go:217] "msg"="creating a new template router" "logger"="template" "writeDir"="/var/lib/haproxy"
I0518 16:08:09.494679       1 router.go:302] "msg"="router will coalesce reloads within an interval of each other" "interval"="5s" "logger"="template"
I0518 16:08:09.495275       1 router.go:372] "msg"="watching for changes" "logger"="template" "path"="/etc/pki/tls/private"
I0518 16:08:09.495331       1 router.go:283] "msg"="router is including routes in all namespaces" "logger"="router"
I0518 16:08:09.516665       1 reflector.go:359] Caches populated for *v1.Route from github.com/openshift/router/pkg/router/controller/factory/factory.go:124
I0518 16:08:09.519343       1 reflector.go:359] Caches populated for *v1.EndpointSlice from github.com/openshift/router/pkg/router/controller/factory/factory.go:124
I0518 16:08:09.522766       1 reflector.go:359] Caches populated for *v1.Service from github.com/openshift/router/pkg/router/template/service_lookup.go:33
E0518 16:08:09.602908       1 haproxy.go:418] can't scrape HAProxy: dial unix /var/lib/haproxy/run/haproxy.sock: connect: no such file or directory
I0518 16:08:09.662671       1 router.go:669] "msg"="router reloaded" "logger"="template" "output"=" - Checking http://localhost:80 ...\n - Health check ok : 0 retry attempt(s).\n"

[root@openshift core]# **oc describe pod -n openshift-ingress router-default-5df8d99fbb-n54fb**
Name:                 router-default-5df8d99fbb-n54fb
Namespace:            openshift-ingress
Priority:             2000000000
Priority Class Name:  system-cluster-critical
Service Account:      router
Node:                 openshift/192.168.128.130
Start Time:           Sun, 18 May 2025 16:03:14 +0000
Labels:               ingresscontroller.operator.openshift.io/deployment-ingresscontroller=default
                      ingresscontroller.operator.openshift.io/hash=d6bc995
                      pod-template-hash=5df8d99fbb
Annotations:          openshift.io/required-scc: hostnetwork
                      openshift.io/scc: hostnetwork
Status:               Running
IP:                   192.168.128.130
IPs:
  IP:           192.168.128.130
Controlled By:  ReplicaSet/router-default-5df8d99fbb
Containers:
  router:
    Container ID:   cri-o://99814f548e3039715ff95447e2a7e8b65132574b687f228782c498d7136e63a7
    Image:          quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:dcd5c10d7cf8eaf23ff656fe49423c9e56db8e446250ce5c0d649993edd5374d
    Image ID:       quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:dcd5c10d7cf8eaf23ff656fe49423c9e56db8e446250ce5c0d649993edd5374d
    Ports:          80/TCP, 443/TCP, 1936/TCP
    Host Ports:     80/TCP, 443/TCP, 1936/TCP
    State:          Running
      Started:      Sun, 18 May 2025 16:08:09 +0000
    Last State:     Terminated
      Reason:       Completed
      Exit Code:    0
      Started:      Sun, 18 May 2025 16:04:51 +0000
      Finished:     Sun, 18 May 2025 16:08:08 +0000
    Ready:          True
    Restart Count:  1
    Requests:
      cpu:      100m
      memory:   256Mi
    Liveness:   http-get http://localhost:1936/healthz delay=0s timeout=1s period=10s #success=1 #failure=3
    Readiness:  http-get http://localhost:1936/healthz/ready delay=0s timeout=1s period=10s #success=1 #failure=3
    Startup:    http-get http://localhost:1936/healthz/ready delay=0s timeout=1s period=1s #success=1 #failure=120
    Environment:
      DEFAULT_CERTIFICATE_DIR:                   /etc/pki/tls/private
      DEFAULT_DESTINATION_CA_PATH:               /var/run/configmaps/service-ca/service-ca.crt
      RELOAD_INTERVAL:                           5s
      ROUTER_ALLOW_WILDCARD_ROUTES:              false
      ROUTER_CANONICAL_HOSTNAME:                 router-default.apps.openshift.modernhackers.com
      ROUTER_CIPHERS:                            ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384
      ROUTER_CIPHERSUITES:                       TLS_AES_128_GCM_SHA256:TLS_AES_256_GCM_SHA384:TLS_CHACHA20_POLY1305_SHA256
      ROUTER_DISABLE_HTTP2:                      true
      ROUTER_DISABLE_NAMESPACE_OWNERSHIP_CHECK:  false
      ROUTER_DOMAIN:                             apps.openshift.modernhackers.com
      ROUTER_IDLE_CLOSE_ON_RESPONSE:             true
      ROUTER_LOAD_BALANCE_ALGORITHM:             random
      ROUTER_METRICS_TLS_CERT_FILE:              /etc/pki/tls/metrics-certs/tls.crt
      ROUTER_METRICS_TLS_KEY_FILE:               /etc/pki/tls/metrics-certs/tls.key
      ROUTER_METRICS_TYPE:                       haproxy
      ROUTER_SERVICE_HTTPS_PORT:                 443
      ROUTER_SERVICE_HTTP_PORT:                  80
      ROUTER_SERVICE_NAME:                       default
      ROUTER_SERVICE_NAMESPACE:                  openshift-ingress
      ROUTER_SET_FORWARDED_HEADERS:              append
      ROUTER_TCP_BALANCE_SCHEME:                 source
      ROUTER_THREADS:                            4
      SSL_MIN_VERSION:                           TLSv1.2
      STATS_PASSWORD_FILE:                       /var/lib/haproxy/conf/metrics-auth/statsPassword
      STATS_PORT:                                1936
      STATS_USERNAME_FILE:                       /var/lib/haproxy/conf/metrics-auth/statsUsername
    Mounts:
      /etc/pki/tls/metrics-certs from metrics-certs (ro)
      /etc/pki/tls/private from default-certificate (ro)
      /var/lib/haproxy/conf/metrics-auth from stats-auth (ro)
      /var/run/configmaps/service-ca from service-ca-bundle (ro)
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-hb784 (ro)
Conditions:
  Type                        Status
  PodReadyToStartContainers   True 
  Initialized                 True 
  Ready                       True 
  ContainersReady             True 
  PodScheduled                True 
Volumes:
  default-certificate:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  router-certs-default
    Optional:    false
  service-ca-bundle:
    Type:      ConfigMap (a volume populated by a ConfigMap)
    Name:      service-ca-bundle
    Optional:  false
  stats-auth:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  router-stats-default
    Optional:    false
  metrics-certs:
    Type:        Secret (a volume populated by a Secret)
    SecretName:  router-metrics-certs-default
    Optional:    false
  kube-api-access-hb784:
    Type:                     Projected (a volume that contains injected data from multiple sources)
    TokenExpirationSeconds:   3607
    ConfigMapName:            kube-root-ca.crt
    ConfigMapOptional:        <nil>
    DownwardAPI:              true
    ConfigMapName:            openshift-service-ca.crt
    ConfigMapOptional:        <nil>
QoS Class:                    Burstable
Node-Selectors:               kubernetes.io/os=linux
                              node-role.kubernetes.io/master=
Tolerations:                  kubernetes.io/e2e-evict-taint-key=evictTaintVal:NoExecute
                              node.kubernetes.io/memory-pressure:NoSchedule op=Exists
                              node.kubernetes.io/not-ready:NoExecute op=Exists for 300s
                              node.kubernetes.io/unreachable:NoExecute op=Exists for 300s
Topology Spread Constraints:  topology.kubernetes.io/zone:ScheduleAnyway when max skew 1 is exceeded for selector ingresscontroller.operator.openshift.io/hash in (d6bc995)
Events:
  Type     Reason            Age                    From               Message
  ----     ------            ----                   ----               -------
  Warning  FailedScheduling  19h                    default-scheduler  0/1 nodes are available: 1 node(s) were unschedulable. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
  Warning  FailedScheduling  13m (x24 over 19h)     default-scheduler  0/1 nodes are available: 1 node(s) were unschedulable. preemption: 0/1 nodes are available: 1 Preemption is not helpful for scheduling.
  Normal   Scheduled         9m6s                   default-scheduler  Successfully assigned openshift-ingress/router-default-5df8d99fbb-n54fb to openshift
  Normal   Pulled            7m40s                  kubelet            Container image "quay.io/openshift-release-dev/ocp-v4.0-art-dev@sha256:dcd5c10d7cf8eaf23ff656fe49423c9e56db8e446250ce5c0d649993edd5374d" already present on machine
  Normal   Created           7m28s                  kubelet            Created container: router
  Normal   Started           7m27s                  kubelet            Started container router
  Warning  ProbeError        7m21s (x5 over 7m26s)  kubelet            Startup probe error: Get "http://localhost:1936/healthz/ready": dial tcp [::1]:1936: connect: connection refused
body:
  Warning  Unhealthy   7m21s (x5 over 7m26s)  kubelet  Startup probe failed: Get "http://localhost:1936/healthz/ready": dial tcp [::1]:1936: connect: connection refused
  Warning  ProbeError  7m16s (x6 over 7m20s)  kubelet  Startup probe error: HTTP probe failed with statuscode: 500
body: [-]backend-http failed: reason withheld
[-]has-synced failed: reason withheld
[+]process-running ok
healthz check failed
  Warning  Unhealthy  7m16s (x6 over 7m20s)  kubelet  Startup probe failed: HTTP probe failed with statuscode: 500

[root@openshift core]#** oc get pods -n openshift-ingress -l ingresscontroller.operator.openshift.io/deployment-ingresscontroller=default -o wide**

`NAME                              READY   STATUS    RESTARTS        AGE   IP                NODE        NOMINATED NODE   READINESS GATES`
`router-default-5df8d99fbb-n54fb   1/1     Running   1 (7m13s ago)   19h   192.168.128.130   openshift   <none>           <none>`




