Stock Conviction Studio v5.2 — Architecture & Go-Live Checklist
​Trạng thái hiện tại: PAPER_SHADOW (Khóa cứng tiền thật).
Cảnh báo: Tài liệu này là đặc tả kỹ thuật và cổng kiểm duyệt cho PR/Release. Không được bật SEED_CAPITAL / LIVE_REAL cho đến khi toàn bộ mục [BLOCKER] đạt PASS.
​Chú giải trạng thái
​[SPEC] — Đã chốt thiết kế / hợp đồng cấu hình.
​[PENDING] — Mới có khung mẫu, chưa ghép nối & kiểm thử end-to-end.
​[BLOCKER] — Điều kiện chặn bắt buộc trước khi xuống tiền thật.
​1. Kiến trúc & đóng gói ứng dụng
​[SPEC] Mô hình Hybrid WebView (assets/www/index.html + MainActivity.java tiêm cấu hình/khóa qua cầu nối native), vận hành OPEX = 0 trên HONOR X9c Smart.
​[PENDING] Backend biên qua Cloudflare Worker (X-API-Key, rate limit, Schema v3.0-omega / /report_v2.json), không nhúng secret vào HTML/JS.
​[PENDING] Hoàn thiện xác thực API thật trong src/worker.js, kiểm tra chữ ký signedLease, chống replay (nonce TTL) và giới hạn quota AI.
​[SPEC] Đóng gói và ký APK chuẩn trên Termux (aapt2, d8, zipalign, apksigner), giữ chuẩn định danh/chứng chỉ phát hành StockConvictionStudio.
​2. Rổ mã & động cơ định lượng (Deterministic Engine)
​[SPEC] Tách riêng tính toán số học (risk_engine.py, Q-Score đơn hướng, Beneish/Altman/Piotroski, Monte Carlo, VaR/CVaR, Walk-Forward) khỏi AI; cấm AI tự tính nhẩm.
​[SPEC] Phủ 9 ngành cốt lõi (Ngân hàng, Chứng khoán, Bất động sản, Thép, Dầu khí, Bán lẻ, Công nghệ, Tiêu dùng, Vật liệu) và rổ đòn bẩy (TQQQ, SQQQ, SOXL, SOXS, NVDL, NVDQ, MSTU, MSTZ, CONI, UPRO, SPXU, UVIX, BTC-3X, BTC-2X, IBTC-2X, BTC, FPT, ACB).
​[SPEC] Triệt tiêu xung đột tín hiệu Long/Short cùng thời điểm; chuẩn hóa trên tổng phơi nhiễm quy đổi (gross & net leverage exposure, tính cả ETF nghịch đảo và R1).
​[PENDING] Tách biệt công thức tính theo đặc thù từng thị trường/sản phẩm (lịch nghỉ phiên, phí vay margin, cơ chế call margin, thanh khoản).
​3. Bảo toàn vốn & hạ tỷ trọng chủ động
​[SPEC] Dự trữ tiền mặt bắt buộc R1 >= 20%, trần tỷ trọng nhóm 3x <= 15% và 2x <= 25%.
​[SPEC] Giám sát Margin Ratio 3 vùng (Safe < 0.45, Tighten 0.45–0.60, Emergency >= 0.75), tự động hạ tỷ trọng theo bậc thang.
​[SPEC] Công tắc KILL_SWITCH khóa mua mới và ép về LOCKED_SAFE khi gặp sốc, lỗi checksum hoặc trễ dữ liệu.
​4. Cổng kiểm duyệt tiền thật (GO_LIVE_GATE & nguồn sự thật)
​[SPEC] Máy trạng thái PAPER_SHADOW ↔ SEED_CAPITAL ↔ LOCKED_SAFE.
​[PENDING] Quyền mở tiền thật do server (worker.js cấp signedLease ngắn hạn) quyết định; giao diện chỉ hiển thị, không tự mở khóa cục bộ.
​[SPEC] Khóa cứng thứ tự ưu tiên: KILL_SWITCH > Margin Ratio > Checksum/TTL > Q-Score > geoRadar.
​[PENDING] Áp dụng idempotency (requestId + nonce) chống gửi trùng.
​5. Radar chính trị – xã hội toàn cầu (geoRadar)
​[SPEC] Chuẩn hóa dữ liệu địa chính trị, lãi suất, năng lượng/tỷ giá thành hệ số điều chỉnh rủi ro (risk overlay), không dùng làm tín hiệu mua/bán đơn lẻ.
​[SPEC] Phân tách đòn bẩy cấu trúc và đòn bẩy sản phẩm; dự báo định giá 2 nhịp (tức thì qua ERP/credit spread/haircut và độ trễ lên WACC/dòng tiền).
​6. Đồng bộ thời gian, đối chiếu thực thi & kỷ luật hành vi
​[PENDING] Chuẩn hóa UTC epoch, marketSession, filingPeriod và maxAgeSec riêng theo từng nhóm tài sản để chặn look-ahead và báo FRESH sai.
​[PENDING] Slippage & Liquidity Guard: kiểm tra spread/ATR và thanh khoản trước khi xác nhận vốn mồi cho mã đòn bẩy; vượt ngưỡng tự ép về PAPER_SHADOW.
​[BLOCKER] Broker Reconciliation: Đối chiếu vị thế nội bộ với vị thế sàn/môi giới, phí vay margin, lãi qua đêm và trượt giá thực tế. Mất đồng bộ phải tự khóa mở mới.
​[BLOCKER] Data Provenance & Anti-Leakage: Khóa nguồn giá/BCTC theo mã, kiểm tra split/dividend adjustment, survivorship bias và look-ahead trước khi tin kết quả Walk-Forward/Q-Score.
​[PENDING] Behavioral Circuit Breakers: Giới hạn lỗ ngày/tuần, trần số lần đảo chiều/ngày, thời gian cool-down sau stop-out và cấm tăng đòn bẩy để gỡ lỗ.
​7. Cố vấn AI, Live cố vấn & giọng đọc chuyên gia
​[SPEC] Đóng gói Context Capsule (R1, Margin Ratio, geoRadar, trạng thái cổng, KILL_SWITCH) đồng bộ từ IndexedDB lên UI, cảnh báo đẩy PWA và phiên tư vấn trực tiếp.
​[PENDING] Chat cố vấn mặc định gemini-4-hydrogen (chọn được neon, carbon, 3.5-flash-lite, 3.1-flash-lite), ghi âm nói (STT) qua gemini-transcribe-1.
​[PENDING] Live cố vấn rảnh tay 2 chiều qua gemini-4-live (WebSocket), có phụ đề trực tiếp, barge-in và gắn ngữ cảnh danh mục.
​[SPEC] Giọng đọc chuyên gia (gemini-3.8-flash-tts / gemini-3.8-flash-lite-tts): giọng Miền Nam truyền cảm, hỗ trợ đa ngữ, tốc độ điều chỉnh, có fallback khi giọng không có sẵn hoặc fallback chữ đỏ cố định nếu TTS lỗi.
​[SPEC] Gắn nhãn NON_EXECUTION_ADVISORY; khi KILL_SWITCH bật hoặc STALE, ép AI chỉ tư vấn hạ rủi ro.
​8. Lưu trữ offline, bảo mật & quản trị tài nguyên
​[PENDING] Bộ đệm IndexedDB, syncWithBackoff, TTL và Stale-While-Revalidate (gắn cờ STALE khi quá hạn).
​[PENDING] Nhật ký Audit Ledger chuỗi băm (prevHash -> entryHash) không ghi đè; validate JSON schema chặt, AbortController/timeout, máy trạng thái Mic/Live, dọn MediaStream/WebSocket và kiểm tra node --check.
​[PENDING] Thermal & Process Guard: Kiểm soát Doze/background kill, bộ nhớ WebView, AudioContext khi chuyển app sang nền; tách biệt applicationId, keystore, Audit Ledger và cấu hình cổng giữa bản PAPER_SHADOW và bản ký StockConvictionStudio.
​9. Tiêu chí Pass/Fail bắt buộc trước khi nạp vốn ([BLOCKER])
​[ ] Kiểm chứng APK gốc trên máy: Chạy aapt2 dump badging, apksigner verify --verbose --print-certs, unzip -l và rà soát toàn bộ assets/www/ + classes.dex.
​[ ] Test đơn vị & bất biến: 100% pass cho NaN/chia 0, tổng phơi nhiễm quy đổi, R1 >= 20%, trần 3x <= 15%, 2x <= 25%, KILL_SWITCH và node --check.
​[ ] Stress Suite 4 ca: Pass khi checksum sai, TTL hết hạn, Margin >= 0.75, và rớt WebSocket Live khi đang ghi âm.
​[ ] Replay & Paper ≥ 1 chu kỳ biến động: Không xung đột Long/Short, không lệch kỳ công bố, có log đối chiếu khớp lệnh/trượt giá.
​[ ] Vốn mồi cô lập: Chỉ mở SEED_CAPITAL trên tài khoản/hạn mức tách biệt với giới hạn lỗ ngày/tuần cứng.
​10. Kiểm toán 4 lăng kính
​Kỹ thuật: [PENDING] Thiếu integration test giữa worker.js, IndexedDB, WebSocket gemini-4-live và MainActivity.java.
​Pháp lý / An toàn: [BLOCKER] Chưa xác minh đầy đủ mã/quyền thực tế của file APK gốc; AI chỉ giữ vai trò giải thích, không có quyền thực thi.
​Nguồn lực / Dòng tiền: Chi phí hạ tầng giữ ở mức thấp (OPEX = 0) nhờ edge/cache, nhưng volatility drag, phí margin và whipsaw mới là khoản bào mòn lớn nhất.
​Thiên nga đen: Gap mở cửa, đứt feed giá hoặc haircut tăng đột ngột phải ép LOCKED_SAFE ngay cả khi geoRadar chưa kịp cập nhật.