# PHÂN TÍCH CHI TIẾT CÁCH LÀM BÀI & CÁCH TRÌNH BÀY CHUẨN — XÁC SUẤT THỐNG KÊ VÀ ỨNG DỤNG (COMP1501)

Tài liệu này được tổng hợp và phân tích toàn diện từ **102 ảnh bài học/bài mẫu** và **8 buổi ghi hình ôn tập (Buổi 1 – Buổi 8)** trong thư mục học phần **Xác suất Thống kê và Ứng dụng (COMP1501)** (giảng viên Lê Văn Đạt, ôn tập tháng 11–12/2026). Mọi ký hiệu, khung trình bày, sơ đồ tư duy và bài mẫu đều bám sát tuyệt đối yêu cầu chấm điểm của môn học.

---

## 0. BẢN ĐỒ CẤU TRÚC ĐỀ THI & CHIẾN LƯỢC PHÂN LOẠI NHANH

Theo tổng kết của giảng viên ở Buổi 7 và Buổi 8, cấu trúc kiến thức đi thi gồm **4 trụ cột**:

| Khối kiến thức | Nội dung trọng tâm | Vai trò / Điểm số điển hình |
| :--- | :--- | :--- |
| **1. Lý thuyết & Sơ đồ** (Buổi 7) | Sơ đồ 1, Sơ đồ 2A, Sơ đồ 2B; Phân biệt Định tính/Định lượng, Rời rạc/Liên tục; Giải thích biểu đồ hình chuông | Câu 1 (thường yêu cầu vẽ lại Sơ đồ 2B hoặc giải thích ngắn 0,5đ / dài 2đ) |
| **2. Khối Xác suất** (Buổi 1–3) | Biến cố độc lập, Xác suất có điều kiện (rút không hoàn lại), Công thức XS đầy đủ & Định lý Bayes | **Trọng tâm lớn nhất (chiếm khoảng 5 – 7 điểm)** |
| **3. 7 Mô hình Phân phối XS** (Buổi 4–6) | Nhị thức, Xấp xỉ Nhị thức → Chuẩn, Chuẩn, Poisson, Mũ, Đều, Siêu bội (và Bernoulli) | Câu 2 / bài tập phân phối (1,5 – 2 điểm mỗi câu) |
| **4. Thống kê – Ước lượng** (Buổi 8) | Ước lượng khoảng tin cậy cho trung bình tổng thể $\mu$ (biết $\sigma$ và mở rộng chưa biết $\sigma$) | Câu 3 / Câu 4 (1 điểm) |

### Quy tắc "3 câu hỏi nhận diện dạng đề trong 15 giây"
1. **Có 2 hành động trở lên theo chuỗi?**
   - Hành động 1 **không ảnh hưởng** hành động 2, xác suất khác nhau giữa các đối tượng → **Biến cố độc lập (Buổi 1)**.
   - Có từ khóa **"lần lượt"**, **"không hoàn lại"** → **Xác suất có điều kiện (Buổi 2)**.
   - Có nhiều nhánh nguồn (vd: 3 cái hộp, 4 trạm radar $D_1 \dots D_4$) rồi mới xét kết quả $A_1/A_2$ → **Xác suất đầy đủ (chiều thuận)** & **Định lý Bayes (chiều nghịch) (Buổi 3)**.
   - Chỉ có **MỘT con số xác suất $p$ duy nhất** lặp lại độc lập trong $n$ lượt thử → **Phân phối Nhị thức (Buổi 4)**; nếu $n$ lớn và $np \ge 5, n(1-p) \ge 5$ → **Xấp xỉ bằng Phân phối Chuẩn (Buổi 5)**.
2. **Đề cho số lần trung bình trong một đơn vị thời gian/không gian?**
   - Hỏi **số lần** xảy ra → **Phân phối Poisson (Buổi 6)**.
   - Hỏi **khoảng thời gian** giữa 2 sự kiện liên tiếp → **Phân phối Mũ (Buổi 6)**.
3. **Đề cho tổng thể hữu hạn $N+M$, chọn đồng thời $n$ phần tử không hoàn lại?** → **Phân phối Siêu bội (Buổi 6)**.
4. **Đề cho $X \sim N(\mu, \sigma^2)$ hoặc $\mu, \sigma$?** → **Phân phối Chuẩn (Buổi 5)**.
5. **Đề cho mẫu cỡ $n$, trung bình mẫu $\bar{x}$, độ lệch chuẩn $\sigma$ và "độ tin cậy $1-\alpha$" yêu cầu "ước lượng trung bình"?** → **Ước lượng khoảng tin cậy (Buổi 8)**.

---

## PHẦN I: LÝ THUYẾT & 3 SƠ ĐỒ BẮT BUỘC THUỘC LÒNG (BUỔI 7)

Đề thi thực tế có thể hỏi trực tiếp: *"Em hãy trình bày Sơ đồ 2B theo các nội dung đã học"* (Câu 1 đề mẫu). Dưới đây là nội dung chuẩn xác 100% theo bài ghi trên lớp.

### 1. Sơ đồ 1: Phân loại Phép thử (Hành động)

```text
                        PHÉP THỬ (HÀNH ĐỘNG)
                       /                    \
            LOẠI TRỪ                          TUẦN TỰ (từ 2 hành động trở lên)
    (Chỉ 1 hành động, dùng                   /                                \
     sơ đồ Venn — vd bài              ĐỘC LẬP                                PHỤ THUỘC
     tiếng Pháp/tiếng Hàn)          (2 người đi săn,                        /         \
                                     2 đồng xu, 2 AI)       Quy tắc nhân tổng quát    CT XS đầy đủ &
                                          |                 (Sơ đồ cây thay đổi       Định lý Bayes
                                 Quy tắc nhân & cộng XS      mẫu số ở cột 2)          (Bài 3 cái hộp,
                                 (Biến cố tích / tổng)       - Mua máy chụp hình       4 trạm radar)
                                          |                    (có thể dùng Venn)      - Chiều thuận:
                                  PHÂN PHỐI NHỊ THỨC         - Mua vé số (lần lượt)      CT XS đầy đủ
                                  (3 người mua hàng)           → Biến cố tổng/tích     - Chiều nghịch:
                                          |                    → Hàm phân bố &           Định lý Bayes
                                 Viết hàm phân bố XS             vẽ biểu đồ
                                 & vẽ biểu đồ phân bố
```

### 2. Sơ đồ 2A: Phân loại Dữ liệu & Cách trình bày kiểm tra

```text
                              DATA (DỮ LIỆU)
                             /              \
            Định tính (Qualitative)     Định lượng (Quantitative)
           (Khai báo kiểu "string")          /              \
                                    Rời rạc (Discrete)    Liên tục (Continuous)
                                    (Khai báo x ∈ N)       (Khai báo x ∈ R)
```

