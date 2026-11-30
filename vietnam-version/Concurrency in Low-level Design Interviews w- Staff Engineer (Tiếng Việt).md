# Concurrency trong phỏng vấn Low-level Design

> Transcript được chuẩn hóa các lỗi nhận dạng giọng nói rõ ràng như `mutex`, `semaphore`, `queue`, `poll` và tên riêng; nội dung kỹ thuật vẫn được giữ nguyên.

## 1. Giới thiệu và bài toán đặt chỗ

1. **Hey everybody, welcome back to the channel.**  
   Chào mọi người, chào mừng quay trở lại với kênh.

2. **For those of you who are new here, I'm Evan.**  
   Với những bạn mới đến đây, tôi là Evan.

3. **I'm a former Meta staff engineer, and I'm the current co-founder of Hello Interview.**  
   Tôi từng là Staff Engineer tại Meta và hiện là đồng sáng lập Hello Interview.

4. **If you are preparing for an upcoming software engineering interview, then you'll want to come over to Hello Interview.**  
   Nếu bạn đang chuẩn bị cho một buổi phỏng vấn software engineering sắp tới, hãy ghé qua Hello Interview.

5. **As you can see here, we have everything that you need to prepare for your upcoming interviews across all of the major interview types.**  
   Như bạn thấy ở đây, chúng tôi có mọi thứ bạn cần để chuẩn bị cho các dạng phỏng vấn chính.

6. **In today's video, we're going to focus on low-level design.**  
   Trong video hôm nay, chúng ta sẽ tập trung vào low-level design.

7. **Specifically, we're going to focus on what is often the trickiest part of low-level design interviews: concurrency.**  
   Cụ thể, chúng ta sẽ tập trung vào phần thường khó nhất trong phỏng vấn low-level design: concurrency.

8. **I'm going to break down the three categories of concurrency issues you'll see in interviews: correctness, coordination, and scarcity.**  
   Tôi sẽ phân tích ba nhóm vấn đề concurrency bạn sẽ gặp trong phỏng vấn: correctness, coordination và scarcity.

9. **I'll show you examples, the tools you need, and the primitives used to solve each category.**  
   Tôi sẽ đưa ra ví dụ, các công cụ cần thiết và những primitive dùng để giải quyết từng nhóm.

10. **I'm going to stay fairly high-level so we can get through this quickly, but as you can see on the site, we have detailed breakdowns for each category.**  
    Tôi sẽ trình bày ở mức khá tổng quan để đi nhanh, nhưng như bạn thấy trên trang web, chúng tôi có bài phân tích chi tiết cho từng nhóm.

11. **You can come over here and read those.**  
    Bạn có thể vào đây để đọc các bài đó.

12. **We also have problem breakdowns where we go into common interview questions.**  
    Chúng tôi cũng có các bài phân tích những câu hỏi phỏng vấn phổ biến.

13. **Four of the current seven problems, soon to be eight, have concurrency aspects to them.**  
    Bốn trong số bảy bài hiện tại, và sắp tới là tám bài, có các khía cạnh liên quan đến concurrency.

14. **So we examine concurrency in each of them respectively.**  
    Vì vậy, chúng tôi phân tích concurrency trong từng bài tương ứng.

15. **You can read through those and see how these ideas are applied.**  
    Bạn có thể đọc các bài đó để xem những ý tưởng này được áp dụng như thế nào.

16. **As always, if you like what we're doing here, please don't forget to like and subscribe.**  
    Như thường lệ, nếu bạn thích nội dung chúng tôi đang làm, đừng quên nhấn thích và đăng ký kênh.

17. **Enough with the introductions.**  
    Phần giới thiệu như vậy là đủ rồi.

18. **Let's get into it.**  
    Hãy bắt đầu.

19. **Start by imagining that you're building a ticket booking service similar to Ticketmaster, but it runs in-process.**  
    Hãy hình dung bạn đang xây dựng một dịch vụ đặt vé tương tự Ticketmaster, nhưng nó chạy trong cùng một process.

20. **This is not a distributed system.**  
    Đây không phải là distributed system.

21. **This is not system design.**  
    Đây không phải là bài system design.

22. **This is low-level design, which means we're working within a single process.**  
    Đây là low-level design, nghĩa là chúng ta làm việc trong một process duy nhất.

23. **In this booking system, you can browse seats and book them.**  
    Trong hệ thống đặt vé này, người dùng có thể xem và đặt ghế.

24. **You start by writing a `bookSeat` function as part of your booking service class: given a seat, you check whether it's available and, if so, book it.**  
    Bạn bắt đầu bằng cách viết hàm `bookSeat` trong class booking service: nhận vào một ghế, kiểm tra ghế có còn trống không và nếu còn thì đặt ghế đó.

25. **I have the implementation here in Java, as well as in Python if that's better for you.**  
    Tôi có phần triển khai bằng Java và cả Python nếu bạn thấy Python phù hợp hơn.

26. **This code may look fine, and it actually is fine in a single-threaded language like TypeScript. But in a multi-threaded environment, what happens if two users try to book the same seat at exactly the same time? Two different threads access the same shared state—the seats map—at roughly the same time, so let's walk through what happens. Thread A, whom we'll call Alice, checks whether seat 7A is available.**  
    Đoạn code này có vẻ ổn, và thực tế nó ổn trong ngôn ngữ single-threaded như TypeScript. Nhưng trong môi trường multi-threaded, điều gì xảy ra nếu hai người dùng cố đặt cùng một ghế vào đúng một thời điểm? Hai thread khác nhau truy cập cùng shared state—map chứa các ghế—gần như đồng thời, nên hãy xem diễn biến. Thread A, gọi là Alice, kiểm tra ghế 7A có còn trống hay không.

27. **It is.**  
    Ghế vẫn còn trống.

28. **Then thread B also checks whether seat 7A is available.**  
    Sau đó thread B cũng kiểm tra ghế 7A có còn trống hay không.

29. **It is also available because thread A, or Alice, still hasn't completed her booking.**  
    Với thread B, ghế cũng vẫn còn trống vì thread A, tức Alice, chưa hoàn tất việc đặt ghế.

30. **The next thing that happens is that Alice books it, and at roughly the same time Bob books it too.**  
    Tiếp theo Alice đặt ghế, và gần như cùng lúc đó Bob cũng đặt ghế.

