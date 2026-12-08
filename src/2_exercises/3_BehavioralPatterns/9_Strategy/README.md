# Strategy Coding Exercise / Bài tập Strategy

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Strategy Coding Exercise
Consider the quadratic equation and its canonical solution - [wiki](https://en.wikipedia.org/wiki/Quadratic_equation):

ax^{2}+bx+c=0

![](https://miprofe.com/wp-content/uploads/2020/05/roots_quadratic_equation.jpg)


The part b^2-4*a*c is called the discriminant. Suppose we want to provide an API with two different strategies for calculating the discriminant:

1. In `OrdinaryDiscriminantStrategy` , If the discriminant is negative, we return it as-is. This is OK, since our main API returns `Complex`  numbers anyway.

2. In `RealDiscriminantStrategy` , if the discriminant is negative, the return value is NaN (not a number). NaN propagates throughout the calculation, so the equation solver gives two NaN values. In Python, you make such a number with `float('nan')`.

Please implement both of these strategies as well as the equation solver itself. With regards to plus-minus in the formula, please return the + result as the first element and - as the second. Note that the `solve()` method is expected to return complex values.

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Strategy
Xét phương trình bậc hai và nghiệm chính tắc của nó - [wiki](https://en.wikipedia.org/wiki/Quadratic_equation):

ax^{2}+bx+c=0

![](https://miprofe.com/wp-content/uploads/2020/05/roots_quadratic_equation.jpg)


Phần b^2-4*a*c được gọi là biệt thức (discriminant). Giả sử chúng ta muốn cung cấp một API với hai strategy khác nhau để tính biệt thức:

1. Trong `OrdinaryDiscriminantStrategy`, nếu biệt thức âm, ta trả về nguyên giá trị đó. Điều này ổn vì API chính của chúng ta vốn trả về các số `Complex`.

2. Trong `RealDiscriminantStrategy`, nếu biệt thức âm, giá trị trả về là NaN (not a number). NaN lan truyền qua toàn bộ phép tính, nên bộ giải phương trình cho ra hai giá trị NaN. Trong Python, bạn tạo số như vậy bằng `float('nan')`.

Hãy triển khai cả hai strategy này cùng với bộ giải phương trình. Về phần cộng-trừ trong công thức, hãy trả về kết quả + ở phần tử thứ nhất và - ở phần tử thứ hai. Lưu ý rằng phương thức `solve()` được kỳ vọng trả về các giá trị phức (complex).
