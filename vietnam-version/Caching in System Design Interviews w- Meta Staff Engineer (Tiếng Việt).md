# Caching trong phỏng vấn System Design — Meta Staff Engineer

> Bản dịch theo từng câu/cụm. Transcript được chuẩn hóa nhẹ để sửa các lỗi nhận dạng giọng nói và trình bày đúng thuật ngữ kỹ thuật như `cache hit`, `cache miss`, `cache-aside`, `write-through`, `write-behind`, `read-through`, `LRU`, `LFU`, `TTL`, `cache stampede` và `hot key`.

## 1. Giới thiệu

1. **Hey everyone, welcome back to the channel.**  
   Chào mọi người, chào mừng các bạn quay lại kênh.

2. **For those of you who are new, I'm Evan.**  
   Với những bạn mới đến, tôi là Evan.

3. **I'm a former Meta Staff Engineer and the current co-founder of HelloInterview.com.**  
   Tôi từng là Staff Engineer tại Meta và hiện là đồng sáng lập của HelloInterview.com.

4. **If you're preparing for software engineering interviews, head over to Hello Interview.**  
   Nếu đang chuẩn bị cho phỏng vấn software engineer, bạn có thể truy cập Hello Interview.

5. **We have everything you need, and the overwhelming majority of it is free.**  
   Chúng tôi có gần như mọi tài nguyên bạn cần và phần lớn đều miễn phí.

6. **In this video, we're going to cover the basics of caching, specifically in the context of system design interviews.**  
   Trong video này, chúng ta sẽ tìm hiểu kiến thức nền tảng về caching, cụ thể trong bối cảnh phỏng vấn System Design.

7. **We'll look at where caching fits into a system.**  
   Chúng ta sẽ xem cache nên nằm ở đâu trong hệ thống.

8. **We'll discuss the most common caching architectures and the typical eviction policies you should understand.**  
   Chúng ta sẽ tìm hiểu các kiến trúc caching phổ biến nhất và những eviction policy cần nắm vững.

9. **We'll also talk about the kinds of issues that appear when you introduce caching.**  
   Chúng ta cũng sẽ nói về những vấn đề phát sinh khi đưa cache vào hệ thống.

10. **These include consistency, cache stampedes, and hot keys—the topics interviewers love to explore and that you should be prepared for.**  
    Đó là consistency, cache stampede và hot key—những chủ đề interviewer rất thích đào sâu và bạn cần chuẩn bị kỹ.

11. **Finally, we'll discuss how to talk about caching in an interview, when to bring it up, and how deeply you should go.**  
    Cuối cùng, chúng ta sẽ xem cách trình bày caching trong phỏng vấn, khi nào nên đề xuất và nên phân tích sâu đến mức nào.

12. **We'll also cover what interviewers are usually looking for.**  
    Chúng ta cũng sẽ tìm hiểu interviewer thường mong đợi điều gì.

13. **This should be fun.**  
    Nội dung này sẽ khá thú vị.

14. **Without further ado, let's get started.**  
    Không dài dòng thêm nữa, chúng ta bắt đầu nhé.

## 2. Cache là gì và tại sao cache nhanh?

15. **Chances are you already have a decent idea of what caching is.**  
    Có lẽ bạn đã có khái niệm tương đối rõ về caching.

16. **But let's quickly start from the basics to make sure everyone is on the same page.**  
    Tuy nhiên, hãy bắt đầu nhanh từ kiến thức cơ bản để mọi người có chung cách hiểu.

17. **A cache is simply temporary storage that keeps recently used data close at hand so you can fetch it faster the next time.**  
    Cache đơn giản là vùng lưu trữ tạm thời, giữ dữ liệu vừa được sử dụng ở gần nơi xử lý để lần truy cập tiếp theo nhanh hơn.

18. **To see why this matters, let's look at an example.**  
    Để hiểu vì sao điều này quan trọng, hãy xem một ví dụ.

19. **Consider the speed difference between where data usually lives in a database and where it can live in a cache.**  
    Hãy so sánh tốc độ giữa nơi dữ liệu thường được lưu trong database và nơi nó có thể được lưu trong cache.

20. **Accessing data from disk, such as an SSD used by a database, takes about one millisecond on average.**  
    Truy cập dữ liệu từ disk, chẳng hạn SSD mà database sử dụng, mất trung bình khoảng một mili giây.

21. **Accessing data from memory, or RAM, takes about 100 nanoseconds.**  
    Truy cập dữ liệu từ memory, tức RAM, mất khoảng 100 nano giây.

22. **That is roughly 10,000 times faster.**  
    Tốc độ này nhanh hơn khoảng 10.000 lần.

23. **That gap adds up quickly when you're serving thousands of requests per second.**  
    Khoảng cách đó tạo ra khác biệt rất lớn khi hệ thống phục vụ hàng nghìn request mỗi giây.

24. **Caching takes advantage of this large difference.**  
    Caching tận dụng chính sự chênh lệch lớn này.

25. **It keeps copies of frequently used data in a faster layer—often memory, but not always.**  
    Cache giữ bản sao của dữ liệu thường xuyên được sử dụng trong một tầng truy cập nhanh hơn—thường là memory, nhưng không phải lúc nào cũng vậy.

26. **We'll discuss other cache locations later.**  
    Chúng ta sẽ nói về các vị trí cache khác ở phần sau.

27. **This means the system doesn't have to reach back to the slower source every time.**  
    Nhờ đó, hệ thống không phải quay lại nguồn dữ liệu chậm hơn ở mọi request.

28. **That's the basic idea.**  
    Đó là ý tưởng cơ bản.

29. **Caching trades some storage and system complexity for speed.**  
    Caching đánh đổi thêm một phần dung lượng lưu trữ và độ phức tạp hệ thống để lấy tốc độ.

30. **The next question is: where should you cache your data?**  
    Câu hỏi tiếp theo là: nên cache dữ liệu ở đâu?

31. **Caching can live at several layers in your system, each with its own trade-offs.**  
    Cache có thể nằm ở nhiều tầng trong hệ thống và mỗi vị trí đều có trade-off riêng.

## 3. External cache

32. **The first option, and by far the most common in system design interviews, is called external caching.**  
    Lựa chọn đầu tiên, cũng là lựa chọn phổ biến nhất trong phỏng vấn System Design, được gọi là external caching.

33. **This is where you introduce a dedicated caching service such as Redis or Memcached.**  
    Với cách này, bạn đưa vào một caching service chuyên dụng như Redis hoặc Memcached.

34. **It runs on its own server, manages its own memory, and is completely separate from your application and database.**  
    Cache chạy trên server riêng, tự quản lý memory và hoàn toàn tách biệt khỏi application cũng như database.

35. **It becomes a separate component in the system.**  
    Nó trở thành một component riêng trong hệ thống.

36. **When the application needs data, it checks the cache first.**  
    Khi application cần dữ liệu, nó kiểm tra cache trước.

37. **If the data is found, that's a cache hit, and the cache returns the data almost immediately.**  
    Nếu tìm thấy dữ liệu, đó là cache hit và cache trả dữ liệu gần như ngay lập tức.

38. **If the data isn't there, that's a cache miss.**  
    Nếu dữ liệu không có trong cache, đó là cache miss.

39. **The application falls back to the database, fetches the data, stores a copy in the cache, and returns the result to the client.**  
    Application quay về đọc database, lấy dữ liệu, lưu một bản sao vào cache rồi trả kết quả cho client.

40. **In a scaled system, you may have multiple application servers.**  
    Trong một hệ thống đã scale, bạn có thể có nhiều application server.

41. **All of those servers can share the same external cache.**  
    Tất cả application server có thể dùng chung một external cache.

42. **Once one server fetches and caches the data, every other server can reuse it instead of querying the database separately.**  
    Khi một server đã lấy và cache dữ liệu, các server khác có thể tái sử dụng dữ liệu đó thay vì truy vấn database riêng rẽ.

43. **The external cache provides a global view shared by all application servers.**  
    External cache cung cấp một vùng dữ liệu dùng chung cho toàn bộ application server.

## 4. In-process cache

44. **The second option is called in-process caching.**  
    Lựa chọn thứ hai được gọi là in-process caching.

