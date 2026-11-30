# API Design trong phỏng vấn System Design — Meta Staff Engineer

> Bản dịch theo từng câu/cụm. Các lỗi nhận dạng giọng nói trong transcript đã được chuẩn hóa nhẹ, đặc biệt với những thuật ngữ như `GET`, `idempotent`, `Server-Sent Events`, `pagination`, `Protocol Buffers` và `gRPC`. Thuật ngữ kỹ thuật quan trọng được giữ bằng tiếng Anh khi cách dùng đó tự nhiên hơn với software engineer.

## 1. Giới thiệu và phạm vi bài học

1. **Hey everyone.**  
   Chào mọi người.

2. **Today we're going to focus on API design, specifically in the context of system design interviews.**  
   Hôm nay chúng ta sẽ tập trung vào thiết kế API, cụ thể là trong bối cảnh phỏng vấn System Design.

3. **For those who are unfamiliar, I'm Evan.**  
   Với những bạn chưa biết tôi, tôi là Evan.

4. **I'm a former Staff Engineer at Meta and the current co-founder of Hello Interview.**  
   Tôi từng là Staff Engineer tại Meta và hiện là đồng sáng lập của Hello Interview.

5. **If you found this video because you have a dedicated API design interview, or even a frontend interview that you know will be API-design heavy, this video may still be useful.**  
   Nếu bạn tìm thấy video này vì sắp tham gia một buổi phỏng vấn chuyên về API Design, hoặc một buổi phỏng vấn frontend có phần thiết kế API khá nặng, video này vẫn có thể hữu ích.

6. **But it won't go into the level of detail that you may need for those interview formats.**  
   Tuy nhiên, video sẽ không đi sâu đến mức chi tiết mà các hình thức phỏng vấn chuyên biệt đó có thể yêu cầu.

7. **However, if you're here because you have an upcoming system design interview or product architecture interview, you're in the right place.**  
   Còn nếu bạn sắp phỏng vấn System Design hoặc Product Architecture thì đây chính là nội dung phù hợp.

8. **We're going to cover everything you need to know for the API design portion of those interviews.**  
   Chúng ta sẽ trình bày mọi kiến thức cần thiết cho phần thiết kế API trong các buổi phỏng vấn đó.

9. **But it will be just enough for you to do well without overcomplicating things.**  
   Nội dung sẽ vừa đủ để bạn làm tốt mà không khiến vấn đề trở nên phức tạp quá mức.

10. **On the screen, you can see the Hello Interview delivery framework.**  
    Trên màn hình là framework trình bày bài giải của Hello Interview.

11. **This is how we suggest you progress through any system design interview.**  
    Đây là trình tự mà chúng tôi khuyên bạn áp dụng trong một buổi phỏng vấn System Design.

12. **Start with the requirements, outline your core entities, then cover API design, data flow, high-level design, and deep dives.**  
    Hãy bắt đầu từ requirements, xác định các core entity, sau đó lần lượt trình bày API design, data flow, high-level design và các phần phân tích chuyên sâu.

13. **Of course, we're going to focus on this blue box today.**  
    Tất nhiên, hôm nay chúng ta sẽ tập trung vào ô màu xanh này, tức phần API design.

14. **But I want to call something out, and this is really important.**  
    Tuy nhiên, tôi muốn nhấn mạnh một điều rất quan trọng.

15. **In your interview, you don't want to spend more than five minutes here.**  
    Trong buổi phỏng vấn, bạn không nên dành quá năm phút cho phần này.

16. **I've seen far more candidates fail interviews because they went into too much detail here than because they moved through it too quickly.**  
    Tôi đã thấy số ứng viên trượt vì sa đà vào quá nhiều chi tiết ở phần này nhiều hơn hẳn số ứng viên trượt vì trình bày quá nhanh.

17. **I'm going to give you the detail that you need to know, but please keep that in mind.**  
    Tôi sẽ cung cấp những chi tiết bạn cần biết, nhưng hãy luôn ghi nhớ điều đó.

18. **In the actual interview, you want to be concise and move quickly through this portion.**  
    Khi phỏng vấn thật, hãy trình bày phần này ngắn gọn và nhanh chóng.

19. **With that context set, let's get started.**  
    Sau khi đã thống nhất bối cảnh, chúng ta bắt đầu nhé.

## 2. API là gì?

20. **Before we go any further, let's quickly answer: what is an API anyway?**  
    Trước khi đi xa hơn, hãy trả lời nhanh một câu hỏi: API thực chất là gì?

21. **Chances are you probably already know this.**  
    Có lẽ phần lớn các bạn đã biết khái niệm này.

22. **But for anyone who's new to the concept, API stands for Application Programming Interface.**  
    Với những bạn mới tiếp cận, API là viết tắt của Application Programming Interface, tức giao diện lập trình ứng dụng.

23. **Simply put, an API allows two software components to communicate with each other using a defined set of rules and protocols.**  
    Nói đơn giản, API cho phép hai thành phần phần mềm giao tiếp với nhau thông qua một tập hợp quy tắc và giao thức đã được định nghĩa.

24. **In this simple diagram, you can see three components.**  
    Trong sơ đồ đơn giản này có ba thành phần.

25. **You have a client, a server, and a database.**  
    Chúng ta có client, server và database.

26. **You can think of a client as your laptop or your browser.**  
    Có thể hình dung client là laptop hoặc trình duyệt của người dùng.

27. **The server is a machine in a data center, and the database is another system that stores all the data.**  
    Server là một máy chủ trong data center, còn database là một hệ thống khác chịu trách nhiệm lưu trữ dữ liệu.

28. **All three components need to talk to each other, and they do so through APIs.**  
    Cả ba thành phần đều cần giao tiếp với nhau và chúng thực hiện việc đó thông qua API.

29. **Let's look at a very simple example using something like Ticketmaster.**  
    Hãy xem một ví dụ rất đơn giản với hệ thống tương tự Ticketmaster.

30. **The client, which is your browser, asks a server somewhere in a server warehouse for a list of events.**  
    Client, ở đây là trình duyệt, gửi yêu cầu đến một server trong hạ tầng máy chủ để lấy danh sách sự kiện.

31. **That request is an API call—basically, “get me all the events.”**  
    Yêu cầu đó là một API call, về bản chất có nghĩa là: “Hãy trả về cho tôi tất cả sự kiện.”

32. **The server receives that request and makes its own API call to the database, saying, “run the query and fetch all those events.”**  
    Server nhận yêu cầu rồi thực hiện một API call riêng đến database với ý nghĩa: “Hãy chạy truy vấn và lấy tất cả các sự kiện đó.”

33. **The data comes back to the server, and the results are then returned to the client.**  
    Dữ liệu được trả về server, sau đó kết quả được gửi lại cho client.

34. **In interviews, you're typically focused only on the external API calls from the client to the backend service.**  
    Trong phỏng vấn, thông thường bạn chỉ tập trung vào các external API call từ client đến backend service.

35. **So, we're talking about this arrow here.**  
    Tức là chúng ta đang nói đến mũi tên này trong sơ đồ.

## 3. Chọn giao thức API

36. **For user-facing API calls between the client and your backend, there are really only two main protocols you need to consider in a system design interview: REST and GraphQL.**  
    Với các API phục vụ người dùng giữa client và backend, trong phỏng vấn System Design bạn chủ yếu cần cân nhắc hai lựa chọn: REST và GraphQL.

37. **I intentionally made REST larger in the diagram because REST is almost always the right answer.**  
    Tôi cố ý hiển thị REST lớn hơn trong sơ đồ vì REST gần như luôn là lựa chọn phù hợp.

38. **REST is your go-to.**  
    REST là lựa chọn mặc định nên ưu tiên.

