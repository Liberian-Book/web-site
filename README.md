# Dự Án BỘT — Website Đọc Giáo trình OpenStax Song ngữ (26 Đầu sách)

Kho lưu trữ chính thức chứa toàn bộ **mã nguồn giao diện Web BỘT**, **dữ liệu Clean JSON của 26 giáo trình đại học OpenStax đã dịch sang tiếng Việt** (không chứa dữ liệu phản biện nội bộ), và **kho hình ảnh Việt hóa WebP + bộ tải Glossary v4**.

> **Quy trình dịch sách mới & công cụ cập nhật (Phase 2 v2.1 Zero-HITL)** nằm tại repo đi kèm:
> https://github.com/Liberian-Book/translate-agents

## Cấu trúc Thư mục

```text
web-site/
├── index.html                           # Ứng dụng Web SPA đọc sách song ngữ BỘT
├── _redirects                           # Cấu hình SPA routing cho Cloudflare Pages
├── data/
│   └── books/
│       ├── books.json                   # Danh mục trang chủ 26 đầu sách
│       └── <slug-sach>/                 # meta.json, toc.json, glossary.json, changelog.json, chapter-*/*.json
└── assets/
    ├── <slug-sach>/                     # Kho ảnh gốc & ảnh Việt hóa (.vi.webp)
    └── glossary-downloads/<slug-sach>/  # Tệp tải bảng thuật ngữ chuẩn 7 cột (.xlsx / .csv)
```

## Chạy cục bộ & Deploy Cloudflare Pages

- **Chạy thử cục bộ:**
  ```bash
  npx wrangler pages dev .
  ```
- **Deploy trực tiếp lên Cloudflare Pages (hoặc nối Auto-Deploy trực tiếp từ GitHub với Root Directory `/` và không cần lệnh build):**
  ```bash
  npx wrangler pages deploy . --project-name bot-liberosis
  ```

## Cập nhật thêm sách Đợt 2

Clone 2 repo đặt cạnh nhau trong cùng thư mục cha:
```bash
git clone https://github.com/Liberian-Book/translate-agents.git
git clone https://github.com/Liberian-Book/web-site.git
```
Mọi lệnh `pipeline-v2/build_bot_v2.js`, `localize_mathml_v2.js`, `image_pipeline_v2.js` và `audit_book_v2.js` trong `translate-agents` sẽ tự động nhận diện `../web-site` làm thư mục đích.