#### Cách trình bày chuẩn khi đề yêu cầu phân loại dữ liệu (bắt buộc nêu phép thử):
1. **Phân biệt Định tính vs. Định lượng** — *Quy tắc phép chia*:
   - **Câu lý thuyết chuẩn**: *"Khi chúng ta thực hiện phép chia trên dữ liệu, nếu thương số không có ý nghĩa thì đó là dữ liệu định tính; nếu thương số có ý nghĩa thì đó là dữ liệu định lượng."*
   - **Ví dụ mẫu (Định tính)**: Số điện thoại của A là `2222`, của B là `1111`. Lấy `2222 ÷ 1111 = 2`, ta **không thể nói** SĐT của A gấp đôi SĐT của B $\Rightarrow$ SĐT là **dữ liệu định tính** (trong CNTT khai báo kiểu `string`). Tương tự với **số nhà** (`8888 ÷ 1111 = 8`), **mã số sinh viên**.
   - **Ví dụ mẫu (Định lượng)**: Điểm sinh viên A là `10đ`, sinh viên B là `5đ`. Lấy `10 ÷ 5 = 2`, ta **có thể nói** điểm của A gấp đôi điểm của B $\Rightarrow$ điểm là **dữ liệu định lượng**. Tương tự với **tiền mừng tuổi** (`2.000.000đ ÷ 1.000.000đ = 2`).
2. **Phân biệt Rời rạc vs. Liên tục** — *Quy tắc số thập phân*:
   - **Câu lý thuyết chuẩn**: *"Ta xem xét dữ liệu dưới dạng số thập phân. Nếu giá trị thập phân không có ý nghĩa thì đó là dữ liệu rời rạc ($x \in \mathbb{N}$); nếu giá trị thập phân có ý nghĩa thì đó là dữ liệu liên tục ($x \in \mathbb{R}$)."*
   - **Ví dụ mẫu (Rời rạc)**: Số sinh viên trong lớp là 50 SV — không thể nói lớp có `50,5` sinh viên $\Rightarrow$ **rời rạc**. Số sách trong thư viện HCMUE là 1200 cuốn — không thể nói `1200,3` cuốn $\Rightarrow$ **rời rạc**.
   - **Ví dụ mẫu (Liên tục)**: Nhiệt độ ngoài trời `30°C` có thể nói `30,5°C`; chiều dài cây thước `15 cm` có thể là `15,5 cm`; diện tích đất có thể là `329.395,57 km²` $\Rightarrow$ **liên tục**.

### 3. Sơ đồ 2B: Biến ngẫu nhiên $X$ & 7 Mô hình Phân phối Xác suất

```text
                           BIẾN NGẪU NHIÊN X
                          /                 \
          RỜI RẠC (X ∈ N)                     LIÊN TỤC (X ∈ R)
       /     |      |      \                  /       |        \
 Bernoulli  Nhị    Poisson  Siêu bội       Chuẩn     Mũ        Đều
  (N = 1)   thức   X~P(μ)  (lấy mẫu     X~N(μ,σ²)  (giả     (hình chữ
 (giới     X~Bin   x=0,1..  không hoàn   a < X < b  thuyết    nhật
  thiệu)   (n,p)   μ = σ²   lại, 2 loại)            Poisson)  a ≤ x ≤ b)
             |                              ^
             +--- Xấp xỉ khi n·p ≥ 5 -------+
                  và n(1-p) ≥ 5
                  (μ = np, σ² = np(1-p))
```

*(Khi vẽ Sơ đồ 2B vào bài thi, nhớ ghi kèm công thức hàm xác suất $f(x)$, kỳ vọng $\mu$, phương sai $\sigma^2$, điều kiện xấp xỉ $np \ge 5, n(1-p) \ge 5$ và vẽ phác 2 đồ thị minh họa: đồ thị chấm rời rạc bên trái và đường cong chuông liên tục bên phải).*

### 4. Câu hỏi lý thuyết ăn điểm về Biểu đồ hình chuông (Cân đối)
> **Đề hỏi**: *"Vì sao biểu đồ có hình cân đối (hình chuông) lại tốt trong việc tìm/xử lý dữ liệu?"*
- **Mức trả lời ngắn (0,5 điểm)**: *"Vì khi đó cả 3 giá trị **trung bình (Mean)**, **trung vị (Median)** và **mốt (Mode)** đều bằng nhau nên chúng bù đắp những ưu, khuyết điểm cho nhau."*
- **Mức trả lời dài (2 điểm)**: Phải viết câu trả lời ngắn ở trên **VÀ** liệt kê chi tiết ưu – khuyết điểm của từng đại lượng (Trung bình dễ bị ảnh hưởng bởi giá trị ngoại lai/quá lớn-quá nhỏ; Trung vị chống nhiễu ngoại lai tốt nhưng không dùng hết thông tin mọi điểm dữ liệu; Mode thể hiện giá trị xuất hiện nhiều nhất nhưng có thể không duy nhất hoặc nằm lệch). Khi phân phối lệch phải, ta có thứ tự từ trái sang phải: $\text{Mode} < \text{Median} < \text{Mean}$.

---

## PHẦN II: KHỐI XÁC SUẤT — TRỌNG TÂM 5–7 ĐIỂM (BUỔI 1, 2, 3)

Điểm chung sống còn của cả 3 buổi đầu là **cách trình bày có cấu trúc chặt chẽ**: Gọi biến cố thành phần → Vẽ sơ đồ cây → Liệt kê **Biến cố tích** (từng nhánh lá) → Liệt kê **Biến cố tổng** (gộp nhánh) → Kết luận theo mẫu **"Vậy khả năng / xác suất để ... là ...%"**.

---

### DẠNG 1: BIẾN CỐ ĐỘC LẬP (BUỔI 1)

#### 1. Dấu hiệu nhận biết
- Có từ 2 đối tượng/hệ thống hoạt động song song hoặc tuần tự nhưng **kết quả của đối tượng này không ảnh hưởng đến đối tượng kia** (vd: 2 người đi săn, 2 hệ thống AI cùng nhận diện khuôn mặt, 2 bộ lọc email spam độc lập A và B).

#### 2. Khung trình bày chuẩn ăn trọn điểm
- **Bước 1 — Gọi biến cố thành phần & khẳng định tính độc lập**:
  - Gọi $A_1, B_1$ là biến cố hệ thống 1 nhận diện đúng / sai ($P(A_1), P(B_1) = 1 - P(A_1)$).
  - Gọi $A_2, B_2$ là biến cố hệ thống 2 nhận diện đúng / sai ($P(A_2), P(B_2) = 1 - P(A_2)$).
  - **Bắt buộc ghi câu chứng minh độc lập**: *"Việc nhận diện của hệ thống 1 không ảnh hưởng đến việc nhận diện của hệ thống 2 nên đây là các biến cố độc lập."*
