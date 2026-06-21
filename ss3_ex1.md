Phương án B

Phương án B là prompt áp dụng đầy đủ và chính xác nhất mô hình 5 thành phần cốt lõi của Prompt Engineering gồm:

Role (Vai trò)
Goal (Mục tiêu)
Context (Bối cảnh)
Constraint (Ràng buộc)
Format (Định dạng đầu ra)

Do đó, AI có thể sinh mã nguồn chính xác ngay từ lần đầu tiên, giảm tối đa việc chỉnh sửa thủ công.

Phân tích chi tiết phương án B theo 5 thành phần cốt lõi
1. Role (Vai trò)

Trong prompt B:

"Hãy đóng vai trò là một Java Developer chuyên nghiệp."

✅ Thành phần Role đã được xác định rõ.

Vai trò của Role:

Định hướng AI suy nghĩ như một lập trình viên Java chuyên nghiệp.
Tăng khả năng sinh code theo chuẩn thực tế.
Hạn chế việc AI tạo ra các đoạn mã sơ sài hoặc không đúng kiến trúc.

Nếu không có Role, AI có thể chỉ tạo một ví dụ đơn giản thay vì code chuẩn production.

2. Goal (Mục tiêu)

Trong prompt B:

"Nhiệm vụ của bạn là viết class UserService xử lý đăng ký tài khoản (registerUser)."

✅ Goal được mô tả rõ ràng.

Vai trò của Goal:

Giúp AI biết chính xác cần tạo:

Class gì?
Chức năng gì?
Phạm vi công việc đến đâu?

Ở đây AI biết phải:

Tạo UserService
Viết hàm registerUser()
Xử lý nghiệp vụ đăng ký tài khoản

=> Tránh việc AI sinh thêm những thành phần không cần thiết.

3. Context (Bối cảnh)

Trong prompt B:

"Dự án sử dụng Spring Boot 3.x và Java 17."

✅ Context được cung cấp đầy đủ.

Vai trò của Context:

Giúp AI hiểu môi trường thực thi.

Ví dụ:

Spring Boot 3.x sử dụng Jakarta EE.
Java 17 hỗ trợ các cú pháp hiện đại.
AI sẽ import package đúng chuẩn.

Nếu thiếu Context:

AI có thể:

Dùng cú pháp Spring Boot cũ.
Import javax.* thay vì jakarta.*.
Sinh code không tương thích với dự án.
4. Constraint (Ràng buộc)

Trong prompt B:

Phải kiểm tra trùng email qua userRepository.existsByEmail()

Nếu trùng ném ra DuplicateEmailException

Mật khẩu phải được mã hóa bằng PasswordEncoder

✅ Constraint được mô tả rất chi tiết.

Vai trò của Constraint:

Đảm bảo logic nghiệp vụ chính xác.

AI bắt buộc phải:

Kiểm tra email
userRepository.existsByEmail(email)
Ném exception
throw new DuplicateEmailException(...)
Mã hóa mật khẩu
passwordEncoder.encode(password)

Nhờ vậy AI không được tự suy đoán hoặc bỏ sót bước quan trọng.

5. Format (Định dạng đầu ra)

Trong prompt B:

"Hãy trình bày kết quả dưới dạng khối mã nguồn Java kèm chú thích tiếng Việt rõ ràng ở từng bước."

✅ Format được chỉ định cụ thể.

Vai trò của Format:

Giúp AI biết chính xác cách xuất kết quả.

Không chỉ sinh code mà còn:

Có chú thích tiếng Việt.
Giải thích từng bước.
Dễ học tập và bảo trì.

Ví dụ:

// Kiểm tra email đã tồn tại chưa
if(userRepository.existsByEmail(email)){
throw new DuplicateEmailException(...);
}

=> Đúng nhu cầu đề bài.

Vì sao phương án B tối ưu nhất?
Thành phần	Có trong B?
Role	✅
Goal	✅
Context	✅
Constraint	✅
Format	✅

