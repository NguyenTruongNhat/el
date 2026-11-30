# Kafka vs RabbitMQ — So sánh và lựa chọn

> Bản dịch giữ các nhận định và số liệu của transcript gốc, không phải bản kiểm chứng kỹ thuật. Đã bỏ timestamp, giải mã HTML entity và chuẩn hóa ngắt câu. Các lỗi nhận dạng rõ nghĩa được sửa: “resizing messages” → “resizing images”, “attention” → “retention”, “item potent” → “idempotent”; “consumer” trong ví dụ đơn hàng được chuẩn hóa thành “customer”. Nguồn có phần kết đầy đủ.

## 1. Vì sao cần message queue?

1. **Kafka and RabbitMQ aren't interchangeable.**  
   Kafka và RabbitMQ không thể thay thế cho nhau một cách tùy ý.

2. **They solve different problems, and picking the wrong one can mean significant rework later.**  
   Chúng giải quyết những bài toán khác nhau; chọn sai có thể khiến bạn phải làm lại đáng kể về sau.

3. **But both exist to solve the same fundamental challenge, though.**  
   Tuy vậy, cả hai đều ra đời để giải quyết cùng một thách thức nền tảng.

4. **When one service needs to talk to another, the simplest option is a direct call.**  
   Khi một service cần giao tiếp với service khác, cách đơn giản nhất là gọi trực tiếp.

5. **Your order service makes an HTTP request to your inventory service, waits for a response, and moves on.**  
   Order service gửi một HTTP request đến inventory service, chờ response rồi tiếp tục.

6. **This works great until that inventory service is slow, or down, or getting hammered with traffic.**  
   Cách này hoạt động tốt cho đến khi inventory service chạy chậm, ngừng hoạt động hoặc bị dồn quá nhiều traffic.

7. **Suddenly, your order service is just stuck waiting, timing out, or dropping requests on the floor because it has nowhere to put them.**  
   Khi đó, order service đột nhiên bị kẹt chờ, timeout hoặc làm mất request vì không có chỗ để lưu chúng.

8. **Message queues like Kafka and RabbitMQ solve this because they add a buffer between your services.**  
   Các hệ thống hàng đợi message như Kafka và RabbitMQ giải quyết vấn đề này bằng cách thêm một bộ đệm giữa các service.

9. **Instead of calling the inventory service directly, your order service drops a message into a queue, and then just returns immediately.**  
   Thay vì gọi trực tiếp inventory service, order service đưa một message vào queue rồi trả về ngay.

10. **The inventory service can then pick up that message whenever it's ready and process it.**  
   Inventory service có thể lấy message đó ra và xử lý khi sẵn sàng.

11. **If the inventory service is slow, messages accumulate in the queue.**  
   Nếu inventory service chậm, các message sẽ tích lại trong queue.

12. **If you get a massive spike in orders during a flash sale, for example, the queue absorbs all of that traffic, and then lets your downstream services process it at whatever pace they can handle.**  
   Ví dụ, nếu số đơn hàng tăng đột biến trong một đợt flash sale, queue sẽ hấp thụ lượng traffic đó và để các service phía sau xử lý với tốc độ mà chúng đáp ứng được.

13. **So, Kafka and RabbitMQ both give you this decoupling.**  
   Như vậy, cả Kafka và RabbitMQ đều giúp tách rời các thành phần theo cách này.

14. **Producers, consumers, with a broker or a message queue in the middle.**  
   Có producer, consumer và một broker hoặc message queue ở giữa.

15. **But how they actually work under the hood is fundamentally different, and that's what needs to end up driving your decision-making when you're deciding which of the two to use in your project.**  
   Nhưng cách chúng hoạt động bên trong khác nhau về bản chất, và đó mới là yếu tố cần định hướng quyết định chọn công nghệ nào cho dự án.

## 2. RabbitMQ: message broker

16. **Starting with RabbitMQ, RabbitMQ is a traditional message broker, and it follows a mental model that most developers find pretty intuitive if you've ever used a queue-like data structure.**  
   Bắt đầu với RabbitMQ: đây là một message broker truyền thống, với mô hình mà phần lớn developer thấy khá trực quan nếu từng dùng cấu trúc dữ liệu dạng queue.

