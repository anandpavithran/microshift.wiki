<br />
### Find out the IPADDRESS of router pod in openshift-ingress namespace. <br />
<br />
**[student@servera ~]$ oc get pod -o wide -n openshift-ingress**<br />
<br />
### Install dnsmasq package for DNS support. <br />
<br />
**[student@servera ~]$ sudo dnf install dnsmasq -y**<br />
<br />
### Append following line to /etc/dnsmasq.conf.<br />
<br />
**[student@servera ~]$ sudo vim /etc/dnsmasq.conf**<br />
<br />
----OUTPUT OMITTED--------
address=/apps.example.com/IPADDRESS
<br />
### Start and enable the service. <br />
<br />
**[student@servera ~]$ sudo systemctl enable dnsmasq.service --now** (two hypens)**<br />
<br />
### Tem. <br />
<br />
**[student@servera ~]$ sudo systemctl enable dnsmasq.service --now** (two hypens)**<br />
<br />
