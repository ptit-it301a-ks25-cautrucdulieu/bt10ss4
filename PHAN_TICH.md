# Phân tích và thiết kế: định dạng số tiền trên biên lai chuyển tiền MoMo

Sinh viên thực hiện: **Đỗ Hoàng Sơn**  
Mã sinh viên: **PTIT-HCM-066**  
Môn học: **[IT301A-KS25] Cấu trúc dữ liệu & giải thuật**  
Buổi học: **Buổi 4 (Session 03 - Đệ quy / Bài 10)**  

---

## 1. Input / Output

| Hàm | Đầu vào (kiểu dữ liệu) | Trả về khi hợp lệ | Trả về trong các bẫy |
|---|---|---|---|
| `format_money(amount)` | `amount` (`int`): số tiền nguyên (dương, 0 hoặc âm) | `str`: chuỗi số có dấu `"."` ngăn cách mỗi nhóm 3 chữ số từ phải sang (ví dụ `1234567` $\rightarrow$ `"1.234.567"`, `45000` $\rightarrow$ `"45.000"`) | - **Bẫy 1 (dưới 1.000):** `0` $\rightarrow$ `"0"`, `950` $\rightarrow$ `"950"` (không có dấu chấm)<br>- **Bẫy 2 (chữ số 0 ở đầu nhóm):** `1005` $\rightarrow$ `"1.005"`, `1000005` $\rightarrow$ `"1.000.005"`<br>- **Bẫy 3 (số âm):** `-1500000` $\rightarrow$ `"-1.500.000"`, `-999` $\rightarrow$ `"-999"` (không chen dấu chấm sau `-`)<br>- **Bẫy 4 (số rất lớn):** `2500000000` $\rightarrow$ `"2.500.000.000"` |
| `receipt_line(name, amount)` | `name` (`str`): tên người nhận<br>`amount` (`int`): số tiền nguyên | `str`: `"Chuyển tiền cho <tên đã chuẩn hóa>: <số tiền đã định dạng>đ"` | - Tên thừa khoảng trắng đầu/cuối/giữa: `"  Nguyễn   Văn An "` $\rightarrow$ `"Chuyển tiền cho Nguyễn Văn An: 1.005.000đ"`<br>- **Bẫy 5 (tên trống / chỉ gồm dấu cách):** `"   "` $\rightarrow$ `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` |

---

## 2. Ba câu hỏi kiểm tra cho `format_money`

Sau khi tách trường hợp số âm (`amount < 0` trả về `"-"` + `format_money(-amount)`), xét hàm đệ quy trên miền số nguyên không âm:
1. **Trường hợp cơ sở trả đúng chưa?**  
   Với `amount < 1000` (`0 <= amount <= 999`), hàm trả về `str(amount)`. Mọi số từ 1 đến 3 chữ số đều không cần dấu chấm ngăn cách nên cơ sở hoàn toàn đúng.
2. **Phần ghép từ kết quả nhỏ hơn ra sao?**  
   Với `amount >= 1000`, phần đầu `prefix_text = format_money(amount // 1000)` đã có dấu chấm đúng quy tắc, nối với `"."` và 3 chữ số cuối được đệm đủ 3 ký tự bằng `.zfill(3)`: `prefix_text + "." + str(amount % 1000).zfill(3)`. Nhờ đệm đủ 3 chữ số (`0` ở đầu được giữ nguyên), kết quả ghép chính xác tuyệt đối.
3. **Mỗi lần gọi có tiến về trường hợp cơ sở không?**  
   Mỗi lần đệ quy tham số mới là `amount // 1000`, giảm đi 1000 lần (bớt 3 chữ số bên phải). Giá trị luôn tiến nghiêm ngặt về miền `< 1000`, chắc chắn chạm trường hợp cơ sở.

---

## 3. Chạy tay `format_money(1005000)`

| Lời gọi | `amount` | Phần đầu (`amount // 1000`) | Ba chữ số cuối (`amount % 1000`) | Đệm đủ 3 chữ số (`.zfill(3)`) | Trả về khi quay lên |
|:---:|:---:|:---:|:---:|:---:|:---:|
| 1 | `1005000` | `1005` | `0` | `"000"` | `"1.005" + "." + "000" = "1.005.000"` |
| 2 | `1005` | `1` | `5` | `"005"` | `"1" + "." + "005" = "1.005"` |
| 3 (Cơ sở) | `1` | *(dừng, `< 1000`)* | - | - | `"1"` |

- **Bước làm cách viết nhanh ra `"1.5.0"`:**  
  Nếu lập trình viên chỉ nối trực tiếp `str(amount % 1000)` mà **quên đệm chữ số `0` ở đầu** (không dùng `.zfill(3)`), khi `1005 % 1000 = 5` sẽ biến thành `"5"` thay vì `"005"`, và `1005000 % 1000 = 0` biến thành `"0"` thay vì `"000"`. Kết quả ghép ở tầng 2 là `"1.5"`, ghép tiếp ở tầng 1 thành `"1.5.0"`.

---

## 4. Xử lý số âm ở đâu

- **Vị trí xử lý:** Xử lý **trước khi đệ quy** ở ngay đầu hàm:
  ```python
  if amount < 0:
      return "-" + format_money(-amount)
  ```
