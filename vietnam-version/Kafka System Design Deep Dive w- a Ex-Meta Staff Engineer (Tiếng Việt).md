# Kafka chuyên sâu trong phỏng vấn System Design

> Transcript gốc bị dồn dòng và có nhiều lỗi nhận dạng giọng nói. Bản dịch đã chuẩn hóa các thuật ngữ rõ ràng như `CFA` thành `Kafka`, `cue` thành `queue`, `AXS` thành `acks`, `item potent` thành `idempotent`, đồng thời giữ nguyên nội dung và các con số mà người nói trình bày.

## 1. Giới thiệu

1. **Hi everyone, welcome back to the channel. Today we're going to do a deep dive on Kafka, specifically through the lens of a system design interview.**  
   Chào mọi người, mừng các bạn quay lại với kênh. Hôm nay chúng ta sẽ tìm hiểu chuyên sâu về Kafka, cụ thể dưới góc nhìn của một buổi phỏng vấn system design.

2. **At a high level, Kafka is an event-streaming platform, and it can be used either as a message queue or as a stream-processing system.**  
   Ở mức tổng quan, Kafka là một nền tảng event streaming, có thể được dùng như message queue hoặc hệ thống xử lý stream.

3. **Why does Kafka matter? According to its website, it is used by 80% of the Fortune 100.**  
   Tại sao Kafka lại quan trọng? Theo website của Kafka, công nghệ này được 80% doanh nghiệp trong Fortune 100 sử dụng.

4. **According to us at Hello Interview, it is one of the top five technologies you should familiarize yourself with to ace upcoming system design interviews.**  
   Theo đánh giá của Hello Interview, Kafka là một trong năm công nghệ hàng đầu mà bạn nên làm quen để xử lý tốt các buổi phỏng vấn system design sắp tới.

5. **My goal is to give you enough information to know when to use Kafka in an interview and enough depth to discuss the trade-offs needed to impress your interviewer.**  
   Mục tiêu của tôi là cung cấp đủ kiến thức để bạn biết khi nào nên dùng Kafka trong phỏng vấn, đồng thời đủ chiều sâu để thảo luận các trade-off và gây ấn tượng với interviewer.

6. **We will go through four sections: a motivating example, a high-level overview of Kafka, when to use it in an interview, and what you need to know to demonstrate depth.**  
   Chúng ta sẽ đi qua bốn phần: một ví dụ tạo động lực, tổng quan cấp cao về Kafka, khi nào nên dùng Kafka trong phỏng vấn và những kiến thức cần có để thể hiện chiều sâu kỹ thuật.

7. **I'm Evan, a former Meta staff engineer and interviewer who has conducted many hundreds of interviews, and now a co-founder of Hello Interview.**  
   Tôi là Evan, cựu Staff Engineer và interviewer tại Meta, đã thực hiện hàng trăm buổi phỏng vấn và hiện là đồng sáng lập Hello Interview.

8. **Hello Interview helps software engineers prepare through free educational resources and paid mock interviews with current or former FAANG interviewers.**  
   Hello Interview giúp software engineer chuẩn bị phỏng vấn thông qua tài nguyên học tập miễn phí và các buổi mock interview có trả phí với interviewer hiện tại hoặc trước đây tại các công ty FAANG.

9. **If videos aren't your thing, I've linked a written guide in the description that covers the same topics, along with other written content on the site.**  
   Nếu bạn không thích học qua video, tôi đã đặt link tới một bài viết trong phần mô tả, bao quát cùng các chủ đề này và nhiều nội dung khác trên website.

## 2. Ví dụ World Cup: từ queue đến Kafka

10. **When we talk about Kafka, I find it useful to start with a motivating example based on my favorite sport and competition: the World Cup.**  
    Khi nói về Kafka, tôi thấy hữu ích nếu bắt đầu bằng một ví dụ dựa trên môn thể thao và giải đấu tôi yêu thích: World Cup.

11. **Imagine we run a website that provides real-time event updates for every game. Whenever a goal is scored, a player is booked, or a substitution is made, we update the site.**  
    Hãy tưởng tượng chúng ta vận hành một website cập nhật sự kiện theo thời gian thực cho mọi trận đấu. Mỗi khi có bàn thắng, cầu thủ nhận thẻ hoặc có thay người, website sẽ được cập nhật.

12. **As events occur, they are placed on a queue. We call the server or process responsible for placing them on the queue the producer.**  
    Khi sự kiện xảy ra, chúng được đưa vào một queue. Server hoặc process chịu trách nhiệm đưa sự kiện vào queue được gọi là producer.

13. **The producer might simply be somebody with a laptop sitting at each game.**  
    Producer có thể chỉ là một người ngồi tại mỗi trận đấu với một chiếc laptop.

14. **On the other end, a server reads events from the queue and updates our website. We call it the consumer.**  
    Ở đầu bên kia, một server đọc sự kiện từ queue và cập nhật website. Server đó được gọi là consumer.

15. **The website works well for the first few games: events are processed in order, the site is updated, and users love the product.**  
    Website hoạt động tốt trong vài trận đầu: sự kiện được xử lý đúng thứ tự, trang được cập nhật và người dùng hài lòng với sản phẩm.

16. **Then FIFA expands our hypothetical World Cup from 48 teams to 1,000 teams and starts every game at exactly the same time.**  
    Sau đó FIFA mở rộng kỳ World Cup giả định từ 48 đội lên 1.000 đội và cho tất cả trận đấu bắt đầu cùng một thời điểm.

17. **The number of events increases significantly, and the single server holding the queue struggles to keep up and runs out of space.**  
    Số lượng sự kiện tăng mạnh, khiến server duy nhất đang giữ queue không xử lý kịp và cạn dung lượng.

18. **The familiar system-design solution is to scale horizontally—in simpler terms, add more servers.**  
    Giải pháp quen thuộc trong system design là scale horizontally—nói đơn giản là bổ sung thêm server.

19. **We could add two, three, four, five, or six servers and scale largely indefinitely, but this creates a new problem.**  
    Chúng ta có thể thêm hai, ba, bốn, năm hoặc sáu server và tiếp tục scale gần như không giới hạn, nhưng cách này tạo ra một vấn đề mới.

20. **If a producer randomly distributes events across servers, we end up with a mess: goals may appear before a match starts, and players may be booked for fouls they have not committed.**  
    Nếu producer phân phối ngẫu nhiên sự kiện giữa các server, hệ thống sẽ hỗn loạn: bàn thắng có thể xuất hiện trước khi trận đấu bắt đầu và cầu thủ có thể nhận thẻ cho lỗi họ chưa phạm.

