You may run into this issue, that is why you browsing this page:

![image](https://github.com/user-attachments/assets/1c20a60e-a6c0-4522-be46-c87386d13f3b)

**oc get Network.operator.openshift.io cluster -o yaml**

**oc get Network.operator.openshift.io cluster -o jsonpath='{.spec.defaultNetwork.ovnKubernetesConfig.mtu}{"\n"}'**

**oc get network.config/cluster -o jsonpath='{.status.clusterNetworkMTU}{"\n"}'**


Change MTU