17. **A producer sends a message to a broker.**  
   Producer gửi message đến broker.

18. **The broker looks at some routing rules you've configured to figure out which queue that message belongs to, and then a consumer pulls the messages off of that queue.**  
   Broker xem các quy tắc routing bạn đã cấu hình để xác định message thuộc queue nào; sau đó consumer lấy message từ queue đó.

19. **Once the consumer acknowledges successful processing, RabbitMQ deletes the message.**  
   Khi consumer xác nhận đã xử lý thành công, RabbitMQ xóa message.

20. **The broker handles a lot for you.**  
   Broker làm giúp bạn khá nhiều việc.

21. **It routes messages to the right queues, tracks which messages have been delivered, and then it retries any failed deliveries.**  
   Nó chuyển message đến đúng queue, theo dõi message nào đã được giao và thử giao lại những message bị lỗi.

22. **When a message fails repeatedly, RabbitMQ moves it to a dead letter queue automatically so that you can debug it later.**  
   Khi một message liên tục bị lỗi, RabbitMQ tự động chuyển nó sang dead letter queue để bạn có thể debug sau.

23. **As the engineer, you configure these rules, and then the broker enforces them.**  
   Là kỹ sư, bạn cấu hình các quy tắc này, rồi broker thực thi chúng.

24. **Kafka doesn't have all of this built in.**  
   Kafka không tích hợp sẵn toàn bộ những cơ chế đó.

25. **If you need dead letter handling in Kafka, you end up building it yourself.**  
   Nếu cần xử lý dead letter trong Kafka, bạn phải tự xây dựng cơ chế đó.

26. **Now, from the perspective of the consumer, this is simple.**  
   Từ góc nhìn của consumer, mô hình này khá đơn giản.

27. **You connect or subscribe to a queue, messages show up, you process them, and you send back an acknowledgement.**  
   Bạn kết nối hoặc subscribe vào queue; khi message đến, bạn xử lý rồi gửi lại acknowledgement, tức xác nhận đã xử lý.

28. **All of the complexity of figuring out where messages came from, where they need to go, that's the broker's problem, not the consumers.**  
   Mọi sự phức tạp trong việc xác định message đến từ đâu và cần đi đâu đều là trách nhiệm của broker, không phải consumer.

29. **This model maps really well to task-oriented workloads.**  
   Mô hình này rất phù hợp với workload xoay quanh các tác vụ.

30. **Sending emails, processing payments, resizing images.**  
   Chẳng hạn gửi email, xử lý thanh toán và thay đổi kích thước ảnh.

31. **You've got a unit of work that needs to happen.**  
   Bạn có một đơn vị công việc cần thực hiện.

32. **You drop it into a queue, something picks it up and does it.**  
   Bạn đưa nó vào queue, rồi một thành phần khác lấy ra và thực hiện.

## 3. Kafka: distributed append-only log

33. **As we alluded to, Kafka works a little differently.**  
   Như đã đề cập, Kafka hoạt động hơi khác.

34. **Instead of being a message broker that routes messages to queues and deletes them when they're consumed, Kafka is essentially a distributed append-only log.**  
   Thay vì là message broker định tuyến message đến queue rồi xóa khi chúng được tiêu thụ, Kafka về bản chất là một log phân tán chỉ cho phép ghi nối tiếp vào cuối.

35. **When a producer sends a message, Kafka appends it to a topic.**  
   Khi producer gửi message, Kafka ghi nối message đó vào một topic.

36. **That message doesn't disappear when someone reads it.**  
   Message không biến mất khi có thành phần đọc nó.

37. **It just sits there in the log.**  
   Nó vẫn nằm trong log.

38. **And depending on how you've configured your retention, it may stay there for hours, days, weeks, or even indefinitely.**  
   Tùy cấu hình retention, message có thể được giữ lại hàng giờ, hàng ngày, hàng tuần hoặc thậm chí vô thời hạn.