21. **The consumer is reading from multiple queues, so there is no way to maintain global ordering. It might read an 83rd-minute substitution before an 80th-minute goal.**  
    Consumer đang đọc từ nhiều queue nên không thể duy trì thứ tự toàn cục. Nó có thể đọc sự kiện thay người ở phút 83 trước bàn thắng ở phút 80.

22. **The new problem is that events are not processed in the correct order.**  
    Vấn đề mới là các sự kiện không được xử lý theo đúng thứ tự.

23. **The solution is to distribute queue items according to the game they belong to. One queue can hold the Brazil–Argentina game, while another holds the France game.**  
    Giải pháp là phân phối item vào queue dựa trên trận đấu tương ứng. Một queue có thể chứa trận Brazil–Argentina, trong khi queue khác chứa trận của Pháp.

24. **All events from one game then exist on the same queue, so we can ensure they are processed in order.**  
    Khi toàn bộ sự kiện của một trận nằm trên cùng một queue, chúng ta có thể bảo đảm chúng được xử lý theo thứ tự.

25. **We cannot guarantee that France's 81st-minute goal is processed after Argentina's 80th-minute goal, but that is fine because we only need ordering within each game.**  
    Chúng ta không thể bảo đảm bàn thắng phút 81 của Pháp được xử lý sau bàn thắng phút 80 của Argentina, nhưng điều đó không sao vì chỉ cần bảo đảm thứ tự trong từng trận.

26. **This is a fundamental Kafka idea: to scale message sending and receiving, the user must specify a distribution strategy.**  
    Đây là một ý tưởng nền tảng của Kafka: để scale việc gửi và nhận message, người dùng phải chỉ định chiến lược phân phối.

27. **In other words, the user specifies how events are distributed, or partitioned, across partitions.**  
    Nói cách khác, người dùng xác định cách phân phối, hay partition, các sự kiện giữa những partition khác nhau.

28. **A third problem appears when producers generate so many events across so many queues that one consumer can no longer keep up.**  
    Vấn đề thứ ba xuất hiện khi producer tạo quá nhiều sự kiện trên quá nhiều queue, khiến một consumer không còn theo kịp.

29. **The logical solution is to add more consumers, but simply doing that could let consumer one and consumer two read the same Argentina goal at about the same time.**  
    Giải pháp hợp lý là thêm consumer, nhưng nếu chỉ làm vậy thì consumer thứ nhất và thứ hai có thể cùng đọc một bàn thắng của Argentina gần như đồng thời.

30. **The website would display the event twice and users would think Argentina scored two goals.**  
    Website sẽ hiển thị sự kiện hai lần và khiến người dùng tưởng Argentina ghi hai bàn.

31. **Kafka solves this with consumer groups. Within a consumer group, each event is processed by only one consumer.**  
    Kafka giải quyết vấn đề này bằng consumer group. Trong một consumer group, mỗi sự kiện chỉ được một consumer xử lý.

32. **Three physical or virtual consumer servers can be grouped into one Kafka consumer group, ensuring that each event goes to only one member of that group.**  
    Ba consumer server vật lý hoặc ảo có thể được nhóm thành một Kafka consumer group, bảo đảm mỗi sự kiện chỉ được một thành viên trong group xử lý.

33. **For the final twist, suppose FIFA expands this hypothetical World Cup to other sports such as basketball.**  
    Ở tình huống cuối cùng, giả sử FIFA mở rộng kỳ World Cup giả định sang các môn khác như bóng rổ.

34. **We do not want the soccer website to show basketball events or the basketball website to show soccer events, so we introduce topics.**  
    Chúng ta không muốn website bóng đá hiển thị sự kiện bóng rổ hay ngược lại, vì vậy hệ thống đưa vào khái niệm topic.

35. **Each event is associated with a topic, and consumers subscribe to a specific topic.**  
    Mỗi sự kiện được gắn với một topic và consumer subscribe vào một topic cụ thể.

36. **Consumers updating the soccer site consume only from the soccer topic, while consumers updating the basketball site consume only from the basketball topic.**  
    Consumer cập nhật website bóng đá chỉ consume từ soccer topic, còn consumer cập nhật website bóng rổ chỉ consume từ basketball topic.

37. **Consumer groups specify the topic they consume from, and producers specify the topic they write to. A topic can contain multiple servers and partitions.**  
    Consumer group chỉ định topic mà nó consume, còn producer chỉ định topic mà nó ghi vào. Một topic có thể trải trên nhiều server và nhiều partition.

38. **This linear reasoning leads us to Kafka and a Kafka cluster. We can now leave the abstract example and examine Kafka terminology in more detail.**  
    Chuỗi lập luận này dẫn chúng ta tới Kafka và Kafka cluster. Bây giờ ta có thể rời ví dụ trừu tượng để xem chi tiết hơn các thuật ngữ của Kafka.

## 3. Các khái niệm cốt lõi

39. **The first term is broker. A broker is simply a physical or virtual server, and a Kafka cluster is made up of a set of brokers.**  
    Thuật ngữ đầu tiên là broker. Broker đơn giản là một server vật lý hoặc ảo, còn Kafka cluster gồm một tập hợp broker.

40. **Brokers hold the queues. In Kafka, those queues are actually called partitions.**  
    Broker lưu trữ các queue. Trong Kafka, những queue đó thực chất được gọi là partition.

41. **A partition is an ordered, immutable sequence of messages that we append to. You can think of it as an append-only log file on disk.**  
    Partition là một chuỗi message có thứ tự và bất biến, nơi dữ liệu chỉ được append thêm. Có thể xem nó như một append-only log file trên disk.

42. **Each broker can hold multiple partitions.**  
    Mỗi broker có thể chứa nhiều partition.

43. **Topics are logical groupings of partitions. You publish a message to a topic and consume a message from a topic.**  
    Topic là nhóm logic của các partition. Producer publish message vào topic và consumer consume message từ topic.

44. **A topic is a logical grouping of messages that exists in code, whereas a partition is a physical grouping represented by separate log files on disk.**  
    Topic là cách nhóm message ở mức logic trong code, còn partition là cách nhóm vật lý dưới dạng các log file riêng trên disk.

45. **A topic can have multiple partitions: topics organize data, while partitions scale data.**  
    Một topic có thể có nhiều partition: topic dùng để tổ chức dữ liệu, còn partition dùng để scale dữ liệu.

