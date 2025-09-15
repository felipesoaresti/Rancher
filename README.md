# 🚀 Homelab RKE2 + Rancher + Nginx + NFS

Este guia documenta o passo a passo completo para montar um **cluster RKE2** (3 masters + 3 workers) no **Ubuntu 24.04**, com:

- Rancher em HA
- Ingress NGINX nativo do RKE2
- Nginx externo como load balancer + TLS
- Persistência via NFS (your-nfs-server.yourdomain.com:/homelab-data)
- DNS interno (Pi-hole)

---

## 📌 Infraestrutura

| Host          | Função                  | IP           |
|---------------|-------------------------|--------------|
| nginx         | LB + TLS                | 192.168.1.100 |
| kub-master-1  | RKE2 master             | 192.168.1.101 |
| kub-master-2  | RKE2 master             | 192.168.1.102 |
| kub-master-3  | RKE2 master             | 192.168.1.103 |
| kub-worker-1  | RKE2 worker             | 192.168.1.201 |
| kub-worker-2  | RKE2 worker             | 192.168.1.202 |
| kub-worker-3  | RKE2 worker             | 192.168.1.203 |
| pve1          | NFS server (/homelab-data) | — |

**FQDN Rancher**: `https://rancher.yourdomain.com`

---

## 0) DNS

No Pi-hole:

```
	echo "192.168.1.100 rancher.yourdomain.com" | sudo tee -a /etc/pihole/custom.list
	pihole restartdns
```
1) Nginx externo (192.168.1.100)

Instalar:

```
	sudo apt-get update && sudo apt-get install -y nginx
````
Configuração HTTPS + Proxy
Arquivo: /etc/nginx/sites-available/rancher.conf

```
upstream k8s_ingress_http {
    least_conn;
    server 192.168.1.201:80;
    server 192.168.1.202:80;
    server 192.168.1.203:80;
}

server {
    listen 443 ssl http2;
    server_name rancher.yourdomain.com;

    ssl_certificate     /homelab-data/certs/yourdomain.fullchain.pem;
    ssl_certificate_key /homelab-data/certs/yourdomain.privkey.pem;

    location / {
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Proto https;
        proxy_set_header X-Forwarded-For $remote_addr;
        proxy_pass http://k8s_ingress_http;
    }
}

server {
    listen 80;
    server_name rancher.yourdomain.com;
    return 301 https://$host$request_uri;
}
```
Ativar:

```
	sudo ln -sf /etc/nginx/sites-available/rancher.conf /etc/nginx/sites-enabled/rancher.conf
	sudo nginx -t && sudo systemctl reload nginx
```

Stream para API/Supervisor
Arquivo: /etc/nginx/streams-enabled/rke2.conf

```
upstream rke2_api {
    least_conn;
    server 192.168.1.101:6443;
    server 192.168.1.102:6443;
    server 192.168.1.103:6443;
}
server {
    listen 6443;
    proxy_pass rke2_api;
}

upstream rke2_supervisor {
    least_conn;
    server 192.168.1.101:9345;
    server 192.168.1.102:9345;
    server 192.168.1.103:9345;
}
server {
    listen 9345;
    proxy_pass rke2_supervisor;
}

```

2) Preparar nós VM ´s do Ubuntu 24.04

# desabilitar swap
	sudo swapoff -a
	sudo sed -i.bak '/\sswap\s/ s/^/#/' /etc/fstab

# módulos
	echo -e "br_netfilter\noverlay" | sudo tee /etc/modules-load.d/k8s.conf
	sudo modprobe br_netfilter overlay

# sysctl
```
	cat <<EOF | sudo tee /etc/sysctl.d/99-kubernetes-cri.conf
	net.bridge.bridge-nf-call-iptables=1
	net.bridge.bridge-nf-call-ip6tables=1
	net.ipv4.ip_forward=1
	EOF

	sudo sysctl --system
```
3) RKE2 Masters
```
	curl -sfL https://get.rke2.io | sudo sh -
	sudo systemctl enable rke2-server
```
Configuração /etc/rancher/rke2/config.yaml
```
write-kubeconfig-mode: "0644"
tls-san:
  - 192.168.1.100
  - rancher.yourdomain.com
```
```
	sudo systemctl start rke2-server
```
Pegar token:
```
	sudo cat /var/lib/rancher/rke2/server/node-token
```
Masters 2 e 3
```
write-kubeconfig-mode: "0644"
tls-san:
  - 192.168.1.100
  - rancher.yourdomain.com

server: https://192.168.1.100:9345
token: "<TOKEN_DO_MASTER1>"
```
Iniciar: 
```
	sudo systemctl start rke2-server
```
4) RKE2 Workers
```
	curl -sfL https://get.rke2.io | sudo INSTALL_RKE2_TYPE="agent" sh -
	sudo systemctl enable rke2-agent
```
Configuração:
```
server: https://192.168.1.100:9345
token: "<TOKEN_DO_MASTER1>"
```
Iniciar:
```
	sudo systemctl start rke2-agent
```
5) NFS StorageClass
```
	helm repo add nfs-subdir-external-provisioner https://kubernetes-sigs.github.io/nfs-subdir-external-provisioner
	helm repo update
	kubectl create ns storage
```
Arquivo: nfs-values.yaml
```
nfs:
  server: your-nfs-server.yourdomain.com
  path: /homelab-data

storageClass:
  name: nfs-client
  defaultClass: true
```
Instalar:
```
	helm upgrade --install nfs-client nfs-subdir-external-provisioner/nfs-subdir-external-provisioner \
  -n storage -f nfs-values.yaml
```
6) Rancher
```
	helm repo add rancher-stable https://releases.rancher.com/server-charts/stable
	helm repo update
	kubectl create namespace cattle-system
```
Arquivo: rancher-values.yaml
```
hostname: rancher.yourdomain.com
replicas: 3

affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: node-role.kubernetes.io/control-plane
          operator: DoesNotExist
  podAntiAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
    - labelSelector:
        matchExpressions:
        - key: app
          operator: In
          values: ["rancher"]
      topologyKey: "kubernetes.io/hostname"

resources:
  requests:
    cpu: "250m"
    memory: "512Mi"
  limits:
    cpu: "1000m"
    memory: "2Gi"

startupProbe:
  failureThreshold: 30
  periodSeconds: 10
readinessProbe:
  initialDelaySeconds: 60
livenessProbe:
  initialDelaySeconds: 60

ingress:
  enabled: true
  ingressClassName: "nginx"
  extraAnnotations:
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
```
Instalar:
```
	helm upgrade --install rancher rancher-stable/rancher \
		-n cattle-system -f rancher-values.yaml
```
7) Verificações
```
	kubectl get nodes -o wide
	kubectl -n cattle-system get pods -o wide
	kubectl -n cattle-system get ingress rancher
```
Testes:
```
	curl -I http://192.168.1.201 -H "Host: rancher.yourdomain.com"
```	
302 Location: https://rancher.yourdomain.com/
```
	curl -vkI https://rancher.yourdomain.com
```
Cert válido + HTTP 200/302
