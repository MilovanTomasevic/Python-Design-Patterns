# Python Design Patterns / Mẫu thiết kế trong Python

[English](#english) | [Tiếng Việt](#tiếng-việt)

<a id="english"></a>
## English

### Description

- This repository contains an overview of the Gang of Four (GoF) design patterns with modern-day variations, adjustments, and discussions in Python.

### Learning Objectives

- SOLID Design Principles:
  - [Single Responsibility Principle](/src/1_patterns/1_SOLIDDesignPrinciples/1_SingleResponsibility/srp.py)
  - [Open-Closed Principle](/src/1_patterns/1_SOLIDDesignPrinciples/2_Open-Closed/ocp.py)
  - [Liskov Substitution Principle](/src/1_patterns/1_SOLIDDesignPrinciples/3_LiskovSubstitution/lsp.py)
  - [Interface Segregation Principle](/src/1_patterns/1_SOLIDDesignPrinciples/4_InterfaceSegregation/isp.py)
  - [Dependency Inversion Principle](/src/1_patterns/1_SOLIDDesignPrinciples/5_DependencyInversion/dip.py)
- Creational Design Patterns:
  - [Builder](/src/1_patterns/2_CreationalPatterns/1_Builder/)
    - A builder is a separate component for building an object
    - Can either give builder an initializer or return it via a static function
    - To make builder fluent, return self
    - Different facets of an object can be built with different builders working in tandem via a base class
  - [Factories (Factory Method and Abstract Factory)](/src/1_patterns/2_CreationalPatterns/2_Factories/)
    - A factory method is a static method that creates object
    - A factory is an entity that can take care of object creation
    - A factory can be external or reside inside the object as an inner class
    - Hierarchies of factories can be used to create related objects
  - [Prototype](/src/1_patterns/2_CreationalPatterns/3_Prototype/)
    - To implement a prototype, partially construct an object and store it somewhere
    - Deep copy the prototype
    - Customize the resulting instance
    - A factory provides a convenient API for using prototypes
  - [Singleton](/src/1_patterns/2_CreationalPatterns/4_Singleton/)
    - Different realizations of Singleton: custom allocator, decorator, metaclass
    - Laziness is easy, just init on first request
    - Monostate variation
    - Testability issues
- Structural Design Patterns:
  - [Adapter](/src/1_patterns/3_StructuralPatterns/1_Adapter/)
    - Implementing an Adapter is easy
    - Determine the API you have and the API you need
    - Create a component which aggregates (has a reference to, ...) the adaptee
    - Intermediate representations can pile up: use caching and other optimizations
  - [Bridge](/src/1_patterns/3_StructuralPatterns/2_Bridge/1_bridge.py)
    - Decouple abstraction from implementation
    - Both can exist as hierarchies
    - A stronger form of encapsulation
  - [Composite](/src/1_patterns/3_StructuralPatterns/3_Composite/)
    - Objects can use other objects via inheritance/composition
    - Some composed and singular objects need similar/identical behaviors
    - Composite design pattern lets us treat both types of objects uniformly
    - Python supports iteration with \_\_iter\_\_ and Iterable ABC
    - A single object can itself iterable by yielding self from \_\_iter\_\_
  - [Decorator](/src/1_patterns/3_StructuralPatterns/4_Decorator/)
    - A decorator keeps the reference to the decorated object(s)
    - Adds utility attributes and methods to augment the object's features
    - May or may not forward calls to the underlying object
    - Proxying of underlying calls can be done dynamically
    - Python's functional decorators wrap functions; no direct relation to the GoF Decorator Pattern
  - [Façade](/src/1_patterns/3_StructuralPatterns/5_Facade/1_facade.py/)
    - Build a Facade to provide a simplified API over a set of classes
    - May wish to (optionally) expose internals through the facade
    - May allow users to 'escalate' to use more complex API
  - [Flyweight](/src/1_patterns/3_StructuralPatterns/6_Flyweight/)
    - Store common data externally
    - Specify an index or a reference into the external data store
    - Define the idea of 'ranges' on homogeneuous collections and store data related to those ranges
  - [Proxy](/src/1_patterns/3_StructuralPatterns/7_Proxy/)
    - A proxy has the same interface as underlying object
    - To create a proxy, simple replicate the existing interface of an object
    - Add relevant functionality to the redefined member functions
    - Different proxies (communications, logging, caching, etc.) have completely different behaviors
- Behavioral Design Patterns
  - [Chain of Responsibility](/src/1_patterns/4_BehavioralPatterns/1_ChainOfResponsibility/)
    - Chain of responsibility can be implemented as a chain of references or
      a centralized construct
    - Enlist objects in the chain, possibly controlling their order
    - Object removal from chain (e.g., \_\_exit\_\_)
  - [Command](/src/1_patterns/4_BehavioralPatterns/2_Command/)
    - Encapsulate all details of an operation in a separate object
    - Define instruction for applything the command (either in the command itself, or elsewhere)
    - Optionally define instructions for undoing the command
    - Can create composite commands (a.k.a. macros)
  - [Interpreter](/src/1_patterns/4_BehavioralPatterns/3_Interpreter/)
    - Barring simple cases, an interpreter acts in two stages
    - Lexing turns text into a set of tokens
    - Parsing tokens into meaningful construct
  - [Iterator](/src/1_patterns/4_BehavioralPatterns/4_Iterator/)
    - An iterator specified how you can traverse an object
    - Stateful iterators cannot be recursive
    - yield allows for much more succinct iteration
  - [Mediator](/src/1_patterns/4_BehavioralPatterns/5_Mediator/)
    - Create the mediator and have each object in the system refer to it
      - E.g., in a property
    - Mediator engages in bidirectional communication with its connected components
    - Mediator has functions the components can call
    - Components have functions the mediator can call
    - Event processing (e.g., Rx) libraries make communication easier to implement
  - [Memento](/src/1_patterns/4_BehavioralPatterns/6_Memento/)
    - Mementos are used to roll back states arbitrarily
    - A memento is simply a token/handle class with typically no function of its own
    - A memento is not required to expose directly the state(s) to which it reverts the system
    - Can be used to implement undo/redo
  - [Observer](/src/1_patterns/4_BehavioralPatterns/7_Observer/)
    - Observer is an intrusive approach: an observable must provide an event to subscribe to
    - Subsciption and unsubscription with additional/removal of items in list
    - Property notifications are easy: dependent property notifications are tricky
  - [State](/src/1_patterns/4_BehavioralPatterns/8_State/)
    - Given sufficient complexity, it pays to formally define possible states and events/triggers
    - Can define
      - State entry/exit behaviors
      - Action when a particular event causes a transition
      - Guard conditions enabling/disabling a transition
      - Default action when no transitions are found for an event
  - [Strategy](/src/1_patterns/4_BehavioralPatterns/9_Strategy/1_strategy.py/)
    - Define an algorithm at a high level
    - Define the interface you expect each strategy to follow
    - Provide for dynamic composition of strategies in the resulting object
  - [Template](/src/1_patterns/4_BehavioralPatterns/10_Template/1_template_method.py/)
    - Define an algorithm at a high level in parent class
    - Define constituent parts as abstract methods/properties
    - Inherit the algorthm class, providing the necessary ovverides
  - [Visitor](/src/1_patterns/4_BehavioralPatterns/11_Visitor/)
    - OOP double-dispatch approach is not necessary in Python
    - Make a visitor, decorating each 'overload' with @visitor
    - Call visit() and the entire structure gets traversed


### My TOP #11 Methods of Patterns

|  No |                                                  Name                                                 |                                                           Exercise                                                           |                                                        Test                                                        |                                                                                                                  Description                                                                                                                 |
|:---:|:-----------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|  1. | [ Adapter](/src/1_patterns/3_StructuralPatterns/1_Adapter/)                                           | [ Text and Exercise for Adapter](/src/2_exercises/2_StructuralPatterns/1_Adapter/)                                           | [Test Adapter](/tests/2_StructuralPatterns/1_Adapter/test_adapter.py/)                                             | Allows objects with incompatible interfaces to collaborate.                                                                                                                                                                                  |
|  2. | [ Builder](/src/1_patterns/2_CreationalPatterns/1_Builder/)                                           | [ Text and Exercise for Builder](/src/2_exercises/1_CreationalPatterns/1_Builder/)                                           | [Test Builder](/tests/1_CreationalPatterns/1_Builder/test_builder.py/)                                             | Lets you construct complex objects step by step. The pattern allows you to produce different types and representations of an object using the same construction code.                                                                        |
|  3. | [ Command](/src/1_patterns/4_BehavioralPatterns/2_Command/)                                           | [ Text and Exercise for Command](/src/2_exercises/3_BehavioralPatterns/2_Command/)                                           | [Test Command](/tests/3_BehavioralPatterns/2_Command/test_command.py/)                                             | Turns a request into a stand-alone object that contains all information about the request. This transformation lets you parameterize methods with different requests, delay or queue a request's execution, and support undoable operations. |
|  4. | [ Decorator](/src/1_patterns/3_StructuralPatterns/4_Decorator/)                                       | [ Text and Exercise for Decorator](/src/2_exercises/2_StructuralPatterns/4_Decorator/)                                       | [Test Decorator](tests/2_StructuralPatterns/4_Decorator/test_decorator.py/)                                        | Lets you attach new behaviors to objects by placing these objects inside special wrapper objects that contain the behaviors.                                                                                                                 |
|  5. | [ Factories (Factory Method and Abstract Factory)](/src/1_patterns/2_CreationalPatterns/2_Factories/) | [ Text and Exercise for Factories (Factory Method and Abstract Factory)](/src/2_exercises/1_CreationalPatterns/2_Factories/) | [Test Factories (Factory Method and Abstract Factory)](/tests/1_CreationalPatterns/2_Factories/test_factories.py/) | Provides an interface for creating objects in a superclass, but allows subclasses to alter the type of objects that will be created. Abstract - Lets you produce families of related objects without specifying their concrete classes.      |
|  6. | [ Iterator](/src/1_patterns/4_BehavioralPatterns/4_Iterator/)                                         | [ Text and Exercise for Iterator](/src/2_exercises/3_BehavioralPatterns/4_Iterator/)                                         | [Test Iterator](/tests/3_BehavioralPatterns/4_Iterator/test_iterator.py/)                                          | Lets you traverse elements of a collection without exposing its underlying representation (list, stack, tree, etc.).                                                                                                                         |
|  7. | [ Observer](/src/1_patterns/4_BehavioralPatterns/7_Observer/)                                         | [ Text and Exercise for Observer](/src/2_exercises/3_BehavioralPatterns/7_Observer/)                                         | [Test Observer](/tests/3_BehavioralPatterns/7_Observer/test_observer.py/)                                          | Lets you define a subscription mechanism to notify multiple objects about any events that happen to the object they're observing.                                                                                                            |
|  8. | [ Prototype](/src/1_patterns/2_CreationalPatterns/3_Prototype/)                                       | [ Textand Exercise for Prototype](/src/2_exercises/1_CreationalPatterns/3_Prototype/)                                        | [Test Prototype](/tests/1_CreationalPatterns/3_Prototype/test_prototype.py/)                                       | Lets you copy existing objects without making your code dependent on their classes.                                                                                                                                                          |
|  9. | [ Singleton](/src/1_patterns/2_CreationalPatterns/4_Singleton/)                                       | [ Textand Exercise for Singleton](/src/2_exercises/1_CreationalPatterns/4_Singleton/)                                        | [Test Singleton](/tests/1_CreationalPatterns/4_Singleton/test_singleton.py/)                                       | Lets you ensure that a class has only one instance, while providing a global access point to this instance.                                                                                                                                  |
| 10. | [ Strategy](/src/1_patterns/4_BehavioralPatterns/9_Strategy/1_strategy.py/)                           | [ Text and Exercise for Strategy](/src/2_exercises/3_BehavioralPatterns/9_Strategy/)                                         | [Test Strategy](tests/3_BehavioralPatterns/9_Strategy/test_strategy.py/)                                           | Lets you define a family of algorithms, put each of them into a separate class, and make their objects interchangeable.                                                                                                                      |
| 11. | [ Template](/src/1_patterns/4_BehavioralPatterns/10_Template/1_template_method.py/)                   | [ Text and Exercise for Template](/src/2_exercises/3_BehavioralPatterns/10_Template/)                                        | [Test Template](/tests/3_BehavioralPatterns/10_Template/test_template_method.py/)                                  | Defines the skeleton of an algorithm in the superclass but lets subclasses override specific steps of the algorithm without changing its structure.                                                                                          |

### Awknowledgements

- Course work and notes from Udemy course by Dmitri Nesteruk.

### Author

- **MT** - [milovantomasevic.com](https://milovantomasevic.com)

- Certificate of Completion – Udemy - [See credential](https://www.udemy.com/certificate/UC-c9139435-41e7-4038-aa8b-1a2573b5de98/)

![Certificate of Completion – Udemy](/cert/cert.jpg)

---

<a id="vi"></a>
## Tiếng Việt

### Mô tả

- Kho lưu trữ này chứa phần tổng quan về các mẫu thiết kế của Gang of Four (GoF) cùng những biến thể, điều chỉnh hiện đại và các thảo luận bằng Python.

### Mục tiêu học tập

- Nguyên lý thiết kế SOLID:
  - [Nguyên lý trách nhiệm đơn nhất](/src/1_patterns/1_SOLIDDesignPrinciples/1_SingleResponsibility/srp.py)
  - [Nguyên lý mở-đóng](/src/1_patterns/1_SOLIDDesignPrinciples/2_Open-Closed/ocp.py)
  - [Nguyên lý thay thế Liskov](/src/1_patterns/1_SOLIDDesignPrinciples/3_LiskovSubstitution/lsp.py)
  - [Nguyên lý phân tách interface](/src/1_patterns/1_SOLIDDesignPrinciples/4_InterfaceSegregation/isp.py)
  - [Nguyên lý đảo ngược phụ thuộc](/src/1_patterns/1_SOLIDDesignPrinciples/5_DependencyInversion/dip.py)
- Mẫu thiết kế khởi tạo (Creational):
  - [Builder](/src/1_patterns/2_CreationalPatterns/1_Builder/)
    - Builder là một thành phần riêng biệt dùng để xây dựng một đối tượng
    - Có thể truyền cho builder một bộ khởi tạo hoặc trả về nó qua một hàm static
    - Để builder có thể nối chuỗi (fluent), hãy trả về self
    - Các khía cạnh khác nhau của một đối tượng có thể được xây dựng bằng các builder khác nhau phối hợp với nhau qua một lớp cơ sở
  - [Factories (Factory Method và Abstract Factory)](/src/1_patterns/2_CreationalPatterns/2_Factories/)
    - Factory method là một phương thức static dùng để tạo đối tượng
    - Factory là một thực thể có thể đảm nhận việc tạo đối tượng
    - Factory có thể nằm bên ngoài hoặc nằm bên trong đối tượng dưới dạng inner class
    - Có thể dùng các cây phân cấp factory để tạo các đối tượng có liên quan
  - [Prototype](/src/1_patterns/2_CreationalPatterns/3_Prototype/)
    - Để triển khai prototype, hãy xây dựng một phần đối tượng và lưu nó ở đâu đó
    - Sao chép sâu (deep copy) prototype
    - Tùy chỉnh instance thu được
    - Factory cung cấp API tiện lợi để sử dụng prototype
  - [Singleton](/src/1_patterns/2_CreationalPatterns/4_Singleton/)
    - Các cách hiện thực Singleton khác nhau: custom allocator, decorator, metaclass
    - Khởi tạo lười rất dễ, chỉ cần init ở lần yêu cầu đầu tiên
    - Biến thể Monostate
    - Các vấn đề về khả năng kiểm thử
- Mẫu thiết kế cấu trúc (Structural):
  - [Adapter](/src/1_patterns/3_StructuralPatterns/1_Adapter/)
    - Triển khai Adapter rất dễ
    - Xác định API bạn đang có và API bạn cần
    - Tạo một thành phần tổng hợp (giữ tham chiếu đến, ...) adaptee
    - Các biểu diễn trung gian có thể chồng chất: hãy dùng caching và các tối ưu khác
  - [Bridge](/src/1_patterns/3_StructuralPatterns/2_Bridge/1_bridge.py)
    - Tách abstraction khỏi implementation
    - Cả hai đều có thể tồn tại dưới dạng cây phân cấp
    - Một hình thức đóng gói mạnh hơn
  - [Composite](/src/1_patterns/3_StructuralPatterns/3_Composite/)
    - Các đối tượng có thể dùng đối tượng khác qua kế thừa/tổng hợp
    - Một số đối tượng tổng hợp và đối tượng đơn cần hành vi tương tự/giống hệt nhau
    - Mẫu thiết kế Composite cho phép ta xử lý cả hai loại đối tượng một cách thống nhất
    - Python hỗ trợ lặp với \_\_iter\_\_ và Iterable ABC
    - Một đối tượng đơn có thể tự lặp bằng cách yield self từ \_\_iter\_\_
  - [Decorator](/src/1_patterns/3_StructuralPatterns/4_Decorator/)
    - Decorator giữ tham chiếu đến (các) đối tượng được trang trí
    - Thêm các thuộc tính và phương thức tiện ích để mở rộng tính năng của đối tượng
    - Có thể chuyển tiếp hoặc không chuyển tiếp các lời gọi đến đối tượng bên dưới
    - Việc proxy các lời gọi bên dưới có thể được thực hiện động
    - Decorator hàm của Python bao bọc các hàm; không liên quan trực tiếp đến mẫu Decorator của GoF
  - [Façade](/src/1_patterns/3_StructuralPatterns/5_Facade/1_facade.py/)
    - Xây dựng Facade để cung cấp API đơn giản hơn trên một tập hợp class
    - Có thể (tùy chọn) để lộ chi tiết bên trong qua facade
    - Có thể cho phép người dùng "nâng cấp" để dùng API phức tạp hơn
  - [Flyweight](/src/1_patterns/3_StructuralPatterns/6_Flyweight/)
    - Lưu dữ liệu dùng chung ở bên ngoài
    - Chỉ định một chỉ số hoặc tham chiếu vào kho dữ liệu bên ngoài
    - Định nghĩa ý tưởng "khoảng" (ranges) trên các collection đồng nhất và lưu dữ liệu liên quan đến các khoảng đó
  - [Proxy](/src/1_patterns/3_StructuralPatterns/7_Proxy/)
    - Proxy có cùng interface với đối tượng bên dưới
    - Để tạo proxy, chỉ cần sao chép interface hiện có của một đối tượng
    - Thêm chức năng phù hợp vào các phương thức thành viên được định nghĩa lại
    - Các proxy khác nhau (truyền thông, logging, caching, v.v.) có hành vi hoàn toàn khác nhau
- Mẫu thiết kế hành vi (Behavioral)
  - [Chain of Responsibility](/src/1_patterns/4_BehavioralPatterns/1_ChainOfResponsibility/)
    - Chain of Responsibility có thể được triển khai dưới dạng chuỗi tham chiếu hoặc
      một cấu trúc tập trung
    - Đưa các đối tượng vào chuỗi, có thể kiểm soát thứ tự của chúng
    - Loại bỏ đối tượng khỏi chuỗi (ví dụ \_\_exit\_\_)
  - [Command](/src/1_patterns/4_BehavioralPatterns/2_Command/)
    - Đóng gói toàn bộ chi tiết của một thao tác trong một đối tượng riêng
    - Định nghĩa hướng dẫn áp dụng lệnh (ngay trong lệnh hoặc ở nơi khác)
    - Tùy chọn định nghĩa hướng dẫn hoàn tác lệnh
    - Có thể tạo các lệnh tổng hợp (còn gọi là macro)
  - [Interpreter](/src/1_patterns/4_BehavioralPatterns/3_Interpreter/)
    - Trừ các trường hợp đơn giản, interpreter hoạt động theo hai giai đoạn
    - Lexing biến văn bản thành một tập token
    - Phân tích cú pháp các token thành cấu trúc có nghĩa
  - [Iterator](/src/1_patterns/4_BehavioralPatterns/4_Iterator/)
    - Iterator quy định cách bạn có thể duyệt một đối tượng
    - Các iterator có trạng thái không thể đệ quy
    - yield cho phép lặp ngắn gọn hơn nhiều
  - [Mediator](/src/1_patterns/4_BehavioralPatterns/5_Mediator/)
    - Tạo mediator và cho mỗi đối tượng trong hệ thống tham chiếu đến nó
      - Ví dụ trong một property
    - Mediator tham gia giao tiếp hai chiều với các thành phần được kết nối
    - Mediator có các hàm mà các thành phần có thể gọi
    - Các thành phần có các hàm mà mediator có thể gọi
    - Các thư viện xử lý sự kiện (ví dụ Rx) giúp việc giao tiếp dễ triển khai hơn
  - [Memento](/src/1_patterns/4_BehavioralPatterns/6_Memento/)
    - Memento được dùng để khôi phục trạng thái một cách tùy ý
    - Memento chỉ đơn giản là một class token/handle, thường không có chức năng riêng
    - Memento không bắt buộc phải để lộ trực tiếp (các) trạng thái mà nó khôi phục hệ thống về
    - Có thể dùng để triển khai undo/redo
  - [Observer](/src/1_patterns/4_BehavioralPatterns/7_Observer/)
    - Observer là cách tiếp cận xâm nhập: observable phải cung cấp một sự kiện để đăng ký
    - Đăng ký và hủy đăng ký bằng cách thêm/xóa phần tử trong danh sách
    - Thông báo thuộc tính thì dễ: thông báo thuộc tính phụ thuộc thì khó
  - [State](/src/1_patterns/4_BehavioralPatterns/8_State/)
    - Với độ phức tạp đủ lớn, việc định nghĩa chính thức các trạng thái và sự kiện/kích hoạt là đáng giá
    - Có thể định nghĩa
      - Hành vi khi vào/thoát trạng thái
      - Hành động khi một sự kiện cụ thể gây ra chuyển trạng thái
      - Điều kiện bảo vệ cho phép/vô hiệu hóa một chuyển trạng thái
      - Hành động mặc định khi không tìm thấy chuyển trạng thái nào cho một sự kiện
  - [Strategy](/src/1_patterns/4_BehavioralPatterns/9_Strategy/1_strategy.py/)
    - Định nghĩa thuật toán ở mức cao
    - Định nghĩa interface mà bạn kỳ vọng mỗi strategy tuân theo
    - Cung cấp khả năng tổng hợp động các strategy trong đối tượng kết quả
  - [Template](/src/1_patterns/4_BehavioralPatterns/10_Template/1_template_method.py/)
    - Định nghĩa thuật toán ở mức cao trong lớp cha
    - Định nghĩa các phần cấu thành dưới dạng phương thức/thuộc tính trừu tượng
    - Kế thừa class thuật toán và cung cấp các phần ghi đè cần thiết
  - [Visitor](/src/1_patterns/4_BehavioralPatterns/11_Visitor/)
    - Cách tiếp cận double-dispatch của OOP không cần thiết trong Python
    - Tạo một visitor, trang trí mỗi "overload" bằng @visitor
    - Gọi visit() và toàn bộ cấu trúc sẽ được duyệt


### TOP 11 mẫu thiết kế của tôi

| STT |                                                  Tên                                                  |                                                           Bài tập                                                           |                                                        Kiểm thử                                                        |                                                                                                                  Mô tả                                                                                                                 |
|:---:|:-----------------------------------------------------------------------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------:|:------------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
|  1. | [ Adapter](/src/1_patterns/3_StructuralPatterns/1_Adapter/)                                           | [ Văn bản và bài tập cho Adapter](/src/2_exercises/2_StructuralPatterns/1_Adapter/)                                           | [Kiểm thử Adapter](/tests/2_StructuralPatterns/1_Adapter/test_adapter.py/)                                             | Cho phép các đối tượng có interface không tương thích hợp tác với nhau.                                                                                                                                                                      |
|  2. | [ Builder](/src/1_patterns/2_CreationalPatterns/1_Builder/)                                           | [ Văn bản và bài tập cho Builder](/src/2_exercises/1_CreationalPatterns/1_Builder/)                                           | [Kiểm thử Builder](/tests/1_CreationalPatterns/1_Builder/test_builder.py/)                                             | Cho phép xây dựng các đối tượng phức tạp từng bước. Mẫu này cho phép tạo ra nhiều loại và biểu diễn khác nhau của một đối tượng bằng cùng một đoạn code xây dựng.                                                                             |
|  3. | [ Command](/src/1_patterns/4_BehavioralPatterns/2_Command/)                                           | [ Văn bản và bài tập cho Command](/src/2_exercises/3_BehavioralPatterns/2_Command/)                                           | [Kiểm thử Command](/tests/3_BehavioralPatterns/2_Command/test_command.py/)                                             | Biến một yêu cầu thành một đối tượng độc lập chứa mọi thông tin về yêu cầu. Việc chuyển đổi này cho phép tham số hóa phương thức với các yêu cầu khác nhau, trì hoãn hoặc xếp hàng việc thực thi yêu cầu, và hỗ trợ các thao tác có thể hoàn tác. |
|  4. | [ Decorator](/src/1_patterns/3_StructuralPatterns/4_Decorator/)                                       | [ Văn bản và bài tập cho Decorator](/src/2_exercises/2_StructuralPatterns/4_Decorator/)                                       | [Kiểm thử Decorator](tests/2_StructuralPatterns/4_Decorator/test_decorator.py/)                                        | Cho phép gắn hành vi mới vào đối tượng bằng cách đặt các đối tượng này bên trong các đối tượng bao bọc đặc biệt chứa hành vi đó.                                                                                                             |
|  5. | [ Factories (Factory Method và Abstract Factory)](/src/1_patterns/2_CreationalPatterns/2_Factories/)   | [ Văn bản và bài tập cho Factories (Factory Method và Abstract Factory)](/src/2_exercises/1_CreationalPatterns/2_Factories/)   | [Kiểm thử Factories (Factory Method và Abstract Factory)](/tests/1_CreationalPatterns/2_Factories/test_factories.py/)   | Cung cấp interface để tạo đối tượng trong lớp cha, nhưng cho phép lớp con thay đổi loại đối tượng được tạo. Abstract - Cho phép tạo ra các họ đối tượng liên quan mà không cần chỉ định class cụ thể của chúng.                                |
|  6. | [ Iterator](/src/1_patterns/4_BehavioralPatterns/4_Iterator/)                                         | [ Văn bản và bài tập cho Iterator](/src/2_exercises/3_BehavioralPatterns/4_Iterator/)                                         | [Kiểm thử Iterator](/tests/3_BehavioralPatterns/4_Iterator/test_iterator.py/)                                          | Cho phép duyệt các phần tử của một collection mà không lộ ra biểu diễn bên dưới (list, stack, tree, v.v.).                                                                                                                                     |
|  7. | [ Observer](/src/1_patterns/4_BehavioralPatterns/7_Observer/)                                         | [ Văn bản và bài tập cho Observer](/src/2_exercises/3_BehavioralPatterns/7_Observer/)                                         | [Kiểm thử Observer](/tests/3_BehavioralPatterns/7_Observer/test_observer.py/)                                          | Cho phép định nghĩa cơ chế đăng ký để thông báo cho nhiều đối tượng về bất kỳ sự kiện nào xảy ra với đối tượng mà chúng đang quan sát.                                                                                                        |
|  8. | [ Prototype](/src/1_patterns/2_CreationalPatterns/3_Prototype/)                                       | [ Văn bản và bài tập cho Prototype](/src/2_exercises/1_CreationalPatterns/3_Prototype/)                                        | [Kiểm thử Prototype](/tests/1_CreationalPatterns/3_Prototype/test_prototype.py/)                                       | Cho phép sao chép các đối tượng hiện có mà không làm code của bạn phụ thuộc vào class của chúng.                                                                                                                                              |
|  9. | [ Singleton](/src/1_patterns/2_CreationalPatterns/4_Singleton/)                                       | [ Văn bản và bài tập cho Singleton](/src/2_exercises/1_CreationalPatterns/4_Singleton/)                                        | [Kiểm thử Singleton](/tests/1_CreationalPatterns/4_Singleton/test_singleton.py/)                                       | Cho phép đảm bảo một class chỉ có một instance, đồng thời cung cấp một điểm truy cập toàn cục đến instance đó.                                                                                                                                |
| 10. | [ Strategy](/src/1_patterns/4_BehavioralPatterns/9_Strategy/1_strategy.py/)                           | [ Văn bản và bài tập cho Strategy](/src/2_exercises/3_BehavioralPatterns/9_Strategy/)                                         | [Kiểm thử Strategy](tests/3_BehavioralPatterns/9_Strategy/test_strategy.py/)                                           | Cho phép định nghĩa một họ thuật toán, đặt mỗi thuật toán vào một class riêng, và làm cho các đối tượng của chúng có thể hoán đổi cho nhau.                                                                                                    |
| 11. | [ Template](/src/1_patterns/4_BehavioralPatterns/10_Template/1_template_method.py/)                   | [ Văn bản và bài tập cho Template](/src/2_exercises/3_BehavioralPatterns/10_Template/)                                        | [Kiểm thử Template](/tests/3_BehavioralPatterns/10_Template/test_template_method.py/)                                  | Định nghĩa bộ khung của một thuật toán trong lớp cha nhưng cho phép lớp con ghi đè các bước cụ thể của thuật toán mà không thay đổi cấu trúc của nó.                                                                                          |

### Lời cảm ơn

- Bài giảng và ghi chú từ khóa học Udemy của Dmitri Nesteruk.

### Tác giả

- **MT** - [milovantomasevic.com](https://milovantomasevic.com)

- Chứng chỉ hoàn thành – Udemy - [Xem chứng chỉ](https://www.udemy.com/certificate/UC-c9139435-41e7-4038-aa8b-1a2573b5de98/)

![Chứng chỉ hoàn thành – Udemy](/cert/cert.jpg)
