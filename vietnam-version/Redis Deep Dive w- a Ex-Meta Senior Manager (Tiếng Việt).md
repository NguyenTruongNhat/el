# Redis Deep Dive cùng cựu Senior Manager tại Meta

> Transcript gốc gần như là một dòng dài không có dấu câu. Nội dung dưới đây đã được tách thành các đơn vị tự nhiên và chuẩn hóa những lỗi nhận dạng giọng nói rõ ràng như `reddis/redus` thành `Redis`, `incor` thành `INCR` và tên các command Redis, đồng thời giữ nguyên ý kỹ thuật.

## 1. Giới thiệu và lý do nên học Redis

1. **Hello and welcome to the first of what we hope will be many deep dives on core technologies.**  
   Xin chào và chào mừng bạn đến với bài đầu tiên trong chuỗi chuyên sâu về các công nghệ cốt lõi mà chúng tôi dự định thực hiện.

2. **Today, we are going to talk about Redis.**  
   Hôm nay, chúng ta sẽ nói về Redis.

3. **I am Stefan, one of the co-founders of Hello Interview.**  
   Tôi là Stefan, một trong những đồng sáng lập của Hello Interview.

4. **I have conducted more than 2,000 interviews in my career.**  
   Trong sự nghiệp, tôi đã thực hiện hơn 2.000 cuộc phỏng vấn.

5. **Our goal with these sessions is to give you the depth necessary to succeed in system design interviews.**  
   Mục tiêu của chuỗi này là cung cấp cho bạn độ sâu kiến thức cần thiết để thành công trong phỏng vấn system design.

6. **System design is certainly about solving problems from end to end.**  
   System design chắc chắn là việc giải quyết bài toán từ đầu đến cuối.

7. **But interviewers will also ask questions that test whether your understanding of the concepts and technologies is more than cursory.**  
   Tuy nhiên, interviewer cũng sẽ đặt câu hỏi để kiểm tra xem bạn có thực sự hiểu các khái niệm và công nghệ liên quan hay chỉ biết ở mức bề mặt.

8. **We want to give you that foundation, or at least a starting point if you do not have it yet.**  
   Chúng tôi muốn cung cấp nền tảng đó, hoặc ít nhất là một điểm khởi đầu nếu bạn chưa có nền tảng.

9. **Redis is a great place to start.**  
   Redis là một điểm khởi đầu rất phù hợp.

10. **Why are we learning about Redis in the first place?**  
    Trước hết, tại sao chúng ta cần học Redis?

11. **Redis is an incredibly versatile technology.**  
    Redis là một công nghệ cực kỳ đa dụng.

12. **You can use it for caches, distributed locks, leaderboards, and many other situations.**  
    Bạn có thể dùng Redis cho cache, distributed lock, leaderboard và nhiều tình huống khác.

13. **In certain cases, it can even replace Kafka.**  
    Trong một số trường hợp, Redis thậm chí có thể thay thế Kafka.

14. **Learning Redis gives you a lot of value because it applies to many system design problems.**  
    Học Redis đem lại giá trị lớn vì công nghệ này áp dụng được cho nhiều bài toán system design.

15. **Another reason we prefer Redis in many situations is that it is simple to understand.**  
    Một lý do khác khiến chúng tôi ưu tiên Redis trong nhiều tình huống là mô hình của nó dễ hiểu.

16. **Its conceptual model is simple enough that you can explain your choices and understand their implications.**  
    Mô hình khái niệm của Redis đủ đơn giản để bạn vừa giải thích được lựa chọn của mình, vừa hiểu hệ quả của lựa chọn đó.

17. **Understanding the details of a SQL query planner in PostgreSQL may require learning decades of history.**  
    Để hiểu chi tiết cách query planner của PostgreSQL vận hành, bạn có thể phải học cả vài thập kỷ lịch sử phát triển.

18. **By contrast, reasoning about why a Redis query is slow is usually quite straightforward.**  
    Ngược lại, việc suy luận vì sao một Redis query chạy chậm thường khá trực tiếp.

19. **This Redis session should therefore provide a good return on the time you invest.**  
    Vì vậy, phiên học về Redis này có thể đem lại hiệu quả rất tốt so với thời gian bạn bỏ ra.

20. **We will first look at Redis from an end-user or developer perspective.**  
    Trước tiên, chúng ta sẽ xem Redis từ góc nhìn của người dùng hoặc developer.

21. **Then we will examine how it operates under the covers.**  
    Sau đó, chúng ta sẽ tìm hiểu cách Redis vận hành bên dưới.

22. **Finally, we will connect the two perspectives and discuss system design use cases and their pitfalls.**  
    Cuối cùng, chúng ta sẽ kết nối hai góc nhìn để bàn về các use case trong system design và những rủi ro đi kèm.

## 2. Mô hình cốt lõi của Redis

23. **The first thing to know is that Redis is a single-threaded, in-memory data structure server.**  
    Điều đầu tiên cần biết là Redis là một data structure server chạy in-memory và single-threaded.

24. **Every part of that description matters.**  
    Mỗi phần trong mô tả này đều có ý nghĩa.

25. **Single-threaded systems are unusual in distributed systems because they do not utilize multiple CPU cores directly.**  
    Mô hình single-threaded khá khác thường trong distributed system vì nó không trực tiếp tận dụng nhiều CPU core.

26. **However, being single-threaded simplifies execution considerably.**  
    Tuy nhiên, việc chạy single-threaded giúp đơn giản hóa đáng kể quá trình thực thi.

