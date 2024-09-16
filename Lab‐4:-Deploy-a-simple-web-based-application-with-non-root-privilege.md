STEP-1 Create a namespace/project to deploy the application <br />
<br />
**[student@servera ~]$ oc create namespace test100**<br />
<br />
STEP-2 Switch to test100 namespace. <br />
<br />
**[student@servera ~]$ oc config set-context --namespace test100 --current**<br />
<br />
STEP-3 Ensure that you are in test100 project/namespace.<br />
<br />
**[student@servera ~]$ oc project**<br />
<br />
STEP-4 Create a test1 deployment resource. <br />
<br />
**[student@servera ~]$ oc create deployment test1 --image quay.io/anandpavithran/infosys:2.0**<br />
<br />
STEP-5 List resources created. <br />
<br />
**[student@servera ~]$ oc get all**<br />
<br />
STEP-6 Create a service and list resources. <br />
<br />
**[student@servera ~]$ oc create service clusterip test1 --tcp=8080:8080**<br />
<br />
<br />
**[student@servera ~]$ oc get all**<br />
<br />
STEP-7 Expose the application to the outside world and check the route resource. <br />
<br />
**[student@servera ~]$ oc expose svc test1**<br />
<br />
<br />
**[student@servera ~]$ oc get route**<br />
<br />
STEP-8 Test the application. <br />
<br />
**[student@servera ~]$ curl http://test1-test100.apps.example.com**<br />
<br />
STEP-9 Delete the test100 project/namespace. <br />
<br />
**[student@servera ~]$ oc delete namespace test100**<br />
<br />
