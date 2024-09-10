### Step-1
Access the RH134 Workstation.
### Step-2
Open firefox and download the file (microshiftrepo.tar) from the following link  <br />https://drive.google.com/file/d/1k3fODGbKbrzkgf_i7jQy8hkeEc6LJCol/view?usp=sharing 
### Step-3
Copy the file to servera machine <br />
**[student@workstation ~]$ scp /home/student/Download/microshiftrepo.tar student@servera:**
### Step-4
From workstation, access servera as student user <br />
**[student@workstation ~]$ ssh student@servera**
### Step-5
From terminal of servera list the files <br />
**[student@servera ~]$ ls **
### Step-6
Extract the packages required for installation <br />
**[student@servera ~]$ tar -xvf microshiftrepo.tar**
### Step-7
Switch to package directory <br />
**[student@servera ~]$ cd /home/student/root/microshiftrepo**
### Step-8
Install the required packages. <br />
**[student@servera microshiftrepo]$ sudo dnf install * -y**  <br />
**[student@servera microshiftrepo]$ cd
### Step-9
Download pullsecret from workstation using the url below using your redhat account <br />
https://console.redhat.com/openshift/create/local
### Step-10
**[student@workstation ~]$ scp /home/student/Downloads/pull-secret /etc/crio/openshift-pull-secret** <br />
### Step-11
**[student@servera ~]$ chown root:root /etc/crio/openshift-pull-secret<br />
**[student@servera ~]$ chmod 600 /etc/crio/openshift-pull-secret<br />
**[student@servera ~]$  cp lvmd.yaml /etc/microshift/<br />
   48  systemctl enable microshift --now
mkdir .kube
   49  cp /var/lib/microshift/resources/kubeadmin/kubeconfig ~/.kube/config
   50  oc get pod -A