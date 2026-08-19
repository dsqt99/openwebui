# AI Inference Infrastructure Documentation

Tài liệu hướng dẫn vận hành hệ thống AI Inference Server sử dụng Ollama (Load Balanced) và Open WebUI trên hạ tầng 4x NVIDIA RTX 3090.

## 1. Kiến trúc Hệ thống (Architecture)

Hệ thống được thiết kế để tối ưu hóa hiệu năng và khả năng chịu lỗi (Fault Tolerance) thông qua cơ chế Load Balancing và phân chia tài nguyên GPU.

*   **Traefik**: Reverse Proxy, quản lý SSL tự động (Let's Encrypt) và routing domain.
*   **Nginx Load Balancer (`ollama`)**:
    *   Cổng vào duy nhất cho API (Port 11434).
    *   Phân phối request theo cơ chế Round Robin.
    *   Timeout cấu hình cao (10 phút) để hỗ trợ các tác vụ Vision/Reasoning nặng.
*   **Ollama Workers**:
    *   **Worker 1 (`ollama-1`)**: Quản lý **GPU 0 & 1**.
    *   **Worker 2 (`ollama-2`)**: Quản lý **GPU 2 & 3**.
    *   Cả 2 worker dùng chung dữ liệu model (Volume `ollama`) để tiết kiệm dung lượng đĩa.
*   **Open WebUI**: Giao diện Chat thông minh (giống ChatGPT), kết nối qua Load Balancer. Có tích hợp bộ nhớ đệm (cache) **Redis** và WebSocket để lưu state và tăng tốc độ xử lý realtime.

## 2. Thông tin Truy cập (Access)

| Dịch vụ | Domain | Mô tả |
| :--- | :--- | :--- |
| **Chat Interface** | `https://chat.anm05.com` | Giao diện Open WebUI cho người dùng cuối. |
| **Ollama API** | `https://ollama.anm05.com` | API Endpoint cho Dev/n8n/App khác. |

## 3. Hướng dẫn Vận hành (Operations)

### Khởi động hệ thống
```bash
docker compose up -d --build
```

### Kiểm tra trạng thái
```bash
docker compose ps
docker compose logs -f ollama-lb  # Xem log load balancer
```

### Tải Model mới (Pull Models)
Do 2 worker dùng chung volume, bạn chỉ cần pull trên một worker. Tuy nhiên, tốt nhất là pull trên worker 1 và restart worker 2 để đảm bảo đồng bộ metadata.

**Cách 1: Pull thủ công (Khuyên dùng)**
```bash
# Pull trên worker 1
docker exec -it ollama-1 ollama pull qwen3:8b

# Test thử xem worker 2 có nhận không (thường là có ngay)
docker exec -it ollama-2 ollama list
```

**Cách 2: Pull model nặng (Vision/Reasoning)**
```bash
# Ví dụ pull model vision
docker exec -it ollama-1 ollama pull qwen3-vl:8b
```

### Xóa Model
```bash
docker exec -it ollama-1 ollama rm qwen3-vl:32b
```

## 4. Xử lý sự cố (Troubleshooting)

### Lỗi 1: `nvidia-container-cli: detection error: nvml error: unknown error: unknown`
*   **Nguyên nhân:** Driver NVIDIA bị treo hoặc kernel module chưa load.
*   **Khắc phục:** Reboot server là cách nhanh nhất và an toàn nhất.
    ```bash
    sudo reboot
    ```

### Lỗi 2: `failed to inject CDI devices...`
*   **Nguyên nhân:** Config NVIDIA Container Toolkit bị lỗi hoặc thiếu file CDI.
*   **Khắc phục:** Regenerate CDI config.
    ```bash
    sudo nvidia-ctk cdi generate --output=/etc/cdi/nvidia.yaml
    sudo systemctl restart docker
    ```

### Lỗi 3: `504 Gateway Timeout` (n8n/API)
*   **Nguyên nhân:** Model xử lý quá lâu (> mặc định), hoặc Worker bị treo.
*   **Khắc phục:**
    1.  Kiểm tra log: `docker compose logs -f ollama-1` hoặc `ollama-2`.
    2.  Hệ thống đã được cấu hình timeout 600s (10 phút). Nếu vẫn timeout, hãy xem xét giảm kích thước ảnh đầu vào hoặc dùng model nhẹ hơn.
    3.  Restart lại worker bị treo: `docker compose restart ollama-1`

### Lỗi 4: Model chạy chậm bất thường
*   **Nguyên nhân:** Có thể đang load model (Cold start) hoặc bị fallback về CPU.
*   **Kiểm tra:**
    ```bash
    watch -n 1 nvidia-smi
    ```
    Nếu thấy `Volatile GPU-Util` tăng lên khi có request là ổn. Nếu 0% mãi là đang chạy bằng CPU (cần check log).

### Lỗi 5: Cần xoá log (clear logs) của container mà không xoá/restart container
*   **Nguyên nhân/Nhu cầu:** Đôi khi log in ra quá dài hoặc chiếm dụng đĩa cứng, bạn muốn xóa file log nội bộ của Docker.
*   **Cách thực hiện (VD: cho container `vllm-litellm`):**
    ```bash
    sudo sh -c 'truncate -s 0 $(docker inspect --format="{{.LogPath}}" vllm-litellm)'
    ```

## 5. Cấu hình Tài nguyên (Resource Configuration)

File `docker-compose.yml` đang được cấu hình:
*   `OLLAMA_NUM_PARALLEL=1`: Mỗi worker chỉ xử lý 1 request tại 1 thời điểm để tối đa VRAM cho model nặng (Vision).
*   `OLLAMA_MAX_LOADED_MODELS=2`: Giữ tối đa 2 model trong VRAM.
*   `OLLAMA_Keep_ALIVE=24h`: Giữ model trong VRAM 24h để tránh phải load lại (mất 30-40s) cho các lần request sau.