39. **Consumers then read from this log, but they're responsible for tracking their own position.**  
   Consumer đọc từ log này nhưng có trách nhiệm theo dõi vị trí đọc của mình.

40. **Kafka calls this position an offset.**  
   Kafka gọi vị trí đó là offset.

41. **So, when your consumer reads a message number 500, your consumer then remembers that it's at position 500.**  
   Ví dụ, khi consumer đọc message số 500, nó ghi nhớ rằng mình đang ở vị trí 500.

42. **If your consumer crashes or restarts, it looks up where it left off, and it picks up from there.**  
   Nếu consumer bị crash hoặc khởi động lại, nó tra cứu vị trí đã dừng rồi tiếp tục từ đó.

43. **And if you need to reread a message from an hour ago, you just rewind at that offset.**  
   Nếu cần đọc lại message từ một giờ trước, bạn chỉ cần đưa vị trí đọc lùi về offset tương ứng.

44. **Totally possible.**  
   Việc đó hoàn toàn có thể thực hiện được.

45. **That changes the model.**  
   Điều này làm thay đổi mô hình hoạt động.

46. **RabbitMQ is a smart broker with simple consumers.**  
   RabbitMQ là broker thông minh với các consumer đơn giản.

47. **It handles routing, tracks deliveries, manages retries.**  
   Nó xử lý routing, theo dõi việc giao message và quản lý retry.

48. **Kafka is a simple broker with smart consumers.**  
   Kafka là broker đơn giản với các consumer thông minh.

49. **It stores messages in order.**  
   Nó lưu message theo thứ tự.

50. **Consumers decide what to read and when.**  
   Consumer quyết định đọc gì và đọc khi nào.

51. **Kafka does track consumer group offsets, but the consumer drives the logic still.**  
   Kafka có theo dõi offset của consumer group, nhưng consumer vẫn điều khiển logic xử lý.

52. **The benefit is that messages become durable and replayable in Kafka.**  
   Lợi ích là message trong Kafka được lưu bền vững và có thể đọc lại để xử lý lại.

53. **So, multiple consumer groups can read the same stream independently.**  
   Vì vậy, nhiều consumer group có thể đọc cùng một stream một cách độc lập.

54. **Your analytics team can process the same events as your real-time notification system.**  
   Nhóm analytics có thể xử lý cùng các event mà hệ thống thông báo thời gian thực đang xử lý.

55. **A new service that comes online 6 months from now can read the entire history from day one and do whatever backfilling it needs to do.**  
   Một service mới đi vào hoạt động sau 6 tháng có thể đọc toàn bộ lịch sử từ ngày đầu tiên và thực hiện việc nạp bù dữ liệu cần thiết.

56. **So, let's emphasize that distinction again.**  
   Hãy nhấn mạnh lại sự khác biệt này.

57. **RabbitMQ is a message broker.**  
   RabbitMQ là một message broker.

58. **Messages just flow through it.**  
   Message chỉ đi qua nó.

59. **Kafka is a log.**  
   Kafka là một log.

60. **Messages live in it.**  
   Message được lưu trong đó.

61. **In RabbitMQ, once a message is consumed, it's gone.**  
   Trong RabbitMQ, khi message đã được tiêu thụ thì nó biến mất.

62. **In Kafka, messages persist and any number of consumers can read them at any time from any point in history.**  
   Trong Kafka, message vẫn được lưu lại và các consumer có thể đọc chúng vào bất kỳ lúc nào, bắt đầu từ bất kỳ thời điểm nào trong lịch sử.

63. **This one difference drives almost every other trade-off.**  
   Chỉ riêng sự khác biệt này đã chi phối gần như mọi đánh đổi còn lại.

64. **Because they solve different problems, many teams end up actually using both.**  
   Vì chúng giải quyết các bài toán khác nhau, nhiều nhóm thực tế sử dụng cả hai.

65. **Kafka as their durable event stream that multiple systems read from, RabbitMQ as the task queue that processes the work that those events trigger.**  
   Kafka làm event stream bền vững cho nhiều hệ thống cùng đọc; RabbitMQ làm task queue xử lý công việc do các event đó kích hoạt.

