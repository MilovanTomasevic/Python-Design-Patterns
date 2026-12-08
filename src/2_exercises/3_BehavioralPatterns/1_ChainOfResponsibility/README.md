# Chain of Responsibility Coding Exercise / Bài tập Chain of Responsibility

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Chain of Responsibility Coding Exercise
You are given a game scenario with classes Goblin and GoblinKing. Please implement the following rules:

- A goblin has base 1 attack/1 defense (1/1), a goblin king is 3/3.
- When the Goblin King is in play, every other goblin gets +1 Attack.
- Goblins get +1 to Defense for every other Goblin in play (a GoblinKing is a Goblin!).

Example:

- Suppose you have 3 ordinary goblins in play. Each one is a 1/3 (1/1 + 0/2 defense bonus).
- A goblin king comes into play. Now every goblin is a 2/4 (1/1 + 0/3 defense bonus from each other + 1/0 from goblin king)

The state of all the goblins has to be consistent as goblins are added and removed from the game.

Here is an example of the kind of test that will be run on the system:

```py
class FirstTestSuite(unittest.TestCase):
    def test(self):
        game = Game()
        goblin = Goblin(game)
        game.creatures.append(goblin)
 
        self.assertEqual(1, goblin.attack)
        self.assertEqual(1, goblin.defense)
```

*Note*: creature removal (unsubscription) does not need to be implemented.

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Chain of Responsibility
Bạn được cung cấp một tình huống game với các class Goblin và GoblinKing. Hãy triển khai các quy tắc sau:

- Một goblin có chỉ số cơ bản 1 attack/1 defense (1/1), một goblin king là 3/3.
- Khi Goblin King có mặt trên bàn, mọi goblin khác được +1 Attack.
- Goblin được +1 Defense cho mỗi Goblin khác trên bàn (GoblinKing cũng là Goblin!).

Ví dụ:

- Giả sử có 3 goblin thường trên bàn. Mỗi con là 1/3 (1/1 + 0/2 bonus defense).
- Một goblin king xuất hiện. Lúc này mọi goblin là 2/4 (1/1 + 0/3 bonus defense từ mỗi con khác + 1/0 từ goblin king)

Trạng thái của tất cả goblin phải nhất quán khi goblin được thêm vào và loại bỏ khỏi game.

Đây là ví dụ về loại test sẽ được chạy trên hệ thống:

```py
class FirstTestSuite(unittest.TestCase):
    def test(self):
        game = Game()
        goblin = Goblin(game)
        game.creatures.append(goblin)
 
        self.assertEqual(1, goblin.attack)
        self.assertEqual(1, goblin.defense)
```

*Lưu ý*: không cần triển khai việc loại bỏ sinh vật (unsubscription).