27. **In many databases, the order of operations can be difficult to understand.**  
    Trong nhiều database, thứ tự thực thi các operation có thể khó xác định.

28. **In Redis, the first request to arrive is the first request to run, while the others wait.**  
    Trong Redis, request đến trước sẽ chạy trước, còn các request khác phải chờ.

29. **This behavior has major implications for how you use Redis, but it greatly simplifies its internal model.**  
    Hành vi này ảnh hưởng lớn đến cách sử dụng Redis, nhưng đồng thời làm mô hình nội bộ của nó đơn giản hơn nhiều.

30. **The second thing to know is that Redis operates in memory.**  
    Điều thứ hai cần biết là Redis vận hành trên bộ nhớ.

31. **That makes it extremely fast, with sub-millisecond latency for simple operations such as `SET` and `GET`.**  
    Nhờ vậy, Redis cực kỳ nhanh, với latency dưới một mili giây cho các operation đơn giản như `SET` và `GET`.

32. **Operating in memory also affects how Redis fits into your system.**  
    Việc chạy in-memory cũng ảnh hưởng đến vai trò của Redis trong hệ thống.

33. **You cannot necessarily guarantee data durability.**  
    Bạn không nhất thiết có thể đảm bảo durability cho dữ liệu.

34. **But its speed lets you use Redis in places where you might not use another database.**  
    Tuy nhiên, tốc độ của Redis cho phép bạn dùng nó ở những nơi mà một database khác có thể không phù hợp.

35. **With a SQL database, you often need to batch requests to avoid the N+1 query problem.**  
    Với SQL database, bạn thường phải gom request thành batch để tránh bài toán N+1 query.

36. **With Redis, you can issue a thousand requests and the server can return the results efficiently.**  
    Với Redis, bạn có thể gửi một nghìn request và server vẫn có thể trả kết quả hiệu quả.

37. **This changes how you think about interacting with a database.**  
    Điều này thay đổi cách bạn tư duy về việc tương tác với database.

38. **The final part is that Redis is a data structure server.**  
    Phần cuối cùng là Redis đóng vai trò một data structure server.

39. **At its core, Redis is a key-value dictionary.**  
    Về bản chất, Redis là một key-value dictionary.

40. **Its values do not have to be only strings, numbers, or binary blobs.**  
    Value trong Redis không chỉ giới hạn ở string, number hoặc binary blob.

41. **They can also be sorted sets, hashes, geospatial indexes, or Bloom filters.**  
    Value còn có thể là sorted set, hash, geospatial index hoặc Bloom filter.

42. **Redis mirrors the primitive data structures you learn in a data structures and algorithms course.**  
    Redis mô phỏng các cấu trúc dữ liệu cơ bản mà bạn học trong môn data structures and algorithms.

43. **It gives you a way to use those structures in a distributed environment.**  
    Redis cung cấp cách sử dụng các cấu trúc đó trong môi trường phân tán.

44. **This lets you transfer your data structures and algorithms knowledge directly into system design.**  
    Nhờ đó, bạn có thể đưa kiến thức về data structures và algorithms trực tiếp vào system design.

## 3. Command, persistence và replication

45. **Redis is easy to run locally; for example, you can install it with Homebrew and use its CLI.**  
    Redis rất dễ chạy trên máy local; chẳng hạn, bạn có thể cài bằng Homebrew và sử dụng CLI của nó.

46. **Its wire protocol is basic and accepts straightforward commands.**  
    Wire protocol của Redis khá đơn giản và nhận các command trực tiếp.

47. **I can call `SET` to store a value and `GET` to retrieve it.**  
    Tôi có thể gọi `SET` để lưu một value và `GET` để đọc lại value đó.

48. **I can call `INCR` to increment a value atomically.**  
    Tôi có thể gọi `INCR` để tăng một value theo cách atomic.

49. **Each command operates on a key in Redis's dictionary of keys and values.**  
    Mỗi command thao tác trên một key trong dictionary key-value của Redis.

50. **Commands are ways to manipulate the different data structures.**  
    Các command là cách để thao tác với những cấu trúc dữ liệu khác nhau.

51. **The Redis documentation organizes commands by data type.**  
    Tài liệu Redis tổ chức command theo loại dữ liệu.

52. **For example, calling `INCR` on a hash would not make sense, but Redis provides another command for incrementing a hash value.**  
    Ví dụ, gọi `INCR` trên một hash là không hợp lý, nhưng Redis có command khác để tăng value trong hash.

53. **Some commands can be more sophisticated.**  
    Một số command có thể phức tạp hơn.

54. **For example, `XADD` adds an item to a stream.**  
    Ví dụ, `XADD` thêm một item vào stream.

55. **The `X` prefix indicates a stream command, and the key identifies the stream being modified.**  
    Prefix `X` cho biết đây là command dành cho stream, còn key xác định stream được thao tác.

56. **Keys also matter because they determine how Redis handles multi-node environments.**  
    Key còn quan trọng vì chúng quyết định cách Redis xử lý môi trường nhiều node.

57. **You can run Redis on one node in a single thread.**  
    Bạn có thể chạy Redis trên một node bằng một thread.

58. **That node can write successfully executed commands to disk.**  
    Node đó có thể ghi các command đã thực thi thành công xuống disk.

59. **You can configure the persistence interval, whose default is roughly one second in the example discussed here.**  
    Bạn có thể cấu hình chu kỳ persistence; trong ví dụ đang bàn, giá trị mặc định vào khoảng một giây.