31. **Bob's booking overwrites Alice's booking.**  
    Lượt đặt của Bob ghi đè lên lượt đặt của Alice.

32. **Now Bob is the person who has the seat.**  
    Lúc này Bob là người sở hữu ghế.

33. **Alice thinks she has the seat, but she arrives at the concert, sees Bob there, and we have a serious problem.**  
    Alice nghĩ mình đã có ghế, nhưng khi đến buổi hòa nhạc lại thấy Bob ngồi ở đó, và hệ thống gặp rắc rối lớn.

## 2. Correctness: bảo vệ shared state

34. **This example illustrates the most common type of concurrency bug that appears in interviews.**  
    Ví dụ này minh họa loại bug concurrency phổ biến nhất trong phỏng vấn.

35. **It's called a correctness issue, and it's easy to miss if you're not specifically looking for it.**  
    Đây được gọi là vấn đề correctness và rất dễ bị bỏ sót nếu bạn không chủ động tìm kiếm nó.

36. **There are plenty of other concurrency challenges in multi-threaded systems, but they fall neatly into three main categories.**  
    Multi-threaded system còn có nhiều thách thức concurrency khác, nhưng chúng được chia khá rõ thành ba nhóm chính.

37. **First, we have correctness, like we just saw here.**  
    Thứ nhất là correctness, như ví dụ chúng ta vừa xem.

38. **Second is coordination, and third is scarcity.**  
    Thứ hai là coordination và thứ ba là scarcity.

39. **Once you understand these three categories, how they appear, and how to solve them, you're well equipped to handle almost any concurrency challenge in a low-level design or machine-coding interview.**  
    Khi hiểu ba nhóm này, cách chúng xuất hiện và cách giải quyết, bạn đã có đủ nền tảng để xử lý hầu hết thách thức concurrency trong phỏng vấn low-level design hoặc machine coding.

40. **Let's go through each category one by one, starting with correctness.**  
    Hãy đi lần lượt từng nhóm, bắt đầu với correctness.

41. **As we just saw, correctness issues happen when shared state gets corrupted because two threads try to access it at exactly the same time.**  
    Như vừa thấy, vấn đề correctness xảy ra khi shared state bị sai lệch vì hai thread cố truy cập nó đúng cùng một thời điểm.

42. **The pattern you want to recognize and watch for in interviews is often called check-then-act.**  
    Pattern bạn cần nhận diện và để ý trong phỏng vấn thường được gọi là check-then-act.

43. **Check-then-act.**  
    Kiểm tra rồi hành động.

44. **Basically, you check a condition, like right here, and then act based on that condition.**  
    Về cơ bản, bạn kiểm tra một điều kiện như ở đây, rồi hành động dựa trên điều kiện đó.

45. **But between the check and the action, another thread can come in and change things.**  
    Nhưng giữa bước kiểm tra và bước hành động, một thread khác có thể chen vào và thay đổi trạng thái.

46. **In our ticket booking example, we checked whether the seat was available and then booked it.**  
    Trong ví dụ đặt vé, chúng ta kiểm tra ghế có còn trống không rồi mới đặt ghế.

47. **Those are two separate steps.**  
    Đó là hai bước tách biệt.

48. **In the gap between the check and the action, another thread can sneak in and book that seat before us.**  
    Trong khoảng trống giữa bước kiểm tra và hành động, một thread khác có thể chen vào và đặt ghế trước chúng ta.

49. **This gap is often where the bug lives.**  
    Bug thường nằm chính trong khoảng trống này.

50. **This is the problematic area.**  
    Đây là khu vực gây ra vấn đề.

51. **The check-then-act pattern is probably the most common concurrency issue in low-level design interviews.**  
    Check-then-act có lẽ là vấn đề concurrency xuất hiện phổ biến nhất trong phỏng vấn low-level design.

52. **In a parking lot system with multiple entrances, you check whether a spot is empty and then assign a car to it.**  
    Trong hệ thống bãi đỗ xe có nhiều lối vào, bạn kiểm tra một chỗ còn trống rồi gán xe vào đó.

53. **Check-then-act. In a rate limiter, you check whether the user is under their rate limit and then allow the request: check, then act.**  
    Đó là check-then-act. Với rate limiter, bạn kiểm tra người dùng còn trong giới hạn rồi mới cho phép request: kiểm tra, sau đó hành động.

54. **In an inventory system, you check whether the stock is available and then process the order.**  
    Trong hệ thống quản lý tồn kho, bạn kiểm tra còn hàng rồi mới xử lý đơn.

55. **It's all the same shape, and the goal is to recognize it.**  
    Tất cả đều có cùng một cấu trúc, và mục tiêu là nhận diện được cấu trúc đó.

56. **Most importantly, the fix at a high level is that the check and the action must happen together as one atomic operation.**  
    Quan trọng nhất, cách sửa ở mức tổng quan là bước kiểm tra và hành động phải diễn ra cùng nhau như một atomic operation.

57. **This prevents any thread from coming in between and interrupting the operation.**  
    Cách này ngăn thread khác chen vào giữa và làm gián đoạn operation.

58. **The standard tool for this is called a lock.**  
    Công cụ tiêu chuẩn cho việc này là lock.

59. **Each programming language has its own lock primitives.**  
    Mỗi ngôn ngữ lập trình có các lock primitive riêng.

60. **You have mutexes in languages like Rust and Go.**  
    Các ngôn ngữ như Rust và Go có mutex.

61. **You have a synchronized block in Java, which we'll see in a moment.**  
    Java có synchronized block, chúng ta sẽ xem ngay sau đây.

62. **Python has a lock.**  
    Python có lock.

63. **C++ has mutexes or semaphores.**  
    C++ có mutex hoặc semaphore.

64. **All of these allow only one thread to execute a section of code at a time while other threads wait for the lock to be released.**  
    Tất cả các primitive này chỉ cho phép một thread thực thi một đoạn code tại một thời điểm, trong khi các thread khác chờ lock được giải phóng.

65. **You acquire the lock first, perform the check and the action, and then release the lock.**  
    Trước tiên bạn acquire lock, thực hiện bước kiểm tra và hành động, rồi release lock.

