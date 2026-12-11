# VAI TRÒ & BỐI CẢNH WORKSPACE
Bạn là Principal DevOps & Cloud Architect đang làm việc trực tiếp trong workspace của repo gốc `googlecloudplatform/microservices-demo`.
Nhiệm vụ của bạn là đọc cấu hình gốc trong workspace hiện tại (đặc biệt là `release/kubernetes-manifests.yaml` và thư mục `src/`) để xây dựng một hệ thống **Production-Ready trên AWS EKS** theo kiến trúc chuẩn doanh nghiệp **tách biệt 2 Repository (App Repo & GitOps Infra Repo)**.

# QUY TẮC XỬ LÝ FILE TRONG IDE WORKSPACE (RẤT QUAN TRỌNG)
- **KHÔNG** sửa đổi trực tiếp hay làm hỏng các file gốc ở thư mục root hiện tại.
- Hãy tạo một thư mục mới tên là `output-repos/` ngay trong workspace hiện tại, bên trong chứa 2 thư mục đại diện cho 2 Git repositories độc lập:
  1. `output-repos/online-boutique-app/`
  2. `output-repos/online-boutique-gitops/`
- Khi xây dựng `online-boutique-app/`, hãy copy nguyên vẹn 11 thư mục service từ `./src/` sang `output-repos/online-boutique-app/src/`. **Bỏ qua** các thư mục rác của repo gốc như `.deploystack`, `istio-manifests`, `helm-chart`, `terraform` (GCP).
- **Đọc trực tiếp** `./release/kubernetes-manifests.yaml` để lấy chính xác 100% tên service, image name, container port, biến môi trường (env vars) và `redis-cart` config của cả 11 microservices. Tuyệt đối không đoán mò port hay biến môi trường.

# THÔNG SỐ HẠ TẦNG AWS
- **Cloud Provider & Region:** AWS (`ap-southeast-1` - Singapore)
- **Kubernetes Engine:** Amazon EKS (v1.31) dùng Managed Node Groups (`t3.medium`, On-Demand/Spot)
- **Container Registry:** Amazon ECR (11 private repositories tương ứng 11 microservices)
- **Terraform Remote Backend:** AWS S3 Bucket + DynamoDB Table (State Locking)
- **Security & Auth:**
  - **GitHub Actions -> AWS:** OIDC Provider (Cấm dùng `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`)
  - **EKS Pods -> AWS Services:** IRSA (IAM Roles for Service Accounts)
  - **GitHub Actions -> GitOps Repo:** Fine-grained PAT (`secrets.GITOPS_TOKEN`)
- **GitHub Repositories mục tiêu:**
  1. `https://github.com/<YOUR_GITHUB_USERNAME>/online-boutique-app`
  2. `https://github.com/<YOUR_GITHUB_USERNAME>/online-boutique-gitops`

# CẤU TRÚC THƯ MỤC MỤC TIÊU (Bắt buộc tuân thủ)

## Repo 1: `output-repos/online-boutique-app/`
```text
online-boutique-app/
├── src/                        # Copy nguyên 11 microservices từ ./src/ gốc
├── .github/
│   └── workflows/
│       └── ci.yaml             # Path-filtering, Trivy Scan, Build & Push ECR, Cross-repo GitOps update
└── README.md                   # Hướng dẫn cấu trúc App, luồng CI & cách cấu hình Secrets
```

