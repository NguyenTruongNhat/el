# Message Queue trong phỏng vấn System Design

> Transcript gốc gần như nằm trên một dòng và có một số lỗi nhận dạng giọng nói. Nội dung dưới đây đã được tách thành các đơn vị tự nhiên; các thuật ngữ rõ nghĩa như `queue`, `Kafka`, `ack` và `idempotent` đã được chuẩn hóa.

## 1. Giới thiệu

1. **Hey everyone, welcome back to the channel.**  
   Chào mọi người, chào mừng các bạn quay lại với kênh.

2. **For those of you who may be new here, I'm Evan.**  
   Với những bạn mới đến kênh, tôi là Evan.

3. **I'm a former Meta staff engineer and the current co-founder of Hello Interview.**  
   Tôi từng là Staff Engineer tại Meta và hiện là đồng sáng lập Hello Interview.

4. **If you're currently preparing for software interviews—and you probably are if you landed here—then head over to Hello Interview.**  
   Nếu bạn đang chuẩn bị cho phỏng vấn software — và có lẽ đúng như vậy nếu bạn xem video này — hãy ghé qua Hello Interview.

5. **We have just about everything that you could possibly need, the overwhelming majority of which is totally free.**  
   Chúng tôi có gần như mọi tài liệu bạn có thể cần, và phần lớn trong số đó hoàn toàn miễn phí.

6. **In this video, we're going to cover message queues, specifically in the context of system design interviews.**  
   Trong video này, chúng ta sẽ tìm hiểu về message queue, cụ thể trong bối cảnh phỏng vấn system design.

7. **We'll start with a motivating example that shows why queues exist in the first place.**  
   Chúng ta sẽ bắt đầu bằng một ví dụ để thấy vì sao queue được tạo ra.

8. **Then we'll discuss what a message queue is, how it works under the hood, when you should use one, and the deep dives interviewers love: scaling, backpressure, ordering, durability, and more.**  
   Sau đó, chúng ta sẽ bàn về message queue là gì, cơ chế bên dưới, khi nào nên sử dụng, cùng những chủ đề chuyên sâu mà interviewer thường hỏi như scaling, backpressure, ordering và durability.

9. **So, without further ado, let's get after it.**  
   Không dài dòng nữa, chúng ta bắt đầu thôi.

## 2. Ví dụ tạo động lực: xử lý ảnh bất đồng bộ

10. **Let's start things off with a motivating example.**  
    Hãy bắt đầu bằng một ví dụ tạo động lực.

11. **Imagine that you're building a photo-sharing app like Instagram.**  
    Hãy tưởng tượng bạn đang xây dựng một ứng dụng chia sẻ ảnh như Instagram.

12. **The user uploads a photo to your server, and the server needs to do several things with that photo.**  
    Người dùng tải một bức ảnh lên server, và server cần thực hiện nhiều công việc với ảnh đó.

13. **You may need to resize it into multiple resolutions.**  
    Bạn có thể cần resize ảnh thành nhiều độ phân giải.

14. **You may need to apply filters or run content-moderation checks in the background to ensure it is appropriate and does not contain nudity.**  
    Bạn có thể cần áp dụng filter hoặc chạy kiểm duyệt nội dung ở background để bảo đảm ảnh phù hợp và không chứa nội dung khỏa thân.

15. **Each of those operations takes a couple of seconds.**  
    Mỗi thao tác như vậy mất vài giây.

16. **In the simplest possible architecture, the client uploads the photo to your server, and the server does all of that work synchronously.**  
    Trong kiến trúc đơn giản nhất, client tải ảnh lên server và server thực hiện toàn bộ công việc theo kiểu synchronous.

17. **That single server handles all of the work.**  
    Một server duy nhất xử lý toàn bộ công việc.

18. **It resizes the images, applies the filters, and runs the moderation checks; only after everything is done does it return a success response to the client.**  
    Server resize ảnh, áp dụng filter và chạy kiểm duyệt; chỉ sau khi mọi việc hoàn tất, nó mới trả response thành công cho client.

19. **This works, but it has some real limitations.**  
    Cách này hoạt động, nhưng có những hạn chế thực tế.

20. **The first limitation is latency.**  
    Hạn chế đầu tiên là latency.

21. **The user hits upload and then stares at a spinner while all of that processing happens.**  
    Người dùng nhấn upload rồi phải nhìn biểu tượng loading trong suốt thời gian xử lý.

22. **Nobody wants to wait six seconds just to receive confirmation that their photo was uploaded.**  
    Không ai muốn chờ sáu giây chỉ để nhận xác nhận rằng ảnh đã được tải lên.

23. **The second problem is how fragile this architecture is.**  
    Vấn đề thứ hai là kiến trúc này rất dễ đổ vỡ.

24. **What happens if the filter service crashes halfway through processing?**  
    Điều gì xảy ra nếu filter service bị crash giữa chừng?

25. **The whole upload now fails.**  
    Toàn bộ quá trình upload sẽ thất bại.

26. **The user receives an error and may be asked to retry, while the resizing work already completed is lost and must start again.**  
    Người dùng nhận lỗi và có thể phải thử lại, còn phần resize đã hoàn thành cũng bị mất và phải làm lại từ đầu.

27. **The third problem is a big one.**  
    Vấn đề thứ ba là một vấn đề lớn.

28. **How do you manage really bursty traffic?**  
    Làm thế nào để xử lý traffic tăng đột biến?

29. **Imagine, for example, that your app gets featured in the App Store.**  
    Ví dụ, hãy tưởng tượng ứng dụng của bạn được giới thiệu nổi bật trên App Store.

30. **That's great.**  
    Đó là một tin tuyệt vời.

31. **But now uploads spike from perhaps 50 per second to 5,000, 50,000, or 500,000 per second.**  
    Nhưng giờ số lượt upload tăng vọt từ khoảng 50 mỗi giây lên 5.000, 50.000 hoặc 500.000 mỗi giây.

32. **Your servers may be able to handle only 200 per second.**  
    Các server của bạn có thể chỉ xử lý được 200 request mỗi giây.

33. **The other 4,800 requests time out or fail, and the system effectively falls over because it cannot handle the new throughput.**  
    4.800 request còn lại sẽ timeout hoặc thất bại; hệ thống gần như sụp đổ vì không xử lý nổi throughput mới.

34. **With all of that in mind, let's see how a message queue can solve each of these problems.**  
    Với những vấn đề đó, hãy xem message queue có thể giải quyết từng vấn đề như thế nào.

35. **Instead of processing the photo immediately, the server can save the file and write a message to a queue when the upload arrives.**  
    Thay vì xử lý ảnh ngay lập tức, khi nhận upload, server có thể lưu file rồi ghi một message vào queue.

36. **The message can be as simple as, “Photo 456 needs processing,” and the server can immediately return a response to the client saying the upload is done.**  
    Message có thể đơn giản là: “Ảnh 456 cần được xử lý”, và server có thể lập tức trả response cho client rằng upload đã hoàn tất.

37. **From the client's perspective, the upload is complete.**  
    Từ góc nhìn của client, quá trình upload đã hoàn tất.