66. **Let's see what that looks like.**  
    Hãy xem cách triển khai.

67. **In Java, it looks like this.**  
    Với Java, code sẽ trông như thế này.

68. **Java uses what's called a synchronized block.**  
    Java sử dụng khái niệm gọi là synchronized block.

69. **Everything inside the synchronized block runs while the lock is held.**  
    Mọi thứ bên trong synchronized block đều chạy trong lúc lock đang được giữ.

70. **At the start of the synchronized block, we take the lock; we perform the operation and release the lock at the end of that block.**  
    Ở đầu synchronized block, chúng ta lấy lock; sau đó thực hiện operation và giải phóng lock khi kết thúc block.

71. **In Python, you use `with lock`, and that lock is typically an instance variable.**  
    Trong Python, bạn dùng `with lock`, và lock đó thường là một instance variable.

72. **It's the same idea.**  
    Ý tưởng vẫn giống nhau.

73. **You first acquire the lock, and everything inside that block runs while the lock is held; therefore, two threads cannot interfere with each other there.**  
    Trước tiên bạn acquire lock, và mọi thứ trong block đó chạy khi lock đang được giữ; vì vậy hai thread không thể can thiệp lẫn nhau tại đó.

74. **If we return to our diagram, it now looks like this.**  
    Nếu quay lại sơ đồ, lúc này nó sẽ như sau.

75. **Thread one, or Alice, checks whether the seat is available.**  
    Thread một, tức Alice, kiểm tra ghế có còn trống hay không.

76. **Yes.**  
    Có.

77. **We then book it for Alice.**  
    Sau đó chúng ta đặt ghế cho Alice.

78. **The status becomes booked.**  
    Trạng thái chuyển thành booked.

79. **During that whole time, Bob can't enter because Alice acquired the lock first.**  
    Trong toàn bộ khoảng thời gian đó, Bob không thể chen vào vì Alice đã acquire lock trước.

80. **Alice is holding the lock.**  
    Alice đang giữ lock.

81. **She's able to perform both the check and the action.**  
    Cô ấy có thể thực hiện cả bước kiểm tra lẫn hành động.

82. **Bob is just waiting.**  
    Bob chỉ có thể chờ.

83. **Only after the lock is released and Alice has set the seat status to booked can Bob check whether it's available.**  
    Chỉ sau khi lock được giải phóng và Alice đã đặt trạng thái ghế thành booked, Bob mới có thể kiểm tra ghế còn trống hay không.

84. **Now he's correctly informed that the answer is no.**  
    Lúc này Bob nhận đúng kết quả là ghế không còn trống.

85. **The second most common correctness pattern is called read-modify-write.**  
    Pattern correctness phổ biến thứ hai được gọi là read-modify-write.

86. **This is when you read a value, compute something from it, and then write it back.**  
    Đây là trường hợp bạn đọc một giá trị, tính toán dựa trên giá trị đó rồi ghi kết quả trở lại.

87. **The classic example is incrementing a counter.**  
    Ví dụ kinh điển là tăng một counter.

88. **You have a counter whose current value is one.**  
    Bạn có một counter với giá trị hiện tại là một.

89. **We run `count++`.**  
    Chúng ta chạy `count++`.

90. **This may look like one operation.**  
    Dòng này có vẻ như chỉ là một operation.

91. **It's one line of code, but it's actually three operations.**  
    Nó là một dòng code nhưng thực tế gồm ba operation.

92. **We first read the current value.**  
    Trước tiên chúng ta đọc giá trị hiện tại.

93. **We add one and then write back the new value.**  
    Chúng ta cộng thêm một rồi ghi giá trị mới trở lại.

94. **Just like the previous example, if two threads do this at exactly the same time, both might read five.**  
    Giống ví dụ trước, nếu hai thread thực hiện việc này đúng cùng một lúc, cả hai có thể cùng đọc được giá trị năm.

95. **Both might read five.**  
    Cả hai đều có thể đọc được năm.

96. **They might both compute six.**  
    Cả hai đều có thể tính ra sáu.

97. **They might both write six, leaving the final count at six when it should have been seven.**  
    Cả hai có thể cùng ghi sáu, khiến giá trị cuối là sáu trong khi đúng ra phải là bảy.

98. **We lost an increment.**  
    Chúng ta đã làm mất một lần tăng.

99. **This appears in hit counters, bank account balances, inventory quantities, and metric aggregation.**  
    Vấn đề này xuất hiện trong hit counter, số dư tài khoản ngân hàng, số lượng tồn kho và quá trình tổng hợp metric.

100. **Basically, any time you update a value based on its current state, you'll encounter this read-modify-write pattern.**  
     Về cơ bản, bất cứ khi nào cập nhật một giá trị dựa trên state hiện tại của nó, bạn sẽ gặp pattern read-modify-write.

101. **The fix follows exactly the same idea.**  
     Cách sửa vẫn theo đúng ý tưởng trước đó.

102. **We need to make the entire read, modify, and write sequence atomic.**  
     Chúng ta cần biến toàn bộ chuỗi đọc, sửa và ghi thành một atomic operation.

103. **For simple counters, you can use an atomic variable, which handles this at the hardware level.**  
     Với counter đơn giản, bạn có thể dùng atomic variable để xử lý vấn đề ở cấp phần cứng.

104. **Modern CPUs have special instructions such as compare-and-swap that perform read-modify-write in a single CPU cycle.**  
     CPU hiện đại có các instruction đặc biệt như compare-and-swap để thực hiện read-modify-write trong một chu kỳ CPU.

105. **The hardware guarantees that no other thread can see the value in the middle of an update.**  
     Phần cứng đảm bảo không thread nào khác có thể nhìn thấy giá trị khi nó đang được cập nhật dở.

106. **Let's look at the implementation of the solution.**  
     Hãy xem cách triển khai giải pháp.

107. **Just like locks, each major language provides its own primitive for an atomic integer.**  
     Tương tự lock, mỗi ngôn ngữ phổ biến cung cấp primitive riêng cho atomic integer.

108. **In Java, it's called exactly that: `AtomicInteger`.**  
     Trong Java, nó được gọi đúng như vậy: `AtomicInteger`.

109. **You can initialize your atomic integer to whatever value you want.**  
     Bạn có thể khởi tạo atomic integer với bất kỳ giá trị nào.