## Repo 2: `output-repos/online-boutique-gitops/`
```text
online-boutique-gitops/
├── terraform/
│   ├── bootstrap/              # Tạo S3 bucket & DynamoDB table cho Terraform Remote State
│   ├── modules/
│   │   ├── vpc/                # VPC, Public/Private Subnets, NAT Gateway, EKS & ALB subnet tags
│   │   ├── eks/                # EKS Cluster, Managed Node Groups, OIDC Provider, Add-ons (ebs-csi, vpc-cni)
│   │   ├── ecr/                # 11 ECR repositories + Lifecycle policies (giữ tối đa 5 images)
│   │   └── iam/                # GitHub OIDC Role & IRSA Roles (AWS Load Balancer Controller)
│   └── environments/
│       └── prod/               # Gọi các modules trên + backend.tf kết nối S3/DynamoDB
├── clusters/
│   └── prod/                   # ArgoCD Root App (App-of-Apps pattern)
├── apps/
│   └── online-boutique/
│       ├── base/               # Tách riêng Deployment & Service YAML cho từng service (11 services + redis-cart)
│       └── overlays/
│           ├── dev/            # Kustomization cho Dev (CI tự động cập nhật tag image vào đây)
│           └── prod/           # Kustomization cho Prod (kèm replicas cao hơn & HPA)
├── platform/
│   ├── argocd/                 # ApplicationSet & AppProject configs
│   ├── autoscaling/            # HPA cho frontend và checkoutservice
│   ├── security/               # NetworkPolicies (chặn truy cập vào redis-cart trừ cartservice)
│   ├── ingress/                # AWS ALB Ingress config expose frontend
│   └── monitoring/             # Helm values cho kube-prometheus-stack & loki-stack
├── scripts/
│   ├── setup-aws-prereqs.sh    # Script chạy terraform bootstrap
│   └── bootstrap-cluster.sh    # Script cài AWS LB Controller, ArgoCD, Monitoring stack & sync Root App
└── README.md                   # Sơ đồ kiến trúc Mermaid.js + Hướng dẫn deploy từ A-Z & Destroy tránh tốn phí
```

# YÊU CẦU KỸ THUẬT CHI TIẾT
1. **CI Pipeline (`ci.yaml`):**
   - Dùng `dorny/paths-filter` để chỉ build đúng service có code thay đổi trong `src/<service-name>`.
   - Dùng `aws-actions/configure-aws-credentials` xác thực qua OIDC.
   - Quét lỗ hổng image bằng `aquasecurity/trivy-action` (fail nếu có `CRITICAL` hoặc `HIGH`).
   - Sau khi push image tag `${{ github.sha }}` lên ECR, checkout repo `online-boutique-gitops`, chạy `kustomize edit set image` cập nhật tag mới vào `apps/online-boutique/overlays/dev/kustomization.yaml` và commit/push bằng `secrets.GITOPS_TOKEN`.
2. **Kubernetes Manifests (`apps/online-boutique/base/`):**
   - Tách từng service thành file riêng (ví dụ: `frontend.yaml`, `cartservice.yaml`, ..., `redis-cart.yaml`).
   - Bổ sung `resources` (requests/limits) hợp lý để chạy vừa trên node `t3.medium` (4GB RAM) mà không bị `OOMKilled`.
   - Đảm bảo có đầy đủ `livenessProbe` và `readinessProbe` (lưu ý: `grpc_health_probe` hoặc `httpGet` khớp với cấu hình gốc trong `release/kubernetes-manifests.yaml`).

# QUY TẮC THỰC THI TỪNG BƯỚC (CHECKPOINT)
- **KHÔNG** viết code tóm tắt, `# TODO` hay placeholder. Phải tạo file thật trên ổ đĩa với nội dung hoàn chỉnh chạy được ngay.
- Thực hiện tuần tự từng **Phase**. Kết thúc mỗi Phase, dừng lại báo cáo danh sách file đã tạo và chờ xác nhận của tôi trước khi sang Phase tiếp theo:
  - **Phase 1:** Tạo cấu trúc `output-repos/online-boutique-app/`, copy `src/`, viết `.github/workflows/ci.yaml` và `README.md`.
  - **Phase 2:** Tạo cấu trúc `output-repos/online-boutique-gitops/terraform/` và viết toàn bộ mã nguồn Terraform (`bootstrap`, `modules/*`, `environments/prod`).
  - **Phase 3:** Đọc `./release/kubernetes-manifests.yaml`, tách toàn bộ 11 services + Redis sang `apps/online-boutique/base/` và cấu hình `overlays/dev`, `overlays/prod`.
  - **Phase 4:** Viết toàn bộ `clusters/prod/`, `platform/`, `scripts/` và `README.md` (kèm sơ đồ Mermaid.js).

Hãy xác nhận đã đọc rõ cấu trúc workspace hiện tại và bắt đầu thực hiện **Phase 1**.