Phương án B đạt 100% cấu trúc Prompt 5 thành phần, nên AI có đầy đủ thông tin để tạo ra kết quả chính xác ngay từ lần đầu.

Phân tích phương án A
Prompt A

"Hãy viết code Java Spring Boot xử lý đăng ký tài khoản người dùng, nhớ mã hóa mật khẩu và kiểm tra xem email đã tồn tại chưa."

Đánh giá theo 5 thành phần
Role

❌ Không có

AI không được định hướng là Java Developer hay Software Engineer.

Hệ quả:

Chất lượng code không ổn định.
Có thể chỉ sinh ví dụ đơn giản.
Goal

✅ Có

Mục tiêu là:

xử lý đăng ký tài khoản người dùng

Context

❌ Không có

Không biết:

Java phiên bản nào.
Spring Boot phiên bản nào.

Hệ quả:

Có thể dùng API cũ.
Không tương thích dự án thực tế.
Constraint

⚠️ Có nhưng chưa đầy đủ

Chỉ nói:

Mã hóa mật khẩu
Kiểm tra email tồn tại

Không nói rõ:

userRepository.existsByEmail()

Không yêu cầu:

DuplicateEmailException

Hệ quả:

AI có thể:

if(userRepository.findByEmail(...) != null)

hoặc

throw new RuntimeException(...)

=> Sai yêu cầu nghiệp vụ.

Format

❌ Không có

Không yêu cầu:

Code block
Chú thích tiếng Việt
Chuẩn OOP

Hệ quả:

Kết quả đầu ra không nhất quán.

Tổng kết phương án A
Thành phần	Đánh giá
Role	❌
Goal	✅
Context	❌
Constraint	⚠️ Thiếu
Format	❌

→ Chỉ đáp ứng khoảng 2/5 thành phần.

Phân tích phương án C
Prompt C

"Tôi có một dự án Spring Boot. Hãy tạo hàm đăng ký tài khoản. Ràng buộc là phải check trùng email và ném lỗi DuplicateEmailException. Định dạng là code Java."

Đánh giá theo 5 thành phần
Role

❌ Không có

Không xác định vai trò chuyên môn.

Goal

✅ Có

Tạo hàm đăng ký tài khoản.

Context

⚠️ Rất yếu

Chỉ biết:

Có một dự án Spring Boot

Không biết:

Spring Boot 3.x
Java 17

Hệ quả:

AI dễ dùng thư viện hoặc cú pháp không phù hợp.

Constraint

⚠️ Có nhưng chưa đầy đủ

Chỉ có:

Check email
Ném DuplicateEmailException

Thiếu:

userRepository.existsByEmail()

Thiếu:

PasswordEncoder.encode()

Đây là yêu cầu nghiệp vụ quan trọng nhất.

Format

⚠️ Có nhưng chưa đủ

Chỉ yêu cầu:

code Java

Không yêu cầu:

Chú thích tiếng Việt
Giải thích logic
Chuẩn OOP
Tổng kết phương án C
Thành phần	Đánh giá
Role	❌
Goal	✅
Context	⚠️ Thiếu
Constraint	⚠️ Thiếu
Format	⚠️ Thiếu

→ Đáp ứng khoảng 2.5/5 thành phần.

Kết luận

Đáp án đúng: B

Vì phương án B là phương án duy nhất cung cấp đầy đủ:

Role: Java Developer chuyên nghiệp
Goal: Viết UserService và registerUser()
Context: Java 17, Spring Boot 3.x
Constraint: existsByEmail(), PasswordEncoder, DuplicateEmailException
Format: Code Java có chú thích tiếng Việt

=> Đây là prompt có khả năng tạo ra kết quả chính xác, đầy đủ và sát yêu cầu nghiệp vụ nhất ngay từ lần sinh đầu tiên.