110. **In this case it might be zero, or perhaps ten.**  
     Trong trường hợp này, giá trị có thể là không hoặc mười.

111. **Whenever you want to increment it by one, instead of doing `count++`, you call `count.incrementAndGet()`; this is the hardware-level atomic operation.**  
     Khi muốn tăng thêm một, thay vì dùng `count++`, bạn gọi `count.incrementAndGet()`; đây là atomic operation ở cấp phần cứng.

112. **In our case, this would return eleven.**  
     Trong trường hợp này, hàm sẽ trả về mười một.

113. **It uses compare-and-swap on the actual CPU.**  
     Nó sử dụng compare-and-swap trực tiếp trên CPU.

114. **Unfortunately, Python doesn't support built-in atomics.**  
     Đáng tiếc là Python không hỗ trợ atomic tích hợp sẵn.

115. **To solve this in Python, there is no atomic primitive you can use, so you need to do what we did above and use a lock.**  
     Để giải quyết trong Python, không có atomic primitive tích hợp để dùng, nên bạn cần làm như phần trên và sử dụng lock.

116. **This can be a little inconvenient depending on the language you're using in your low-level design interview.**  
     Điều này có thể hơi bất tiện, tùy ngôn ngữ bạn dùng trong buổi phỏng vấn low-level design.

117. **Your language may have an atomic primitive, or it may not.**  
     Ngôn ngữ của bạn có thể có hoặc không có atomic primitive.

118. **How do you know which one to use?**  
     Làm sao biết nên dùng công cụ nào?

119. **When do you use an atomic variable, and when do you use a lock?**  
     Khi nào dùng atomic variable, và khi nào dùng lock?

120. **Use an atomic variable when you're updating only a single variable or counter.**  
     Hãy dùng atomic variable khi bạn chỉ cập nhật một variable hoặc counter duy nhất.

121. **Examples include flags or simple statistics.**  
     Ví dụ gồm flag hoặc các số liệu thống kê đơn giản.

122. **The moment you must update two separate values that need to stay consistent with each other, such as transferring money between accounts, atomics can no longer help.**  
     Ngay khi phải cập nhật hai giá trị riêng biệt nhưng cần nhất quán với nhau, chẳng hạn chuyển tiền giữa các tài khoản, atomic không còn giải quyết được nữa.

123. **You need to rely on a lock.**  
     Bạn cần dựa vào lock.

124. **To summarize, correctness has two main patterns.**  
     Tóm lại, correctness có hai pattern chính.

125. **We have check-then-act and read-modify-write.**  
     Đó là check-then-act và read-modify-write.

126. **Both have the same root cause: a gap between operations where another thread can interfere.**  
     Cả hai có cùng root cause: khoảng trống giữa các operation cho phép thread khác can thiệp.

127. **The fix is the same for both.**  
     Cách sửa của cả hai giống nhau.

128. **Make the operation atomic, usually with a lock, though sometimes you can use an atomic variable depending on the language and whether you're updating only one variable.**  
     Hãy biến operation thành atomic, thường bằng lock; đôi khi có thể dùng atomic variable tùy ngôn ngữ và tùy việc bạn có chỉ cập nhật một variable hay không.

## 3. Coordination: truyền công việc giữa các thread

129. **The second category of concurrency problems is called coordination.**  
     Nhóm vấn đề concurrency thứ hai được gọi là coordination.

130. **Let's say you're building a website.**  
     Giả sử bạn đang xây dựng một website.

131. **Users sign up, and you need to send them a welcome email.**  
     Người dùng đăng ký và bạn cần gửi email chào mừng cho họ.

132. **Sending an email takes about 500 milliseconds—half a second—and you don't want the signup request to be blocked for that entire time.**  
     Việc gửi email mất khoảng 500 mili giây—nửa giây—và bạn không muốn request đăng ký bị block trong toàn bộ thời gian đó.

133. **You want to hand off that expensive work.**  
     Bạn muốn chuyển phần công việc tốn thời gian đó sang nơi khác xử lý.

134. **You want to hand off the email sending to a background thread and return the signup response to the user immediately.**  
     Bạn muốn giao việc gửi email cho một background thread và trả response đăng ký cho người dùng ngay lập tức.

135. **The API threads need to pass tasks to email-sender or worker threads.**  
     Các API thread cần chuyển task cho email-sender thread hoặc worker thread.

136. **The natural solution is to put a queue between them.**  
     Giải pháp tự nhiên là đặt một queue ở giữa.

137. **The producer pushes tasks into the queue, and consumers—the email senders—pull tasks from the queue and send the emails.**  
     Producer đẩy task vào queue, còn consumer—các email sender—lấy task từ queue và gửi email.

138. **This seems simple, but you've actually introduced two problems.**  
     Cách này có vẻ đơn giản, nhưng thực tế bạn đã tạo ra hai vấn đề.

139. **First, how does a worker know when new work has arrived?**  
     Thứ nhất, làm sao worker biết có công việc mới đến?

140. **Let me write that down.**  
     Hãy ghi câu hỏi đó ra.

141. **How does a consumer know efficiently that work has arrived?**  
     Làm sao consumer biết một cách hiệu quả rằng có công việc mới?

142. **We'll discuss this in a moment.**  
     Chúng ta sẽ bàn về vấn đề này ngay sau đây.

143. **Second, what happens if work arrives too quickly for consumers to keep up?**  
     Thứ hai, điều gì xảy ra nếu công việc đến nhanh hơn khả năng xử lý của các consumer?

144. **Imagine that we have a huge number of send-email tasks.**  
     Hãy hình dung chúng ta có rất nhiều task gửi email.

145. **We have only a few worker threads, so the queue keeps growing larger and larger.**  
     Chúng ta chỉ có vài worker thread, vì vậy queue ngày càng phình to.

146. **Those are the two problems we need to solve.**  
     Đó là hai vấn đề chúng ta cần giải quyết.

147. **Let's start with the first one.**  
     Hãy bắt đầu với vấn đề đầu tiên.

148. **Your worker thread needs to be able to wait for tasks.**  
     Worker thread cần có khả năng chờ task.

149. **The naive approach is for the thread to spin in a loop, constantly checking whether there is work.**  
     Cách tiếp cận ngây thơ là để thread quay liên tục trong một loop, không ngừng kiểm tra xem có việc hay không.

