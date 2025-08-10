# 📚 Wiki Dự Án ABC

Chào mừng bạn đến với tài liệu đầy đủ của dự án **ABC**.

## Mục tiêu
- Tài liệu toàn bộ kiến trúc & quy trình.
- Hỗ trợ dev mới onboard nhanh chóng.
- Cung cấp API reference & hướng dẫn sử dụng.

**Bắt đầu từ đây:**
- [Hướng dẫn cài đặt](Guide)
- [Kiến trúc hệ thống](Architecture)
- [API Reference](API-Reference)
- [FAQ](FAQ)

> 📌 Mẹo: Sử dụng **Sidebar** bên trái để điều hướng nhanh.

---

## Sơ đồ tổng quan (Mermaid)
```mermaid
flowchart LR
    A[User] --> B[Frontend]
    B --> C[Backend]
    C --> D[(Database)]
    C --> E[(Cache)]
