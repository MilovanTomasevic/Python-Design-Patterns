# Composite Coding Exercise / Bài tập Composite

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Composite Coding Exercise

Consider the code presented below. We have two classes called SingleValue and ManyValues. SingleValue stores just one numeric value, but ManyValues can store either numeric values or SingleValue objects.

You are asked to give both SingleValue and ManyValues a property member called sum that returns a sum of all the values that the object contains. Please ensure that there is only a single method that realizes the property sum, not multiple methods.

Here is a sample unit test:

```py
class FirstTestSuite(unittest.TestCase):
    def test(self):
        single_value = SingleValue(11)
        other_values = ManyValues()
        other_values.append(22)
        other_values.append(33)
        # make a list of all values
        all_values = ManyValues()
        all_values.append(single_value)
        all_values.append(other_values)
        self.assertEqual(all_values.sum, 66)
```

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Composite

Hãy xem đoạn code được trình bày bên dưới. Chúng ta có hai class tên là SingleValue và ManyValues. SingleValue chỉ lưu một giá trị số, còn ManyValues có thể lưu các giá trị số hoặc các đối tượng SingleValue.

Bạn được yêu cầu thêm cho cả SingleValue và ManyValues một property tên là sum, trả về tổng của tất cả các giá trị mà đối tượng chứa. Hãy đảm bảo chỉ có một phương thức duy nhất hiện thực property sum, không phải nhiều phương thức.

Đây là một unit test mẫu:

```py
class FirstTestSuite(unittest.TestCase):
    def test(self):
        single_value = SingleValue(11)
        other_values = ManyValues()
        other_values.append(22)
        other_values.append(33)
        # make a list of all values
        all_values = ManyValues()
        all_values.append(single_value)
        all_values.append(other_values)
        self.assertEqual(all_values.sum, 66)
```
