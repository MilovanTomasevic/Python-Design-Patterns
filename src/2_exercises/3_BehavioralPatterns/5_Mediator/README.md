# Mediator Coding Exercise / Bài tập Mediator

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Mediator Coding Exercise
Our system has any number of instances of `Participant`  classes. Each Participant has a `value` integer attribute, initially zero.

A participant can `say()`  a particular value, which is broadcast to all other participants. At this point in time, every other participant is obliged to increase their `value`  by the value being broadcast.

Example:
- Two participants start with values 0 and 0 respectively
- Participant 1 broadcasts the value 3. We now have Participant 1 value = 0, Participant 2 value = 3
- Participant 2 broadcasts the value 2. We now have Participant 1 value = 2, Participant 2 value = 3

---

<a id="vi"></a>
## Tiếng Việt

### Bài tập Mediator
Hệ thống của chúng ta có bất kỳ số lượng instance nào của class `Participant`. Mỗi Participant có một thuộc tính số nguyên `value`, ban đầu bằng 0.

Một participant có thể `say()` một giá trị cụ thể, giá trị này được broadcast đến tất cả participant khác. Tại thời điểm đó, mọi participant khác phải tăng `value` của mình thêm giá trị vừa được broadcast.

Ví dụ:
- Hai participant bắt đầu với giá trị lần lượt là 0 và 0
- Participant 1 broadcast giá trị 3. Lúc này Participant 1 có value = 0, Participant 2 có value = 3
- Participant 2 broadcast giá trị 2. Lúc này Participant 1 có value = 2, Participant 2 có value = 3
