# Factory Coding Exercise / Bài tập Factory

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Factory Coding Exercise
You are given a class called `Person` . The person has two attributes: `id` , and `name` .

Please implement a  `PersonFactory` that has a non-static  `create_person()`  method that takes a person's name and return a person initialized with this name and an id.

The `id` of the person should be set as a 0-based index of the object created. So, the first person the factory makes should have Id=0, second Id=1 and so on.

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Factory
Bạn được cung cấp một class tên là `Person`. Person có hai thuộc tính: `id` và `name`.

Hãy triển khai `PersonFactory` có một phương thức không tĩnh `create_person()` nhận vào tên của một người và trả về một đối tượng person được khởi tạo với tên đó cùng một id.

`id` của person phải được gán theo chỉ số bắt đầu từ 0 của đối tượng được tạo. Nghĩa là người đầu tiên factory tạo ra có Id=0, người thứ hai có Id=1, v.v.