60. **This means Redis can lose some data.**  
    Điều này có nghĩa là Redis có thể mất một phần dữ liệu.

61. **Ideally, if the process fails, Redis restarts, reads the file, and recovers reasonably gracefully.**  
    Trong kịch bản lý tưởng, nếu process gặp lỗi, Redis sẽ khởi động lại, đọc file và khôi phục tương đối ổn định.

62. **In practice, relying on a single instance and its local persistence is a poor production setup.**  
    Trong thực tế, chỉ dựa vào một instance và persistence local của nó là một cấu hình production không tốt.

63. **Most deployments therefore add a replica.**  
    Vì vậy, phần lớn deployment sẽ bổ sung replica.

64. **A main or primary node executes commands, while a secondary follows its append-only log.**  
    Node main hoặc primary thực thi command, còn secondary bám theo append-only log của nó.

65. **This replication behaves similarly to change data capture: a successful command on the primary is also run on the secondary.**  
    Cơ chế replication này hoạt động tương tự change data capture: command chạy thành công trên primary cũng được chạy trên secondary.

66. **If a secondary has not received updates for a configured period, Redis may rebuild it fully from the primary.**  
    Nếu secondary không nhận được update trong một khoảng thời gian đã cấu hình, Redis có thể rebuild toàn bộ secondary từ primary.

67. **Under normal conditions, the primary and secondary should remain caught up.**  
    Trong điều kiện bình thường, primary và secondary nên theo kịp nhau.

68. **Replication can scale read throughput by adding replicas.**  
    Replication có thể scale read throughput bằng cách thêm replica.

69. **However, it does not remove the write-throughput limit of a single primary.**  
    Tuy nhiên, nó không loại bỏ giới hạn write throughput của một primary duy nhất.

## 4. Cluster, slot và sharding theo keyspace

70. **To scale writes, Redis uses the keyspace to distribute data.**  
    Để scale write, Redis sử dụng keyspace để phân phối dữ liệu.

71. **Redis has an internal concept called a slot, which is derived by hashing the key.**  
    Redis có một khái niệm nội bộ gọi là slot, được xác định bằng cách hash key.

72. **Redis Cluster uses 16,384 hash slots.**  
    Redis Cluster sử dụng 16.384 hash slot.

73. **When the cluster is stable and not resizing, one primary owns each slot.**  
    Khi cluster ổn định và không resize, mỗi slot thuộc về một primary.

74. **Clients should know about all nodes in the cluster.**  
    Client nên biết tất cả node trong cluster.

75. **For a request on key `foo`, the client hashes the key, identifies its slot, and routes the request to the node that owns that slot.**  
    Với request trên key `foo`, client hash key, xác định slot rồi route request đến node sở hữu slot đó.

76. **Nodes communicate through a gossip protocol.**  
    Các node giao tiếp với nhau qua gossip protocol.

77. **They know which other nodes exist and which slots each node owns.**  
    Chúng biết các node khác đang tồn tại và mỗi node sở hữu những slot nào.

78. **If you send a request to the wrong host, Redis tells you that the key has moved.**  
    Nếu bạn gửi request đến sai host, Redis sẽ cho biết key đã được chuyển sang nơi khác.

79. **For better performance, the client should route directly to the correct host instead of bouncing requests between nodes.**  
    Để đạt hiệu năng tốt hơn, client nên route trực tiếp đến đúng host thay vì để request bị chuyển tiếp giữa các node.

80. **That is why a Redis client is initialized with awareness of the available hosts.**  
    Đó là lý do Redis client được khởi tạo với thông tin về các host hiện có.

81. **The keyspace is fundamental because choosing keys is how you shard Redis.**  
    Keyspace là yếu tố nền tảng vì lựa chọn key chính là cách bạn shard Redis.

82. **When you choose a sharding strategy, you are choosing how data spreads across that keyspace.**  
    Khi chọn chiến lược sharding, bạn đang quyết định cách dữ liệu phân bố trên keyspace.

83. **A common cache problem is the hot-key problem, where many requests target the same key.**  
    Một vấn đề phổ biến của cache là hot key, khi rất nhiều request cùng truy cập một key.

84. **If that key sits on one node and its aggregate traffic exceeds the node's capacity, the other nodes cannot help.**  
    Nếu key đó nằm trên một node và tổng traffic vượt quá năng lực của node, các node khác cũng không thể hỗ trợ.

85. **The uneven traffic distribution becomes the bottleneck.**  
    Phân bố traffic không đồng đều sẽ trở thành bottleneck.

86. **One common Redis pattern is to append a random number to the key.**  
    Một pattern phổ biến trong Redis là nối thêm một số ngẫu nhiên vào key.

87. **This writes copies under different keys on multiple hosts and lets reads spread across those hosts.**  
    Cách này ghi các bản sao dưới những key khác nhau trên nhiều host và cho phép phân tán read giữa các host đó.

88. **It is a crude but useful way to distribute load across the cluster.**  
    Đây là một cách thô nhưng hữu ích để phân phối load trên cluster.

89. **Whenever you reason about scaling Redis, you should reason carefully about the keyspace.**  
    Bất cứ khi nào phân tích cách scale Redis, bạn cần xem xét keyspace thật kỹ.

## 5. Dùng Redis làm cache

90. **The most common Redis use case is a cache.**  
    Use case phổ biến nhất của Redis là cache.

91. **Suppose you have a database that must execute expensive queries, such as analytical queries or deep index searches.**  
    Giả sử bạn có một database phải chạy các query tốn kém, chẳng hạn analytical query hoặc tìm kiếm sâu trên index.

