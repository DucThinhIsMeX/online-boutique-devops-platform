<div align="center">

# BÁO CÁO ĐỒ ÁN CHUYÊN NGÀNH
### NGÀNH MẠNG MÁY TÍNH & TRUYỀN THÔNG DỮ LIỆU

---

## ĐỀ TÀI:
# XÂY DỰNG VÀ TỰ ĐỘNG HÓA TRIỂN KHAI HỆ THỐNG MICROSERVICES (ONLINE BOUTIQUE) TRÊN AWS EKS THEO KIẾN TRÚC DEVOPS & GITOPS

---

| Thông tin đồ án | Chi tiết |
| :--- | :--- |
| **Môn học** | Công nghệ DevOps và ứng dụng |
| **Lớp** | `NT548.R12` (Học kỳ 1, Năm học 2026–2027) |
| **Giảng viên hướng dẫn** | Lê Anh Tuấn (Mã GV: `80523`) |
| **Nhóm thực hiện** | Nhóm 10 |
| **Thành viên nhóm** | Nguyễn Trường Quang — MSSV: `23521289`<br>Nguyễn Bá Thiện — MSSV: `23521480`<br>Đào Đức Thịnh — MSSV: `23521495` |
| **Nền tảng Cloud** | Amazon Web Services (`us-east-1` — N. Virginia) |
| **Hệ thống điều phối** | Amazon EKS v1.31 + ArgoCD (GitOps App-of-Apps) |
| **Container Registry** | Docker Hub (`ducthinhahihi/online-boutique-<service-name>`) |
| **GitHub Account** | `DucThinhIsMeX` |
| **Repository Ứng dụng** | `https://github.com/DucThinhIsMeX/online-boutique-app` |
| **Repository Hạ tầng & GitOps** | `https://github.com/DucThinhIsMeX/online-boutique-gitops` |

</div>

---

## MỤC LỤC

