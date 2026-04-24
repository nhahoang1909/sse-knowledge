## Module 1: Quy trình & Lỗ hổng (Tuần 1 - 2)

- **Quy trình:** Sự khác biệt giữa các mô hình SDL (Microsoft), CLASP (OWASP) và Touchpoints là gì?
    
- **Lỗ hổng bộ nhớ:** Phân biệt Buffer Overflow, Stack Smashing và Integer Overflow.
    
- **Injection:** Giải thích cơ chế của SQL Injection và XSS. Làm thế nào để ngăn chặn chúng ở tầng kiến trúc?
    

## Module 2: Lập trình phòng thủ (Tuần 3 - 5)

- **C/C++:** Tại sao các hàm như `gets()` hay `strcpy()` lại nguy hiểm? Các cơ chế bảo vệ của compiler (Stack Canaries, ASLR) hoạt động như thế nào?
    
- **Java:** Cơ chế quản lý bộ nhớ của Java giúp ngăn chặn những loại lỗi nào? Tại sao Java vẫn có thể bị tấn công Deserialization?
    
- **Concurrency:** Giải thích hiện tượng Race Condition và Deadlock. Làm thế nào để viết code an toàn cho đa luồng (thread-safe)?
    

---

## Module 3: Phân tích & Kiểm duyệt (Tuần 6)

- **Code Review:** Tại sao tốc độ kiểm duyệt trên 500 LOC/giờ lại làm giảm hiệu quả phát hiện lỗi?
    
- **Static Analysis:** Tại sao không thể có một bộ phân tích tĩnh vừa **Sound** vừa **Complete**? Giải thích bài toán Halting Problem ảnh hưởng thế nào đến phân tích tĩnh.
    
- **Tainted Flow:** Vẽ sơ đồ luồng dữ liệu từ **Source** đến **Sink** và giải thích vai trò của **Sanitizer**.
    

---

## Module 4: Kiểm thử an ninh (Tuần 7 - 9)

- **Testing Foundations:** Phân biệt Fault, Error và Failure. Bài toán Oracle trong kiểm thử bảo mật là gì?
    
- **Fuzzing:** Sự khác biệt giữa Mutation-based và Generation-based fuzzing. AFL (Grey-box) sử dụng thông tin gì để tối ưu hóa việc tạo input?
    
- **Symbolic Execution:**
    
    - Giải thích khái niệm **Path Constraint ($PC$)**.
        
    - Tại sao hiện tượng **Path Explosion** lại xảy ra và cách khắc phục bằng Concolic Execution?
        

---

## Module 5: Kiểm chứng hình thức (Tuần 10 - 11)

- **Model Checking:**
    
    - Giải thích quy trình lặp của thuật toán **CEGAR**.
        
    - Khi nào một phản ví dụ (Counterexample) bị coi là "giả" (Spurious)?
        
- **Theorem Proving:**
    
    - Sử dụng **Hoare Logic** để chứng minh tính đúng đắn của một đoạn code đơn giản.
        
    - Định nghĩa **Loop Invariant** và vai trò của nó trong việc chứng minh vòng lặp.
        
    - Làm thế nào để chứng minh một chương trình chắc chắn sẽ dừng (Total Correctness)?
        

---

## Mẹo ôn tập cho bài thi SUTD:

1. **Nắm vững lý thuyết "Soundness vs Completeness":** Đây là câu hỏi kinh điển thường xuất hiện dưới nhiều hình thức khác nhau trong đề thi.
    
2. **Luyện viết Hoare Triples:** Đừng chỉ đọc slide, hãy tự tay giải các bài toán GCD hoặc tính giai thừa bằng Hoare Logic.
    
3. **So sánh các kỹ thuật:** Đề thi thường yêu cầu bạn chọn kỹ thuật phù hợp nhất (ví dụ: "Trong trường hợp hệ thống tối quan trọng về an toàn bộ nhớ, bạn chọn Fuzzing hay Model Checking? Tại sao?").