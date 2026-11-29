---
title: "Base Scanner"
date: 2026-11-29
type: "Mod Minecraft"
tags: ["minecraft", "mod", "Starling", "Horizon", "Rust", "dò căn cứ"]
summary: "Mod client cho Starling/Horizon trên Android: dò căn cứ người chơi bằng cụm đèn nhân tạo, cụm rương và lò, dấu vết geode ametit và dấu hiệu sinh sống, rồi đánh dấu bằng khung và tia sáng lên tận trời. Cài đặt tiếng Việt ngay trong Options > Mods."
files:
  - label: "Tải mod (.hmod)"
    url: "/archive/files/base-scanner/base-scanner-0.4.0.hmod"
    size: "16 KB"
    sha256: "efce5bb1813243a72c029e8c513c3997fbbf90713ac44f0f7b5d1ebd79b154b5"
    download: true
---

Mod viết bằng Rust cho bản Starling 0.9.0 (Minecraft Java 26.3), chạy được trên server vì chỉ đọc dữ liệu server đã gửi về máy.

**Cách dò**
- Cụm đèn nhân tạo: đuốc, lồng đèn, glowstone, sea lantern, đèn redstone... Vài cây đuốc lẻ không bị tính, hàng đuốc dài mỏng của hầm mỏ bị loại.
- Cụm vật thể: rương, thùng, lò, phễu, redstone, spawner, giường, bàn chế tạo, khối quý, ruộng cày.
- Dấu vết người chơi qua geode ametit: geode đã mọc đủ cụm nghĩa là chunk từng được tải lâu. Ý tưởng lấy từ Donut Client.
- Dấu hiệu sinh sống: tảo bẹ, dây leo, tre mọc dài, tổ ong, ca cao.

**Dùng**
1. Bỏ file vào `/storage/emulated/0/Starling/horizon-native-mods`.
2. Vào Options > Mods, tick Base Scanner, bấm Compile > "Use GitHub (slower)", rồi khởi động lại game.
3. Chỉnh cài đặt ở Options > Mods > Base Scanner. Danh sách căn cứ hiện ở góc màn hình.
4. Phím gán trong Controls (mặc định keypad 4 đến 9): ẩn/hiện danh sách, ghim căn cứ, đổi kiểu quét, quét lại, lưu danh sách ra file, tạm dừng. Lệnh chat: `/bs list`, `/bs pin N`, `/bs export`, `/bs clear`, `/bs ql` (chẩn đoán).

**Lưu ý**
- Mod chỉ thấy phần thế giới server đã gửi, nên tầm quét bị giới hạn bởi khoảng cách hiển thị.
- Kết quả là gợi ý, có thể báo nhầm (ví dụ lồng spawner). Mức độ nhạy chỉnh được.
- Một số server cấm công cụ tìm căn cứ: đọc luật server trước khi dùng.
- File `.hmod` là một gói zip có sẵn mã nguồn Rust. Phần ý tưởng geode mượn từ Donut Client (GPL-3.0), nên nếu chia sẻ lại hãy giữ giấy phép GPL-3.0.
- Đây là bản thử, mới kiểm tra logic và kiểu dữ liệu, chưa kiểm tra hết trong game.