39. **It's the default, and it's built around standard HTTP methods such as GET, POST, and DELETE, with resources represented in the URLs.**  
    REST được xây dựng quanh các HTTP method chuẩn như `GET`, `POST`, `DELETE`, còn resource được biểu diễn trong URL.

40. **We'll go into plenty of detail on that in a moment.**  
    Chúng ta sẽ phân tích kỹ hơn ngay sau đây.

41. **GraphQL is a little more flexible.**  
    GraphQL linh hoạt hơn một chút.

42. **It lets clients request exactly the data they need in a single query.**  
    Nó cho phép client yêu cầu chính xác dữ liệu cần thiết chỉ trong một query.

43. **This helps reduce what is called over-fetching and under-fetching.**  
    Cách này giúp giảm hiện tượng over-fetching và under-fetching, tức lấy thừa hoặc lấy thiếu dữ liệu.

44. **We'll discuss that in more detail shortly.**  
    Chúng ta sẽ nói kỹ hơn về vấn đề này trong giây lát.

45. **For communication between microservices—not client to server, but server to server internally—RPC, or Remote Procedure Call, is usually the go-to approach.**  
    Với giao tiếp giữa các microservice, tức server-to-server trong nội bộ thay vì client-to-server, RPC (Remote Procedure Call) thường là lựa chọn ưu tiên.

46. **It's very efficient for those service-to-service calls.**  
    RPC rất hiệu quả cho các lời gọi service-to-service như vậy.

47. **We'll talk about that a little later as well.**  
    Chúng ta cũng sẽ đề cập đến RPC ở phần sau.

48. **I also want to briefly mention real-time protocols such as WebSocket, Server-Sent Events, and WebRTC.**  
    Tôi cũng muốn nhắc nhanh đến các giao thức real-time như WebSocket, Server-Sent Events và WebRTC.

49. **These create open, continuous connections through which you can stream data between the client and the server.**  
    Các giao thức này tạo kết nối mở và liên tục, cho phép truyền dữ liệu dạng stream giữa client và server.

50. **Think of a chat application, for example.**  
    Ví dụ điển hình là một ứng dụng chat.

51. **We won't dive into those today, but I've linked a detailed breakdown in the description if you want to explore real-time protocols and updates further.**  
    Hôm nay chúng ta sẽ không đi sâu vào chúng, nhưng tôi đã đặt một tài liệu phân tích chi tiết trong phần mô tả nếu bạn muốn tìm hiểu thêm về giao thức và cập nhật real-time.

## 4. REST: resource và URL

52. **We'll go through each protocol one by one, starting with REST, which—as I mentioned—is your default choice.**  
    Chúng ta sẽ lần lượt đi qua từng giao thức, bắt đầu với REST—lựa chọn mặc định như tôi đã đề cập.

53. **If you're in an interview and you're not sure which one to use, choose REST.**  
    Nếu đang phỏng vấn mà chưa chắc nên chọn loại nào, hãy chọn REST.

54. **There's roughly a 95% chance that you'll be right.**  
    Theo ước lượng tương đối, khả năng bạn chọn đúng là khoảng 95%.

55. **As I mentioned, REST is built around standard HTTP methods.**  
    Như đã nói, REST được xây dựng quanh các HTTP method chuẩn.

56. **These include GET, POST, and DELETE.**  
    Trong đó có `GET`, `POST` và `DELETE`.

57. **To start with a simple example, `GET /events` returns a list of all events in our Ticketmaster application.**  
    Với một ví dụ đơn giản, `GET /events` trả về danh sách tất cả sự kiện trong ứng dụng Ticketmaster.

58. **Importantly, REST is built around the concept of resources.**  
    Điều quan trọng là REST được xây dựng quanh khái niệm resource.

59. **If you've been following the Hello Interview delivery framework, resources map directly to your core entities, or the nouns in your system.**  
    Nếu áp dụng framework của Hello Interview, resource sẽ ánh xạ trực tiếp đến core entity, tức các “danh từ” trong hệ thống.

60. **In the step immediately before API design, you outlined all of your core entities.**  
    Ở bước ngay trước phần API design, bạn đã xác định tất cả core entity.

61. **For Ticketmaster, these are things like events, venues, tickets, and bookings.**  
    Với Ticketmaster, các entity đó có thể là event, venue, ticket và booking.

62. **These become the resources in your REST API.**  
    Chúng sẽ trở thành các resource trong REST API.

63. **So, what is a resource, and why does it matter?**  
    Vậy resource là gì và tại sao nó lại quan trọng?

64. **We should probably start there.**  
    Có lẽ chúng ta nên bắt đầu từ câu hỏi đó.

65. **Resources are represented in the URL path, and they define the data being acted upon.**  
    Resource được biểu diễn trong URL path và xác định đối tượng dữ liệu mà thao tác sẽ tác động lên.

66. **Look at some of these examples.**  
    Hãy xem một vài ví dụ.

67. **`events` is our resource here.**  
    Ở đây, `events` là resource.

68. **That's the resource we're retrieving.**  
    Đó là đối tượng mà chúng ta muốn truy xuất.

69. **`GET /events` retrieves all events, while `GET /events/{id}` retrieves one event by its ID.**  
    `GET /events` lấy tất cả sự kiện, còn `GET /events/{id}` lấy một sự kiện cụ thể theo ID.

70. **Similarly, `GET /events/{id}/tickets` retrieves all tickets for a given event.**  
    Tương tự, `GET /events/{id}/tickets` lấy tất cả ticket của một event cụ thể.

71. **You can start to see the pattern.**  
    Đến đây bạn có thể nhận ra quy luật.

72. **The plural nouns in the URL path are the resources.**  
    Các danh từ số nhiều trong URL path chính là resource.

73. **A quick rule of thumb is that resources should always be plural nouns.**  
    Một quy tắc nhanh là resource nên luôn được đặt bằng danh từ số nhiều.

74. **They are not verbs.**  
    Resource không phải là động từ.

75. **You'll sometimes see an endpoint like `POST /events/create`.**  
    Đôi khi bạn sẽ thấy endpoint như `POST /events/create`.

76. **There's no need for the `create` verb.**  
    Không cần thêm động từ `create` vào URL.

77. **Don't do that.**  
    Đừng thiết kế endpoint theo cách đó.

78. **It should simply be `POST /events`.**  
    Chỉ cần dùng `POST /events`.

79. **The verb is always the HTTP method.**  
    “Động từ” thể hiện hành động chính là HTTP method.

80. **The HTTP method expresses the action, not the URL itself.**  
    HTTP method biểu đạt hành động; bản thân URL không cần làm việc đó.

81. **We'll discuss those HTTP verbs in more detail in a second.**  
    Chúng ta sẽ phân tích các HTTP verb đó kỹ hơn ngay sau đây.

82. **Most interviewers, myself included, won't grill you over whether your REST design is absolutely perfect.**  
    Phần lớn interviewer, bao gồm cả tôi, sẽ không soi quá kỹ việc thiết kế REST của bạn có hoàn hảo tuyệt đối hay không.

83. **I've interviewed plenty of candidates who didn't use plural nouns or made other mistakes here.**  
    Tôi đã phỏng vấn nhiều ứng viên không dùng danh từ số nhiều hoặc mắc những lỗi tương tự ở phần này.

84. **It's not the end of the world.**  
    Đây không phải là lỗi quá nghiêm trọng.

85. **Most interviewers will look past it because this isn't the most important part of the design.**  
    Phần lớn interviewer sẽ bỏ qua vì đây không phải phần quan trọng nhất của bản thiết kế.

86. **But there are REST purists who care deeply about these details.**  
    Tuy nhiên, vẫn có những người rất khắt khe với chuẩn REST và thực sự quan tâm đến các chi tiết này.