38. **We can show the user a single-resolution photo while the remaining work is processed in the background.**  
    Chúng ta có thể hiển thị một phiên bản ảnh ở độ phân giải đơn trong khi phần việc còn lại được xử lý ở background.

39. **At the other end of the queue is a pool of workers, which may be worker servers.**  
    Ở đầu bên kia của queue là một pool các worker, có thể là các worker server.

40. **Each worker pulls one message at a time from the queue and processes it.**  
    Mỗi worker lấy từng message từ queue và xử lý nó.

41. **If three photos are uploaded around the same time, each may be picked up by a different worker—also called a consumer—on the other end of the queue.**  
    Nếu ba ảnh được upload gần như cùng lúc, mỗi ảnh có thể được một worker khác nhau — còn gọi là consumer — ở đầu bên kia của queue nhận xử lý.

42. **They can all process the photos in parallel.**  
    Tất cả worker có thể xử lý các ảnh song song.

43. **Now let's revisit our three problems in this architecture.**  
    Bây giờ hãy xem lại ba vấn đề trong kiến trúc này.

44. **Uploads are fast because the server only saves the file and puts a message on the queue.**  
    Upload diễn ra nhanh vì server chỉ lưu file và đưa một message vào queue.

45. **It does not perform the expensive processing itself.**  
    Server không tự thực hiện phần xử lý tốn tài nguyên.

46. **Failures are isolated because if a worker crashes while processing one photo, the message is redelivered to another worker.**  
    Failure được cô lập vì nếu một worker crash trong lúc xử lý ảnh, message sẽ được giao lại cho worker khác.

47. **During large traffic spikes, the queue simply becomes deeper.**  
    Khi traffic tăng đột biến, queue chỉ đơn giản là dài hơn.

48. **There are more items in the queue.**  
    Queue có nhiều item hơn.

49. **The messages may sit there waiting to be processed.**  
    Các message có thể nằm trong queue để chờ được xử lý.

50. **At worst there is a delay, but no messages are dropped or fail with errors.**  
    Trong trường hợp xấu nhất sẽ có độ trễ, nhưng không message nào bị loại bỏ hoặc thất bại do lỗi.

## 3. Message queue là gì?

51. **Now let's formalize what we just saw.**  
    Bây giờ hãy mô hình hóa rõ hơn những gì chúng ta vừa thấy.

52. **What actually is a message queue?**  
    Message queue thực chất là gì?

53. **It is pretty much exactly what it sounds like.**  
    Nó gần như đúng với tên gọi của mình.

54. **A message queue is a buffer—a queue—that sits between a producer and a consumer.**  
    Message queue là một buffer — một hàng đợi — nằm giữa producer và consumer.

55. **The producer is the component, server, or service that creates the work.**  
    Producer là component, server hoặc service tạo ra công việc.

56. **In our example, the producer was the server handling the upload from the client.**  
    Trong ví dụ này, producer là server tiếp nhận upload từ client.

57. **The consumer is the component that actually does the work.**  
    Consumer là component thực sự thực hiện công việc.

58. **In our case, the consumer was the pool of workers that processed the photos.**  
    Trong trường hợp này, consumer là pool các worker xử lý ảnh.

59. **The way it works is straightforward.**  
    Cơ chế hoạt động rất đơn giản.

60. **The producer sends a message to the queue and then forgets about it.**  
    Producer gửi một message vào queue rồi không cần quan tâm thêm.

61. **It does not care when, or even whether, the message gets processed.**  
    Producer không quan tâm message được xử lý khi nào, thậm chí có được xử lý hay không.

62. **That is not the producer's responsibility.**  
    Đó không phải trách nhiệm của producer.

63. **It simply sends the message and moves on.**  
    Producer chỉ gửi message rồi tiếp tục công việc khác.

64. **On the other end, the consumer pulls messages from the queue and processes them at its own pace.**  
    Ở đầu bên kia, consumer lấy message khỏi queue và xử lý theo tốc độ của mình.

65. **The queue's entire job is to retain those messages until someone is ready to handle them.**  
    Toàn bộ nhiệm vụ của queue là giữ các message cho đến khi có consumer sẵn sàng xử lý.

66. **It is simply a buffer between the two services.**  
    Nó đơn giản là một buffer nằm giữa hai service.

67. **The key property here is called decoupling.**  
    Thuộc tính quan trọng ở đây được gọi là decoupling.

68. **The producer and consumer do not know about each other.**  
    Producer và consumer không biết về nhau.

69. **They do not need to.**  
    Chúng cũng không cần biết.

70. **This lets you scale them independently and replace either side without directly affecting the other.**  
    Điều này cho phép bạn scale hai phía độc lập và thay thế một phía mà không ảnh hưởng trực tiếp đến phía còn lại.

71. **If you need more consumers, that's fine.**  
    Nếu cần thêm consumer, không có vấn đề gì.

72. **You can add more consumer servers while leaving the producers unchanged; likewise, you can scale producers while keeping only the one or two consumers you already had.**  
    Bạn có thể thêm consumer server mà không thay đổi producer; tương tự, có thể scale producer trong khi vẫn giữ nguyên một hoặc hai consumer hiện có.

73. **To wrap up this introduction, here is a simple analogy from school that often helps candidates: think of a kitchen.**  
    Để kết thúc phần giới thiệu, đây là một phép so sánh đơn giản thường giúp ứng viên dễ hiểu hơn: hãy nghĩ đến một nhà bếp.

74. **The waiter takes your order and puts it on the ticket rail.**  
    Nhân viên phục vụ nhận order rồi đặt phiếu lên thanh treo phiếu.

75. **The cook takes the ticket when ready, while the waiter serves other tables instead of standing there waiting for the food.**  
    Đầu bếp lấy phiếu khi sẵn sàng, còn nhân viên phục vụ tiếp tục phục vụ bàn khác thay vì đứng chờ món ăn.

76. **The ticket rail decouples the front of house from the back of house in exactly the same way that a message queue decouples producers from consumers.**  
    Thanh treo phiếu tách biệt khu vực phục vụ với khu vực bếp, giống như message queue tách biệt producer khỏi consumer.

77. **It is a pretty straightforward example.**  
    Đây là một ví dụ khá trực quan.

## 4. Acknowledgement và ngăn xử lý trùng

78. **Now that we know what a message queue is, let's discuss how it works under the hood.**  
    Sau khi đã hiểu message queue là gì, hãy tìm hiểu cơ chế bên dưới của nó.

79. **There are a few mechanisms you need to understand, and each solves a real problem.**  
    Có một số cơ chế bạn cần hiểu, và mỗi cơ chế giải quyết một vấn đề thực tế.

80. **Let's start with acknowledgements.**  
    Hãy bắt đầu với acknowledgement.

81. **Consider this scenario.**  
    Hãy xem xét tình huống sau.

82. **A worker pulls a message from the queue and starts processing the photo.**  
    Một worker lấy message khỏi queue và bắt đầu xử lý ảnh.

83. **Halfway through, the worker crashes for some reason.**  
    Giữa chừng, worker crash vì một lý do nào đó.

84. **It might run out of memory.**  
    Có thể worker bị hết memory.