46. **Producers write messages, also called records, to topics; consumers read them.**  
    Producer ghi message, còn được gọi là record, vào topic; consumer đọc các record đó.

## 4. Vòng đời của một message

47. **Let's look under the hood at exactly what happens during the lifecycle of a message through a Kafka cluster.**  
    Hãy nhìn vào bên trong để xem chính xác điều gì xảy ra trong vòng đời của một message khi đi qua Kafka cluster.

48. **The first step is for a producer to create or publish a message. Kafka calls these messages records, so the two terms may be used interchangeably.**  
    Bước đầu tiên là producer tạo hoặc publish một message. Kafka gọi message là record, vì vậy hai thuật ngữ này có thể được dùng thay thế cho nhau.

49. **A Kafka message or record has four attributes: a key, a value, a timestamp, and headers.**  
    Một message hay record trong Kafka có bốn thuộc tính: key, value, timestamp và headers.

50. **The timestamp determines ordering; if none is specified, Kafka uses the machine time.**  
    Timestamp xác định thứ tự; nếu không được chỉ định, Kafka dùng thời gian của máy.

51. **Headers are key-value pairs, similar to HTTP headers, that carry additional information.**  
    Headers là các cặp key-value tương tự HTTP headers, dùng để mang thêm thông tin.

52. **You can download Kafka locally and interact with it through its CLI.**  
    Bạn có thể tải Kafka về máy và tương tác với nó qua CLI.

53. **With `kafka-console-producer`, you can write to `my-topic` and configure the input string to be split on a colon into an actual message.**  
    Với `kafka-console-producer`, bạn có thể ghi vào `my-topic` và cấu hình để chuỗi input được tách theo dấu hai chấm thành một message thực tế.

54. **The example adds two messages: one with `key1` and a value such as `hello Kafka with key`, and another with `key2` and a different value.**  
    Ví dụ thêm hai message: một message có `key1` cùng value như `hello Kafka with key`, và message còn lại có `key2` cùng một value khác.

55. **Instead of the CLI, you can use common language libraries such as KafkaJS for JavaScript.**  
    Thay vì CLI, bạn có thể dùng các thư viện phổ biến theo ngôn ngữ, chẳng hạn KafkaJS cho JavaScript.

56. **With KafkaJS, you create a producer and call `producer.send`, passing the topic and the list of messages to send to Kafka.**  
    Với KafkaJS, bạn tạo producer rồi gọi `producer.send`, truyền vào topic và danh sách message cần gửi tới Kafka.

57. **Once the Kafka cluster receives a message, it must determine the target topic, broker, and partition.**  
    Khi Kafka cluster nhận message, nó phải xác định topic, broker và partition đích.

58. **It first checks whether the message has a key. The key, also called the partition key, determines which partition receives the data.**  
    Trước tiên Kafka kiểm tra message có key hay không. Key, còn gọi là partition key, xác định partition nào nhận dữ liệu.

59. **In the World Cup example, the partition key could be the ID or name of the game, such as Argentina versus Brazil.**  
    Trong ví dụ World Cup, partition key có thể là ID hoặc tên trận đấu, chẳng hạn Argentina gặp Brazil.

60. **Keys are optional. Without a key, Kafka round-robins or randomly assigns the message to a partition.**  
    Key là tùy chọn. Nếu không có key, Kafka phân phối message theo round-robin hoặc ngẫu nhiên vào một partition.

61. **That can work for simple cases, but not when you need a specific partitioning strategy at scale.**  
    Cách này có thể phù hợp với trường hợp đơn giản, nhưng không phù hợp khi hệ thống ở quy mô lớn cần chiến lược partition cụ thể.

62. **When a key is present, Kafka hashes it—using a fast hash function such as MurmurHash—and takes the hash modulo the number of partitions, `n`.**  
    Khi có key, Kafka băm key—bằng một hàm băm nhanh như MurmurHash—rồi lấy kết quả modulo cho số partition `n`.

63. **The result identifies the partition. For example, Argentina versus Brazil might map to partition five.**  
    Kết quả xác định partition đích. Ví dụ, trận Argentina gặp Brazil có thể được ánh xạ vào partition số năm.

64. **The calculation is deterministic, so every later event with the same Argentina-versus-Brazil key also goes to partition five.**  
    Phép tính có tính xác định, nên mọi sự kiện sau đó có cùng key Argentina–Brazil cũng đi vào partition số năm.

65. **After finding the partition, Kafka must identify which broker hosts it.**  
    Sau khi tìm được partition, Kafka phải xác định broker nào đang lưu partition đó.

66. **A controller in the Kafka cluster maintains a partition-to-broker mapping, similar to a hash map.**  
    Một controller trong Kafka cluster duy trì ánh xạ từ partition tới broker, tương tự một hash map.

67. **Kafka looks up the broker, sends the message there, and the broker appends it to the append-only log file.**  
    Kafka tra cứu broker, gửi message tới đó và broker append message vào append-only log file.

68. **This routing happens behind the scenes in Kafka's open-source implementation; the application mainly needs to choose an appropriate key.**  
    Việc định tuyến này diễn ra phía sau trong implementation mã nguồn mở của Kafka; ứng dụng chủ yếu cần chọn key phù hợp.

69. **A partition log contains messages A, B, C, and so on, with corresponding offsets `0`, `1`, `2`, `3`, and so forth.**  
    Log của partition chứa các message A, B, C,... với offset tương ứng là `0`, `1`, `2`, `3`,...

70. **A consumer reads the next message by tracking the offset of the last message it consumed.**  
    Consumer đọc message tiếp theo bằng cách theo dõi offset của message cuối cùng đã consume.

71. **If it has consumed messages A and B, its latest offset is one, so it requests offset two next.**  
    Nếu đã consume message A và B thì offset mới nhất là một, vì vậy lần sau consumer yêu cầu offset hai.

72. **A consumer periodically commits its offsets to Kafka, so Kafka retains the latest consumed position even if that consumer fails.**  
    Consumer định kỳ commit offset vào Kafka, nhờ đó Kafka lưu vị trí đã consume gần nhất ngay cả khi consumer gặp sự cố.

73. **Within a consumer group, another consumer can ask Kafka for the next message because Kafka knows which offsets the group has already read.**  
    Trong consumer group, một consumer khác có thể hỏi Kafka lấy message tiếp theo vì Kafka biết group đã đọc đến offset nào.