87. **If you're trying to improve your chances of passing the interview, this is an easy thing to get right.**  
    Nếu muốn tăng khả năng vượt qua phỏng vấn, đây là một điểm rất dễ làm đúng.

88. **For your REST APIs, use plural nouns for resources.**  
    Trong REST API, hãy đặt tên resource bằng danh từ số nhiều.

## 5. REST: HTTP method

89. **Once your resources are in place, you need to understand the verbs, or HTTP methods.**  
    Sau khi xác định resource, bạn cần hiểu các “động từ”, tức HTTP method.

90. **These are all the methods you need to know for the interview.**  
    Đây là những method bạn cần biết cho buổi phỏng vấn.

91. **As mentioned earlier, they define the action.**  
    Như đã nói, chúng xác định hành động cần thực hiện.

92. **The first one is `GET`, which lets you retrieve data.**  
    Đầu tiên là `GET`, dùng để truy xuất dữ liệu.

93. **For example, `GET /events` returns a list of events.**  
    Ví dụ, `GET /events` trả về danh sách sự kiện.

94. **`POST` is used when you want to create new data.**  
    `POST` được dùng khi bạn muốn tạo dữ liệu mới.

95. **Importantly, `POST` is not idempotent.**  
    Một điểm quan trọng là `POST` không có tính idempotent.

96. **That means running it multiple times can create new rows each time.**  
    Điều đó có nghĩa là gọi request nhiều lần có thể tạo thêm row mới ở mỗi lần gọi.

97. **Imagine you have `POST /events` to create a new event, with data such as the event name and date in the request.**  
    Hãy hình dung bạn dùng `POST /events` để tạo event mới, với dữ liệu như tên và ngày diễn ra event trong request.

98. **If you send that request multiple times, it creates multiple rows in your database.**  
    Nếu gửi request đó nhiều lần, hệ thống sẽ tạo nhiều row trong database.

99. **In other words, it creates multiple events.**  
    Nói cách khác, nó tạo ra nhiều event.

100. **So `POST` creates data and is not idempotent.**  
     Vì vậy, `POST` dùng để tạo dữ liệu và không có tính idempotent.

101. **Next, you have `PUT`.**  
     Tiếp theo là `PUT`.

102. **`PUT` is used for idempotent updates or replacements.**  
     `PUT` được dùng cho thao tác cập nhật hoặc thay thế có tính idempotent.

103. **Idempotency means that you can run the operation multiple times and still get the same final result.**  
     Idempotency nghĩa là dù thực hiện thao tác nhiều lần, trạng thái cuối cùng vẫn không thay đổi.

104. **For example, suppose I want to update an existing event by replacing all of its data.**  
     Ví dụ, giả sử tôi muốn cập nhật một event hiện có bằng cách thay thế toàn bộ dữ liệu của nó.

105. **I can run the request multiple times, and it will continue overwriting the same row.**  
     Tôi có thể gửi request nhiều lần và hệ thống vẫn chỉ ghi đè lên cùng một row.

106. **No matter how many times you run it, the final state in your backend database remains the same.**  
     Dù gọi bao nhiêu lần, trạng thái cuối cùng trong database của backend vẫn giống nhau.

107. **`PATCH` is used for partial updates.**  
     `PATCH` được dùng để cập nhật một phần dữ liệu.

108. **Use it when you only want to change part of a resource.**  
     Hãy dùng nó khi bạn chỉ muốn thay đổi một phần của resource.

109. **For example, suppose I want to patch an event to change its date.**  
     Ví dụ, giả sử tôi muốn dùng `PATCH` để đổi ngày diễn ra của một event.

110. **My API could be `PATCH /events/{id}`.**  
     API có thể là `PATCH /events/{id}`.

111. **Inside the request body, I would include the new date.**  
     Trong request body, tôi sẽ gửi giá trị ngày mới.

112. **`DELETE`, of course, is self-explanatory.**  
     `DELETE` thì đúng như tên gọi của nó.

113. **It removes a resource.**  
     Method này dùng để xóa resource.

114. **You can imagine an endpoint such as `DELETE /events/{id}`.**  
     Ví dụ, endpoint có thể là `DELETE /events/{id}`.

115. **That request deletes the event with the given ID.**  
     Request đó sẽ xóa event có ID tương ứng.

116. **For your interviews, don't obsess over these methods.**  
     Trong phỏng vấn, đừng quá sa đà vào việc lựa chọn giữa các method.

117. **Realistically, you'll mostly use `GET` and `POST`.**  
     Trên thực tế, phần lớn trường hợp bạn sẽ dùng `GET` và `POST`.

118. **There are some use cases for `PUT` and `PATCH`, but many candidates spend too much time debating `PUT` versus `PATCH` versus `POST`.**  
     `PUT` và `PATCH` vẫn có use case riêng, nhưng nhiều ứng viên dành quá nhiều thời gian tranh luận nên dùng `PUT`, `PATCH` hay `POST`.

119. **It probably doesn't matter that much.**  
     Thông thường, lựa chọn đó không quan trọng đến mức như vậy.

120. **Don't spend too much time here, but it is useful to know the distinctions.**  
     Đừng tốn quá nhiều thời gian ở phần này, nhưng bạn vẫn nên hiểu sự khác biệt.

121. **If you're partially updating a resource, `PATCH` is probably what you want.**  
     Nếu chỉ cập nhật một phần resource, `PATCH` thường là lựa chọn phù hợp.

## 6. REST: dữ liệu đầu vào

122. **Next, your API needs to accept inputs so it can process them and return the correct response.**  
     Tiếp theo, API cần nhận input để xử lý và trả về response phù hợp.

123. **These are the inputs that you're sending to the server.**  
     Đây là dữ liệu đầu vào mà client gửi đến server.

124. **In REST APIs, inputs typically come in one of three forms.**  
     Trong REST API, input thường xuất hiện dưới một trong ba dạng.

125. **You have path parameters, query parameters, and the request body.**  
     Ba dạng đó là path parameter, query parameter và request body.

126. **Path parameters identify a specific resource and appear directly in the URL.**  
     Path parameter xác định một resource cụ thể và nằm trực tiếp trong URL.

127. **For example, `GET /events/123` fetches the event with ID `123`.**  
     Ví dụ, `GET /events/123` lấy event có ID là `123`.

128. **Use a path parameter when that resource identifier is required to fulfill the request.**  
     Hãy dùng path parameter khi định danh resource là bắt buộc để xử lý request.

129. **I can't get the details for event `123` without the value `123`.**  
     Tôi không thể lấy thông tin chi tiết của event `123` nếu không có giá trị `123`.

130. **It is strictly required.**  
     Đây là dữ liệu bắt buộc.

131. **Therefore, it makes sense to put it in the path after the resource.**  
     Vì vậy, đặt nó trong URL path ngay sau resource là hợp lý.

132. **Next, you have query parameters.**  
     Tiếp theo là query parameter.

133. **Query parameters are optional filters that further refine a request.**  
     Query parameter là các bộ lọc tùy chọn giúp thu hẹp kết quả của request.

134. **For example, `GET /events` returns all events, but we may want to filter that list.**  
     Ví dụ, `GET /events` trả về tất cả event, nhưng chúng ta có thể muốn lọc danh sách này.

135. **We may only want events in Los Angeles on January 1.**  
     Chẳng hạn, chúng ta chỉ muốn các event ở Los Angeles vào ngày 1 tháng 1.

136. **We can use query parameters to apply those filters.**  
     Chúng ta có thể dùng query parameter để áp dụng các điều kiện lọc đó.

137. **One syntax detail worth noting is that the first query parameter starts with a question mark.**  
     Một chi tiết cú pháp cần nhớ là query parameter đầu tiên bắt đầu bằng dấu chấm hỏi (`?`).