92. **To scale this workload, you can place a Redis cache beside the database.**  
    Để scale workload này, bạn có thể đặt một Redis cache bên cạnh database.

93. **The service first checks the cache for the requested query result.**  
    Service trước tiên kiểm tra cache để tìm kết quả của query cần thực hiện.

94. **That cache lookup should be very fast.**  
    Thao tác lookup cache này sẽ rất nhanh.

95. **On a cache miss, the service queries the database and stores the result in Redis.**  
    Khi cache miss, service query database rồi lưu kết quả vào Redis.

96. **On a cache hit, it simply returns the cached result.**  
    Khi cache hit, service chỉ cần trả về kết quả đã cache.

97. **This pattern is appropriate whenever the system can tolerate some staleness or inconsistency.**  
    Pattern này phù hợp khi hệ thống có thể chấp nhận một mức độ stale hoặc inconsistency nhất định.

98. **It works especially well in eventually consistent systems.**  
    Nó đặc biệt phù hợp với eventually consistent system.

99. **A cache design has two major concerns, the first being hot keys.**  
    Thiết kế cache có hai mối quan tâm lớn, trong đó vấn đề đầu tiên là hot key.

100. **You should distribute cache traffic across instances as evenly as possible.**  
     Bạn nên phân phối cache traffic giữa các instance đồng đều nhất có thể.

101. **In Redis, you can shape the keys, for example by appending values, to distribute requests across cache nodes.**  
     Trong Redis, bạn có thể thiết kế key, chẳng hạn nối thêm value, để phân phối request trên các cache node.

102. **The second concern is expiration.**  
     Mối quan tâm thứ hai là expiration.

103. **Interviewers commonly ask what expiration policy your cache uses.**  
     Interviewer thường hỏi cache của bạn dùng expiration policy nào.

104. **Redis supports many expiration strategies.**  
     Redis hỗ trợ nhiều chiến lược expiration.

105. **The most common approach is to use `EXPIRE` or attach expiration arguments when setting a key.**  
     Cách phổ biến nhất là dùng `EXPIRE` hoặc truyền tham số expiration khi set key.

106. **After the configured time, the item is no longer readable.**  
     Sau khoảng thời gian đã cấu hình, item sẽ không còn đọc được.

107. **For example, a cache entry with a 60-second time to live prevents readers from seeing data older than that limit.**  
     Ví dụ, cache entry có time to live 60 giây sẽ ngăn client đọc dữ liệu cũ hơn giới hạn đó.

108. **Redis can also be configured with a least-recently-used eviction policy.**  
     Redis cũng có thể được cấu hình với eviction policy least recently used.

109. **With LRU eviction, keys continue to enter the cache until memory is exhausted.**  
     Với LRU eviction, key tiếp tục được thêm vào cache cho đến khi hết bộ nhớ.

110. **Redis then evicts the least recently used keys.**  
     Sau đó, Redis loại bỏ các key ít được sử dụng gần đây nhất.

111. **This behaves much like Memcached, and Redis can often serve as a drop-in replacement.**  
     Cơ chế này hoạt động khá giống Memcached, và trong nhiều trường hợp Redis có thể thay thế trực tiếp.

## 6. Dùng Redis làm rate limiter

112. **Another simple and popular Redis use case is a rate limiter.**  
     Một use case đơn giản và phổ biến khác của Redis là rate limiter.

113. **Suppose we need to protect an expensive downstream service from too many requests.**  
     Giả sử chúng ta cần bảo vệ một downstream service tốn kém khỏi quá nhiều request.

114. **The downstream may accept only five requests every 60 seconds.**  
     Downstream có thể chỉ chấp nhận năm request trong mỗi 60 giây.

115. **If our service has multiple instances, their aggregate traffic must still remain under that limit.**  
     Nếu service có nhiều instance, tổng traffic của tất cả instance vẫn phải nằm dưới giới hạn đó.

116. **The atomic `INCR` command increments an existing key, or initializes a missing key to one, and returns the resulting value.**  
     Command atomic `INCR` tăng một key đã tồn tại, hoặc khởi tạo key chưa tồn tại thành một, rồi trả về value mới.

117. **You can think of it like `++variable` in C++ and other languages with that syntax.**  
     Bạn có thể hình dung nó giống `++variable` trong C++ và các ngôn ngữ có cú pháp tương tự.

118. **If the returned value exceeds the limit, which is five in this example, the service must wait instead of sending the request.**  
     Nếu value trả về vượt quá giới hạn — trong ví dụ này là năm — service phải chờ thay vì gửi request.

119. **If the value is at or below the limit, the service can proceed.**  
     Nếu value nhỏ hơn hoặc bằng giới hạn, service có thể tiếp tục.

120. **When creating the counter, the service also configures the key to expire after 60 seconds.**  
     Khi tạo counter, service cũng cấu hình để key hết hạn sau 60 giây.

121. **This allows up to N requests during the window.**  
     Cơ chế này cho phép tối đa N request trong cửa sổ thời gian.

122. **When the minute ends, the key expires and services can make requests again.**  
     Khi một phút kết thúc, key hết hạn và các service có thể gửi request trở lại.

123. **The service needs retry mechanics after it is rate-limited so that it checks again when the window expires.**  
     Service cần cơ chế retry sau khi bị rate limit để kiểm tra lại khi cửa sổ thời gian kết thúc.

124. **This basic design also behaves poorly under extreme contention.**  
     Thiết kế cơ bản này cũng hoạt động không tốt khi mức contention quá cao.