45. **It lets you avoid the complexity of adding a separate system such as Redis.**  
    Nó giúp bạn tránh độ phức tạp của việc bổ sung một hệ thống riêng như Redis.

46. **To be honest, this approach is often overlooked.**  
    Thành thật mà nói, cách tiếp cận này thường bị bỏ qua.

47. **Outside the interview context, it is probably overlooked more than it should be, even though it can be very effective.**  
    Ngoài bối cảnh phỏng vấn, nó có lẽ bị xem nhẹ nhiều hơn mức hợp lý dù có thể mang lại hiệu quả rất cao.

48. **Modern application servers often run on large machines with plenty of memory.**  
    Application server hiện đại thường chạy trên những máy có cấu hình lớn và nhiều memory.

49. **You can use some of that memory to cache data directly inside the application process.**  
    Bạn có thể dùng một phần memory đó để cache dữ liệu ngay bên trong process của application.

50. **This is by far the fastest kind of caching.**  
    Đây là hình thức caching nhanh nhất.

51. **You no longer need an expensive network hop to reach an external cache.**  
    Hệ thống không còn phải thực hiện network hop tốn chi phí để truy cập external cache.

52. **The data is already in the same memory space as the application.**  
    Dữ liệu đã nằm ngay trong cùng memory space với application.

53. **It is already available exactly where the application needs it.**  
    Dữ liệu đã có sẵn ngay tại nơi application cần sử dụng.

54. **Of course, this comes with trade-offs.**  
    Tất nhiên, cách này cũng có trade-off.

55. **Unlike an external cache, each application server has its own in-process memory.**  
    Khác với external cache, mỗi application server có vùng in-process memory riêng.

56. **If one server caches a value, the other servers cannot see it.**  
    Nếu một server cache một giá trị, các server khác sẽ không nhìn thấy giá trị đó.

57. **This can lead to inconsistency or wasted memory if you're not careful.**  
    Nếu không cẩn thận, điều này có thể dẫn đến dữ liệu không nhất quán hoặc lãng phí memory.

58. **In a system design interview, you probably don't need to mention in-process caching unless you're discussing a low-level optimization or a use case requiring ultra-low latency.**  
    Trong phỏng vấn System Design, bạn thường không cần đề cập in-process caching trừ khi đang phân tích tối ưu low-level hoặc use case yêu cầu latency cực thấp.

59. **For example, it can make sense for configuration data or small lookup tables that every request depends on.**  
    Ví dụ, cách này phù hợp với configuration data hoặc các lookup table nhỏ mà mọi request đều cần dùng.

60. **But external caching should remain your default choice.**  
    Tuy nhiên, external caching vẫn nên là lựa chọn mặc định.

## 5. CDN

61. **Next, we have CDNs, or Content Delivery Networks.**  
    Tiếp theo là CDN, viết tắt của Content Delivery Network.

62. **A CDN is a geographically distributed network of servers that caches content closer to your users.**  
    CDN là mạng lưới server phân bố theo vị trí địa lý, dùng để cache content gần user hơn.

63. **That may sound fancier than it really is.**  
    Khái niệm này nghe có vẻ phức tạp hơn thực tế.

64. **You're simply placing servers around the world so they're close to the people who need them.**  
    Về cơ bản, bạn đặt server ở nhiều nơi trên thế giới để chúng ở gần người dùng cần truy cập.

65. **Here, we're not optimizing the speed difference between memory and disk.**  
    Ở đây, chúng ta không tối ưu sự chênh lệch tốc độ giữa memory và disk.

66. **Instead, we're optimizing network latency.**  
    Thay vào đó, chúng ta tối ưu network latency.

67. **Without a CDN, every request has to travel all the way to your origin server.**  
    Nếu không có CDN, mọi request đều phải đi đến tận origin server.

68. **Suppose your origin—such as S3 or another blob store—is located in Virginia while the user is in Australia.**  
    Giả sử origin của bạn—chẳng hạn S3 hoặc một blob store khác—đặt tại Virginia, còn user ở Australia.

69. **That round trip could take 300 to 350 milliseconds.**  
    Một vòng request-response như vậy có thể mất từ 300 đến 350 mili giây.

70. **That's huge, especially compared with disk access of roughly one millisecond.**  
    Đây là độ trễ rất lớn, đặc biệt khi so với thời gian truy cập disk khoảng một mili giây.

71. **With a CDN, the same request may reach an edge server only a few miles away.**  
    Với CDN, cùng request đó có thể được xử lý bởi một edge server chỉ cách user vài kilomet.

72. **The round trip may then take only 20 to 40 milliseconds, which is a major improvement.**  
    Khi đó, thời gian round trip có thể chỉ còn 20 đến 40 mili giây—một cải thiện rất lớn.

73. **When a user requests an image, the request goes to the nearest CDN edge server.**  
    Khi user yêu cầu một image, request được gửi đến CDN edge server gần nhất.

74. **If the image is already cached there, it is returned immediately.**  
    Nếu image đã được cache tại đó, nó sẽ được trả về ngay lập tức.

75. **That's the happy path: a cache hit.**  
    Đây là happy path: cache hit.

76. **If the image is missing, the CDN experiences a cache miss.**  
    Nếu image chưa có, CDN gặp cache miss.

77. **The CDN fetches the media from the origin server, such as S3 or another blob store.**  
    CDN lấy media từ origin server, chẳng hạn S3 hoặc một blob store khác.

78. **The origin returns the content to the CDN.**  
    Origin trả content về CDN.

79. **The CDN caches it for future requests and returns it to the client.**  
    CDN lưu content vào cache cho các request sau rồi trả nó về client.

80. **Modern CDNs can do much more than cache static media, even though that is what they're best known for.**  
    CDN hiện đại có thể làm nhiều việc hơn ngoài cache static media, dù đây là use case nổi tiếng nhất.

81. **They can cache public API responses and HTML pages, and even run edge logic to personalize content.**  
    Chúng có thể cache public API response, HTML page và thậm chí chạy edge logic để cá nhân hóa content.

82. **For a system design interview, the most common and impactful CDN use case to mention is media delivery.**  
    Trong phỏng vấn System Design, use case CDN phổ biến và có tác động lớn nhất nên đề cập là phân phối media.

83. **That includes images, videos, static assets, and files that need to load quickly around the world.**  
    Nhóm này gồm image, video, static asset và các file cần được tải nhanh trên toàn cầu.

84. **If you have global users who regularly access media, a CDN is probably a great fit.**  
    Nếu hệ thống có user toàn cầu thường xuyên truy cập media, CDN rất có thể là lựa chọn phù hợp.

## 6. Client-side cache

85. **Lastly, we have client-side caching.**  
    Cuối cùng là client-side caching.

86. **This stores data directly on the user's device, either in the browser or the application, avoiding unnecessary network requests.**  
    Cách này lưu dữ liệu trực tiếp trên thiết bị của user, trong browser hoặc application, nhờ đó tránh các network request không cần thiết.

87. **In web applications, this may be the HTTP cache or browser local storage.**  
    Trong web application, đó có thể là HTTP cache hoặc local storage của browser.

88. **In mobile applications, the data may be kept in memory or written to local storage on the device.**  
    Trong mobile application, dữ liệu có thể được giữ trong memory hoặc ghi xuống local storage trên thiết bị.

89. **This is very fast because the data never leaves the device.**  
    Cách này rất nhanh vì dữ liệu không cần rời khỏi thiết bị.

90. **The downside is that you have less control over the cached data.**  
    Nhược điểm là phía server có ít quyền kiểm soát dữ liệu cache hơn.

91. **Data can become stale, and validation and freshness become harder to manage.**  
    Dữ liệu có thể bị stale, đồng thời việc validation và quản lý độ mới của dữ liệu trở nên khó hơn.

92. **Client-side caching appears less often in system design interviews.**  
    Client-side caching ít xuất hiện hơn trong phỏng vấn System Design.

93. **It's usually relevant only when your system needs offline functionality or has client-heavy workloads.**  
    Nó thường chỉ phù hợp khi hệ thống cần hoạt động offline hoặc có workload nặng ở phía client.