138. **Every additional query parameter is joined with an ampersand.**  
     Mỗi query parameter bổ sung được nối bằng dấu và (`&`).

139. **For example, after filters for city and date, another filter such as time would also be prefixed with `&`.**  
     Ví dụ, sau bộ lọc city và date, một bộ lọc bổ sung như time cũng sẽ được nối bằng `&`.

140. **The third input form is the request body.**  
     Dạng input thứ ba là request body.

141. **This is where you send data when creating or updating a resource.**  
     Đây là nơi bạn gửi dữ liệu khi tạo mới hoặc cập nhật resource.

142. **You most commonly use a request body with `POST`, `PUT`, or `PATCH`.**  
     Request body thường được sử dụng cùng `POST`, `PUT` hoặc `PATCH`.

143. **For example, to create an event, we would call `POST /events`.**  
     Ví dụ, để tạo một event, chúng ta gọi `POST /events`.

144. **The request body would contain a JSON object with all the information needed to create that event.**  
     Request body sẽ chứa một JSON object với toàn bộ dữ liệu cần thiết để tạo event.

145. **That might include the title, description, location, and date.**  
     Dữ liệu đó có thể gồm title, description, location và date.

146. **Here is a quick rule of thumb.**  
     Có thể ghi nhớ nhanh bằng quy tắc sau.

147. **If a value is required to identify the resource, use a path parameter.**  
     Nếu giá trị là bắt buộc để xác định resource, hãy dùng path parameter.

148. **If it is an optional filter, use a query parameter.**  
     Nếu đó là bộ lọc tùy chọn, hãy dùng query parameter.

149. **If you're sending data, put it in the request body.**  
     Nếu bạn đang gửi dữ liệu để tạo hoặc cập nhật, hãy đặt nó trong request body.

## 7. REST: response và status code

150. **Responses to API calls come in two parts.**  
     Response của API call gồm hai phần.

151. **The first part is the status code.**  
     Phần đầu tiên là status code.

152. **It tells the client whether the request succeeded or something went wrong.**  
     Status code cho client biết request đã thành công hay đã xảy ra lỗi.

153. **The second part is the response body.**  
     Phần thứ hai là response body.

154. **This is the data that you requested.**  
     Đây là dữ liệu mà client yêu cầu.

155. **It usually comes back in JSON format.**  
     Dữ liệu thường được trả về ở định dạng JSON.

156. **There are a few status codes worth knowing.**  
     Có một số status code bạn nên biết.

157. **Examples include `200` for success, `201` when a resource was created successfully, `400` for a bad request, `401` for unauthenticated access, `404` for not found, and `500` for a server error.**  
     Ví dụ gồm `200` cho request thành công, `201` khi resource được tạo thành công, `400` cho bad request, `401` khi chưa xác thực, `404` khi không tìm thấy và `500` cho lỗi server.

158. **You've probably seen some of these before.**  
     Có lẽ bạn đã từng gặp một vài mã trong số này.

159. **For interviews, it's usually enough to group status codes into buckets.**  
     Trong phỏng vấn, thông thường chỉ cần nhóm status code theo từng dải.

160. **Instead of choosing the exact status code—which often doesn't matter much and is easy to get wrong—you can use the broader ranges.**  
     Thay vì chọn chính xác từng mã—việc thường không quá quan trọng và dễ chọn nhầm—bạn có thể dùng các dải mã tổng quát.

161. **Use `2xx` for success and `4xx` for client errors.**  
     Dùng `2xx` cho trường hợp thành công và `4xx` cho lỗi từ phía client.

162. **Client errors include malformed requests, missing information, or unauthorized access.**  
     Lỗi phía client có thể là request không hợp lệ, thiếu dữ liệu hoặc không có quyền truy cập.

163. **Use `5xx` for server errors.**  
     Dùng `5xx` cho lỗi phía server.

164. **When describing API responses in an interview, listing every field in the response is usually a distraction.**  
     Khi mô tả API response trong phỏng vấn, việc liệt kê mọi field thường chỉ làm bạn phân tâm khỏi phần quan trọng hơn.

165. **I recommend using your core entities, or resources, as shorthand.**  
     Tôi khuyên bạn dùng core entity hoặc resource làm cách viết tắt cho response.

166. **If I call `GET /events`, what gets returned?**  
     Nếu gọi `GET /events`, hệ thống sẽ trả về gì?

167. **It returns a list of events.**  
     Nó trả về một danh sách event.

168. **I don't need to list every field on an event at this moment because there are more important parts of the system design interview to reach later.**  
     Tôi chưa cần liệt kê từng field của event ở thời điểm này vì còn những phần quan trọng hơn cần trình bày trong bài System Design.

169. **The interviewer and I already share a basic understanding of what an event is.**  
     Interviewer và tôi đều đã có cách hiểu cơ bản về một event.

170. **When I reach the high-level design, I'll provide more detail about exactly what an event contains.**  
     Khi đến phần high-level design, tôi sẽ mô tả chi tiết hơn event thực sự chứa những dữ liệu nào.

## 8. GraphQL

171. **Now that we've covered REST, let's spend some time talking about GraphQL.**  
     Sau khi đã tìm hiểu REST, chúng ta sẽ dành một chút thời gian cho GraphQL.

172. **This is the other major API style—often referred to as a protocol—that you may mention in a system design interview.**  
     Đây là một kiểu thiết kế API lớn khác—thường được gọi là một protocol—mà bạn có thể đề cập trong phỏng vấn System Design.

173. **We'll spend less time here because you're less likely to use it, but it's useful to understand the background.**  
     Chúng ta sẽ dành ít thời gian hơn cho phần này vì khả năng sử dụng GraphQL thấp hơn, nhưng bạn vẫn nên hiểu bối cảnh ra đời của nó.

174. **GraphQL was created by Facebook in 2012.**  
     GraphQL được Facebook tạo ra vào năm 2012.

175. **It addressed some serious inefficiencies in REST.**  
     Nó giải quyết một số điểm kém hiệu quả đáng kể của REST.

176. **This was especially relevant during the mobile revolution.**  
     Vấn đề này đặc biệt rõ trong giai đoạn bùng nổ thiết bị di động.

177. **Mobile applications were being rolled out rapidly at the time.**  
     Khi đó, các ứng dụng mobile đang được triển khai với tốc độ rất nhanh.

178. **Mobile networks were slow, and loading all the data for a single screen often required multiple REST requests, each of which could return more data than necessary.**  
     Mạng di động lúc đó còn chậm, trong khi để tải đủ dữ liệu cho một màn hình thường phải gửi nhiều REST request và mỗi request có thể trả về nhiều dữ liệu hơn mức cần thiết.

179. **Facebook's solution was GraphQL, which lets clients specify exactly what data they want from a request.**  
     Giải pháp của Facebook là GraphQL, cho phép client chỉ định chính xác dữ liệu muốn nhận từ một request.

180. **Facebook used it internally for about three years before open-sourcing it.**  
     Facebook sử dụng GraphQL nội bộ khoảng ba năm trước khi phát hành nó dưới dạng mã nguồn mở.

181. **That happened around 2015, and GraphQL has grown in popularity ever since.**  
     Việc đó diễn ra vào khoảng năm 2015 và GraphQL ngày càng phổ biến kể từ đó.

182. **The core problem with REST appears when different clients—web, mobile, and others—need different sets of data.**  
     Vấn đề cốt lõi của REST xuất hiện khi các client khác nhau—web, mobile và các nền tảng khác—cần những tập dữ liệu khác nhau.

183. **At that point, you have two options.**  
     Khi đó, bạn có hai lựa chọn.

