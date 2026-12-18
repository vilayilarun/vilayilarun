<h1 align="center"><img src="assets/profile-header.svg" width="960" alt="Arun — cloud-native platform engineering" /></h1>

<p align="center">
  <strong>Lead DevOps &amp; Cloud-Native Engineer · Kubernetes Architect</strong>
</p>

<p align="center">
  12+ years in infrastructure and production engineering<br>
  AWS · Microsoft Azure · Google Cloud · VMware · KVM · On-prem data centers
</p>

<p align="center">
  <a href="https://github.com/vilayilarun?tab=repositories">Repositories</a> ·
  <a href="https://medium.com/@vilayilarun">Writing</a> ·
  <a href="https://stackoverflow.com/users/15299659/vilayilarun">Technical Q&amp;A</a> ·
  <a href="https://www.linkedin.com/in/vilayilarun/">LinkedIn</a>
</p>

> [!NOTE]
> **My focus:** Kubernetes platforms, in the cloud and on-prem, that teams can provision consistently, deploy to with confidence, secure at the edge, and troubleshoot in production.

[Engineering focus](#engineering-focus) · [Technology stack](#technology-stack) · [Open source and writing](#open-source-and-writing)

---

## Engineering focus

![Platform engineering workflow showing provisioning, Kubernetes workloads, GitOps delivery, observability, and security across the lifecycle](assets/platform-workflow.svg)

### Kubernetes in the cloud and on-prem

Design and operate container platforms on managed **Amazon EKS, Azure AKS, and Google GKE**, and on self-managed **on-prem Kubernetes and OpenShift** running on VMware and KVM. My work spans cluster provisioning, upgrades, workload packaging, and application delivery, with Linux and Unix systems engineering as the foundation.

### Virtualization and data center infrastructure

Build and run the compute layer under the platform with **VMware vSphere, KVM, and QEMU**: virtual machine templates, capacity planning, and the hosts that carry on-prem Kubernetes nodes.

### Network and firewall security

Protect traffic at the edge and between environments with **FortiGate and Sophos** firewalls on-prem, and cloud-native controls such as **AWS Security Groups and Network Firewall, Azure Firewall and NSGs, and Google Cloud Firewall rules**. That covers segmentation, VPN and site-to-site connectivity, and the rules that let workloads talk only to what they need.

### Infrastructure as code and GitOps

Build repeatable environments with **Terraform, Terragrunt, and Ansible**. I use CI/CD to validate and package changes, and GitOps with **Argo CD or Flux** to manage desired state and keep deployment changes traceable.

### Site reliability and observability

Bring together **metrics, logs, and traces** to investigate production behavior. I work with **Prometheus, Grafana, and OpenTelemetry** for instrumentation and visibility, alongside Loki, Tempo, Elasticsearch, and Kibana for investigation.

### DevSecOps and platform security

Build security checks into infrastructure and delivery workflows. My toolkit covers **secrets management, vulnerability scanning, code analysis, and policy enforcement**, with Vault, Trivy, SonarQube, OPA, and Kyverno.

## Technology stack

| Area | Technologies |
| :--- | :--- |
| **Cloud platforms** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" width="40" height="40" alt="AWS" title="AWS" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/azure/azure-original.svg" width="40" height="40" alt="Azure" title="Azure" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/googlecloud/googlecloud-original.svg" width="40" height="40" alt="Google Cloud" title="Google Cloud" /><br><sub>AWS · Azure · Google Cloud</sub> |
| **Operating systems** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linux/linux-original.svg" width="40" height="40" alt="Linux" title="Linux" /> <img src="assets/icons/unix.svg" width="40" height="40" alt="Unix" title="Unix" /><br><sub>Linux · Unix</sub> |
| **Virtualization** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vmware/vmware-original.svg" width="40" height="40" alt="VMware vSphere" title="VMware vSphere" /> <img src="assets/icons/kvm.svg" width="40" height="40" alt="KVM" title="KVM" /> <img src="assets/icons/qemu.svg" width="40" height="40" alt="QEMU" title="QEMU" /><br><sub>VMware vSphere · KVM · QEMU</sub> |
| **Cloud Kubernetes** | <img src="assets/icons/eks.svg" width="40" height="40" alt="Amazon EKS" title="Amazon EKS" /> <img src="assets/icons/aks.svg" width="40" height="40" alt="Azure AKS" title="Azure AKS" /> <img src="assets/icons/gke.svg" width="40" height="40" alt="Google GKE" title="Google GKE" /><br><sub>Amazon EKS · Azure AKS · Google GKE</sub> |
| **On-prem Kubernetes** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kubernetes/kubernetes-original.svg" width="40" height="40" alt="Kubernetes" title="Kubernetes" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/openshift/openshift-original.svg" width="40" height="40" alt="OpenShift" title="OpenShift" /> <img src="assets/icons/onprem-k8s.svg" width="40" height="40" alt="Kubernetes on VMware / KVM" title="Kubernetes on VMware / KVM" /><br><sub>Kubernetes · OpenShift · Kubernetes on VMware / KVM</sub> |
| **Containers &amp; mesh** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original.svg" width="40" height="40" alt="Docker" title="Docker" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/helm/helm-original.svg" width="40" height="40" alt="Helm" title="Helm" /> <img src="assets/icons/istio.svg" width="40" height="40" alt="Istio" title="Istio" /><br><sub>Docker · Helm · Istio</sub> |
| **Network &amp; firewall security** | <img src="assets/icons/fortigate.svg" width="40" height="40" alt="FortiGate" title="FortiGate" /> <img src="assets/icons/sophos.svg" width="40" height="40" alt="Sophos Firewall" title="Sophos Firewall" /> <img src="assets/icons/aws-firewall.svg" width="40" height="40" alt="AWS Security Groups &amp; Network Firewall" title="AWS Security Groups &amp; Network Firewall" /> <img src="assets/icons/azure-firewall.svg" width="40" height="40" alt="Azure Firewall &amp; NSG" title="Azure Firewall &amp; NSG" /> <img src="assets/icons/gcp-firewall.svg" width="40" height="40" alt="Google Cloud Firewall" title="Google Cloud Firewall" /><br><sub>FortiGate · Sophos Firewall · AWS Security Groups & Network Firewall · Azure Firewall & NSG · Google Cloud Firewall</sub> |
| **Infrastructure as code** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/terraform/terraform-original.svg" width="40" height="40" alt="Terraform" title="Terraform" /> <img src="assets/icons/terragrunt.svg" width="40" height="40" alt="Terragrunt" title="Terragrunt" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/ansible/ansible-original.svg" width="40" height="40" alt="Ansible" title="Ansible" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/pulumi/pulumi-original.svg" width="40" height="40" alt="Pulumi" title="Pulumi" /> <img src="assets/icons/aws-cdk.svg" width="40" height="40" alt="AWS CDK" title="AWS CDK" /><br><sub>Terraform · Terragrunt · Ansible · Pulumi · AWS CDK</sub> |
| **CI/CD &amp; GitOps** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/githubactions/githubactions-original.svg" width="40" height="40" alt="GitHub Actions" title="GitHub Actions" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/gitlab/gitlab-original.svg" width="40" height="40" alt="GitLab CI/CD" title="GitLab CI/CD" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jenkins/jenkins-original.svg" width="40" height="40" alt="Jenkins" title="Jenkins" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/argocd/argocd-original.svg" width="40" height="40" alt="Argo CD" title="Argo CD" /> <img src="assets/icons/argo-workflows.svg" width="40" height="40" alt="Argo Workflows" title="Argo Workflows" /> <img src="assets/icons/flux.svg" width="40" height="40" alt="Flux" title="Flux" /> <img src="assets/icons/spinnaker.svg" width="40" height="40" alt="Spinnaker" title="Spinnaker" /><br><sub>GitHub Actions · GitLab CI/CD · Jenkins · Argo CD · Argo Workflows · Flux · Spinnaker</sub> |
| **Observability** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/prometheus/prometheus-original.svg" width="40" height="40" alt="Prometheus" title="Prometheus" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/grafana/grafana-original.svg" width="40" height="40" alt="Grafana" title="Grafana" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/opentelemetry/opentelemetry-original.svg" width="40" height="40" alt="OpenTelemetry" title="OpenTelemetry" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/grafanaloki/grafanaloki-original.svg" width="40" height="40" alt="Loki" title="Loki" /> <img src="assets/icons/tempo.svg" width="40" height="40" alt="Tempo" title="Tempo" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/elasticsearch/elasticsearch-original.svg" width="40" height="40" alt="Elasticsearch" title="Elasticsearch" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/kibana/kibana-original.svg" width="40" height="40" alt="Kibana" title="Kibana" /><br><sub>Prometheus · Grafana · OpenTelemetry · Loki · Tempo · Elasticsearch · Kibana</sub> |
| **Security &amp; policy** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/vault/vault-original.svg" width="40" height="40" alt="HashiCorp Vault" title="HashiCorp Vault" /> <img src="assets/icons/trivy.svg" width="40" height="40" alt="Trivy" title="Trivy" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/sonarqube/sonarqube-original.svg" width="40" height="40" alt="SonarQube" title="SonarQube" /> <img src="assets/icons/opa.svg" width="40" height="40" alt="OPA" title="OPA" /> <img src="assets/icons/kyverno.svg" width="40" height="40" alt="Kyverno" title="Kyverno" /><br><sub>HashiCorp Vault · Trivy · SonarQube · OPA · Kyverno</sub> |
| **Programming &amp; collaboration** | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/python/python-original.svg" width="40" height="40" alt="Python" title="Python" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/bash/bash-original.svg" width="40" height="40" alt="Bash" title="Bash" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/go/go-original-wordmark.svg" width="40" height="40" alt="Go" title="Go" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/git/git-original.svg" width="40" height="40" alt="Git" title="Git" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/github/github-original.svg" width="40" height="40" alt="GitHub" title="GitHub" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/jira/jira-original.svg" width="40" height="40" alt="Jira" title="Jira" /> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/confluence/confluence-original.svg" width="40" height="40" alt="Confluence" title="Confluence" /><br><sub>Python · Bash · Go · Git · GitHub · Jira · Confluence</sub> |
| **AI &amp; ML** | <img src="assets/icons/openai.svg" width="40" height="40" alt="OpenAI" title="OpenAI" /> <img src="assets/icons/langchain.svg" width="40" height="40" alt="LangChain" title="LangChain" /> <img src="assets/icons/kubeflow.svg" width="40" height="40" alt="Kubeflow" title="Kubeflow" /> <img src="assets/icons/mlflow.svg" width="40" height="40" alt="MLflow" title="MLflow" /><br><sub>OpenAI · LangChain · Kubeflow · MLflow</sub> |

### AI and ML tooling

I’m exploring AI-assisted engineering workflows with **OpenAI and LangChain**, and ML platform tooling with **Kubeflow and MLflow**.

## Open source and writing

| Where | What to explore |
| :--- | :--- |
| **GitHub** | [Public repositories](https://github.com/vilayilarun?tab=repositories) · [Contribution activity](https://github.com/vilayilarun#js-contribution-activity) |
| **Medium** | [Articles and engineering notes](https://medium.com/@vilayilarun) |
| **Stack Overflow** | [Technical Q&amp;A](https://stackoverflow.com/users/15299659/vilayilarun) |

---

<h2 align="center">Let’s connect</h2>

<p align="center">
  I’m open to conversations about Kubernetes architecture, platform engineering,<br>
  network security, and running cloud and on-prem infrastructure reliably.
</p>

<p align="center">
  <strong><a href="https://www.linkedin.com/in/vilayilarun/">Connect on LinkedIn</a></strong> ·
  <a href="#engineering-focus">Engineering focus</a>
</p>