125. **If 60 requests are waiting, all service instances may hit Redis at the same time.**  
     Nếu có 60 request đang chờ, tất cả service instance có thể truy cập Redis cùng lúc.

126. **The design enforces no particular ordering, so one service may starve.**  
     Thiết kế này không đảm bảo thứ tự cụ thể, vì vậy một service có thể bị starvation.

127. **A system design discussion can explore fairness, suitable limits, and the exact needs of the system.**  
     Trong buổi system design, bạn có thể phân tích fairness, giới hạn phù hợp và nhu cầu cụ thể của hệ thống.

128. **More sophisticated rate limiters can use windows and tell clients when they may be served next.**  
     Rate limiter phức tạp hơn có thể sử dụng các loại window và cho client biết khi nào chúng có thể được phục vụ tiếp theo.

129. **Choose the rate limiter design that fits your requirements, because the operational details can vary considerably.**  
     Hãy chọn thiết kế rate limiter phù hợp với requirement vì chi tiết vận hành có thể khác nhau đáng kể.

130. **Sometimes the simple implementation is sufficient.**  
     Đôi khi implementation đơn giản đã là đủ.

## 7. Redis Streams và async job queue

131. **So far, our use cases have relied mainly on Redis's key-value behavior and expiration.**  
     Cho đến đây, các use case chủ yếu dựa trên hành vi key-value và expiration của Redis.

132. **The real power of a data structure server appears when we use its richer structures.**  
     Sức mạnh thực sự của data structure server xuất hiện khi chúng ta dùng các cấu trúc phong phú hơn.

133. **The most powerful and arguably most complicated primitive Redis offers is the stream.**  
     Primitive mạnh nhất và có lẽ phức tạp nhất mà Redis cung cấp là stream.

134. **An early Kafka paper from LinkedIn discussed the value of distributed append-only logs in system design.**  
     Một paper ban đầu về Kafka từ LinkedIn đã bàn về giá trị của distributed append-only log trong system design.

135. **You can think of a Redis stream as an ordered list of items.**  
     Bạn có thể xem Redis stream là một danh sách item có thứ tự.

136. **Each item receives an ID, usually based on a timestamp, when it is inserted.**  
     Khi được insert, mỗi item nhận một ID, thường dựa trên timestamp.

137. **Each item can contain its own keys and values, much like a JSON object or hash.**  
     Mỗi item có thể chứa các key và value riêng, tương tự JSON object hoặc hash.

138. **Redis provides primitives for ensuring that all items in a stream are processed.**  
     Redis cung cấp các primitive để đảm bảo mọi item trong stream đều được xử lý.

139. **Consider an asynchronous job queue where items must be processed reliably and in order.**  
     Hãy xét một async job queue, nơi các item phải được xử lý đáng tin cậy và đúng thứ tự.

140. **We create a stream and append each job to it as the job is created.**  
     Chúng ta tạo một stream và append từng job vào đó khi job được tạo.

141. **Next, we create a consumer group.**  
     Tiếp theo, chúng ta tạo một consumer group.

142. **You can think of a consumer group as a pointer into the stream.**  
     Bạn có thể xem consumer group như một con trỏ vào stream.

143. **That pointer tracks where the group is in its processing progress.**  
     Con trỏ đó theo dõi consumer group đã xử lý đến đâu.

144. **Workers query the consumer group for items that have not yet been allocated.**  
     Các worker query consumer group để lấy những item chưa được phân công.

145. **If the group points to item two and no worker owns it, the item can be allocated to the requesting worker.**  
     Nếu group đang ở item thứ hai và chưa worker nào sở hữu item đó, item có thể được phân cho worker đang request.

146. **Streams and consumer groups also have a concept Redis calls claiming.**  
     Stream và consumer group còn có một khái niệm mà Redis gọi là claiming.

147. **At any moment, only one worker can have a given item claimed in the consumer group.**  
     Tại một thời điểm, chỉ một worker có thể claim một item cụ thể trong consumer group.

148. **If that worker fails, the item can be reclaimed and allocated to another worker.**  
     Nếu worker đó gặp lỗi, item có thể được reclaim và phân cho worker khác.

149. **A Redis stream therefore distributes work across many workers with a degree of fault tolerance.**  
     Vì vậy, Redis stream phân phối công việc cho nhiều worker với một mức fault tolerance nhất định.

150. **It also does this with low latency because Redis is fast.**  
     Cơ chế này cũng có latency thấp vì Redis hoạt động nhanh.

151. **In a system design, you must still decide how to handle Redis failures.**  
     Trong system design, bạn vẫn phải quyết định cách xử lý khi Redis gặp lỗi.

152. **A Redis-compatible service such as MemoryDB can provide stronger reliability.**  
     Một dịch vụ tương thích Redis như MemoryDB có thể cung cấp độ tin cậy cao hơn.

153. **You can also add redundancy with replicas or additional shards represented by additional keys.**  
     Bạn cũng có thể bổ sung redundancy bằng replica hoặc thêm shard thông qua các key khác.

154. **You must also keep work allocated to the correct workers.**  
     Bạn cũng phải đảm bảo công việc vẫn được phân cho đúng worker.

155. **Typically, a worker sends heartbeats to the consumer group while processing an item.**  
     Thông thường, worker gửi heartbeat cho consumer group trong khi xử lý item.

156. **The heartbeat says that the worker is still active, preventing the group from reclaiming the item too early.**  
     Heartbeat cho biết worker vẫn đang hoạt động, ngăn consumer group reclaim item quá sớm.