85. **Anything can happen here.**  
    Nhiều sự cố khác đều có thể xảy ra.

86. **What happens to that message?**  
    Message đó sẽ ra sao?

87. **If the queue deletes the message as soon as the worker takes it, the photo is now lost and will never be processed.**  
    Nếu queue xóa message ngay khi worker nhận nó, ảnh đó sẽ bị mất và không bao giờ được xử lý.

88. **That user's upload is effectively lost forever.**  
    Upload của người dùng về cơ bản sẽ bị mất vĩnh viễn.

89. **That would clearly be very bad.**  
    Đây rõ ràng là một kết quả rất tệ.

90. **Acknowledgements solve this problem.**  
    Acknowledgement giải quyết vấn đề này.

91. **When a consumer pulls a message from the queue, the queue does not delete it immediately.**  
    Khi consumer lấy một message khỏi queue, queue không xóa message đó ngay lập tức.

92. **Instead, the consumer must explicitly send an acknowledgement, or ack, back to the queue saying, “I'm done with this one.”**  
    Thay vào đó, consumer phải gửi rõ ràng một acknowledgement, hay `ack`, về queue để báo rằng: “Tôi đã xử lý xong message này.”

93. **Only then can the queue delete it; if the consumer crashes before sending the ack, the queue assumes the message was not processed and redelivers it.**  
    Chỉ khi đó queue mới xóa message; nếu consumer crash trước khi gửi `ack`, queue giả định message chưa được xử lý và giao lại nó.

94. **The message is redelivered to another consumer so that no work is lost.**  
    Message được giao lại cho consumer khác để không công việc nào bị mất.

95. **Great.**  
    Rất tốt.

96. **The queue retains messages until consumers acknowledge them.**  
    Queue giữ message cho đến khi consumer xác nhận đã xử lý.

97. **But think about what this actually means.**  
    Nhưng hãy xem điều đó thực sự kéo theo điều gì.

98. **While worker A spends four seconds processing a message and has not acknowledged it yet, that message is technically still in the queue.**  
    Trong bốn giây worker A xử lý message và chưa gửi acknowledgement, về mặt kỹ thuật message vẫn nằm trong queue.

99. **What stops worker B from taking it too?**  
    Điều gì ngăn worker B cũng lấy message đó?

100. **You could then have two workers doing the same work, which is wasteful at best and may be dangerous or corrupt system state.**  
     Khi đó hai worker có thể thực hiện cùng một công việc; nhẹ thì lãng phí tài nguyên, nặng hơn có thể gây nguy hiểm hoặc làm sai state của hệ thống.

101. **Different queuing systems solve this problem in different ways.**  
     Các hệ thống queue khác nhau giải quyết vấn đề này theo những cách khác nhau.

102. **In SQS, Amazon's native message queue, a message becomes invisible to all other consumers for a configurable window—say, 30 seconds—when a consumer receives it.**  
     Trong SQS, message queue native của Amazon, khi một consumer nhận message, message đó sẽ bị ẩn với các consumer khác trong một khoảng thời gian cấu hình được, chẳng hạn 30 giây.

103. **If the consumer finishes and acknowledges within that window, the message is removed.**  
     Nếu consumer xử lý xong và gửi acknowledgement trong khoảng thời gian đó, message sẽ bị xóa.

104. **If it does not, the message automatically becomes visible again so another consumer can retry it.**  
     Nếu không, message sẽ tự động hiển thị trở lại để consumer khác thử lại.

105. **It is effectively a configurable window during which consumers cannot process the same message twice.**  
     Về bản chất, đây là một khoảng thời gian cấu hình được mà trong đó các consumer không thể xử lý trùng cùng một message.

106. **Kafka takes a different approach.**  
     Kafka sử dụng một cách tiếp cận khác.

107. **It assigns each partition—which we'll discuss shortly—to exactly one consumer in a group, so there is no competition in the first place.**  
     Kafka gán mỗi partition — khái niệm sẽ được nói đến ngay sau đây — cho đúng một consumer trong một group, vì vậy ngay từ đầu đã không có cạnh tranh.

108. **Only one consumer reads from any given logical queue.**  
     Chỉ một consumer đọc từ mỗi logical queue cụ thể.

109. **RabbitMQ, another popular message queue, uses channel-level prefetch limits and ack timeouts to manage this.**  
     RabbitMQ, một message queue phổ biến khác, dùng prefetch limit ở cấp channel và ack timeout để quản lý vấn đề này.

110. **We will not cover all those details, but you should know that all these queues have a way to prevent duplicate processing.**  
     Chúng ta sẽ không đi sâu vào mọi chi tiết, nhưng bạn nên biết rằng tất cả các queue này đều có cơ chế ngăn xử lý trùng.

111. **Whatever queue you choose, it may be worth learning exactly how it implements that mechanism.**  
     Với queue mà bạn chọn, nên tìm hiểu chính xác nó triển khai cơ chế đó như thế nào.

112. **Although implementations differ, the concept is always the same.**  
     Dù cách triển khai khác nhau, khái niệm cốt lõi vẫn giống nhau.

113. **Every queuing system needs a way to ensure that a message is actively processed by only one consumer at a time.**  
     Mọi hệ thống queue đều cần cách bảo đảm tại một thời điểm, một message chỉ được một consumer chủ động xử lý.

## 5. Delivery guarantee và idempotency

114. **Even with acknowledgements and duplicate-processing prevention, there is still a tricky edge case.**  
     Ngay cả khi có acknowledgement và cơ chế ngăn xử lý trùng, vẫn còn một edge case khó xử lý.

115. **What if a worker processes a message successfully but crashes immediately before sending the acknowledgement?**  
     Điều gì xảy ra nếu worker xử lý message thành công nhưng crash ngay trước khi gửi acknowledgement?

116. **It never sends the ack.**  
     Worker không gửi được `ack`.

117. **The queue now believes the message was never processed, so it redelivers it to another consumer.**  
     Queue cho rằng message chưa được xử lý nên giao lại cho consumer khác.

118. **The same photo gets processed twice.**  
     Cùng một ảnh bị xử lý hai lần.

119. **For resizing photos and running content moderation, that may not matter.**  
     Với việc resize ảnh và kiểm duyệt nội dung, điều đó có thể không gây vấn đề.

120. **Doing that work twice may have no harmful effect.**  
     Thực hiện công việc đó hai lần có thể không tạo ra tác động xấu.

121. **But what if the message says, “Charge Evan $50,” in a banking application?**  
     Nhưng nếu message trong một ứng dụng ngân hàng là: “Thu của Evan 50 USD” thì sao?

122. **That duplicate message has now charged me $100.**  
     Message bị trùng đó khiến tôi bị thu 100 USD.

123. **That is obviously unacceptable.**  
     Điều đó rõ ràng không thể chấp nhận được.

124. **In discussions of message queues, this problem is addressed through delivery guarantees.**  
     Khi bàn về message queue, vấn đề này được xử lý thông qua delivery guarantee.

125. **There are three delivery guarantees you should know, because your interviewer may ask about them.**  
     Có ba loại delivery guarantee bạn cần biết vì interviewer có thể hỏi đến chúng.

