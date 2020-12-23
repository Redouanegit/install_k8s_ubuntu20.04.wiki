### Kubernetes Installation on Ubuntu 20.04

**1. Prerequisite:**

* Three machines running a deb/rpm-compatible Linux OS; for example: Ubuntu or CentOS.
* 2 GiB or more of RAM per machine--any less leaves little room for your apps.
* At least 2 CPUs on the machine that you use as a control-plane node.
* Full network connectivity among all machines in the cluster. You can use either a public or a private network.
* NO SWAP (There should be no swap file on all thes virtual machines)

**2. Set up the Docker and Kubernetes repositories (on the three nodes)**

      Download the GPG key for docker:

           curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -

      Add the docker repository:

           sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable

      Add the GPG key for kubernetes:

           curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo   apt-key add –

      Add the kubernetes repository:

           cat << EOF | sudo tee /etc/apt/sources.list.d/kubernetes.list
           deb https://apt.kubernetes.io/ kubernetes-xenial main
           EOF

      Update the repository:

           sudo apt-get update


      Install Docker and Kubernetes packages:

**_Note that if you want to use a newer version of Kubernetes, change the version installed for kubelet, kubeadm, and kubectl and be sure that all three use the same version. These version should support the Docker CE version (unlike 1.20 version)._**
 
           sudo apt-get install -y docker-ce=5:19.03.13~3-0~ubuntu-$(lsb_release -cs) kubelet=1.19.4-00 kubeadm=1.19.4-00 kubectl=1.19.4-00

      To hold the versions so that the versions will get accidently upgraded:

           sudo apt-mark hold docker-ce kubelet kubeadm kubectl

      Enable the iptables bridge:

           echo "net.bridge.bridge-nf-call-iptables=1" | sudo tee -a /etc/sysctl.conf
           sudo sysctl –p
      

**3. Initialize the cluster (Only on the master node)**

      we will initialize the cluster by passing the cidr value and the value will depend on the type of network CLI you choose, in our case we will use Calico:

           sudo kubeadm init --pod-network-cidr=192.168.0.0/16

      After the end of the initialization we have to Copy our join command and keep it safe ( below is just a sample):

           kubeadm join xxx.xxx.xxx.xxx:6443 --token kuzw7z.2bye84crc01bge26 --discovery-token-ca-cert-hash sha256:8342233f18c5f191c548472605096973fa82c30537b7689365f40a92bf9f7b55
              

      To start using the cluster with regular user ( choose the user who will use the cluster ) run this three commands :

             mkdir -p $HOME/.kube
             sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
             sudo chown $(id -u):$(id -g) $HOME/.kube/config


      To set up the Calico network :

             kubectl apply -f https://docs.projectcalico.org/manifests/calico.yaml

      Check the status of kubernetes cluster on the master node (we can see only one node) :
    
             kubectl get nodes
          
**4. Joining the worker nodes to the cluster ( on the worker nodes only)**
             
      We run ( using the root privileges )  the join command that we copied earlier on the two worker nodes 

             kubeadm join xxx.xxx.xxx.xxx:6443 --token kuzw7z.2bye84crc01bge26 --discovery-token-ca-cert-hash sha256:8342233f18c5f191c548472605096973fa82c30537b7689365f40a92bf9f7b55

      If the joining code is lost, it can retrieve using below command:

             kubeadm token create --print-join-command

      Check the status of kubernetes cluster on the master node (we can see the three nodes) :
    
             kubectl get nodes