- **Vì sao:**
  1. Trong Python, phép chia lấy phần nguyên `//` và chia dư `%` trên số âm làm tròn về âm vô cực (ví dụ `-1500 // 1000 == -2`, `-1500 % 1000 == 500`), làm sai hoàn toàn logic tách nhóm 3 chữ số dương.
  2. Nếu không tách dấu `-` ra trước, với số có nhóm đầu đúng 3 chữ số âm hoặc khi nối chuỗi có thể khiến dấu chấm chèn nhầm giữa dấu `-` và chữ số (hoặc chuỗi `"-1"` bị tách thành `"-.999"`). Chuyển về số dương `-amount` rồi đệ quy giúp toàn bộ phần đệ quy bên dưới đồng nhất chỉ làm việc với số không âm.

---

## 5. Số lời gọi với số có d chữ số; và so sánh với cách thao tác chuỗi

- **Số lời gọi đệ quy cho số có `d` chữ số:**  
  Mỗi bước đệ quy chia nguyên cho `1000` tức là cắt đi đúng **3 chữ số** ở cuối.  
  Do đó, số lời gọi đệ quy là $\lceil d / 3 \rceil$ (khoảng $d/3$ tầng).
- **Có cần lo `RecursionError` không?**  
  **Không.** Giới hạn đệ quy mặc định của Python là 1.000 tầng. Để chạm ngưỡng `RecursionError`, số tiền phải có tới $1000 \times 3 = 3.000$ chữ số (tức $10^{3000}$), hoàn toàn vượt xa mọi giao dịch tài chính thực tế (hàng tỷ đồng cũng chỉ có 10–15 chữ số, tương đương 4–5 lời gọi đệ quy).
- **So sánh với cách chuyển sang `str(amount)` rồi chèn dấu chấm từ phải sang:**  
  - *Có cần đệ quy không?* **Không**, có thể duyệt chỉ mục chuỗi bằng vòng lặp (hoặc cắt lát chuỗi theo bước 3 ký tự).
  - *Ưu điểm của cách `str(amount)`:* Không tốn khung ngăn xếp đệ quy (có thể dùng vòng lặp $O(1)$ stack), dễ hình dung theo góc độ thao tác ký tự.
  - *Nhược điểm so với cách chia cho 1000:* Phải tự xử lý căn chỉnh vị trí dấu `-` ở đầu chuỗi, tính toán chỉ số từ phải sang trái dễ nhầm ở biên độ dài chia hết cho 3 (tránh chèn dấu chấm dư ở đầu chuỗi như `".123.456"`), và thường cần vòng lặp hoặc tạo nhiều lát cắt chuỗi trung gian.

---

## 6. Bộ dữ liệu thử nghiệm (phủ đủ 5 bẫy)

| Đầu vào | Mục tiêu kiểm tra (Bẫy) | Kết quả mong đợi (tính tay) | Kết quả chạy thật (`dinh_dang_tien.py`) |
|---|---|---|---|
| `format_money(0)` | Bẫy 1 (số dưới 1.000) | `"0"` | `"0"` (Đạt) |
| `format_money(950)` | Bẫy 1 (số dưới 1.000) | `"950"` | `"950"` (Đạt) |
| `format_money(1005)` | Bẫy 2 (nhóm có số 0 ở đầu) | `"1.005"` | `"1.005"` (Đạt) |
| `format_money(1000005)` | Bẫy 2 (nhiều nhóm có số 0 ở đầu) | `"1.000.005"` | `"1.000.005"` (Đạt) |
| `format_money(-1500000)` | Bẫy 3 (số âm nhiều nhóm) | `"-1.500.000"` | `"-1.500.000"` (Đạt) |
| `format_money(-999)` | Bẫy 3 (số âm nhỏ hơn 1.000) | `"-999"` | `"-999"` (Đạt) |
| `format_money(2500000000)` | Bẫy 4 (số rất lớn hàng tỷ) | `"2.500.000.000"` | `"2.500.000.000"` (Đạt) |
| `receipt_line("   ", 20000)` | Bẫy 5 (tên chỉ gồm dấu cách) | `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` | `"Chuyển tiền cho Không rõ người nhận: 20.000đ"` (Đạt) |

---

## 7. Độ phức tạp

- **Theo số chữ số `d`:**
  - Số lần gọi đệ quy là $\lceil d / 3 \rceil = O(d)$. Ở tầng quay lên, phép nối chuỗi cộng dồn qua khoảng $d/3$ đoạn có tổng độ dài tối đa $O(d)$. Với giao dịch thực tế hoặc xét số phép chia, số tầng đệ quy là **$O(d)$** (tổng chi phí xử lý ký tự nếu cộng dồn là $O(d^2)$ trên lý thuyết chuỗi bất biến, nhưng vì $d$ rất nhỏ và thực tế thường xét số bước đệ quy nên ghi $O(d)$).
  - Bộ nhớ phụ (Call Stack): **$O(d)$**.
- **Theo giá trị `n` của số tiền:**
  - Số chữ số của số nguyên `n` trong hệ thập phân liên hệ với `n` theo công thức $d = \lfloor \log_{10} n \rfloor + 1$.
  - Do đó, khi biểu diễn theo giá trị `n`, độ phức tạp thời gian (số bước đệ quy) là **$O(\log n)$**.
- **Vì sao hai cách ghi đều đúng?**  
  Vì `d` và `log(n)` thực chất đại diện cho **cùng một đại lượng** (số lượng chữ số của đầu vào tăng theo logarit của giá trị `n`, tức $d = \Theta(\log n)$). Trong lý thuyết độ phức tạp thuật toán trên số nguyên lớn, kích thước đầu vào chính là số chữ số $d$ (hay số bit $\log_2 n$), nên viết $O(d)$ theo chiều dài biểu diễn hay $O(\log n)$ theo giá trị số đều tương đương và chính xác như nhau.