- **Bước 2 — Vẽ sơ đồ cây**: 2 nhánh cấp 1 ($A_1, B_1$) → mỗi nhánh tỏa 2 nhánh cấp 2 ($A_2, B_2$, xác suất giữ nguyên không đổi) → đánh nhãn 4 nhánh lá là **A, B, C, D**.
- **Bước 3 — Tính 4 Biến cố tích** (áp dụng quy tắc nhân độc lập $P(X \cap Y) = P(X)\cdot P(Y)$):
  - Gọi $A$ là biến cố cả 2 đều đúng: $P(A) = P(A_1) \cdot P(A_2)$
  - Gọi $B$ là biến cố 1 đúng, 2 sai: $P(B) = P(A_1) \cdot P(B_2)$
  - Gọi $C$ là biến cố 1 sai, 2 đúng: $P(C) = P(B_1) \cdot P(A_2)$
  - Gọi $D$ là biến cố cả 2 đều sai: $P(D) = P(B_1) \cdot P(B_2)$
- **Bước 4 — Tính 6 Biến cố tổng** (nếu đề yêu cầu *"xác định tất cả các tình huống có thể diễn ra"*):
  - $E$: có **đúng 1** hệ thống đúng $\Rightarrow P(E) = P(B) + P(C)$
  - $F$: có **ít nhất 1** hệ thống đúng $\Rightarrow P(F) = P(A) + P(B) + P(C) = P(A) + P(E)$
  - $G$: có **nhiều nhất 1** hệ thống đúng $\Rightarrow P(G) = P(D) + P(B) + P(C) = P(D) + P(E)$
  - $H$: có **đúng 1** hệ thống sai $\Rightarrow P(H) = P(B) + P(C)$
  - $I$: có **ít nhất 1** hệ thống sai $\Rightarrow P(I) = P(D) + P(B) + P(C) = P(D) + P(H)$
  - $J$: có **nhiều nhất 1** hệ thống sai $\Rightarrow P(J) = P(A) + P(B) + P(C) = P(A) + P(H)$
- **Bước 5 — Vẽ biểu đồ phân bố xác suất & viết hàm mật độ rời rạc**:
  - Gọi $X$ là biến ngẫu nhiên rời rạc chỉ số hệ thống nhận diện đúng ($X \in \{0, 1, 2\}$).
  - Viết hàm dạng ngoặc nhọn:
    $$P(X = x_i) = \begin{cases} P(D) & \text{với } x_i = 0 \\ P(E) & \text{với } x_i = 1 \\ P(A) & \text{với } x_i = 2 \end{cases}$$
  - Vẽ biểu đồ cột: trục hoành $X$ ($0, 1, 2$), trục tung $P(X = x_i)$, vẽ 3 cột có chiều cao đúng bằng 3 xác suất trên (tổng 3 cột luôn bằng $1$).

#### 3. Hai bài mẫu thực tế trong Buổi 1
- **Bài mẫu 1A (Dạng thuận)**: Hai hệ thống AI cùng nhận diện khuôn mặt, $P(A_1) = 0{,}6$, $P(A_2) = 0{,}7$.
  - 4 tích: $P(A) = 0{,}6 \times 0{,}7 = 0{,}42$ ($42\%$); $P(B) = 0{,}6 \times 0{,}3 = 0{,}18$ ($18\%$); $P(C) = 0{,}4 \times 0{,}7 = 0{,}28$ ($28\%$); $P(D) = 0{,}4 \times 0{,}3 = 0{,}12$ ($12\%$).
  - 6 tổng: $P(E) = 0{,}18 + 0{,}28 = 0{,}46$ ($46\%$); $P(F) = 0{,}42 + 0{,}46 = 0{,}88$ ($88\%$); $P(G) = 0{,}12 + 0{,}46 = 0{,}58$ ($58\%$); ...
- **Bài mẫu 1B (Dạng NGƯỢC — cực hay ra thi!)**: Hệ thống phát hiện email spam dùng 2 bộ lọc độc lập A và B có sẵn hàm phân bố:
  $$p(x_i) = \begin{cases} 0{,}0595 & \text{với } x = 0 \\ 0{,}401 & \text{với } x = 1 \\ 0{,}5395 & \text{với } x = 2 \end{cases}$$
  - **Cách xử lý**: Từ đề bài suy thẳng $P(D) = P(A_2)\cdot P(B_2) = 0{,}0595$ (cả 2 không phát hiện: $5{,}95\%$); $P(E) = P(B) + P(C) = 0{,}401$ (đúng 1 bộ lọc phát hiện: $40{,}1\%$); $P(A) = P(A_1)\cdot P(B_1) = 0{,}5395$ (cả 2 phát hiện: $53{,}95\%$). Từ đó suy tiếp các tình huống tổng: ít nhất 1 bộ lọc phát hiện $P(F) = P(A) + P(E) = 0{,}5395 + 0{,}401 = 0{,}9405$ ($94{,}05\%$); nhiều nhất 1 bộ lọc phát hiện $P(G) = P(D) + P(E) = 0{,}0595 + 0{,}401 = 0{,}4605$ ($46{,}05\%$). **Không cần** giải hệ tìm riêng từng $P(B), P(C)$!

---

### DẠNG 2: XÁC SUẤT CÓ ĐIỀU KIỆN — RÚT LẦN LƯỢT KHÔNG HOÀN LẠI (BUỔI 2)

#### 1. Dấu hiệu nhận biết
- Đề nhấn mạnh từ khóa **"lần lượt"**, **"chọn lần lượt"**, **"không hoàn lại"** (vd: 7 máy chủ sao lưu chọn lần lượt 2 máy; bộ vé số 5 vé có 2 vé trúng, hai người lần lượt rút mỗi người 1 vé; 25 bài tập có 7 bài nghi đạo văn, chọn lần lượt 2 bài).

#### 2. Khung trình bày chuẩn (Khác biệt ở cột 2 của sơ đồ cây!)
- **Cột 1** (lần chọn thứ nhất): mẫu số là $N$ (vd: $P(A_1) = \frac{2}{7}$, $P(B_1) = \frac{5}{7}$).
- **Cột 2** (lần chọn thứ hai — **xác suất có điều kiện**, mẫu số giảm đi 1 thành $N-1$):
  - Nếu lần 1 thành công ($A_1$): $P(A_2|A_1) = \frac{1}{6}$, $P(B_2|A_1) = \frac{5}{6}$.
  - Nếu lần 1 thất bại ($B_1$): $P(A_2|B_1) = \frac{2}{6}$, $P(B_2|B_1) = \frac{4}{6}$.