74. **The consumer keeps its current offset locally, commits it periodically, and after a failure or restart can resume exactly where it left off.**  
    Consumer giữ offset hiện tại ở local, commit định kỳ và sau khi lỗi hoặc restart có thể tiếp tục chính xác từ vị trí đã dừng.

75. **With the CLI consumer, you can consume from `my-topic`, start at the beginning or at a specific offset, and retrieve the two messages produced earlier.**  
    Với consumer CLI, bạn có thể consume từ `my-topic`, bắt đầu từ đầu hoặc từ một offset cụ thể và nhận lại hai message đã tạo trước đó.

76. **With KafkaJS, a consumer subscribes to a topic and handles each new message, for example by printing it.**  
    Với KafkaJS, consumer subscribe vào một topic và xử lý từng message mới, chẳng hạn bằng cách in message ra.

## 5. Replication và kiến trúc tổng thể

77. **To provide durability and availability, Kafka has a robust replication mechanism.**  
    Để cung cấp durability và availability, Kafka có cơ chế replication mạnh.

78. **Each partition has a designated leader replica residing on one broker, and that leader handles all read and write requests for the partition.**  
    Mỗi partition có một leader replica được chỉ định trên một broker; leader đó xử lý toàn bộ request đọc và ghi của partition.

79. **A central cluster controller manages leader assignment and distributes partition leaders across the cluster to balance load.**  
    Cluster controller trung tâm quản lý việc gán leader và phân phối leader của các partition trên toàn cluster để cân bằng tải.

80. **Follower replicas may reside on the same or different brokers, but they do not handle direct client requests.**  
    Follower replica có thể nằm trên cùng hoặc khác broker, nhưng không trực tiếp xử lý request của client.

81. **Followers passively replicate data from the leader, act as backups, and are ready to take over if the leader fails.**  
    Follower thụ động replicate dữ liệu từ leader, đóng vai trò backup và sẵn sàng tiếp quản nếu leader gặp sự cố.

82. **Putting it together, producers communicate with the Kafka cluster through the producer API.**  
    Tổng hợp lại, producer giao tiếp với Kafka cluster thông qua producer API.

83. **The cluster consists of brokers, which are servers that host partitions represented as append-only log files.**  
    Cluster gồm các broker, tức những server lưu trữ partition dưới dạng append-only log file.

84. **Partitions are logically grouped or labeled by topic; in this example, there are topic A and topic B.**  
    Các partition được nhóm hoặc gắn nhãn logic theo topic; trong ví dụ này có topic A và topic B.

85. **Consumers use the consumer API, subscribe to a topic such as topic B, and read its messages.**  
    Consumer dùng consumer API, subscribe vào một topic như topic B và đọc các message của topic đó.

86. **Consumers can be grouped into consumer groups so members of one group do not process the same message twice; within that group, a message is handled once.**  
    Các consumer có thể được gom vào consumer group để các thành viên trong cùng group không xử lý trùng một message; trong phạm vi group đó, một message được xử lý một lần.

## 6. Khi nào nên dùng Kafka trong phỏng vấn

87. **The first use case is any situation where you need a message queue, such as work that can be processed asynchronously.**  
    Use case đầu tiên là mọi tình huống cần message queue, chẳng hạn công việc có thể được xử lý bất đồng bộ.

88. **YouTube is a key example: after a user uploads a full video to S3, the system must transcode it into 480p, 720p, 1080p, and other formats for different devices.**  
    YouTube là ví dụ điển hình: sau khi người dùng upload video đầy đủ lên S3, hệ thống phải transcode video thành 480p, 720p, 1080p và các định dạng khác cho nhiều thiết bị.

89. **Transcoding takes time and can happen asynchronously because the user does not need a synchronous response.**  
    Transcoding mất thời gian và có thể chạy bất đồng bộ vì người dùng không cần nhận response đồng bộ.

90. **Kafka can buffer a message containing a video ID and an S3 link; transcoder consumers read it, download the video, perform expensive transcoding, and store the results back in S3.**  
    Kafka có thể làm buffer cho message chứa video ID và link S3; các transcoder consumer đọc message, tải video, thực hiện quá trình transcode tốn tài nguyên rồi lưu kết quả trở lại S3.

91. **Another use case is in-order message processing, such as a Ticketmaster-style event-booking service for a very popular event.**  
    Use case khác là xử lý message theo thứ tự, chẳng hạn dịch vụ đặt vé kiểu Ticketmaster cho một sự kiện rất phổ biến.

92. **We can put people in a waiting queue and admit them in groups of about 100 at intervals, preventing everyone from competing for the same seats at once.**  
    Có thể đưa người dùng vào waiting queue và theo từng đợt cho khoảng 100 người vào, tránh việc tất cả cùng lúc tranh chấp những ghế giống nhau.

93. **When a user views the popular event, the event service acts as a producer and puts that user on the Kafka waiting queue.**  
    Khi người dùng xem sự kiện phổ biến, event service đóng vai trò producer và đưa người dùng đó vào waiting queue trên Kafka.

94. **The event service also acts as a consumer, periodically taking the next 100 users from the queue and notifying their clients that it is their turn to book.**  
    Event service cũng đóng vai trò consumer, định kỳ lấy 100 người tiếp theo khỏi queue và thông báo cho client rằng đã đến lượt họ đặt vé.

95. **These diagrams are simplified; detailed breakdowns of these problems are available on the Hello Interview website.**  
    Các sơ đồ này đã được đơn giản hóa; website Hello Interview có bài phân tích chi tiết cho từng bài toán.

96. **A third message-queue use case is decoupling the producer from the consumer so they can be scaled independently.**  
    Use case thứ ba của message queue là decouple producer khỏi consumer để hai phía có thể scale độc lập.

97. **Imagine a LeetCode-like competition where users submit code, the system runs it, and then returns the result.**  
    Hãy hình dung một cuộc thi kiểu LeetCode, nơi người dùng submit code, hệ thống chạy code rồi trả kết quả.

98. **If 100,000 users submit at once, the primary submission servers can scale horizontally to handle the burst and place submissions onto Kafka.**  
    Nếu 100.000 người dùng submit cùng lúc, các submission server chính có thể scale horizontally để xử lý burst traffic rồi đưa submission vào Kafka.

99. **The code-running workers or containers may remain at only one or two instances when cost matters, consuming jobs from Kafka at their own rate.**  
    Khi cần tối ưu chi phí, các worker hoặc container chạy code có thể chỉ duy trì một hoặc hai instance và consume job từ Kafka theo tốc độ của chúng.

