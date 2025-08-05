# 🚀 Deploy Prometheus and Grafana on Kubernetes using Terraform & Helm

## 📌 Project Overview

This project demonstrates the deployment of **Prometheus** and **Grafana** on an **Amazon EKS (Elastic Kubernetes Service)** cluster using **Terraform** and **Helm**. The monitoring stack helps visualize and analyze Kubernetes metrics efficiently.

---

## 🎯 Objective

- Provision a Kubernetes cluster using Terraform (EKS).
- Deploy Prometheus and Grafana using Helm charts.
- Configure Prometheus as a data source in Grafana.
- Manage all infrastructure and deployments using Infrastructure as Code (IaC).

---

## 🧰 Tools & Technologies

- **AWS EKS** – Managed Kubernetes Cluster
- **Terraform** – Infrastructure as Code
- **Helm** – Kubernetes Package Manager
- **Prometheus** – Monitoring & Alerting
- **Grafana** – Data Visualization
- **kubectl** – Kubernetes CLI

---

## 📁 Folder Structure

prometheus-grafana-k8s-terraform-helm/
├── terraform/
│ ├── main.tf
│ ├── provider.tf
│ ├── outputs.tf
│ └── variables.tf
├── README.md

## ⚙️ Prerequisites

- AWS CLI configured with credentials
- Terraform installed
- kubectl configured
- Helm installed
- AWS IAM permissions to create EKS, VPC, EC2, IAM Roles

---

## 🚀 Deployment Steps

### 1. Clone the Repository

git clone https://github.com/<your-username>/prometheus-grafana-k8s-terraform-helm.git
cd prometheus-grafana-k8s-terraform-helm/terraform

* Initialize Terraform
	terraform init

* Apply Terraform to Provision EKS & Deploy Monitoring Stack
	terraform apply -auto-approve

* Update kubeconfig
	aws eks --region <your-region> update-kubeconfig --name monitoring-cluster

* Access Prometheus
	kubectl port-forward svc/prometheus-server 9090:80 -n monitoring
	# Access via: http://localhost:9090

* Access Grafana
	kubectl port-forward svc/grafana 3000:80 -n monitoring
	# Access via: http://localhost:3000

* Get Grafana Admin Password
	kubectl get secret --namespace monitoring grafana -o jsonpath="{.data.admin-password}" | base64 --decode
