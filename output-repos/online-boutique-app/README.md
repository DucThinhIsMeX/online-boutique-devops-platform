# Online Boutique — Application Repository (`online-boutique-app`)

Repository chứa mã nguồn **11 microservices** của ứng dụng **Online Boutique** và pipeline **GitHub Actions CI** tự động build, quét bảo mật Trivy, push lên Amazon ECR và cập nhật image tag sang GitOps repository (`online-boutique-gitops`).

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
│   └── workflows/
│       └── ci.yaml             # CI Pipeline (Path-filter, Trivy, ECR Push, GitOps update)
└── README.md
```

---

## 2. Luồng hoạt động của CI Pipeline (`.github/workflows/ci.yaml`)

Pipeline chạy khi có `push` vào nhánh `main` (thay đổi trong `src/**` hoặc `ci.yaml`), `pull_request` vào `main`, hoặc chạy thủ công qua `workflow_dispatch`:

1. **`changes` (Path Filtering):**
   - Sử dụng `dorny/paths-filter@v3` để phát hiện chính xác những microservice nào có thay đổi trong `src/<service-name>/**`.
   - Xuất ra ma trận `matrix` để chỉ build những service bị thay đổi, tiết kiệm thời gian và tài nguyên CI.
   - Khi chạy thủ công (`workflow_dispatch`), có thể chọn build 1 service cụ thể hoặc `all` (cả 11 services).

2. **`build-and-push` (Build, Scan & Push ECR):**
   - Xác thực AWS bằng **AWS Academy Learner Lab temporary credentials** (`aws-access-key-id`, `aws-secret-access-key`, `aws-session-token`) tại region `us-east-1`.
   - Đăng nhập Amazon ECR (`aws-actions/amazon-ecr-login@v2`).
   - Build Docker image với `docker/build-push-action@v6` (tự động xử lý build context riêng `src/cartservice/src` cho `cartservice`).
   - Quét lỗ hổng bảo mật bằng **Trivy (`aquasecurity/trivy-action@0.28.0`)**: pipeline sẽ **fail (`exit-code: 1`)** nếu phát hiện lỗ hổng mức `CRITICAL` hoặc `HIGH` (đã có bản vá).
   - Push image tag `${{ github.sha }}` lên Amazon ECR repository `online-boutique/<service>`. *(Trên `pull_request`, chỉ build và quét Trivy, không push lên ECR).*

3. **`update-gitops` (Cross-repo GitOps Update):**
   - Chỉ chạy khi `push` vào `main` hoặc `workflow_dispatch` và toàn bộ bước build/scan thành công.
   - Checkout repository `<owner>/online-boutique-gitops` bằng Fine-grained PAT (`secrets.GITOPS_TOKEN`).
   - Chạy `kustomize edit set image` trong `apps/online-boutique/overlays/dev/` để cập nhật tag `${{ github.sha }}` mới nhất.
   - Commit & push lên nhánh `main` của `online-boutique-gitops` để ArgoCD tự động sync về EKS cluster.

---

## 3. Cấu hình GitHub Secrets bắt buộc

Trong GitHub Repository **Settings → Secrets and variables → Actions → Repository secrets**, cần tạo 4 secrets sau (lấy từ AWS Academy Learner Lab → AWS Details):

| Secret Name | Mô tả | Cách lấy |
| :--- | :--- | :--- |
| `AWS_ACCESS_KEY_ID` | AWS Access Key ID của phiên Learner Lab | AWS Academy → Learner Lab → **AWS Details** |
| `AWS_SECRET_ACCESS_KEY` | AWS Secret Access Key của phiên Learner Lab | AWS Academy → Learner Lab → **AWS Details** |
| `AWS_SESSION_TOKEN` | AWS Session Token của phiên Learner Lab (cập nhật lại mỗi khi restart Lab) | AWS Academy → Learner Lab → **AWS Details** |
| `GITOPS_TOKEN` | Fine-grained Personal Access Token (PAT) để push sang repo `online-boutique-gitops` | GitHub Settings → Developer settings → Fine-grained tokens → cấp quyền **Contents: Read and write** cho riêng repo `online-boutique-gitops` |

---

## 4. Khởi tạo Git Repository

```bash
cd output-repos/online-boutique-app
git init -b main
git remote add origin https://github.com/DucThinhIsMeX/online-boutique-app.git
git add .
git commit -m "feat: initial online-boutique-app with 11 microservices and CI pipeline"
git push -u origin main
```
