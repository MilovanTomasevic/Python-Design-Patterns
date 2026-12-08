# Bridge Coding Exercise / Bài tập Bridge

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Bridge Coding Exercise
You are given an example of an inheritance hierarchy which results in Cartesian-product duplication.

Please refactor this hierarchy, giving the base class `Shape`  a constructor that takes an interface `Renderer`  defined as

```py
class Renderer(ABC):
    @property
    def what_to_render_as(self):
        return None
```

as well as `VectorRenderer`  and `RasterRenderer`  classes. Each inheritor of the `Shape`  abstract class should have a constructor that takes a `Renderer`  such that, subsequently, each constructed object's `__str__()`  operates correctly, for example,

`str(Triangle(RasterRenderer()) # returns "Drawing Triangle as pixels" `

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Bridge
Bạn được cung cấp một ví dụ về cây kế thừa dẫn đến sự trùng lặp theo tích Descartes.

Hãy refactor cây kế thừa này: cho class cơ sở `Shape` một constructor nhận vào interface `Renderer` được định nghĩa như sau

```py
class Renderer(ABC):
    @property
    def what_to_render_as(self):
        return None
```

cùng với các class `VectorRenderer` và `RasterRenderer`. Mỗi lớp kế thừa từ class trừu tượng `Shape` phải có constructor nhận vào một `Renderer` sao cho `__str__()` của mỗi đối tượng được tạo hoạt động đúng, ví dụ:

`str(Triangle(RasterRenderer()) # returns "Drawing Triangle as pixels" `
