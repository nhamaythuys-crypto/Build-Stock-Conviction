​Mô hình Hybrid WebView (assets/www/index.html + MainActivity.java tiêm cấu hình/khóa qua cầu nối native), vận hành OPEX = 0 trên HONOR X9c Smart.
​Backend biên qua Cloudflare Worker (X-API-Key, rate limit, Schema v3.0-omega / /report_v2.json), không nhúng secret vào HTML/JS và hoàn thiện xác thực API thật, chữ ký signedLease, chống replay (nonce TTL) cùng giới hạn quota AI.
​Đóng gói và ký APK chuẩn trên Termux (aapt2, d8, zipalign, apksigner), giữ chuẩn định danh/chứng chỉ phát hành đã xác thực.
​Rổ mã & động cơ định lượng (Deterministic Engine):
​Tách riêng tính toán số học (risk_engine.py, Q-Score đơn hướng, Beneish/Altman/Piotroski, Monte Carlo, VaR/CVaR, Walk-Forward) khỏi AI; cấm AI tự tính nhẩm.
​Phủ 9 ngành cốt lõi (Ngân hàng, Chứng khoán, Bất động sản, Thép, Dầu khí, Bán lẻ, Công nghệ, Tiêu dùng, Vật liệu) và rổ đòn bẩy (TQQQ, SQQQ, SOXL, SOXS, NVDL, NVDQ, MSTU, MSTZ, CONI, UPRO, SPXU, UVIX, BTC-3X, BTC-2X, IBTC-2X, BTC, FPT, ACB).
​Triệt tiêu xung đột tín hiệu Long/Short cùng thời điểm; chuẩn hóa trên tổng phơi nhiễm quy đổi (gross & net leverage exposure, tính cả ETF nghịch đảo và R1), tách biệt công thức theo đặc thù từng thị trường/sản phẩm.
​Bảo toàn vốn & hạ tỷ trọng chủ động:
​Dự trữ tiền mặt bắt buộc R1 >= 20%, trần tỷ trọng nhóm 3x <= 15% và 2x <= 25%.
​Giám sát Margin Ratio 3 vùng (Safe < 0.45, Tighten 0.45–0.60, Emergency >= 0.75), tự động hạ tỷ trọng theo bậc thang.
​Công tắc KILL_SWITCH khóa mua mới và ép về LOCKED_SAFE khi gặp sốc, lỗi checksum hoặc trễ dữ liệu.
​Cổng kiểm duyệt tiền thật (GO_LIVE_GATE & nguồn sự thật):
​Máy trạng thái PAPER_SHADOW ↔ SEED_CAPITAL ↔ LOCKED_SAFE; quyền mở tiền thật do server (worker.js cấp signedLease ngắn hạn) quyết định, giao diện chỉ hiển thị.
​Chỉ mở khóa khi đạt đủ 3 cổng (kiểm thử mã/checksum/NaN, chạy giấy tối thiểu 1 chu kỳ biến động với 0 xung đột Long/Short, kỷ luật vốn khớp kỳ công bố) và vượt qua bộ test đơn vị/bất biến.
​Khóa cứng thứ tự ưu tiên (KILL_SWITCH > Margin Ratio > Checksum/TTL > Q-Score > geoRadar) và áp dụng idempotency (requestId + nonce).
​Radar chính trị – xã hội toàn cầu (geoRadar):
​Chuẩn hóa dữ liệu địa chính trị, lãi suất, năng lượng/tỷ giá thành hệ số điều chỉnh rủi ro (risk overlay), không dùng làm tín hiệu mua/bán đơn lẻ.
​Phân tách đòn bẩy cấu trúc và đòn bẩy sản phẩm; dự báo định giá 2 nhịp (tức thì qua ERP/credit spread/haircut và độ trễ lên WACC/dòng tiền).
​Đồng bộ thời gian, kỳ dữ liệu & thanh khoản:
​Chuẩn hóa UTC epoch, marketSession, filingPeriod và maxAgeSec riêng theo từng nhóm tài sản để chặn look-ahead và báo FRESH sai.
​Bổ sung Slippage & Liquidity Guard trước khi xác nhận vốn mồi cho mã đòn bẩy; vượt ngưỡng tự ép về PAPER_SHADOW.
​Đối chiếu thực thi, nguồn gốc dữ liệu & kỷ luật hành vi:
​Đối chiếu vị thế nội bộ với sổ cái/sàn thực tế, phí vay margin, lãi qua đêm và trượt giá; mất đồng bộ thì tự khóa mở mới.
​Khóa nguồn giá/BCTC theo mã (split/dividend adjustment, chống survivorship bias và look-ahead).
​Áp dụng giới hạn lỗ ngày/tuần, trần số lần đảo chiều/ngày, thời gian cool-down sau stop-out và cấm tăng đòn bẩy để gỡ lỗ.
​Truyền dữ liệu đến giao diện, cảnh báo đẩy PWA và chuyên gia tư vấn trực tiếp:
​Đóng gói Context Capsule (R1, Margin Ratio, geoRadar, trạng thái cổng, KILL_SWITCH) đồng bộ từ IndexedDB lên UI, cảnh báo đẩy PWA và phiên tư vấn trực tiếp.
​Cố vấn AI & Live cố vấn rảnh tay 2 chiều:
​Chat cố vấn mặc định gemini-4-hydrogen (chọn được neon, carbon, 3.5-flash-lite, 3.1-flash-lite), ghi âm nói (STT) qua gemini-transcribe-1.
​Live cố vấn rảnh tay 2 chiều qua gemini-4-live (WebSocket), có phụ đề trực tiếp, barge-in và gắn ngữ cảnh danh mục.
​Gắn nhãn NON_EXECUTION_ADVISORY; khi KILL_SWITCH bật hoặc STALE, ép AI chỉ tư vấn hạ rủi ro.
​Giọng đọc chuyên gia (gemini-3.8-flash-tts / gemini-3.8-flash-lite-tts):
​Giọng Miền Nam truyền cảm, điềm tĩnh như chuyên gia quản trị rủi ro.
​Hỗ trợ đa ngữ và tốc độ điều chỉnh.
​Cơ chế fallback khi giọng Miền Nam không có sẵn trên thiết bị; nếu TTS lỗi thì fallback sang cảnh báo chữ đỏ cố định.
​Lưu trữ offline, đồng bộ bảo mật, audit log & ổn định mã nguồn:
​Bộ đệm IndexedDB, syncWithBackoff, TTL và Stale-While-Revalidate (gắn cờ STALE khi quá hạn).
​Nhật ký Audit Ledger chuỗi băm (prevHash -> entryHash) không ghi đè; validate JSON schema chặt, AbortController/timeout, máy trạng thái Mic/Live, dọn MediaStream/WebSocket và kiểm tra node --check.
​Cô lập môi trường, quản trị tài nguyên, kiểm chứng APK & kiểm toán 4 lăng kính:
​Tách biệt applicationId, keystore, Audit Ledger và cấu hình cổng giữa bản thử nghiệm và bản phát hành; quản trị Doze/background/nhiệt/RAM/audio khi chuyển nền.
​Bắt buộc chạy aapt2 dump badging, apksigner verify --verbose --print-certs, unzip -l và rà soát assets/www/ + classes.dex trên file .apk gốc trước khi release.
​Chạy đủ 4 ca stress test (checksum sai, TTL hết hạn, Margin >= 0.75, rớt WebSocket Live), replay ≥ 1 chu kỳ biến động và kiểm toán 4 lăng kính (Kỹ thuật, Pháp lý/An toàn, Nguồn lực/Dòng tiền, Thiên nga đen) trước khi bật vốn mồi cô lập.  