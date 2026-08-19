# Hướng dẫn sử dụng Ollama API

## ✅ Cách sử dụng ĐÚNG

### 1. Generate API (Không stream)

```bash
curl --location 'https://ollama.anm05.com/api/generate' \
--header 'Content-Type: application/json' \
--data '{
  "model": "qwen3-vl:8b",
  "prompt": "Hello! How are you?",
  "stream": false
}'
```

### 2. Generate API (Stream - Real-time response)

```bash
curl --location 'https://ollama.anm05.com/api/generate' \
--header 'Content-Type: application/json' \
--data '{
  "model": "qwen3-vl:8b",
  "prompt": "Tell me a story",
  "stream": true
}'
```

### 3. Chat API (Conversation)

```bash
curl --location 'https://ollama.anm05.com/api/chat' \
--header 'Content-Type: application/json' \
--data '{
  "model": "qwen3-vl:8b",
  "messages": [
    {
      "role": "user",
      "content": "Hello! What is your name?"
    }
  ],
  "stream": false
}'
```

### 4. List Models

```bash
curl --location 'https://ollama.anm05.com/api/tags' \
--header 'Content-Type: application/json'
```

### 5. Show Model Info

```bash
curl --location 'https://ollama.anm05.com/api/show' \
--header 'Content-Type: application/json' \
--data '{
  "name": "qwen3-vl:8b"
}'
```

## ❌ Cách sử dụng SAI (Lỗi của bạn)

```bash
# SAI - Sử dụng Content-Type: application/x-www-form-urlencoded
curl --location 'https://ollama.anm05.com/api/generate' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode '%7B%22model%22%3A%22qwen3-vl%3A8b%22%2C%22prompt%22%3A%22Hello%22%7D='
```

**Vấn đề:**
- ❌ `Content-Type: application/x-www-form-urlencoded` - SAI
- ✅ `Content-Type: application/json` - ĐÚNG
- ❌ `--data-urlencode` với dữ liệu đã encode - SAI
- ✅ `--data` với JSON thuần túy - ĐÚNG

## 📝 Các tham số quan trọng

### Generate/Chat API

```json
{
  "model": "qwen3-vl:8b",           // Tên model
  "prompt": "Your prompt here",      // Câu hỏi/yêu cầu
  "stream": false,                   // true: stream, false: chờ kết quả đầy đủ
  "temperature": 0.7,                // Độ sáng tạo (0.0 - 1.0)
  "top_p": 0.9,                      // Nucleus sampling
  "top_k": 40,                       // Top-k sampling
  "max_tokens": 2048,                // Số token tối đa
  "stop": ["\n\n"]                   // Chuỗi dừng
}
```

## 🔧 Troubleshooting

### Lỗi 502 Bad Gateway

**Nguyên nhân:** Container `ollama-lb` (Nginx load balancer) chưa chạy

**Giải pháp:**
```bash
cd /home/cahy/code/ollama
docker compose up -d
```

### Kiểm tra containers

```bash
docker ps --filter "name=ollama"
```

Phải có 5 containers:
- `ollama-lb` - Nginx load balancer
- `ollama-1` - Worker GPU 0
- `ollama-2` - Worker GPU 1
- `ollama-3` - Worker GPU 2
- `ollama-4` - Worker GPU 3

### Kiểm tra logs

```bash
# Logs của load balancer
docker logs ollama-lb

# Logs của worker
docker logs ollama-1
```

## 🌐 Endpoints

- **HTTPS (Production):** https://ollama.anm05.com
- **HTTP (Local):** http://192.168.1.62:11434
- **Open WebUI:** https://chat.anm05.com

## 📚 Tài liệu API đầy đủ

https://github.com/ollama/ollama/blob/main/docs/api.md
