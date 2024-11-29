STEP-1 Find out the IPADDRESS of router pod in openshift-ingress namespace. <br />
<br />
**[student@servera ~]$ oc get pod -o wide -n openshift-ingress**<br />
<br />
STEP-2 Install dnsmasq package for DNS support. <br />
<br />
**[student@servera ~]$ sudo dnf install dnsmasq -y**<br />
<br />
STEP-3 Append following line to /etc/dnsmasq.conf.<br />
<br />
**[student@servera ~]$ sudo vim /etc/dnsmasq.conf**<br />
<br />
----OUTPUT OMITTED--------<br />
address=/apps.example.com/IPADDRESS <br />
<br />
STEP-4 Start and enable the service. <br />
<br />
**[student@servera ~]$ sudo systemctl enable dnsmasq.service --now**<br />
<br />
STEP-5 Add nameserver to /etc/resolv.conf(temporary in this case,if restarted, need to add again) <br />
<br />
**[student@servera ~]$ sudo chattr -i /etc/resolv.conf**<br />
<br />
**[student@servera ~]$ sudo sed -i '1i nameserver 127.0.0.1' /etc/resolv.conf**<br />
<br />
<br />
**[student@servera ~]$ dig YOURNAME.apps.example.com**<br />
<br />