184. **The first option is to create multiple REST endpoints that give each client exactly what it needs.**  
     Lựa chọn thứ nhất là tạo nhiều REST endpoint, mỗi endpoint trả đúng dữ liệu mà một loại client cần.

185. **But this leads to a messy sprawl of excess endpoints.**  
     Tuy nhiên, cách này dễ tạo ra một hệ thống lộn xộn với quá nhiều endpoint dư thừa.

186. **The alternative is to create one endpoint that returns all the data any client might need.**  
     Lựa chọn còn lại là tạo một endpoint trả về tất cả dữ liệu mà mọi loại client có thể cần.

187. **But now the payload becomes huge.**  
     Nhưng lúc này payload sẽ rất lớn.

188. **That large payload has to travel over the network, increasing latency and making the screen take longer to load.**  
     Payload lớn phải truyền qua network, làm tăng latency và khiến màn hình tải chậm hơn.

189. **GraphQL avoids both problems by letting the client request exactly the fields it needs.**  
     GraphQL tránh được cả hai vấn đề bằng cách cho phép client yêu cầu chính xác các field cần dùng.

190. **Developers can expose one endpoint while keeping data selection flexible.**  
     Developer có thể cung cấp một endpoint duy nhất nhưng vẫn linh hoạt trong việc lựa chọn dữ liệu trả về.

191. **Importantly, GraphQL still runs over HTTP.**  
     Một điểm quan trọng là GraphQL vẫn chạy trên HTTP.

192. **Let me make that clear.**  
     Tôi muốn làm rõ điểm này.

193. **The query shown here is the request body, but you still have a GraphQL endpoint.**  
     Query đang hiển thị ở đây là request body, nhưng hệ thống vẫn có một GraphQL endpoint.

194. **This is your GraphQL endpoint, and this other part is your POST body.**  
     Phần này là GraphQL endpoint, còn phần kia là body của request `POST`.

195. **That remains true even when you're fetching data.**  
     Điều này vẫn đúng ngay cả khi bạn chỉ đang truy vấn dữ liệu.

196. **That is different from how we used REST.**  
     Đây là điểm khác với cách chúng ta sử dụng REST.

197. **So, what is happening in this example?**  
     Vậy điều gì đang diễn ra trong ví dụ này?

198. **We're asking the server for the event with ID `123` and specifying exactly what we want.**  
     Chúng ta yêu cầu server trả về event có ID `123` và chỉ định chính xác dữ liệu cần lấy.

199. **We want the event's name and date, but we can also nest related data such as the venue's name and address, plus ticket details like section, price, and availability.**  
     Chúng ta muốn lấy name và date của event, đồng thời có thể lồng dữ liệu liên quan như name và address của venue, cùng thông tin ticket như section, price và availability.

200. **We can include all of that in one request.**  
     Toàn bộ dữ liệu đó có thể được yêu cầu trong một request duy nhất.

201. **With REST, retrieving the same data might require separate requests for the event, its tickets, and its venue.**  
     Với REST, để lấy cùng lượng dữ liệu đó, chúng ta có thể phải gửi các request riêng cho event, ticket và venue.

202. **With GraphQL, we make one POST request to a single endpoint and include a query in the request body that describes exactly what we need.**  
     Với GraphQL, chúng ta chỉ gửi một request `POST` đến một endpoint và đặt query mô tả chính xác dữ liệu cần lấy trong request body.

203. **We can retrieve all of that data in one request.**  
     Nhờ vậy, toàn bộ dữ liệu được lấy chỉ bằng một request.

204. **That's pretty handy.**  
     Cách này khá tiện lợi.

## 9. GraphQL: bài toán N+1 và authorization

205. **There are a couple of important GraphQL gotchas and details worth calling out.**  
     Có một vài điểm dễ gây lỗi và chi tiết quan trọng của GraphQL cần được nhấn mạnh.

206. **The first is commonly called the N+1 problem.**  
     Điểm đầu tiên thường được gọi là bài toán N+1.

207. **It's a common pitfall.**  
     Đây là một lỗi thiết kế phổ biến.

208. **Imagine that the query retrieves the top 100 events and, for each event, also retrieves its venue and tickets.**  
     Hãy tưởng tượng query lấy 100 event hàng đầu, đồng thời lấy venue và ticket của từng event.

209. **Think about what that means for your database queries.**  
     Hãy xem điều đó ảnh hưởng thế nào đến số lượng database query.

210. **Retrieving the top 100 events is easy.**  
     Lấy 100 event hàng đầu khá đơn giản.

211. **That takes a single query.**  
     Thao tác này chỉ cần một query.

212. **You might select events, sort by some field, and apply `LIMIT 100`.**  
     Bạn có thể `SELECT` event, sắp xếp theo một field nào đó rồi áp dụng `LIMIT 100`.

213. **But to retrieve the venue for every event, you might take each event ID and issue another query for that event's venue.**  
     Tuy nhiên, để lấy venue của từng event, bạn có thể phải lấy từng event ID rồi chạy thêm một query để lấy venue tương ứng.

214. **That creates N additional queries, for N+1 queries in total.**  
     Cách này tạo thêm N query, nâng tổng số lên N+1 query.

215. **With REST, the backend implementation might have completed this with a single optimized query.**  
     Với REST, backend có thể xử lý việc này bằng một query đã được tối ưu.

216. **In production, the N+1 problem is usually solved with batching or a tool such as DataLoader.**  
     Trong production, bài toán N+1 thường được giải quyết bằng batching hoặc một công cụ như DataLoader.

217. **DataLoader groups all required venues or tickets into one combined query instead of issuing many small queries.**  
     DataLoader gom tất cả venue hoặc ticket cần lấy vào một query tổng hợp thay vì chạy nhiều query nhỏ.

218. **If you introduce GraphQL in an interview, “What will you do about N+1?” is a common follow-up question.**  
     Nếu đề xuất GraphQL trong phỏng vấn, bạn rất dễ nhận câu hỏi tiếp theo: “Bạn sẽ xử lý bài toán N+1 như thế nào?”

219. **The answer is simple: use a DataLoader.**  
     Câu trả lời đơn giản là dùng DataLoader.

220. **Batch the IDs returned by the first query, then make one query to retrieve all corresponding venues.**  
     Hãy gom các ID trả về từ query đầu tiên rồi chạy một query duy nhất để lấy toàn bộ venue tương ứng.

221. **Another difference between GraphQL and REST concerns authorization.**  
     Một điểm khác biệt nữa giữa GraphQL và REST nằm ở authorization.

222. **With REST, you typically secure an entire endpoint, while GraphQL can control access at the field level.**  
     Với REST, thông thường bạn bảo vệ toàn bộ endpoint; còn GraphQL có thể kiểm soát quyền truy cập đến từng field.

223. **For example, users may be allowed to see an event's name and date but not its revenue data.**  
     Ví dụ, user có thể được xem name và date của event nhưng không được xem revenue.

224. **This is handled by the GraphQL schema resolver.**  
     Việc kiểm soát này được xử lý trong GraphQL schema resolver.

225. **Permissions can be checked field by field.**  
     Quyền truy cập có thể được kiểm tra riêng cho từng field.

226. **You can't normally do that in the same way with REST.**  
     Với REST, thông thường bạn không thể kiểm soát theo cùng cách ở mức từng field.

## 10. RPC và giao tiếp giữa các service

227. **Most of the time, your API design section focuses on external APIs from clients to the backend.**  
     Trong phần lớn trường hợp, phần API design tập trung vào external API từ client đến backend.

228. **But in some interviews—especially backend-heavy ones—you need to focus more on inter-service API design.**  
     Tuy nhiên, trong một số buổi phỏng vấn, đặc biệt là vị trí thiên về backend, bạn cần tập trung nhiều hơn vào thiết kế API giữa các service.

