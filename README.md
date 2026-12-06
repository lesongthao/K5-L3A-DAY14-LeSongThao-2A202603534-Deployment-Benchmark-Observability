# Triển Khai Production, Benchmark & Observability Cho AI Agent

Hệ thống triển khai thực tế, đo kiểm tải và giám sát toàn diện cho **FastAPI AI Agent** kèm **Redis**, chạy sống 24/7 trên **Railway** (`X-API-Key` auth, rate limiting `10 req/min`, kiểm soát ngân sách USD). Stack production trên **Docker Compose** tích hợp **Nginx Load Balancer** (chia tải `50/50`), **Prometheus**, **Grafana**, **OpenTelemetry**, **Jaeger**, kiểm tải **Locust** và **CI Quality Gate** đạt **`100.0%` (`23/23` câu)** — giúp giảm **`11.9×`** chi phí trên mỗi câu trả lời đúng (`$0.00041055 → $0.00003443`).

- **Endpoint Production (Railway):** `https://k5-l3a-day14-lesongthao-2a202603534-deployment-b-production.up.railway.app` (`/health`, `/ready`, `POST /ask`)
- **Học viên:** Lê Sông Thao (`2A202603534`) · AI20K Khóa 5 Lớp L3A

---

## 1. Kiến Trúc Production & Observability

```mermaid
flowchart LR
    Cli["Client / Locust (100 users)"] --> Ngx["Nginx LB (50/50, chặn /metrics 404)"]
    Ngx --> Ag1["FastAPI Agent v2 (Instance 1)"]
    Ngx --> Ag2["FastAPI Agent v2 (Instance 2..3)"]
    Ag1 --> Red[("Redis (Rate Limit & Budget)")]
    Ag2 --> Red
    Ag1 --> LLM["RAG KB & LLM Upstream"]
    Ag1 --> Prom["Prometheus (Scrape & Alert Rules)"]
    Prom --> Graf["Grafana (Golden Signals & Cost)"]
    Ag1 --> OTel["OpenTelemetry (OTLP & JSON trace_id)"]
    OTel --> Jaeg["Jaeger Tracing (Slow / Error Spans)"]

    classDef edge fill:#eff6ff,stroke:#2563eb,color:#1e3a8a,stroke-width:1.5px;
    classDef core fill:#f5f3ff,stroke:#7c3aed,color:#4c1d95,stroke-width:1.5px;
    classDef obs fill:#ecfdf5,stroke:#059669,color:#064e3b,stroke-width:1.5px;
    class Cli,Ngx edge;
    class Ag1,Ag2,Red,LLM core;
    class Prom,Graf,OTel,Jaeg obs;
```

---

## 2. Kết Quả Benchmark Hiệu Năng, Chất Lượng & Phá Hệ Thống

### 2.1. Concurrency vs Latency & Tail Latency (`300` request/mức, Agent v2)

SLO hệ thống đặt theo phân vị: **`p95 < 500 ms`**, **`error rate < 2.0%`**, **`accuracy >= 85%`** (chi tiết tại [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md)):

| Concurrency | RPS | `p50` (ms) | `p95` (ms) | `p99` (ms) | Error rate | Đánh giá SLO |
|---:|---:|---:|---:|---:|---:|---|
| 1 | 4.10 | 199.9 | 246.6 | 1693.9 | 1.67% (5/300) | PASS |
| 10 | 37.48 | 197.0 | 233.6 | 1704.1 | 2.33% (7/300) | FAIL (Error rate) |
| **50** | **107.97** | **201.0** | **258.6** | **1705.2** | **1.00% (3/300)** | **PASS (đỉnh 1 worker)** |
| 100 | 55.83 | 347.0 | **3343.7** | 3705.3 | 1.00% (3/300) | FAIL (bão hòa `p95`) |

