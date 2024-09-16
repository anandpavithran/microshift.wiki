STEP-1 Create a namespace/project to deploy the application <br />
<br />
**[student@servera ~]$ oc create namespace test200**<br />
<br />
STEP-2 Switch to test200 namespace. <br />
<br />
**[student@servera ~]$ oc config set-context --namespace test200 --current**<br />
<br />
STEP-3 Ensure that you are in test200 project/namespace.<br />
<br />
**[student@servera ~]$ oc project**<br />
<br />
STEP-4 Create a test2 deployment resource. <br />
<br />
**[student@servera ~]$ oc create deployment test2 --image quay.io/anandpavithran/infosys:2.0**<br />
<br />
STEP-5 List resources created. <br />
<br />
**[student@servera ~]$ oc get all**<br />
<br />
STEP-6 Create a service and list resources. <br />
<br />
**[student@servera ~]$ oc create service clusterip test2 --tcp=8080:8080**<br />
<br />
<br />
**[student@servera ~]$ oc get all**<br />
<br />
STEP-7 Expose the application to the outside world and check the route resource. <br />
<br />
**[student@servera ~]$ oc expose svc test2**<br />
<br />
<br />
**[student@servera ~]$ oc get route**<br />
<br />
STEP-8 Test the application. <br />
<br />
**[student@servera ~]$ curl http://test2-test200.apps.example.com**<br />
<br />
STEP-9 List volumegroup(vg),logicalvolume(lv),storageclass(sc),persistentvolume(pv),and persistentvolumeclaim.  <br />
<br />
**[student@servera ~]$ sudo vgs**<br />
<br />
<br />
**[student@servera ~]$ sudo lvs**<br />
<br />
<br />
**[student@servera ~]$ oc get sc**<br />
<br />
<br />
**[student@servera ~]$ oc get pv**<br />
<br />
<br />
**[student@servera ~]$ oc get pvc**<br />
<br />
STEP-10 Create a persistent volume claim (pvc).  <br />
<br />
**[student@servera ~]$ oc set volumes deployment/test2 --add --name example-pv-storage --type persistentVolumeClaim --claim-mode rwo --claim-size 1Gi --mount-path /var/www/html --claim-name example-pv-claim**<br />
<br />
STEP-11 List volumegroup(vg),logicalvolume(lv),storageclass(sc),persistentvolume(pv),and persistentvolumeclaim.  <br />
<br />
**[student@servera ~]$ sudo vgs**<br />
<br />
<br />
**[student@servera ~]$ sudo lvs**<br />
<br />
<br />
**[student@servera ~]$ oc get sc**<br />
<br />
<br />
**[student@servera ~]$ oc get pv**<br />
<br />
<br />
**[student@servera ~]$ oc get pvc**<br />
<br />
STEP-12 Mount logical volume listed from previous command to /mnt and add index.html. <br />
<br />
**[student@servera ~]$ sudo mount /dev/vmdisk/REPLACE-NAME-OF-LV /mnt**<br />
<br />
<br />
**[student@servera ~]$ sudo echo "FROM LOGICAL VOLUME" > /mnt/index.html** <br />
<br />
STEP-13 Test the application. <br />
<br />
**[student@servera ~]$ curl http://test2-test200.apps.example.com**<br />
<br />
STEP-14 Delete test200 project/namespace. <br />
<br />
**[student@servera ~]$ oc delete namespace test200**<br />
<br />