94. **One example is a browser reusing images it has already downloaded.**  
    Một ví dụ là browser tái sử dụng những image đã tải trước đó.

95. **Another is an application like Strava caching your running data locally while you're offline, then synchronizing it after you reconnect.**  
    Một ví dụ khác là ứng dụng như Strava cache dữ liệu chạy bộ ngay trên thiết bị khi offline rồi đồng bộ sau khi có kết nối trở lại.

96. **We have a problem breakdown where we implement exactly that.**  
    Chúng tôi có một bài phân tích thiết kế triển khai chính xác cơ chế đó.

97. **For system design interviews, this is the least important caching location to know.**  
    Xét trong phạm vi phỏng vấn System Design, đây là vị trí cache ít quan trọng nhất cần ghi nhớ.

## 7. Công cụ luyện tập của Hello Interview

98. **Before we continue, let me briefly tell you about Guided Practice, the most popular feature on HelloInterview.com.**  
    Trước khi tiếp tục, tôi muốn giới thiệu nhanh Guided Practice, tính năng phổ biến nhất trên HelloInterview.com.

99. **It's an interactive tool that lets you practice system design interviews step by step using the Hello Interview delivery framework.**  
    Đây là công cụ tương tác giúp bạn luyện phỏng vấn System Design từng bước theo framework trình bày của Hello Interview.

100. **You work through non-functional requirements, core entities, API routes, high-level design, and deep dives while drawing on a whiteboard and narrating your answer.**  
     Bạn lần lượt xử lý non-functional requirement, core entity, API route, high-level design và deep dive, đồng thời vẽ trên whiteboard và thuyết minh câu trả lời.

101. **Along the way, you receive real-time feedback on what you're doing well and where you can improve.**  
     Trong quá trình đó, bạn nhận feedback theo thời gian thực về những điểm đã làm tốt và những phần cần cải thiện.

102. **That feedback comes from a model that Stefan and I have spent hundreds of hours tuning.**  
     Feedback được tạo bởi một model mà Stefan và tôi đã dành hàng trăm giờ để tinh chỉnh.

103. **The library now contains 25 of the most common system design interview questions, and we're constantly adding more.**  
     Thư viện hiện có 25 câu hỏi phỏng vấn System Design phổ biến nhất và chúng tôi vẫn liên tục bổ sung.

104. **Candidates absolutely love this feature.**  
     Các ứng viên thực sự rất yêu thích tính năng này.

105. **I think you will too.**  
     Tôi nghĩ bạn cũng sẽ thích nó.

106. **Check it out at HelloInterview.com.**  
     Bạn có thể trải nghiệm tại HelloInterview.com.

107. **The link is in the description.**  
     Đường dẫn nằm trong phần mô tả.

## 8. Cache-aside

108. **Now that we've covered where data can be cached, let's discuss cache architectures.**  
     Sau khi đã tìm hiểu những vị trí có thể đặt cache, chúng ta sẽ nói về cache architecture.

109. **A cache architecture defines how your application interacts with the cache.**  
     Cache architecture định nghĩa cách application tương tác với cache.

110. **More specifically, it defines the order of reads and writes among the application server, cache, and database.**  
     Cụ thể hơn, nó xác định thứ tự đọc và ghi giữa application server, cache và database.

111. **By far the most common caching pattern—and the one you should default to in an interview—is cache-aside.**  
     Pattern caching phổ biến nhất—và cũng là lựa chọn mặc định trong phỏng vấn—là cache-aside.

112. **With cache-aside, the application checks the cache first.**  
     Với cache-aside, application kiểm tra cache trước.

113. **This is the pattern we described earlier.**  
     Đây chính là pattern chúng ta đã mô tả ở phần trước.

114. **If the data is present, the application returns it—a cache hit.**  
     Nếu dữ liệu tồn tại, application trả nó về—đó là cache hit.

115. **If the data is missing, the application fetches it from the database, stores it in the cache, and returns it to the user.**  
     Nếu dữ liệu không có, application lấy nó từ database, lưu vào cache rồi trả cho user.

116. **Cache-aside is useful because it keeps the cache lean.**  
     Cache-aside hữu ích vì giúp cache luôn gọn nhẹ.

117. **You cache data only when you actually need it.**  
     Bạn chỉ cache dữ liệu khi thực sự cần dùng.

118. **Only values that users have requested enter the cache.**  
     Chỉ những giá trị user từng request mới được đưa vào cache.

119. **If nobody requests a value, it never enters the cache.**  
     Nếu không ai request một giá trị, giá trị đó sẽ không chiếm chỗ trong cache.

120. **The downside is that a cache miss adds latency.**  
     Nhược điểm là cache miss làm tăng latency.

121. **The request must perform the more expensive database read, store the result in the cache, and then return it to the user.**  
     Request phải thực hiện thao tác đọc database tốn chi phí hơn, lưu kết quả vào cache rồi mới trả về user.

122. **If you remember only one caching architecture from this video, remember cache-aside.**  
     Nếu chỉ ghi nhớ một cache architecture từ video này, hãy nhớ cache-aside.

123. **This is the pattern you're most likely to use in an interview.**  
     Đây là pattern bạn có khả năng sử dụng cao nhất trong phỏng vấn.

124. **But it is still important to understand the alternatives.**  
     Tuy nhiên, bạn vẫn nên hiểu các lựa chọn khác.

## 9. Write-through cache

125. **Let's start with write-through caching.**  
     Hãy bắt đầu với write-through caching.

126. **With write-through, the application writes directly to the cache first.**  
     Với write-through, application ghi dữ liệu trực tiếp vào cache trước.

127. **The cache then synchronously writes that data to the database before returning a response to the user.**  
     Sau đó, cache ghi đồng bộ dữ liệu xuống database trước khi trả response cho user.

128. **A write isn't considered complete until both the cache and the database have been updated.**  
     Thao tác ghi chỉ được xem là hoàn tất khi cả cache và database đều đã được cập nhật.

129. **In practice, you need a caching library or framework that supports this write-through behavior.**  
     Trong thực tế, bạn cần caching library hoặc framework hỗ trợ hành vi write-through.

130. **That component must know how to trigger the database write automatically.**  
     Component đó phải biết cách tự động kích hoạt thao tác ghi database.

131. **Tools such as Redis and Memcached don't natively provide this behavior.**  
     Những công cụ như Redis và Memcached không hỗ trợ sẵn cơ chế này.

132. **You can implement the logic yourself in application code by writing to both systems, but that introduces many complications.**  
     Bạn có thể tự triển khai logic trong application code để ghi vào cả hai hệ thống, nhưng cách đó phát sinh nhiều vấn đề phức tạp.

133. **Alternatively, you can use a library such as Spring Cache or Hazelcast to implement write-through automatically.**  
     Một lựa chọn khác là dùng library như Spring Cache hoặc Hazelcast để tự động thực hiện write-through.

134. **The first trade-off is obvious: writes are slower because you must wait for both updates to complete.**  
     Trade-off đầu tiên khá rõ: thao tác ghi chậm hơn vì phải chờ cả hai nơi cập nhật xong.

135. **Write-through can also pollute the cache with data that may never be read again.**  
     Write-through còn có thể làm cache chứa đầy những dữ liệu không bao giờ được đọc lại.

136. **If every write enters the cache, some values may never be accessed, so the cache grows for no useful reason.**  
     Nếu mọi dữ liệu ghi đều được đưa vào cache, một số giá trị có thể không bao giờ được truy cập và làm cache phình to không cần thiết.

137. **That differs from cache-aside, which caches only requested data.**  
     Điều này khác với cache-aside, vốn chỉ cache dữ liệu đã được request.

138. **Write-through also suffers from the dual-write problem.**  
     Write-through còn gặp bài toán dual write.

139. **If the cache update succeeds but the database write fails—or vice versa—the two systems become inconsistent.**  
     Nếu cập nhật cache thành công nhưng ghi database thất bại—hoặc ngược lại—hai hệ thống sẽ rơi vào trạng thái không nhất quán.

140. **You need retry logic, error handling, and other mechanisms to deal with that failure mode.**  
     Bạn cần retry logic, error handling và các cơ chế khác để xử lý dạng lỗi này.