66. **Now that you understand the basic models, here are the specific technical differences that should drive your decision.**  
   Sau khi đã hiểu các mô hình cơ bản, hãy xem những khác biệt kỹ thuật cụ thể cần dùng để định hướng lựa chọn.

## 4. Bảo đảm thứ tự

67. **Starting with ordering guarantees.**  
   Bắt đầu với các bảo đảm về thứ tự.

68. **Both systems preserve order, but differently.**  
   Cả hai hệ thống đều giữ thứ tự, nhưng theo những cách khác nhau.

69. **RabbitMQ queues are strictly ordered, meaning messages come out in the order that they went in.**  
   Queue của RabbitMQ có thứ tự chặt chẽ, nghĩa là message đi ra theo đúng thứ tự đi vào.

70. **So, if you had just a single consumer, then you are guaranteed perfect ordering.**  
   Vì vậy, nếu chỉ có một consumer, bạn được bảo đảm thứ tự hoàn toàn.

71. **But with multiple consumers pulling from the queue at the same time, they each process in parallel.**  
   Nhưng khi nhiều consumer đồng thời lấy message từ queue, chúng xử lý song song.

72. **So, you could trade off that ordering for throughput.**  
   Do đó, bạn có thể đánh đổi thứ tự xử lý để tăng throughput.

73. **Kafka, on the other hand, splits each topic into partitions.**  
   Trong khi đó, Kafka chia mỗi topic thành các partition.

74. **So, order is guaranteed only within a partition, but not across partitions.**  
   Thứ tự chỉ được bảo đảm trong một partition, không được bảo đảm giữa các partition.

75. **You control which partition a message goes to by its partition key.**  
   Bạn điều khiển message đi vào partition nào thông qua partition key.

76. **All orders for customer 12345 go to the same partition and get processed in order.**  
   Tất cả đơn hàng của khách hàng 12345 đi vào cùng một partition và được xử lý theo thứ tự.

77. **Customer 67890's orders may go to a different partition.**  
   Đơn hàng của khách hàng 67890 có thể đi vào một partition khác.

78. **So, each customer's orders stay in sequence, but there is no global ordering.**  
   Như vậy, đơn hàng của từng khách hàng vẫn đúng trình tự, nhưng không có thứ tự chung trên toàn hệ thống.

79. **The trade-off is that RabbitMQ gives you global ordering with a single consumer.**  
   Sự đánh đổi ở đây là RabbitMQ cung cấp thứ tự toàn cục khi dùng một consumer duy nhất.

80. **Kafka gives you per entity ordering with parallelism.**  
   Kafka cung cấp thứ tự theo từng thực thể đồng thời vẫn cho phép xử lý song song.

81. **Pick based on which one you need.**  
   Hãy chọn dựa trên loại bảo đảm bạn cần.

## 5. Throughput và latency

82. **This decision then has a consequence on throughput and latency.**  
   Quyết định này cũng ảnh hưởng đến throughput và latency.

83. **RabbitMQ handles about 4,000 to 10,000 messages per second.**  
   RabbitMQ xử lý khoảng 4.000 đến 10.000 message mỗi giây.

84. **Of course, this is dependent on message size and hardware.**  
   Tất nhiên, con số này phụ thuộc kích thước message và phần cứng.

85. **But the latency sits at around 1 to 5 milliseconds for low-volume workloads.**  
   Với workload có lưu lượng thấp, latency vào khoảng 1 đến 5 mili giây.

86. **That's because the broker pushes messages to consumers automatically, but the broker's also doing a lot of work.**  
   Đó là vì broker tự động đẩy message đến consumer, nhưng bản thân broker cũng phải làm nhiều việc.

87. **Tracking delivery state, managing acknowledgements, handling routing decisions, all of that per message overhead ends up adding up, and as it increases, throughput decreases.**  
   Theo dõi trạng thái giao message, quản lý acknowledgement và quyết định routing đều tạo thêm overhead cho từng message; overhead càng tăng thì throughput càng giảm.

