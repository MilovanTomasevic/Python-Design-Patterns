# Facade Coding Exercise / Bài tập Facade

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Facade Coding Exercise
A `magic square` is a square matrix of numbers where the sum in each row, each column, and each of the diagonals is the same.

You are given a system of 3 classes that can be used to make a magic square. The classes are:

- *Generator*: this class generates a 1-dimensional list of random digits in range 1 to 9.
- *Splitter*: this class takes a 2D list and splits it into all possible arrangements of 1D lists. It gives you the columns, the rows and the two diagonals.
- *Verifier*: this class takes a 2D list and verifies that the sum of elements in every sublist is the same.

Please implement a Facade class called `MagicSquareGenerator`  which simply generates the magic square of a given size.

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Facade
`Magic square` (hình vuông ma thuật) là một ma trận vuông các con số trong đó tổng của mỗi hàng, mỗi cột và mỗi đường chéo đều bằng nhau.

Bạn được cung cấp một hệ thống gồm 3 class có thể dùng để tạo magic square. Các class gồm:

- *Generator*: class này tạo một danh sách 1 chiều gồm các chữ số ngẫu nhiên trong khoảng 1 đến 9.
- *Splitter*: class này nhận vào một danh sách 2 chiều và tách nó thành tất cả các cách sắp xếp có thể của các danh sách 1 chiều. Nó trả về các cột, các hàng và hai đường chéo.
- *Verifier*: class này nhận vào một danh sách 2 chiều và kiểm tra rằng tổng các phần tử trong mọi danh sách con là như nhau.

Hãy triển khai một class Facade tên là `MagicSquareGenerator`, class này chỉ đơn giản tạo ra magic square với kích thước cho trước.
