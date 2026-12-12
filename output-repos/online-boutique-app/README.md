# Online Boutique — Application Repository (`online-boutique-app`)

Repository chứa mã nguồn **11 microservices** của ứng dụng **Online Boutique** và pipeline **GitHub Actions CI** tự động build, quét bảo mật Trivy, push lên **Docker Hub** (`ducthinhahihi/online-boutique-<service-name>`) và cập nhật image tag sang GitOps repository (`online-boutique-gitops`).

---

## 1. Cấu trúc thư mục

```text
online-boutique-app/
├── src/
│   ├── adservice/              # Java (gRPC :9555)
│   ├── cartservice/            # C# / .NET (gRPC :7070, Dockerfile tại src/cartservice/src/Dockerfile)
│   ├── checkoutservice/        # Go (gRPC :5050)
│   ├── currencyservice/        # Node.js (gRPC :7000)
│   ├── emailservice/           # Python (gRPC :8080, Service port :5000)
│   ├── frontend/               # Go (HTTP :8080, Service port :80)
│   ├── loadgenerator/          # Python / Locust
│   ├── paymentservice/         # Node.js (gRPC :50051)
│   ├── productcatalogservice/  # Go (gRPC :3550)
│   ├── recommendationservice/  # Python (gRPC :8080)
│   └── shippingservice/        # Go (gRPC :50051)
├── .github/
│   ├── actions/
│   │   └── build-and-scan/
│   │       └── action.yml      # Composite Action (Buildx, Trivy Scan, Docker Hub Push)
│   └── workflows/
│       ├── ci-cd.yaml          # CI/CD Pipeline (Path-filter, Unit Test, Scan, Dev GitOps)
│       └── promote-prod.yaml   # CD Promote từ Dev lên Production (Required Reviewers)
└── README.md
```

---

## 2. Luồng hoạt động của CI/CD Pipeline (`.github/workflows/ci-cd.yaml` & `promote-prod.yaml`)

Pipeline chạy khi có `push` vào nhánh `main` (thay đổi trong `src/**` hoặc `ci.yaml`), `pull_request` vào `main`, hoặc chạy thủ công qua `workflow_dispatch`:

1. **`changes` (Path Filtering):**
   - Sử dụng `dorny/paths-filter@v3` để phát hiện chính xác những microservice nào có thay đổi trong `src/<service-name>/**`.
   - Khi chạy thủ công (`workflow_dispatch`), có thể chọn build 1 service cụ thể hoặc `all` (cả 11 services).

2. **`build-and-push` (Build, Scan & Push Docker Hub):**
   - Đăng nhập Docker Hub bằng `docker/login-action@v3` (`secrets.DOCKERHUB_USERNAME`, `secrets.DOCKERHUB_TOKEN`).
   - Build Docker image với `docker/build-push-action@v6` (tự động xử lý build context riêng `src/cartservice/src` cho `cartservice`).
   - Quét lỗ hổng bảo mật bằng **Trivy (`aquasecurity/trivy-action@0.28.0`)**: pipeline sẽ **fail (`exit-code: 1`)** nếu phát hiện lỗ hổng mức `CRITICAL` hoặc `HIGH` (đã có bản vá).
   - Push 2 tags `${{ github.sha }}` và `latest` lên Docker Hub: `ducthinhahihi/online-boutique-<service>:<tag>`. *(Trên `pull_request`, chỉ build và quét Trivy, không push).*

3. **`update-gitops` (Cross-repo GitOps Update):**
   - Checkout repository `${{ github.repository_owner }}/online-boutique-gitops` bằng Fine-grained PAT (`secrets.GITOPS_TOKEN`).
   - Chạy `kustomize edit set image` trong `apps/online-boutique/overlays/dev/` để cập nhật tag `${{ github.sha }}` mới nhất.
   - Commit & push lên nhánh `main` của `online-boutique-gitops` để ArgoCD tự động sync về EKS cluster.

---

## 3. Cấu hình GitHub Secrets bắt buộc

Trong GitHub Repository **Settings → Secrets and variables → Actions → Repository secrets**, chỉ cần tạo **3 secrets** sau (không cần lưu AWS credentials trên GitHub):

| Secret Name | Mô tả | Cách lấy |
| :--- | :--- | :--- |
| `DOCKERHUB_USERNAME` | Tên tài khoản Docker Hub (`ducthinhahihi`) | Tài khoản Docker Hub của bạn |
| `DOCKERHUB_TOKEN` | Access Token của Docker Hub (quyền Read & Write) | Docker Hub → Account Settings → Security → New Access Token |
| `GITOPS_TOKEN` | Fine-grained Personal Access Token (PAT) để push sang repo `online-boutique-gitops` | GitHub Settings → Developer settings → Fine-grained tokens → cấp quyền **Contents: Read and write** cho repo `online-boutique-gitops` |
