You may run into this issue, that is why you browsing this page:

![image](https://github.com/user-attachments/assets/1c20a60e-a6c0-4522-be46-c87386d13f3b)

```bash
oc get Network.operator.openshift.io cluster -o yaml
oc get Network.operator.openshift.io cluster -o jsonpath='{.spec.defaultNetwork.ovnKubernetesConfig.mtu}{"\n"}'
oc get network.config/cluster -o jsonpath='{.status.clusterNetworkMTU}{"\n"}'
```

Change MTU

```bash
target_mtu=1200
oc patch Network.operator.openshift.io cluster --type=merge \
  --patch "{
    \"spec\":{
      \"migration\":{
        \"mtu\":{
          \"network\":{
            \"from\":$(oc get network.config.openshift.io/cluster --output=jsonpath={.status.clusterNetworkMTU}),
            \"to\":${target_mtu}
          },
          \"machine\":{\"to\":9001}
        }}}}"
```
and do again:

```bash
target_mtu=1200
oc patch network.operator.openshift.io/cluster --type=merge \
  --patch "{
    \"spec\":{
      \"migration\":null,
      \"defaultNetwork\":{
        \"ovnKubernetesConfig\":{\"mtu\":${target_mtu}}
        }}}"
```

Reboot the Openshift cluster and delete / create new pod for testing
Should see now MTU set for Openshift host interfaces and POD inner interface as well
