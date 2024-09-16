STEP-1 List out default projects in microshift after a fresh installation. <br />
<br />
**[student@servera ~]$ oc projects**<br />
<br />
STEP-2 List all pods in Microshift environment after installation. <br />
<br />
**[student@servera ~]$ oc get pod -A**<br />
<br />
STEP-3 List the service IPADDRESS address range.<br />
<br />
**[student@servera ~]$ oc get svc -A**<br />
<br />
STEP-4 List pod IPADDRESS range. <br />
<br />
**[student@servera ~]$ oc get pod -A -o wide**<br />
<br />
STEP-5 List the node and its IPADDRESS range. <br />
<br />
**[student@servera ~]$ oc get node -o wide**<br />
<br />
