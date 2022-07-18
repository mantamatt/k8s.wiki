# RBAC example using Cluster Role

## Generate Certificates to use in KUBECONFIG

Get Kubernetes CA fles from control plane node

	mkdir rbac
	cd rbac
	sudo cp /etc/kubernetes/pki/ca* .



create a cert signed by k8s CA


	openssl genrsa -out dev.key 2048

Generate CSR (note what you enter in the CN value is what the RBAC works on , later)

	openssl req -new -key dev.key  -out dev.csr -subj "/CN=Mob Dev/O=Mobileum"

	kubectl config set-credentials dev --client-certificate dev.crt --client-key=dev.key --embed-certs=true

Sign certificate
	 openssl x509 -req -in dev.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out dev.crt -days 3650


## Create new kubeconfig file

Start a new session window and set temporarily a new KUBECONFIG file

	export KUBECONFIG=~/.kube/new-config

And create an initial file using the server details from a working config. For example

	 kubectl config set-cluster dev-cluster --server=https://10.7.3.105:6443 --certificate-authority=ca.crt --embed-certs=true

	kubectl config set-credentials dev --client-certificate dev.crt --client-key=dev.key --embed-certs=true

> Add 
>	--namespace=nsname 
>to force  user's initial namespace


	kubectl config set-context dev --cluster=dev-cluster --user dev

	kubectl config use-context dev

A kubectl get all will show the user has no access

	kubectl get all
	Error from server (Forbidden): pods is forbidden: User "Mob Dev" cannot list resource "                  pods" in API group "" in the namespace "default"
	Error from server (Forbidden): replicationcontrollers is forbidden: User "Mob Dev" cann                  ot list resource "replicationcontrollers" in API group "" in the namespace "default"
	Error from server (Forbidden): services is forbidden: User "Mob Dev" cannot list resour                  ce "services" in API group "" in the namespace "default"
	Error from server (Forbidden): daemonsets.apps is forbidden: User "Mob Dev" cannot list                   resource "daemonsets" in API group "apps" in the namespace "default"
	Error from server (Forbidden): deployments.apps is forbidden: User "Mob Dev" cannot lis                  t resource "deployments" in API group "apps" in the namespace "default"
	Error from server (Forbidden): replicasets.apps is forbidden: User "Mob Dev" cannot lis                  t resource "replicasets" in API group "apps" in the namespace "default"
	Error from server (Forbidden): statefulsets.apps is forbidden: User "Mob Dev" cannot li                  st resource "statefulsets" in API group "apps" in the namespace "default"
	Error from server (Forbidden): horizontalpodautoscalers.autoscaling is forbidden: User                   "Mob Dev" cannot list resource "horizontalpodautoscalers" in API group "autoscaling" in                   the namespace "default"
	Error from server (Forbidden): cronjobs.batch is forbidden: User "Mob Dev" cannot list                   resource "cronjobs" in API group "batch" in the namespace "default"
	Error from server (Forbidden): jobs.batch is forbidden: User "Mob Dev" cannot list reso                  urce "jobs" in API group "batch" in the namespace "default"

In fact exactly the missing privilege is specified which is useful in creating the rbac

In another session windows, so you have admin permissions define the RBAC

The following Cluster role defines full access to all resources. Instead of cluster wide permissions, then permissions can be defined by namespace using the Role and RoleBinding kinds.

devclusterole.yaml

	apiVersion: rbac.authorization.k8s.io/v1
	kind: ClusterRole
	metadata:
	  name: manage-dev
	rules:
	- apiGroups: [""]
	  resources: ["pods", "pods/exec", "replicationcontrollers", "services"]
	  verbs: ["get", "watch", "list", "create", "apply", "delete"]
	- apiGroups: ["apps"]
	  resources: ["deployments", "daemonsets", "replicasets", "statefulsets"]
	  verbs: ["get", "watch", "list", "delete", "apply", "create"]
	- apiGroups: ["autoscaling"]
	  resources: ["horizontalpodautoscalers"]
	  verbs: ["get", "watch", "list", "delete", "apply", "create"]
	- apiGroups: ["batch"]
	  resources: ["cronjobs", "jobs"]
	  verbs: ["get", "watch", "list", "delete", "apply", "create"]

The following cluster role binding binds the role to the user. note the CN is used to define the 'user'

devclusterrolebind.yaml

	apiVersion: rbac.authorization.k8s.io/v1
	kind: ClusterRoleBinding
	metadata:
	  name: manage-dev
	subjects:
	- kind: User
	  name: "Mob Dev"
	  apiGroup: rbac.authorization.k8s.io
	roleRef:
	  kind: ClusterRole
	  name: manage-dev
	  apiGroup: rbac.authorization.k8s.io

Apply the yaml

	kubectl apply -f devclusterole.yaml
	kubectl apply -f devclusterrolebind.yaml

Now the kubectl in the other session will show that the user can interact with the cluster

	kubectl get all
	NAME                         READY   STATUS    RESTARTS   AGE
	pod/loaddirector-0           1/1     Running   0          2d22h
	pod/loaddirector-1           1/1     Running   0          2d22h
	pod/loaddirector-2           1/1     Running   0          2d22h
	pod/mattrh-6d969664f-lz2ts   1/1     Running   0          3d1h
	
	NAME                   TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)     AGE
	service/kubernetes     ClusterIP   10.96.0.1    <none>        443/TCP     5d
	service/loaddirector   ClusterIP   None         <none>        15102/TCP   2d22h
	
	NAME                     READY   UP-TO-DATE   AVAILABLE   AGE
	deployment.apps/mattrh   1/1     1            1           5d
	
	NAME                               DESIRED   CURRENT   READY   AGE
	replicaset.apps/mattrh-6d969664f   1         1         1       5d
	
	NAME                            READY   AGE
	statefulset.apps/loaddirector   3/3     2d22h

	
Approach to take is to take the role definition and tweak  permissions 