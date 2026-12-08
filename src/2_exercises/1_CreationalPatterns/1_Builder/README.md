# Builder Coding Exercise / Bài tập Builder

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Builder Coding Exercise

You are asked to implement the Builder design pattern for rendering simple chunks of code.

Sample use of the builder you are asked to create:

```py
cb = CodeBuilder('Person').add_field('name', '""') \
                          .add_field('age', '0')
print(cb)
```

The expected output of the above code is:

```py
class Person:
  def __init__(self):
    self.name = ""
    self.age = 0
```

Please observe the same placement of spaces and indentation.

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Builder

Bạn được yêu cầu triển khai mẫu thiết kế Builder để tạo ra các đoạn code đơn giản.

Ví dụ sử dụng builder mà bạn cần tạo:

```py
cb = CodeBuilder('Person').add_field('name', '""') \
                          .add_field('age', '0')
print(cb)
```

Kết quả mong đợi của đoạn code trên là:

```py
class Person:
  def __init__(self):
    self.name = ""
    self.age = 0
```

Vui lòng giữ nguyên vị trí khoảng trắng và thụt lề.