- **Tính 4 Biến cố tích** (Quy tắc nhân tổng quát $P(A \cap B) = P(A)\cdot P(B|A)$):
  - $P(A) = P(A_1) \cdot P(A_2|A_1) = \frac{2}{7} \cdot \frac{1}{6} = \frac{2}{42} \approx 0{,}0476$ ($4{,}76\%$)
  - $P(B) = P(A_1) \cdot P(B_2|A_1) = \frac{2}{7} \cdot \frac{5}{6} = \frac{10}{42} \approx 0{,}2381$ ($23{,}81\%$)
  - $P(C) = P(B_1) \cdot P(A_2|B_1) = \frac{5}{7} \cdot \frac{2}{6} = \frac{10}{42} \approx 0{,}2381$ ($23{,}81\%$)
  - $P(D) = P(B_1) \cdot P(B_2|B_1) = \frac{5}{7} \cdot \frac{4}{6} = \frac{20}{42} \approx 0{,}4762$ ($47{,}62\%$)
- **Tính 6 Biến cố tổng** (y hệt cấu trúc Buổi 1):
  - (5) Đúng 1 máy thành công: $P(E) = P(B) + P(C) = \frac{20}{42} \approx 47{,}62\%$
  - (6) Ít nhất 1 máy thành công: $P(F) = P(A) + P(E) = \frac{22}{42} \approx 52{,}38\%$
  - (7) Nhiều nhất 1 máy thành công: $P(G) = P(D) + P(E) = \frac{40}{42} \approx 95{,}24\%$
  - (8) Đúng 1 máy không thành công: $P(H) = P(B) + P(C) = \frac{20}{42} \approx 47{,}62\%$
  - (9) Ít nhất 1 máy không thành công: $P(I) = P(D) + P(H) = \frac{40}{42} \approx 95{,}24\%$
  - (10) Nhiều nhất 1 máy không thành công: $P(J) = P(A) + P(H) = \frac{22}{42} \approx 52{,}38\%$
- **Hàm phân bố xác suất & Biểu đồ cột** (Gọi $X$ là số máy chủ sao lưu thành công):
  $$P(X = x_i) = \begin{cases} 0{,}4762 & \text{với } x_i = 0 \\ 0{,}4762 & \text{với } x_i = 1 \\ 0{,}0476 & \text{với } x_i = 2 \end{cases}$$
  *(Kiểm tra nhanh: $0{,}4762 + 0{,}4762 + 0{,}0476 = 1{,}0000$ — chuẩn xác!)*

---

### DẠNG 3: CÔNG THỨC XÁC SUẤT ĐẦY ĐỦ & ĐỊNH LÝ BAYES (BUỔI 3)

#### 1. Dấu hiệu nhận biết & Mẹo phân biệt chiều câu hỏi
- Có hệ đầy đủ các nguồn/địa điểm $D_1, D_2, \dots, D_k$ (tổng xác suất $\sum P(D_i) = 1$, vd: 4 trạm radar $D_1, D_2, D_3, D_4$ hoặc 3 cái hộp). Tại mỗi nguồn $D_i$, biết xác suất xảy ra kết quả $A_1$ (và đối $A_2$).
- **Quy tắc nhìn chiều câu hỏi (từ Sơ đồ Buổi 7)**:
  - **Chiều thuận (Trái $\to$ Phải)**: Biết nguồn/hỏi kết quả chung (*"Tính xác suất người đi qua bị quét vượt quá tốc độ"*) $\Rightarrow$ **Công thức Xác suất đầy đủ**.
  - **Chiều nghịch (Phải $\to$ Trái)**: Đã biết kết quả xảy ra, hỏi ngược lại nguồn gốc (*"Biết rằng người đó vượt quá tốc độ, tính xác suất người đó bị quét ở trạm 1"*) $\Rightarrow$ **Định lý Bayes**.

#### 2. Khung trình bày chuẩn (Bài mẫu 4 trạm Radar: $P(D_1)=0{,}4, P(D_2)=0{,}3, P(D_3)=0{,}2, P(D_4)=0{,}1$; $P(A_1|D_1)=0{,}2, P(A_1|D_2)=0{,}1, P(A_1|D_3)=0{,}5, P(A_1|D_4)=0{,}2$)
- **Bước 1 — Gọi biến cố & Vẽ sơ đồ cây**:
  - Gọi $D_1, D_2, D_3, D_4$ lần lượt là biến cố người đi qua trạm $D_1, D_2, D_3, D_4$.
  - Gọi $A_1$ là biến cố người đi qua vượt quá tốc độ, $A_2$ là biến cố không vượt quá tốc độ.
  - Vẽ sơ đồ cây 4 nhánh lớn → 8 nhánh lá ($A, B, C, D, E, F, G, H$).
- **Bước 2 — 8 Biến cố tích (chiều thuận từng trạm)**:
  - $P(A) = P(D_1)\cdot P(A_1|D_1) = 0{,}4 \times 0{,}2 = 0{,}08$ ($8\%$)
  - $P(B) = P(D_1)\cdot P(A_2|D_1) = 0{,}4 \times 0{,}8 = 0{,}32$ ($32\%$)
  - $P(C) = P(D_2)\cdot P(A_1|D_2) = 0{,}3 \times 0{,}1 = 0{,}03$ ($3\%$)
  - $P(D) = P(D_2)\cdot P(A_2|D_2) = 0{,}3 \times 0{,}9 = 0{,}27$ ($27\%$)
  - $P(E) = P(D_3)\cdot P(A_1|D_3) = 0{,}2 \times 0{,}5 = 0{,}10$ ($10\%$)
  - $P(F) = P(D_3)\cdot P(A_2|D_3) = 0{,}2 \times 0{,}5 = 0{,}10$ ($10\%$)
  - $P(G) = P(D_4)\cdot P(A_1|D_4) = 0{,}1 \times 0{,}2 = 0{,}02$ ($2\%$)
  - $P(H) = P(D_4)\cdot P(A_2|D_4) = 0{,}1 \times 0{,}8 = 0{,}08$ ($8\%$)
- **Bước 3 — 2 Biến cố tổng (Công thức Xác suất đầy đủ)**:
  - Gọi $I$ là biến cố người đi qua vượt quá tốc độ:
    $$P(I) = \sum_{i=1}^{4} P(D_i)\cdot P(A_1|D_i) = P(A)+P(C)+P(E)+P(G) = 0{,}08+0{,}03+0{,}10+0{,}02 = 0{,}23 \ (23\%)$$
  - Gọi $J$ là biến cố người đi qua không vượt quá tốc độ:
    $$P(J) = \sum_{i=1}^{4} P(D_i)\cdot P(A_2|D_i) = P(B)+P(D)+P(F)+P(H) = 0{,}32+0{,}27+0{,}10+0{,}08 = 0{,}77 \ (77\%)$$
