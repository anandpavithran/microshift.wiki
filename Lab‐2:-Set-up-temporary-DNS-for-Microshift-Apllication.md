<br />
### Disable the firewalld as it is the lab environment. <br />
<br />
**[student@servera ~]$ sudo systemctl disable firewalld - -now**(two hyphens)<br />
<br />
### Start and enable microshift <br />
<br />
**[student@servera ~]$ sudo systemctl enable microshift - -now**(two hyphens)<br />
<br />
### Configure access to Microshift <br />
<br />
**[student@servera ~]$ mkdir .kube**<br />
<br />
**[student@servera ~]$ sudo cp /var/lib/microshift/resources/kubeadmin/kubeconfig ~/.kube/config**<br />
<br />
**[student@servera ~]$ sudo chown student:student ~/.kube/config**<br />
<br />
**[student@servera ~]$ oc get pod -A**<br />