157. **Distributed systems still have scenarios where this mechanism fails.**  
     Distributed system vẫn có những tình huống mà cơ chế này không hoạt động như mong muốn.

158. **For example, worker two may lose connectivity to the consumer group while retaining connectivity to a database or downstream system.**  
     Ví dụ, worker thứ hai có thể mất kết nối với consumer group nhưng vẫn kết nối được với database hoặc downstream system.

159. **It may continue processing while the group reclaims the same item and gives it to another worker.**  
     Worker đó có thể tiếp tục xử lý trong khi consumer group reclaim cùng item và giao nó cho worker khác.

160. **The consumer group therefore offers at-least-once processing, not exactly-once processing.**  
     Vì vậy, consumer group cung cấp đảm bảo xử lý at-least-once chứ không phải exactly-once.

161. **For some systems, that may be exactly the guarantee you need.**  
     Với một số hệ thống, đó có thể chính là mức đảm bảo bạn cần.

## 8. Sorted set và leaderboard

162. **Let us examine two more Redis data structures that are useful in system design.**  
     Hãy xem thêm hai cấu trúc dữ liệu Redis hữu ích trong system design.

163. **Suppose we want a leaderboard containing the five most-liked tweets that include the word “tiger.”**  
     Giả sử chúng ta muốn một leaderboard gồm năm tweet được thích nhiều nhất có chứa từ “tiger”.

164. **Our tweet search solution shows where this requirement might appear.**  
     Lời giải bài toán tweet search của chúng tôi cho thấy requirement này có thể xuất hiện ở đâu.

165. **Sorted-set commands begin with `Z`, and their syntax is simple.**  
     Các command của sorted set bắt đầu bằng `Z`, và cú pháp của chúng khá đơn giản.

166. **To add an item, I provide a key, a score such as the number of likes, and a unique string identifier such as the tweet ID.**  
     Để thêm item, tôi truyền vào một key, một score như số lượt thích và một string identifier duy nhất như tweet ID.

167. **The first tweet might be about Tiger Woods and use an identifier such as `tweet-id-1`.**  
     Tweet đầu tiên có thể nói về Tiger Woods và dùng identifier như `tweet-id-1`.

168. **The next tweet might be about tigers in a zoo and use `tweet-id-2`.**  
     Tweet tiếp theo có thể nói về hổ trong sở thú và dùng `tweet-id-2`.

169. **A sorted set allows only one score for each member.**  
     Sorted set chỉ cho phép một score cho mỗi member.

170. **If the Tiger Woods tweet receives another like, issuing the same add command with score 501 updates its score.**  
     Nếu tweet về Tiger Woods nhận thêm một lượt thích, gọi lại command add với score 501 sẽ cập nhật score của nó.

171. **We can remove members outside a specified rank range and keep only the top five.**  
     Chúng ta có thể loại bỏ các member nằm ngoài một khoảng rank nhất định và chỉ giữ lại top năm.

172. **This effectively gives us a bounded heap of the five most-liked tweets.**  
     Về bản chất, cách này tạo ra một heap có giới hạn gồm năm tweet được thích nhiều nhất.

173. **Whenever we add a tweet, we remove those that no longer belong in the top five.**  
     Mỗi khi thêm tweet, chúng ta loại bỏ các tweet không còn thuộc top năm.

174. **A new tweet remains in the set only when its likes are high enough to enter the top five.**  
     Một tweet mới chỉ được giữ lại khi số lượt thích đủ cao để lọt vào top năm.

175. **These operations have the normal complexity of a sorted structure.**  
     Các operation này có độ phức tạp thông thường của một cấu trúc có sắp xếp.

176. **Adding an item costs approximately `O(log M)`, where M is the number of items in the set.**  
     Việc thêm item có chi phí xấp xỉ `O(log M)`, trong đó M là số item trong set.

177. **Trimming the set keeps it small and manageable.**  
     Việc trim set giúp nó luôn nhỏ và dễ quản lý.

178. **We should not keep an indefinitely growing list of every tweet containing “tiger.”**  
     Chúng ta không nên duy trì một danh sách tăng vô hạn gồm mọi tweet chứa từ “tiger”.

179. **Even with logarithmic insertion, cost increases as the number of entries grows.**  
     Dù insertion có độ phức tạp logarithmic, chi phí vẫn tăng khi số entry tăng lên.

180. **This design still operates on one Redis key.**  
     Thiết kế này vẫn thao tác trên một Redis key duy nhất.

181. **Separate leaderboards for individual keywords can be distributed across a cluster with distinct keys.**  
     Các leaderboard riêng cho từng keyword có thể được phân phối trên cluster bằng những key khác nhau.

182. **But tracking the most-liked tweets across the entire system under one key places all work on one node.**  
     Tuy nhiên, theo dõi các tweet được thích nhiều nhất trên toàn hệ thống bằng một key sẽ dồn toàn bộ công việc lên một node.

183. **To use multiple nodes, we need multiple sorted sets and must combine their results at query time.**  
     Để sử dụng nhiều node, chúng ta cần nhiều sorted set và phải kết hợp kết quả của chúng khi query.

184. **For example, hash each tweet ID and maintain one sorted set for each hash partition.**  
     Ví dụ, hãy hash từng tweet ID và duy trì một sorted set cho mỗi hash partition.

185. **A query then reads all of those sorted sets across the cluster.**  
     Khi query, hệ thống đọc tất cả sorted set đó trên toàn cluster.