150. **For example: `while true`, check whether the queue is non-empty, then pull from the queue and process the task.**  
     Ví dụ: chạy `while true`, kiểm tra queue có phần tử hay không, rồi lấy task khỏi queue và xử lý.

151. **This keeps running continuously inside the `while true` loop.**  
     Đoạn này tiếp tục chạy không ngừng trong loop `while true`.

152. **You can see the same approach in our Python implementation.**  
     Bạn có thể thấy cùng cách tiếp cận trong phần triển khai Python.

153. **The obvious issue is that we're burning CPU while doing nothing; this thread is fully occupied by looping and repeatedly checking the queue.**  
     Vấn đề rõ ràng là chúng ta đốt CPU mà không làm được việc gì; thread bị chiếm hoàn toàn bởi việc lặp và kiểm tra queue liên tục.

154. **Are you ready?**  
     Có task chưa?

155. **Are you ready?**  
     Có task chưa?

156. **Are you ready?**  
     Có task chưa?

157. **Are you ready?**  
     Có task chưa?

158. **This wastes valuable CPU resources that we could use elsewhere.**  
     Cách này lãng phí tài nguyên CPU có giá trị mà chúng ta có thể dùng cho việc khác.

159. **The first solution you might consider is to sleep and poll.**  
     Giải pháp đầu tiên bạn có thể nghĩ đến là sleep rồi poll.

160. **Introduce a sleep so the worker waits for a short time instead of spinning constantly.**  
     Hãy thêm sleep để worker chờ một khoảng ngắn thay vì quay liên tục.

161. **That would look something like this.**  
     Code sẽ trông gần như thế này.

162. **Let me add it to the Java implementation.**  
     Hãy thêm nó vào phần triển khai Java.

163. **In this case, we're going to try to poll the queue.**  
     Trong trường hợp này, chúng ta sẽ thử poll queue.

164. **If we don't get a task, we'll sleep for 100 milliseconds.**  
     Nếu không lấy được task, chúng ta sẽ sleep 100 mili giây.

165. **Then we'll try again.**  
     Sau đó chúng ta thử lại.

166. **This ensures that we waste less CPU.**  
     Cách này giúp lãng phí ít CPU hơn.

167. **I'll paste the same approach for Python so you can see what it looks like.**  
     Tôi sẽ đưa cùng cách triển khai bằng Python để bạn thấy nó trông như thế nào.

168. **This may be better.**  
     Cách này có thể tốt hơn.

169. **You're wasting fewer cycles, but you're still wasting some, and you've also introduced latency.**  
     Bạn lãng phí ít CPU cycle hơn nhưng vẫn còn lãng phí, đồng thời lại tạo thêm latency.

170. **If a new send-email job that normally takes 500 milliseconds arrives just after polling, it could take 600 milliseconds because we wait 100 milliseconds before pulling it from the queue.**  
     Nếu một job gửi email vốn mất 500 mili giây đến ngay sau lần poll, nó có thể mất 600 mili giây vì chúng ta phải chờ 100 mili giây mới lấy nó khỏi queue.

171. **What you actually want is for workers to sleep when there's nothing to do and wake up instantly when work arrives.**  
     Điều bạn thực sự muốn là worker ngủ khi không có việc và thức dậy ngay khi công việc đến.

172. **The solution is to use what's called a blocking queue.**  
     Giải pháp là sử dụng blocking queue.

173. **Just like locks and atomic variables, most major languages have a built-in blocking queue.**  
     Tương tự lock và atomic variable, hầu hết ngôn ngữ phổ biến đều có blocking queue tích hợp.

174. **The worker calls a function named `take`.**  
     Worker gọi một hàm tên là `take`.

175. **If it calls `take` on an empty queue, that thread goes to sleep.**  
     Nếu gọi `take` trên một queue rỗng, thread đó sẽ chuyển sang trạng thái ngủ.

176. **When a producer calls `put` to add something to the queue, it automatically wakes one of the sleeping workers and tells it that something is ready to process.**  
     Khi producer gọi `put` để thêm một phần tử vào queue, queue tự động đánh thức một worker đang ngủ và báo rằng đã có việc cần xử lý.

177. **Let me paste the solution, starting with Java.**  
     Hãy xem giải pháp, bắt đầu với Java.

178. **In Java, we're going to instantiate a blocking queue; ignore that detail for now.**  
     Trong Java, chúng ta sẽ khởi tạo một blocking queue; tạm thời bỏ qua chi tiết kia.

179. **We're going to instantiate a blocking queue.**  
     Chúng ta sẽ khởi tạo một blocking queue.

180. **When a new user signs up, we put a task onto that queue and return success.**  
     Khi người dùng mới đăng ký, chúng ta đưa một task vào queue rồi trả về kết quả thành công.

181. **Cool.**  
     Tốt.

182. **That thread is done.**  
     Thread đó đã hoàn tất.

183. **On the consumer side, it's still a `while` loop, but if it calls `queue.take()` while the queue is empty, it simply goes to sleep.**  
     Ở phía consumer vẫn là một loop `while`, nhưng nếu gọi `queue.take()` khi queue rỗng thì thread chỉ đơn giản chuyển sang ngủ.

184. **It effectively says that everybody else can use the CPU.**  
     Về cơ bản, nó nhường CPU cho các thread khác sử dụng.

185. **It doesn't need the CPU right now.**  
     Hiện tại nó không cần CPU.

186. **Only when the next `put` arrives does it automatically wake up, process the task, and repeat.**  
     Chỉ khi có lệnh `put` tiếp theo, nó mới tự động thức dậy, xử lý task rồi lặp lại.

187. **If the queue is empty, it sleeps, and so on.**  
     Nếu queue rỗng, nó ngủ, và quá trình cứ tiếp diễn như vậy.

188. **I can show you the Python implementation as well.**  
     Tôi cũng có thể cho bạn xem phần triển khai bằng Python.

189. **It's the same idea.**  
     Ý tưởng vẫn giống nhau.

190. **Python's queue is actually a blocking queue by default.**  
     Queue của Python mặc định đã là blocking queue.

191. **Let me remove that for now.**  
     Tạm thời hãy bỏ phần đó đi.