126. **The first, and by far the most common, is at-least-once delivery.**  
     Loại đầu tiên, cũng là loại phổ biến nhất, là at-least-once delivery.

127. **It means the queue guarantees that every message is delivered at least once, but it may be delivered more than once.**  
     Điều này có nghĩa queue đảm bảo mọi message được giao ít nhất một lần, nhưng message có thể được giao nhiều hơn một lần.

128. **The implication is that your consumers must be idempotent.**  
     Hệ quả là consumer của bạn phải có tính idempotent.

129. **Idempotent means that processing the same message twice produces exactly the same result.**  
     Idempotent nghĩa là xử lý cùng một message hai lần vẫn tạo ra chính xác cùng một kết quả.

130. **Here is an example.**  
     Đây là một ví dụ.

131. **If the message says, “Set user 123's profile photo to photo 5,” running it twice is fine.**  
     Nếu message là: “Đặt ảnh đại diện của user 123 thành ảnh 5”, chạy hai lần vẫn không sao.

132. **You get exactly the same result.**  
     Bạn nhận được chính xác cùng một kết quả.

133. **The first execution sets it to photo 5.**  
     Lần chạy đầu đặt ảnh thành ảnh 5.

134. **The second execution simply sets it to photo 5 again, which it already was, so there is no problem.**  
     Lần chạy thứ hai chỉ đặt lại thành ảnh 5, vốn đã là giá trị hiện tại, nên không có vấn đề gì.

135. **But if the message says, “Increment user 123's post count by one,” running it twice is a problem.**  
     Nhưng nếu message là: “Tăng số bài viết của user 123 thêm một”, việc chạy hai lần sẽ gây lỗi.

136. **You have now incremented the post count by two.**  
     Khi đó bạn đã tăng số bài viết thêm hai.

137. **In practice, you either design operations to be naturally idempotent, as in the photo example, or check whether an action has already completed before doing it again.**  
     Trong thực tế, bạn thiết kế operation có tính idempotent tự nhiên như ví dụ ảnh, hoặc kiểm tra action đã hoàn tất hay chưa trước khi thực hiện lại.

138. **For the post-count example, the work could instead be, “Update user 123's post count to 54,” where 54 is the previous value plus one.**  
     Với ví dụ đếm bài viết, công việc có thể đổi thành: “Cập nhật số bài viết của user 123 thành 54”, trong đó 54 là giá trị trước đó cộng một.

139. **Right?**  
     Đúng vậy.

140. **That way, running it twice always leaves the result at 54.**  
     Theo cách đó, chạy hai lần thì kết quả cuối vẫn luôn là 54.

141. **At-least-once delivery with idempotent consumers is the key combination.**  
     At-least-once delivery kết hợp với consumer idempotent là phương án cốt lõi.

142. **It is almost always the right answer, both in production and in an interview.**  
     Đây gần như luôn là câu trả lời phù hợp, cả trong production lẫn trong phỏng vấn.

143. **If your interviewer asks what you will use, it is usually right to choose at-least-once delivery and ensure your consumers are idempotent.**  
     Nếu interviewer hỏi bạn sẽ dùng gì, lựa chọn thường phù hợp là at-least-once delivery và bảo đảm các consumer có tính idempotent.

144. **The second guarantee is called at-most-once delivery.**  
     Loại đảm bảo thứ hai được gọi là at-most-once delivery.

145. **This is essentially fire and forget.**  
     Về cơ bản, đây là cơ chế fire-and-forget.

146. **A consumer takes a message from the queue, and the queue deletes it immediately; if something goes wrong, at most one consumer processed it.**  
     Consumer lấy message khỏi queue và queue xóa nó ngay lập tức; nếu có sự cố, nhiều nhất chỉ một consumer từng xử lý message đó.

147. **In the worst case, nobody processed it.**  
     Trong trường hợp xấu nhất, không consumer nào xử lý nó.

148. **You generally use this only for things like analytics events or metrics, where losing a few data points is acceptable.**  
     Bạn thường chỉ dùng cách này cho analytics event hoặc metric, nơi việc mất một vài data point là chấp nhận được.

149. **You must be able to accept message loss when using at-most-once delivery.**  
     Khi dùng at-most-once delivery, bạn phải chấp nhận khả năng mất message.

150. **The third guarantee is the holy grail.**  
     Loại đảm bảo thứ ba được xem như mục tiêu lý tưởng.

151. **It is exactly-once delivery.**  
     Đó là exactly-once delivery.

152. **As the name implies, every message is processed exactly one time.**  
     Đúng như tên gọi, mỗi message được xử lý chính xác một lần.

153. **The reality is that true exactly-once delivery is extremely difficult to achieve in distributed systems.**  
     Thực tế là true exactly-once delivery cực kỳ khó đạt được trong distributed system.

154. **Kafka supports a form of exactly-once behavior for specific patterns within its own ecosystem.**  
     Kafka hỗ trợ một dạng exactly-once cho một số pattern cụ thể trong chính ecosystem của nó.

155. **But it comes with real trade-offs and limitations.**  
     Tuy nhiên, cách này đi kèm những trade-off và giới hạn thực tế.

156. **Do not promise exactly-once delivery in an interview unless you can explain and defend the mechanism.**  
     Đừng cam kết exactly-once delivery trong phỏng vấn nếu bạn không thể giải thích và bảo vệ cơ chế triển khai.

157. **At-least-once delivery with idempotent consumers is safer, more practical, and what production systems almost always use.**  
     At-least-once delivery với consumer idempotent an toàn hơn, thực tế hơn và là phương án gần như luôn được dùng trong production.

## 6. Khi nào nên dùng message queue?

158. **Now that we understand how queues work under the hood, the next question is when you should actually use one.**  
     Sau khi hiểu cơ chế bên dưới của queue, câu hỏi tiếp theo là khi nào bạn thực sự nên dùng nó.

159. **There are four signals that may lead you to introduce a queue in an interview.**  
     Có bốn dấu hiệu có thể khiến bạn đưa queue vào thiết kế trong buổi phỏng vấn.

160. **They are very similar to the motivating example we started with.**  
     Các dấu hiệu này rất giống với ví dụ mở đầu.

161. **The first signal is asynchronous work.**  
     Dấu hiệu đầu tiên là công việc asynchronous.

162. **This applies when a user does not need an immediate result, such as sending an email, generating a report, or processing uploads.**  
     Trường hợp này áp dụng khi người dùng không cần kết quả ngay lập tức, chẳng hạn gửi email, tạo report hoặc xử lý upload.

163. **The litmus test is simple.**  
     Tiêu chí kiểm tra rất đơn giản.

164. **Ask whether the user needs the result of this operation right now or can wait a little.**  
     Hãy hỏi liệu người dùng có cần kết quả của operation ngay lúc này hay có thể chờ một chút.

165. **If the user does not need it immediately, the work is a great candidate for a queue and asynchronous worker processing.**  
     Nếu người dùng không cần kết quả ngay, công việc đó rất phù hợp để đưa vào queue và xử lý asynchronous bằng worker.

166. **The second signal is bursty traffic.**  
     Dấu hiệu thứ hai là traffic tăng đột biến.

