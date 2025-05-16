SNO (Single Node Openshift Installation)

Plese navigate to https://console.redhat.com/openshift/install/metal

Select Local Agent-based / CLI-based option

![image](https://github.com/user-attachments/assets/7e9f7243-591f-4c92-8bd0-a3bbe7f9cce8)

![image](https://github.com/user-attachments/assets/e7dd3c1a-fb93-4f89-bc9d-5aca4c362e99)

![image](https://github.com/user-attachments/assets/d394a2c7-b0bb-4822-9ce9-9bd75fa70b11)

https://mirror.openshift.com/pub/openshift-v4/x86_64/clients/ocp/stable/openshift-install-linux.tar.gz

tar  -xvzf openshift-install-linux.tar.gz

curl -k https://mirror.openshift.com/pub/openshift-v4/clients/ocp/$OCP_VERSION/openshift-client-linux.tar.gz -o oc.tar.gz
curl -k https://mirror.openshift.com/pub/openshift-v4/clients/ocp/4.11.1/openshift-client-linux.tar.gz -o oc.tar.gz
tar -xvzf oc.tar.gz

sudo mv -t /usr/local/bin/ oc kubectl