- [CHƯƠNG 1: TỔNG QUAN ĐỀ TÀI & CƠ SỞ LÝ THUYẾT](#chương-1-tổng-quan-đề-tài--cơ-sở-lý-thuyết)
  - [1.1. Đặt vấn đề & Mục tiêu đồ án](#11-đặt-vấn-đề--mục-tiêu-đồ-án)
  - [1.2. So sánh kiến trúc Monolithic và Microservices](#12-so-sánh-kiến-trúc-monolithic-và-microservices)
  - [1.3. Tổng quan các công nghệ cốt lõi](#13-tổng-quan-các-công-nghệ-cốt-lõi)
- [CHƯƠNG 2: PHÂN TÍCH & THIẾT KẾ KIẾN TRÚC HỆ THỐNG](#chương-2-phân-tích--thiết-kế-kiến-trúc-hệ-thống)
  - [2.1. Kiến trúc tổng quan toàn hệ thống (End-to-End)](#21-kiến-trúc-tổng-quan-toàn-hệ-thống-end-to-end)
  - [2.2. Phân tích 11 Microservices của Online Boutique](#22-phân-tích-11-microservices-của-online-boutique)
  - [2.3. Thiết kế mô hình tách biệt 2 Repository (App Repo vs. GitOps Repo)](#23-thiết-kế-mô-hình-tách-biệt-2-repository-app-repo-vs-gitops-repo)
- [CHƯƠNG 3: TRIỂN KHAI HẠ TẦNG CLOUD VỚI TERRAFORM (INFRASTRUCTURE AS CODE)](#chương-3-triển-khai-hạ-tầng-cloud-với-terraform-infrastructure-as-code)
  - [3.1. Kiến trúc mạng VPC & Cụm AWS EKS](#31-kiến-trúc-mạng-vpc--cụm-aws-eks)
  - [3.2. Quản lý Terraform Remote State với S3 & DynamoDB State Locking](#32-quản-lý-terraform-remote-state-với-s3--dynamodb-state-locking)
  - [3.3. Cấu trúc Module Terraform (`vpc`, `eks`) & Tối ưu phân quyền IAM Role theo chính sách SCP của AWS](#33-cấu-trúc-module-terraform-vpc-eks--tối-ưu-phân-quyền-iam-role-theo-chính-sách-scp-của-aws)
- [CHƯƠNG 4: XÂY DỰNG PIPELINE CI/CD & TỰ ĐỘNG HÓA TRIỂN KHAI GITOPS](#chương-4-xây-dựng-pipeline-cicd--tự-động-hóa-triển-khai-gitops)
  - [4.1. Luồng hoạt động CI/CD Cross-Repo](#41-luồng-hoạt-động-cicd-cross-repo)
  - [4.2. Kiến trúc Composite Action & Tối ưu Workflow chính (`.github/workflows/ci-cd.yaml`)](#42-kiến-trúc-composite-action--tối-ưu-workflow-chính-githubworkflowsci-cdyaml)
  - [4.3. Quản lý đa môi trường với Kustomize, Promote Production & ArgoCD](#43-quản-lý-đa-môi-trường-với-kustomize-promote-production--argocd)
- [CHƯƠNG 5: VẬN HÀNH, BẢO MẬT & GIÁM SÁT HỆ THỐNG (DEVSECOPS & OBSERVABILITY)](#chương-5-vận-hành-bảo-mật--giám-sát-hệ-thống-devsecops--observability)
  - [5.1. Kiến trúc Giám sát & Cô lập mạng](#51-kiến-trúc-giám-sát--cô-lập-mạng)
  - [5.2. Bảo mật với Kubernetes NetworkPolicies & Tự động mở rộng tải với HPA](#52-bảo-mật-với-kubernetes-networkpolicies--tự-động-mở-rộng-tải-với-hpa)
  - [5.3. Giám sát tập trung Metrics & Logs với Prometheus, Grafana và Loki](#53-giám-sát-tập-trung-metrics--logs-với-prometheus-grafana-và-loki)
  - [5.4. Bộ đôi AIOps Chẩn đoán & Điều tra Sự cố (K8sGPT Operator & HolmesGPT)](#54-bộ-đôi-aiops-chẩn-đoán--điều-tra-sự-cố-k8sgpt-operator--holmesgpt)
  - [5.5. Cơ chế Cảnh báo Tức thời & Phản hồi Sự cố qua Telegram (ChatOps Integration)](#55-cơ-chế-cảnh-báo-tức-thời--phản-hồi-sự-cố-qua-telegram-chatops-integration)
- [CHƯƠNG 6: KIỂM THỬ, ĐÁNH GIÁ KẾT QUẢ & HƯỚNG PHÁT TRIỂN](#chương-6-kiểm-thử-đánh-giá-kết-quả--hướng-phát-triển)
  - [6.1. Kịch bản kiểm thử luồng CI/CD End-to-End và kiểm thử chịu tải (`loadgenerator`)](#61-kịch-bản-kiểm-thử-luồng-cicd-end-to-end-và-kiểm-thử-chịu-tải-loadgenerator)
  - [6.2. Các sự cố thực tế trong quá trình triển khai trên AWS EKS](#62-các-sự-cố-thực-tế-trong-quá-trình-triển-khai-trên-aws-eks)
  - [6.3. Tổng hợp các cải tiến kỹ thuật & Hướng phát triển mở rộng](#63-tổng-hợp-các-cải-tiến-kỹ-thuật--hướng-phát-triển-mở-rộng)
- [TÀI LIỆU THAM KHẢO](#tài-liệu-tham-khảo)
- [PHỤ LỤC: DANH MỤC MINH CHỨNG HỆ THỐNG](#phụ-lục-danh-mục-minh-chứng-hệ-thống)

---

## CHƯƠNG 1: TỔNG QUAN ĐỀ TÀI & CƠ SỞ LÝ THUYẾT

### 1.1. Đặt vấn đề & Mục tiêu đồ án

Trong kỷ nguyên điện toán đám mây, các hệ thống thương mại điện tử hiện đại đòi hỏi khả năng phát hành tính năng liên tục (Continuous Delivery), khả năng chịu lỗi cao (High Availability) và mở rộng linh hoạt theo lưu lượng người dùng. Việc triển khai thủ công từng máy chủ, cấu hình mạng bằng giao diện Web Console hoặc đóng gói toàn bộ ứng dụng vào một khối duy nhất không còn đáp ứng được yêu cầu tốc độ và độ tin cậy ở quy mô sản xuất (Production).

**Mục tiêu của đồ án** là xây dựng một nền tảng DevOps & GitOps hoàn chỉnh để tự động hóa từ khâu khởi tạo hạ tầng trên AWS cho đến khi đưa 11 microservices của ứng dụng **Online Boutique** (một hệ thống thương mại điện tử mẫu đa ngôn ngữ do Google Cloud thiết kế) lên vận hành trên **Amazon EKS v1.31**:
1. **Hạ tầng dưới dạng mã (IaC):** Tự động hóa 100% việc tạo VPC, Subnets, NAT Gateway, EKS Cluster và Managed Node Groups bằng **Terraform**, lưu trữ trạng thái tập trung trên **Amazon S3** kết hợp **DynamoDB State Locking**.
2. **Tách biệt 2 Repository (2-Repo GitOps):** Tách bạch mã nguồn ứng dụng (`online-boutique-app`) khỏi mã nguồn hạ tầng & cấu hình triển khai (`online-boutique-gitops`).
3. **CI/CD an toàn (DevSecOps):** Xây dựng pipeline GitHub Actions thông minh chỉ build những microservice thay đổi (`dorny/paths-filter`), quét lỗ hổng container bằng **Trivy** (chặn pipeline bằng `exit-code: '1'` nếu phát hiện lỗ hổng mức `CRITICAL`), đẩy image lên **Docker Hub** (`ducthinhahihi/online-boutique-<service-name>`), và tự động cập nhật tag sang GitOps Repo.
4. **Triển khai liên tục theo mô hình Pull-based (GitOps):** Sử dụng **ArgoCD** với mô hình `App-of-Apps` và `ApplicationSet` kết hợp **Kustomize** để đồng bộ tự động cả môi trường `dev` và `prod`, kèm khả năng tự phục hồi (`selfHeal`) và tự dọn tài nguyên thừa (`prune`).
5. **Bảo mật & Giám sát toàn diện:** Cô lập tầng dữ liệu (`redis-cart`) bằng `NetworkPolicy`, tự động co giãn tải với `HPA`, và giám sát tập trung Metrics + Logs qua **Prometheus, Grafana, Loki**.
6. **Tự động hóa vận hành thông minh (AIOps & ChatOps):** Tích hợp bộ đôi **K8sGPT Operator** và **HolmesGPT** kết nối **Google Gemini API** để tự động quét lỗi cấu hình, điều tra nguyên nhân gốc rễ đa nguồn (Logs + Metrics + Alerts) bằng tiếng Việt và gửi cảnh báo tức thời qua **Telegram Bot**.

---

### 1.2. So sánh kiến trúc Monolithic và Microservices

*Bảng 1.1: So sánh kiến trúc Monolithic và Microservices.*

| Tiêu chí | Kiến trúc Monolithic (Nguyên khối) | Kiến trúc Microservices (Vi dịch vụ) |
| :--- | :--- | :--- |
| **Cấu trúc đóng gói** | Toàn bộ chức năng (UI, Business Logic, Data Access) nằm trong một khối duy nhất. | Chia nhỏ thành các dịch vụ độc lập theo nghiệp vụ (ví dụ: `cartservice`, `paymentservice`, `checkoutservice`). |
| **Công nghệ & Ngôn ngữ** | Bị ràng buộc vào một ngôn ngữ/framework thống nhất. | Đa ngôn ngữ (Polyglot): Go, Java, Python, Node.js, C#/.NET có thể cùng tồn tại trong một hệ thống. |
| **Khả năng mở rộng (Scaling)** | Phải nhân bản toàn bộ ứng dụng ngay cả khi chỉ một chức năng bị quá tải. | Mở rộng độc lập từng dịch vụ có tải cao (ví dụ: dùng HPA cho riêng `frontend` và `checkoutservice`). |
| **Triển khai & Rủi ro (CI/CD)** | Một thay đổi nhỏ đòi hỏi build và deploy lại toàn bộ hệ thống; lỗi một module có thể làm sập cả tiến trình. | Tách biệt vòng đời phát hành; chỉ build/deploy đúng service thay đổi (Path Filtering) và cô lập lỗi (Fault Isolation). |
| **Độ phức tạp vận hành** | Đơn giản ở giai đoạn đầu, không cần Service Discovery phức tạp. | Đòi hỏi công cụ điều phối container (Kubernetes), quản lý mạng, giao tiếp gRPC/HTTP và giám sát tập trung (Observability). |

---

### 1.3. Tổng quan các công nghệ cốt lõi

- **Terraform (Infrastructure as Code):** Công cụ khai báo hạ tầng bằng ngôn ngữ HCL (HashiCorp Configuration Language), cho phép tái tạo môi trường nhất quán, kiểm soát thay đổi qua `terraform plan` và quản lý trạng thái tập trung qua Remote Backend.
- **Amazon EKS (Elastic Kubernetes Service):** Dịch vụ Kubernetes được quản lý trên AWS, tự động hóa vận hành Control Plane (API Server, etcd, Scheduler) và tích hợp sâu với VPC, ELB và IAM.
- **Kustomize:** Công cụ quản lý cấu hình Kubernetes gốc (không cần template phức tạp), cho phép tái sử dụng bộ manifest chuẩn ở `base/` và ghi đè tham số riêng (namespace, replicas, image tag, patch LoadBalancer) qua `overlays/dev` và `overlays/prod`.
- **GitOps & ArgoCD:** Phương pháp lấy **Git làm nguồn chân lý duy nhất (Single Source of Truth)**. Thay vì CI dùng `kubectl apply` đẩy thẳng vào cluster (Push-based, dễ lộ kubeconfig), ArgoCD chạy bên trong EKS sẽ chủ động kéo cấu hình từ Git (Pull-based), phát hiện lệch trạng thái (`OutOfSync`) và đồng bộ hóa an toàn.
- **DevSecOps với Trivy:** Tích hợp kiểm tra bảo mật ngay trong giai đoạn CI (`aquasecurity/trivy-action@0.35.0`), quét các thư viện hệ điều hành (`os`) và thư viện ứng dụng (`library`) bên trong Docker image để phát hiện và chặn CVE mức `CRITICAL` trước khi cho phép đẩy lên Registry.
- **Observability (Prometheus, Grafana, Loki):** Kết hợp bộ ba trụ cột giám sát: **Prometheus** thu thập chỉ số (Metrics) theo mô hình pull, **Loki + Promtail** thu thập nhật ký (Logs) từ các Pod, và **Grafana** trực quan hóa hợp nhất trên một giao diện Dashboard.
- **AIOps & ChatOps trong vận hành Kubernetes (K8sGPT Operator, HolmesGPT & Telegram):** Ứng dụng trí tuệ nhân tạo (Google Gemini `gemini-3.5-flash-lite`) kết hợp bộ đôi công cụ bổ trợ: **K8sGPT Operator** (quét định kỳ bằng Deterministic Analyzers, ẩn danh hóa dữ liệu cụm `anonymized: true` và giải thích lỗi cấu hình K8s) và **HolmesGPT** (điều tra sự cố đa nguồn theo cảnh báo Alertmanager bằng cách đối chiếu đồng thời Kubernetes Events, Prometheus Metrics và Loki Logs), sau đó tự động gửi báo cáo nguyên nhân gốc rễ (RCA) bằng tiếng Việt cùng đề xuất lệnh `kubectl` qua kênh **ChatOps Telegram Bot**.

---

## CHƯƠNG 2: PHÂN TÍCH & THIẾT KẾ KIẾN TRÚC HỆ THỐNG

### 2.1. Kiến trúc tổng quan toàn hệ thống (End-to-End)

Hệ thống được thiết kế theo luồng khép kín từ lúc lập trình viên đẩy mã nguồn lên GitHub cho đến khi người dùng cuối truy cập ứng dụng qua AWS Load Balancer.

```mermaid
flowchart LR
    DEV["Developer"] -->|"git push (src/)"| APP_REPO["GitHub: DucThinhIsMeX/online-boutique-app"]
    APP_REPO -->|"Trigger"| CI["GitHub Actions CI\n(Path Filter + Build + Trivy)"]
    CI -->|"Push Image\n(SHA & latest)"| DH["Docker Hub\n(ducthinhahihi/online-boutique-*)"]
    CI -->|"kustomize edit set image\n(GITOPS_TOKEN)"| GITOPS_REPO["GitHub: DucThinhIsMeX/online-boutique-gitops"]

    subgraph AWS["AWS Cloud (us-east-1)"]
        subgraph EKS["Amazon EKS v1.31 (VPC Public/Private Subnets)"]
            ARGO["ArgoCD\n(App-of-Apps)"]
            NODES["Worker Nodes (4x t3.large)\n11 Microservices + Redis"]
            OBS["Observability Stack\n(Prometheus + Grafana + Loki)"]
            AIOPS["K8sGPT Operator\n(Static Config Analyzer)"]
            HOLMES["HolmesGPT\n(Alert-driven RCA)"]
        end
        ELB["AWS Load Balancer\n(Public Subnets)"]
    end

    GEMINI["Google Gemini API\n(gemini-3.5-flash-lite)"]
    TG["Telegram Bot\n(ChatOps Notification)"]

    GITOPS_REPO -->|"Pull & Sync"| ARGO
    ARGO -->|"Deploy & Self-Heal"| NODES
    DH -->|"Pull Images"| NODES
    NODES -->|"Metrics & Logs"| OBS
    NODES -->|"Scan Pod/Svc/HPA"| AIOPS
    OBS -->|"Alertmanager/Metrics/Logs"| HOLMES
    AIOPS -->|"Anonymized Prompt"| GEMINI
    HOLMES -->|"Multi-source RCA"| GEMINI
    AIOPS -->|"ServiceMonitor Metrics"| OBS
    AIOPS -->|"Notifier (VN)"| TG
    OBS -->|"HTML Alerts"| TG
    HOLMES -->|"RCA & Fix Report"| TG
    USER["End User"] -->|"HTTP :80"| ELB -->|"Route Traffic"| NODES
```

*Hình 2.1: Sơ đồ kiến trúc tổng quan End-to-End của hệ thống Online Boutique trên AWS EKS.*

---

### 2.2. Phân tích 11 Microservices của Online Boutique

Ứng dụng **Online Boutique** bao gồm **11 microservices** giao tiếp nội bộ qua giao thức **gRPC** hiệu năng cao và sử dụng **Redis (`redis-cart`)** làm bộ nhớ lưu trữ giỏ hàng.

```mermaid
flowchart TD
    USER["End User / Browser"] -->|"HTTP :80"| FE["frontend\n(Go :8080)"]
    LG["loadgenerator\n(Python/Locust)"] -->|"HTTP Load Test"| FE

    FE -->|"gRPC :3550"| PC["productcatalogservice\n(Go :3550)"]
    FE -->|"gRPC :7000"| CUR["currencyservice\n(Node.js :7000)"]
    FE -->|"gRPC :7070"| CART["cartservice\n(C# .NET :7070)"]
    FE -->|"gRPC :8080"| REC["recommendationservice\n(Python :8080)"]
    FE -->|"gRPC :50051"| SHIP["shippingservice\n(Go :50051)"]
    FE -->|"gRPC :9555"| AD["adservice\n(Java :9555)"]
    FE -->|"gRPC :5050"| CHK["checkoutservice\n(Go :5050)"]

    CART -->|"TCP :6379"| REDIS["redis-cart\n(Redis Alpine)"]
    REC -->|"gRPC :3550"| PC

    CHK -->|"gRPC :3550"| PC
    CHK -->|"gRPC :50051"| SHIP
    CHK -->|"gRPC :50051"| PAY["paymentservice\n(Node.js :50051)"]
    CHK -->|"gRPC :5000->8080"| EMAIL["emailservice\n(Python :8080)"]
    CHK -->|"gRPC :7000"| CUR
    CHK -->|"gRPC :7070"| CART
```

*Hình 2.2: Sơ đồ kiến trúc giao tiếp giữa 11 Microservices và Redis.*

Bảng dưới đây tổng hợp chi tiết cấu hình kỹ thuật trích xuất trực tiếp từ các file YAML trong `output-repos/online-boutique-gitops/apps/online-boutique/base/`:

*Bảng 2.1: Tổng hợp thông số kỹ thuật 11 Microservices và Redis.*

| STT | Tên Service | Ngôn ngữ | Giao thức & Port (Service → Container) | CPU Request / Limit | RAM Request / Limit | Probe kiểm tra sức khỏe |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `frontend` | Go | HTTP `80 → 8080` | `100m` / `200m` | `64Mi` / `128Mi` | `httpGet /_healthz:8080` |
| 2 | `cartservice` | C# (.NET) | gRPC `7070 → 7070` | `200m` / `300m` | `64Mi` / `128Mi` | `grpc :7070` |
| 3 | `productcatalogservice` | Go | gRPC `3550 → 3550` | `100m` / `200m` | `64Mi` / `128Mi` | `grpc :3550` |
| 4 | `currencyservice` | Node.js | gRPC `7000 → 7000` | `100m` / `200m` | `64Mi` / `128Mi` | `grpc :7000` |
| 5 | `paymentservice` | Node.js | gRPC `50051 → 50051` | `100m` / `200m` | `64Mi` / `128Mi` | `grpc :50051` |
| 6 | `shippingservice` | Go | gRPC `50051 → 50051` | `100m` / `200m` | `64Mi` / `128Mi` | `grpc :50051` |
| 7 | `emailservice` | Python | gRPC `5000 → 8080` | `100m` / `200m` | `64Mi` / `128Mi` | `grpc :8080` |
| 8 | `checkoutservice` | Go | gRPC `5050 → 5050` | `100m` / `200m` | `64Mi` / `128Mi` | `grpc :5050` |
| 9 | `recommendationservice` | Python | gRPC `8080 → 8080` | `100m` / `200m` | `220Mi` / `450Mi` | `grpc :8080` |
| 10 | `adservice` | Java | gRPC `9555 → 9555` | `200m` / `300m` | `180Mi` / `300Mi` | `grpc :9555` |
| 11 | `loadgenerator` | Python (Locust) | HTTP client (`frontend:80`) | `300m` / `500m` | `256Mi` / `512Mi` | `initContainer` kiểm tra HTTP 200 |
| 12 | `redis-cart` | Redis (`redis:alpine`) | TCP `6379 → 6379` | `70m` / `125m` | `200Mi` / `256Mi` | `tcpSocket :6379` |

> **Nhận xét bảo mật Pod:** Toàn bộ 12 Deployment trong `apps/online-boutique/base/` đều áp dụng cấu hình bảo mật chặt chẽ: `runAsNonRoot: true`, `runAsUser: 1000`, `allowPrivilegeEscalation: false`, `readOnlyRootFilesystem: true` và `capabilities.drop: ["ALL"]`.

---

### 2.3. Thiết kế mô hình tách biệt 2 Repository (App Repo vs. GitOps Repo)

Thay vì gộp chung mã nguồn ứng dụng và manifest Kubernetes vào một kho lưu trữ duy nhất, đồ án áp dụng kiến trúc **2 Repository chuẩn doanh nghiệp**:

1. **Repository 1 — `online-boutique-app` (Application Repo):**
   - Chỉ chứa mã nguồn 11 microservices trong `src/`, Composite Action (`.github/actions/build-and-scan/action.yml`) và các pipeline CI/CD (`.github/workflows/ci-cd.yaml`, `.github/workflows/promote-prod.yaml`).
   - Dành cho đội ngũ phát triển ứng dụng (Developers).
2. **Repository 2 — `online-boutique-gitops` (Infrastructure & GitOps Repo):**
   - Chứa toàn bộ mã nguồn Terraform (`terraform/`), Kustomize manifests (`apps/`), cấu hình ArgoCD & nền tảng (`clusters/`, `platform/`) và các script vận hành (`scripts/`).
   - Dành cho đội ngũ DevOps / Platform Engineers và làm nguồn đồng bộ duy nhất cho ArgoCD.

**Lý do lựa chọn mô hình 2 Repository:**
- **Tránh vòng lặp CI/CD vô tận (Infinite CI Loop):** Khi CI cập nhật tag image vào GitOps repo, pipeline build code của App repo không bị kích hoạt lại.
- **Phân quyền bảo mật (Least Privilege):** Developer không có quyền sửa trực tiếp cấu hình hạ tầng Terraform, NetworkPolicy hay thông số Production trên GitOps repo.
- **Lịch sử kiểm toán (Audit Trail) rõ ràng:** Mọi thay đổi về hạ tầng và phiên bản triển khai trên cụm EKS đều được ghi nhận bằng Git commit riêng biệt, hỗ trợ rollback tức thì bằng `git revert`.

---

## CHƯƠNG 3: TRIỂN KHAI HẠ TẦNG CLOUD VỚI TERRAFORM (INFRASTRUCTURE AS CODE)

### 3.1. Kiến trúc mạng VPC & Cụm AWS EKS

Hạ tầng AWS được triển khai tại region **`us-east-1`**, trải rộng trên **2 Availability Zones** để đảm bảo tính sẵn sàng cao (High Availability) nhưng vẫn tối ưu chi phí bằng cơ chế `single_nat_gateway = true`.

```mermaid
flowchart TB
    subgraph AWS_REGION["AWS Region: us-east-1"]
        S3["S3 State Bucket\n(online-boutique-tfstate-302913438297-us-east-1)"]
        DDB["DynamoDB Table\n(online-boutique-tfstate-lock)"]
        IAM["Pre-existing IAM Role\n(LabRole)"]

        subgraph VPC["VPC (10.0.0.0/16)"]
            IGW["Internet Gateway"]

            subgraph AZ1["Availability Zone 1"]
                PUB1["Public Subnet 1\n(elb = 1)"]
                PRIV1["Private Subnet 1\n(internal-elb = 1)"]
                NAT["NAT Gateway + EIP"]
            end

            subgraph AZ2["Availability Zone 2"]
                PUB2["Public Subnet 2\n(elb = 1)"]
                PRIV2["Private Subnet 2\n(internal-elb = 1)"]
            end

            ELB["AWS Load Balancer"]
            EKS_CP["EKS Control Plane (v1.31)"]
            NG["EKS Managed Node Group\n(4x t3.large)"]
        end
    end

    IGW --- PUB1
    IGW --- PUB2
    PUB1 --- NAT
    NAT --> PRIV1
    NAT --> PRIV2
    PUB1 --- ELB
    PUB2 --- ELB
    PRIV1 --- NG
    PRIV2 --- NG
    EKS_CP --- NG
    IAM -.->|"Attach Role"| EKS_CP
    IAM -.->|"Attach Role"| NG
    S3 --- DDB
```

*Hình 3.1: Sơ đồ hạ tầng mạng VPC, Subnets, EKS Control Plane và Remote State trên AWS.*

---

### 3.2. Quản lý Terraform Remote State với S3 & DynamoDB State Locking

Để tránh mất mát file `terraform.tfstate` cục bộ và ngăn xung đột khi nhiều thao tác chạy đồng thời, thư mục `terraform/bootstrap/` khởi tạo:
- **Amazon S3 Bucket (`online-boutique-tfstate-302913438297-us-east-1`):** Bật Versioning, mã hóa AES256 và chặn toàn bộ truy cập công cộng (`aws_s3_bucket_public_access_block`).
- **Amazon DynamoDB Table (`online-boutique-tfstate-lock`):** Sử dụng khóa chính `LockID` với chế độ `PAY_PER_REQUEST` để khóa trạng thái (State Locking).

Cấu hình kết nối tại `terraform/environments/prod/backend.tf`:

```hcl
terraform {
  backend "s3" {
    bucket         = "online-boutique-tfstate-302913438297-us-east-1"
    key            = "prod/terraform.tfstate"
    region         = "us-east-1"
    dynamodb_table = "online-boutique-tfstate-lock"
    encrypt        = true
  }
}
```

---

### 3.3. Cấu trúc Module Terraform (`vpc`, `eks`) & Tối ưu phân quyền IAM Role theo chính sách SCP của AWS

Mã nguồn Terraform được module hóa sạch sẽ trong `terraform/modules/`:

1. **Module `vpc` (`terraform/modules/vpc/main.tf`):**
   - Tự động chia dải IP `10.0.0.0/16` bằng hàm `cidrsubnet()` thành 2 Public Subnets và 2 Private Subnets.
   - Gắn đầy đủ các tag khám phá mạng của Kubernetes và AWS Load Balancer:
     - Public Subnets: `"kubernetes.io/role/elb" = "1"` và `"kubernetes.io/cluster/${var.cluster_name}" = "shared"`.
     - Private Subnets: `"kubernetes.io/role/internal-elb" = "1"` và `"kubernetes.io/cluster/${var.cluster_name}" = "shared"`.

2. **Module `eks` (`terraform/modules/eks/main.tf`) & Giải pháp tái sử dụng `LabRole`:**
   - Tối ưu hóa phân quyền theo chính sách bảo mật tập trung (**Service Control Policies - SCP**) và tái sử dụng IAM Role được cấp phát sẵn (`LabRole`) nhằm tuân thủ nguyên tắc quản trị quyền hạn tập trung trên tài khoản AWS (hạn chế quyền khởi tạo trực tiếp `iam:CreateRole`, `iam:CreateOpenIDConnectProvider` từ môi trường triển khai).
   - Do đó, module `iam` đã được loại bỏ hoàn toàn; toàn bộ quyền của EKS Cluster và Managed Node Group đều gắn role dựng sẵn `arn:aws:iam::302913438297:role/LabRole`, kết hợp dùng **AL2023 AMI (`AL2023_x86_64_STANDARD`)** cho EKS v1.31 với thông số Node Group khai báo trong `terraform/environments/prod/terraform.tfvars` (`4x t3.large`, `min_size = 3`, `max_size = 6`):

```hcl
resource "aws_eks_cluster" "this" {
  name     = var.cluster_name
  version  = var.cluster_version
  role_arn = var.lab_role_arn

  vpc_config {
    subnet_ids              = var.private_subnet_ids
    endpoint_private_access = true
    endpoint_public_access  = true
  }

  access_config {
    authentication_mode                         = "API_AND_CONFIG_MAP"
    bootstrap_cluster_creator_admin_permissions = true
  }
}

resource "aws_eks_node_group" "this" {
  cluster_name    = aws_eks_cluster.this.name
  node_group_name = "${var.cluster_name}-default-ng"
  node_role_arn   = var.lab_role_arn
  subnet_ids      = var.private_subnet_ids

  ami_type       = "AL2023_x86_64_STANDARD"
  instance_types = var.node_instance_types
  capacity_type  = var.capacity_type
  disk_size      = var.node_disk_size

  scaling_config {
    desired_size = var.node_desired_size
    min_size     = var.node_min_size
    max_size     = var.node_max_size
  }
}
```

- Đồng thời, 4 EKS Managed Add-ons (`vpc-cni`, `kube-proxy`, `coredns`, `aws-ebs-csi-driver`) được khai báo tự động trong module `eks`.

---

## CHƯƠNG 4: XÂY DỰNG PIPELINE CI/CD & TỰ ĐỘNG HÓA TRIỂN KHAI GITOPS

### 4.1. Luồng hoạt động CI/CD Cross-Repo

```mermaid
sequenceDiagram
    autonumber
    actor Dev as Developer
    participant AppRepo as "GitHub: DucThinhIsMeX/online-boutique-app"
    participant GHA as "GitHub Actions (ci-cd / promote-prod)"
    participant Action as "Composite Action: build-and-scan"
    participant Trivy as "Trivy Scanner & Artifacts"
    participant DH as "Docker Hub"
    participant GitOpsRepo as "GitHub: DucThinhIsMeX/online-boutique-gitops"
    participant Argo as "ArgoCD (EKS)"

    Dev->>AppRepo: git push / pull_request (src/frontend/...)
    AppRepo->>GHA: Kích hoạt ci-cd.yaml (detect-changes)
    GHA->>GHA: dorny/paths-filter xuất matrix services
    GHA->>GHA: Chạy Unit Test theo ngôn ngữ
    GHA->>Action: Gọi ./.github/actions/build-and-scan
    Action->>Action: Docker Buildx (load: true, GHA cache)
    Action->>Trivy: Quét CVE CRITICAL & xuất trivy-frontend.txt
    Trivy-->>GHA: Upload GitHub Artifact (retention 14 ngày)

    alt "pull_request (Chỉ kiểm tra chất lượng PR)"
        GHA-->>Dev: Báo kết quả Test & Trivy (không push image)
    else "push main / workflow_dispatch"
        Action->>DH: Push tag Git SHA & latest
        GHA->>GitOpsRepo: Job update-gitops-dev (env: development)
        GitOpsRepo->>Argo: ArgoCD sync tự động lên online-boutique-dev
        Dev->>GHA: Chạy thủ công promote-prod.yaml (env: production)
        Note over GHA: Chờ Required Reviewers phê duyệt
        GHA->>GitOpsRepo: Đồng bộ tag từ overlays/dev sang overlays/prod
        GitOpsRepo->>Argo: ArgoCD Rolling Update lên online-boutique (Prod)
    end
```

*Hình 4.1: Sequence Diagram mô tả luồng CI/CD với Composite Action, Trivy Artifact, phân nhánh PR/Push và Promote lên Production.*

---

### 4.2. Kiến trúc Composite Action & Tối ưu Workflow chính (`.github/workflows/ci-cd.yaml`)

Thay vì lặp lại các bước cài đặt Buildx, build Docker, quét Trivy và push Docker Hub cho từng microservice, hệ thống áp dụng **Composite Action** kết hợp **3 Jobs phụ thuộc (`needs`)** trong `.github/workflows/ci-cd.yaml`:

1. **Composite Action tái sử dụng (`.github/actions/build-and-scan/action.yml`):**
   - Đóng gói trọn vẹn vòng đời build–scan–push vào một action dùng chung, tự động xử lý build context đặc thù cho `cartservice` (`./src/cartservice/src` thay vì `./src/<service-name>`), sử dụng cache layer `type=gha`, xuất báo cáo Trivy ra file `trivy-<service-name>.txt` (chặn pipeline với `exit-code: '1'` nếu có lỗ hổng `CRITICAL`) và push 2 tags (`<sha>` và `latest`) khi `push-image == 'true'`:

```yaml
inputs:
  service-name: { required: true }
  docker-username: { required: true }
  docker-token: { required: true }
  image-tag: { required: true }
  push-image: { required: false, default: 'true' }
runs:
  using: 'composite'
  steps:
    - uses: docker/setup-buildx-action@v3
    - uses: docker/build-push-action@v6
      with:
        context: ${{ steps.paths.outputs.context }}
        load: true
        push: false
        cache-from: type=gha,scope=${{ inputs.service-name }}
        cache-to: type=gha,mode=max,scope=${{ inputs.service-name }}
    - uses: aquasecurity/trivy-action@0.35.0
      with:
        image-ref: ${{ steps.paths.outputs.sha_tag }}
        format: 'table'
        output: 'trivy-${{ inputs.service-name }}.txt'
        exit-code: '1'
        severity: 'CRITICAL'
```

2. **Chuỗi 3 Jobs phụ thuộc trong `.github/workflows/ci-cd.yaml`:**
   - **Job 1 — `detect-changes`:** Bỏ qua các thay đổi chỉ liên quan đến tài liệu (`paths-ignore: ['README.md', 'docs/**']`), sử dụng `dorny/paths-filter@v3` để xác định chính xác các microservice bị sửa trong `src/<service-name>/**` (hoặc nhận lựa chọn thủ công qua `workflow_dispatch`), xuất output JSON matrix `services`.
   - **Job 2 — `build-test-push` (`needs: detect-changes`):** Chỉ chạy khi `services != '[]'`, thực thi song song theo `strategy.matrix` (`fail-fast: false`, `max-parallel: 4`). Trước khi gọi Composite Action `./.github/actions/build-and-scan`, job chạy **Unit Test / Compile Check theo từng ngôn ngữ** (`go test ./...`, `dotnet test`, `node --check && npm test`, `python3 -m compileall`, `./gradlew compileJava`), sau đó upload file `trivy-${{ matrix.service }}.txt` lên **GitHub Artifacts** (`actions/upload-artifact@v4`, `retention-days: 14`) phục vụ kiểm toán bảo mật.
   - **Job 3 — `update-gitops-dev` (`needs: [detect-changes, build-test-push]`):** Gắn `environment: development` và điều kiện `github.event_name != 'pull_request'` (đảm bảo PR chỉ kiểm tra chất lượng mà không đẩy image rác hay triển khai). Khi code hợp lệ trên `main`, job checkout `DucThinhIsMeX/online-boutique-gitops` bằng `secrets.GITOPS_TOKEN`, chạy `kustomize edit set image` cập nhật tag `${{ github.sha }}` vào `apps/online-boutique/overlays/dev/kustomization.yaml` và commit với thông điệp `chore(gitops): update dev image tags to ${{ github.sha }} [skip ci]`.

---

### 4.3. Quản lý đa môi trường với Kustomize, Promote Production & ArgoCD

1. **Cấu trúc Kustomize (`apps/online-boutique/`):**
   - `base/`: Chứa 12 file manifest tách rời cho từng service (`frontend.yaml`, `cartservice.yaml`, ..., `redis-cart.yaml`) với `imagePullPolicy: Always`.
   - `overlays/dev/kustomization.yaml`: Triển khai vào namespace `online-boutique-dev`, được `ci-cd.yaml` tự động cập nhật tag SHA mới nhất.
   - `overlays/prod/kustomization.yaml`: Triển khai vào namespace `online-boutique`, tăng `replicas: 2` cho 4 service trọng yếu (`frontend`, `checkoutservice`, `cartservice`, `productcatalogservice`) và áp dụng patch `frontend-lb-patch.yaml` chuyển `frontend` Service thành `type: LoadBalancer`.

2. **Cơ chế Promote từ Dev lên Production (`.github/workflows/promote-prod.yaml` & GitHub Environments):**
   - Hệ thống tách biệt rõ ràng giữa **triển khai tự động lên `development`** (`update-gitops-dev`) và **promote có kiểm soát lên `production`** thông qua workflow `promote-prod.yaml` kích hoạt thủ công (`workflow_dispatch`, nhận `inputs.image_tag` mặc định `'from-dev'`).
   - Job `promote-to-prod` gắn **`environment: production`**, cho phép cấu hình **Required Reviewers** trên GitHub Environments để quản trị viên phê duyệt trước khi đồng bộ tag từ `overlays/dev/kustomization.yaml` sang `overlays/prod/kustomization.yaml`:

```yaml
jobs:
  promote-to-prod:
    name: Promote Image Tags to Production
    runs-on: ubuntu-latest
    environment: production
    steps:
      - uses: actions/checkout@v4
        with:
          repository: DucThinhIsMeX/online-boutique-gitops
          token: ${{ secrets.GITOPS_TOKEN }}
          path: gitops-repo
```

3. **ArgoCD App-of-Apps & ApplicationSet (`clusters/prod/` & `platform/argocd/`):**
   - `clusters/prod/root-app.yaml` đóng vai trò Root Application theo dõi thư mục `platform/argocd` trên `https://github.com/DucThinhIsMeX/online-boutique-gitops.git`.
   - `platform/argocd/applicationset-apps.yaml` sử dụng `List generator` để tự động sinh ra 2 ArgoCD Applications là `online-boutique-dev` và `online-boutique-prod`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: online-boutique-envs
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - env: dev
            namespace: online-boutique-dev
            path: apps/online-boutique/overlays/dev
          - env: prod
            namespace: online-boutique
            path: apps/online-boutique/overlays/prod
```

   - Cả hai môi trường đều bật `automated: prune: true, selfHeal: true` và `CreateNamespace=true`.

---

## CHƯƠNG 5: VẬN HÀNH, BẢO MẬT & GIÁM SÁT HỆ THỐNG (DEVSECOPS & OBSERVABILITY)

### 5.1. Kiến trúc Giám sát & Cô lập mạng

```mermaid
flowchart LR
    subgraph NS_APP["Namespace: online-boutique"]
        FE["frontend"]
        CART["cartservice"]
        OTHER["Other Pods\n(adservice, checkout...)"]
        REDIS["redis-cart\n(TCP :6379)"]
        NP["NetworkPolicy:\nredis-cart-allow-only-cartservice"]
    end

    subgraph NS_MON["Namespace: monitoring"]
        PROM["Prometheus\n(kube-prometheus-stack)"]
        AM["Alertmanager\n(Webhook Alerts)"]
        PROMTAIL["Promtail\n(DaemonSet)"]
        LOKI["Loki\n(Log Storage)"]
        GRAF["Grafana\n(Unified Dashboards)"]
    end

    subgraph NS_AIOPS["Namespace: k8sgpt-operator-system"]
        K8SGPT["K8sGPT Operator\n(k8sgpt-eks-analyzer)"]
        HOLMES["HolmesGPT\n(Multi-source RCA)"]
        RESULT["CRD Result\n(Config Root Cause)"]
    end

    GEMINI["Google Gemini API\n(gemini-3.5-flash-lite)"]
    TG["Telegram Bot\n(Engineer ChatOps)"]

    CART -->|"Allow TCP :6379"| REDIS
    OTHER -.->|"BLOCKED by NetworkPolicy"| REDIS
    FE -.->|"BLOCKED by NetworkPolicy"| REDIS
    NP --- REDIS

    NS_APP -->|"Scrape /metrics"| PROM
    PROM -->|"Firing Alerts"| AM
    NS_APP -->|"Container Logs"| PROMTAIL --> LOKI
    NS_APP -->|"Deterministic Analyzers"| K8SGPT
    AM -->|"Webhook (continue: true)"| HOLMES
    AM -->|"HTML Alert"| TG
    PROM -->|"Query Metrics"| HOLMES
    LOKI -->|"Query Logs"| HOLMES
    K8SGPT -->|"Anonymize = true"| GEMINI
    HOLMES -->|"Correlate Context"| GEMINI
    GEMINI -->|"AI Explanation"| RESULT
    K8SGPT -->|"Notifier (VN)"| TG
    HOLMES -->|"RCA & Fix Commands"| TG
    K8SGPT -->|"ServiceMonitor (k8sgpt_results_by_type)"| PROM
    PROM --> GRAF
    LOKI --> GRAF
```

*Hình 5.1: Sơ đồ cô lập mạng cho `redis-cart`, thu thập Metrics/Logs, bộ đôi AIOps và kênh ChatOps Telegram Bot.*

---

### 5.2. Bảo mật với Kubernetes NetworkPolicies & Tự động mở rộng tải với HPA

1. **Cô lập tầng dữ liệu bằng NetworkPolicy (`platform/security/redis-networkpolicy.yaml`):**
   - Theo nguyên tắc Zero-Trust trong cụm Kubernetes, mặc định mọi Pod đều có thể giao tiếp với nhau. Để bảo vệ dữ liệu giỏ hàng trong `redis-cart`, hệ thống áp dụng luật `NetworkPolicy` chặn toàn bộ kết nối tới `app: redis-cart`, chỉ mở duy nhất cổng `6379/TCP` cho các Pod có nhãn `app: cartservice`:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: redis-cart-allow-only-cartservice
  namespace: online-boutique
spec:
  podSelector:
    matchLabels:
      app: redis-cart
  policyTypes:
    - Ingress
  ingress:
    - from:
        - podSelector:
            matchLabels:
              app: cartservice
      ports:
        - protocol: TCP
          port: 6379
```

2. **Tự động mở rộng tải với HPA (`platform/autoscaling/hpa.yaml`):**
   - Triển khai `HorizontalPodAutoscaler` (`autoscaling/v2`) kết hợp cùng `metrics-server` cho toàn bộ **10 stateless microservices phục vụ traffic** trong namespace `online-boutique` (ngưỡng kích hoạt khi CPU vượt `70%` hoặc Memory vượt `80%`):
     - **4 service trọng yếu (`frontend`, `checkoutservice`, `cartservice`, `productcatalogservice`):** Tự động scale từ `minReplicas: 2` lên `maxReplicas: 6`.
     - **6 service backend còn lại (`currencyservice`, `paymentservice`, `shippingservice`, `emailservice`, `recommendationservice`, `adservice`):** Tự động scale từ `minReplicas: 1` lên `maxReplicas: 4`.
   - *(Riêng `redis-cart` là thành phần lưu trạng thái bằng `emptyDir` và `loadgenerator` là công cụ giả lập tải kiểm thử nên giữ cố định `1` replica).*

---

### 5.3. Giám sát tập trung Metrics & Logs với Prometheus, Grafana và Loki

Hệ thống Observability được cài đặt tự động qua Helm trong script `scripts/bootstrap-cluster.sh` sử dụng 2 file cấu hình tối ưu tài nguyên:
- **`platform/monitoring/kube-prometheus-stack-values.yaml`:**
  - Triển khai Prometheus (lưu trữ 7 ngày, PVC `10Gi` qua `aws-ebs-csi-driver`), Alertmanager (gắn Secret `telegram-bot-secret`), Node Exporter, Kube-State-Metrics và Grafana (PVC `5Gi`, bật `sidecar.datasources.defaultDatasourceEnabled: true`).
  - Tắt các rule control-plane không khả dụng trên EKS Managed Control Plane (`kubeControllerManager`, `kubeEtcd`, `kubeScheduler` đặt `enabled: false`) để tránh cảnh báo giả.
- **`platform/monitoring/loki-stack-values.yaml`:**
  - Triển khai **Promtail** dưới dạng DaemonSet trên mọi Worker Node để thu thập log chuẩn của tất cả container và đẩy về **Loki** (lưu trữ 7 ngày / `168h`, PVC `10Gi`), cấu hình `loki.isDefault: false` để Grafana Sidecar tự động nạp Loki datasource mà không xung đột default datasource với Prometheus.

---

### 5.4. Bộ đôi AIOps Chẩn đoán & Điều tra Sự cố (K8sGPT Operator & HolmesGPT)

Để vừa phát hiện sớm lỗi cấu hình tĩnh vừa điều tra sâu nguyên nhân sự cố dựa trên dữ liệu quan sát thời gian thực (Logs + Metrics + Alerts), hệ thống triển khai song song bộ đôi **K8sGPT Operator + HolmesGPT** trong namespace `k8sgpt-operator-system` với mức tài nguyên tối ưu (`50m CPU / 128Mi RAM` cho K8sGPT Operator và `50m CPU / 256Mi–512Mi RAM` cho HolmesGPT):

*Bảng 5.1: Phân tách vai trò giữa K8sGPT Operator và HolmesGPT.*

| Tiêu chí so sánh | K8sGPT Operator | HolmesGPT (Robusta) |
| :--- | :--- | :--- |
| **Phương thức hoạt động** | **Proactive Static/Config Analysis** (quét cấu hình cụm định kỳ). | **Alert-driven Multi-source RCA** (điều tra theo cảnh báo & truy vấn). |
| **Nguồn dữ liệu đầu vào** | Trạng thái & cấu hình K8s (`Pod`, `Deployment`, `Service`, `Ingress`, `PVC`, `HPA`). | **Alertmanager Webhook**, **Prometheus Metrics**, **Loki Logs** và `kubernetes/core`. |
| **Bài toán giải quyết tốt nhất** | `ImagePullBackOff`, `Pending`, sai selector Service, PVC chưa bind. | Tăng độ trễ dịch vụ, `CrashLoopBackOff` kèm stack trace trong log, `HighCPU` / `TargetDown`. |
| **Đầu ra kết quả** | CRD `Result` (`kubectl get results`) + `ServiceMonitor` metrics. | Báo cáo phân tích nguyên nhân gốc rễ qua Webhook / API `/api/chat` / CLI. |

1. **K8sGPT Operator (`platform/aiops/k8sgpt-cr.yaml`, `k8sgpt-values.yaml` & `k8sgpt-telegram-notifier.yaml`):**
   - Quét định kỳ qua Deterministic Analyzers → ẩn danh hóa dữ liệu (`anonymized: true`) → ép đầu ra bằng tiếng Việt (`language: vietnamese`) qua Google Gemini (`gemini-3.5-flash-lite`, Secret `k8sgpt-secret`) → lưu kết quả vào CRD `Result` và đẩy metrics sang Prometheus qua `ServiceMonitor`.
   - Để gửi nguyên văn đoạn văn bản `spec.details` bằng tiếng Việt sang Telegram (thay vì chỉ nhận metric đếm số lỗi), **CronJob `k8sgpt-telegram-notifier`** (`python:3.11-alpine`, `20m CPU / 64Mi RAM`, chạy mỗi phút) đọc các `Result` mới, gửi HTML qua Telegram Bot API (`telegram-bot-secret`) và đánh dấu annotation `aiops.telegram/notified: "true"` để chống trùng lặp.

2. **HolmesGPT & Webhook Bridge (`platform/aiops/holmesgpt-values.yaml` & `holmesgpt-telegram-bridge.yaml`):**
   - Kết nối trực tiếp tới `prometheus-prometheus.monitoring.svc.cluster.local:9090`, `loki.monitoring.svc.cluster.local:3100` (qua toolset `grafana/loki` & `kubernetes/logs`), bật `apiAuth.enabled: false` cho Service nội bộ `ClusterIP` (tránh lệch secret ngẫu nhiên khi ArgoCD đồng bộ) và cấu hình **`customSkills` (`vietnamese-rca`)** yêu cầu HolmesGPT luôn phản hồi 100% bằng **tiếng Việt tự nhiên** theo cấu trúc *Nguyên nhân gốc rễ (RCA) → Bằng chứng → Lệnh `kubectl` khắc phục*.
   - Kèm theo dịch vụ trung gian nhẹ **`holmesgpt-telegram-bridge`** (`port 8080`, `20m CPU / 64Mi RAM`) tiếp nhận Alertmanager Webhook `/api/alertmanager`, gọi API `/api/chat` của `holmesgpt-holmes:80` (kèm `additional_system_prompt` tiếng Việt) rồi đẩy thẳng báo cáo RCA về Telegram Chat ID `5760119993` thông qua `telegram-bot-secret`:

```yaml
apiAuth:
  enabled: false

additionalEnvVars:
  - name: MODEL
    value: "gemini/gemini-3.5-flash-lite"
  - name: GEMINI_API_KEY
    valueFrom:
      secretKeyRef:
        name: holmesgpt-secret
        key: api-key

toolsets:
  kubernetes/core:
    enabled: true
  kubernetes/logs:
    enabled: true
  prometheus/metrics:
    enabled: true
    config:
      prometheus_url: "http://prometheus-prometheus.monitoring.svc.cluster.local:9090"
  grafana/loki:
    enabled: true
    config:
      api_url: "http://loki.monitoring.svc.cluster.local:3100"
  skills:
    enabled: true
```

---

### 5.5. Cơ chế Cảnh báo Tức thời & Phản hồi Sự cố qua Telegram (ChatOps Integration)

Để kỹ sư vận hành nhận được thông tin sự cố ngay trên thiết bị di động mà không cần mở Dashboard liên tục, hệ thống tích hợp **Telegram Bot** (`telegram-bot-secret` đồng bộ qua GitOps vào cả 2 namespace `monitoring` và `k8sgpt-operator-system`) với cơ chế **định tuyến song song (`continue: true`)**:

1. **Định tuyến song song tại Alertmanager (`platform/monitoring/kube-prometheus-stack-values.yaml`):**
   - Khi có cảnh báo mức `warning` hoặc `critical` (bao gồm cả cảnh báo `K8sGPTIssuesDetected` sinh ra từ metric `k8sgpt_results_by_type`), Alertmanager gửi sự kiện tới **2 đích cùng lúc**:
     - **Đích 1 (`holmesgpt-webhook`, `continue: true`):** Kích hoạt HolmesGPT tự động điều tra logs/metrics bằng Google Gemini và gửi báo cáo RCA + đề xuất lệnh sửa về Telegram.
     - **Đích 2 (`telegram-alerts`):** Gửi ngay tin nhắn định dạng HTML (`alertname`, `severity`, `namespace`, `pod`, `description`) tới Telegram Bot:

```yaml
    route:
      group_by: ["alertname", "namespace", "severity"]
      receiver: "telegram-alerts"
      routes:
        - match_re:
            severity: "warning|critical"
          receiver: "holmesgpt-webhook"
          continue: true
        - match_re:
            severity: "warning|critical"
          receiver: "telegram-alerts"
```

---

## CHƯƠNG 6: KIỂM THỬ, ĐÁNH GIÁ KẾT QUẢ & HƯỚNG PHÁT TRIỂN

### 6.1. Kịch bản kiểm thử luồng CI/CD End-to-End và kiểm thử chịu tải (`loadgenerator`)

1. **Kiểm thử luồng CI/CD & GitOps End-to-End:**
   - **Bước 1:** Thay đổi mã nguồn trong `src/frontend/` của repo `online-boutique-app` và push lên nhánh `main`.
   - **Bước 2:** Xác nhận GitHub Actions chỉ chạy job build cho duy nhất `frontend` (nhờ `dorny/paths-filter`), vượt qua Trivy scan, push image lên Docker Hub `ducthinhahihi/online-boutique-frontend:<sha>` và tự động commit tag mới vào `online-boutique-gitops`.
   - **Bước 3:** Xác nhận ArgoCD chuyển trạng thái sang `OutOfSync` → `Synced`, thực hiện Rolling Update Pod `frontend` mới trên EKS mà không gây gián đoạn (Zero-downtime).

2. **Kiểm thử chịu tải (`loadgenerator`):**
   - Service `loadgenerator` sử dụng Locust chạy tự động với `USERS=10`, `RATE=1`, liên tục giả lập hành vi người dùng (xem sản phẩm, đổi tiền tệ, thêm vào giỏ hàng, thanh toán).
   - Quan sát thông số CPU/RAM trên Grafana và kiểm tra `kubectl get hpa -n online-boutique` để xác nhận HPA phản hồi đúng ngưỡng `70%` CPU.

3. **Kiểm thử chẩn đoán sự cố tự động bằng AIOps & ChatOps Telegram (Fault Injection & Multi-source RCA):**
   - **K8sGPT Tiếng Việt & Notifier (Fault Injection Test):** Cấu hình `language: vietnamese` trong `k8sgpt-cr.yaml`, chạy Pod lỗi giả lập (`kubectl run aiops-vn-test --image=ducthinhahihi/sai-ten-image:v1 -n online-boutique`) và kiểm tra:
     - Kết quả phân tích `ImagePullBackOff` qua `kubectl get results -n k8sgpt-operator-system -o yaml` trả về `spec.details` bằng **tiếng Việt tự nhiên**.
     - CronJob `k8sgpt-telegram-notifier` tự động đẩy nguyên văn phần giải thích tiếng Việt của K8sGPT về Telegram Bot và gắn annotation `aiops.telegram/notified: "true"`.
   - **HolmesGPT Tiếng Việt & Webhook Bridge Test:** Khi Alertmanager gửi cảnh báo về `holmesgpt-telegram-bridge:8080/api/alertmanager` (hoặc truy vấn trực tiếp `/api/chat`), HolmesGPT áp dụng `customSkills.vietnamese-rca` kết hợp **Loki Logs**, **Prometheus Metrics** và **Kubernetes Events** để xuất báo cáo RCA + lệnh `kubectl` khắc phục hoàn toàn bằng **tiếng Việt** về Telegram Chat ID `5760119993`.

---

### 6.2. Các sự cố thực tế trong quá trình triển khai trên AWS EKS

Trong quá trình triển khai thực tế trên nền tảng **AWS EKS** tuân thủ chính sách bảo mật tập trung (SCP), nhóm thực hiện đã gặp và giải quyết triệt để các sự cố kỹ thuật quan trọng sau:

1. **Giới hạn quyền tạo mới IAM Role & S3 SCP trên tài khoản AWS:**
   - *Hiện tượng:* Terraform gặp lỗi `403 AccessDenied` với `s3:GetBucketObjectLockConfiguration` (do Service Control Policy của tài khoản quản trị tập trung) và không thể tự khởi tạo IAM Role/OIDC Provider mới.
   - *Khắc phục:* Tối ưu hóa phân quyền theo chính sách SCP và tái sử dụng IAM Role được cấp phát sẵn (`arn:aws:iam::302913438297:role/LabRole`) cho EKS Cluster & Node Group (loại bỏ module `iam`), đồng thời khởi tạo và cấu hình S3 State Bucket qua AWS CLI (`aws s3api`).

2. **Lỗi `ebs-csi-controller` bị `CrashLoopBackOff` trên EKS v1.31 (AL2023):**
   - *Hiện tượng:* EKS v1.31 sử dụng AMI `AL2023_x86_64_STANDARD` mặc định giới hạn **IMDSv2 `HttpPutResponseHopLimit = 1`**, khiến Pod `ebs-csi-controller` không đọc được credential từ `LabRole` của EC2 Node (`401 EC2 IMDS failed`).
   - *Khắc phục:* Cập nhật script `scripts/bootstrap-cluster.sh` chạy `aws ec2 modify-instance-metadata-options --http-put-response-hop-limit 2` cho toàn bộ Worker Nodes và khởi động lại `ebs-csi-controller`, giúp add-on chuyển sang `ACTIVE` ngay lập tức.

3. **Chuyển đổi Container Registry sang Docker Hub & Tương thích LoadBalancer:**
   - *Hiện tượng:* Quá trình quản lý 11 kho ECR riêng lẻ và cấu hình AWS Load Balancer Controller đòi hỏi cấp thêm IAM Policy tùy biến vượt giới hạn SCP hiện hành.
   - *Khắc phục:* Chuyển đổi toàn bộ 11 microservices sang **Docker Hub** (`ducthinhahihi/online-boutique-<service-name>`), đồng thời sử dụng Kustomize patch (`frontend-lb-patch.yaml`) đưa `frontend` Service sang `type: LoadBalancer` (AWS Classic ELB gốc) để truy cập web trực tiếp không cần cài đặt thêm IAM Policy ngoài.

4. **Quản lý tài nguyên RAM/CPU trên Node `t3.medium`:**
   - *Hiện tượng:* Khi triển khai đồng thời cả `online-boutique` (prod), `online-boutique-dev` (dev), `argocd`, `kube-prometheus-stack` và `loki-stack` trên 3 node `t3.medium` (tổng 6 vCPU, 12 GiB RAM), một số Pod (`prometheus-0`, `grafana`, `loki-0`) rơi vào trạng thái `Pending` do thiếu CPU/RAM.
   - *Khắc phục:* Đã tinh chỉnh `resources` requests/limits hợp lý cho từng service và nâng cấp Node Group trong `terraform/environments/prod/terraform.tfvars` lên `t3.large` (`desired_size = 4`, `min_size = 3`, `max_size = 6` — cung cấp 8 vCPU, 32 GiB RAM ở mức chuẩn) khi chạy full-stack cả Prod + Dev + Monitoring + AIOps.

5. **Các sự cố phát sinh khi vận hành thực tế trên cụm EKS:**
   - **Thiếu biến môi trường `SHOPPING_ASSISTANT_SERVICE_ADDR` ở `frontend`:** Mã nguồn Go của `frontend` (`mustMapEnv` trong `main.go`) bắt buộc đọc biến môi trường `SHOPPING_ASSISTANT_SERVICE_ADDR` ngay lúc khởi tạo; nếu thiếu, Pod sẽ bị `panic` và rơi vào `CrashLoopBackOff` dù hệ thống không triển khai dịch vụ AI Shopping Assistant tùy chọn. Đã bổ sung địa chỉ mặc định `SHOPPING_ASSISTANT_SERVICE_ADDR: "shoppingassistantservice:80"` vào `apps/online-boutique/base/frontend.yaml` để Pod khởi động ổn định.
   - **Xung đột 2 Default Datasource trong Grafana & StorageClass `gp3`:** `loki-stack` mặc định tạo ConfigMap datasource với `isDefault: true` trùng với `prometheus` datasource; đã tạo StorageClass `gp3` mặc định (`ebs.csi.aws.com`), đặt `loki.isDefault: false` trong `loki-stack-values.yaml` và giữ `grafana.sidecar.datasources.defaultDatasourceEnabled: true` trong `kube-prometheus-stack-values.yaml` giúp Grafana lên `3/3 Running`.
   - **Cập nhật Model Gemini, chống `OOMKilled` & khắc phục template Alertmanager:** Google Gemini API trả lỗi `404` với `gemini-2.5-flash` và HolmesGPT bị `OOMKilled` ở `256Mi`; đã cập nhật lên `gemini-3.5-flash-lite` (kèm trường `anonymized: true` và `language: vietnamese` trong `k8sgpt-cr.yaml`), nâng RAM limit của HolmesGPT lên `512Mi`, đồng thời thay thế bộ lọc `| default` (không hỗ trợ trong Go template Alertmanager) bằng `if/else` để gửi thông báo Telegram thành công.

---

### 6.3. Tổng hợp các cải tiến kỹ thuật & Hướng phát triển mở rộng

Bảng dưới đây tóm tắt lộ trình tiến hóa và các cải tiến kỹ thuật đã thực hiện xuyên suốt đồ án:

*Bảng 6.1: Tổng hợp lộ trình cải tiến kỹ thuật xuyên suốt đồ án.*

| Giai đoạn | Thách thức / Hạn chế ban đầu | Giải pháp cải tiến đã áp dụng | Giá trị mang lại |
| :--- | :--- | :--- | :--- |
| **1. Tổ chức mã nguồn** | Repo gốc gộp chung app, Helm, Terraform GCP, Istio gây nhiễu và dễ kích hoạt CI sai. | Tách biệt **2 Repository độc lập** (`online-boutique-app` và `online-boutique-gitops`). | Tránh vòng lặp CI vô tận, tách bạch quyền Developer và Platform Engineer. |
| **2. Tuân thủ SCP & Hạ tầng AWS** | Chính sách SCP chặn `iam:CreateRole`, `s3:GetBucketObjectLockConfiguration` và `AL2023` chặn IMDSv2 hop limit. | Tối ưu hóa phân quyền theo SCP: loại bỏ module `iam`, tái sử dụng `LabRole`, cấu hình S3 qua `aws s3api`, nâng `HttpPutResponseHopLimit = 2` trong `bootstrap-cluster.sh`. | Triển khai EKS v1.31 + `aws-ebs-csi-driver` thành công 100% và tuân thủ chặt chính sách bảo mật AWS. |
| **3. Container Registry & Node** | 11 kho ECR phụ thuộc credentials AWS tạm thời theo phiên; 3 node `t3.medium` thiếu tài nguyên khi chạy full-stack. | Chuyển sang **Docker Hub** (`ducthinhahihi/online-boutique-*`), dùng `frontend` `LoadBalancer`, nâng cấp Node Group lên `4x t3.large`. | CI độc lập với session token tạm thời; đủ 8 vCPU / 32 GiB RAM cho cả Dev, Prod, Monitoring & AIOps. |
| **4. Tái cấu trúc CI/CD & AIOps** | File `ci.yaml` đơn lẻ lặp logic, chưa lưu vết Trivy, thiếu cơ chế duyệt Prod; công cụ AIOps ban đầu phản hồi tiếng Anh và tách rời Telegram. | Xây dựng **Composite Action** (`build-and-scan`), tách 3 jobs (`ci-cd.yaml`), lưu **Trivy Artifacts** (14 ngày), thêm `promote-prod.yaml` với **GitHub Environments**; tích hợp **K8sGPT + HolmesGPT tiếng Việt** và cầu nối Telegram. | Code CI gọn, kiểm soát chặt Production, và tự động điều tra/cảnh báo sự cố tiếng Việt theo thời gian thực. |

Đồ án đã hoàn thành toàn bộ 6 mục tiêu đề ra: xây dựng thành công một quy trình DevOps & GitOps tự động hóa hoàn toàn từ hạ tầng (Terraform), ứng dụng (GitHub Actions + Trivy + Docker Hub + ArgoCD + Observability) đến hệ thống vận hành thông minh **AIOps (K8sGPT + HolmesGPT tiếng Việt) và ChatOps Telegram** cho 11 microservices trên Amazon EKS v1.31.

**Hướng phát triển mở rộng trong tương lai:**
- **Service Mesh (Istio / Linkerd):** Bổ sung mã hóa mTLS tự động giữa 11 microservices, quản lý traffic nâng cao và Distributed Tracing (Jaeger/Tempo).
- **Quản lý bí mật chuyên sâu (External Secrets Operator):** Tích hợp AWS Secrets Manager / HashiCorp Vault để đồng bộ biến môi trường nhạy cảm vào Kubernetes Secrets tự động.
- **Triển khai nâng cao (Canary / Blue-Green Deployment):** Kết hợp **Argo Rollouts** để kiểm soát tỷ lệ chuyển lưu lượng người dùng dần dần sang phiên bản mới và tự động rollback nếu tỷ lệ lỗi HTTP 5xx tăng cao.

---

## TÀI LIỆU THAM KHẢO

1. Google Cloud Platform, *Online Boutique — Cloud-First Microservices Demo Application*, GitHub Repository (`GoogleCloudPlatform/microservices-demo`).
2. Amazon Web Services, *Amazon EKS User Guide (Kubernetes v1.31 & Managed Node Groups)*, AWS Documentation.
3. HashiCorp, *Terraform AWS Provider & Remote State Management Documentation*.
4. Argo Project (CNCF), *Argo CD — Declarative GitOps CD for Kubernetes (App-of-Apps & ApplicationSet)*.
5. Aqua Security, *Trivy — Comprehensive Vulnerability Scanner for Containers*, GitHub Documentation.
6. Prometheus & Grafana Labs, *kube-prometheus-stack & Grafana Loki Documentation*.
7. CNCF Sandbox Projects, *K8sGPT Operator* (`docs.k8sgpt.ai`) & *HolmesGPT* (`github.com/robusta-dev/holmesgpt`).

---

## PHỤ LỤC: DANH MỤC MINH CHỨNG HỆ THỐNG

1. **Hình P.1:** Giao diện Web cửa hàng thương mại điện tử **Online Boutique** truy cập qua AWS Load Balancer DNS.

   ![Giao diện Web Online Boutique](images/P1-online-boutique-ui.png)

   ![Chi tiết sản phẩm và giỏ hàng Online Boutique](images/P1-online-boutique-ui-2.png)

2. **Hình P.2:** Giao diện **ArgoCD UI** hiển thị trạng thái `Synced` và `Healthy` cho toàn bộ ứng dụng và thành phần nền tảng (`root-app-prod`, `online-boutique-prod`, `online-boutique-dev`, `online-boutique-autoscaling`, `online-boutique-security`, `k8sgpt-operator`, `k8sgpt-analyzer-config`, `holmesgpt`).

   ![Giao diện ArgoCD UI](images/P2-argocd-ui.png)

3. **Hình P.3:** Sơ đồ luồng chạy **GitHub Actions CI/CD** (`ci-cd.yaml`) hiển thị 3 jobs phụ thuộc (`detect-changes` → `build-test-push` → `update-gitops-dev`) hoàn tất màu xanh.

   ![GitHub Actions CI/CD Pipeline](images/P3-github-actions-cicd.png)

4. **Hình P.4:** Tab **GitHub Actions Artifacts** hiển thị báo cáo quét lỗ hổng **Trivy** (`trivy-report-<service>`, lưu trữ 14 ngày) và kết quả đẩy image lên **Docker Hub** (`ducthinhahihi`).

   ![GitHub Actions Trivy Artifacts](images/P4-trivy-artifacts-dockerhub.png)

   ![Docker Hub Repositories](images/P4-trivy-artifacts-dockerhub-2.png)

5. **Hình P.5:** Cấu hình **GitHub Environments** (`development` và `production` có Required Reviewers) cùng cơ chế kiểm duyệt `promote-prod.yaml`.

   ![GitHub Environments](images/P5-github-environments.png)

6. **Hình P.6:** Giao diện **Grafana Dashboard** hiển thị trực quan Metrics (CPU/RAM) từ Prometheus và Logs tập trung từ Loki.

   ![Grafana Dashboard Metrics](images/P6-grafana-dashboard.png)

   ![Grafana Explore Loki Logs](images/P6-grafana-loki-logs.png)

7. **Hình P.7:** Giao diện **AWS EKS Console** (`us-east-1`) hiển thị cụm `online-boutique-prod` v1.31 cùng Managed Node Group ở trạng thái `Active`.

   ![AWS EKS Console](images/P7-aws-eks-console.png)

8. **Hình P.8:** Kết quả chẩn đoán sự cố tự động của **K8sGPT Operator + Google Gemini** qua lệnh `kubectl get results -n k8sgpt-operator-system -o yaml`.

   ![Kết quả phân tích K8sGPT Operator](images/P8-k8sgpt-results.png)

9. **Hình P.9:** Kết quả điều tra đa nguồn (Kubernetes + Prometheus + Loki) bằng tiếng Việt của **HolmesGPT** thông qua `/api/chat`.

   ![Kết quả điều tra đa nguồn HolmesGPT (Phần 1)](images/P9-holmesgpt-rca.png)

   ![Kết quả điều tra đa nguồn HolmesGPT (Phần 2)](images/P9-holmesgpt-rca-2.png)

10. **Hình P.10:** Ảnh chụp màn hình cảnh báo và báo cáo phân tích tiếng Việt từ **HolmesGPT AI** và **K8sGPT AI** gửi về ứng dụng **Telegram Bot** (`telegram-bot-secret`).

    ![Telegram Bot báo cáo HolmesGPT RCA](images/P10-telegram-holmesgpt.png)

    ![Telegram Bot cảnh báo K8sGPT tiếng Việt](images/P10-telegram-k8sgpt.png)