100. **Kafka therefore lets us scale the primary servers for the burst without scaling the expensive workers at the same rate.**  
     Nhờ vậy, Kafka cho phép scale các server chính để hấp thụ burst mà không phải scale các worker đắt đỏ với cùng tốc độ.

101. **Another popular use case is a stream, which is useful when a large amount of data must be processed in real time.**  
     Một use case phổ biến khác là stream, phù hợp khi lượng lớn dữ liệu phải được xử lý theo thời gian thực.

102. **With a queue, the consumer chooses when to read and items may remain queued for a long time; with a stream, data is produced continuously and should be consumed as quickly as possible.**  
     Với queue, consumer chọn thời điểm đọc và item có thể nằm trong queue lâu; với stream, dữ liệu được tạo liên tục và cần được consume nhanh nhất có thể.

103. **The goal is usually to provide users with real-time statistics or updates.**  
     Mục tiêu thường là cung cấp số liệu thống kê hoặc cập nhật theo thời gian thực cho người dùng.

104. **In an ad-click aggregator, each click—such as a user clicking a Nike ad—is written to a Kafka stream.**  
     Trong hệ thống ad-click aggregator, mỗi lượt click—chẳng hạn người dùng click quảng cáo Nike—được ghi vào Kafka stream.

105. **A consumer such as Flink reads that stream in real time and aggregates the events so advertisers can see how many times their ads were clicked.**  
     Một consumer như Flink đọc stream theo thời gian thực và aggregate sự kiện để advertiser biết quảng cáo của họ được click bao nhiêu lần.

106. **Kafka is also useful when one stream of messages must be processed by multiple consumers simultaneously, a pattern known as publish-subscribe, or pub/sub.**  
     Kafka cũng hữu ích khi một stream message cần được nhiều consumer xử lý đồng thời, mô hình được gọi là publish-subscribe hay pub/sub.

107. **For Messenger or Facebook Live, a comment on a live video can be published to Kafka.**  
     Với Messenger hoặc Facebook Live, một comment trên video trực tiếp có thể được publish lên Kafka.

108. **Servers connected to viewers subscribe to the stream, detect comments for the live video their client is watching, and push each new comment to that user in real time.**  
     Các server đang kết nối với người xem subscribe vào stream, phát hiện comment thuộc video mà client đang xem rồi push comment mới tới người dùng theo thời gian thực.

## 7. Các hướng deep dive trong phỏng vấn

109. **Hello Interview's recommended framework starts by documenting a high-level design, then uses that design to go deep in a handful of areas and demonstrate technical excellence.**  
     Framework được Hello Interview khuyến nghị bắt đầu bằng việc trình bày high-level design, sau đó dựa trên thiết kế đó để đi sâu vào một số khu vực và thể hiện năng lực kỹ thuật.

110. **If you introduce Kafka into your system, it may be one of the areas where you demonstrate that depth.**  
     Nếu đưa Kafka vào hệ thống, đây có thể là một trong những khu vực để bạn thể hiện chiều sâu kỹ thuật.

111. **Common follow-up areas are scalability, fault tolerance and durability, errors and retries, performance optimizations, and retention policies.**  
     Các hướng follow-up phổ biến gồm scalability, fault tolerance và durability, error và retry, tối ưu hiệu năng, cùng retention policy.

112. **Performance optimization matters especially for real-time use cases with many events, while retention policies help control how much data persists on disk.**  
     Tối ưu hiệu năng đặc biệt quan trọng với use case real-time có nhiều sự kiện, còn retention policy giúp kiểm soát lượng dữ liệu được lưu trên disk.

## 8. Scalability và kích thước message

113. **Scalability is by far the most common Kafka follow-up in a system design interview: how will the system, including Kafka, scale?**  
     Scalability là câu hỏi follow-up phổ biến nhất về Kafka trong phỏng vấn system design: toàn bộ hệ thống, bao gồm Kafka, sẽ scale như thế nào?

114. **Before discussing scaling, there are a few constraints worth knowing.**  
     Trước khi thảo luận cách scale, có một số constraint đáng biết.

115. **Kafka has no maximum message-size limit beyond natural hardware limits, but keeping messages under 1 MB is highly recommended for optimal performance.**  
     Kafka không có giới hạn kích thước message tối đa ngoài giới hạn tự nhiên của phần cứng, nhưng nên giữ message dưới 1 MB để đạt hiệu năng tối ưu.

116. **Larger messages can overwhelm the network or memory, and a common candidate mistake is putting an entire media blob on Kafka.**  
     Message lớn có thể làm quá tải network hoặc memory; một lỗi ứng viên thường mắc là đưa toàn bộ media blob lên Kafka.

117. **In the YouTube example, Kafka should hold a pointer to a video that a transcoder worker will process into resolutions for different devices.**  
     Trong ví dụ YouTube, Kafka nên giữ pointer tới video mà transcoder worker sẽ xử lý thành các độ phân giải cho nhiều thiết bị.

118. **The bad design uses `video ID` as the key and the video blob itself—potentially up to a gigabyte—as the value.**  
     Thiết kế không tốt dùng `video ID` làm key và chính video blob—có thể lớn tới một gigabyte—làm value.

119. **That creates an enormous Kafka message and is an anti-pattern you should avoid.**  
     Cách này tạo ra message cực lớn trên Kafka và là một anti-pattern cần tránh.

120. **The better design stores the video in S3 and places only a small video ID and S3 URL on Kafka.**  
     Thiết kế tốt hơn lưu video trong S3 và chỉ đưa video ID nhỏ cùng S3 URL lên Kafka.

121. **The transcoder downloads the video from S3 through that URL, performs transcoding, and Kafka carries only the lightweight reference.**  
     Transcoder tải video từ S3 qua URL đó, thực hiện transcoding, còn Kafka chỉ mang reference gọn nhẹ.

122. **As a rough interview baseline on good, highly optimized hardware, one broker can store about one terabyte of messages and handle about 10,000 messages per second.**  
     Theo baseline ước lượng trong phỏng vấn với phần cứng tốt và được tối ưu cao, một broker có thể lưu khoảng một terabyte message và xử lý khoảng 10.000 message mỗi giây.

123. **These estimates are hand-wavy and depend heavily on hardware and message size, but they are useful for back-of-the-envelope calculations.**  
     Những con số này chỉ là ước lượng và phụ thuộc nhiều vào phần cứng cũng như kích thước message, nhưng hữu ích cho phép tính back-of-the-envelope.