141. **Perfect consistency is extremely difficult to achieve in a distributed system.**  
     Perfect consistency cực kỳ khó đạt được trong distributed system.

142. **So this architecture introduces considerable complexity.**  
     Vì vậy, kiến trúc này làm hệ thống phức tạp hơn đáng kể.

143. **What should you do in a system design interview?**  
     Vậy bạn nên làm gì trong phỏng vấn System Design?

144. **In reality, write-through is much less common than cache-aside because it requires specialized infrastructure and has difficult consistency edge cases.**  
     Trên thực tế, write-through ít phổ biến hơn cache-aside vì yêu cầu hạ tầng chuyên biệt và có nhiều edge case khó về consistency.

145. **You should bring it up only when reads must always return fresh data and the system can tolerate slightly slower writes.**  
     Bạn chỉ nên đề xuất write-through khi thao tác đọc phải luôn trả dữ liệu mới và hệ thống chấp nhận thao tác ghi chậm hơn một chút.

146. **In that situation, write-through may be a good fit.**  
     Trong tình huống đó, write-through có thể là lựa chọn phù hợp.

147. **But before choosing it, make sure cache-aside or a simpler design doesn't already satisfy your use case.**  
     Tuy nhiên, trước khi chọn nó, hãy chắc chắn cache-aside hoặc một thiết kế đơn giản hơn chưa thể đáp ứng use case.

## 10. Write-behind cache

148. **Next is write-behind caching, sometimes called write-back caching.**  
     Tiếp theo là write-behind caching, đôi khi còn gọi là write-back caching.

149. **It is very similar to write-through, except the cache updates the database asynchronously in the background.**  
     Nó rất giống write-through, ngoại trừ việc cache cập nhật database theo cách bất đồng bộ ở background.

150. **The application writes only to the cache, just as it does with write-through.**  
     Application chỉ ghi vào cache, giống bước đầu của write-through.

151. **The cache later flushes the updates to the database, usually in batches.**  
     Sau đó, cache flush các thay đổi xuống database, thường theo từng batch.

152. **This makes writes much faster than write-through.**  
     Cách này làm thao tác ghi nhanh hơn write-through đáng kể.

153. **It solves the synchronous-write latency problem but introduces a new risk.**  
     Nó giải quyết vấn đề latency của thao tác ghi đồng bộ nhưng lại tạo ra rủi ro mới.

154. **If the cache crashes before flushing its updates, data can be lost.**  
     Nếu cache bị crash trước khi flush thay đổi, dữ liệu có thể bị mất.

155. **Use write-behind only when high write throughput matters more than immediate or near-immediate consistency.**  
     Chỉ dùng write-behind khi write throughput cao quan trọng hơn immediate consistency hoặc near-immediate consistency.

156. **Analytics or metrics pipelines are examples where occasional data loss may be acceptable.**  
     Analytics pipeline hoặc metrics pipeline là các ví dụ mà việc thỉnh thoảng mất một ít dữ liệu có thể chấp nhận được.

157. **This pattern is useful to know.**  
     Đây là một pattern hữu ích cần biết.

158. **If you're a caching expert and have a valid use case, you should use it.**  
     Nếu bạn có nhiều kinh nghiệm về caching và có use case phù hợp, bạn hoàn toàn có thể dùng nó.

159. **If you're a beginner, I don't recommend it unless you can strongly justify the choice.**  
     Nếu còn ít kinh nghiệm, tôi không khuyên dùng write-behind trừ khi bạn có thể giải thích lựa chọn một cách thật thuyết phục.

160. **There are other ways to solve these problems.**  
     Có những cách khác để giải quyết các vấn đề vừa nêu.

161. **Introducing write-behind may invite more follow-up questions than you want from the interviewer.**  
     Đề xuất write-behind có thể khiến interviewer đặt nhiều câu hỏi đào sâu hơn mức bạn mong muốn.

162. **My honest recommendation is to avoid it unless you truly need it.**  
     Lời khuyên thật lòng của tôi là tránh dùng pattern này trừ khi thực sự cần thiết.

## 11. Read-through cache

163. **The last architecture we'll discuss is read-through caching.**  
     Kiến trúc cuối cùng chúng ta sẽ tìm hiểu là read-through caching.

164. **It is very similar to cache-aside, except the cache handles the database lookup instead of the application.**  
     Nó rất giống cache-aside, ngoại trừ việc cache tự thực hiện database lookup thay cho application.

165. **With cache-aside, the application reads from the database, updates the cache, and returns the value after a cache miss.**  
     Với cache-aside, khi cache miss, application đọc database, cập nhật cache rồi trả giá trị.

166. **With read-through, the cache itself performs those steps.**  
     Với read-through, chính cache thực hiện các bước đó.

167. **The application first tries to read from the cache.**  
     Application trước tiên cố đọc dữ liệu từ cache.

168. **On a miss, the cache requests the data from the database, stores it, and returns it to the application server.**  
     Khi cache miss, cache yêu cầu dữ liệu từ database, lưu lại rồi trả về application server.

169. **You can think of read-through as cache-aside with the cache acting as a proxy.**  
     Có thể hình dung read-through là cache-aside nhưng cache đóng vai trò proxy.

170. **This is essentially how CDNs work.**  
     Về cơ bản, CDN hoạt động theo cơ chế này.

171. **As we discussed earlier, when a CDN misses, it fetches the content from the origin server, caches the result, and serves it on subsequent requests.**  
     Như đã nói, khi CDN cache miss, nó lấy content từ origin server, cache kết quả và phục vụ các request tiếp theo.

172. **In a system design interview, you usually mention read-through only in the context of CDNs or edge caching.**  
     Trong phỏng vấn System Design, bạn thường chỉ đề cập read-through khi nói về CDN hoặc edge caching.

173. **For application-level caching, cache-aside remains the best default because it doesn't require a special framework or caching library.**  
     Với application-level caching, cache-aside vẫn là lựa chọn mặc định tốt nhất vì không yêu cầu framework hoặc caching library đặc biệt.

174. **You can use a simple service such as Redis or Memcached without adding a special adapter.**  
     Bạn có thể dùng một service đơn giản như Redis hoặc Memcached mà không cần thêm adapter đặc biệt.

## 12. Ghi nhớ các cache architecture

175. **Let's zoom out and put all four architectures together.**  
     Hãy nhìn tổng thể cả bốn kiến trúc.

176. **We have cache-aside, write-through, write-behind, and read-through.**  
     Chúng ta có cache-aside, write-through, write-behind và read-through.

177. **You may be thinking, “These names are confusing. How am I supposed to remember all of them?”**  
     Có thể bạn đang nghĩ: “Những cái tên này thật khó hiểu. Làm sao tôi nhớ hết được?”

178. **I have good news: you don't have to.**  
     Tin tốt là bạn không cần phải nhớ hết tên gọi.

179. **Interviewers don't care whether you remember the exact terms.**  
     Interviewer không quan trọng việc bạn có nhớ chính xác thuật ngữ hay không.

180. **What matters is that you can clearly describe the behavior.**  
     Điều quan trọng là bạn có thể mô tả rõ ràng cách cơ chế hoạt động.

181. **If you forget the name “cache-aside,” that's not a problem.**  
     Nếu quên tên “cache-aside”, điều đó không thành vấn đề.

182. **Just say, “I'll check the cache first. If the value isn't there, I'll read it from the database and update the cache.”**  
     Chỉ cần nói: “Tôi sẽ kiểm tra cache trước. Nếu chưa có dữ liệu, tôi sẽ đọc từ database rồi cập nhật cache.”

183. **That is all we're looking for as interviewers.**  
     Với vai trò interviewer, đó là điều chúng tôi muốn nghe.

184. **Showing that you understand how caching works is always better than merely memorizing terminology.**  
     Thể hiện rằng bạn hiểu caching hoạt động thế nào luôn tốt hơn việc chỉ học thuộc thuật ngữ.

185. **Don't overwhelm yourself.**  
     Đừng tự làm bản thân quá tải.

186. **Most importantly, understand cache-aside, be able to describe it, and don't stress over the name.**  
     Quan trọng nhất là hiểu cache-aside, mô tả được cách nó hoạt động và đừng quá căng thẳng về tên gọi.