- **Bước 4 — Công thức Bayes (8 nhánh chiều nghịch $M, N, O, P$ cho $A_1$ và $Q, R, S, T$ cho $A_2$)**:
  - Công thức chung: $P(D_k | A_1) = \frac{P(D_k)\cdot P(A_1|D_k)}{P(I)}$ (**CHIA** cho $P(I)$, tuyệt đối không nhân!).
  - Kết quả chuẩn nhóm vượt tốc độ ($A_1$):
    - Trạm 1: $P(M) = \frac{0{,}08}{0{,}23} \approx 0{,}3478$ ($34{,}78\%$)
    - Trạm 2: $P(N) = \frac{0{,}03}{0{,}23} \approx 0{,}1304$ ($13{,}04\%$)
    - Trạm 3: $P(O) = \frac{0{,}10}{0{,}23} \approx 0{,}4348$ ($43{,}48\%$)
    - Trạm 4: $P(P) = \frac{0{,}02}{0{,}23} \approx 0{,}0870$ ($8{,}70\%$)
    - *(Kiểm tra: $34{,}78 + 13{,}04 + 43{,}48 + 8{,}70 = 100\%$)*
  - Kết quả chuẩn nhóm không vượt tốc độ ($A_2$, chia cho $P(J) = 0{,}77$):
    - Trạm 1: $\frac{0{,}32}{0{,}77} \approx 41{,}56\%$; Trạm 2: $\frac{0{,}27}{0{,}77} \approx 35{,}06\%$; Trạm 3: $\frac{0{,}10}{0{,}77} \approx 12{,}99\%$; Trạm 4: $\frac{0{,}08}{0{,}77} \approx 10{,}39\%$.

---

## PHẦN III: KHỐI 7 MÔ HÌNH PHÂN PHỐI XÁC SUẤT (BUỔI 4, 5, 6)

---

### DẠNG 4: PHÂN PHỐI NHỊ THỨC $X \sim \text{Bin}(n, p)$ (BUỔI 4)

#### 1. Dấu hiệu nhận biết
- Đề chỉ cho **MỘT con số xác suất $p$ duy nhất** (không đổi qua $n$ lượt thử độc lập), mỗi lượt chỉ có 2 kết cục đối lập.

#### 2. Khung trình bày BẮT BUỘC (Thiếu 4 gạch đầu dòng chứng minh sẽ bị trừ điểm!)
1. Đây là một quan sát [hành động] gồm $n$ đối tượng / lượt thử.
2. Kết quả (quyết định) của đối tượng này **không ảnh hưởng** đến kết quả của các đối tượng khác (các phép thử độc lập nhau).
3. Kết cục của phép thử là **2 biến cố xung khắc**: [thành công] và [không thành công].
4. Gọi $p = \dots$ là xác suất [biến cố đề hỏi] và $1 - p = \dots$ là xác suất [biến cố còn lại]. Xác suất này là **như nhau trong $n$ lượt thử**.
   $\Rightarrow$ **Vậy đây là một phép thử nhị thức.**
5. **Đặt biến**: *"Gọi biến ngẫu nhiên rời rạc $X$ là số [đối tượng thỏa mãn]. $X$ nhận giá trị từ $0$ đến $n$."*
6. **Áp dụng công thức & tính**:
   $$P(X = k) = C_n^k \cdot p^k \cdot (1 - p)^{n - k}$$
   - Kỳ vọng: $\mu = n \cdot p$; Phương sai: $\sigma^2 = n \cdot p(1 - p)$.
7. **Kết luận**: *"Vậy khả năng để ... là ...%."*

#### 3. Bài mẫu chuẩn trong Buổi 4
- **Bài 1 (Khách hàng mua áo, $n = 3$, xác suất mua = $0{,}3$)**:
  - Hỏi 2 trong 3 khách **mua hàng**: đặt $p = 0{,}3 \Rightarrow P(X=2) = C_3^2 (0{,}3)^2 (0{,}7)^1 = 0{,}189$ ($18{,}9\%$).
  - Hỏi 2 trong 3 khách **không mua hàng**: đổi vai trò $p = 1 - 0{,}3 = 0{,}7 \Rightarrow P(X=2) = C_3^2 (0{,}7)^2 (0{,}3)^1 = 0{,}441$ ($44{,}1\%$).
- **Bài 2 (Trắc nghiệm 15 câu, mỗi câu 5 đáp án chọn 1 đúng $\Rightarrow p = \frac{1}{5} = 0{,}2$, hỏi đúng ít nhất 10 câu)**:
  $$P(X \ge 10) = \sum_{k=10}^{15} C_{15}^k (0{,}2)^k (0{,}8)^{15-k} \approx 0{,}0001132 \approx 0{,}0113\%$$

---

### DẠNG 5: PHÂN PHỐI CHUẨN $X \sim N(\mu, \sigma^2)$ (BUỔI 5)

#### 1. Khung trình bày chuẩn
1. **Xác định tham số & kiểm tra đơn vị**:
   - **Cẩn thận ký hiệu**: Nếu đề ghi $X \sim N(260; 250)$ thì $\mu = 260$ và **$\sigma^2 = 250 \Rightarrow \sigma = \sqrt{250} \approx 15{,}81$** (phải lấy căn!). Nếu đề ghi thẳng *"độ lệch chuẩn $\sigma = 0{,}6$"* thì dùng ngay $0{,}6$.
   - Đổi đồng nhất đơn vị (vd: $4\text{ giờ} = 240\text{ phút}$).
2. **Chuẩn hóa về phân phối chuẩn tắc $Z$**:
   $$Z = \frac{X - \mu}{\sigma}$$
3. **VẼ HÌNH CHUÔNG PHÂN PHỐI CHUẨN (BẮT BUỘC)**:
   - Vẽ đường cong chuông đối xứng qua tâm, ghi 2 trục song song phía dưới: trục $X$ (tâm $\mu$) và trục $Z$ (tâm $\mu_Z = 0$), đánh dấu giá trị $x, z$ và **gạch sọc vùng diện tích cần tính**.
4. **Đổi về dạng tích lũy $P(Z \le z)$ và tra bảng Z**:
   - Đuôi trái: $P(Z \le z)$ → tra trực tiếp trong bảng Z.
   - Đuôi phải: $P(Z > z) = 1 - P(Z \le z)$.
   - Khoảng: $P(z_1 < Z < z_2) = P(Z \le z_2) - P(Z \le z_1)$.
   - **Mẹo dấu âm**: $P(Z > -a) = 1 - P(Z \le -a) = P(Z \le a)$ (vì hình chuông đối xứng).