- **Tail Latency (`concurrency=20`, `300` req):** Khi tăng `MOCK_SLOW_RATE` từ `0` lên `0.03`, `avg` chỉ nhích `191.7 → 226.7 ms` nhưng **`p99` nhảy vọt gần `7×` lên `1693.4 ms`**. Tại `0.10`, `avg` vẫn là `357.4 ms` (< 500 ms) nhưng `p95` đã bùng nổ lên `1693.8 ms`, khẳng định SLO bắt buộc phải đo theo `p95`/`p99`.
- **Locust Horizontal Scaling (`100` users, `2` phút, [scale_1_stats.csv](benchmark-results/scale_1_stats.csv) vs [scale_3_stats.csv](benchmark-results/scale_3_stats.csv)):** Tăng từ `1` lên `3` instance giữ nguyên `p50 = 190 ms`, `p95 = 230 ms`, `p99 = 1700 ms` (`59.62` vs `60.42 RPS`), chứng minh nút thắt nằm ở **độ trễ I/O của LLM upstream** (chiếm `98.6%` thời gian trace `1696.89 / 1721.77 ms` trên `trace_id = b4dcd2f8c8d9ddfadeab8b4c8acca57f`) chứ không phải CPU của container agent.

### 2.2. Benchmark Chất Lượng & CI Quality Gate (`23` câu `golden_dataset.jsonl`)

| Chỉ số | Agent v1 (không RAG) | Agent v2 (RAG ban đầu) | Agent v2 (sau bổ sung KB) |
|---|---:|---:|---:|
| **Accuracy** | 4.3% (`1/23`) | 91.3% (`21/23`) | **100.0% (`23/23`)** |
| Avg tokens / câu | 57.6 | 109.0 | 113.8 |
| Tổng chi phí (USD) | `$0.000411` | `$0.000760` | `$0.000792` |
| **Chi phí / câu trả lời đúng** | `$0.00041055` | `$0.00003619` | **`$0.00003443` (rẻ hơn `11.9×`)** |
| CI Quality Gate (`.github/workflows/eval.yml`) | FAIL (`exit 1`) | PASS (`exit 0`) | **PASS (`0` regression)** |

### 2.3. Kết Quả 5 Thí Nghiệm Phá Hệ Thống (Chaos & Alerting)

| Thí nghiệm | Sự cố tiêm vào stack Docker | Alert Prometheus kích hoạt | Thời gian → Firing | Phát hiện vận hành |
|---|---|---|---|---|
| **A** | `MOCK_ERROR_RATE=0.2` | `AgentHighErrorRate` | `86.1 s` | Bắt chính xác làn sóng lỗi `HTTP 503` |
| **B** | `MOCK_SLOW_RATE=0.3` | `AgentHighLatencyP95` | `146.1 s` | `p95` vượt ngưỡng `1.0 s` liên tục `2m` |
| **C** | `LLM_MODEL=mock-llm-large` | `LLMCostBurnRateHigh` | `2.4 s` | Burn rate vọt **`$2.82/giờ`** (> `$2/giờ`) |
| **D** | `docker pause` 1 container agent | `AgentInstanceDown` | `40.0 s` | Lỗi `504` tại Nginx không hiện trên metric agent |
| **E** | Hạ cấp `AGENT_VERSION=v1` | **Không có alert nào firing** | — | Accuracy sập `100% → 4.3%` trong khi HTTP vẫn `200 OK` → bắt buộc dùng **CI Gate + Online Eval** |

### 2.4. Bằng Chứng Observability & Cloud Production

| Dashboard Grafana (30 Locust users, 2 instances 50/50) | Trace chậm Jaeger (`1721.77 ms`, span LLM `98.6%`) |
|---|---|
| ![Grafana Dashboard](screenshots/grafana-dashboard.png) | ![Jaeger Slow Trace](screenshots/jaeger-slow-trace.png) |
| **Prometheus Alerts Firing (3 alerts đồng thời)** | **Dịch vụ Production chạy trên Railway + Redis** |
| ![Prometheus Alerts](screenshots/prometheus-alert-firing.png) | ![Railway Running](screenshots/running.png) |

---

## 3. Cấu Trúc Thư Mục