229. **For example, suppose you're designing Facebook's post-search infrastructure.**  
     Ví dụ, giả sử bạn đang thiết kế hạ tầng tìm kiếm bài viết của Facebook.

230. **There may not be a client-facing endpoint at all.**  
     Hệ thống có thể hoàn toàn không có endpoint trực tiếp phục vụ client.

231. **Instead, you describe how internal services—such as indexing, ranking, and logging services—communicate with one another.**  
     Thay vào đó, bạn mô tả cách các service nội bộ như indexing service, ranking service và logging service giao tiếp với nhau.

232. **In that kind of interview, you can briefly state that there are no external APIs and skip the API section entirely.**  
     Trong dạng phỏng vấn này, bạn có thể nói ngắn gọn rằng hệ thống không có external API rồi bỏ qua toàn bộ phần đó.

233. **That is completely valid.**  
     Cách làm đó hoàn toàn hợp lệ.

234. **Alternatively, you can outline the internal APIs required for service-to-service communication.**  
     Hoặc bạn có thể trình bày các internal API cần thiết cho giao tiếp service-to-service.

235. **I recommend checking with your interviewer.**  
     Tôi khuyên bạn nên trao đổi trực tiếp với interviewer.

236. **Ask which approach they would prefer.**  
     Hãy hỏi họ muốn bạn trình bày theo hướng nào.

237. **If you take the second approach, this is where RPC comes in.**  
     Nếu chọn hướng thứ hai, đây là lúc RPC phát huy vai trò.

238. **RPC is designed for efficient service-to-service communication.**  
     RPC được thiết kế để giao tiếp service-to-service hiệu quả.

239. **It's lighter and faster than REST, especially when using a binary protocol such as gRPC.**  
     Nó nhẹ và nhanh hơn REST, đặc biệt khi sử dụng giao thức nhị phân như gRPC.

240. **Instead of working with resources and URLs, RPC is modeled around calling methods directly on a service.**  
     Thay vì làm việc với resource và URL, RPC được mô hình hóa dưới dạng gọi trực tiếp method trên một service.

241. **It's almost like making a local function call, except the call travels over the network.**  
     Nó gần giống việc gọi một function cục bộ, chỉ khác là lời gọi được truyền qua network.

242. **You can see some examples here.**  
     Bạn có thể thấy một vài ví dụ ở đây.

243. **Instead of `GET /events/123`, you call something like `GetEvent(123)`.**  
     Thay vì gọi `GET /events/123`, bạn gọi một method như `GetEvent(123)`.

244. **These look like function calls, but they efficiently invoke a function on another service.**  
     Chúng trông giống các function call thông thường, nhưng thực tế đang gọi function trên một service khác qua network.

245. **A key reason RPC is fast is that it eliminates much of the HTTP overhead associated with traditional web APIs.**  
     Một lý do quan trọng khiến RPC nhanh là nó loại bỏ phần lớn HTTP overhead của web API truyền thống.

246. **A REST call usually involves HTTP headers, status codes, URL parsing, and converting data to and from JSON.**  
     Một REST call thường phải xử lý HTTP header, status code, parse URL và chuyển đổi dữ liệu sang hoặc từ JSON.

247. **RPC cuts through much of that by making direct function calls with compact binary formats.**  
     RPC giảm bớt các bước đó bằng cách gọi function trực tiếp với định dạng nhị phân gọn nhẹ.

248. **Protocol Buffers is the well-known example.**  
     Protocol Buffers là ví dụ nổi tiếng cho cách tiếp cận này.

249. **It stores data as raw bytes instead of human-readable text.**  
     Nó lưu và truyền dữ liệu dưới dạng byte thô thay vì văn bản mà con người có thể đọc trực tiếp.

250. **As a result, the serialized data takes far less space.**  
     Nhờ đó, dữ liệu sau khi serialize chiếm ít dung lượng hơn đáng kể.

251. **What does using less space give us?**  
     Dữ liệu nhỏ hơn mang lại lợi ích gì?

252. **It can make communication five to ten times faster because there are significantly fewer bytes to send over the network.**  
     Giao tiếp có thể nhanh hơn từ năm đến mười lần vì số byte phải truyền qua network ít hơn đáng kể.

253. **At this point, you may have a natural question.**  
     Đến đây, có thể bạn sẽ đặt ra một câu hỏi rất tự nhiên.

254. **If RPC is so much faster, why don't we use it for client-to-server communication instead of REST?**  
     Nếu RPC nhanh hơn nhiều như vậy, tại sao chúng ta không dùng nó cho giao tiếp client-to-server thay cho REST?

255. **Why do we use REST in the first place?**  
     Tại sao ngay từ đầu chúng ta lại dùng REST?

256. **The answer is that clients are incredibly diverse.**  
     Câu trả lời là các loại client vô cùng đa dạng.

257. **You have web browsers, mobile applications, and third-party developers, and they all need to understand your API without special setup.**  
     Có trình duyệt web, ứng dụng mobile và developer bên thứ ba; tất cả đều cần sử dụng được API mà không phải cài đặt đặc biệt.

258. **REST uses standard HTTP that every client already understands, passes through firewalls easily, and provides human-readable JSON that developers can debug.**  
     REST sử dụng HTTP chuẩn mà mọi client đều hiểu, dễ đi qua firewall và cung cấp JSON dễ đọc để developer debug.

259. **Those qualities are what make REST so common.**  
     Chính các đặc điểm đó khiến REST trở nên phổ biến.

260. **RPC, on the other hand, requires both sides to agree on a specific protocol and binary format.**  
     Ngược lại, RPC yêu cầu cả hai phía thống nhất một protocol và định dạng nhị phân cụ thể.

261. **That works very well when you control both ends, as you do with internal microservices.**  
     Cách này hoạt động rất tốt khi bạn kiểm soát cả hai đầu kết nối, chẳng hạn giữa các microservice nội bộ.

262. **But it becomes a nightmare with external clients that simply want to make requests.**  
     Nhưng nó có thể trở thành cơn ác mộng khi làm việc với external client chỉ muốn gửi những request đơn giản.

263. **REST is like a global language that everyone understands, even if it is not the most efficient.**  
     REST giống như một ngôn ngữ chung mà mọi bên đều hiểu, dù nó không phải lựa chọn hiệu quả nhất.

264. **RPC can serve as a highly efficient internal language for communication among your microservices.**  
     RPC có thể đóng vai trò như một ngôn ngữ nội bộ hiệu năng cao để các microservice giao tiếp với nhau.

## 11. gRPC và Protocol Buffers

265. **Coming back to our example, what is happening here?**  
     Quay lại ví dụ, điều gì đang diễn ra ở đây?

266. **We define a service, such as a ticket service, with three RPC methods.**  
     Chúng ta định nghĩa một service, chẳng hạn Ticket Service, với ba RPC method.

267. **It has `GetEvent`, `CreateBooking`, and `GetAvailableTickets`.**  
     Service này có các method `GetEvent`, `CreateBooking` và `GetAvailableTickets`.

268. **Each method receives a request message and returns a response message.**  
     Mỗi method nhận vào một request message và trả về một response message.

269. **For example, `GetEvent` receives a `GetEventRequest` containing the event ID and returns an `Event` object.**  
     Ví dụ, `GetEvent` nhận một `GetEventRequest` chứa event ID rồi trả về một object `Event`.

270. **These messages and their data types are defined with Protocol Buffers, or Protobuf, which provides a compact, strongly typed schema language.**  
     Các message và data type được định nghĩa bằng Protocol Buffers, hay Protobuf—một schema language gọn nhẹ và strongly typed.

271. **There is an example shown here.**  
     Trên màn hình đang có một ví dụ.

