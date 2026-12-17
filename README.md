<div align="center">

# KubeBoutique AIOps — End-to-End DevSecOps, GitOps & AIOps Platform on AWS EKS

**Tự động hóa triển khai 11 Microservices (Online Boutique) trên Amazon EKS v1.31 với Terraform IaC, GitHub Actions, Trivy, ArgoCD, Observability (Prometheus/Grafana/Loki) và Bộ đôi AIOps (K8sGPT + HolmesGPT + Telegram ChatOps)**

[![AWS EKS](https://img.shields.io/badge/AWS%20EKS-v1.31-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white)](https://aws.amazon.com/eks/)
[![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)](output-repos/online-boutique-gitops/terraform)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](output-repos/online-boutique-gitops/platform/argocd)
[![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-CI%2FCD-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)](output-repos/online-boutique-app/.github/workflows)
[![Trivy](https://img.shields.io/badge/Trivy-DevSecOps-1904DA?style=for-the-badge&logo=aquasecurity&logoColor=white)](output-repos/online-boutique-app/.github/actions/build-and-scan)
[![Docker Hub](https://img.shields.io/badge/Docker%20Hub-ducthinhahihi-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://hub.docker.com/u/ducthinhahihi)
[![Grafana](https://img.shields.io/badge/Observability-Prometheus%20%2B%20Loki-F46800?style=for-the-badge&logo=grafana&logoColor=white)](output-repos/online-boutique-gitops/platform/monitoring)
[![AIOps](https://img.shields.io/badge/AIOps-K8sGPT%20%2B%20HolmesGPT-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)](output-repos/online-boutique-gitops/platform/aiops)

[Báo cáo Đồ án Đầy đủ (BAO_CAO_DO_AN_DEVOPS.md)](BAO_CAO_DO_AN_DEVOPS.md) • [App Repository](https://github.com/DucThinhIsMeX/online-boutique-app) • [GitOps Repository](https://github.com/DucThinhIsMeX/online-boutique-gitops)

</div>

---

## Tổng quan Kiến trúc

Dự án áp dụng kiến trúc **2-Repo GitOps** chuẩn doanh nghiệp, tách biệt hoàn toàn mã nguồn ứng dụng (`online-boutique-app`) khỏi mã nguồn hạ tầng & triển khai (`online-boutique-gitops`), kết hợp **AIOps đa nguồn** tự động chẩn đoán sự cố Kubernetes bằng **Google Gemini (`gemini-3.5-flash-lite`)** và cảnh báo **tiếng Việt tự nhiên** qua **Telegram Bot**:

```mermaid
flowchart LR
    DEV["Developer"] -->|"git push / PR"| APP["GitHub: DucThinhIsMeX/online-boutique-app"]
    APP -->|"Path Filter + Unit Test\n+ Trivy CVE Scan"| CI["GitHub Actions CI/CD\n(Composite Action)"]
    CI -->|"Push SHA & latest"| DH["Docker Hub\n(ducthinhahihi/online-boutique-*)"]
    CI -->|"kustomize edit set image\n(dev -> prod promote)"| GITOPS["GitHub: DucThinhIsMeX/online-boutique-gitops"]

    subgraph AWS["AWS Cloud (us-east-1) — Amazon EKS v1.31"]
        ARGO["ArgoCD\n(App-of-Apps & ApplicationSet)"]
        EKS["Worker Nodes (4x t3.large)\n11 Microservices + Redis + HPA + NetworkPolicy"]
        OBS["Observability\n(Prometheus + Alertmanager + Loki + Grafana)"]
        K8SGPT["K8sGPT Operator\n(language: vietnamese)"]
        HOLMES["HolmesGPT + Bridge\n(vietnamese-rca)"]
    end

    GEMINI["Google Gemini API\n(gemini-3.5-flash-lite)"]
    TG["Telegram Bot\n(ChatOps Tiếng Việt)"]
    USER["End User"] -->|"HTTP :80"| ELB["AWS Load Balancer"] --> EKS

    GITOPS -->|"Pull & Self-Heal"| ARGO --> EKS
    DH -->|"Pull Images"| EKS
    EKS -->|"Metrics & Logs"| OBS
    EKS -->|"Deterministic Analyzers"| K8SGPT
    K8SGPT -->|"Anonymized = true"| GEMINI
    K8SGPT -->|"Notifier (VN)"| TG
    K8SGPT -->|"ServiceMonitor"| OBS
    OBS -->|"Webhook (continue: true)"| HOLMES
    OBS -->|"HTML Alerts"| TG
    HOLMES -->|"Multi-source RCA"| GEMINI
    HOLMES -->|"RCA & kubectl Fix"| TG
```

---

## Điểm nổi bật của Hệ thống

- **Infrastructure as Code (Terraform):** Tự động khởi tạo VPC (`10.0.0.0/16` trên 2 AZs, Public/Private Subnets, Single NAT Gateway), cụm **Amazon EKS v1.31** (`AL2023_x86_64_STANDARD`, `4x t3.large`), tuân thủ chính sách SCP qua IAM Role dựng sẵn (`LabRole`) và lưu trữ state tập trung trên **S3 + DynamoDB State Locking**.
- **CI/CD tối ưu & DevSecOps (`online-boutique-app`):**
  - Chỉ build lại đúng microservice thay đổi nhờ `dorny/paths-filter@v3`.
  - Đóng gói logic chuẩn hóa thành **Composite Action** (`build-and-scan`) kèm Unit Test đa ngôn ngữ (Go, .NET, Node.js, Python, Java).
  - Quét lỗ hổng container bằng **Trivy** (`severity: CRITICAL`, `exit-code: 1`), lưu báo cáo làm **GitHub Artifacts** (14 ngày).
  - Phân tách rõ luồng `pull_request` (chỉ kiểm thử), `push main` (deploy tự động lên `development`) và `promote-prod.yaml` (duyệt thủ công qua **GitHub Environments** có Required Reviewers).
- **GitOps Pull-based (`online-boutique-gitops`):** **ArgoCD** quản lý toàn bộ vòng đời ứng dụng và hạ tầng qua mô hình `App-of-Apps` + `ApplicationSet` (`dev` & `prod` overlays với Kustomize), bật `selfHeal` và `prune`.
- **Bảo mật & Tự động mở rộng:** Cô lập tầng dữ liệu `redis-cart` bằng **Kubernetes `NetworkPolicy`** (`redis-cart-allow-only-cartservice`), tự động scale toàn bộ **10 stateless microservices phục vụ traffic** qua **HPA** (`2 → 6` replicas cho 4 service trọng yếu và `1 → 4` replicas cho 6 service backend còn lại).
- **Observability & Bộ đôi AIOps tiếng Việt:**
  - **Prometheus + Alertmanager + Loki + Promtail + Grafana** thu thập hợp nhất Metrics, Logs và cảnh báo cụm.
  - **K8sGPT Operator** (`language: vietnamese`, `anonymized: true`) + CronJob `k8sgpt-telegram-notifier` tự động quét lỗi cấu hình K8s và gửi hướng dẫn xử lý tiếng Việt về Telegram.
  - **HolmesGPT** (`customSkills.vietnamese-rca`) + `holmesgpt-telegram-bridge` tiếp nhận Alertmanager Webhook, đối chiếu chéo **Kubernetes Events + Prometheus Metrics + Loki Logs** và gửi báo cáo Nguyên nhân Gốc rễ (RCA) kèm lệnh `kubectl` khắc phục về Telegram.

---

## Cấu trúc Workspace

```text
.
├── BAO_CAO_DO_AN_DEVOPS.md                 # Báo cáo đồ án hoàn chỉnh (Chương 1–6, TLTK, Phụ lục P.1–P.10)
├── images/                                 # Bộ ảnh chụp minh chứng thực tế từ AWS EKS, GitHub, Grafana & Telegram
└── output-repos/
    ├── online-boutique-app/                # Repository 1: Mã nguồn 11 microservices & CI/CD
    │   ├── .github/actions/build-and-scan/ # Composite Action (Buildx + Trivy + Docker Hub Push)
    │   ├── .github/workflows/              # ci-cd.yaml & promote-prod.yaml
    │   └── src/                            # 11 Polyglot Microservices (Go, Java, Node.js, Python, .NET)
    └── online-boutique-gitops/             # Repository 2: Terraform IaC, Kustomize, ArgoCD, Monitoring & AIOps
        ├── terraform/                      # bootstrap/ (S3+DynamoDB) & environments/prod/ (VPC, EKS)
        ├── apps/online-boutique/           # Kustomize base/ + overlays/ (dev, prod)
        ├── clusters/prod/                  # ArgoCD Root Application (root-app.yaml)
        ├── platform/                       # argocd/, autoscaling/, security/, monitoring/, aiops/
        └── scripts/                        # bootstrap-cluster.sh & setup-aws-prereqs.sh
```

---

## Stack Công nghệ & 11 Microservices

<details>
<summary><strong>Xem chi tiết bảng Tech Stack và danh sách 11 Microservices + Redis</strong></summary>

### Stack Công nghệ
| Thành phần | Công nghệ sử dụng |
| :--- | :--- |
| **Cloud & Kubernetes** | AWS (`us-east-1`), Amazon EKS v1.31, Managed Node Group (`4x t3.large`, `AL2023_x86_64_STANDARD`), `aws-ebs-csi-driver` (`gp3`) |
| **IaC & Remote State** | Terraform (`vpc`, `eks` modules), S3 State Bucket + DynamoDB State Locking |
| **Container Registry** | Docker Hub (`ducthinhahihi/online-boutique-<service-name>`) |
| **CI/CD & Security** | GitHub Actions (`dorny/paths-filter`, Composite Actions, Environments), Trivy (`0.35.0`) |
| **GitOps & Config** | ArgoCD (`App-of-Apps`, `ApplicationSet`), Kustomize (`dev` & `prod` overlays) |
| **Security & Scaling** | Kubernetes `NetworkPolicy`, `HorizontalPodAutoscaler` (`autoscaling/v2`), `metrics-server` |
| **Observability** | `kube-prometheus-stack` (Prometheus, Alertmanager, Grafana), `loki-stack` (Loki + Promtail) |
| **AIOps & ChatOps** | K8sGPT Operator + `k8sgpt-telegram-notifier`, HolmesGPT + `holmesgpt-telegram-bridge`, Google Gemini (`gemini-3.5-flash-lite`), Telegram Bot |

### 11 Microservices + Redis
| Service | Ngôn ngữ | Giao thức & Port | Vai trò |
| :--- | :--- | :--- | :--- |
| `frontend` | Go | HTTP `80 → 8080` | Giao diện web cửa hàng & điều phối request từ người dùng |
| `cartservice` | C# (.NET) | gRPC `7070` | Quản lý giỏ hàng, kết nối trực tiếp tới `redis-cart` |
| `redis-cart` | Redis Alpine | TCP `6379` | Lưu trữ giỏ hàng (được cô lập bởi `NetworkPolicy`) |
| `productcatalogservice` | Go | gRPC `3550` | Danh mục & tìm kiếm sản phẩm |
| `currencyservice` | Node.js | gRPC `7000` | Quy đổi tỷ giá tiền tệ |
| `paymentservice` | Node.js | gRPC `50051` | Xử lý thanh toán |
| `shippingservice` | Go | gRPC `50051` | Tính phí và tạo mã vận đơn |
| `emailservice` | Python | gRPC `5000 → 8080` | Gửi email xác nhận đơn hàng |
| `checkoutservice` | Go | gRPC `5050` | Điều phối quy trình đặt hàng đa dịch vụ |
| `recommendationservice` | Python | gRPC `8080` | Gợi ý sản phẩm liên quan |
| `adservice` | Java | gRPC `9555` | Cung cấp quảng cáo theo ngữ cảnh |
| `loadgenerator` | Python (Locust) | HTTP Client | Giả lập lưu lượng người dùng liên tục phục vụ kiểm thử tải |

</details>

---

## Quy trình Triển khai Nhanh (Quick Start)

1. **Khởi tạo Terraform Remote State:**
   ```bash
   cd output-repos/online-boutique-gitops/terraform/bootstrap
   terraform init && terraform apply -auto-approve
   ```
2. **Dựng hạ tầng VPC & Amazon EKS (`us-east-1`):**
   ```bash
   cd ../environments/prod
   terraform init && terraform apply -auto-approve
   ```
3. **Cấu hình Secrets & Bootstrap Platform (ArgoCD, Monitoring, AIOps):**
   ```bash
   aws eks update-kubeconfig --region us-east-1 --name online-boutique-prod
   kubectl create namespace k8sgpt-operator-system --dry-run=client -o yaml | kubectl apply -f -
   kubectl create secret generic k8sgpt-secret --from-literal=api-key="<GEMINI_API_KEY>" -n k8sgpt-operator-system
   kubectl create secret generic holmesgpt-secret --from-literal=api-key="<GEMINI_API_KEY>" -n k8sgpt-operator-system
   bash ../../scripts/bootstrap-cluster.sh
   ```
4. **Kiểm tra GitOps & Truy cập Web:**
   ```bash
   kubectl get applications -n argocd
   kubectl get svc frontend -n online-boutique
   ```
5. **Dọn dẹp hạ tầng AWS khi không sử dụng:**
   ```bash
   kubectl delete ns online-boutique online-boutique-dev monitoring k8sgpt-operator-system argocd
   terraform destroy -auto-approve
   ```

---

## Minh chứng Vận hành Thực tế

| Giao diện Web Online Boutique (AWS ELB) | ArgoCD GitOps (`Synced & Healthy`) |
| :---: | :---: |
| ![Online Boutique UI](images/P1-online-boutique-ui.png) | ![ArgoCD UI](images/P2-argocd-ui.png) |

| GitHub Actions CI/CD (3 Jobs + Composite Action) | Grafana Metrics & Loki Logs |
| :---: | :---: |
| ![GitHub Actions CI/CD](images/P3-github-actions-cicd.png) | ![Grafana Dashboard](images/P6-grafana-dashboard.png) |

| K8sGPT Operator (Phân tích Tiếng Việt) | Telegram ChatOps (HolmesGPT RCA + K8sGPT) |
| :---: | :---: |
| ![K8sGPT Results](images/P8-k8sgpt-results.png) | ![Telegram HolmesGPT RCA](images/P10-telegram-holmesgpt.png) |

<details>
<summary><strong>Xem thêm ảnh minh chứng chi tiết (Trivy, Environments, EKS Console, Loki, HolmesGPT CLI)</strong></summary>

- **Trivy Artifacts & Docker Hub:** [Trivy Report](images/P4-trivy-artifacts-dockerhub.png) | [Docker Hub](images/P4-trivy-artifacts-dockerhub-2.png)
- **GitHub Environments:** [Development & Production](images/P5-github-environments.png)
- **Loki Explore Logs:** [Grafana Loki](images/P6-grafana-loki-logs.png)
- **AWS EKS Console:** [Cluster & Node Group](images/P7-aws-eks-console.png)
- **HolmesGPT Multi-source RCA CLI:** [Phần 1](images/P9-holmesgpt-rca.png) | [Phần 2](images/P9-holmesgpt-rca-2.png)
- **K8sGPT Telegram Notifier:** [Cảnh báo tiếng Việt](images/P10-telegram-k8sgpt.png)

</details>

---

## Thông tin Đồ án

- **Môn học:** Công nghệ DevOps và ứng dụng (`NT548.R12` — Học kỳ 1, Năm học 2026–2027)
- **Giảng viên hướng dẫn:** Lê Anh Tuấn (Mã GV: `80523`)
- **Nhóm thực hiện:** Nhóm 10
  - Nguyễn Trường Quang (`23521289`)
  - Nguyễn Bá Thiện (`23521480`)
  - Đào Đức Thịnh (`23521495`)
