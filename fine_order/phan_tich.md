1. Điều kiện i < len(orders) - 1 trên danh sách 4 đơn (today)
Với danh sách today có 4 phần tử (len(orders) == 4), biểu thức len(orders) - 1 có giá trị là 3.

Biến i chỉ đi qua các giá trị 0, 1, 2 và dừng lại khi i == 3.

Đơn ở chỉ số 3 ({"code": "DH1004", "status": "Đang giao"} — đơn cuối cùng) không bao giờ được xét.

2. Chạy tay lần tra DH0903 trên danh sách week
Danh sách week gồm 3 đơn: orders[0] là DH0901 (Đã giao), orders[1] là DH0902 (Đã hủy), và orders[2] là DH0903 (Đang giao). Điều kiện lặp ban đầu là i < len(week) - 1 (tức i < 2).

Lượt 1: Xét orders[0] (DH0901, Đã giao), không khớp DH0903, tăng i lên 1, checked thành 1.

Lượt 2: Xét orders[1] (DH0902, Đã hủy), gặp continue nên quay lại đầu vòng lặp; i vẫn là 1, checked vẫn là 1.

Lượt 3: Tiếp tục xét orders[1] (DH0902, Đã hủy), lại gặp continue; i vẫn là 1, checked vẫn là 1.

Lượt 4: Vẫn xét orders[1] (DH0902, Đã hủy), gặp continue; i vẫn là 1, checked vẫn là 1.

Từ lượt thứ 2 trở đi, giá trị của i không còn thay đổi (luôn bằng 1). Vòng lặp không bao giờ dừng vì i giữ nguyên giá trị 1, khiến điều kiện 1 < 2 luôn đúng và biến điều khiển không tiến tới điều kiện kết thúc.

3. Dòng lệnh làm bỏ qua i += 1 và cách viết lại phần thân vòng lặp
Lệnh continue bên trong nhánh if orders[i]["status"] == "Đã hủy": làm bỏ qua lệnh i += 1 ở cuối vòng lặp.
4. Đơn đã hủy có được cộng vào checked trong mã hiện tại không?
Không. Trong mã hiện tại, continue chạy trước checked += 1, nên các đơn có trạng thái "Đã hủy" bị bỏ qua trước khi biến checked được tăng lên.
5. Tra mã DH0902 (đơn đã hủy) phải trả về gì? Vì sao không trả về vị trí 1?Phải trả về (None, 3) 
vì mã DH0902 thuộc đơn đã hủy nên coi như không tìm thấy, sau khi đã xét cả 3 đơn trong danh sách week.Không được trả về vị trí 1 vì quy tắc nghiệp vụ quy định đơn có trạng thái "Đã hủy" coi như không có.
6. Số đơn đã xét (checked) trong trường hợp tốt nhất và xấu nhất ($n$ đơn)
Trường hợp tốt nhất: 1 đơn (khi đơn đầu tiên ở vị trí 0 khớp code và không bị hủy; nếu danh sách rỗng thì là 0).
Trường hợp xấu nhất: n đơn, xảy ra khi đơn cần tìm ở vị trí cuối cùng hoặc không có trong danh sách, buộc phải duyệt hết toàn bộ danh sách.
7. Ba bộ dữ liệu thử và kết quả mong đợi
Mã có: orders = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã giao"}], code = "DH1002" -> Kết quả mong đợi: (1, 2).Mã không có: orders = [{"code": "DH1001", "status": "Đang giao"}, {"code": "DH1002", "status": "Đã hủy"}], code = "DH1002" -> Kết quả mong đợi: (None, 2).Danh sách rỗng: orders = [], code = "DH1001" -> Kết quả mong đợi: (None, 0).