167. **As in our example, you need to absorb traffic spikes without dropping requests.**  
     Giống như trong ví dụ, bạn cần hấp thụ traffic spike mà không làm mất request.

168. **The queue smooths the load by acting as a buffer and accumulating a backlog that consumers process when they have time and resources.**  
     Queue làm phẳng tải bằng cách đóng vai trò buffer và tích lũy backlog để consumer xử lý khi có đủ thời gian và tài nguyên.

169. **The third signal is decoupling.**  
     Dấu hiệu thứ ba là nhu cầu decoupling.

170. **The producer and consumer may have completely different scaling or hardware requirements.**  
     Producer và consumer có thể có yêu cầu scale hoặc hardware hoàn toàn khác nhau.

171. **In the image-processing example, the upload services are very lightweight.**  
     Trong ví dụ xử lý ảnh, các upload service rất nhẹ.

172. **They only accept a file and put a message on the queue, while processing workers may require GPUs or powerful machines with lots of memory.**  
     Các service này chỉ nhận file rồi đưa message vào queue, trong khi worker xử lý có thể cần GPU hoặc máy mạnh với nhiều memory.

173. **With a queue between them, you can scale and provision each side independently.**  
     Khi có queue ở giữa, bạn có thể scale và provision từng phía độc lập.

174. **You are not forced to run expensive GPU instances merely to handle uploads.**  
     Bạn không bị buộc phải chạy các GPU instance đắt tiền chỉ để tiếp nhận upload.

175. **This can make the system more cost-efficient.**  
     Điều này giúp hệ thống tối ưu chi phí hơn.

176. **The fourth signal is reliability.**  
     Dấu hiệu thứ tư là reliability.

177. **This matters when you cannot afford to lose work.**  
     Dấu hiệu này quan trọng khi bạn không thể chấp nhận mất công việc.

178. **If a downstream service is temporarily unavailable, the queue retains the message until that service returns online.**  
     Nếu downstream service tạm thời không khả dụng, queue giữ message cho đến khi service hoạt động trở lại.

179. **That ensures you do not lose anything.**  
     Cách này bảo đảm bạn không làm mất dữ liệu hay công việc nào.

180. **One important warning—especially for junior and mid-level candidates—is to be careful about introducing a queue into a synchronous workload.**  
     Một cảnh báo quan trọng, đặc biệt với ứng viên junior và mid-level, là hãy cẩn thận khi đưa queue vào workload synchronous.

181. **A queue does not belong there.**  
     Queue không phù hợp trong trường hợp đó.

182. **If your non-functional requirements demand strong latency, such as a response under 500 milliseconds, adding a queue nearly guarantees that you will violate that constraint.**  
     Nếu non-functional requirement yêu cầu latency nghiêm ngặt, chẳng hạn response dưới 500 mili giây, việc thêm queue gần như chắc chắn sẽ phá vỡ constraint đó.

183. **You introduce complexity in returning the result to the client, and the nature of these systems itself works against the latency constraint.**  
     Bạn vừa tạo thêm độ phức tạp trong việc trả kết quả về client, vừa đi ngược lại latency constraint do bản chất hoạt động của hệ thống queue.

184. **Queues are for work that can be done later, even if “later” only means a few seconds from now.**  
     Queue dành cho công việc có thể làm sau, dù “sau” chỉ là vài giây nữa.

## 7. Scaling, partition và consumer group

185. **Now let's get into some of the deep dives.**  
     Bây giờ hãy đi vào một số chủ đề chuyên sâu.

186. **This is everybody's favorite part.**  
     Đây là phần mọi người yêu thích.

187. **These are the topics interviewers love to explore once you introduce a queue into your system.**  
     Đây là những chủ đề interviewer thường đào sâu sau khi bạn đưa queue vào hệ thống.

188. **It is important to be prepared for these questions.**  
     Bạn cần chuẩn bị kỹ cho những câu hỏi này.

189. **You just drew a message queue on the whiteboard.**  
     Bạn vừa vẽ một message queue lên bảng.

190. **Here is what the interviewer may ask next.**  
     Sau đây là những gì interviewer có thể hỏi tiếp.

191. **The first topic is scaling.**  
     Chủ đề đầu tiên là scaling.

192. **They may ask, “How does your queue handle increasing throughput?” A single queue can handle only so much.**  
     Họ có thể hỏi: “Queue của bạn xử lý throughput ngày càng tăng như thế nào?” Một queue đơn lẻ chỉ có giới hạn xử lý nhất định.

193. **When you need more capacity, you partition the queue.**  
     Khi cần thêm capacity, bạn partition queue.

194. **Partitioning means splitting the queue into multiple independent sequences, or subqueues, of messages.**  
     Partitioning nghĩa là chia queue thành nhiều chuỗi message độc lập, hay các subqueue.

195. **Different workers can process different partitions in parallel, so throughput scales horizontally with the number of partitions.**  
     Các worker khác nhau có thể xử lý các partition khác nhau song song, vì vậy throughput scale horizontally theo số lượng partition.

196. **By splitting the queue into multiple partitions—effectively multiple logical queues—you can have multiple consumers processing simultaneously and increase throughput.**  
     Bằng cách chia queue thành nhiều partition — về bản chất là nhiều logical queue — bạn có thể cho nhiều consumer xử lý đồng thời và tăng throughput.

197. **On the consumer side, you have consumer groups.**  
     Ở phía consumer, chúng ta có consumer group.

198. **A consumer group is a pool of workers that divide the partitions among themselves.**  
     Consumer group là một pool các worker phân chia các partition cho nhau.

199. **If you have six partitions and three consumers in a group, each consumer can handle two partitions.**  
     Nếu có sáu partition và ba consumer trong một group, mỗi consumer có thể xử lý hai partition.

200. **If you need to go faster, you can add more consumers.**  
     Nếu cần xử lý nhanh hơn, bạn có thể thêm consumer.

201. **However, there is an important ceiling.**  
     Tuy nhiên, có một giới hạn quan trọng.

202. **You cannot effectively have more consumers than partitions.**  
     Về mặt hiệu quả, số consumer không thể nhiều hơn số partition.

203. **If you have six partitions and six consumers, adding a seventh consumer does not help because there is no partition left for it to consume.**  
     Nếu có sáu partition và sáu consumer, thêm consumer thứ bảy sẽ không có ích vì không còn partition nào để consumer đó đọc.

204. **Hopefully that makes sense.**  
     Hy vọng điều này dễ hiểu.

205. **The partition key—which determines which partition receives a message—is extremely important.**  
     Partition key — thứ quyết định message được đưa vào partition nào — cực kỳ quan trọng.

206. **It is analogous to choosing a shard key or partition key in a database.**  
     Việc này tương tự như chọn shard key hoặc partition key trong database.

207. **It matters for two primary reasons.**  
     Nó quan trọng vì hai lý do chính.

208. **The first reason is ordering.**  
     Lý do đầu tiên là ordering.

209. **Messages with the same partition key always go to the same partition.**  
     Các message có cùng partition key luôn đi vào cùng một partition.

