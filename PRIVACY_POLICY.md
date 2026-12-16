# Chính sách Quyền riêng tư / Privacy Policy — Siêu Cấp Office A.i

**Cập nhật lần cuối / Last Updated:** 2026-12-16  
**Nhà phát triển & Bản quyền / Developer & Copyright:** Nguyễn Hiệp (`© 2026 Nguyễn Hiệp`)  
**Mã gói Android / Android Package ID:** `vn.sieucapofficeai.suite` (Google Play) · `vn.sieucapofficeai.desktop` (GitHub APK) · `vn.sieucapofficeai.docs` · `vn.sieucapofficeai.sheets` · `vn.sieucapofficeai.pdf`  
**Liên hệ / Contact:** Zalo [`0369889558`](https://zalo.me/0369889558) · Facebook [Nguyễn Hiệp](https://www.facebook.com/SuperVjpProMaxUltraPlusHighQualityVN) · [GitHub Issues](https://github.com/hocsinhchuyentoank14-lang/sieu-cap-office-ai-releases/issues) · [Giấy phép sử dụng (LICENSE)](./LICENSE)

---

## Tiếng Việt

### 1. Nguyên tắc hoạt động ngoại tuyến (Offline-First)
**Siêu Cấp Office A.i** được thiết kế ưu tiên xử lý **100% trên thiết bị của bạn**. Mọi tài liệu văn bản (`.docx`, `.txt`), bảng tính (`.xlsx`, `.csv`), tệp PDF, hình ảnh OCR và dữ liệu cài đặt đều được lưu trữ và xử lý cục bộ trên thiết bị của người dùng.

### 2. Dữ liệu chúng tôi KHÔNG thu thập
- Chúng tôi **không** thu thập, tải lên, bán hoặc chia sẻ nội dung tài liệu, bảng tính, tệp PDF, ảnh quét OCR hay dữ liệu cá nhân của bạn lên máy chủ của nhà phát triển.
- Ứng dụng **không** tích hợp SDK quảng cáo, công cụ theo dõi hành vi bên thứ ba hoặc thu thập vị trí, danh bạ, micro, camera.

### 3. Kết nối mạng tùy chọn (chỉ khi người dùng sử dụng)
Ứng dụng chỉ sử dụng kết nối Internet qua **HTTPS được mã hóa** trong các trường hợp minh bạch sau:
1. **Tải mô hình AI ngoại tuyến (tùy chọn trên Android):** Khi bạn chủ động bấm *"Tải Gemma 4 E2B IT"*, ứng dụng tải tệp trọng số mô hình (`gemma-4-E2B-it.litertlm`, giấy phép Apache 2.0) trực tiếp từ `huggingface.co` về bộ nhớ cục bộ của thiết bị. Sau khi tải xong, mọi suy luận AI chạy hoàn toàn ngoại tuyến.
2. **Gemini Nano qua Android AICore (trên thiết bị hỗ trợ):** Sử dụng dịch vụ hệ thống Android AICore / ML Kit GenAI Prompt của Google chạy cục bộ trên thiết bị; dữ liệu văn bản không gửi ra máy chủ của nhà phát triển.
3. **Kiểm tra phiên bản mới (chỉ trên bản Desktop và bản APK tải từ GitHub):** Ứng dụng kết nối `api.github.com` để kiểm tra bản phát hành mới. Trên bản phân phối qua **Google Play Store**, việc cập nhật do Google Play quản lý hoàn toàn.
4. **Cấu hình máy chủ AI tùy chỉnh (do người dùng tự nhập):** Nếu bạn chủ động nhập địa chỉ API AI cục bộ hoặc riêng tư trong phần Cài đặt, dữ liệu truy vấn chỉ gửi tới địa chỉ do chính bạn chỉ định.

### 4. An toàn nội dung AI & Báo cáo phản hồi
- Các tính năng trợ lý AI phục vụ mục đích soạn thảo văn bản, kiểm tra chính tả tiếng Việt, làm sạch OCR và tự động hóa bảng tính.
- Ứng dụng tích hợp bộ lọc an toàn cơ bản trên thiết bị và cung cấp nút **“Báo cáo nội dung AI không phù hợp”** ngay trong bảng AI trên Android. Báo cáo được lưu ẩn danh cục bộ (không đính kèm nội dung tài liệu riêng tư của bạn) và bạn có thể chủ động gửi phản hồi cho nhà phát triển để cải thiện chất lượng lọc.

### 5. Quyền truy cập trên Android
- `INTERNET` / `ACCESS_NETWORK_STATE`: Chỉ dùng cho các kết nối HTTPS tùy chọn nêu tại Mục 3.
- Bộ chọn tệp hệ thống (Android Storage Access Framework): Ứng dụng chỉ đọc/ghi đúng các tệp do bạn chủ động chọn.
- Trên riêng bản APK phân phối trực tiếp từ GitHub (không phải bản Google Play): sử dụng `REQUEST_INSTALL_PACKAGES` chỉ khi bạn chủ động bấm cài đặt bản cập nhật đã xác thực SHA-256.

### 6. Quyền của người dùng, Xóa dữ liệu & Liên hệ
Toàn bộ dữ liệu ứng dụng nằm ngay trên thiết bị của bạn. Bạn có thể xóa dữ liệu mô hình AI ngay trong Cài đặt ứng dụng, hoặc xóa toàn bộ dữ liệu ứng dụng bất kỳ lúc nào thông qua *Cài đặt hệ thống → Ứng dụng → Siêu Cấp Office A.i → Xóa dữ liệu* hoặc gỡ cài đặt ứng dụng.

Mọi thắc mắc về quyền riêng tư hoặc cấp phép sử dụng phần mềm, vui lòng xem [LICENSE](./LICENSE) hoặc liên hệ tác giả **Nguyễn Hiệp** qua Zalo [`0369889558`](https://zalo.me/0369889558), Facebook [Nguyễn Hiệp](https://www.facebook.com/SuperVjpProMaxUltraPlusHighQualityVN) hoặc [GitHub Issues](https://github.com/hocsinhchuyentoank14-lang/sieu-cap-office-ai-releases/issues).

---

## English

### 1. Offline-First Architecture
**Siêu Cấp Office A.i** is designed to process documents **100% locally on your device**. All rich documents (`.docx`, `.txt`), spreadsheets (`.xlsx`, `.csv`), PDF files, OCR scans, and app preferences stay on your device.

### 2. Data We Do NOT Collect
- We do **not** collect, upload, sell, or share your documents, spreadsheets, PDFs, OCR images, or personal data with developer servers.
- The app contains **no** third-party advertising SDKs, analytics trackers, or background location/camera/microphone/contact collection.

### 3. Optional Encrypted Network Connections
All external network traffic strictly uses **HTTPS** and occurs only for explicit user-driven purposes:
1. **Optional On-Device AI Model Download (Android):** When you explicitly tap *"Download Gemma 4 E2B IT"*, the app downloads the open-weights model file (`gemma-4-E2B-it.litertlm`, Apache 2.0) directly from `huggingface.co` to local app storage. Once downloaded, all inference runs fully offline on-device.
2. **Gemini Nano via Android AICore:** Runs locally via Google's Android AICore / ML Kit GenAI Prompt API on supported devices; your document content is never sent to developer servers.
3. **Release Update Check (Desktop & Direct GitHub APK builds only):** Checks `api.github.com` for new releases. Builds distributed via **Google Play Store** disable out-of-store APK updates completely and rely solely on Google Play updates.
4. **User-Configured AI Endpoints:** If you explicitly configure a custom local/private AI endpoint in Settings, prompts are sent only to the endpoint you configured.

### 4. AI Content Safety & In-App Reporting
- AI features are designed for document drafting, Vietnamese spellchecking, OCR cleanup, and spreadsheet automation.
- Android includes an on-device prompt safety filter and an in-app **Report Inappropriate AI Content** control so users can flag problematic outputs without sharing private documents.

### 5. Permissions & User Data Deletion
- The app uses Android's Storage Access Framework (SAF) to access only user-selected files and never requests broad storage permissions (`MANAGE_EXTERNAL_STORAGE`).
- Because all app data is stored locally on your device, you can delete downloaded AI models inside App Settings or erase all app data at any time via Android System Settings or by uninstalling the app.

### 6. Contact
For privacy, AI safety, or licensing inquiries, see [LICENSE](./LICENSE) or contact **Nguyễn Hiệp** via Facebook ([Nguyễn Hiệp](https://www.facebook.com/SuperVjpProMaxUltraPlusHighQualityVN)), Zalo ([`0369889558`](https://zalo.me/0369889558)), or [GitHub Issues](https://github.com/hocsinhchuyentoank14-lang/sieu-cap-office-ai-releases/issues).
