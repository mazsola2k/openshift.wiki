You may encountered that intalled Openshift stable-4.18 either through assisted install method your own cli agent method - openshift worked well until the first restart. Regardless you gracefully restart or accuidentally, the current Openshift SNO not starting up.

![image](https://github.com/user-attachments/assets/3dec9c8f-2d8b-4310-9117-d34b13040838)

Let's review some recovery steps:

`ssh core@host.domain.com`

`sudo bash`

By default within the openshift host the oc client won't work until you setup the location for the kubeconfig:

`export KUBECONFIG=/etc/kubernetes/static-pod-resources/kube-apiserver-certs/secrets/node-kubeconfigs/lb-int.kubeconfig`

Optional chekcs:
oc get nodes
oc get csr
oc get csr --no-headers | awk '/Pending/ && /kubelet-serving/ {print $1}' | xargs -n1 oc adm certificate approve
oc get csr

Steps for debug:

Check the SNO node status:

`[root@openshift-worker core]# oc get nodes`

`NAME               STATUS     ROLES                         AGE   VERSION`

`openshift NotReady   control-plane,master,worker   46h   v1.31.8`

`[root@openshift core]# oc get pods -n openshift-ingress -owide`

`NAME                              READY   STATUS    RESTARTS   AGE   IP       NODE     NOMINATED NODE   READINESS GATES`

`router-default-5df8d99fbb-n54fb   **0/1     Pending **  0          19h   <none>   <none>   <none>           <none>`

Mandatory steps:

`[root@openshift core]# oc adm uncordon openshift`

`node/openshift uncordoned`

After the Openshift startup continues:

`oc get nodes`

`oc get clusteroperators`

`[root@openshift-worker core]# oc describe node openshift | grep -i taint**`

`Taints:             node.kubernetes.io/unreachable:NoSchedule`

  `Container Runtime Version:                        cri-o://1.31.8-3.rhaos4.18.gitf0f6e96.el9`

`oc describe pod -n openshift-ingress router-default-5df8d99fbb-n54fb`


`[root@openshift core]# oc get pods -n openshift-ingress -owide`
`NAME                              READY   STATUS    RESTARTS      AGE   IP                NODE        NOMINATED NODE   READINESS GATES`
`router-default-5df8d99fbb-n54fb   1/1     Running   1 (33m ago)   20h   192.168.128.130   openshift   <none>           <none>`