```text
.
├── 01-localhost-vs-production/    # 12-Factor App & cấu hình tách biệt môi trường
├── 02-docker/                     # Multi-stage Dockerfile, layer caching & Compose
├── 03-cloud-deployment/           # Mẫu triển khai Railway, Render, Cloud Run
├── 04-api-gateway/                # API Key, JWT, Rate Limiting & Cost Guard
├── 05-scaling-reliability/        # Stateless Redis session, Healthcheck & Nginx LB
├── 06-lab-complete/               # Production Agent (Railway) & Stack Observability (Part 7)
│   ├── app/                       # FastAPI main, auth, rate_limiter, cost_guard, redis_client
│   └── benchmark-observability/   # load_test.py, eval/run_eval.py, Prometheus, Grafana, Jaeger
├── .github/workflows/eval.yml     # CI Quality Gate chặn PR khi accuracy < 85% hoặc regression
├── reports/ & benchmark-results/  # File JSON/CSV bằng chứng đo kiểm tải & eval
├── screenshots/                   # 7 ảnh chụp thật từ Railway, Grafana, Jaeger, Prometheus
├── BENCHMARK_REPORT.md            # Báo cáo phân tích SLO, tải, trace & 5 thí nghiệm phá hệ thống
├── DEPLOYMENT.md                  # Hồ sơ triển khai Railway, biến môi trường & kiểm thử curl
└── docs/LAB_GUIDE.md              # Tài liệu hướng dẫn gốc của Lab Day 14
```

---

## 4. Khởi Chạy Nhanh (3 Bước)

```bash
# Bước 1: Kiểm tra dịch vụ production đang chạy trên Railway
BASE="https://k5-l3a-day14-lesongthao-2a202603534-deployment-b-production.up.railway.app"
curl -sS "$BASE/health"
curl -sS "$BASE/ready"

# Bước 2: Chạy bộ đánh giá chất lượng cục bộ (Part 7 develop)
cd 06-lab-complete/benchmark-observability/develop
pip install -r requirements.txt
python eval/run_eval.py --url http://127.0.0.1:8002 --min-accuracy 0.85

# Bước 3: Khởi động toàn bộ stack Observability Production (Nginx + 2x Agent + Prometheus + Grafana + Jaeger)
cd ../production
cp .env.example .env
docker compose -p k5-day14-obs up -d --build --scale agent=2
```

Sau bước 3, mở Grafana tại `http://localhost:3000`, Prometheus tại `http://localhost:9090` và Jaeger tại `http://localhost:16686`.

---

## 5. Kiểm Chứng & Tài Liệu Chi Tiết

- Unit test luật cảnh báo Prometheus: `promtool test rules` đạt `SUCCESS` trước khi chạy 5 thí nghiệm phá hệ thống.
- CI Quality Gate kiểm chứng tự động qua `.github/workflows/eval.yml` (trả `exit 1` khi thử hồi quy `v1` so với baseline `v2`).
- Hồ sơ kỹ thuật đầy đủ: [BENCHMARK_REPORT.md](BENCHMARK_REPORT.md) · [DEPLOYMENT.md](DEPLOYMENT.md) · [MISSION_ANSWERS.md](MISSION_ANSWERS.md) · [DAY14_DELIVERY_CHECKLIST.md](DAY14_DELIVERY_CHECKLIST.md) · [docs/LAB_GUIDE.md](docs/LAB_GUIDE.md)

---

## 6. An Toàn Vận Hành & Lưu Ý Production

> [!IMPORTANT]
> Endpoint `/metrics` bị chặn chủ động bằng `return 404` tại tầng `nginx.conf` nhằm tránh lộ thông tin nội bộ ra Internet (chỉ cho phép Prometheus scrape trong mạng Docker `obs_net`). Toàn bộ metric HTTP sử dụng nhãn chuẩn hóa `route.path` thay vì URL thô để phòng tránh bùng nổ chuỗi thời gian (*Cardinality Explosion*). Ngoài ra, thí nghiệm D chứng minh cần theo dõi thêm metric tầng Load Balancer (`HTTP 502/504`) và *blackbox probe* vì container bị treo không tự phát sinh metric lỗi.
