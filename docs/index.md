# 01. Tổng quan Nginx Application Gateway

Bài học này giúp bạn hiểu luồng đi của Request.

```mermaid
graph TD
    Client[📱 Client] --> Nginx_Gateway[🔒 Nginx Gateway]
    Nginx_Gateway --> Backend_API[💻 Backend API]

    subgraph Docs_Box [📌 Các vị trí file cấu hình cần kiểm tra]
        direction TB
        InfoCard["<b>Thư mục bao hàm phổ biến:</b><br/><br/>• /etc/nginx/conf.d/*.conf"]
    end

    Nginx_Gateway -.- Docs_Box

    style Docs_Box fill:#f8f9fa,stroke:#0d6efd,stroke-width:1px
    style InfoCard fill:#ffffff,stroke:#e0e0e0,text-align:left
```