# Báo cáo công bố orders

## R1 · Chất lượng và đối soát

Trên dữ liệu tích hợp, từng chiều có bao nhiêu đơn vị lỗi và action nào được áp dụng? Rule nào dùng `WARN` thay cho `HOLD`, và điều gì xảy ra nếu đổi mức? Vì sao Gold so theo nhóm? Dẫn chênh lệch O-1042.

Nguồn số liệu: `results/quality.json` (khóa `integration`), `results/integration.json`, `results/gate.json` (`hold.order_diffs`).

Trong lô tích hợp, Q01 có 32/4.054 đơn vị lỗi và Q02 có 8/2.000, cả hai trả `HOLD`. Q03 có 9/4.252 và Q04 có 27/4.252 lần nhận lỗi, cả hai trả `QUARANTINE`. Q05 có 162/4.090 khóa trùng và trả `WARN`, còn Q06 có 60/4.252 lần nhận vi phạm nhưng vẫn `PASS` vì tỷ lệ đạt 98,59% cao hơn ngưỡng 95%, đồng thời lô ghi cảnh báo độ trễ. Nếu đổi hành động khi thất bại của Q05 sang `HOLD`, khóa trùng đủ để chặn lô ngay cả khi Silver xử lý được replay. Gold so số hàng và tổng tiền theo cutoff, ngày, vùng và tiền tệ để chênh lệch giữa các nhóm không bù trừ cho nhau. Trong ca giữ Gold, đơn `O-1042` có 240.000 VND ở Silver và 480.000 VND ở bản ứng viên, nên con trỏ giữ ở `gold-prev`.

## R2 · Nguồn đối chứng

Chỉ ra một đơn cụ thể bị Q01 bắt nhưng qua Q04. Vì sao validity chưa đủ để bảo đảm accuracy và hệ thật cần nguồn đối chứng gì?

Nguồn số liệu: `results/quarantine.jsonl` (dòng `rule_id` = `Q01`), `data/integration/order_events.jsonl` (đọc dòng theo `raw_ref`), `data/integration/payments_ledger.csv`.

Q01 cách ly lần nhận `orders:0:816` của đơn `O-00141`, trỏ đến dòng 817 trong `order_events.jsonl`. Tại `source_seq = 2`, sự kiện ghi 261.500 VND và trạng thái `paid`, trong khi sổ thanh toán ghi 261.000 VND, lệch 500 VND. Số tiền là số nguyên không âm và trạng thái nằm trong miền hợp lệ nên hàng qua Q04, còn Q01 bắt được chênh lệch khi nối theo mã đơn và số thứ tự nguồn. Trong hệ thống thực tế, nguồn đối chứng cần là sổ giao dịch có thẩm quyền, chẳng hạn sổ thanh toán đối chiếu từ hệ thống kế toán hoặc cổng thanh toán, với khóa và phiên bản có thể truy vết.

## R3 · Hợp đồng và RACI

Giải thích ba kết quả bằng reason trong JUnit. Đề xuất version, thời gian giữ song song hai cột và người duyệt khi đổi `status` sang `order_status`. Ghi một dòng RACI từ ownership, có đúng một A. Nếu làm S2, đối chiếu với datacontract-cli.

Nguồn số liệu: `results/ci/results.xml`, `results/ci/summary.json`, `contracts/ownership.yaml`.

`minor_rename` bị chặn với `BREAKING_REQUIRES_MAJOR` vì xóa `status` làm hỏng consumer đang đọc cột đó. `major_unapproved` bị chặn với `MISSING_CONSUMER_APPROVAL`, còn `major_approved` đạt `MIGRATION_VERIFIED` sau khi phê duyệt khớp SHA-256, migration hợp lệ và fixture đạt. Đề xuất thêm `order_status` dạng optional ở bản 1.5.0, giữ hai cột song song 30 ngày và chỉ bỏ `status` ở 2.0.0 sau khi cả ba consumer xác nhận chuyển đổi. Phê duyệt của `revenue_dashboard`, `cancel_training_set` và `orders_agent` phải gắn với đúng phiên bản và SHA-256 của ứng viên.

**RACI** · A = `orders_owner` · R = `orders_steward`, `platform_custodian` · C = `privacy_officer` và ba consumer · I = chưa chỉ định trong ownership.

## R4 · Lineage và độ phủ

Nêu run ID thật của `normalize_orders` và đường tới `serving.orders_agent/order_status`. Coverage 2/3 cho phép kết luận gì về view và cần sự kiện nào để xác nhận?

Nguồn số liệu: `results/lineage/deck/events.jsonl`, `results/lineage/deck/impact.json`, `results/lineage/full/impact.json`.

Run ID của `normalize_orders` trong ca deck là `7924f02e-8cad-5692-bb04-7b3993fccb16`. Đường tới view đi từ `source.orders/status` qua `bronze.order_events/after.status` và `silver.orders/status`, rồi tới `serving.orders_agent/order_status`. Với độ phủ 2/3, tác động từ Bronze tới view đã được xác nhận, còn từ nguồn tới view là `POSSIBLE_IMPACT` vì thiếu cạnh từ nguồn vào Bronze. Ca full bổ sung sự kiện `COMPLETE` của `ingest_orders` sau `START`, với facet lineage ghi cạnh đó, nên độ phủ đạt 3/3 và tác động từ nguồn trở thành `CONFIRMED_IMPACT`.

## R5 · Quyền đọc và lưu giữ

Đối chiếu một allow và một deny theo request ID. Nêu một ca detector báo nhầm hoặc bỏ sót, hoặc ghi rõ kết quả quan sát nếu không có lỗi. Nhãn hợp đồng bảo vệ gì khi detector bỏ sót? Dựa trên Luật 91/2025/QH15 và Nghị định 356/2025/NĐ-CP, trường nào cần bảo vệ, view đáp ứng đến đâu và đề xuất giữ quarantine bao lâu? Dẫn điều khoản theo [LEGAL_NOTES](../docs/LEGAL_NOTES.md).

Nguồn số liệu: `results/audit.jsonl`, `results/access.json`, `results/pii.json` (`errors`), `docs/LEGAL_NOTES.md`.

`req-01` được phép đọc vùng NORTH với `ALLOW_REGION`, trả một hàng qua một truy vấn, còn `req-03` yêu cầu SOUTH từ agent NORTH nên nhận `REGION_DENIED` và thực hiện 0 truy vấn. Detector khớp đúng 78 span trên tập công khai, với 0 báo nhầm và 0 bỏ sót. Nhãn `restricted` vẫn áp dụng cho toàn bộ cột định danh khi detector bỏ sót một giá trị, còn view giới hạn cột và vùng, che email và thay các span nhận diện được trong ghi chú. Theo Điều 2 khoản 1 và 11 Luật 91/2025/QH15 và Điều 3 khoản 1, 7 và 11 Nghị định 356/2025/NĐ-CP, phạm vi cần bảo vệ gồm họ tên, điện thoại, số định danh, email và mã khách hàng khi có thể liên kết với cá nhân, kể cả khi email đã che vẫn hỗ trợ liên kết. Theo hướng áp dụng trong `LEGAL_NOTES.md` cho Điều 3 khoản 2–4 và Điều 14 khoản 1, 3 của Luật, đề xuất giữ quarantine tối đa 30 ngày phục vụ đối soát và phát lại, xóa sớm khi hoàn thành mục đích và ghi lý do cùng người phê duyệt nếu có ngoại lệ lưu giữ.