5. **Bài toán ngược** (cho trước xác suất $P$, tìm $x$):
   - Tra ngược bảng Z tìm $z$ ứng với diện tích đuôi trái $P$.
   - Giải phương trình $\frac{x - \mu}{\sigma} = z \Rightarrow x = \mu + z \cdot \sigma$.

#### 2. Bài mẫu chuẩn trong Buổi 5
- **Bài pin ($X \sim N(260; 250)$ phút, hỏi kéo dài hơn 4 giờ = 240 phút)**:
  - $\mu = 260$, $\sigma = \sqrt{250} \approx 15{,}81$.
  - $z = \frac{240 - 260}{15{,}81} \approx -1{,}26$.
  - $P(X > 240) = P(Z > -1{,}26) = 1 - P(Z \le -1{,}26) = 1 - 0{,}1038 = 0{,}8962$ ($89{,}62\%$).
  - Bài toán ngược: Tìm thời lượng sao cho $P = 0{,}95 \Rightarrow z = 1{,}65 \Rightarrow x = 260 + 1{,}65 \times 15{,}81 \approx 286{,}09$ phút.
- **Bài giấc ngủ ($\mu = 6{,}8\text{h}, \sigma = 0{,}6\text{h}$)**:
  - $P(X > 8) = P(Z > 2) = 1 - 0{,}9772 = 0{,}0228$ ($2{,}28\%$).
  - $P(X \le 6) = P(Z \le -1{,}33) = 0{,}0918$ ($9{,}18\%$).
  - $P(7 < X < 8) = P(0{,}33 < Z < 2) = 0{,}9772 - 0{,}6293 = 0{,}3479$ ($34{,}79\%$).

---

### DẠNG 6: XẤP XỈ PHÂN PHỐI NHỊ THỨC BẰNG PHÂN PHỐI CHUẨN (BUỔI 5)

#### 1. Khung trình bày chuẩn (Gộp Buổi 4 + Buổi 5)
1. **Chứng minh phép thử nhị thức** (viết đầy đủ 4 gạch đầu dòng như Dạng 4) & đặt biến $X$ ($0 \to n$).
2. **Kiểm tra điều kiện xấp xỉ**:
   - $n \cdot p \ge 5$ và $n(1 - p) \ge 5$.
   - Câu kết nối chuẩn: *"Do đó, chúng ta dùng phân phối chuẩn để xấp xỉ phân phối nhị thức với yếu tố điều chỉnh liên tục là $0{,}5$."*
3. **Tính kỳ vọng và độ lệch chuẩn**:
   $$\mu = n \cdot p, \qquad \sigma^2 = n \cdot p(1 - p) \Rightarrow \sigma = \sqrt{n \cdot p(1 - p)}$$
4. **Tính xác suất & Vẽ hình chuông từng câu**:
   - **Với dấu bằng $P(X = k)$**: **BẮT BUỘC** dùng điều chỉnh liên tục $\pm 0{,}5$:
     $$P(X = k) \approx P(k - 0{,}5 \le X \le k + 0{,}5)$$
   - **Với dấu bất đẳng thức $P(X \le k)$ và $P(X \ge k)$ — Lưu ý quy ước thực tế của lớp**:
     - Trong các bài giải mẫu trên lớp Buổi 5 (bài 100 hóa đơn, $p = 0{,}09 \Rightarrow \mu = 9, \sigma = 2{,}86$), cả lớp áp dụng $\pm 0{,}5$ cho câu **đúng bằng** ($P(X=15) \to P(14{,}5 \le X \le 15{,}5)$), còn các câu **nhiều nhất / ít nhất** tính trực tiếp tại mốc $k$ ($P(X \le 15) \to Z = \frac{15-9}{2{,}86} \approx 2{,}09 \Rightarrow 0{,}9817$; $P(X \ge 16) \to Z = \frac{16-9}{2{,}86} \approx 2{,}44 \Rightarrow 1 - 0{,}9927 = 0{,}0073$).
     - *(Ghi chú thêm: nếu thầy yêu cầu áp dụng điều chỉnh liên tục cho cả bất đẳng thức thì $P(X \le 15) \to P(X \le 15{,}5)$ và $P(X \ge 16) \to P(X \ge 15{,}5)$; khi đi thi nên kiểm tra kỹ nhắc nhở của thầy ở Buổi 9 Giải đề thi).*
   - **Câu d (bài toán ngược)**: *"Tối đa có bao nhiêu hóa đơn mắc sai sót để xác suất không vượt quá $15\%$?"*
     - $P(X \le k) \le 0{,}15 \Rightarrow Z = -1{,}04 \Rightarrow \frac{k - 9}{2{,}86} = -1{,}04 \Rightarrow k \approx 6{,}03 \Rightarrow$ Tối đa **6 hóa đơn**.

---

### DẠNG 7: PHÂN PHỐI POISSON $X \sim P(\mu)$ (BUỔI 6)

- **Ký hiệu của lớp**: Dùng $\mu$ (trung bình số sự kiện trong 1 khoảng thời gian/không gian). Kỳ vọng bằng phương sai: $\mu = \sigma^2$.
- **Công thức**:
  $$P(X = x) = \frac{\mu^x \cdot e^{-\mu}}{x!}, \qquad x = 0, 1, 2, \dots$$
- **Khung trình bày**:
  1. Câu dẫn: *"Trong khoảng thời gian [đơn vị], trung bình [hệ thống] có $\mu$ [sự kiện]. Gọi $X$ là số lượng [sự kiện] trong [đơn vị]."*
  2. Tính trực tiếp nếu hỏi $P(X = k)$.
  3. Nếu hỏi *"ít nhất $k$"* ($P(X \ge k)$): dùng **biến cố đối**:
     $$P(X \ge k) = 1 - P(X < k) = 1 - \big[P(X=0) + P(X=1) + \dots + P(X=k-1)\big]$$
  4. **Nếu đề đổi đơn vị thời gian**: Quy đổi tỉ lệ, đặt biến mới $Y$ và tính lại $\mu'$!
     - *Ví dụ mẫu*: Trung bình 15 yêu cầu/phút ($\mu = 15$). Hỏi trong **20 giây** ($= \frac{1}{3}$ phút) có đúng 2 yêu cầu $\Rightarrow$ Gọi $Y$ là số yêu cầu trong 20 giây, $\mu' = 15 \times \frac{1}{3} = 5 \Rightarrow P(Y = 2) = \frac{5^2 \cdot e^{-5}}{2!} \approx 0{,}0842$.

