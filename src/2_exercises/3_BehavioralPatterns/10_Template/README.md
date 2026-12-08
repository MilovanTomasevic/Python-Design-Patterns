# Template Method Coding Exercise / Bài tập Template Method

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Template Method Coding Exercise
Imagine a typical collectible card game which has cards representing creatures. Each creature has two values: Attack and Health. Creatures can fight each other, dealing their Attack damage, thereby reducing their opponent's health.

The class CardGame implements the logic for two creatures fighting one another. However, the exact mechanics of how damage is dealt is different:

- `TemporaryCardDamage` : In some games (e.g., Magic: the Gathering), unless the creature has been killed, its health returns to the original value at the end of combat.
- `PermanentCardDamage` : In other games (e.g., Hearthstone), health damage persists.

You are asked to implement classes `TemporaryCardDamageGame`  and `PermanentCardDamageGame`  that would allow us to simulate combat between creatures.

Some examples:
- With temporary damage, creatures 1/2 and 1/3 can never kill one another. With permanent damage, second creature will win after 2 rounds of combat.
- With either temporary or permanent damage, two 2/2 creatures kill one another.

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Template Method
Hãy tưởng tượng một game thẻ sưu tầm điển hình, trong đó các lá bài đại diện cho sinh vật. Mỗi sinh vật có hai chỉ số: Attack và Health. Sinh vật có thể chiến đấu với nhau, gây sát thương bằng Attack của mình, từ đó làm giảm health của đối thủ.

Class CardGame triển khai logic để hai sinh vật đánh nhau. Tuy nhiên, cơ chế chính xác của việc gây sát thương lại khác nhau:

- `TemporaryCardDamage`: Trong một số game (ví dụ Magic: the Gathering), trừ khi sinh vật đã bị giết, health của nó trở về giá trị ban đầu khi kết thúc trận đánh.
- `PermanentCardDamage`: Trong các game khác (ví dụ Hearthstone), sát thương lên health được giữ lại.

Bạn được yêu cầu triển khai các class `TemporaryCardDamageGame` và `PermanentCardDamageGame` để có thể mô phỏng trận chiến giữa các sinh vật.

Một số ví dụ:
- Với sát thương tạm thời, sinh vật 1/2 và 1/3 không bao giờ giết được nhau. Với sát thương vĩnh viễn, sinh vật thứ hai sẽ thắng sau 2 lượt chiến đấu.
- Với cả sát thương tạm thời lẫn vĩnh viễn, hai sinh vật 2/2 giết được nhau.