192. **It is a blocking queue by default.**  
     Mặc định nó đã là blocking queue.

193. **You still have `put`, but Python uses `get` instead of `take`.**  
     Bạn vẫn có `put`, nhưng Python dùng `get` thay vì `take`.

194. **It's a slightly different API, but the general concept is the same.**  
     API hơi khác một chút, nhưng khái niệm tổng thể vẫn giống nhau.

195. **Now let's return to the second coordination issue.**  
     Bây giờ hãy quay lại vấn đề coordination thứ hai.

196. **What happens if work arrives too quickly for consumers to keep up?**  
     Điều gì xảy ra nếu công việc đến nhanh hơn khả năng xử lý của các consumer?

197. **Imagine a marketing email has just gone out.**  
     Hãy hình dung một email marketing vừa được gửi đi.

198. **Fifty thousand users click the link at once.**  
     Năm mươi nghìn người dùng nhấp vào link cùng một lúc.

199. **This generates many background tasks and many emails to send.**  
     Việc này tạo ra rất nhiều background task và email cần gửi.

200. **The queue grows and grows.**  
     Queue tiếp tục phình to.

201. **Eventually it becomes unbounded, we run out of memory, and the entire process crashes.**  
     Cuối cùng queue trở nên không giới hạn, hệ thống hết memory và toàn bộ process bị crash.

202. **That's what we're trying to avoid.**  
     Đó là tình huống chúng ta muốn tránh.

203. **The solution is to use a bounded blocking queue.**  
     Giải pháp là sử dụng bounded blocking queue.

204. **You set a maximum size, and when the queue is full, producers block until there is room.**  
     Bạn đặt kích thước tối đa; khi queue đầy, các producer sẽ bị block cho đến khi có chỗ trống.

205. **This is called backpressure.**  
     Cơ chế này được gọi là backpressure.

206. **It's very important.**  
     Đây là một cơ chế rất quan trọng.

207. **The system naturally slows down when it can't keep up.**  
     Hệ thống tự giảm tốc khi không thể theo kịp tải.

208. **Blocking queues solve this problem for us.**  
     Blocking queue giải quyết vấn đề này cho chúng ta.

209. **The implementation of a bounded blocking queue is straightforward.**  
     Cách triển khai bounded blocking queue khá đơn giản.

210. **You saw me remove the bound earlier because I was a little ahead of myself.**  
     Trước đó bạn thấy tôi bỏ giới hạn đi vì tôi đã đi trước nội dung một chút.

211. **When you instantiate these blocking queues, you specify the maximum number of items allowed before backpressure is applied.**  
     Khi khởi tạo blocking queue, bạn chỉ định số phần tử tối đa được phép có trước khi áp dụng backpressure.

212. **That naturally makes it a bounded blocking queue.**  
     Như vậy nó trở thành bounded blocking queue.

213. **You can see that in this example.**  
     Bạn có thể thấy điều đó trong ví dụ này.

214. **In Python, it was the `maxsize=100` parameter that we removed earlier.**  
     Trong Python, đó là tham số `maxsize=100` mà chúng ta đã bỏ đi trước đó.

215. **When using a blocking queue, you almost always want to bound it.**  
     Khi dùng blocking queue, gần như lúc nào bạn cũng nên đặt giới hạn cho nó.

216. **I see no reason not to bound it.**  
     Tôi không thấy lý do nào để không giới hạn queue.

217. **This pattern appears in interviews whenever you need to process something asynchronously.**  
     Pattern này xuất hiện trong phỏng vấn bất cứ khi nào bạn cần xử lý một thứ gì đó theo cách asynchronous.

218. **Examples include task schedulers, background job processors, and message queues.**  
     Ví dụ gồm task scheduler, background job processor và message queue.

219. **If work flows from one component to another—specifically, from one thread to another—that is coordination.**  
     Nếu công việc chảy từ component này sang component khác—cụ thể là từ thread này sang thread khác—thì đó là coordination.

220. **A blocking queue is almost always the answer.**  
     Blocking queue gần như luôn là câu trả lời.

221. **There is more to it, of course.**  
     Tất nhiên, vấn đề còn nhiều chi tiết khác.

222. **How do you size the buffer appropriately?**  
     Làm sao chọn kích thước buffer phù hợp?

223. **What happens during shutdown?**  
     Điều gì xảy ra trong quá trình shutdown?

224. **What if blocking isn't acceptable on your request path?**  
     Điều gì xảy ra nếu request path không được phép bị block?

225. **The main thing to remember for your interview is that if you need coordination, you should use a bounded blocking queue.**  
     Điều chính cần nhớ khi phỏng vấn là nếu cần coordination, bạn nên dùng bounded blocking queue.

## 4. Scarcity: giới hạn tài nguyên hữu hạn

226. **The final category of concurrency problems is called scarcity.**  
     Nhóm vấn đề concurrency cuối cùng được gọi là scarcity.

227. **This is when you need to limit concurrent access to finite resources.**  
     Đây là trường hợp bạn cần giới hạn việc truy cập đồng thời vào các tài nguyên hữu hạn.

228. **For example, imagine you're calling an external API that allows only ten concurrent requests.**  
     Ví dụ, hãy hình dung bạn đang gọi một external API chỉ cho phép mười request đồng thời.

229. **That's its rate limit.**  
     Đó là rate limit của API.

230. **You have fifty threads that might all try to call it simultaneously.**  
     Bạn có năm mươi thread có thể cùng lúc cố gọi API.

231. **You need a way to say that only ten of them can be there at any given time.**  
     Bạn cần một cơ chế quy định chỉ mười thread được truy cập tại một thời điểm.

232. **The tool for this is called a semaphore.**  
     Công cụ cho việc này được gọi là semaphore.

233. **You probably remember semaphores.**  
     Có thể bạn vẫn nhớ semaphore.

234. **I'm sure you learned about them in school.**  
     Tôi tin rằng bạn đã học về chúng ở trường.

235. **Conceptually, you can think of a semaphore as a bucket of permits.**  
     Về mặt khái niệm, bạn có thể xem semaphore như một thùng chứa các permit.

236. **Before performing an operation, you take a permit from the bucket.**  
     Trước khi thực hiện operation, bạn lấy một permit khỏi thùng.