124. **Do the math in the interview. If your system does not exceed this scale, say that one broker is enough and no additional scaling is needed.**  
     Hãy tính toán trong buổi phỏng vấn. Nếu hệ thống không vượt quy mô này, hãy nói rõ một broker là đủ và chưa cần scale thêm.

125. **If you do need to scale, the first step is to add brokers. More brokers mean more memory and disk, so the system can store and process more messages.**  
     Nếu cần scale, bước đầu tiên là thêm broker. Nhiều broker hơn đồng nghĩa có thêm memory và disk, nhờ đó hệ thống lưu và xử lý được nhiều message hơn.

126. **The second and most important step is choosing the partition key that distributes data across brokers.**  
     Bước thứ hai và quan trọng nhất là chọn partition key để phân phối dữ liệu giữa các broker.

127. **A bad key can create a hot partition where most data and traffic land on one overwhelmed partition while other partitions receive little or nothing.**  
     Key không phù hợp có thể tạo hot partition: phần lớn dữ liệu và traffic dồn vào một partition bị quá tải, trong khi các partition khác nhận rất ít hoặc không nhận gì.

128. **A good key distributes messages evenly across the partition space.**  
     Key tốt phân phối message đồng đều trên toàn bộ không gian partition.

129. **Managed Kafka services such as Confluent Cloud and AWS MSK simplify many scaling concerns and can automatically scale brokers.**  
     Các managed Kafka service như Confluent Cloud và AWS MSK đơn giản hóa nhiều vấn đề scaling và có thể tự động scale broker.

130. **You still need to choose the partition key, and even when mentioning a managed service in an interview, you should understand the underlying concepts.**  
     Bạn vẫn phải chọn partition key; ngay cả khi đề xuất managed service trong phỏng vấn, bạn vẫn cần hiểu các khái niệm nền tảng.

## 9. Xử lý hot partition

131. **A hot partition occurs when a partitioning strategy sends too much traffic to one partition, one log file, and one broker.**  
     Hot partition xảy ra khi chiến lược partition đẩy quá nhiều traffic vào một partition, một log file và một broker.

132. **Consider an ad-click aggregator whose stream records that user A clicked ad B and aggregates clicks for advertiser metrics.**  
     Hãy xét hệ thống ad-click aggregator có stream ghi nhận user A click ad B rồi aggregate các lượt click thành metric cho advertiser.

133. **Partitioning naturally by ad ID can fail when Nike launches a popular LeBron James ad: that ad's partition becomes overwhelmed.**  
     Partition tự nhiên theo ad ID có thể gặp vấn đề khi Nike ra mắt quảng cáo LeBron James rất phổ biến: partition của quảng cáo đó sẽ bị quá tải.

134. **The first option is to remove the key, causing messages to be distributed randomly and evenly across partitions.**  
     Phương án đầu tiên là bỏ key để message được phân phối ngẫu nhiên và đồng đều giữa các partition.

135. **This is a valid and simple solution when ordering does not matter.**  
     Đây là giải pháp hợp lệ và đơn giản khi thứ tự không quan trọng.

136. **The most common option is a compound key. Instead of only `ad ID`, use `ad ID` plus another component.**  
     Phương án phổ biến nhất là compound key. Thay vì chỉ dùng `ad ID`, hãy kết hợp `ad ID` với một thành phần khác.

137. **For example, append a random number from 1 to 10, creating a key like `ad ID:random(1..10)`, so one Nike ad is spread across ten partitions.**  
     Ví dụ, nối thêm một số ngẫu nhiên từ 1 đến 10 để tạo key như `ad ID:random(1..10)`, nhờ đó một quảng cáo Nike được phân tán qua mười partition.

138. **You could also append a user ID or a prefix of a sequential user ID. Compound keys split one hot partition across multiple partitions.**  
     Bạn cũng có thể nối user ID hoặc prefix của user ID tuần tự. Compound key giúp chia một hot partition ra nhiều partition.

139. **The producer needs logic to detect hot keys and add the extra component only for those keys.**  
     Producer cần logic phát hiện hot key và chỉ thêm thành phần bổ sung cho các key đó.

140. **There is also a consumer-side consequence: ordering is no longer guaranteed across those ten partitions.**  
     Cách này cũng gây hệ quả ở phía consumer: thứ tự không còn được bảo đảm giữa mười partition đó.

141. **A third option is backpressure: the producer detects that a partition or topic is overloaded and slows its production rate.**  
     Phương án thứ ba là backpressure: producer phát hiện một partition hoặc topic đang quá tải rồi giảm tốc độ tạo message.

142. **Backpressure does not work for many services, but it is reasonable in some systems.**  
     Backpressure không phù hợp với nhiều service, nhưng là lựa chọn hợp lý trong một số hệ thống.

## 10. Fault tolerance và durability

143. **Kafka's strong durability guarantees are often a reason to choose it in an interview.**  
     Các bảo đảm durability mạnh của Kafka thường là một lý do để chọn công nghệ này trong phỏng vấn.

144. **A partition has a leader and multiple followers ready to take over if the leader goes down.**  
     Một partition có leader và nhiều follower sẵn sàng tiếp quản nếu leader bị down.

145. **Two relevant cluster settings are `acks` and `replication.factor`.**  
     Hai cấu hình cluster liên quan là `acks` và `replication.factor`.

146. **`acks` controls how many replicas must acknowledge receiving a message before the producer can continue.**  
     `acks` kiểm soát số replica phải xác nhận đã nhận message trước khi producer có thể tiếp tục.

147. **`acks=all` provides maximum durability because every required in-sync replica must acknowledge the message before the next one proceeds.**  
     `acks=all` cung cấp durability tối đa vì mọi in-sync replica bắt buộc phải xác nhận message trước khi tiếp tục message tiếp theo.

148. **The trade-off is durability versus performance: waiting for fewer acknowledgements is faster, but more replicas may not have received the message when a failure occurs.**  
     Trade-off là durability so với performance: chờ ít acknowledgement hơn sẽ nhanh hơn, nhưng khi xảy ra lỗi có thể nhiều replica chưa kịp nhận message.

149. **`replication.factor` specifies how many replicas a partition has; the value discussed here is three by default.**  
     `replication.factor` chỉ định số replica của một partition; giá trị mặc định được đề cập ở đây là ba.

150. **Increase it for more durability, or reduce it to use less storage while accepting lower durability.**  
     Tăng giá trị này để có durability cao hơn, hoặc giảm nó để dùng ít storage hơn nhưng phải chấp nhận durability thấp hơn.