272. **As a developer, you define the inputs, outputs, and service methods in a `.proto` file.**  
     Với vai trò developer, bạn định nghĩa input, output và service method trong file `.proto`.

273. **gRPC then auto-generates client and server code in many different programming languages.**  
     Sau đó, gRPC tự động sinh client code và server code cho nhiều ngôn ngữ lập trình khác nhau.

274. **This is how a Python server on one machine can communicate with a Java server on another.**  
     Đây là cách một Python server trên máy này có thể giao tiếp với một Java server trên máy khác.

275. **With gRPC, the `.proto` files are used to generate strongly typed clients.**  
     Với gRPC, các file `.proto` được dùng để sinh client strongly typed.

276. **Your code can call those generated methods, which invoke the corresponding methods on the other service.**  
     Code của bạn có thể gọi các method đã được sinh ra và chúng sẽ gọi method tương ứng trên service còn lại.

277. **The response comes back as if you had called a normal function.**  
     Response được trả về giống như khi bạn gọi một function thông thường.

278. **gRPC handles the underlying network communication for you.**  
     gRPC chịu trách nhiệm xử lý toàn bộ giao tiếp network ở phía dưới.

## 12. Pagination

279. **We're almost done, but there are a couple more things I want to call out.**  
     Chúng ta gần hoàn tất rồi, nhưng vẫn còn một vài điểm tôi muốn nhấn mạnh.

280. **In an interview, follow-up questions about your API design are usually about one of two topics.**  
     Trong phỏng vấn, câu hỏi đào sâu về API design thường rơi vào một trong hai chủ đề.

281. **They are either about pagination or security—specifically authorization or authentication.**  
     Đó là pagination hoặc security, cụ thể là authorization và authentication.

282. **Let's briefly discuss each one.**  
     Hãy xem nhanh từng chủ đề.

283. **The first topic is pagination.**  
     Chủ đề đầu tiên là pagination, tức phân trang.

284. **Pagination is useful whenever an endpoint could return a large number of resources.**  
     Pagination hữu ích khi một endpoint có thể trả về số lượng resource rất lớn.

285. **For example, if we call `GET /events` and have one million events, the endpoint could return all one million records.**  
     Ví dụ, nếu gọi `GET /events` trong khi hệ thống có một triệu event, endpoint có thể trả về toàn bộ một triệu record.

286. **What's wrong with that?**  
     Cách làm đó có vấn đề gì?

287. **It produces a huge payload.**  
     Nó tạo ra một payload khổng lồ.

288. **A massive JSON payload containing all those events is slow to transfer, creates a high-latency request, and takes a long time to return.**  
     Một JSON payload khổng lồ chứa toàn bộ event sẽ truyền rất chậm, làm request có latency cao và khiến client phải chờ lâu.

289. **That is why we introduce pagination.**  
     Đó là lý do chúng ta áp dụng pagination.

290. **Pagination is what you see on websites where you click “next” to fetch each page only when you need it.**  
     Pagination là cơ chế bạn thường thấy trên website: người dùng bấm “next” và hệ thống chỉ tải từng trang khi cần.

291. **There are two types of pagination.**  
     Có hai kiểu pagination chính.

292. **The first is page-based pagination, often called offset-based pagination.**  
     Kiểu đầu tiên là page-based pagination, thường được gọi là offset-based pagination.

293. **It is the simpler approach and uses query parameters to specify which page you want and how many items it should contain.**  
     Đây là cách đơn giản hơn, sử dụng query parameter để chỉ định số trang và số item trên mỗi trang.

294. **For example, I can request the first page with 25 items.**  
     Ví dụ, tôi có thể yêu cầu trang đầu tiên gồm 25 item.

295. **In the database query, that means retrieving the first 25 items.**  
     Trong database query, điều đó có nghĩa là lấy 25 item đầu tiên.

296. **If I request page two, the database query retrieves items 26 through 50.**  
     Nếu yêu cầu trang thứ hai, database query sẽ lấy các item từ 26 đến 50.

297. **The response still contains only 25 items.**  
     Response vẫn chỉ chứa 25 item.

298. **This approach is usually good enough and is often the right answer.**  
     Cách này thường đã đủ tốt và trong nhiều trường hợp là lựa chọn phù hợp.

299. **However, problems appear when the system has a high volume of writes.**  
     Tuy nhiên, vấn đề xuất hiện khi hệ thống có lưu lượng ghi rất lớn.

300. **Imagine that new events are being inserted every second.**  
     Hãy hình dung event mới liên tục được thêm vào mỗi giây.

301. **By the time I request the second page, many new events may have been inserted before the records I saw on page one.**  
     Đến lúc tôi yêu cầu trang thứ hai, có thể nhiều event mới đã được chèn lên trước các record từng xuất hiện ở trang một.

302. **The ordering has shifted, so I may see duplicate events or receive pages that are no longer consistently sequenced.**  
     Thứ tự dữ liệu bị dịch chuyển, khiến tôi có thể thấy event trùng lặp hoặc nhận các trang không còn giữ được trình tự nhất quán.

303. **That happens because writes occurred while the client was paging through the results.**  
     Nguyên nhân là các thao tác ghi diễn ra đồng thời trong lúc client đang lần lượt đọc từng trang.

304. **This is where cursor-based pagination is useful.**  
     Đây là lúc cursor-based pagination trở nên hữu ích.

305. **Instead of a page number, cursor-based pagination uses a cursor that tells the backend where to start.**  
     Thay vì dùng số trang, cursor-based pagination sử dụng một cursor để cho backend biết cần bắt đầu từ vị trí nào.

306. **That cursor usually represents the last item received by the client.**  
     Cursor thường đại diện cho item cuối cùng mà client đã nhận.

307. **For example, imagine all events are sorted by event ID.**  
     Ví dụ, hãy hình dung toàn bộ event được sắp xếp theo event ID.

308. **The client first retrieves the first 25 events.**  
     Ban đầu, client lấy 25 event đầu tiên.

309. **The response includes those 25 events and their IDs.**  
     Response chứa 25 event đó cùng các ID tương ứng.

310. **On the next request, the client includes the ID of the last event it received as the cursor.**  
     Trong request tiếp theo, client gửi ID của event cuối cùng đã nhận làm cursor.

311. **That tells the database to return the next 25 records starting after that specific ID.**  
     Cursor cho database biết cần trả về 25 record tiếp theo bắt đầu sau ID cụ thể đó.

312. **Because the data is sorted by that stable key, newly inserted rows don't shift the boundary in the middle of the result set.**  
     Vì dữ liệu được sắp xếp theo một key ổn định, các row mới được chèn vào sẽ không làm dịch chuyển ranh giới ở giữa tập kết quả.

313. **The client simply receives the next 25 records after the supplied cursor.**  
     Client chỉ cần nhận 25 record tiếp theo sau cursor đã cung cấp.

314. **That's the basic idea behind cursor-based pagination.**  
     Đó là nguyên lý cơ bản của cursor-based pagination.

## 13. Authentication và authorization

315. **Next, let's talk briefly about security.**  
     Tiếp theo, hãy nói ngắn gọn về security.

316. **For security, it's often useful to proactively identify which endpoints require authentication.**  
     Khi trình bày về security, bạn nên chủ động chỉ rõ endpoint nào yêu cầu authentication.

317. **Think about a product such as Yelp: any user can view businesses, but only authenticated users can review one.**  
     Hãy nghĩ đến một sản phẩm như Yelp: mọi user đều có thể xem doanh nghiệp, nhưng chỉ user đã đăng nhập mới được viết review.

318. **You may simply tell the interviewer, “This endpoint requires authentication.”**  
     Bạn có thể nói thẳng với interviewer: “Endpoint này yêu cầu authentication.”