## 13. Cache eviction policy

187. **Next, let's talk about cache eviction policies.**  
     Tiếp theo, hãy nói về cache eviction policy.

188. **One trade-off of storing data in memory instead of on disk is that memory is limited.**  
     Một trade-off của việc lưu dữ liệu trong memory thay vì disk là dung lượng memory có giới hạn.

189. **You usually can't fit your entire dataset in the cache.**  
     Thông thường, bạn không thể đưa toàn bộ dataset vào cache.

190. **You need a strategy for deciding what to keep and what to remove as new data arrives.**  
     Bạn cần chiến lược quyết định dữ liệu nào được giữ lại và dữ liệu nào bị loại bỏ khi dữ liệu mới được thêm vào.

191. **That is exactly what an eviction policy does.**  
     Đó chính là nhiệm vụ của eviction policy.

192. **It determines which items stay in the cache and which are replaced when the cache fills up.**  
     Policy xác định item nào ở lại và item nào bị thay thế khi cache đầy.

193. **Cache eviction policies are straightforward, so we won't make them more complicated than necessary.**  
     Cache eviction policy khá dễ hiểu, vì vậy chúng ta sẽ không làm phần này phức tạp hơn mức cần thiết.

194. **There are four policies you should know.**  
     Có bốn policy bạn nên biết.

195. **You might use three of them in an interview; the fourth is useful to know because of its simplicity.**  
     Ba policy có thể được dùng trong phỏng vấn; policy còn lại nên biết vì nó rất đơn giản.

196. **The first is Least Recently Used, or LRU.**  
     Đầu tiên là Least Recently Used, viết tắt là LRU.

197. **As the name suggests, LRU evicts items that haven't been accessed recently.**  
     Đúng như tên gọi, LRU loại bỏ các item lâu nhất chưa được truy cập.

198. **In practice, it is often implemented with a linked list or priority queue that tracks access order.**  
     Trong thực tế, LRU thường được triển khai bằng linked list hoặc priority queue để theo dõi thứ tự truy cập.

199. **But you rarely need that implementation detail in a system design interview.**  
     Tuy nhiên, bạn hiếm khi cần trình bày chi tiết triển khai đó trong phỏng vấn System Design.

200. **The internal implementation of an eviction policy is almost always out of scope.**  
     Cách triển khai nội bộ của eviction policy gần như luôn nằm ngoài phạm vi bài System Design.

201. **The second policy is Least Frequently Used, or LFU.**  
     Policy thứ hai là Least Frequently Used, viết tắt là LFU.

202. **The idea is similar, but eviction is based on access frequency rather than recency.**  
     Ý tưởng tương tự LRU, nhưng việc loại bỏ dựa trên tần suất truy cập thay vì thời điểm truy cập gần nhất.

203. **The least frequently accessed items are evicted first, even if they were used recently.**  
     Item có tần suất truy cập thấp nhất bị loại bỏ trước, ngay cả khi nó vừa được truy cập gần đây.

204. **If an item was accessed only once a second ago, it can still be evicted before items that were accessed many times.**  
     Nếu một item chỉ được truy cập một lần cách đây một giây, nó vẫn có thể bị loại bỏ trước những item đã được truy cập nhiều lần.

205. **The third policy is First In, First Out, or FIFO.**  
     Policy thứ ba là First In, First Out, viết tắt là FIFO.

206. **This is the simple one.**  
     Đây là policy đơn giản nhất.

207. **It works exactly as the name suggests.**  
     Nó hoạt động đúng như tên gọi.

208. **The oldest item is removed to make room for the newest item.**  
     Item được thêm vào sớm nhất sẽ bị loại bỏ để nhường chỗ cho item mới nhất.

209. **FIFO is extremely simple and is rarely the right choice in a system design interview.**  
     FIFO cực kỳ đơn giản và hiếm khi là lựa chọn phù hợp trong phỏng vấn System Design.

210. **The final policy is Time to Live, or TTL.**  
     Policy cuối cùng là Time to Live, viết tắt là TTL.

211. **Each cached item has an expiration time.**  
     Mỗi item trong cache có một thời điểm hết hạn.

212. **When that time passes—for example, after five minutes—the cache automatically removes the item.**  
     Khi hết thời gian đó—ví dụ sau năm phút—cache tự động loại bỏ item.

213. **TTL works well for data that can become stale, such as user sessions or API responses.**  
     TTL phù hợp với dữ liệu có thể trở nên stale, chẳng hạn user session hoặc API response.

214. **In system design interviews, LRU is the most common policy and is often the default choice.**  
     Trong phỏng vấn System Design, LRU là policy phổ biến nhất và thường là lựa chọn mặc định.

215. **LFU makes sense when the access pattern is highly skewed, meaning a few items are read far more often than the rest.**  
     LFU phù hợp khi access pattern bị lệch mạnh, nghĩa là một vài item được đọc thường xuyên hơn hẳn phần còn lại.

216. **TTL is very common when freshness matters more than recency or frequency.**  
     TTL rất phổ biến khi độ mới của dữ liệu quan trọng hơn recency hoặc frequency.

## 14. Những vấn đề mới do cache tạo ra

217. **So far, caching sounds straightforward.**  
     Đến đây, caching có vẻ khá đơn giản.

218. **We store data in a faster layer, read from it whenever possible, and everything becomes quicker.**  
     Chúng ta lưu dữ liệu ở một tầng nhanh hơn, đọc từ đó khi có thể và toàn bộ hệ thống trở nên nhanh hơn.

219. **In practice, however, adding a cache introduces a new set of challenges that interviewers love to ask about.**  
     Tuy nhiên, trong thực tế, việc thêm cache tạo ra một nhóm vấn đề mới mà interviewer rất thích đặt câu hỏi.

220. **There's a famous saying that there are only two hard problems in computer science: naming things and cache invalidation.**  
     Có một câu nói nổi tiếng rằng khoa học máy tính chỉ có hai bài toán khó: đặt tên và cache invalidation.

221. **Cache invalidation is on that list for a reason.**  
     Cache invalidation xuất hiện trong danh sách đó là có lý do.

222. **Once you introduce caching, you encounter problems such as uneven load, stale data, and unexpected traffic spikes.**  
     Khi đưa cache vào hệ thống, bạn sẽ gặp các vấn đề như tải không đồng đều, stale data và những đợt tăng traffic bất ngờ.

223. **Let's walk through the most common issues you should be ready to discuss in an interview.**  
     Hãy lần lượt xem các vấn đề phổ biến nhất mà bạn cần sẵn sàng thảo luận trong phỏng vấn.

## 15. Cache stampede và thundering herd

224. **Let's start with a cache stampede, often called a thundering herd.**  
     Hãy bắt đầu với cache stampede, thường còn được gọi là thundering herd.

225. **This happens when a popular cache entry expires because of its TTL.**  
     Hiện tượng này xảy ra khi một cache entry phổ biến hết hạn theo TTL.

226. **A flood of requests then tries to rebuild the same cache entry at the same time.**  
     Ngay sau đó, một lượng lớn request đồng thời cố gắng tạo lại cùng cache entry.

227. **Even if that window lasts only one second, every cache miss may hit the database, turning one query into thousands or millions and overwhelming the database.**  
     Dù khoảng thời gian này chỉ kéo dài một giây, mọi cache miss đều có thể đánh vào database, biến một query thành hàng nghìn hoặc hàng triệu query và làm database quá tải.

228. **Consider a concrete example.**  
     Hãy xem một ví dụ cụ thể.

229. **Imagine a website that caches its home feed with a TTL of 60 seconds.**  
     Hãy hình dung một website cache home feed với TTL 60 giây.

230. **You don't want to cache it too long because you don't want the feed to become too stale.**  
     Bạn không muốn cache quá lâu vì không muốn feed trở nên quá stale.

231. **So you choose a 60-second TTL.**  
     Vì vậy, bạn chọn TTL 60 giây.

232. **The system receives 100,000 requests per second.**  
     Hệ thống nhận 100.000 request mỗi giây.

233. **All 100,000 requests need the home feed, so they hit the cache and everything works well.**  
     Cả 100.000 request đều cần home feed, vì vậy chúng đọc cache và mọi thứ hoạt động tốt.