151. **Kafka is generally considered highly available, so asking what happens if all of Kafka goes down is less realistic than asking what happens when a consumer goes down.**  
     Kafka thường được xem là có tính available cao, vì vậy câu hỏi toàn bộ Kafka down sẽ kém thực tế hơn câu hỏi điều gì xảy ra khi một consumer down.

152. **You may gently push back on that question because Kafka's replication and durability mechanisms are designed to prevent the cluster from going down as a whole.**  
     Bạn có thể nhẹ nhàng phản biện câu hỏi đó vì cơ chế replication và durability của Kafka được thiết kế để tránh toàn bộ cluster cùng bị down.

153. **A consumer reads a message, obtains its offset, and commits that offset back to Kafka.**  
     Consumer đọc message, lấy offset rồi commit offset đó trở lại Kafka.

154. **If it reads message 100 and fails, after restarting it can use the committed offset to continue from where it stopped.**  
     Nếu consumer đọc message 100 rồi gặp sự cố, sau khi restart nó có thể dùng offset đã commit để tiếp tục từ vị trí đã dừng.

155. **In a consumer group, consumers own different partition ranges. If one consumer goes down, the group must rebalance those ranges among the remaining consumers.**  
     Trong consumer group, các consumer phụ trách những phạm vi partition khác nhau. Nếu một consumer down, group phải rebalance các phạm vi đó cho những consumer còn lại.

156. **Kafka handles the rebalance and tells each consumer which new partition range it owns.**  
     Kafka xử lý việc rebalance và thông báo cho từng consumer phạm vi partition mới mà nó phụ trách.

157. **Choosing when to commit an offset is critical because committing means the consumer has completed its logical unit of work.**  
     Chọn thời điểm commit offset là việc rất quan trọng vì commit có nghĩa consumer đã hoàn thành đơn vị công việc logic của nó.

158. **For a web crawler, do not commit until the downloaded HTML has been confirmed as stored in S3.**  
     Với web crawler, không nên commit cho tới khi xác nhận HTML đã tải được lưu thành công vào S3.

159. **If the consumer commits immediately after pulling the message, then fails before fetching and storing the page, the system will incorrectly think that page was processed.**  
     Nếu consumer commit ngay sau khi lấy message rồi gặp lỗi trước khi fetch và lưu trang, hệ thống sẽ hiểu sai rằng trang đó đã được xử lý.

160. **Commit only after the logical work is complete, and keep the amount of work performed by each consumer as small as practical.**  
     Chỉ commit sau khi công việc logic đã hoàn tất, đồng thời giữ lượng việc mỗi consumer thực hiện ở mức nhỏ nhất hợp lý.

## 11. Error và retry

161. **Kafka handles much of its internal reliability, but our system may still fail while putting messages into Kafka or taking messages out.**  
     Kafka tự xử lý phần lớn reliability nội bộ, nhưng hệ thống của chúng ta vẫn có thể lỗi khi đưa message vào hoặc lấy message ra khỏi Kafka.

162. **We therefore need to handle producer retries and consumer retries gracefully.**  
     Vì vậy, chúng ta cần xử lý producer retry và consumer retry một cách an toàn.

163. **A producer may fail to send a message because of network problems, broker unavailability, or similar issues.**  
     Producer có thể không gửi được message do sự cố network, broker không available hoặc các vấn đề tương tự.

164. **The Kafka producer API provides retry configurations; for example, it can retry up to five times and wait 100 milliseconds between attempts.**  
     Kafka producer API cung cấp các cấu hình retry; ví dụ có thể thử lại tối đa năm lần và chờ 100 mili giây giữa các lần.

165. **Additional configuration supports strategies such as exponential backoff, but the basic idea is to keep trying until the broker acknowledges the message.**  
     Cấu hình bổ sung hỗ trợ các chiến lược như exponential backoff, nhưng ý tưởng cơ bản là tiếp tục thử cho tới khi broker acknowledgement message.

166. **When retries are enabled, also enable idempotent producer mode to avoid duplicate messages.**  
     Khi bật retry, cũng cần bật idempotent producer mode để tránh tạo message trùng lặp.

167. **Idempotence ensures a message is written only once when the producer mistakenly believes an earlier send did not succeed.**  
     Idempotence bảo đảm message chỉ được ghi một lần khi producer hiểu nhầm rằng lần gửi trước chưa thành công.

168. **Consumer retries are more interesting. Consider again a web crawler whose Kafka topic stores URLs that need to be crawled.**  
     Consumer retry phức tạp hơn. Hãy xét lại web crawler có Kafka topic lưu các URL cần crawl.

169. **A consumer takes a URL, fetches its HTML from the internet, and stores that HTML in blob storage such as S3.**  
     Consumer lấy URL, fetch HTML từ Internet rồi lưu HTML vào blob storage như S3.

170. **The target website may be unavailable, causing the processing attempt to fail.**  
     Website đích có thể không available, khiến lần xử lý thất bại.

171. **Kafka does not support consumer retries out of the box, whereas an alternative cloud queue such as AWS SQS does.**  
     Kafka không hỗ trợ sẵn consumer retry, trong khi một cloud queue thay thế như AWS SQS có hỗ trợ.

172. **If consumer retries are central to the design, this difference may make SQS worth considering in a system design interview.**  
     Nếu consumer retry là yêu cầu trọng tâm, khác biệt này có thể khiến SQS trở thành lựa chọn đáng cân nhắc trong phỏng vấn system design.

173. **A common Kafka pattern is to consume from the main topic and, after a failed attempt, publish the message to a dedicated retry topic.**  
     Pattern phổ biến với Kafka là consume từ main topic và khi xử lý thất bại thì publish message sang một retry topic chuyên dụng.

174. **The retry message can carry its retry count, and the same or another consumer can consume it and place it back for another attempt.**  
     Retry message có thể mang số lần retry; cùng consumer hoặc một consumer khác sẽ consume rồi đưa nó trở lại để thử lần nữa.

175. **After the retry count exceeds a configured threshold, such as five, place the message on a dead-letter queue.**  
     Sau khi số lần retry vượt ngưỡng cấu hình, chẳng hạn năm lần, hãy đưa message vào dead-letter queue.

176. **The dead-letter queue can be another Kafka topic, often named a DLQ topic, with no regular consumer reading it.**  
     Dead-letter queue có thể là một Kafka topic khác, thường được gọi là DLQ topic, và không có consumer thông thường đọc nó.

