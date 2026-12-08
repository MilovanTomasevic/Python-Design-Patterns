# Observer Coding Exercise / Bài tập Observer

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Observer Coding Exercise
Imagine a game where one or more rats can attack a player. Each individual rat has an initial `attack` value of 1. However, rats `attack` as a swarm, so each rat's attack value is actually equal to the total number of rats in play.

Given that a rat enters play through the initializer and leaves play (dies) via its `__exit__` method, please implement the Game and Rat classes so that, at any point in the game, the Attack value of a rat is always consistent.

Here's a sample unit test your code should pass:

```py
def test_three_rats_one_dies(self):
    game = Game()
 
    rat = Rat(game)
    self.assertEqual(1, rat.attack)
 
    rat2 = Rat(game)
    self.assertEqual(2, rat.attack)
    self.assertEqual(2, rat2.attack)
 
    with Rat(game) as rat3:
        self.assertEqual(3, rat.attack)
        self.assertEqual(3, rat2.attack)
        self.assertEqual(3, rat3.attack)
 
    self.assertEqual(2, rat.attack)
    self.assertEqual(2, rat2.attack)
```

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Observer
Hãy tưởng tượng một game trong đó một hoặc nhiều con chuột có thể tấn công người chơi. Mỗi con chuột ban đầu có `attack` bằng 1. Tuy nhiên, chuột `attack` theo bầy, nên giá trị attack của mỗi con chuột thực chất bằng tổng số chuột trên bàn.

Biết rằng một con chuột vào bàn thông qua hàm khởi tạo và rời bàn (chết) thông qua phương thức `__exit__`, hãy triển khai các class Game và Rat sao cho tại bất kỳ thời điểm nào trong game, giá trị Attack của một con chuột luôn nhất quán.

Đây là một unit test mẫu mà code của bạn cần phải pass:

```py
def test_three_rats_one_dies(self):
    game = Game()
 
    rat = Rat(game)
    self.assertEqual(1, rat.attack)
 
    rat2 = Rat(game)
    self.assertEqual(2, rat.attack)
    self.assertEqual(2, rat2.attack)
 
    with Rat(game) as rat3:
        self.assertEqual(3, rat.attack)
        self.assertEqual(3, rat2.attack)
        self.assertEqual(3, rat3.attack)
 
    self.assertEqual(2, rat.attack)
    self.assertEqual(2, rat2.attack)
```
