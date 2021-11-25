### Kubernetes with Helm

Download the following template and change the image name to yours

[Template](https://github.com/zhellDarwin/helmshopapi)

#### Prerequisites:

1. Need to have aks(azure kubernetes service)
2. Helm installed 
3. Template mentioned above

#### Initial commands:

> az login

> az account set --subscription \<subscription id>

> az aks get-credentials --resource-group \<resource group name> --name \<kubernetes service name>

Open the command prompt and do the above commands. Change the underlined area in the commands to your aks configuration.

---

#### Install the nginx chart to the kubectl, without this the nginx ingress will not function.

> kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v0.35.0/deploy/static/provider/cloud/deploy.yaml

![image](https://drive.google.com/uc?export=view&id=1D8q25p3RhAXLH1P29oR8IrQ9CYsD1PCi)

> helm repo add nginx-stable https://helm.nginx.com/stable

![image](https://drive.google.com/uc?export=view&id=1pubBw_eE1tYp1XuZIJxZsNloEZKYGOVk)

> helm repo update

![image](https://drive.google.com/uc?export=view&id=1hkYP2cwcWnNr4zAEpQHgYxuwhKuk-tbN)

> helm install nginx-install-kube nginx-stable/nginx-ingress

![image](https://drive.google.com/uc?export=view&id=1exniB3j9KJB74xZt2V3x5wpyViqDP4-J)

I already installed it so it shows an error.

After running the above command go to the downloaded template inside the charts folder.
Do the following command.

---

- Create Namespace:

> kubectl create ns \<namespace name>


> helm install \<some name for your api> .  (dot is important)

![image](https://drive.google.com/uc?export=view&id=1Bogt2sNhsq53LPp8g4EFleF6xY1ct-wq)

- If you want to create under your custom name space.

> helm install \<some name for your api> . -n \<yourNameSpace>





- To show the installed charts

> helm ls 

![image](https://drive.google.com/uc?export=view&id=1LbRHH9TuVHtm7pKArFQVdDLvoHkrw2sq)


- To get the ingress ip of the installed chart. 

> kubectl get ingress 

Or go to the `services and ingress` in your kubernetes service and find your `external ip`.

![image](https://drive.google.com/uc?export=view&id=1H2D2hU6i05k0A6I7rebxQZ8-MWN29Amh)

`ingress-nginx-controller` external ip is our application ip.

---

#### To get ssl certification:

**Installing the cert-manager:**

> helm repo add jetstack https://charts.jetstack.io

>helm repo update

> helm install  cert-manager jetstack/cert-manager   --namespace cert-manager \
  --create-namespace   --version v1.3.1   --set installCRDs=true

![image](https://drive.google.com/uc?export=view&id=1fZ-8bYysvepoW9gCJOAWqQrNP-VhJKik)


```
staging.yaml

apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    # You must replace this email address with your own.
    # Let's Encrypt will use this to contact you about expiring
    # certificates, and issues related to your account.
    email: user@email.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      # Secret resource that will be used to store the account's private key.
      name: letsencrypt-staging-ssl
    # Add a single challenge solver, HTTP01 using nginx
    solvers:
      - http01:
          ingress:
            class: nginx
```
```
production.yaml

apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    # You must replace this email address with your own.
    # Let's Encrypt will use this to contact you about expiring
    # certificates, and issues related to your account.
    email: user@email.com
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    privateKeySecretRef:
      # Secret resource that will be used to store the account's private key.
      name: letsencrypt-staging-ssl
    # Add a single challenge solver, HTTP01 using nginx
    solvers:
      - http01:
          ingress:
            class: nginx
```

```
certificates.yaml

apiVersion: cert-manager.io/v1alpha2
kind: Certificate
metadata:
  namespace: default
  name: hello-certs
spec:
  secretName: hello-certs
  issuerRef:
    name: letsencrypt-prod
    kind: ClusterIssuer
  dnsNames:
    - hello.demo.com #dns you bought
```

kubectl  apply -f \<filename>

[Verify this for ssl certificate](https://dev.to/csgeek/kubernetes-ssl-letsencrypt-bmf)

 
 ---

**Issues:**

[Nginx-ingress-controller-failed-calling-webhook](https://stackoverflow.com/questions/61616203/nginx-ingress-controller-failed-calling-webhook)

[Monitoring](https://k21academy.com/docker-kubernetes/prometheus-grafana-monitoring/)

[Dotnet logging to docker logs](https://stackoverflow.com/questions/49167186/asp-net-core-net-core-console-app-logging-in-docker-container)

---

[Sql DB connect with API](https://www.mssqltips.com/sqlservertip/6775/run-sql-server-on-kubernetes/)


