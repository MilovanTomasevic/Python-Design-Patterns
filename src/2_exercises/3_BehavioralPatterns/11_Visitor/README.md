# Visitor Coding Exercise / Bài tập Visitor

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Visitor Coding Exercise
You are asked to implement a visitor called `ExpressionPrinter`  for printing different mathematical expressions. The range of expressions covers addition and multiplication - please put round brackets around addition operations (but not multiplication ones)! Also, please avoid any blank spaces in output.

Example:
- Input: `AdditionExpression(Value(2), Value(3))` 
- Output: `(2+3)` 

Here is the corresponding unit test:

```py
class Evaluate(unittest.TestCase):
    def test_simple_addition(self):
        simple = AdditionExpression(Value(2), Value(3))
        ep = ExpressionPrinter()
        ep.visit(simple)
        self.assertEqual("(2+3)", str(ep))
```

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Visitor
Bạn được yêu cầu triển khai một visitor tên là `ExpressionPrinter` để in các biểu thức toán học khác nhau. Phạm vi biểu thức bao gồm phép cộng và phép nhân — hãy đặt dấu ngoặc tròn quanh các phép cộng (nhưng không đặt cho phép nhân)! Ngoài ra, hãy tránh mọi khoảng trắng trong đầu ra.

Ví dụ:
- Đầu vào: `AdditionExpression(Value(2), Value(3))`
- Đầu ra: `(2+3)`

Đây là unit test tương ứng:

```py
class Evaluate(unittest.TestCase):
    def test_simple_addition(self):
        simple = AdditionExpression(Value(2), Value(3))
        ep = ExpressionPrinter()
        ep.visit(simple)
        self.assertEqual("(2+3)", str(ep))
```