237. **Once you finish the operation, you put the permit back.**  
     Khi hoàn tất operation, bạn trả permit lại.

238. **If you arrive and there are no permits in the bucket, you must wait until somebody replenishes it.**  
     Nếu đến lúc thùng không còn permit, bạn phải chờ cho đến khi ai đó trả permit lại.

239. **Let's look at implementations in Java and Python.**  
     Hãy xem cách triển khai bằng Java và Python.

240. **Java has a built-in semaphore, just like the other primitives.**  
     Java có semaphore tích hợp sẵn, tương tự các primitive khác.

241. **This primitive is available in most languages.**  
     Primitive này có trong hầu hết ngôn ngữ.

242. **Suppose you're downloading an expensive file and want to ensure that only five files are downloaded at the same time.**  
     Giả sử bạn đang tải các file tốn nhiều tài nguyên và muốn đảm bảo chỉ có năm file được tải đồng thời.

243. **Perhaps you don't want to run out of memory or I/O capacity.**  
     Có thể bạn không muốn cạn memory hoặc năng lực I/O.

244. **First, you acquire a permit.**  
     Trước tiên, bạn acquire một permit.

245. **You take the permit out of the bucket.**  
     Bạn lấy permit ra khỏi thùng.

246. **You perform the expensive download and then release the permit.**  
     Bạn thực hiện quá trình tải tốn tài nguyên rồi release permit.

247. **This guarantees that only five threads can perform the download at the same time.**  
     Cách này đảm bảo chỉ có năm thread được tải file cùng lúc.

248. **Python uses exactly the same concept.**  
     Python sử dụng chính xác cùng khái niệm đó.

249. **You create a semaphore, acquire it, and release it respectively.**  
     Bạn tạo semaphore, lần lượt acquire rồi release nó.

250. **Here is one interesting thing to call out.**  
     Có một điểm đáng chú ý ở đây.

251. **What happens if `doDownload` throws an exception?**  
     Điều gì xảy ra nếu `doDownload` ném ra exception?

252. **If it throws, we exit the download function.**  
     Nếu exception xảy ra, chúng ta thoát khỏi hàm download.

253. **The exception bubbles up, and we never release the semaphore.**  
     Exception được đẩy lên call stack, và chúng ta không bao giờ release semaphore.

254. **We never return that permit.**  
     Chúng ta không bao giờ trả lại permit đó.

255. **If that happens five times, the bucket of permits becomes completely empty.**  
     Nếu điều đó xảy ra năm lần, thùng permit sẽ hoàn toàn trống.

256. **None of those operations released their semaphores because they all threw exceptions, so they hold the permits forever.**  
     Không operation nào release semaphore vì tất cả đều ném exception, nên chúng giữ permit mãi mãi.

257. **This brings everything to a screeching halt, and no more downloads can run.**  
     Điều này khiến toàn bộ hệ thống dừng hẳn và không thể chạy thêm lượt tải nào.

258. **A common bug to watch for in scarcity problems is whether you can guarantee that the semaphore, or permit, is returned so others can use it.**  
     Một bug phổ biến cần để ý trong bài toán scarcity là liệu bạn có đảm bảo semaphore, hay permit, luôn được trả lại để thread khác sử dụng hay không.

259. **Fortunately, the solution is straightforward.**  
     May mắn là giải pháp khá đơn giản.

260. **Wrap the operation in a `try` block with a `finally` block.**  
     Hãy bọc operation trong block `try` kèm block `finally`.

261. **You try to run `doDownload`.**  
     Bạn thử chạy `doDownload`.

262. **If it fails or anything goes wrong, the permit is still released.**  
     Nếu hàm thất bại hoặc có bất kỳ lỗi nào, permit vẫn được release.

263. **We can do exactly the same thing in Python.**  
     Chúng ta có thể làm chính xác như vậy trong Python.

264. **You probably know what this looks like, but for completeness, it looks like this.**  
     Có thể bạn đã biết code trông như thế nào, nhưng để đầy đủ thì nó sẽ như thế này.

265. **Sometimes you're not merely counting requests; you're managing actual objects that have state.**  
     Đôi khi bạn không chỉ đếm số request mà đang quản lý các object thực sự có state.

266. **Stay with me.**  
     Hãy theo dõi tiếp phần này.

267. **This is important.**  
     Phần này khá quan trọng.

268. **Database connections are the classic example.**  
     Database connection là ví dụ kinh điển.

269. **Each connection holds an open TCP socket.**  
     Mỗi connection giữ một TCP socket đang mở.

270. **It consumes memory and tracks transaction state, so you can't create a new one for every request or every query sent to the database.**  
     Nó tiêu thụ memory và theo dõi transaction state, nên bạn không thể tạo connection mới cho từng request hoặc từng query gửi tới database.

271. **Instead, you create a connection pool.**  
     Thay vào đó, bạn tạo một connection pool.

272. **You might create ten open connections, and all threads reuse those ten connections.**  
     Bạn có thể tạo mười connection đang mở để tất cả thread dùng lại.

273. **This avoids opening and closing connections all the time.**  
     Cách này tránh việc liên tục mở và đóng connection.

274. **This is a different flavor of the scarcity problem.**  
     Đây là một biến thể khác của bài toán scarcity.

275. **In the previous case, we were just counting.**  
     Trong trường hợp trước, chúng ta chỉ đếm số lượng.

276. **In this case, you have a fixed set of resources.**  
     Trong trường hợp này, bạn có một tập tài nguyên cố định.

277. **The solution is the same primitive we saw in coordination.**  
     Giải pháp sử dụng cùng primitive đã thấy ở phần coordination.

278. **You can use a blocking queue.**  
     Bạn có thể dùng blocking queue.

279. **You fill it with objects; threads take one out, use it, and then put it back.**  
     Bạn đưa các object vào queue; thread lấy một object ra, sử dụng rồi đặt nó trở lại.

280. **It's the same underlying primitive—a blocking queue—but we're using it differently.**  
     Vẫn là primitive nền tảng blocking queue, nhưng chúng ta sử dụng theo cách khác.

281. **We're using it as a bag, or pool, of reusable objects.**  
     Chúng ta dùng nó như một túi, hay pool, chứa các object có thể tái sử dụng.