234. **After 60 seconds, the cache entry expires.**  
     Sau 60 giây, cache entry hết hạn.

235. **With cache-aside, the next request must read the feed from the database and update the cache.**  
     Với cache-aside, request tiếp theo phải đọc feed từ database rồi cập nhật cache.

236. **But in that moment, 100,000 requests reach the cache, all miss, and all attempt to query the database.**  
     Nhưng đúng thời điểm đó, 100.000 request cùng truy cập cache, cùng cache miss và cùng cố truy vấn database.

237. **They can overwhelm the database, take it down, and trigger cascading failures.**  
     Chúng có thể làm database quá tải, khiến database ngừng hoạt động và tạo ra cascading failure.

238. **There are two common ways to prevent this.**  
     Có hai cách phổ biến để ngăn vấn đề này.

239. **The first is request coalescing, also called single flight.**  
     Cách thứ nhất là request coalescing, còn gọi là single flight.

240. **Those are fancy names, but the idea is simple.**  
     Tên gọi nghe có vẻ phức tạp nhưng ý tưởng rất đơn giản.

241. **When multiple requests try to rebuild the same cache key, only the first request should perform the work.**  
     Khi nhiều request cùng cố rebuild một cache key, chỉ request đầu tiên được thực hiện công việc.

242. **The remaining requests wait for that result and then read it from the cache.**  
     Các request còn lại chờ kết quả rồi đọc dữ liệu từ cache.

243. **That is one of the most common ways to handle a cache stampede.**  
     Đây là một trong những cách phổ biến nhất để xử lý cache stampede.

244. **The second approach, which is probably equally common, is cache warming.**  
     Cách thứ hai, có lẽ cũng phổ biến tương đương, là cache warming.

245. **Instead of waiting for a popular key to expire, you proactively refresh it shortly before expiration.**  
     Thay vì chờ một key phổ biến hết hạn, bạn chủ động refresh nó ngay trước thời điểm hết hạn.

246. **For a 60-second TTL, you could refresh the feed at the 55-second mark and give it another 60 seconds.**  
     Với TTL 60 giây, bạn có thể refresh feed ở giây thứ 55 và cấp cho nó thêm 60 giây mới.

247. **By refreshing it every 55 seconds, the value remains fresh but never actually expires and triggers a thundering herd.**  
     Bằng cách refresh sau mỗi 55 giây, giá trị vẫn đủ mới nhưng không thực sự hết hạn để gây ra thundering herd.

## 16. Cache consistency và stale data

248. **Next is cache consistency.**  
     Vấn đề tiếp theo là cache consistency.

249. **This is probably the most common issue interviewers ask about when caching comes up.**  
     Đây có lẽ là vấn đề interviewer hỏi nhiều nhất khi bài thiết kế sử dụng cache.

250. **It occurs when the cache and database return different values for the same data.**  
     Vấn đề xảy ra khi cache và database trả về các giá trị khác nhau cho cùng một dữ liệu.

251. **This is very easy to encounter.**  
     Tình huống này rất dễ xuất hiện.

252. **Most systems read from the cache but write to the database.**  
     Phần lớn hệ thống đọc từ cache nhưng ghi vào database.

253. **Depending on your invalidation policy, that creates a window in which the cache contains stale data.**  
     Tùy vào invalidation policy, cách làm đó tạo ra một khoảng thời gian mà cache chứa stale data.

254. **Let's use a concrete example.**  
     Hãy xem một ví dụ cụ thể.

255. **Imagine a social network where a user updates their profile picture.**  
     Hãy hình dung một mạng xã hội nơi user cập nhật profile picture.

256. **The new image is written to the database, but the old image remains in the cache.**  
     Image mới được ghi vào database nhưng image cũ vẫn còn trong cache.

257. **Other users continue reading the old profile image from the cache.**  
     Những user khác tiếp tục đọc profile image cũ từ cache.

258. **The presenter briefly corrects the image labels in the diagram.**  
     Người trình bày tạm dừng để sửa lại nhãn image bị copy nhầm trên sơ đồ.

259. **The important point is that users receive `image1`, the old value, even though the database has already been updated to `image2`.**  
     Điểm quan trọng là user vẫn nhận `image1`, tức giá trị cũ, dù database đã được cập nhật thành `image2`.

260. **They continue reading the old value until the cache entry is evicted or invalidated.**  
     Họ tiếp tục đọc giá trị cũ cho đến khi cache entry bị evict hoặc invalidate.

261. **There is no perfect fix for this problem.**  
     Không có giải pháp hoàn hảo cho vấn đề này.

262. **The right decision depends on how fresh your data needs to be, which varies by use case.**  
     Quyết định phù hợp phụ thuộc vào yêu cầu độ mới của dữ liệu và thay đổi theo từng use case.

263. **However, there are several common strategies you can discuss if the interviewer asks.**  
     Tuy vậy, có một số chiến lược phổ biến bạn có thể trình bày khi interviewer đặt câu hỏi.

264. **The first strategy is invalidate-on-write.**  
     Chiến lược đầu tiên là invalidate-on-write.

265. **If consistency is important, after updating the profile picture in the database, you proactively delete the corresponding cache key.**  
     Nếu consistency quan trọng, sau khi cập nhật profile picture trong database, bạn chủ động xóa cache key tương ứng.

266. **The next read gets a cache miss, fetches the latest value from the database, and repopulates the cache.**  
     Lần đọc tiếp theo gặp cache miss, lấy giá trị mới nhất từ database rồi ghi lại vào cache.

267. **For the most part, this ensures that reads return the latest data.**  
     Trong phần lớn trường hợp, cách này giúp thao tác đọc trả về dữ liệu mới nhất.

268. **Another strategy is to use a short TTL.**  
     Một chiến lược khác là dùng TTL ngắn.

269. **If some staleness is acceptable, you can keep the cache entry but give it a short expiration time.**  
     Nếu chấp nhận dữ liệu stale trong thời gian ngắn, bạn có thể giữ cache entry nhưng đặt thời gian hết hạn ngắn.

270. **For the news feed example, a 60-second TTL means the stale entry disappears after one minute and the system then fetches a new value.**  
     Với ví dụ news feed, TTL 60 giây nghĩa là entry cũ biến mất sau một phút và hệ thống sẽ lấy giá trị mới.

271. **That may be acceptable for data that changes frequently.**  
     Điều này có thể chấp nhận được đối với dữ liệu thay đổi thường xuyên.

272. **Alternatively, you may decide that eventual consistency is sufficient.**  
     Một lựa chọn khác là chấp nhận eventual consistency.

273. **That is completely valid for feeds, analytics, metrics, and other cases where brief delays are acceptable.**  
     Cách này hoàn toàn hợp lệ với feed, analytics, metrics và các trường hợp chấp nhận độ trễ ngắn.

274. **For the profile example, you might choose a five-minute TTL for cached profile data.**  
     Với ví dụ profile, bạn có thể chọn TTL năm phút cho profile data được cache.

275. **Some users may see the old profile image for five minutes, and that may be an acceptable trade-off.**  
     Một số user có thể thấy profile image cũ trong năm phút và đó có thể là trade-off chấp nhận được.

276. **Seeing an old profile image briefly is not a critical failure.**  
     Việc nhìn thấy profile image cũ trong thời gian ngắn không phải lỗi nghiêm trọng.

277. **That is a reasonable design decision if you can justify it from the system's requirements.**  
     Đây là quyết định thiết kế hợp lý nếu bạn có thể justify dựa trên requirement của hệ thống.

## 17. Hot key

278. **Another common issue is the hot-key problem.**  
     Một vấn đề phổ biến khác là hot key.

279. **A hot key is a cache entry that receives far more traffic than every other entry.**  
     Hot key là một cache entry nhận lượng traffic lớn hơn hẳn các entry khác.

280. **Even if the overall cache hit rate is excellent and the cache works as designed, one key can still become a major bottleneck.**  
     Ngay cả khi cache hit rate tổng thể rất tốt và cache hoạt động đúng thiết kế, một key vẫn có thể trở thành bottleneck lớn.

