# 01. Tổng quan Nginx Application Gateway

Bài học này giúp bạn hiểu luồng đi của Request.

```mermaid
graph TD
    %% Luồng đi chính
    Client[📱 Client] --> Nginx_Gateway[🔒 Nginx Gateway]
    Nginx_Gateway --> Backend_API[💻 Backend API]

    %% Tạo thẻ Box chứa nguyên văn đoạn text của bạn
    subgraph Docs_Box [📌 Các vị trí file cấu hình cần kiểm tra]
        direction TB
        InfoCard["<b>Thư mục bao hàm phổ biến:</b><br/><br/>• <b>/etc/nginx/conf.d/*.conf</b> (Phổ biến nhất trên CentOS/RHEL/Oracle Linux)<br/><br/>• <b>/etc/nginx/sites-enabled/*</b> hoặc <b>/etc/nginx/sites-available/*</b> (Phổ biến trên Ubuntu/Debian)<br/><br/>• <b>File cấu hình SSL/TLS, Header, Security:</b> Các file như /etc/nginx/snippets/*.conf hoặc /etc/nginx/ssl/<br/><br/>💡 <b>Mẹo xem TOÀN BỘ cấu hình đang chạy thực tế:</b><br/>Chạy lệnh sau trên Linux để gộp tất cả các file cấu hình included thành 1 nội dung duy nhất:<br/><code>nginx -T</code>"]
    end

    %% Nối thẻ ghi chú vào Nginx Gateway bằng nét đứt
    Nginx_Gateway -.- Docs_Box

    %% Định dạng màu sắc cho Box đẹp mắt
    style Docs_Box fill:#f8f9fa,stroke:#0d6efd,stroke-width:1px
    style InfoCard fill:#ffffff,stroke:#e0e0e0,text-align:left