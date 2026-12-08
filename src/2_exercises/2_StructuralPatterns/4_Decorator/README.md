# Decorator Coding Exercise / Bài tập Decorator

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Decorator Coding Exercise
You are given two types, Circle and Square, and a decorator called ColoredShape.

The decorator adds the color to the string output for a given shape, just as we did in the lecture.

There's a trick though: the decorator now has a resize() method that should resize the underlying shape. However, only the Circle has a resize() method; the Square does not — do not add it!

You are asked to complete the implementation of Circle, Square and ColoredShape.

Here is a sample unit test that should pass:

```py
class Evaluate(TestCase):
  def test_circle(self):
    circle = ColoredShape(Circle(5), 'red')
    self.assertEqual(
      'A circle of radius 5 has the color red',
      str(circle)
    )
    circle.resize(2)
    self.assertEqual(
      'A circle of radius 10 has the color red',
      str(circle)
    )
```

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Decorator
Bạn được cung cấp hai kiểu đối tượng là Circle và Square, cùng một decorator tên là ColoredShape.

Decorator này thêm màu sắc vào chuỗi đầu ra của một hình cho trước, giống như chúng ta đã làm trong bài giảng.

Tuy nhiên có một điểm lắt léo: decorator hiện có phương thức resize() để thay đổi kích thước của hình bên dưới. Nhưng chỉ Circle có phương thức resize(); Square thì không — đừng thêm vào!

Bạn được yêu cầu hoàn thiện phần triển khai của Circle, Square và ColoredShape.

Đây là một unit test mẫu cần phải pass:

```py
class Evaluate(TestCase):
  def test_circle(self):
    circle = ColoredShape(Circle(5), 'red')
    self.assertEqual(
      'A circle of radius 5 has the color red',
      str(circle)
    )
    circle.resize(2)
    self.assertEqual(
      'A circle of radius 10 has the color red',
      str(circle)
    )
```