282. **Let me show you exactly what that looks like.**  
     Hãy xem chính xác cách triển khai.

283. **This is how it works when managing actual objects with state.**  
     Đây là cách hoạt động khi quản lý các object thực sự có state.

284. **Here is the Java implementation.**  
     Đây là phần triển khai bằng Java.

285. **Again, we have our blocking queue.**  
     Một lần nữa, chúng ta có blocking queue.

286. **We should always instantiate it with a limit.**  
     Chúng ta luôn nên khởi tạo nó với một giới hạn.

287. **Then you load your connections into it.**  
     Sau đó bạn đưa các connection vào queue.

288. **Suppose we have ten connections.**  
     Giả sử chúng ta có mười connection.

289. **We put ten connections into our pool.**  
     Chúng ta đưa mười connection vào pool.

290. **Those connections are now in the queue.**  
     Các connection đó hiện nằm trong queue.

291. **Whenever you want to run a query, the first thing you do is take a connection from the pool.**  
     Mỗi khi muốn chạy query, việc đầu tiên là lấy một connection khỏi pool.

292. **If none are available, you block and wait, as you remember from coordination.**  
     Nếu không có connection nào sẵn sàng, thread sẽ bị block và chờ như đã thấy ở phần coordination.

293. **You run the query.**  
     Bạn chạy query.

294. **Then, in `finally`, you put the connection back into the pool.**  
     Sau đó, trong block `finally`, bạn đặt connection trở lại pool.

295. **Instead of releasing a lock or returning a semaphore permit, you put the connection back into the pool.**  
     Thay vì release lock hoặc trả lại permit của semaphore, bạn đưa connection trở lại pool.

296. **You call `put` again, and the next waiting thread can pick it up.**  
     Bạn gọi lại `put`, và thread tiếp theo đang chờ có thể lấy connection đó.

297. **I'll also show you the Python version; it uses exactly the same idea.**  
     Tôi cũng sẽ cho bạn xem phiên bản Python; nó sử dụng chính xác cùng ý tưởng.

298. **Both kinds of scarcity problems follow the same pattern.**  
     Cả hai dạng bài toán scarcity đều theo cùng một pattern.

299. **You acquire something scarce, use it, release it, and ensure the release happens even when something fails by using a `finally` block.**  
     Bạn acquire một tài nguyên khan hiếm, sử dụng, release nó, rồi dùng block `finally` để đảm bảo việc release vẫn xảy ra ngay cả khi có lỗi.

## 5. Checklist khi phỏng vấn

300. **Let's zoom back out as we wrap things up.**  
     Hãy quay lại bức tranh tổng thể để kết thúc.

301. **If concurrency comes up in a low-level design interview, here is your mental checklist.**  
     Nếu concurrency xuất hiện trong buổi phỏng vấn low-level design, đây là checklist bạn nên ghi nhớ.

302. **First, ask whether there is shared state that multiple threads can access.**  
     Đầu tiên, hãy hỏi xem có shared state mà nhiều thread cùng truy cập hay không.

303. **If yes, you're dealing with a correctness issue.**  
     Nếu có, bạn đang xử lý một vấn đề correctness.

304. **For correctness issues, we discussed both read-modify-write and check-then-act.**  
     Với correctness, chúng ta đã thảo luận cả read-modify-write lẫn check-then-act.

305. **In either case, use either a lock or atomic variables.**  
     Trong cả hai trường hợp, hãy dùng lock hoặc atomic variable.

306. **Next, consider whether work is flowing from one thread to another.**  
     Tiếp theo, hãy xem công việc có được chuyển từ thread này sang thread khác hay không.

307. **If so, that's a coordination problem.**  
     Nếu có, đó là vấn đề coordination.

308. **Think about what happens when there is no work and what happens when there is too much work.**  
     Hãy nghĩ xem điều gì xảy ra khi không có việc và khi có quá nhiều việc.

309. **In both cases, you probably want a blocking queue or bounded blocking queue.**  
     Trong cả hai trường hợp, có thể bạn cần blocking queue hoặc bounded blocking queue.

310. **Third, if there is a fixed limit on something, that's scarcity.**  
     Thứ ba, nếu một tài nguyên có giới hạn cố định, đó là scarcity.

311. **Make sure resources are always released, typically in a `finally` block.**  
     Hãy đảm bảo tài nguyên luôn được release, thường là trong block `finally`.

312. **Reach for either a semaphore or a blocking queue used as a pool, as we discussed.**  
     Hãy cân nhắc semaphore hoặc blocking queue được dùng làm pool như chúng ta đã thảo luận.

313. **Most interview problems map cleanly to one of these three categories.**  
     Hầu hết bài toán phỏng vấn đều ánh xạ khá rõ vào một trong ba nhóm này.

314. **Once you can recognize the three categories, you can spot them in an interview and know exactly which solutions to apply.**  
     Khi nhận diện được ba nhóm, bạn có thể phát hiện chúng trong buổi phỏng vấn và biết chính xác nên áp dụng giải pháp nào.

315. **Things become pretty simple.**  
     Mọi thứ khi đó trở nên khá đơn giản.

316. **Hopefully this was valuable.**  
     Hy vọng nội dung này hữu ích với bạn.

317. **As I mentioned, we have complete written breakdowns of correctness, coordination, and scarcity, with many more examples in each core programming language, what to watch for in interviews, corner cases, and far more detail than this video covers.**  
     Như đã đề cập, chúng tôi có các bài viết đầy đủ về correctness, coordination và scarcity, với nhiều ví dụ hơn trong từng ngôn ngữ lập trình chính, những điểm cần chú ý khi phỏng vấn, các corner case và chi tiết sâu hơn nhiều so với video này.

318. **Those are linked in the description for you to check out.**  
     Các bài viết được gắn link trong phần mô tả để bạn tham khảo.

319. **Unfortunately, they're available only to premium users.**  
     Đáng tiếc là chúng chỉ dành cho người dùng premium.

320. **As always, if you like the content, please like and subscribe.**  
     Như thường lệ, nếu bạn thích nội dung này, hãy nhấn thích và đăng ký kênh.

321. **We'll be back with more soon.**  
     Chúng tôi sẽ sớm quay lại với nhiều nội dung hơn.

322. **Take care.**  
     Chúc bạn mọi điều tốt đẹp.
