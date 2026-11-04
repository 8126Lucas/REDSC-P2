# Projeto REDSC: Virtualização, Contentores e Orquestração

[![Docker](https://img.shields.io/badge/docker-%230db7ed.svg?style=flat-square&logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/kubernetes-%23326ce5.svg?style=flat-square&logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white)](https://ubuntu.com/)

Este repositório contém a infraestrutura como código (IaC) e os manifestos de orquestração desenvolvidos no âmbito da disciplina de **Redes e Sistemas de Comunicações (REDSC)**. 

O projeto foca-se na implementação de uma arquitetura de microserviços otimizada para ambientes de *Edge Computing*, contrastando a virtualização clássica com a contentorização avançada.

## 👥 Autores
* [**Lucas Santos** (1241008)](https://www.linkedin.com/in/lucas8126/)
* **Tiago Silva** (1201107)

## 🏗️ Arquitetura e Topologia

A infraestrutura foi implementada sobre o hipervisor *bare-metal* **Proxmox VE**, utilizando a seguinte topologia de rede e computação:
* **Nó Principal (Master/Worker):** Máquina Virtual KVM a correr Ubuntu Server 22.04 LTS. Responsável por alojar o motor Docker e o *cluster* k3s em modo *Single-Node*.
* **Cliente de Testes:** Contentor Linux (LXC) utilizado para validação de roteamento externo e regras de firewall.
* **Networking (Edge):** Rede local assente na ponte virtual `vmbr2`, com mapeamento direto à interface `ens18` da VM através de uma topologia de rede isolada do tipo **IPVLAN** L2/L3 (mitigação de latência NAT).

## 🛠️ Tecnologias Utilizadas
* **Docker Engine & Compose:** Para o provisionamento inicial isolado.
* **k3s (Lightweight Kubernetes):** Distribuição otimizada pela Rancher para recursos limitados, utilizando o SQLite em substituição do *etcd*.
* **Nginx & Redis:** *Stack* aplicacional utilizada para testes de alta disponibilidade, roteamento de tráfego e persistência de volumes.

## 📁 Estrutura do Repositório

* `docker-compose.yml`: Manifesto declarativo para provisionamento de uma *stack* Web (Nginx + Redis) operando numa rede isolada `app_net` via Docker Standalone.
* `app-demo.yaml`: Manifesto Kubernetes que provisiona o estado desejado (*desired state*) no *cluster* k3s, incluindo:
  * Um **Deployment** com 3 réplicas (suporte a *auto-healing*).
  * Um **Service** do tipo *NodePort* para balanceamento de carga e exposição na porta 30080.

## 🚀 Como Executar (Quickstart)

### Fase 1: Docker Compose (Stack Local)
Para levantar a infraestrutura inicial via Docker:
```bash
# Iniciar os serviços em background
docker compose up -d

# Verificar os contentores ativos
docker compose ps
```
A aplicação estará disponível em `http://<IP_DA_VM>:8080`.
*(Nota: É necessário encerrar esta stack antes de avançar para o k3s para evitar conflitos de portas, utilizando `docker compose down`).*

### Fase 2: Orquestração k3s
Para aplicar o manifesto de escalonamento no Kubernetes:
```bash
# Aplicar o Deployment e o Service
kubectl apply -f app-demo.yaml

# Verificar o estado dos Pods e do serviço
kubectl get pods -o wide
kubectl get svc nginx-nodeport
```
O serviço orquestrado estará exposto e balanceado entre os 3 *pods* em `http://<IP_DA_VM>:30080`.

## 📊 Diagnóstico e Validação
A integridade da infraestrutura pode ser validada inspecionando os *Endpoints* do serviço, que devem refletir os endereços IP internos (ex: `10.42.0.x`) dos *pods* dinamicamente gerados:
```bash
kubectl describe svc nginx-nodeport
```

---
*Projeto desenvolvido no Instituto Superior de Engenharia do Porto (ISEP).*