210. **Ordering is guaranteed within a partition because the messages sit in the same subqueue.**  
     Ordering được đảm bảo bên trong một partition vì các message nằm trong cùng một subqueue.

211. **Consider the bank-transaction example again.**  
     Hãy xem lại ví dụ giao dịch ngân hàng.

212. **A user deposits $100 and then withdraws $50.**  
     Người dùng gửi vào 100 USD rồi rút 50 USD.

213. **They should clearly be able to do this.**  
     Rõ ràng người dùng phải thực hiện được thao tác này.

214. **They put $100 into the bank.**  
     Họ đã gửi 100 USD vào ngân hàng.

215. **Now they want to take $50 out.**  
     Bây giờ họ muốn rút 50 USD.

216. **If those messages land on different partitions, the withdrawal may be processed first and rejected because the account appears empty at that moment.**  
     Nếu hai message rơi vào các partition khác nhau, lệnh rút tiền có thể được xử lý trước và bị từ chối vì tại thời điểm đó tài khoản có vẻ chưa có tiền.

217. **Using account ID as the partition key sends both messages to the same partition because they concern the same account.**  
     Dùng account ID làm partition key sẽ đưa cả hai message vào cùng một partition vì chúng liên quan đến cùng một tài khoản.

218. **They remain in the correct order, so the system adds $100 before subtracting $50.**  
     Các message giữ đúng thứ tự, vì vậy hệ thống cộng 100 USD trước khi trừ 50 USD.

219. **Right?**  
     Đúng vậy.

220. **The second reason partition-key choice matters is even distribution.**  
     Lý do thứ hai khiến việc chọn partition key quan trọng là khả năng phân phối đồng đều.

221. **You want partition keys to spread work fairly evenly across partitions.**  
     Bạn muốn partition key phân phối công việc tương đối đồng đều giữa các partition.

222. **If a ride-sharing application partitions by city, New York City may be overwhelmed while Boise receives almost nothing; this is a hot partition.**  
     Nếu ứng dụng gọi xe partition theo thành phố, New York City có thể bị quá tải trong khi Boise gần như không có traffic; đây là hot partition.

223. **A more evenly distributed key, such as ride ID, avoids one consumer doing all the work while another sits idle.**  
     Một key được phân phối đồng đều hơn, chẳng hạn ride ID, giúp tránh tình trạng một consumer làm toàn bộ công việc trong khi consumer khác ngồi không.

224. **There is a real trade-off: the key that provides ordering may not be the key that gives the best distribution.**  
     Có một trade-off thực tế: key đảm bảo ordering có thể không phải key mang lại phân phối tốt nhất.

225. **Choosing the right partition key is worth careful thought in an interview because of its consequences for both ordering and distribution.**  
     Trong phỏng vấn, bạn nên cân nhắc kỹ partition key vì nó ảnh hưởng đến cả ordering lẫn distribution.

## 8. Backpressure và giám sát backlog

226. **The next deep-dive question is what happens when producers outpace consumers.**  
     Câu hỏi chuyên sâu tiếp theo là điều gì xảy ra khi producer tạo message nhanh hơn consumer xử lý.

227. **If producers create messages faster than consumers process them, the queue keeps growing.**  
     Nếu producer tạo message nhanh hơn tốc độ consumer xử lý, queue sẽ liên tục dài ra.

228. **A queue does not solve a capacity problem.**  
     Queue không giải quyết vấn đề thiếu capacity.

229. **It only delays the problem.**  
     Nó chỉ trì hoãn vấn đề.

230. **It is buying you time.**  
     Queue đang giúp bạn có thêm thời gian.

231. **If you receive 300 messages per second but consumers handle only 200, the queue grows by 100 messages every second and can never catch up.**  
     Nếu hệ thống nhận 300 message mỗi giây nhưng consumer chỉ xử lý được 200, queue sẽ tăng thêm 100 message mỗi giây và không bao giờ bắt kịp.

232. **Eventually, the queue runs out of memory and things go wrong.**  
     Cuối cùng queue sẽ hết memory và sự cố xảy ra.

233. **What can you do?**  
     Bạn có thể làm gì?

234. **There are a few options.**  
     Có một vài lựa chọn.

235. **The first is scaling.**  
     Lựa chọn đầu tiên là scaling.

236. **You can configure autoscaling: monitor queue depth, add consumers when it grows too large, or add partitions to the queue.**  
     Bạn có thể cấu hình autoscaling: theo dõi queue depth, thêm consumer khi queue quá dài hoặc thêm partition vào queue.

237. **The second option, and often what interviewers want to hear, is applying backpressure to the producers.**  
     Lựa chọn thứ hai, cũng thường là điều interviewer muốn nghe, là áp dụng backpressure lên producer.

238. **In other words, slow the producers down.**  
     Nói cách khác, hãy làm chậm producer.

239. **Start rejecting messages or return an error to the client saying, “We're overloaded right now; please try again in a minute.”**  
     Bắt đầu từ chối message hoặc trả lỗi cho client rằng: “Hiện hệ thống đang quá tải; vui lòng thử lại sau một phút.”

240. **At the bare minimum, configure alerts on queue depth so you know when this is happening.**  
     Ở mức tối thiểu, hãy cấu hình alert trên queue depth để biết khi tình trạng này xảy ra.

241. **Monitoring and alerting are important here.**  
     Monitoring và alerting rất quan trọng trong trường hợp này.

242. **Be ready to discuss this topic.**  
     Hãy sẵn sàng thảo luận chủ đề này.

243. **Interviewers want to know that you understand a queue is not magic.**  
     Interviewer muốn biết rằng bạn hiểu queue không phải phép màu.

244. **It is a buffer, not a solution to insufficient capacity.**  
     Queue là buffer, không phải giải pháp cho capacity không đủ.

245. **Moving on.**  
     Chúng ta chuyển sang phần tiếp theo.

## 9. Poison message, retry và dead-letter queue

246. **Sometimes a message simply fails to process.**  
     Đôi khi một message không thể xử lý thành công.

247. **Your interviewer may ask what happens when a message fails.**  
     Interviewer có thể hỏi điều gì xảy ra khi một message xử lý thất bại.

248. **The image file may be corrupted, or a downstream service may be temporarily unavailable.**  
     File ảnh có thể bị hỏng hoặc downstream service có thể tạm thời không khả dụng.

249. **That is fine.**  
     Điều đó vẫn bình thường.

250. **Failures happen.**  
     Failure luôn có thể xảy ra.

251. **Think about our photo-upload example.**  
     Hãy quay lại ví dụ upload ảnh.

252. **What if I upload a corrupted photo?**  
     Điều gì xảy ra nếu tôi upload một ảnh bị hỏng?

253. **It will never succeed.**  
     Việc xử lý sẽ không bao giờ thành công.

254. **No matter how many times you retry, it will continue to fail.**  
     Dù retry bao nhiêu lần, message vẫn tiếp tục thất bại.

255. **This common problem is called a poison message.**  
     Vấn đề phổ biến này được gọi là poison message.

256. **It sounds worse than it is: it is simply a malformed or problematic message that crashes the consumer every time and cannot recover.**  
     Tên gọi nghe có vẻ đáng sợ, nhưng thực chất đây chỉ là message sai định dạng hoặc có vấn đề, khiến consumer crash mỗi lần xử lý và không thể phục hồi.

