# Flyweight Coding Exercise / Bài tập Flyweight

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Flyweight Coding Exercise
You are given a class called `Sentence` , which takes a string such as `'hello world'`. You need to provide an interface such that the indexer returns a flyweight that can be used to capitalize a particular word in the sentence.

Typical use would be something like:

```py
sentence = Sentence('hello world')
sentence[1].capitalize = True
print(sentence)  # writes "hello WORLD"
```

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Flyweight
Bạn được cung cấp một class tên là `Sentence`, nhận vào một chuỗi như `'hello world'`. Bạn cần cung cấp một interface sao cho toán tử index trả về một flyweight có thể dùng để viết hoa một từ cụ thể trong câu.

Cách dùng điển hình sẽ giống như sau:

```py
sentence = Sentence('hello world')
sentence[1].capitalize = True
print(sentence)  # writes "hello WORLD"
```