---

### DẠNG 8: PHÂN PHỐI MŨ — EXPONENTIAL (BUỔI 6)

- **Dấu hiệu**: Đề cho **thời gian trung bình giữa 2 sự kiện liên tiếp là $\mu$** (hoặc suy từ giả thuyết Poisson: 30 yêu cầu / 60 giây $\Rightarrow$ trung bình 1 yêu cầu mất $\mu = 2$ giây) và hỏi xác suất về **khoảng thời gian**.
- **Công thức dùng trên lớp**:
  - Hàm mật độ: $f(x) = \frac{e^{-x/\mu}}{\mu}$ ($x \ge 0$).
  - **Hàm phân phối tích lũy** (dùng trực tiếp để tính bài tập):
    $$P(X < x_0) = 1 - e^{-x_0 / \mu}$$
  - Tính trong khoảng: $P(a < X < b) = P(X < b) - P(X < a)$.
- **Bài mẫu ($\mu = 2$ giây)**:
  - $P(X < 2) = 1 - e^{-2/2} = 1 - e^{-1} \approx 0{,}6321$.
  - $P(2 < X < 5) = P(X < 5) - P(X < 2) = (1 - e^{-5/2}) - 0{,}6321 = 0{,}9179 - 0{,}6321 = 0{,}2858$.

---

### DẠNG 9: PHÂN PHỐI ĐỀU — UNIFORM (BUỔI 6)

- **Khung trình bày**:
  1. Viết hàm mật độ xác suất:
     $$f(x) = \begin{cases} \dfrac{1}{b - a} & \text{khi } a \le x \le b \\ 0 & \text{khi khác} \end{cases}$$
  2. **Vẽ đồ thị hình chữ nhật** trên đoạn $[a, b]$ với chiều cao $\frac{1}{b-a}$ và gạch chéo miền $[c, d]$.
  3. Tính xác suất bằng diện tích hình chữ nhật con:
     $$P(c < X < d) = \frac{d - c}{b - a} = (d - c) \cdot \frac{1}{b - a}$$
- **Bài mẫu ($a = 0, b = 1$)**: $P(0{,}25 < X < 0{,}75) = \frac{0{,}75 - 0{,}25}{1 - 0} = 0{,}5$; $P(0 < X < 0{,}3) = \frac{0{,}3 - 0}{1 - 0} = 0{,}3$.

---

### DẠNG 10: PHÂN PHỐI SIÊU BỘI — HYPERGEOMETRIC (BUỔI 6)

- **Dấu hiệu**: Tổng thể hữu hạn gồm $N + M$ phần tử (trong đó có $N$ phần tử mang tính chất cần xét, $M$ phần tử còn lại). Chọn ngẫu nhiên **đồng thời** $n$ phần tử (không hoàn lại).
- **Công thức (đúng ký hiệu giảng viên Lê Văn Đạt)**:
  $$P(X = x) = \frac{\binom{N}{x}\binom{M}{n - x}}{\binom{N + M}{n}} = \frac{C_N^x \cdot C_M^{n - x}}{C_{N + M}^n}$$
- **Bài mẫu 1 (Phòng máy)**: 15 máy tính, có 4 máy lỗi ổ cứng ($N=4, M=11$), chọn $n=5$ máy. Hỏi nhiều hơn 2 máy bị lỗi:
  $$P(X > 2) = P(X = 3) + P(X = 4) = \frac{C_4^3 \cdot C_{11}^2 + C_4^4 \cdot C_{11}^1}{C_{15}^5} = \frac{220 + 11}{3003} \approx 0{,}0769$$
- **Bài mẫu 2 (Đề thi thật Câu 2 — 1,5 điểm)**: Rổ mận 15 trái, có 6 trái hư ($N=6, M=9$), chọn $n=4$ trái.
  - a) Lấy được 3 trái hư: $P(X = 3) = \frac{C_6^3 \cdot C_9^1}{C_{15}^4} = \frac{180}{1365} \approx 0{,}1319$ ($13{,}19\%$).
  - b) Lấy được ít nhất 1 trái hư: $P(X \ge 1) = 1 - P(X = 0) = 1 - \frac{C_6^0 \cdot C_9^4}{C_{15}^4} = 1 - \frac{126}{1365} \approx 0{,}9077$ ($90{,}77\%$).
  - c) Lấy được nhiều nhất 2 trái hư: $P(X \le 2) = P(X=0) + P(X=1) + P(X=2) = \frac{126 + 504 + 540}{1365} = \frac{1170}{1365} \approx 0{,}8571$ ($85{,}71\%$).

---

## PHẦN IV: KHỐI THỐNG KÊ — ƯỚC LƯỢNG KHOẢNG TIN CẬY (BUỔI 8)

### DẠNG 11: ƯỚC LƯỢNG KHOẢNG TIN CẬY CHO TRUNG BÌNH $\mu$ KHI BIẾT $\sigma$

#### 1. Khung trình bày chuẩn 4 bước (theo bảng giảng Buổi 8)
- **Bước 1 — Tóm tắt dữ liệu từ đề bài**:
  - Cỡ mẫu: $n = \dots$
  - Trung bình mẫu: $\bar{x} = \dots$
  - Độ lệch chuẩn tổng thể đã biết: $\sigma = \dots$ *(Lưu ý: nếu đề cho phương sai $\sigma^2 = 36$ thì phải tính $\sigma = \sqrt{36} = 6$!)*
- **Bước 2 — Vẽ hình chuông đối xứng & Tìm $Z_{\alpha/2}$**:
  - Ghi phần giữa hình chuông là độ tin cậy $\gamma = 1 - \alpha$, hai đuôi hai bên mỗi bên là $\frac{\alpha}{2}$.
  - Tính:
    $$1 - \alpha = \dots \Rightarrow \alpha = \dots \Rightarrow \frac{\alpha}{2} = \dots$$
  - **Cách tra bảng Z đuôi trái (Table 1 của lớp)**: Tìm giá trị xác suất gần nhất với $\frac{\alpha}{2}$ trong phần bảng âm $Z < 0$, đọc giá trị $z$ rồi lấy **trị tuyệt đối** làm $Z_{\frac{\alpha}{2}}$.
- **Bước 3 — Viết công thức & Thay số**:
  $$(L, U) = \bar{x} \pm Z_{\frac{\alpha}{2}} \cdot \frac{\sigma}{\sqrt{n}}$$
- **Bước 4 — Kết luận đầy đủ đơn vị và độ tin cậy**:
  - *"Vậy [đại lượng trung bình cần ước lượng] nằm trong khoảng từ $L$ đến $U$ (đơn vị) với độ tin cậy $(1-\alpha)\%$."*

