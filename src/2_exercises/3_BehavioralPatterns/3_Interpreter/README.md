# Interpreter Coding Exercise / Bài tập Interpreter

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Interpreter Coding Exercise
You are asked to write an expression processor for simple numeric expressions with the following constraints:

- Expressions use integral values (e.g., `'13'` ), single-letter variables defined in Variables, as well as + and - operators only
- There is no need to support braces or any other operations
- If a variable is not found in `variables`  (or if we encounter a variable with >1 letter, e.g. ab), the evaluator returns 0 (zero)
- In case of any parsing failure, evaluator returns 0

Example:
- `calculate("1+2+3")`  should return 6
- `calculate("1+2+xy")`  should return 0
- `calculate("10-2-x")`  when x=3 is in `variables`  should return 5

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Interpreter
Bạn được yêu cầu viết một bộ xử lý biểu thức cho các biểu thức số đơn giản với các ràng buộc sau:

- Biểu thức chỉ dùng các giá trị nguyên (ví dụ `'13'`), các biến một chữ cái được định nghĩa trong Variables, cùng các toán tử + và -
- Không cần hỗ trợ dấu ngoặc hay bất kỳ phép toán nào khác
- Nếu một biến không có trong `variables` (hoặc nếu gặp biến có nhiều hơn 1 chữ cái, ví dụ ab), bộ đánh giá trả về 0
- Trong trường hợp phân tích cú pháp thất bại, bộ đánh giá trả về 0

Ví dụ:
- `calculate("1+2+3")` phải trả về 6
- `calculate("1+2+xy")` phải trả về 0
- `calculate("10-2-x")` khi x=3 có trong `variables` phải trả về 5