186. **With 16 shards, that may require 16 queries.**  
     Với 16 shard, thao tác này có thể cần 16 query.

187. **Because Redis is fast, this is often acceptable in practice.**  
     Vì Redis chạy nhanh, cách làm này thường chấp nhận được trong thực tế.

188. **Nevertheless, Redis imposes real constraints on scaling and system architecture.**  
     Dù vậy, Redis vẫn đặt ra những giới hạn thực tế đối với khả năng scale và kiến trúc hệ thống.

## 9. Geospatial index

189. **Redis builds another highly useful feature, the geospatial index, on top of sorted sets.**  
     Redis xây dựng một tính năng rất hữu ích khác — geospatial index — trên nền sorted set.

190. **The use cases vary, but it is useful when many items have locations and must be searched by location.**  
     Use case có thể khác nhau, nhưng tính năng này hữu ích khi nhiều item có vị trí và cần được tìm kiếm theo vị trí.

191. **To add an item, you provide a longitude, a latitude, and an item identifier under a key.**  
     Để thêm item, bạn truyền longitude, latitude và identifier của item dưới một key.

192. **To search the index, you run `GEOSEARCH` with the key, an anchor point, and a radius.**  
     Để tìm kiếm index, bạn chạy `GEOSEARCH` với key, một anchor point và radius.

193. **You can optionally request the distance associated with each result.**  
     Bạn có thể tùy chọn yêu cầu trả về distance tương ứng với từng kết quả.

194. **For a bike-rental service, you can add stations to a geospatial index and query for nearby stations.**  
     Với dịch vụ thuê xe đạp, bạn có thể thêm các trạm vào geospatial index và query những trạm ở gần.

195. **Internally, Redis converts each longitude and latitude into a geohash that provides a numeric identifier.**  
     Bên trong, Redis chuyển từng cặp longitude và latitude thành geohash để tạo một numeric identifier.

196. **That numeric identifier becomes the score in the sorted set.**  
     Numeric identifier đó trở thành score trong sorted set.

197. **Redis calculates bounding boxes for the requested radius and finds entries within the corresponding sorted-set ranges.**  
     Redis tính các bounding box cho radius được yêu cầu rồi tìm entry trong những khoảng tương ứng của sorted set.

198. **It also filters results so entries outside the radius are not returned.**  
     Redis cũng lọc kết quả để không trả về entry nằm ngoài radius.

199. **The main value is not the internal algorithm but the convenient API that works for many use cases.**  
     Giá trị chính không nằm ở thuật toán bên trong mà ở API tiện lợi, dùng được cho nhiều use case.

200. **From a system design perspective, this approach still has pitfalls.**  
     Từ góc nhìn system design, cách tiếp cận này vẫn có những rủi ro.

201. **If item locations rarely change, using Redis may be unnecessary.**  
     Nếu vị trí item hiếm khi thay đổi, dùng Redis có thể không cần thiết.

202. **A service can instead keep a static list of longitudes and latitudes and calculate the Haversine distance locally.**  
     Thay vào đó, service có thể giữ một danh sách longitude và latitude tĩnh rồi tính Haversine distance ngay tại local.

203. **For roughly a thousand stores worldwide, simple floating-point arithmetic may be cheaper than a Redis network call.**  
     Với khoảng một nghìn cửa hàng trên toàn cầu, một số phép tính floating-point đơn giản có thể rẻ hơn một network call đến Redis.

204. **Another issue is that one index uses one key and therefore resides on one node.**  
     Một vấn đề khác là một index dùng một key, vì vậy nó nằm trên một node.

205. **If the index must be sharded, you need to choose a partitioning strategy.**  
     Nếu cần shard index, bạn phải chọn chiến lược partitioning.

206. **You can calculate the geohash in your service and use some of its most significant bits as part of the Redis key.**  
     Bạn có thể tính geohash trong service rồi dùng một số bit có trọng số cao nhất làm một phần của Redis key.

207. **You can also partition by continent because queries rarely need to cross continents.**  
     Bạn cũng có thể partition theo châu lục vì query hiếm khi phải đi xuyên châu lục.

208. **Near a boundary, you might query both North America and South America.**  
     Gần ranh giới, bạn có thể phải query cả Bắc Mỹ và Nam Mỹ.

209. **At billions of entries, you must reason explicitly about how this index scales.**  
     Khi có hàng tỷ entry, bạn phải phân tích rõ cách index này scale.

## 10. Redis Pub/Sub

210. **The final Redis capability we will discuss is Pub/Sub.**  
     Khả năng cuối cùng của Redis mà chúng ta sẽ bàn là Pub/Sub.

211. **Pub/Sub helps when servers need a practical way to address one another.**  
     Pub/Sub hữu ích khi các server cần một cách thực tế để gửi thông tin cho nhau.

212. **Consider a chat room where user one connects to server A through a WebSocket or another persistent TLS connection.**  
     Hãy xét một phòng chat, trong đó user 1 kết nối với server A qua WebSocket hoặc một persistent TLS connection khác.

213. **User one needs to message user three, who is connected to server C.**  
     User 1 cần gửi tin nhắn cho user 3, người đang kết nối với server C.

214. **The challenge is how server A learns that user three is on server C.**  
     Thách thức là làm sao server A biết user 3 đang ở server C.

215. **One well-known solution is a consistent hash ring that always assigns user three to server C.**  
     Một giải pháp quen thuộc là consistent hash ring, luôn phân user 3 cho server C.