88. **Kafka handles over a million messages per second, roughly 100 times more.**  
   Kafka xử lý hơn một triệu message mỗi giây, tức nhiều hơn khoảng 100 lần.

89. **Latency is higher at baseline, typically 5 to 50 milliseconds, because consumers pull messages in batches, rather than receiving them immediately.**  
   Latency cơ bản cao hơn, thường từ 5 đến 50 mili giây, vì consumer lấy message theo batch thay vì nhận ngay từng message.

90. **The broker does far less work per message.**  
   Broker phải làm ít việc hơn nhiều trên mỗi message.

91. **It appends to a sequential log, and then lets consumers track their own position.**  
   Nó ghi nối vào một log tuần tự rồi để consumer tự theo dõi vị trí đọc.

92. **And so, under heavy load, that simplicity really pays off.**  
   Vì vậy, khi tải cao, sự đơn giản này phát huy lợi ích rõ rệt.

93. **All that it needs to do is append to a log, and thus latency can stay consistent even as the volume grows.**  
   Nó chỉ cần ghi nối vào log, nên latency có thể giữ ổn định ngay cả khi lưu lượng tăng.

## 6. Bảo đảm giao message

94. **What about delivery guarantees, which is a really, really important topic when it comes to message queues?**  
   Còn các bảo đảm về việc giao message thì sao? Đây là chủ đề rất quan trọng đối với message queue.

95. **What happens when a consumer fails to process a message?**  
   Điều gì xảy ra khi consumer không xử lý được một message?

96. **You have two options.**  
   Bạn có hai lựa chọn.

97. **You could lose that message, or you could deliver it again to another consumer and risk duplicating the work.**  
   Bạn có thể mất message đó, hoặc giao lại cho consumer khác và chấp nhận nguy cơ thực hiện công việc trùng lặp.

98. **At most once delivery means that you might lose messages.**  
   Cơ chế giao tối đa một lần, hay at most once, có nghĩa là bạn có thể mất message.

99. **The broker sends once and it doesn't retry.**  
   Broker chỉ gửi một lần và không retry.

100. **This is really fast, but if something goes wrong, the message is gone forever.**  
   Cách này rất nhanh, nhưng nếu có lỗi thì message sẽ mất vĩnh viễn.

101. **At least once means that you might get duplicates.**  
   Cơ chế ít nhất một lần, hay at least once, có nghĩa là bạn có thể nhận message trùng lặp.

102. **The broker will just retry until it gets an acknowledgement from a consumer.**  
   Broker tiếp tục retry cho đến khi nhận được acknowledgement từ consumer.

103. **This way you get no data loss, but your consumers could end up seeing that message twice and thus processing it twice.**  
   Theo cách này, bạn tránh mất dữ liệu, nhưng consumer có thể nhận cùng một message hai lần và do đó xử lý hai lần.

104. **Both RabbitMQ and Kafka support at least once, which is what most applications need and is the industry standard.**  
   Cả RabbitMQ và Kafka đều hỗ trợ at least once, cơ chế mà phần lớn ứng dụng cần và cũng là tiêu chuẩn phổ biến trong ngành.

105. **Kafka does also support exactly once, which is the holy grail, where each message is passed and processed exactly one time.**  
   Kafka còn hỗ trợ exactly once, tức mục tiêu lý tưởng trong đó mỗi message được chuyển và xử lý đúng một lần.

106. **But it's much more limited than it sounds, So, be cautious if anybody recommends this.**  
   Nhưng phạm vi hỗ trợ hạn chế hơn nhiều so với tên gọi, nên hãy thận trọng khi có người đề xuất cơ chế này.

107. **It only works when both input and output are Kafka topics within the exact same Kafka cluster under Kafka transactions.**  
   Nó chỉ hoạt động khi cả đầu vào lẫn đầu ra đều là các Kafka topic trong cùng một Kafka cluster, sử dụng Kafka transaction.

