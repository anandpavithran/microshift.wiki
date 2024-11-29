STEP-1 Create a namespace/project to deploy the application <br />
<br />
**[student@servera ~]$ oc create namespace test500**<br />
<br />
STEP-2 Switch to test500 namespace. <br />
<br />
**[student@servera ~]$ oc config set-context --namespace test500 --current**<br />
<br />
STEP-3 Ensure that you are in test500 project/namespace.<br />
<br />
**[student@servera ~]$ oc project**<br />
<br />
STEP-4 Create a test5 deployment resource. <br />
<br />
**[student@servera ~]$ oc create deployment test5 --image quay.io/anandpavithran/infosys:no**<br />
<br />
STEP-5 Watch the resources created. It will show errors. <br />
<br />
**[student@servera ~]$ oc get all**<br />
<br />
STEP-6 Inspect the resoucrces. <br />
<br />
**[student@servera ~]$ oc describe pod test5-xxxxx**|grep scc<br />
<br />
<br />
**[student@servera ~]$ oc describe replicaset/test5-xxxx | grep scc**<br />
<br />
STEP-7 Take the backup of namespace test500 for comparing and delete the namespace. <br />
<br />
**[student@servera ~]$ oc get namespace test500 -o yaml > test500-project-not-working.yaml**<br />
<br />
<br />
**[student@servera ~]$ oc delete namespace test500**<br />
<br />
STEP-8 Create namespace test500 and switch to test500.Download the file from https://github.com/anandpavithran/microshift/blob/main/test500-project.yaml <br />
<br />
**[student@servera ~]$ oc apply -f test500-project.yaml**<br />
<br />
<br />
**[student@servera ~]$ oc config set-context --namespace test500 --current**<br />
<br />
STEP-9 Set the SCC to run with anyuid in test500 project and deploy the application.Verify also  <br />
<br />
**[student@servera ~]$ oc adm policy add-scc-to-user anyuid -z default -n test500**<br />
<br />
<br />
**[student@servera ~]$ oc create deployment test5 --image quay.io/anandpavithran/infosys:no**<br />
<br />
<br />
**[student@servera ~]$ oc get pod**<br />
<br />
<br />
**[student@servera ~]$ oc describe pod test5-xxxx | grep scc**<br />
<br />
STEP-10 Enter the pod and execute 'id' command.  <br />
<br />
**[student@servera ~]$ oc rsh test5-xxx**<br />
<br />
**sh-4.4$ id**<br />
**sh-4.4$ exit**<br />
**sh-4.4$ exit**<br />
Output: Verify the container is running as root user.
<br />
STEP-11 Delete the namespace test500.  <br />
<br />
**[student@servera ~]$ oc delete namespace test500**<br />
<br />
<br />