216. **Server A can then derive that assignment and send the message directly.**  
     Khi đó, server A có thể suy ra mapping này và gửi tin nhắn trực tiếp.

217. **Consistent hash rings introduce additional operational problems.**  
     Consistent hash ring kéo theo các vấn đề vận hành bổ sung.

218. **Balancing traffic between servers is harder, and scaling servers up or down requires careful orchestration.**  
     Việc cân bằng traffic giữa các server khó hơn, còn scale up hoặc scale down đòi hỏi orchestration cẩn thận.

219. **That orchestration often uses a service such as ZooKeeper.**  
     Quá trình orchestration đó thường dùng một dịch vụ như ZooKeeper.

220. **Redis offers Pub/Sub as another option.**  
     Redis cung cấp Pub/Sub như một lựa chọn khác.

221. **Servers connect to Redis and subscribe to topics for the users they currently host.**  
     Các server kết nối đến Redis và subscribe những topic tương ứng với user mà chúng đang phục vụ.

222. **If user one connects to server A, server A subscribes to the topic for user one.**  
     Nếu user 1 kết nối với server A, server A subscribe topic của user 1.

223. **Server C does the same for user three.**  
     Server C cũng làm tương tự với user 3.

224. **To deliver a message to user three, server A publishes it to user three's topic.**  
     Để gửi tin nhắn cho user 3, server A publish tin nhắn lên topic của user 3.

225. **Redis Pub/Sub provides at-most-once delivery.**  
     Redis Pub/Sub cung cấp cơ chế delivery at-most-once.

226. **The message may reach the user, or it may be lost.**  
     Tin nhắn có thể đến được user hoặc có thể bị mất.

227. **Despite that reliability limitation, this behavior is surprisingly useful.**  
     Dù có giới hạn về độ tin cậy, hành vi này vẫn hữu ích hơn bạn có thể nghĩ.

228. **If you must guarantee eventual delivery, you need a different mechanism.**  
     Nếu phải đảm bảo tin nhắn cuối cùng chắc chắn được giao, bạn cần một cơ chế khác.

229. **Redis Pub/Sub is very fast because one server mainly forwards messages between services.**  
     Redis Pub/Sub rất nhanh vì một server chủ yếu chỉ chuyển tiếp message giữa các service.

230. **This design can therefore scale well for suitable workloads.**  
     Vì vậy, thiết kế này có thể scale tốt với workload phù hợp.

231. **Users one and three can switch hosts, while Redis Pub/Sub acts as the registry of their current connections.**  
     User 1 và user 3 có thể chuyển host, còn Redis Pub/Sub đóng vai trò registry cho các connection hiện tại của họ.

232. **This dynamic placement is harder to achieve with a consistent hash ring.**  
     Việc phân bổ động như vậy khó thực hiện hơn với consistent hash ring.

233. **If server A fails, user three can move to server B quickly.**  
     Nếu server A gặp lỗi, user 3 có thể nhanh chóng chuyển sang server B.

234. **Server B subscribes to that user's topic, and messages may temporarily go to both servers before reaching the new connection.**  
     Server B subscribe topic của user đó, và trong một khoảng ngắn, message có thể được gửi đến cả hai server trước khi tới connection mới.

235. **There are additional considerations, which the WhatsApp solution on the Hello Interview site discusses in more depth.**  
     Vẫn còn những điểm cần cân nhắc khác; lời giải WhatsApp trên trang Hello Interview phân tích chúng chi tiết hơn.

236. **Questions about those trade-offs are welcome in the comments.**  
     Bạn có thể đặt câu hỏi về các trade-off đó trong phần bình luận.

## 11. Tổng kết

237. **Thank you for listening to this Redis deep dive.**  
     Cảm ơn bạn đã theo dõi bài phân tích chuyên sâu về Redis.

238. **Redis is useful in many situations, including geospatial indexes, leaderboards, and distributed locks.**  
     Redis hữu ích trong nhiều tình huống, bao gồm geospatial index, leaderboard và distributed lock.

239. **It probably has a place in your system designs.**  
     Redis nhiều khả năng sẽ có chỗ đứng trong các thiết kế hệ thống của bạn.

240. **I hope this presentation has shown that Redis internals are not overly complicated.**  
     Tôi hy vọng bài trình bày này đã cho thấy phần internals của Redis không quá phức tạp.

241. **Once you understand those internals, you can reason about the issues you may encounter in production.**  
     Khi hiểu các internals đó, bạn có thể suy luận về những vấn đề có thể gặp trong production.

242. **That concludes our Redis deep dive.**  
     Bài phân tích chuyên sâu về Redis kết thúc tại đây.

243. **We would love to receive your feedback, questions, and follow-ups in the comments.**  
     Chúng tôi rất mong nhận được phản hồi, câu hỏi và nội dung thảo luận tiếp theo trong phần bình luận.

244. **If you want to learn more, our written Redis deep dive is linked in the description below.**  
     Nếu muốn tìm hiểu thêm, bạn có thể xem bài viết chuyên sâu về Redis trong phần mô tả bên dưới.

245. **We look forward to making more sessions like this if you find them useful.**  
     Chúng tôi mong được thực hiện thêm những phiên như thế này nếu bạn thấy chúng hữu ích.

246. **Let us know what you would like to see next.**  
     Hãy cho chúng tôi biết bạn muốn xem chủ đề nào tiếp theo.

247. **Thanks, I am Stefan. Have a great day.**  
     Cảm ơn bạn, tôi là Stefan. Chúc bạn một ngày tốt lành.