108. **So, the moment you need to write to a database, call on an external API, or cross cluster boundaries, you're back to at least once.**  
   Vì vậy, ngay khi cần ghi vào database, gọi API bên ngoài hoặc đi qua ranh giới giữa các cluster, bạn lại quay về at least once.

109. **In practice, most applications still need idempotent consumers.**  
   Trong thực tế, phần lớn ứng dụng vẫn cần consumer có tính idempotent, tức xử lý lặp cùng một message vẫn không tạo thêm tác động ngoài kết quả mong muốn.

110. **So, don't end up picking Kafka just because you heard it supports exactly once.**  
   Vì vậy, đừng chọn Kafka chỉ vì nghe nói nó hỗ trợ exactly once.

111. **The reality is it's a lot more nuanced than that, and for your use case, it probably doesn't.**  
   Thực tế có nhiều điều kiện hơn thế, và với use case của bạn, cơ chế đó có thể không áp dụng được.

## 7. Độ phức tạp vận hành

112. **RabbitMQ is much simpler to run.**  
   RabbitMQ đơn giản hơn nhiều về vận hành.

113. **It's a single binary.**  
   Nó là một chương trình thực thi duy nhất.

114. **It's straightforward clustering.**  
   Việc thiết lập cluster khá đơn giản.

115. **It has built-in management UI.**  
   Nó có sẵn giao diện quản trị.

116. **So, if you're a small team running just a few queues, it's really approachable.**  
   Vì vậy, nếu là một nhóm nhỏ chỉ vận hành vài queue, bạn sẽ thấy nó khá dễ tiếp cận.

117. **Kafka is, of course, harder.**  
   Kafka tất nhiên khó vận hành hơn.

118. **Historically, you needed ZooKeeper as a separate coordination service.**  
   Trước đây, bạn cần ZooKeeper làm một service điều phối riêng.

119. **Newer versions don't use that, they use Raft, uh which eliminates the need for ZooKeeper, but you still need to manage partition rebalancing, broker failures, topic configurations, and consumer group coordination.**  
   Các phiên bản mới dùng Raft thay thế, loại bỏ nhu cầu dùng ZooKeeper; tuy nhiên, bạn vẫn phải quản lý việc tái cân bằng partition, lỗi broker, cấu hình topic và điều phối consumer group.

120. **So, there's a lot more to learn, and a lot more that can go wrong.**  
   Vì thế, có nhiều thứ phải học hơn và cũng có nhiều khả năng xảy ra lỗi hơn.

121. **Managed services change this calculus, of course.**  
   Tất nhiên, các dịch vụ được quản lý làm thay đổi bài toán cân nhắc này.

122. **You have Confluent Cloud, Amazon MSK, and Azure Event Hubs, which handle most of that Kafka complexity for you.**  
   Confluent Cloud, Amazon MSK và Azure Event Hubs xử lý giúp bạn phần lớn sự phức tạp đó của Kafka.

123. **So, if you're choosing Kafka, strongly consider a managed service unless you have dedicated infrastructure expertise already within the team.**  
   Nếu chọn Kafka, hãy nghiêm túc cân nhắc dịch vụ được quản lý, trừ khi nhóm đã có chuyên môn hạ tầng chuyên trách.

## 8. Khi nào chọn RabbitMQ, Kafka hoặc cả hai?

124. **So, to wrap up here, when should you use each?**  
   Để tổng kết, khi nào nên sử dụng từng hệ thống?

125. **You'll want RabbitMQ if you need task queues and background jobs, like sending emails, processing payments, resizing images.**  
   Bạn nên chọn RabbitMQ nếu cần task queue và background job, như gửi email, xử lý thanh toán hoặc thay đổi kích thước ảnh.

126. **The work goes in, it gets done, and the message disappears.**  
   Công việc được đưa vào, được thực hiện, rồi message biến mất.

127. **If you want smart routing, like the broker decides which worker gets which message based on content.**  
   Hoặc khi bạn cần routing thông minh, chẳng hạn để broker quyết định worker nào nhận message nào dựa trên nội dung.

