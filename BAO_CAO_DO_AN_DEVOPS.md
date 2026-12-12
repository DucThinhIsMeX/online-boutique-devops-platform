<div align="center">

# BÁO CÁO ĐỒ ÁN CHUYÊN NGÀNH
### NGÀNH MẠNG MÁY TÍNH & TRUYỀN THÔNG DỮ LIỆU

---

## ĐỀ TÀI:
# XÂY DỰNG VÀ TỰ ĐỘNG HÓA TRIỂN KHAI HỆ THỐNG MICROSERVICES (ONLINE BOUTIQUE) TRÊN AWS EKS THEO KIẾN TRÚC DEVOPS & GITOPS

---

| Thông tin đồ án | Chi tiết |
| :--- | :--- |
| **Môn học / Chuyên ngành** | Công nghệ DevOps — Mạng máy tính & Truyền thông dữ liệu |
| **Nền tảng Cloud** | Amazon Web Services (`us-east-1` — N. Virginia) |
| **Hệ thống điều phối** | Amazon EKS v1.31 + ArgoCD (GitOps App-of-Apps) |
| **Container Registry** | Docker Hub (`ducthinhahihi/online-boutique-<service-name>`) |
| **Repository Ứng dụng** | `online-boutique-app` |
| **Repository Hạ tầng & GitOps** | `online-boutique-gitops` |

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
  - [3.3. Cấu trúc Module Terraform (`vpc`, `eks`) & Tối ưu phân quyền AWS Academy (`LabRole`)](#33-cấu-trúc-module-terraform-vpc-eks--tối-ưu-phân-quyền-aws-academy-labrole)
- [CHƯƠNG 4: XÂY DỰNG PIPELINE CI/CD & TỰ ĐỘNG HÓA TRIỂN KHAI GITOPS](#chương-4-xây-dựng-pipeline-cicd--tự-động-hóa-triển-khai-gitops)
  - [4.1. Luồng hoạt động CI/CD Cross-Repo](#41-luồng-hoạt-động-cicd-cross-repo)
  - [4.2. Tối ưu hóa GitHub Actions với Path Filtering & Quét lỗ hổng bảo mật bằng Trivy](#42-tối-ưu-hóa-github-actions-với-path-filtering--quét-lỗ-hổng-bảo-mật-bằng-trivy)
  - [4.3. Quản lý cấu hình đa môi trường (`dev`, `prod`) với Kustomize & Triển khai tự động qua ArgoCD](#43-quản-lý-cấu-hình-đa-môi-trường-dev-prod-với-kustomize--triển-khai-tự-động-qua-argocd)
- [CHƯƠNG 5: VẬN HÀNH, BẢO MẬT & GIÁM SÁT HỆ THỐNG (DEVSECOPS & OBSERVABILITY)](#chương-5-vận-hành-bảo-mật--giám-sát-hệ-thống-devsecops--observability)
  - [5.1. Kiến trúc Giám sát & Cô lập mạng](#51-kiến-trúc-giám-sát--cô-lập-mạng)
  - [5.2. Bảo mật với Kubernetes NetworkPolicies & Tự động mở rộng tải với HPA](#52-bảo-mật-với-kubernetes-networkpolicies--tự-động-mở-rộng-tải-với-hpa)
  - [5.3. Giám sát tập trung Metrics & Logs với Prometheus, Grafana và Loki](#53-giám-sát-tập-trung-metrics--logs-với-prometheus-grafana-và-loki)
- [CHƯƠNG 6: KIỂM THỬ, ĐÁNH GIÁ KẾT QUẢ & HƯỚNG PHÁT TRIỂN](#chương-6-kiểm-thử-đánh-giá-kết-quả--hướng-phát-triển)
  - [6.1. Kịch bản kiểm thử luồng CI/CD End-to-End và kiểm thử chịu tải (`loadgenerator`)](#61-kịch-bản-kiểm-thử-luồng-cicd-end-to-end-và-kiểm-thử-chịu-tải-loadgenerator)
  - [6.2. Các sự cố thực tế gặp phải & Cách khắc phục](#62-các-sự-cố-thực-tế-gặp-phải--cách-khắc-phục)
  - [6.3. Kết luận & Hướng phát triển mở rộng](#63-kết-luận--hướng-phát-triển-mở-rộng)
- [PHỤ LỤC: DANH MỤC MINH CHỨNG HỆ THỐNG](#phụ-lục-danh-mục-minh-chứng-hệ-thống)

---

## CHƯƠNG 1: TỔNG QUAN ĐỀ TÀI & CƠ SỞ LÝ THUYẾT

### 1.1. Đặt vấn đề & Mục tiêu đồ án

Trong kỷ nguyên điện toán đám mây, các hệ thống thương mại điện tử hiện đại đòi hỏi khả năng phát hành tính năng liên tục (Continuous Delivery), khả năng chịu lỗi cao (High Availability) và mở rộng linh hoạt theo lưu lượng người dùng. Việc triển khai thủ công từng máy chủ, cấu hình mạng bằng giao diện Web Console hoặc đóng gói toàn bộ ứng dụng vào một khối duy nhất không còn đáp ứng được yêu cầu tốc độ và độ tin cậy ở quy mô sản xuất (Production).

**Mục tiêu của đồ án** là xây dựng một nền tảng DevOps & GitOps hoàn chỉnh để tự động hóa từ khâu khởi tạo hạ tầng trên AWS cho đến khi đưa 11 microservices của ứng dụng **Online Boutique** (một hệ thống thương mại điện tử mẫu đa ngôn ngữ do Google Cloud thiết kế) lên vận hành trên **Amazon EKS v1.31**:
1. **Hạ tầng dưới dạng mã (IaC):** Tự động hóa 100% việc tạo VPC, Subnets, NAT Gateway, EKS Cluster và Managed Node Groups bằng **Terraform**, lưu trữ trạng thái tập trung trên **Amazon S3** kết hợp **DynamoDB State Locking**.
2. **Tách biệt 2 Repository (2-Repo GitOps):** Tách bạch mã nguồn ứng dụng (`online-boutique-app`) khỏi mã nguồn hạ tầng & cấu hình triển khai (`online-boutique-gitops`).
3. **CI/CD an toàn (DevSecOps):** Xây dựng pipeline GitHub Actions thông minh chỉ build những microservice thay đổi (`dorny/paths-filter`), quét lỗ hổng container bằng **Trivy** (chặn image có lỗ hổng `CRITICAL`/`HIGH`), đẩy image lên **Docker Hub** (`ducthinhahihi/online-boutique-<service-name>`), và tự động cập nhật tag sang GitOps Repo.
4. **Triển khai liên tục theo mô hình Pull-based (GitOps):** Sử dụng **ArgoCD** với mô hình `App-of-Apps` và `ApplicationSet` kết hợp **Kustomize** để đồng bộ tự động cả môi trường `dev` và `prod`, kèm khả năng tự phục hồi (`selfHeal`) và tự dọn tài nguyên thừa (`prune`).
5. **Bảo mật & Giám sát toàn diện:** Cô lập tầng dữ liệu (`redis-cart`) bằng `NetworkPolicy`, tự động co giãn tải với `HPA`, và giám sát tập trung Metrics + Logs qua **Prometheus, Grafana, Loki**.

---

### 1.2. So sánh kiến trúc Monolithic và Microservices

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
- **DevSecOps với Trivy:** Tích hợp kiểm tra bảo mật ngay trong giai đoạn CI (`aquasecurity/trivy-action`), quét các thư viện hệ điều hành và dependencies bên trong Docker image để phát hiện CVE mức `HIGH` / `CRITICAL` trước khi cho phép đẩy lên Registry.
- **Observability (Prometheus, Grafana, Loki):** Kết hợp bộ ba trụ cột giám sát: **Prometheus** thu thập chỉ số (Metrics) theo mô hình pull, **Loki + Promtail** thu thập nhật ký (Logs) từ các Pod, và **Grafana** trực quan hóa hợp nhất trên một giao diện Dashboard.

---

## CHƯƠNG 2: PHÂN TÍCH & THIẾT KẾ KIẾN TRÚC HỆ THỐNG

### 2.1. Kiến trúc tổng quan toàn hệ thống (End-to-End)

Hệ thống được thiết kế theo luồng khép kín từ lúc lập trình viên đẩy mã nguồn lên GitHub cho đến khi người dùng cuối truy cập ứng dụng qua AWS Load Balancer.

```mermaid
flowchart LR
    DEV["Developer"] -->|"git push (src/)"| APP_REPO["GitHub: online-boutique-app"]
    APP_REPO -->|"Trigger"| CI["GitHub Actions CI\n(Path Filter + Build + Trivy)"]
    CI -->|"Push Image\n(SHA & latest)"| DH["Docker Hub\n(ducthinhahihi/online-boutique-*)"]
    CI -->|"kustomize edit set image\n(GITOPS_TOKEN)"| GITOPS_REPO["GitHub: online-boutique-gitops"]

    subgraph AWS["AWS Cloud (us-east-1)"]
        subgraph EKS["Amazon EKS v1.31 (VPC Public/Private Subnets)"]
            ARGO["ArgoCD\n(App-of-Apps)"]
            NODES["Worker Nodes (t3.medium / t3.large)\n11 Microservices + Redis"]
            OBS["Observability Stack\n(Prometheus + Grafana + Loki)"]
        end
        ELB["AWS Load Balancer\n(Public Subnets)"]
    end

    GITOPS_REPO -->|"Pull & Sync"| ARGO
    ARGO -->|"Deploy & Self-Heal"| NODES
    DH -->|"Pull Images"| NODES
    NODES -->|"Metrics & Logs"| OBS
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
   - Chỉ chứa mã nguồn 11 microservices trong `src/` và pipeline CI (`.github/workflows/ci.yaml`).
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
            NG["EKS Managed Node Group\n(t3.medium / t3.large)"]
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

### 3.3. Cấu trúc Module Terraform (`vpc`, `eks`) & Tối ưu phân quyền AWS Academy (`LabRole`)

Mã nguồn Terraform được module hóa sạch sẽ trong `terraform/modules/`:

1. **Module `vpc` (`terraform/modules/vpc/main.tf`):**
   - Tự động chia dải IP `10.0.0.0/16` bằng hàm `cidrsubnet()` thành 2 Public Subnets và 2 Private Subnets.
   - Gắn đầy đủ các tag khám phá mạng của Kubernetes và AWS Load Balancer:
     - Public Subnets: `"kubernetes.io/role/elb" = "1"` và `"kubernetes.io/cluster/${var.cluster_name}" = "shared"`.
     - Private Subnets: `"kubernetes.io/role/internal-elb" = "1"` và `"kubernetes.io/cluster/${var.cluster_name}" = "shared"`.

2. **Module `eks` (`terraform/modules/eks/main.tf`) & Giải pháp `LabRole`:**
   - Trong môi trường **AWS Academy Learner Lab**, chính sách SCP (Service Control Policy) nghiêm cấm tạo mới IAM Role, IAM Policy hay OIDC Provider (`iam:CreateRole`, `iam:CreateOpenIDConnectProvider`).
   - Do đó, module `iam` đã được loại bỏ hoàn toàn; toàn bộ quyền của EKS Cluster và Managed Node Group đều sử dụng role dựng sẵn `arn:aws:iam::302913438297:role/LabRole`, kết hợp dùng **AL2023 AMI (`AL2023_x86_64_STANDARD`)** bắt buộc cho EKS v1.31:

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
    participant AppRepo as GitHub: online-boutique-app
    participant GHA as GitHub Actions CI
    participant Trivy as Trivy Scanner
    participant DH as Docker Hub
    participant GitOpsRepo as GitHub: online-boutique-gitops
    participant Argo as ArgoCD (EKS)
    participant EKS as EKS Pods

    Dev->>AppRepo: git push (src/frontend/...)
    AppRepo->>GHA: Kích hoạt workflow ci.yaml
    GHA->>GHA: dorny/paths-filter phát hiện chỉ frontend thay đổi
    GHA->>GHA: Build Docker image (load: true)
    GHA->>Trivy: Quét lỗ hổng CRITICAL/HIGH
    alt Phát hiện CVE nghiêm trọng
        Trivy-->>GHA: Exit code 1 (Pipeline Fail)
    else An toàn
        Trivy-->>GHA: Pass
        GHA->>DH: Push tag SHA & latest
        GHA->>GitOpsRepo: Checkout bằng GITOPS_TOKEN
        GHA->>GitOpsRepo: kustomize edit set image & git push
        Argo->>GitOpsRepo: Phát hiện commit mới (OutOfSync)
        Argo->>EKS: Pull image mới từ Docker Hub & Rolling Update
    end
```

*Hình 4.1: Sequence Diagram mô tả chi tiết luồng CI/CD Cross-Repo và GitOps.*

---

### 4.2. Tối ưu hóa GitHub Actions với Path Filtering & Quét lỗ hổng bảo mật bằng Trivy

File `.github/workflows/ci.yaml` trong `online-boutique-app` được tối ưu hóa theo 3 giai đoạn:

1. **Path Filtering (`dorny/paths-filter@v3`):**
   - Trong kiến trúc 11 microservices, việc build lại toàn bộ 11 image mỗi khi chỉ sửa 1 dòng code của `frontend` là cực kỳ lãng phí. Job `changes` kiểm tra thay đổi theo từng thư mục `src/<service-name>/**` và xuất ra JSON `matrix` để job `build-and-push` chỉ chạy song song đúng các service bị thay đổi (tối đa `max-parallel: 4`).
   - Hỗ trợ `workflow_dispatch` cho phép chọn build thủ công 1 service bất kỳ hoặc `all` (cả 11 services).
   - Tự động xử lý build context đặc thù cho `cartservice` (`src/cartservice/src` thay vì `src/cartservice`).

2. **Quét bảo mật DevSecOps với Trivy (`aquasecurity/trivy-action@0.28.0`):**
   - Image sau khi build được nạp cục bộ (`load: true, push: false`) để Trivy quét trước khi cho phép đẩy lên Docker Hub:

```yaml
      - name: Run Trivy Vulnerability Scanner
        uses: aquasecurity/trivy-action@0.28.0
        with:
          image-ref: ${{ steps.image.outputs.sha_tag }}
          format: 'table'
          exit-code: '1'
          ignore-unfixed: true
          vuln-type: 'os,library'
          severity: 'CRITICAL,HIGH'
```

3. **Cập nhật GitOps tự động (`update-gitops`):**
   - Sử dụng `kustomize edit set image` cập nhật chính xác tag `${{ github.sha }}` vào `apps/online-boutique/overlays/dev/kustomization.yaml` và commit bằng `secrets.GITOPS_TOKEN` (Fine-grained PAT).

---

### 4.3. Quản lý cấu hình đa môi trường (`dev`, `prod`) với Kustomize & Triển khai tự động qua ArgoCD

1. **Cấu trúc Kustomize (`apps/online-boutique/`):**
   - `base/`: Chứa 12 file manifest tách rời cho từng service (`frontend.yaml`, `cartservice.yaml`, ..., `redis-cart.yaml`) với `imagePullPolicy: Always`.
   - `overlays/dev/kustomization.yaml`: Triển khai vào namespace `online-boutique-dev`, là nơi CI tự động ghi đè tag SHA mới nhất.
   - `overlays/prod/kustomization.yaml`: Triển khai vào namespace `online-boutique`, tăng `replicas: 2` cho 4 service trọng yếu (`frontend`, `checkoutservice`, `cartservice`, `productcatalogservice`) và áp dụng patch `frontend-lb-patch.yaml` chuyển `frontend` Service thành `type: LoadBalancer`.

2. **ArgoCD App-of-Apps & ApplicationSet (`clusters/prod/` & `platform/argocd/`):**
   - `clusters/prod/root-app.yaml` đóng vai trò Root Application theo dõi thư mục `platform/argocd`.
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
        PROMTAIL["Promtail\n(DaemonSet)"]
        LOKI["Loki\n(Log Storage)"]
        GRAF["Grafana\n(Unified Dashboards)"]
    end

    CART -->|"Allow TCP :6379"| REDIS
    OTHER -.->|"BLOCKED by NetworkPolicy"| REDIS
    FE -.->|"BLOCKED by NetworkPolicy"| REDIS
    NP --- REDIS

    NS_APP -->|"Scrape /metrics"| PROM
    NS_APP -->|"Container Logs"| PROMTAIL --> LOKI
    PROM --> GRAF
    LOKI --> GRAF
```

*Hình 5.1: Sơ đồ cô lập mạng cho `redis-cart` và luồng thu thập Metrics & Logs tập trung.*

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
   - Triển khai `HorizontalPodAutoscaler` (`autoscaling/v2`) kết hợp cùng `metrics-server` cho 2 service chịu tải cao nhất là `frontend` và `checkoutservice`, tự động scale từ `minReplicas: 2` lên `maxReplicas: 6` khi CPU vượt `70%` hoặc Memory vượt `80%`.

---

### 5.3. Giám sát tập trung Metrics & Logs với Prometheus, Grafana và Loki

Hệ thống Observability được cài đặt tự động qua Helm trong script `scripts/bootstrap-cluster.sh` sử dụng 2 file cấu hình tối ưu tài nguyên:
- **`platform/monitoring/kube-prometheus-stack-values.yaml`:**
  - Triển khai Prometheus (lưu trữ 7 ngày, PVC `10Gi` qua `aws-ebs-csi-driver`), Alertmanager, Node Exporter, Kube-State-Metrics và Grafana (PVC `5Gi`).
  - Tích hợp sẵn nguồn dữ liệu `Loki` (`http://loki:3100`) ngay trong `additionalDataSources` của Grafana.
- **`platform/monitoring/loki-stack-values.yaml`:**
  - Triển khai **Promtail** dưới dạng DaemonSet trên mọi Worker Node để thu thập log chuẩn của tất cả container và đẩy về **Loki** (lưu trữ 7 ngày / `168h`, PVC `10Gi`).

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

---

### 6.2. Các sự cố thực tế gặp phải & Cách khắc phục

Trong quá trình triển khai thực tế trên môi trường **AWS Academy Learner Lab**, nhóm thực hiện đã gặp và giải quyết triệt để 4 sự cố kỹ thuật quan trọng:

1. **Giới hạn quyền IAM & S3 SCP trên AWS Academy Learner Lab:**
   - *Hiện tượng:* Terraform gặp lỗi `403 AccessDenied` với `s3:GetBucketObjectLockConfiguration` (do Service Control Policy của Learner Lab) và không thể tạo mới IAM Role/OIDC Provider.
   - *Khắc phục:* Xóa bỏ module `iam`, gắn trực tiếp role dựng sẵn `arn:aws:iam::302913438297:role/LabRole` cho EKS Cluster & Node Group; cấu hình S3 bucket qua AWS CLI (`aws s3api`).

2. **Lỗi `ebs-csi-controller` bị `CrashLoopBackOff` trên EKS v1.31 (AL2023):**
   - *Hiện tượng:* EKS v1.31 sử dụng AMI `AL2023_x86_64_STANDARD` mặc định giới hạn **IMDSv2 `HttpPutResponseHopLimit = 1`**, khiến Pod `ebs-csi-controller` không đọc được credential từ `LabRole` của EC2 Node (`401 EC2 IMDS failed`).
   - *Khắc phục:* Cập nhật script `scripts/bootstrap-cluster.sh` chạy `aws ec2 modify-instance-metadata-options --http-put-response-hop-limit 2` cho toàn bộ Worker Nodes và khởi động lại `ebs-csi-controller`, giúp add-on chuyển sang `ACTIVE` ngay lập tức.

3. **Chuyển đổi Container Registry sang Docker Hub & Tương thích LoadBalancer:**
   - *Hiện tượng:* Quá trình quản lý 11 kho ECR riêng lẻ và cấu hình AWS Load Balancer Controller gặp giới hạn quyền IAM của `LabRole`.
   - *Khắc phục:* Chuyển đổi toàn bộ 11 microservices sang **Docker Hub** (`ducthinhahihi/online-boutique-<service-name>`), đồng thời sử dụng Kustomize patch (`frontend-lb-patch.yaml`) đưa `frontend` Service sang `type: LoadBalancer` (AWS Classic ELB gốc) để truy cập web trực tiếp không cần cài đặt thêm IAM Policy ngoài.

4. **Quản lý tài nguyên RAM/CPU trên Node `t3.medium`:**
   - *Hiện tượng:* Khi triển khai đồng thời cả `online-boutique` (prod), `online-boutique-dev` (dev), `argocd`, `kube-prometheus-stack` và `loki-stack` trên 3 node `t3.medium` (tổng 6 vCPU, 12 GiB RAM), một số Pod (`prometheus-0`, `grafana`, `loki-0`) rơi vào trạng thái `Pending` do thiếu CPU/RAM.
   - *Khắc phục:* Đã tinh chỉnh `resources` requests/limits hợp lý cho từng service và thiết kế phương án nâng cấp Node Group trong `terraform.tfvars` lên `t3.large` (4 nodes — 8 vCPU, 32 GiB RAM) khi chạy full-stack cả Prod + Dev + Monitoring.

---

### 6.3. Kết luận & Hướng phát triển mở rộng

Đồ án đã hoàn thành toàn bộ mục tiêu đề ra: xây dựng thành công một quy trình DevOps & GitOps tự động hóa hoàn toàn từ hạ tầng (Terraform) đến ứng dụng (GitHub Actions + Trivy + Docker Hub + ArgoCD + Observability) cho 11 microservices trên Amazon EKS v1.31.

**Hướng phát triển mở rộng trong tương lai:**
- **Service Mesh (Istio / Linkerd):** Bổ sung mã hóa mTLS tự động giữa 11 microservices, quản lý traffic nâng cao và Distributed Tracing (Jaeger/Tempo).
- **Quản lý bí mật chuyên sâu (External Secrets Operator):** Tích hợp AWS Secrets Manager / HashiCorp Vault để đồng bộ biến môi trường nhạy cảm vào Kubernetes Secrets tự động.
- **Triển khai nâng cao (Canary / Blue-Green Deployment):** Kết hợp **Argo Rollouts** để kiểm soát tỷ lệ chuyển lưu lượng người dùng dần dần sang phiên bản mới và tự động rollback nếu tỷ lệ lỗi HTTP 5xx tăng cao.

---

## PHỤ LỤC: DANH MỤC MINH CHỨNG HỆ THỐNG

*(Chèn ảnh chụp màn hình thực tế tương ứng vào các vị trí dưới đây khi hoàn thiện bản in/nộp)*

1. **Hình P.1:** Giao diện Web cửa hàng thương mại điện tử **Online Boutique** truy cập qua AWS Load Balancer DNS.
2. **Hình P.2:** Giao diện **ArgoCD UI** hiển thị trạng thái `Synced` và `Healthy` cho `root-app-prod`, `online-boutique-prod`, `online-boutique-dev`, `online-boutique-autoscaling`, `online-boutique-security`.
3. **Hình P.3:** Kết quả chạy thành công (màu xanh) của workflow **GitHub Actions CI** kèm báo cáo quét bảo mật **Trivy** và đẩy image lên **Docker Hub**.
4. **Hình P.4:** Giao diện **Grafana Dashboard** hiển thị trực quan Metrics (CPU/RAM/Network) từ Prometheus và Logs từ Loki.
5. **Hình P.5:** Giao diện **AWS EKS Console** (`us-east-1`) hiển thị cụm `online-boutique-prod` v1.31 cùng các Managed Node Groups ở trạng thái `Active`.
