# Hướng dẫn chụp & lưu ảnh Phụ lục (`images/`)

Đặt đúng tên file PNG/JPG vào thư mục `images/` này để liên kết vào `BAO_CAO_DO_AN_DEVOPS.md`:

| Mã hình | Tên file đề xuất | Cách mở / Lệnh lấy minh chứng |
| :--- | :--- | :--- |
| **P.1** | `P1-online-boutique-ui.png` | Mở trình duyệt: `http://a01e7c92d3dae4158ac0e5b87a04cdc0-1700733004.us-east-1.elb.amazonaws.com` |
| **P.2** | `P2-argocd-ui.png` | Mở trình duyệt: `https://a49b0a89e8d4c4b62a07e3fa65ff6375-1106857071.us-east-1.elb.amazonaws.com` (`admin` / `kfuqoPIFVw6awBXs`) |
| **P.3** | `P3-github-actions-cicd.png` | GitHub `DucThinhIsMeX/online-boutique-app` → **Actions** → chạy workflow `CI/CD - Build, Test, Scan & GitOps Dev` |
| **P.4** | `P4-trivy-artifacts-dockerhub.png` | Trong run CI/CD ở trên, cuộn xuống mục **Artifacts** (`trivy-report-*`) + chụp thêm tab Docker Hub `ducthinhahihi` |
| **P.5** | `P5-github-environments.png` | GitHub `DucThinhIsMeX/online-boutique-app` → **Settings → Environments** (`development`, `production`) |
| **P.6** | `P6-grafana-dashboard.png` | Chạy `kubectl port-forward svc/kube-prometheus-stack-grafana -n monitoring 3000:80` rồi mở `http://localhost:3000` (`admin` / `admin`) |
| **P.7** | `P7-aws-eks-console.png` | AWS Console (`us-east-1`) → **EKS → Clusters → `online-boutique-prod` → Compute** (4 nodes `t3.large`) |
| **P.8** | `P8-k8sgpt-results.png` | Chạy `kubectl get results -n k8sgpt-operator-system -o yaml` trên terminal |
| **P.9** | `P9-holmesgpt-rca.png` | Chạy `kubectl port-forward svc/holmesgpt-holmes -n k8sgpt-operator-system 18080:80` rồi gọi `/api/chat` kèm `X-API-Key` từ `holmesgpt-holmes-api-auth` |
| **P.10** | `P10-telegram-chatops.png` | Chụp tin nhắn cảnh báo từ Alertmanager & báo cáo RCA trên ứng dụng **Telegram** (`Chat ID: 5760119993`) |