257. **Without guardrails, it retries forever.**  
     Nếu không có guardrail, message sẽ được retry mãi mãi.

258. **Meanwhile, everyone else is stuck behind it waiting.**  
     Trong khi đó, tất cả message phía sau bị chặn và phải chờ.

259. **It consumes all the resources of that consumer indefinitely.**  
     Poison message tiêu tốn toàn bộ tài nguyên của consumer đó vô thời hạn.

260. **To solve this, most queuing systems let you configure a maximum retry count.**  
     Để giải quyết, hầu hết hệ thống queue cho phép cấu hình số lần retry tối đa.

261. **The message may be retried five or six times.**  
     Message có thể được retry năm hoặc sáu lần.

262. **If it still has not succeeded after five attempts, the system moves it to a dead-letter queue, or DLQ, instead of retrying forever.**  
     Nếu message vẫn thất bại sau năm lần thử, hệ thống chuyển nó sang dead-letter queue, hay DLQ, thay vì retry vô hạn.

263. **A DLQ is a separate queue—or sometimes a separate partition—where failed messages wait for someone to inspect them and determine what went wrong.**  
     DLQ là một queue riêng — hoặc đôi khi là một partition riêng — nơi các message thất bại chờ được kiểm tra để xác định nguyên nhân.

264. **Meanwhile, the main queue keeps moving.**  
     Trong lúc đó, main queue vẫn tiếp tục xử lý.

265. **Instead of putting a failing message back on the main queue, put it elsewhere so an administrator can inspect and fix it later.**  
     Thay vì đưa message lỗi trở lại main queue, hãy chuyển nó sang nơi khác để administrator có thể kiểm tra và xử lý sau.

266. **Nowadays, perhaps an AI model can inspect it.**  
     Ngày nay, có thể một AI model sẽ kiểm tra nó.

267. **Proactively mentioning this in an interview is valuable.**  
     Chủ động đề cập điều này trong phỏng vấn là một điểm cộng.

268. **It demonstrates seniority.**  
     Nó thể hiện mức độ senior của bạn.

269. **It shows that you will limit retries.**  
     Nó cho thấy bạn sẽ giới hạn số lần retry.

270. **It shows that you will add a dead-letter queue.**  
     Nó cho thấy bạn sẽ bổ sung dead-letter queue.

271. **It demonstrates that you understand failure scenarios.**  
     Nó chứng minh bạn hiểu các failure scenario.

## 10. Durability, fault tolerance và replay

272. **Speaking of failure scenarios, what about the ultimate failure scenario?**  
     Nhắc đến failure scenario, vậy còn tình huống nghiêm trọng nhất thì sao?

273. **What happens if the queue goes down?**  
     Điều gì xảy ra nếu queue ngừng hoạt động?

274. **This is a question about durability and fault tolerance, especially if they appear in your non-functional requirements.**  
     Đây là câu hỏi về durability và fault tolerance, đặc biệt khi chúng xuất hiện trong non-functional requirement.

275. **It is something you will want to discuss.**  
     Đây là nội dung bạn nên thảo luận.

276. **Modern message queues such as Kafka persist messages to disk and can replicate them across multiple brokers.**  
     Các message queue hiện đại như Kafka ghi message bền vững xuống disk và có thể replicate chúng trên nhiều broker.

277. **“Broker” is the term used in the Kafka ecosystem, but brokers are simply different servers.**  
     `Broker` là thuật ngữ trong ecosystem Kafka, nhưng về bản chất broker chỉ là các server khác nhau.

278. **If one broker goes down, another replica has the data, much like read replicas in databases.**  
     Nếu một broker ngừng hoạt động, replica khác vẫn có dữ liệu, tương tự read replica trong database.

279. **It is the same basic concept.**  
     Đây là cùng một khái niệm cơ bản.

280. **In this way, no messages are lost.**  
     Nhờ vậy, không message nào bị mất.

281. **Kafka is particularly interesting because it stores messages on disk with a configurable retention window.**  
     Kafka đặc biệt thú vị vì nó lưu message trên disk với retention window có thể cấu hình.

282. **You can keep messages for a day, a week, or even forever if you have the capacity.**  
     Bạn có thể giữ message trong một ngày, một tuần hoặc thậm chí vĩnh viễn nếu có đủ capacity.

283. **This means you can replay messages from the past, which is a powerful recovery mechanism.**  
     Điều này có nghĩa bạn có thể replay các message cũ, một cơ chế recovery rất mạnh.

284. **You may need to reprocess data after an outage or after deploying a new consumer version.**  
     Bạn có thể cần xử lý lại dữ liệu sau outage hoặc sau khi triển khai phiên bản consumer mới.

285. **If consumers are offline for an hour, the Kafka queue simply accumulates a backlog.**  
     Nếu consumer offline trong một giờ, Kafka queue chỉ đơn giản tích lũy backlog.

286. **That is not a problem.**  
     Điều đó không phải vấn đề.

287. **When the consumer returns, it resumes consuming those messages.**  
     Khi consumer hoạt động trở lại, nó tiếp tục đọc các message đó.

288. **If a broken consumer processed messages incorrectly, you can deploy a new consumer and tell it to reprocess from an hour ago, even though those messages were already consumed.**  
     Nếu một consumer lỗi đã xử lý message sai, bạn có thể triển khai consumer mới và yêu cầu nó xử lý lại từ một giờ trước, dù các message đó đã được consume.

289. **That lets us repair what was broken.**  
     Cơ chế này cho phép chúng ta sửa hậu quả của lỗi trước đó.

## 11. Kafka, SQS và RabbitMQ

290. **Speaking of Kafka, let's quickly review the most common message-queue technologies.**  
     Nhắc đến Kafka, hãy điểm nhanh các công nghệ message queue phổ biến nhất.

291. **You certainly do not need to know all of them for an interview.**  
     Bạn chắc chắn không cần biết tất cả chúng để đi phỏng vấn.

292. **But you should have at least one technology that you are comfortable discussing.**  
     Tuy nhiên, bạn nên có ít nhất một công nghệ mà mình có thể tự tin thảo luận.

293. **If you do not already have a default, choose Kafka.**  
     Nếu chưa có lựa chọn mặc định, hãy chọn Kafka.

294. **It is something of an industry standard for interviews.**  
     Kafka gần như là một tiêu chuẩn trong các buổi phỏng vấn.

295. **Let's walk through a few options.**  
     Hãy xem qua một vài lựa chọn.

296. **Of course, we will start with Kafka.**  
     Tất nhiên, chúng ta bắt đầu với Kafka.

297. **Kafka is probably the most widely used option and the one I recommend.**  
     Kafka có lẽ là lựa chọn được dùng rộng rãi nhất và cũng là lựa chọn tôi khuyên dùng.

298. **It is a distributed streaming platform that can act as both a message queue and a stream-processing system.**  
     Đây là một distributed streaming platform có thể hoạt động vừa như message queue, vừa như hệ thống stream processing.

