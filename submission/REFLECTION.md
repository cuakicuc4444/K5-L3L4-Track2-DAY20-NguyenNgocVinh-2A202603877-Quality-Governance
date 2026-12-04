# Phản tư kỹ thuật

| Nội dung | Ghi nhận |
|---|---|
| Một quyết định kỹ thuật đã đổi sau phép kiểm. Ghi tên phép kiểm và thay đổi. | Baseline cho thấy cộng trực tiếp các lần nhận làm `O-1042` thành 480.000 VND. Ở CP2, chuyển sang nhóm theo `(order_id, source_seq)`, giữ lần nhận sớm nhất khi payload trùng và cách ly cả nhóm khi payload khác. Ca `test_replay_keeps_one_row` kiểm tra số tiền sau khử trùng là 240.000 VND. |
| Một giới hạn còn lại và tình huống ảnh hưởng đến kết quả. | Detector dựa vào định dạng email, điện thoại và CCCD. Ghi chú tự do có thể chứa họ tên hoặc địa chỉ nằm ngoài ba mẫu, nên kết quả trên fixture công khai chỉ phản ánh các định dạng đã kiểm. |
| Mức dùng AI theo RULES, công cụ và phần đã dùng nếu có, cùng cách tự kiểm. | Dùng Codex để sinh và sửa mã SQL, Python, YAML và workflow cho CP1–CP5, đồng thời hỗ trợ soạn báo cáo và phản tư CP6. Tôi tự chạy các lệnh kiểm tra trong PowerShell từ CP2 trở đi và sinh bằng chứng CP6. Riêng CP1, Codex đã chạy bộ kiểm tra công khai và báo 13/13 test đạt. Báo cáo đối chiếu số liệu, ID và quyết định với các tệp do lab sinh trong `results/`. |
