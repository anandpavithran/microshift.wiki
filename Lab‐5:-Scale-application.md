STEP-1 Switch to test100 namespace. <br />
<br />
**[student@servera ~]$ oc config set-context --namespace test100 --current**<br />
<br />
STEP-2 Scale application. <br />
<br />
**[student@servera ~]$ oc scale --replicas=2 deployment/test1**<br />
<br />
STEP-3 List resources created. <br />
<br />
**[student@servera ~]$ oc get pod -o wide **<br />
<br />
STEP-4 Delete the test100 project/namespace. <br />
<br />
**[student@servera ~]$ oc delete namespace test100**<br />
<br />