299. **It is built for very high throughput.**  
     Kafka được xây dựng cho throughput rất cao.

300. **It is durable for the reasons we discussed.**  
     Kafka có durability cao vì những cơ chế đã đề cập.

301. **It writes messages to disk.**  
     Kafka ghi message xuống disk.

302. **It scales through partitions.**  
     Kafka scale thông qua partition.

303. **Right?**  
     Đúng vậy.

304. **The partition discussion earlier described how Kafka works.**  
     Phần thảo luận về partition trước đó chính là cách Kafka hoạt động.

305. **Kafka also supports consumer groups.**  
     Kafka cũng hỗ trợ consumer group.

306. **One thing that differentiates Kafka from a traditional queue is that messages are not removed immediately after consumption.**  
     Một điểm khác biệt giữa Kafka và queue truyền thống là message không bị xóa ngay sau khi được consume.

307. **This supports the earlier example in which you replay messages after consumer code changes.**  
     Điều này hỗ trợ ví dụ trước đó, khi bạn cần replay message sau khi code của consumer thay đổi.

308. **In Kafka, messages remain for the configured retention period.**  
     Trong Kafka, message được giữ lại trong retention period đã cấu hình.

309. **Multiple consumer groups can read the same data independently, and you can replay messages when needed.**  
     Nhiều consumer group có thể đọc cùng một dữ liệu độc lập, và bạn có thể replay message khi cần.

310. **The second option, which appears often in our written breakdowns, is SQS.**  
     Lựa chọn thứ hai, thường xuất hiện trong các bài phân tích của chúng tôi, là SQS.

311. **SQS stands for Amazon Simple Queue Service.**  
     SQS là viết tắt của Amazon Simple Queue Service.

312. **It is AWS's hosted message-queue service.**  
     Đây là dịch vụ message queue được AWS host và quản lý.

313. **It is simple and fully managed, so you do not need to manage infrastructure.**  
     SQS đơn giản và được managed hoàn toàn, vì vậy bạn không cần quản lý infrastructure.

314. **It comes in two basic flavors.**  
     Về cơ bản, SQS có hai loại.

315. **A standard queue offers best-effort ordering and very high throughput, while a FIFO queue offers strict ordering at lower throughput.**  
     Standard queue cung cấp best-effort ordering và throughput rất cao, còn FIFO queue cung cấp strict ordering với throughput thấp hơn.

316. **SQS is a strong choice when you want something straightforward, do not need advanced features, and can use a hosted cloud-provider solution in the interview.**  
     SQS là lựa chọn tốt khi bạn cần giải pháp đơn giản, không cần tính năng nâng cao và được phép dùng dịch vụ managed của cloud provider trong buổi phỏng vấn.

317. **The last option I'll mention is RabbitMQ.**  
     Lựa chọn cuối cùng tôi muốn đề cập là RabbitMQ.

318. **RabbitMQ is a more traditional message broker that supports complex routing patterns through exchanges and bindings.**  
     RabbitMQ là message broker truyền thống hơn, hỗ trợ routing pattern phức tạp thông qua exchange và binding.

319. **We do not have time to cover those details here, but the underlying concepts are the same.**  
     Chúng ta không có thời gian đi sâu vào các chi tiết đó ở đây, nhưng những khái niệm nền tảng vẫn giống nhau.

320. **RabbitMQ may be less common in system design interviews.**  
     RabbitMQ có thể ít xuất hiện hơn trong phỏng vấn system design.

321. **Still, it is worth knowing about, especially when you need sophisticated message-routing logic.**  
     Dù vậy, bạn vẫn nên biết đến RabbitMQ, đặc biệt trong trường hợp cần logic routing message phức tạp.

322. **To summarize this section, choose Kafka if you do not already have a go-to technology.**  
     Tóm lại, nếu chưa có công nghệ quen thuộc, hãy chọn Kafka.

323. **It is the most versatile option.**  
     Đây là lựa chọn linh hoạt nhất.

324. **If you want maximum simplicity in the AWS ecosystem, SQS is a great choice.**  
     Nếu muốn sự đơn giản tối đa trong ecosystem AWS, SQS là một lựa chọn rất tốt.

325. **It provides the visibility-timeout mechanism mentioned earlier.**  
     SQS cung cấp cơ chế visibility timeout đã đề cập trước đó.

326. **It offers a choice between ordering guarantees and looser guarantees with higher throughput.**  
     SQS cho phép chọn giữa ordering guarantee hoặc guarantee lỏng hơn nhưng có throughput cao hơn.

## 12. Tổng kết

327. **There you have it.**  
     Trên đây là toàn bộ nội dung chính.

328. **Hopefully you found this useful.**  
     Hy vọng nội dung này hữu ích với bạn.

329. **Here is a quick recap.**  
     Đây là phần tổng kết nhanh.

330. **Message queues decouple producers from consumers.**  
     Message queue tách biệt producer khỏi consumer.

331. **They buffer bursty traffic so that nothing gets dropped.**  
     Chúng làm buffer cho traffic đột biến để không message nào bị mất.

332. **They distribute work across pools of workers.**  
     Chúng phân phối công việc cho các pool worker.

333. **You should know when to use them, understand the pitfalls, and be specific and detailed when discussing them.**  
     Bạn nên biết khi nào cần dùng message queue, hiểu các rủi ro và trình bày cụ thể, chi tiết khi đưa chúng vào thiết kế.

334. **If you have questions or think I got something wrong, please leave a comment.**  
     Nếu bạn có câu hỏi hoặc cho rằng tôi trình bày sai điểm nào, hãy để lại bình luận.

335. **I respond to as many comments as I can.**  
     Tôi trả lời nhiều bình luận nhất có thể.

336. **The Excalidraw diagrams used in this video are linked in the description.**  
     Các sơ đồ Excalidraw được dùng trong video có link ở phần mô tả.

337. **Go ahead and check them out.**  
     Hãy mở chúng ra xem.

338. **You'll also find my LinkedIn there.**  
     Bạn cũng sẽ thấy LinkedIn của tôi ở đó.

339. **Connect with me and send me a message.**  
     Hãy kết nối và gửi tin nhắn cho tôi.

340. **Again, I respond to as many of those messages as I can.**  
     Một lần nữa, tôi sẽ cố gắng trả lời nhiều tin nhắn nhất có thể.

341. **I love hearing from you, especially when you have an interview success story to share.**  
     Tôi rất thích nhận tin từ các bạn, đặc biệt khi bạn có câu chuyện thành công trong phỏng vấn muốn chia sẻ.

342. **I'd love to celebrate with you.**  
     Tôi rất muốn được chúc mừng cùng bạn.

343. **Most importantly, good luck with your upcoming interviews.**  
     Quan trọng nhất, chúc bạn may mắn trong những buổi phỏng vấn sắp tới.

344. **You are going to do great.**  
     Bạn sẽ làm rất tốt.

345. **You are going to nail it.**  
     Bạn sẽ chinh phục được buổi phỏng vấn.

346. **You are putting in the work.**  
     Bạn đang thực sự đầu tư công sức để chuẩn bị.

347. **I'll see you soon.**  
     Hẹn sớm gặp lại bạn.