177. **Failed messages remain there until they are purged or an engineer inspects and debugs them.**  
     Các message lỗi nằm ở đó cho tới khi bị purge hoặc được engineer kiểm tra và debug.

## 12. Performance và throughput

178. **When Kafka is used as a stream for real-time processing, we must pay attention to performance and throughput so messages are processed quickly.**  
     Khi Kafka được dùng làm stream để xử lý real-time, chúng ta phải quan tâm đến performance và throughput để message được xử lý nhanh.

179. **On the producer side, one technique is batching messages so fewer requests are sent.**  
     Ở phía producer, một kỹ thuật là batch message để giảm số lượng request phải gửi.

180. **Producer configuration can set a maximum batch size in bytes and a maximum amount of time to wait before sending a batch.**  
     Cấu hình producer có thể đặt kích thước batch tối đa theo byte và thời gian chờ tối đa trước khi gửi batch.

181. **The producer accumulates messages until the time window or size limit is reached, then sends them to the broker in one request.**  
     Producer gom message cho tới khi đạt giới hạn thời gian hoặc kích thước, sau đó gửi chúng tới broker trong một request.

182. **A second technique is compressing messages in the producer. An SDK such as KafkaJS can apply a compression algorithm such as gzip.**  
     Kỹ thuật thứ hai là nén message ở producer. Một SDK như KafkaJS có thể áp dụng thuật toán nén như gzip.

183. **Compression makes each message smaller, reducing the number of bytes sent over the network.**  
     Compression làm mỗi message nhỏ hơn, giảm số byte phải truyền qua network.

184. **Batching reduces request count and compression reduces payload size, so both increase throughput.**  
     Batching giảm số request, còn compression giảm kích thước payload; cả hai đều giúp tăng throughput.

185. **The biggest performance impact often still comes from the partition key.**  
     Yếu tố tác động lớn nhất tới performance thường vẫn là partition key.

186. **To maximize parallelism, distribute messages evenly across all partitions and brokers.**  
     Để tối đa hóa parallelism, hãy phân phối message đồng đều trên toàn bộ partition và broker.

187. **In an interview, discussion of the partitioning strategy or key should be the first place you start when addressing Kafka performance.**  
     Trong phỏng vấn, khi nói về performance của Kafka, chiến lược partition hoặc cách chọn key nên là điểm bắt đầu đầu tiên.

## 13. Retention policy

188. **A retention policy defines how long messages remain before Kafka purges them. It is configured per topic.**  
     Retention policy xác định message được giữ bao lâu trước khi Kafka purge và được cấu hình riêng cho từng topic.

189. **The first relevant setting is `retention.ms`, which determines the retention duration in milliseconds; the default described here is seven days.**  
     Cấu hình đầu tiên là `retention.ms`, xác định thời gian lưu theo mili giây; giá trị mặc định được đề cập ở đây là bảy ngày.

190. **The second is `retention.bytes`, which determines the log size at which Kafka begins purging older messages; the value described here is 1 GB.**  
     Cấu hình thứ hai là `retention.bytes`, xác định kích thước log mà tại đó Kafka bắt đầu purge message cũ; giá trị được đề cập ở đây là 1 GB.

191. **Whichever threshold comes first applies: reaching 1 GB starts purging, and messages older than seven days are deleted.**  
     Ngưỡng nào tới trước sẽ được áp dụng: đạt 1 GB thì bắt đầu purge, còn message cũ hơn bảy ngày sẽ bị xóa.

192. **Some systems need to retain messages longer so events can be replayed one or two months later.**  
     Một số hệ thống cần giữ message lâu hơn để có thể replay sự kiện sau một hoặc hai tháng.

193. **You can configure a longer retention period, but in an interview you should call out its effect on storage cost and performance.**  
     Bạn có thể cấu hình thời gian retention dài hơn, nhưng trong phỏng vấn cần nêu rõ tác động tới chi phí storage và performance.

## 14. Kết luận

194. **Congratulations if you made it this far. You should now be equipped to know when to use Kafka in interviews and to handle follow-up questions or lead a deep dive.**  
     Chúc mừng nếu bạn đã theo dõi tới đây. Giờ bạn đã có đủ nền tảng để biết khi nào nên dùng Kafka trong phỏng vấn, xử lý câu hỏi follow-up hoặc chủ động dẫn dắt phần deep dive.

195. **We will continue publishing written content and videos, including more technology deep dives and breakdowns of commonly asked system design questions.**  
     Chúng tôi sẽ tiếp tục xuất bản bài viết và video, bao gồm thêm các bài deep dive công nghệ và phân tích những câu hỏi system design thường gặp.

196. **We have already covered Redis and Kafka, and more deep dives will follow.**  
     Chúng tôi đã phân tích Redis và Kafka, và sẽ còn nhiều bài deep dive khác.

197. **We have also begun publishing interviews, including one between my co-founder Stefan and Christian, an engineering manager at Meta.**  
     Chúng tôi cũng bắt đầu đăng các cuộc phỏng vấn, trong đó có cuộc trò chuyện giữa Stefan—đồng sáng lập của tôi—và Christian, một Engineering Manager tại Meta.

198. **If you have questions, want to point out something I got wrong, or simply want to say hello, leave a comment and I will try to respond quickly.**  
     Nếu bạn có câu hỏi, muốn chỉ ra điều tôi trình bày chưa đúng hoặc chỉ muốn gửi lời chào, hãy để lại comment và tôi sẽ cố gắng phản hồi sớm.

199. **If you want to practice with me or someone like me, visit `hellointerview.com` and consider scheduling a mock interview.**  
     Nếu muốn luyện tập với tôi hoặc một người có kinh nghiệm tương tự, hãy truy cập `hellointerview.com` và cân nhắc đặt lịch mock interview.

200. **Candidates tell us every day how helpful mock interviews were in their preparation and in eventually landing roles at major technology companies.**  
     Mỗi ngày, các ứng viên đều chia sẻ rằng mock interview đã giúp họ rất nhiều trong quá trình chuẩn bị và cuối cùng nhận được vị trí tại các công ty công nghệ lớn.

201. **I believe mock interviews are among the most effective preparation methods available, and we would love the chance to work with you.**  
     Tôi tin mock interview là một trong những phương pháp chuẩn bị hiệu quả nhất và chúng tôi rất mong có cơ hội làm việc cùng bạn.

202. **Thanks so much, and as always, good luck with your upcoming interviews.**  
     Cảm ơn các bạn rất nhiều và như thường lệ, chúc các bạn may mắn trong những buổi phỏng vấn sắp tới.