281. **Imagine you're building Twitter/X and everyone is viewing Taylor Swift's profile.**  
     Hãy hình dung bạn đang xây dựng Twitter/X và mọi người đều xem profile của Taylor Swift.

282. **The cache key for her user data may receive millions of requests per second.**  
     Cache key chứa user data của cô ấy có thể nhận hàng triệu request mỗi giây.

283. **That one key can overload a single Redis node or shard even though the cache is otherwise operating normally.**  
     Chỉ một key đó có thể làm quá tải một Redis node hoặc shard, dù toàn bộ cache vẫn đang hoạt động đúng như dự kiến.

284. **This isn't a problem unique to caching.**  
     Vấn đề này không chỉ xảy ra với cache.

285. **Databases can have hot rows or hot partitions as well.**  
     Database cũng có thể gặp hot row hoặc hot partition.

286. **But hot keys are a common follow-up topic once you introduce caching, especially when the cache is intended to scale reads.**  
     Tuy nhiên, hot key là chủ đề follow-up phổ biến khi bạn đề xuất caching, đặc biệt nếu cache được dùng để scale thao tác đọc.

287. **Caching increases overall read throughput because you're reading from memory instead of disk.**  
     Caching tăng read throughput tổng thể vì dữ liệu được đọc từ memory thay vì disk.

288. **But it doesn't fully solve the problem when one value is overwhelmingly popular.**  
     Nhưng nó không giải quyết hoàn toàn vấn đề khi một giá trị có mức độ phổ biến áp đảo.

289. **There are several ways to address this.**  
     Có một vài cách để xử lý tình huống này.

290. **The first and most common solution is to replicate hot keys.**  
     Giải pháp đầu tiên và phổ biến nhất là replicate hot key.

291. **For example, you can store Taylor Swift's profile on every shard or cache instance in the cluster.**  
     Ví dụ, bạn có thể lưu profile của Taylor Swift trên mọi shard hoặc cache instance trong cluster.

292. **If sharding and clustering are unfamiliar, the basic idea is that one cache instance is insufficient, so you add more instances and split the dataset across them.**  
     Nếu chưa quen với sharding và clustering, ý tưởng cơ bản là một cache instance không đủ nên bạn bổ sung nhiều instance rồi chia dataset giữa chúng.

293. **The presenter links a separate video about sharding for more detail.**  
     Người trình bày có gắn một video riêng về sharding để giải thích chi tiết hơn.

294. **Returning to the hot-key solution, replicating the key means placing the Taylor Swift entry on every cache instance.**  
     Quay lại giải pháp hot key, replicate key nghĩa là đặt entry của Taylor Swift trên mọi cache instance.

295. **The application servers can then load-balance requests evenly across all of them.**  
     Application server có thể load balance request đồng đều giữa tất cả các instance.

296. **Instead of all traffic reaching one cache node, requests can go to any replica.**  
     Thay vì toàn bộ traffic đánh vào một cache node, request có thể được phân phối đến bất kỳ replica nào.

297. **Another common solution is to add a local fallback cache.**  
     Một giải pháp phổ biến khác là thêm local fallback cache.

298. **This reuses the in-process caching approach discussed earlier.**  
     Cách này tái sử dụng phương án in-process caching đã nói ở phần trước.

299. **Extremely hot values such as Taylor Swift's profile are stored in the application's local memory.**  
     Những giá trị cực kỳ hot như profile của Taylor Swift được lưu trong local memory của application.

300. **Repeated requests no longer need to reach Redis at all.**  
     Các request lặp lại thậm chí không cần truy cập Redis.

301. **The values are served directly from each application server's local cache.**  
     Giá trị được phục vụ trực tiếp từ local cache của từng application server.

302. **Hot keys are a useful reminder that caching helps scale reads but doesn't make system capacity infinite.**  
     Hot key nhắc chúng ta rằng caching giúp scale thao tác đọc nhưng không biến capacity của hệ thống thành vô hạn.

303. **Interviewers love to probe this limitation, so be prepared.**  
     Interviewer rất thích đào sâu giới hạn này, vì vậy hãy chuẩn bị trước.

## 18. Khi nào nên đề xuất cache trong phỏng vấn?

304. **Let's finish with the topic that is probably most interesting to anyone preparing for a system design interview.**  
     Hãy kết thúc bằng chủ đề có lẽ được những bạn chuẩn bị phỏng vấn System Design quan tâm nhất.

305. **How should you discuss caching in the actual interview?**  
     Bạn nên trình bày caching như thế nào trong buổi phỏng vấn thật?

306. **There are two questions to answer.**  
     Có hai câu hỏi cần trả lời.

307. **First, when should you bring up caching?**  
     Thứ nhất, khi nào bạn nên đề xuất caching?

308. **Second, once you bring it up, how should you introduce and explain it?**  
     Thứ hai, sau khi đề xuất, bạn nên đưa cache vào thiết kế và giải thích nó như thế nào?

309. **The first and most important rule is: don't add a cache merely for the sake of adding a cache.**  
     Quy tắc đầu tiên và quan trọng nhất là: đừng thêm cache chỉ vì bạn cảm thấy thiết kế phải có cache.

310. **I see candidates do this all the time.**  
     Tôi thường xuyên thấy ứng viên mắc lỗi này.

311. **They assume every system needs a cache and add one without proper justification.**  
     Họ cho rằng hệ thống nào cũng cần cache rồi thêm nó vào mà không có justification hợp lý.

312. **Sometimes they're wrong, and even when they're right, the lack of justification is a red flag.**  
     Đôi khi quyết định đó sai; ngay cả khi quyết định đúng, việc thiếu lý do thuyết phục vẫn là một red flag.

313. **You should usually introduce caching when one of four conditions is true.**  
     Thông thường, bạn nên đề xuất caching khi một trong bốn điều kiện sau đúng.

### 18.1. Read-heavy workload

314. **The first condition is a read-heavy workload that is straining the database.**  
     Điều kiện đầu tiên là workload thiên về đọc và đang gây áp lực lên database.

315. **You might say, “We're serving 100 million daily active users, and each user makes 20 requests per day.”**  
     Bạn có thể nói: “Hệ thống phục vụ 100 triệu daily active user và mỗi user gửi 20 request mỗi ngày.”

316. **“That produces two billion reads against the database.”**  
     “Như vậy database phải xử lý hai tỷ lượt đọc.”

317. **The presenter jokingly asks someone to check that quick mental calculation.**  
     Người trình bày đùa rằng cần ai đó kiểm tra lại phép tính nhẩm vừa rồi.

318. **In any case, the read volume is more than the database can handle.**  
     Dù thế nào, read volume vẫn vượt quá khả năng xử lý của database.

319. **Therefore, we place a cache in front of the database to absorb much of the read load.**  
     Vì vậy, chúng ta đặt cache phía trước database để hấp thụ phần lớn read load.

### 18.2. Expensive query

320. **The second condition is an expensive query.**  
     Điều kiện thứ hai là query có chi phí xử lý cao.

321. **Consider a news feed.**  
     Hãy xem ví dụ news feed.

322. **Computing a personalized news feed may require joining posts, followers, likes, and other data across multiple tables.**  
     Việc tính toán personalized news feed có thể cần join post, follower, like và nhiều dữ liệu khác qua nhiều table.

323. **That computation can be very expensive.**  
     Phép tính đó có thể rất tốn tài nguyên.

324. **Instead, we can cache the generated feed with a TTL of around 60 seconds and serve it quickly from Redis.**  
     Thay vào đó, chúng ta có thể cache feed đã được tạo với TTL khoảng 60 giây rồi phục vụ nhanh từ Redis.

### 18.3. Database CPU cao

325. **The third condition is high database CPU utilization.**  
     Điều kiện thứ ba là mức sử dụng CPU của database quá cao.

326. **This probably won't appear directly in an interview because you won't have real production metrics.**  
     Tình huống này có thể không xuất hiện trực tiếp trong phỏng vấn vì bạn không có production metric thực tế.

327. **But in a real system, if the database CPU is reaching its limit, adding a cache in front of it may make sense.**  
     Tuy nhiên, trong hệ thống thực tế, nếu CPU của database gần chạm giới hạn, việc đặt cache phía trước có thể hợp lý.

