# Siêu Cấp Office A.i — Kênh Phát Hành Chính Thức

Bộ ứng dụng văn phòng Việt Nam chạy **Offline 100%** tích hợp AI cục bộ (`Qwen3.5-2B` / `llama-server` trên máy tính, `Gemini Nano` & `LiteRT-LM` trên Android):
- **Soạn thảo văn bản (`.docx`)** chuẩn Nghị định 30/2020/NĐ-CP, tự động kiểm tra & chuẩn hóa thể thức.
- **Bảng tính (`.xlsx`)** hỗ trợ Script AI, công thức & biểu đồ.
- **PDF Studio & OCR Tiếng Việt** offline.
- **Cập nhật tự động (Auto-Update)** qua GitHub Releases có xác thực toàn vẹn SHA-256 trên cả 4 nền tảng.

---

## Tải phiên bản mới nhất

Truy cập trang phát hành mới nhất tại:
👉 **[GitHub Releases (Bản mới nhất)](https://github.com/hocsinhchuyentoank14-lang/sieu-cap-office-ai-releases/releases/latest)**

### Chọn bộ cài phù hợp thiết bị của bạn

| Hệ điều hành | Định dạng | Mô tả |
| --- | --- | --- |
| **Windows 10 / 11 (64-bit)** | `*-x64-Offline-AI-Setup.exe` | Bộ cài đặt đầy đủ (NSIS) tích hợp sẵn Offline AI, gắn menu chuột phải & liên kết `.docx/.xlsx/.pdf` |
| **Windows 10 / 11 (Portable)** | `*-windows-x64-portable.zip` | Bản giải nén chạy ngay không cần quyền Admin, tự cập nhật giữ nguyên thư mục `data/` |
| **Linux (Mọi distro)** | `*-linux-x64-offline-ai.AppImage` | Chạy trực tiếp (`chmod +x` rồi chạy), tự động thay thế tệp và khởi động lại khi có bản mới |
| **Linux (Ubuntu / Debian / Mint)** | `*-linux-x64-offline-ai.deb` | Gói cài đặt hệ thống kèm Offline AI (`sudo apt install ./<file>.deb`) |
| **Linux (Fedora / RHEL / openSUSE)** | `*-linux-x64-offline-ai.rpm` | Gói cài đặt hệ thống kèm Offline AI (`sudo dnf install ./<file>.rpm`) |
| **macOS Apple Silicon (M1–M4)** | `*-macos-arm64-offline-ai.dmg` | Tích hợp sẵn Offline AI tăng tốc **Metal GPU** |
| **macOS Intel (x86_64)** | `*-macos-x64-offline-ai.dmg` | Dành cho máy Mac dùng chip Intel, tích hợp sẵn Offline AI |
| **Android (Trọn bộ AI)** | `Sieu-Cap-Office-Ai-*-android-arm64-ondevice-ai.apk` | Bộ All-in-One Docs + Sheets + PDF + AI trên thiết bị (hỗ trợ tự cập nhật OTA) |
| **Android (Ứng dụng lẻ)** | `Sieu-Cap-Docs / Sheets / PDF-*-android-arm64-github.apk` | Phiên bản tách rời gọn nhẹ theo từng công cụ |

---

## Cơ chế tự động cập nhật (Auto-Update)

Ứng dụng trên **Windows, Linux, macOS và Android** đều tự động kiểm tra bản phát hành mới từ kho này (`hocsinhchuyentoank14-lang/sieu-cap-office-ai-releases`):
1. Khi có phiên bản mới, ứng dụng hiển thị thông báo cập nhật kèm ghi chú thay đổi.
2. Tải gói cài đặt trực tiếp từ GitHub (hỗ trợ tạm dừng / tiếp tục) và **xác thực mã băm SHA-256** trước khi cài.
3. Tự động cài đặt giữ nguyên dữ liệu người dùng:
   - **Windows:** Chạy trình nâng cấp NSIS hoặc tự giải nén cập nhật bản Portable và khởi động lại.
   - **Linux:** Bản `.AppImage` tự thay thế tệp đang chạy và khởi động lại; gói `.deb` / `.rpm` mở trình cài đặt phần mềm hệ thống.
   - **macOS:** Tự gắn ảnh đĩa `.dmg` để cập nhật `.app` trong `Applications` và khởi động lại (hoặc mở Finder `.dmg`).
   - **Android:** Ký số bằng khóa phát hành cố định giúp nâng cấp đè APK trực tiếp không mất dữ liệu.

Bạn cũng có thể đối chiếu mã băm thủ công bằng tệp `SHA256SUMS.txt` đính kèm trong mỗi bản phát hành.

---

## Lưu ý mở lần đầu trên macOS (Gatekeeper)

Bản phát hành macOS được ký ad-hoc (chưa công chứng Apple Developer). Ở lần mở đầu tiên sau khi kéo vào thư mục **Applications**, nếu macOS hiện cảnh báo không xác minh được nhà phát triển:
- **Cách 1:** Vào **System Settings (Cài đặt hệ thống) → Privacy & Security (Quyền riêng tư & Bảo mật)** → kéo xuống bấm **Open Anyway (Vẫn mở)**.
- **Cách 2:** Mở Terminal và chạy:
  ```bash
  xattr -dr com.apple.quarantine "/Applications/Siêu Cấp Office A.i.app"
  ```

---

## Chính sách & Liên hệ

- [Chính sách quyền riêng tư (Privacy Policy)](./PRIVACY_POLICY.md)
- Báo lỗi / góp ý: [GitHub Issues](https://github.com/hocsinhchuyentoank14-lang/sieu-cap-office-ai-releases/issues)