#### 2. 3 Đề thi mẫu trong Buổi 8 (đã hiệu đính lại phép tính chuẩn xác)
1. **Câu 4 (Chatbot AI — 1 điểm)**: $n = 49$, $\bar{x} = 2{,}8$ giây, $\sigma = 0{,}6$ giây, độ tin cậy $92\%$.
   - $1 - \alpha = 0{,}92 \Rightarrow \alpha = 0{,}08 \Rightarrow \frac{\alpha}{2} = 0{,}04 \Rightarrow Z_{\frac{\alpha}{2}} = 1{,}75$.
   - $(L, U) = 2{,}8 \pm 1{,}75 \cdot \frac{0{,}6}{\sqrt{49}} = 2{,}8 \pm 0{,}15 = (2{,}65; \ 2{,}95)$ giây.
   - *(Lưu ý: trong video bảng viết nhầm $2{,}8$ thành $2{,}6$ nên bị lệch xuống $(2{,}45; 2{,}75)$, đi thi phải lấy đúng $\bar{x} = 2{,}8$ của đề!)*.
2. **Câu 4 (Sao lưu dữ liệu — 1 điểm)**: $n = 36$, $\bar{x} = 28{,}5$ phút, $\sigma = 4{,}5$ phút, độ tin cậy $91\%$.
   - $1 - \alpha = 0{,}91 \Rightarrow \alpha = 0{,}09 \Rightarrow \frac{\alpha}{2} = 0{,}045 \Rightarrow Z_{\frac{\alpha}{2}} \approx 1{,}70$ (hoặc $1{,}695$).
   - $(L, U) = 28{,}5 \pm 1{,}70 \cdot \frac{4{,}5}{\sqrt{36}} = 28{,}5 \pm 1{,}275 = (27{,}225; \ 29{,}775)$ phút.
3. **Câu 3 (Chiều dài sản phẩm — 1 điểm)**: $\sigma^2 = 36\text{ mm}^2 \Rightarrow \sigma = 6\text{ mm}$, $n = 40$, $\bar{x} = 95\text{ mm}$, độ tin cậy $89\%$.
   - $1 - \alpha = 0{,}89 \Rightarrow \alpha = 0{,}11 \Rightarrow \frac{\alpha}{2} = 0{,}055 \Rightarrow Z_{\frac{\alpha}{2}} \approx 1{,}60$.
   - $(L, U) = 95 \pm 1{,}60 \cdot \frac{6}{\sqrt{40}} \approx 95 \pm 1{,}5179 = (93{,}4821; \ 96{,}5179)\text{ mm}$.

#### 3. Mở rộng dự phòng (có trong tài liệu in của lớp ở Buổi 7–8)
- Nếu đề **KHÔNG cho $\sigma$ tổng thể**, mà chỉ cho độ lệch chuẩn mẫu $s$ (với mẫu nhỏ từ phân phối chuẩn):
  $$(L, U) = \bar{x} \pm t_{\frac{\alpha}{2},\, n - 1} \cdot \frac{s}{\sqrt{n}}$$
  (tra bảng phân phối Student $t$ tại bậc tự do $df = n - 1$ và mức đuôi $\frac{\alpha}{2}$).

---

## PHẦN V: 10 LỖI SAI THỰC TẾ CẦN TRÁNH (RÚT RA TỪ BÀI LÀM TRONG NHÓM LỚP)

1. **Định lý Bayes — Nhân thay vì Chia cho $P(I)$**: Phải viết $P(D_k | A_1) = \frac{P(D_k)\cdot P(A_1|D_k)}{P(I)}$, không bao giờ lấy tích nhân với $P(I)$.
2. **Phân phối Nhị thức — Quên 4 gạch đầu dòng chứng minh**: Làm thẳng công thức $C_n^k p^k (1-p)^{n-k}$ mà không chứng minh 4 điều kiện phép thử nhị thức sẽ mất điểm trình bày; ngoài ra không viết nhầm thành *"phép thử nhị phân"*.
3. **Đổi sang phần trăm (%) sai bậc 10**: Ví dụ tính ra $1{,}13 \times 10^{-4} = 0{,}000113$ nhưng lại kết luận là $1{,}13\%$ (đúng phải là $0{,}0113\%$). Luôn nhân kết quả thập phân với $100$ khi đổi sang `%`.
4. **Phân phối Chuẩn — Quên lấy căn $\sigma = \sqrt{\sigma^2}$**: Khi đề viết $X \sim N(260; 250)$ hoặc $\sigma^2 = 36$, số thứ hai là **phương sai $\sigma^2$**, phải lấy căn bậc hai mới ra $\sigma$.
5. **Phân phối Chuẩn — Nhầm chiều bất đẳng thức với $Z$ âm**: $P(Z > -1{,}26) = 1 - P(Z \le -1{,}26) = 1 - 0{,}1038 = 0{,}8962$ (lớn hơn $0{,}5$), tuyệt đối không lấy $1 - 0{,}8962 = 0{,}1038$. **Vẽ hình chuông tô đậm sẽ giúp phát hiện sai ngay lập tức!**
6. **Bài toán ngược Chuẩn — Tra nhầm $15\%$ thành $1{,}5\%$**: $15\% = 0{,}15 \Rightarrow Z = -1{,}04$ (nhiều bạn nhầm thành $0{,}015 \Rightarrow Z = -2{,}17$).
7. **Biểu đồ phân bố xác suất rời rạc (Buổi 1–2) — Gán nhầm $X=1$ chỉ lấy 1 nhánh**: Giá trị tại $X = 1$ phải là **tổng 2 nhánh** $P(B) + P(C)$, không phải chỉ $P(B)$. Luôn kiểm tra tổng chiều cao các cột $= 1$.
8. **Phân phối Poisson — Quên đổi $\mu$ khi câu hỏi đổi đơn vị thời gian**: Nếu $\mu = 15$ yêu cầu/phút mà câu c hỏi trong 20 giây thì phải tính $\mu' = 5$ cho biến mới $Y$.
9. **Ước lượng khoảng tin cậy — Quên chia đôi $\alpha$**: Luôn tính $\frac{\alpha}{2}$ rồi mới tra bảng Z; chú ý đọc kỹ $\bar{x}$ từ đề bài để không chép nhầm số.
10. **Bỏ quên câu kết luận**: Mọi bài toán XSTK đều phải chốt bằng câu kết luận rõ ràng theo mẫu: *"Vậy khả năng / xác suất để [lặp lại nội dung đề hỏi] là ...%"* (hoặc *"nằm trong khoảng từ ... đến ... với độ tin cậy ...%"*).