319. **I sometimes add a simple visual marker to show that an endpoint is authenticated.**  
     Đôi khi tôi thêm một ký hiệu trực quan đơn giản để cho biết endpoint cần authentication.

320. **In this example, who is allowed to call `POST /events`?**  
     Trong ví dụ này, ai được phép gọi `POST /events`?

321. **Who can create a new event?**  
     Ai có quyền tạo event mới?

322. **Only administrators can do that.**  
     Chỉ administrator mới được thực hiện thao tác này.

323. **The endpoint requires not only authentication but also authorization verifying that the user has the admin role.**  
     Endpoint không chỉ yêu cầu authentication mà còn cần authorization để xác minh user có role admin.

324. **The notation on the diagram is not proper REST syntax.**  
     Ký hiệu trên sơ đồ không phải cú pháp REST chính thức.

325. **It is just shorthand to make the requirement clear to the interviewer.**  
     Đây chỉ là cách viết tắt để giúp interviewer hiểu rõ yêu cầu.

326. **In a real system, we prove that a user is who they claim to be by authenticating them with either a JWT or a session token.**  
     Trong hệ thống thực tế, chúng ta xác minh danh tính user bằng JWT hoặc session token.

327. **In both cases, the token is placed in the HTTP request header.**  
     Trong cả hai trường hợp, token được đặt trong HTTP request header.

328. **An HTTP request has a URL, the body we discussed earlier, and headers containing key-value pairs.**  
     Một HTTP request có URL, request body đã nói ở trên và các header chứa những cặp key-value.

329. **In those headers, you include either a JWT—JSON Web Token—or a session token.**  
     Trong header, bạn gửi JWT—JSON Web Token—hoặc session token.

330. **A JWT contains JSON claims describing the user session, such as the user's name, admin role, and possibly the session expiration time.**  
     JWT chứa các JSON claim mô tả phiên của user, chẳng hạn tên, role admin và có thể cả thời điểm hết hạn của phiên.

331. **A JSON Web Token is trustworthy because it is cryptographically signed.**  
     JSON Web Token đáng tin cậy vì nó được ký bằng chữ ký mật mã.

332. **The token exists on the client device, so the server cannot blindly trust its contents.**  
     Token tồn tại trên thiết bị client, vì vậy server không thể tin tưởng nội dung của nó một cách mù quáng.

333. **We don't want a client to edit the token and change its role to something else.**  
     Chúng ta không muốn client tự sửa token rồi đổi role của mình sang một quyền khác.

334. **That is why the token includes a signature.**  
     Đó là lý do token đi kèm chữ ký.

335. **The JSON payload and its signature are sent to the server.**  
     JSON payload và chữ ký tương ứng được gửi đến server.

336. **The server verifies the signature before trusting the claims in the payload.**  
     Server xác minh chữ ký trước khi tin tưởng các claim trong payload.

337. **With a session token, the value placed in the header is just a simple opaque token.**  
     Với session token, giá trị được đặt trong header chỉ là một opaque token đơn giản.

338. **You can think of it as an ID.**  
     Có thể hình dung nó giống như một ID.

339. **The server then looks up the corresponding session information in a database.**  
     Server dùng token đó để tra cứu thông tin session tương ứng trong database.

340. **The user's role, name, and other session data can be stored in a database or cache.**  
     Role, name và dữ liệu session khác của user có thể được lưu trong database hoặc cache.

341. **The server uses the token from the header as the lookup key.**  
     Server dùng token nhận từ header làm key để tra cứu.

## 14. Không tin tưởng `userId` do client gửi lên

342. **This becomes important in an area where I often see candidates make mistakes.**  
     Điểm này trở nên đặc biệt quan trọng ở một tình huống mà tôi thường thấy ứng viên mắc lỗi.

343. **Imagine we're designing Twitter and I want to create a new tweet.**  
     Hãy hình dung chúng ta đang thiết kế Twitter và tôi muốn tạo một tweet mới.

344. **The request body contains the tweet text and the user ID of the person creating it—me.**  
     Request body chứa nội dung tweet và user ID của người tạo tweet, tức là tôi.

345. **Putting a `userId` in the body is not automatically wrong.**  
     Việc đặt `userId` trong request body không phải lúc nào cũng sai.

346. **But it is wrong to imply that this client-supplied value determines whose behalf the tweet is created on.**  
     Tuy nhiên, sẽ là sai nếu ngầm hiểu rằng giá trị do client gửi lên quyết định tweet được tạo thay mặt cho user nào.

347. **Otherwise, I could call `POST /tweets` with your user ID and create a tweet as you.**  
     Nếu vậy, tôi có thể gọi `POST /tweets` với user ID của bạn và tạo tweet dưới danh nghĩa của bạn.

348. **That would obviously be a serious security flaw.**  
     Rõ ràng đó là một lỗ hổng bảo mật nghiêm trọng.

349. **If you draw the API that way in an interview, your interviewer may assume that is how ownership is determined.**  
     Nếu trình bày API theo cách đó trong phỏng vấn, interviewer có thể hiểu rằng hệ thống đang xác định chủ sở hữu theo `userId` từ request body.

350. **A better approach is to leave `userId` out and explain verbally that `POST /tweets` creates a tweet with the supplied text.**  
     Cách tốt hơn là bỏ `userId` khỏi body và giải thích rằng `POST /tweets` tạo tweet với nội dung được cung cấp.

351. **The backend knows that I am the creator from the JWT or session token in the request header.**  
     Backend xác định tôi là người tạo dựa trên JWT hoặc session token trong request header.

## 15. Kết luận

352. **Before I let you go, if you want to practice this yourself, head over to `hellointerview.com/practice`.**  
     Trước khi kết thúc, nếu muốn tự luyện tập, bạn có thể truy cập `hellointerview.com/practice`.

353. **You can work through common interview questions, outline your API, click “Get Feedback,” and receive instant feedback on the endpoints you designed for that problem.**  
     Bạn có thể luyện các câu hỏi phỏng vấn phổ biến, trình bày API, bấm “Get Feedback” và nhận phản hồi ngay về các endpoint đã thiết kế cho bài toán đó.

354. **Of course, the practice tool isn't limited to API endpoints.**  
     Tất nhiên, công cụ luyện tập không chỉ giới hạn ở API endpoint.

355. **It covers the full delivery framework.**  
     Nó hỗ trợ toàn bộ framework trình bày bài giải.

356. **In this example, I'm working through Ticketmaster from requirements and core entities to APIs, high-level design, and deep dives, receiving personalized feedback at every step.**  
     Trong ví dụ này, tôi giải bài Ticketmaster từ requirements và core entity đến API, high-level design và deep dive, đồng thời nhận phản hồi cá nhân hóa ở từng bước.

357. **People really enjoy this feature.**  
     Người dùng thực sự yêu thích tính năng này.

358. **We receive excellent feedback about it.**  
     Chúng tôi nhận được nhiều phản hồi rất tích cực.

359. **The main criticism is, “I wish I'd known about this sooner, and you should market it better,” which is why I'm mentioning it in this YouTube video.**  
     Phản hồi mang tính phê bình phổ biến nhất là: “Ước gì tôi biết đến công cụ này sớm hơn; các bạn nên quảng bá nó tốt hơn.” Đó là lý do tôi nhắc đến nó trong video YouTube này.

360. **I hope you learned something about API design today.**  
     Tôi hy vọng hôm nay bạn đã học thêm được điều gì đó về API design.

361. **Hopefully, it was useful.**  
     Hy vọng nội dung này hữu ích với bạn.

362. **Most importantly, best of luck with your upcoming interviews.**  
     Quan trọng nhất, chúc bạn thật nhiều may mắn trong những buổi phỏng vấn sắp tới.

363. **You're going to do great.**  
     Bạn sẽ làm tốt thôi.