### 18.4. Latency requirement

328. **The fourth condition is a strict latency requirement, which does commonly appear in interviews.**  
     Điều kiện thứ tư là yêu cầu latency nghiêm ngặt và trường hợp này thường xuất hiện trong phỏng vấn.

329. **For example, your non-functional requirements may specify a 100-millisecond response time for an API endpoint.**  
     Ví dụ, non-functional requirement có thể yêu cầu một API endpoint phải response trong 100 mili giây.

330. **You can argue that the database query will take too long, especially if it is computationally expensive, so the result needs to be cached.**  
     Bạn có thể lập luận rằng database query sẽ mất quá nhiều thời gian, đặc biệt nếu việc tính toán tốn kém, nên kết quả cần được cache.

331. **The overall pattern is simple.**  
     Pattern tổng thể rất đơn giản.

332. **Identify the bottleneck, quantify it with rough numbers, and explain how caching solves it.**  
     Hãy xác định bottleneck, định lượng nó bằng các con số ước tính rồi giải thích cache giải quyết bottleneck đó như thế nào.

## 19. Cách đưa cache vào bài thiết kế

333. **Once you've justified caching, you need to introduce it into the design using the concepts we've discussed.**  
     Sau khi justify caching, bạn cần đưa nó vào thiết kế bằng những khái niệm đã học.

334. **The first step is to identify the bottleneck.**  
     Bước đầu tiên là xác định bottleneck.

335. **That's the step we just discussed.**  
     Đây chính là bước vừa được trình bày ở phần trên.

336. **Next, decide what data to cache.**  
     Tiếp theo, hãy quyết định dữ liệu nào cần được cache.

337. **Of course, not everything should be cached.**  
     Tất nhiên, không phải dữ liệu nào cũng nên đưa vào cache.

338. **Focus on the data causing the bottleneck: data that is read frequently, changes infrequently, or is expensive to fetch or compute.**  
     Hãy tập trung vào dữ liệu gây bottleneck: dữ liệu được đọc thường xuyên, ít thay đổi hoặc tốn nhiều chi phí để lấy hay tính toán.

339. **Those are the values worth caching.**  
     Đó là những giá trị đáng được cache.

340. **Think explicitly about your cache keys.**  
     Hãy xác định rõ cache key.

341. **Be specific about them in the interview.**  
     Hãy trình bày cụ thể về các key đó trong buổi phỏng vấn.

342. **In junior and mid-level interviews, I often hear candidates say, “I'll add a cache here, and it will solve everything.”**  
     Trong phỏng vấn junior và mid-level, tôi thường nghe ứng viên nói: “Tôi sẽ thêm cache ở đây và nó sẽ giải quyết mọi vấn đề.”

343. **My follow-up questions are always: “What are you caching? What is the cache key? What values are stored in the cache?”**  
     Các câu hỏi tiếp theo của tôi luôn là: “Bạn đang cache dữ liệu gì? Cache key là gì? Value nào được lưu trong cache?”

344. **Make sure you answer those questions proactively.**  
     Hãy chủ động trả lời những câu hỏi đó trước khi interviewer phải hỏi.

345. **The next step is to choose the cache architecture.**  
     Bước tiếp theo là chọn cache architecture.

346. **This is where cache-aside, write-through, write-behind, and the other patterns apply.**  
     Đây là lúc áp dụng cache-aside, write-through, write-behind và các pattern khác.

347. **For example, you can say, “I'll use cache-aside for reads.”**  
     Ví dụ, bạn có thể nói: “Tôi sẽ dùng cache-aside cho thao tác đọc.”

348. **“We check Redis first.”**  
     “Hệ thống kiểm tra Redis trước.”

349. **“If the value is present, we return it.”**  
     “Nếu có dữ liệu, hệ thống trả về ngay.”

350. **“If it is missing, we query the database, store the result in Redis, and return it to the user.”**  
     “Nếu chưa có dữ liệu, hệ thống query database, lưu kết quả vào Redis rồi trả về user.”

351. **After that, mention the eviction policy.**  
     Sau đó, hãy đề cập eviction policy.

352. **You might choose LRU, LFU, or a TTL that prevents data from remaining stale indefinitely.**  
     Bạn có thể chọn LRU, LFU hoặc TTL để ngăn dữ liệu stale tồn tại vô thời hạn.

353. **Provide a justification that is relevant to your particular system.**  
     Hãy đưa ra justification phù hợp với hệ thống cụ thể đang thiết kế.

354. **Finally, address the potential downsides.**  
     Cuối cùng, hãy đề cập các nhược điểm tiềm ẩn.

355. **Don't mechanically list every issue from this video; think about which ones are relevant to your system.**  
     Đừng liệt kê máy móc mọi vấn đề trong video; hãy suy nghĩ xem vấn đề nào thực sự liên quan đến hệ thống.

356. **Do you have a TTL on a popular key that could cause a cache stampede or thundering herd?**  
     Bạn có đặt TTL cho một key phổ biến và có nguy cơ gây cache stampede hoặc thundering herd không?

357. **Could cache consistency cause you to serve stale data?**  
     Cache consistency có thể khiến hệ thống trả về stale data không?

358. **If so, is that staleness actually a problem for this system?**  
     Nếu có, việc dữ liệu bị stale có thực sự là vấn đề đối với hệ thống này không?

359. **Could the design suffer from hot keys or a similar concentration of load?**  
     Thiết kế có thể gặp hot key hoặc một dạng tập trung tải tương tự không?

360. **If you discuss these five points in order, you'll sound like a caching expert and can then continue with the rest of the design.**  
     Nếu trình bày năm điểm này theo thứ tự, bạn sẽ thể hiện được hiểu biết vững về caching rồi có thể tiếp tục các phần còn lại của thiết kế.

361. **Caching usually comes up during the deep-dive portion when you're discussing scale.**  
     Caching thường xuất hiện trong phần deep dive khi bạn thảo luận về khả năng scale.

362. **When your non-functional requirements involve scale or latency, that is often the best time to introduce caching and determine where it belongs.**  
     Khi non-functional requirement liên quan đến scale hoặc latency, đó thường là thời điểm phù hợp nhất để đề xuất caching và xác định vị trí của nó.

363. **Caching is extremely common in system design interviews, so it's an important topic to master.**  
     Caching xuất hiện rất thường xuyên trong phỏng vấn System Design, vì vậy đây là chủ đề bạn nên nắm thật chắc.

## 20. Kết luận

364. **There you have it.**  
     Như vậy là chúng ta đã hoàn thành nội dung chính.

365. **Hopefully, you found this useful.**  
     Hy vọng nội dung này hữu ích với bạn.

366. **If you have any questions or think I got something wrong, leave a comment.**  
     Nếu bạn có câu hỏi hoặc cho rằng tôi trình bày điểm nào chưa đúng, hãy để lại bình luận.

367. **I respond to as many comments as I can.**  
     Tôi sẽ cố gắng phản hồi nhiều bình luận nhất có thể.

368. **The Excalidraw file used in this video is linked in the description.**  
     File Excalidraw được sử dụng trong video có đường dẫn ở phần mô tả.

369. **Go ahead and check it out.**  
     Bạn có thể mở ra xem và tham khảo.

370. **My LinkedIn is there as well.**  
     LinkedIn của tôi cũng nằm trong phần mô tả.

371. **Feel free to connect with me.**  
     Bạn có thể kết nối với tôi.

372. **I respond to as many messages as possible.**  
     Tôi cố gắng phản hồi nhiều tin nhắn nhất có thể.

373. **I'd love to hear your success stories, especially if you're finding our work useful.**  
     Tôi rất muốn nghe những câu chuyện thành công của bạn, đặc biệt nếu những nội dung chúng tôi làm đang giúp ích cho bạn.

374. **Most importantly, good luck with your upcoming interviews.**  
     Quan trọng nhất, chúc bạn may mắn trong những buổi phỏng vấn sắp tới.

375. **You're going to nail it.**  
     Bạn sẽ làm rất tốt.

376. **You're putting in the work.**  
     Bạn đang thực sự đầu tư công sức để chuẩn bị.

377. **See you soon.**  
     Hẹn sớm gặp lại.