128. **If you want low latency at moderate scale, so sub 5 ms delivery when you're not pushing millions of messages.**  
   Hoặc khi bạn cần latency thấp ở quy mô vừa phải, tức giao message dưới 5 ms khi chưa phải xử lý hàng triệu message.

129. **And you want simple operations.**  
   Và khi bạn muốn vận hành đơn giản.

130. **It's easier to set up, and it's easier to reason about.**  
   Nó dễ thiết lập và dễ hiểu cách hoạt động hơn.

131. **Instagram actually uses RabbitMQ to process photo uploads.**  
   Instagram thực tế sử dụng RabbitMQ để xử lý việc tải ảnh lên.

132. **When you post a picture, resizing and filtering happens via background workers, which are pulled off of RabbitMQ queues.**  
   Khi bạn đăng ảnh, việc thay đổi kích thước và áp dụng bộ lọc được các background worker thực hiện bằng cách lấy tác vụ từ queue RabbitMQ.

133. **Reddit, as I understand it, also uses it to build comment threads and calculate karma scores.**  
   Theo hiểu biết của người nói, Reddit cũng dùng nó để xây dựng các luồng bình luận và tính điểm karma.

134. **So, these are classic task queue patterns.**  
   Đây đều là những mẫu sử dụng task queue điển hình.

135. **On the other hand, you'll want Kafka if you need multiple systems reading the same events, analytics, fraud detection, billing, and audit logging, all consuming one stream independently.**  
   Ngược lại, bạn nên chọn Kafka nếu cần nhiều hệ thống cùng đọc các event giống nhau: analytics, phát hiện gian lận, tính phí và ghi audit log đều tiêu thụ độc lập cùng một stream.

136. **If you need replay capabilities, reprocessing historical data to debug issues or rebuild state.**  
   Hoặc khi cần khả năng replay, tức xử lý lại dữ liệu lịch sử để debug hoặc tái dựng trạng thái.

137. **If you have massive scale, millions of events per second with consistent latency requirements.**  
   Hoặc khi hệ thống có quy mô rất lớn, với hàng triệu event mỗi giây và yêu cầu latency ổn định.

138. **And if you need a durable event history, so a permanent record of everything that ever happened.**  
   Và khi cần lịch sử event được lưu bền vững, tức một bản ghi lâu dài về mọi việc đã xảy ra.

139. **Netflix processes petabytes of data daily through Kafka for recommendations and billing.**  
   Netflix xử lý hàng petabyte dữ liệu mỗi ngày qua Kafka để phục vụ hệ thống gợi ý và tính phí.

140. **Uber uses it for real-time pricing and fraud detection across millions of rides.**  
   Uber dùng Kafka để định giá theo thời gian thực và phát hiện gian lận trên hàng triệu chuyến xe.

141. **And then LinkedIn invented Kafka and still uses it to power their feed and messaging.**  
   LinkedIn là nơi tạo ra Kafka và vẫn dùng nó cho bảng tin cùng hệ thống nhắn tin.

142. **So, these systems need every event stored, and need to be replayable, and are consumed by dozens of different services.**  
   Các hệ thống này cần lưu mọi event, cho phép xử lý lại chúng và để hàng chục service khác nhau cùng tiêu thụ.

143. **So, if you have a well-defined constrained use case that fits the RabbitMQ model, like a task queue or background jobs, go with RabbitMQ for its simplicity.**  
   Vì vậy, nếu có use case được xác định rõ với phạm vi giới hạn và phù hợp mô hình RabbitMQ, như task queue hoặc background job, hãy chọn RabbitMQ vì tính đơn giản.

144. **For everything else, you may need to lean towards Kafka and consider whether or not you want to host your own or just use a managed service.**  
   Với các trường hợp còn lại, bạn có thể cần nghiêng về Kafka và cân nhắc tự vận hành hay sử dụng dịch vụ được quản lý.

145. **Or, of course, you can use both.**  
   Tất nhiên, bạn cũng có thể sử dụng cả hai.

146. **Kafka is the event backbone, RabbitMQ for the background jobs that those events trigger.**  
   Kafka làm trục chính cho event; RabbitMQ xử lý các background job do những event đó kích hoạt.
