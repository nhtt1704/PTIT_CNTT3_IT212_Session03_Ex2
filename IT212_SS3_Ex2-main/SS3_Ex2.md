# BÀI 2: Tối ưu Prompt (Thiết kế Prompt Tóm tắt & Hệ thống hóa Tài liệu học tập)

### 1. Nội dung Prompt sau khi tối ưu

**Prompt:**
> "Hãy đóng vai trò là một Giảng viên Java Senior giàu kinh nghiệm, chuyên hướng dẫn thực tập sinh bằng các phương pháp trực quan và dễ hiểu. Nhiệm vụ của bạn là hệ thống hóa đoạn tài liệu về Garbage Collection (GC) dưới đây.
>
> **Tài liệu đầu vào:**
> 'Java Garbage Collection (GC) là quá trình tự động giải phóng bộ nhớ bằng cách tìm và xóa các đối tượng không còn được sử dụng trong bộ nhớ Heap. Bộ nhớ Heap được chia thành hai vùng chính: Young Generation và Old Generation. Vùng Young Generation lại được chia thành Eden Space và hai không gian Survivor (S0, S1). Khi một đối tượng mới được tạo ra bằng từ khóa new, nó sẽ được cấp phát tại Eden Space. Khi Eden Space đầy, một đợt dọn rác Minor GC sẽ được kích hoạt. Các đối tượng còn sống sót sau Minor GC sẽ được chuyển sang vùng Survivor. Sau nhiều lần sống sót qua các đợt Minor GC (đạt ngưỡng tuổi nhất định), đối tượng sẽ được thăng cấp (promoted) sang Old Generation. Vùng Old Generation lưu trữ các đối tượng có thời gian sống dài. Khi vùng này đầy, Major GC (hoặc Full GC) sẽ được kích hoạt để dọn dẹp. Quá trình Full GC thường tốn thời gian hơn rất nhiều so với Minor GC vì nó phải duyệt qua toàn bộ bộ nhớ Heap và có thể làm dừng toàn bộ ứng dụng (Stop-the-world).'
> 
> **Yêu cầu trình bày:**
> 1. Trình bày một **Bảng so sánh** phân biệt rõ 2 vùng: `Young Generation` và `Old Generation` theo 4 tiêu chí cụ thể: Các vùng con bên trong, Loại đối tượng lưu trữ, Điều kiện kích hoạt GC (tên loại GC), và Tốc độ thực thi.
> 2. Vẽ một **sơ đồ bằng ASCII** đơn giản và trực quan thể hiện rõ đường đi của một đối tượng từ lúc được khởi tạo bằng lệnh `new` cho đến khi được thăng cấp lên `Old Generation`. Giải thích ngắn gọn sơ đồ đó."

### 2. Phản hồi từ AI sau khi chạy thử prompt tối ưu

Chào bạn, rất vui được hướng dẫn bạn! Cơ chế Garbage Collection (GC) là một trong những khái niệm quan trọng nhất giúp Java quản lý bộ nhớ tự động và an toàn. Để giúp bạn dễ dàng ghi nhớ và hình dung tài liệu trên, thầy đã hệ thống hóa lại kiến thức thành bảng so sánh và sơ đồ trực quan dưới đây nhé.

#### 1. Bảng so sánh vùng nhớ Heap trong Java GC

| Tiêu chí | Young Generation (Thế hệ Trẻ) | Old Generation (Thế hệ Già) |
| :--- | :--- | :--- |
| **Các vùng con bên trong** | Eden Space và 2 vùng Survivor (S0, S1). | Không chia vùng con (là một khối liền mạch). |
| **Loại đối tượng lưu trữ** | Các đối tượng mới được tạo ra và có vòng đời ngắn. | Các đối tượng sống lâu, đã vượt qua nhiều vòng kiểm tra GC ở thế hệ trẻ. |
| **Điều kiện kích hoạt GC** | Khi vùng **Eden Space đầy** (Kích hoạt quá trình **Minor GC**). | Khi vùng **Old Generation đầy** (Kích hoạt quá trình **Major GC** / **Full GC**). |
| **Tốc độ thực thi** | **Rất nhanh** (Chỉ quét một vùng nhỏ). | **Rất chậm** (Phải duyệt toàn bộ Heap, có thể gây ra hiện tượng *Stop-the-world* - ứng dụng bị treo tạm thời). |

#### 2. Sơ đồ ASCII: Vòng đời của một Đối tượng trong bộ nhớ Heap

Dưới đây là sơ đồ mô phỏng quá trình sinh ra, lớn lên và "chuyển nhà" của một object:

```text
       [ Khởi tạo bằng từ khóa 'new' ]
                    │
                    ▼
┌───────────────────────────────────────────────┐
│              YOUNG GENERATION                 │
│                                               │
│  [ Eden Space ] ────(Minor GC)────┐           │
│  (Cấp phát ban đầu)               ▼           │
│                        [ Survivor S0 / S1 ]   │
│                        (Nơi tránh bão rác)    │
│                                   │           │
└───────────────────────────────────┼───────────┘
                                    │
    (Sống sót qua nhiều đợt Minor GC / Đạt ngưỡng tuổi)
               "Thăng cấp (Promoted)"
                                    │
                                    ▼
┌───────────────────────────────────────────────┐
│               OLD GENERATION                  │
│                                               │
│       [ Lưu trữ các đối tượng sống lâu ]      │
│     (Chỉ dọn dẹp bằng Major GC / Full GC)     │
└───────────────────────────────────────────────┘