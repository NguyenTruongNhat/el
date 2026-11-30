# Data Modeling trong phỏng vấn System Design

> Transcript đã được chuẩn hóa một số lỗi nhận dạng giọng nói rõ ràng về thuật ngữ kỹ thuật và tên sản phẩm. Nội dung được giữ đầy đủ theo thứ tự của nguồn.

## 1. Data modeling là gì và thực hiện ở giai đoạn nào?

1. **All right.**  
   Được rồi.

2. **Hey everybody.**  
   Chào mọi người.

3. **Today we're going to be talking about data modeling.**  
   Hôm nay chúng ta sẽ nói về data modeling.

4. **This topic has been requested a lot, and we'll discuss it specifically in the context of system design interviews.**  
   Đây là chủ đề được yêu cầu rất nhiều, và chúng ta sẽ thảo luận cụ thể trong bối cảnh phỏng vấn system design.

5. **If you found this video because you're a data engineer preparing for a dedicated data modeling interview, you're in the wrong place. Instead, we'll focus on the limited amount of information a software engineer needs for a system design interview, where you're expected to produce at least a minimal data model for your design.**  
   Nếu bạn tìm thấy video này vì đang là data engineer chuẩn bị cho một buổi phỏng vấn chuyên sâu về data modeling, thì nội dung này không phù hợp. Ở đây, chúng ta chỉ tập trung vào lượng kiến thức cần thiết cho một software engineer trong phỏng vấn system design, nơi bạn phải đưa ra ít nhất một data model tối thiểu cho thiết kế của mình.

6. **In case you're new to the channel, I'm Evan.**  
   Nếu bạn mới đến với kênh, tôi là Evan.

7. **I'm a former Meta Staff Engineer and the current co-founder of Hello Interview, where we help candidates like you prepare for upcoming interviews.**  
   Tôi từng là Staff Engineer tại Meta và hiện là đồng sáng lập Hello Interview, nơi chúng tôi giúp các ứng viên như bạn chuẩn bị cho những buổi phỏng vấn sắp tới.

8. **Check out the other videos on this channel.**  
   Hãy xem thêm các video khác trên kênh này.

9. **More importantly, head over to the website.**  
   Quan trọng hơn, hãy truy cập website.

10. **There is lots of free content and tools to help you get up to speed.**  
   Có rất nhiều nội dung và công cụ miễn phí giúp bạn nhanh chóng nắm bắt kiến thức.

11. **Let's start with the basics.**  
   Hãy bắt đầu từ những điều cơ bản.

12. **What is data modeling?**  
   Data modeling là gì?

13. **Data modeling is the process of defining how your application's data is structured, stored, and related.**  
   Data modeling là quá trình xác định dữ liệu của ứng dụng được tổ chức, lưu trữ và liên kết với nhau như thế nào.

14. **In practice, this means deciding which entities or tables exist, how you can identify or find them, and how they relate or connect to one another.**  
   Trong thực tế, điều này có nghĩa là quyết định những entity hoặc table nào tồn tại, cách định danh hoặc tìm chúng, và cách chúng liên hệ hay kết nối với nhau.

15. **This video will outline exactly how to do that.**  
   Video này sẽ trình bày chính xác cách thực hiện việc đó.

16. **The first natural question people usually ask me about data modeling in a system design interview is: when should I do the data modeling?**  
   Câu hỏi tự nhiên đầu tiên mọi người thường hỏi tôi là: trong phỏng vấn system design, khi nào nên thực hiện data modeling?

17. **That's a completely fair question.**  
   Đây là một câu hỏi hoàn toàn hợp lý.

18. **Before I answer it, let me put it in the context of the Hello Interview delivery framework.**  
   Trước khi trả lời, hãy đặt nó trong bối cảnh delivery framework của Hello Interview.

19. **If you've watched any of our other videos, you're probably very familiar with this framework by now.**  
   Nếu đã xem các video khác của chúng tôi, có lẽ bạn đã rất quen với framework này.

20. **This is the framework we suggest using to walk step by step through each phase of a system design interview.**  
   Đây là framework chúng tôi đề xuất để bạn đi từng bước qua mỗi giai đoạn của một buổi phỏng vấn system design.

21. **We suggest that you start by outlining the requirements.**  
   Chúng tôi đề xuất bắt đầu bằng việc xác định các requirement.

22. **Then outline the core entities, or the nouns of your system, followed by the API or interface.**  
   Sau đó, hãy xác định các core entity, tức các danh từ trong hệ thống, rồi đến API hoặc interface.

23. **Optionally define a data flow, then create a high-level design to satisfy the functional requirements, and finally perform deep dives to layer on the non-functional requirements and enrich the design with added complexity.**  
   Bạn có thể xác định thêm data flow, sau đó tạo high-level design để đáp ứng các functional requirement, và cuối cùng thực hiện các phần deep dive để bổ sung non-functional requirement cũng như độ phức tạp cần thiết cho thiết kế.

24. **When it comes to data modeling, it usually appears in two of these six phases.**  
   Data modeling thường xuất hiện ở hai trong sáu giai đoạn này.

25. **The first is, of course, your core entities.**  
   Giai đoạn đầu tiên đương nhiên là xác định core entity.

26. **This is where you outline the core entities, nouns, or tables of your system.**  
   Đây là lúc bạn liệt kê các core entity, danh từ hay table của hệ thống.

27. **That's the first step of your data model.**  
   Đó là bước đầu tiên của data model.

28. **What are the actual tables that I'm going to work with?**  
   Những table thực tế mà tôi sẽ làm việc cùng là gì?

29. **Later, as you work through the high-level design, satisfy functional requirements, and explain how each API endpoint will be served, you'll naturally discuss the database and the fields, columns, relationships, indexes, and other elements needed to satisfy those basic requirements.**  
   Sau đó, khi đi qua high-level design, đáp ứng các functional requirement và giải thích cách từng API endpoint được phục vụ, bạn sẽ tự nhiên đi vào database để nói về các field, column, relationship, index và những thành phần khác cần thiết cho các requirement cơ bản đó.

30. **That's when you'll outline the remaining parts of your data model.**  
   Đó là lúc bạn hoàn thiện các phần còn lại của data model.

31. **To make that more concrete, I'm going to zoom in on a complete system design interview.**  
   Để cụ thể hóa điều này, tôi sẽ phóng to một ví dụ đầy đủ về phỏng vấn system design.

32. **This is an interview for an online auction system.**  
   Đây là bài phỏng vấn thiết kế hệ thống đấu giá trực tuyến.

33. **We went through the requirements.**  
   Chúng ta đã đi qua các requirement.

34. **Here are the core entities.**  
   Đây là các core entity.

35. **For an online auction, we list an auction, an item, a bid, and a user.**  
   Với hệ thống đấu giá trực tuyến, chúng ta liệt kê `auction`, `item`, `bid` và `user`.

36. **We outlined our API, went through the high-level design, and while discussing it, we said that users need to be able to create an auction.**  
   Chúng ta đã xác định API, đi qua high-level design, rồi trong quá trình thảo luận, đặt ra yêu cầu user phải có khả năng tạo một auction.

37. **That request reaches our database, and here is what an auction looks like.**  
   Request đó đi tới database, và đây là cấu trúc của một auction.

38. **Here is how it relates to items through a foreign key, which we'll discuss in more detail shortly.**  
   Đây là cách auction liên kết với item thông qua foreign key; chúng ta sẽ nói kỹ hơn về khái niệm này sau.

39. **Here is how it relates to bids, and how bids relate to users.**  
   Đây là cách auction liên kết với bid, cũng như cách bid liên kết với user.

40. **We outline all of this in context, when it makes sense, to justify how we serve those API endpoints or satisfy those functional requirements.**  
   Chúng ta trình bày tất cả trong đúng ngữ cảnh, tại thời điểm hợp lý, để giải thích cách phục vụ các API endpoint hoặc đáp ứng các functional requirement đó.

41. **Hopefully, that's a useful example.**  
   Hy vọng đây là một ví dụ hữu ích.

## 2. Chọn loại database

42. **Before we start modeling our data, we need to identify the type of database we want to use.**  
   Trước khi bắt đầu modeling dữ liệu, chúng ta cần xác định loại database muốn sử dụng.

43. **Different databases shape how you structure your data, so this choice will have a strong effect on your model.**  
   Các loại database khác nhau định hình cách tổ chức dữ liệu khác nhau, vì vậy lựa chọn này sẽ ảnh hưởng lớn đến model.

44. **I see candidates in interviews strongly tempted to choose the most exotic database type.**  
   Trong phỏng vấn, tôi thường thấy ứng viên rất dễ bị hấp dẫn bởi những loại database khác lạ nhất.

45. **My strong suggestion is to resist this temptation.**  
   Khuyến nghị mạnh mẽ của tôi là hãy cưỡng lại xu hướng đó.

46. **More often than not, and I would say almost every time, a relational database can be justified as the right answer.**  
   Trong phần lớn trường hợp, thậm chí gần như mọi trường hợp, bạn đều có thể chứng minh relational database là lựa chọn phù hợp.

47. **Unless you have specific, detailed experience with another database type, understand exactly how it works, and have hands-on experience with it, I suggest choosing PostgreSQL.**  
   Trừ khi bạn có kinh nghiệm cụ thể, chuyên sâu với một loại database khác, hiểu chính xác cách nó hoạt động và đã thực hành nhiều với nó, tôi khuyên bạn chọn PostgreSQL.

48. **If you're learning system design from scratch or don't have much hands-on experience, just choose PostgreSQL.**  
   Nếu đang học system design từ đầu hoặc chưa có nhiều kinh nghiệm thực tế, hãy cứ chọn PostgreSQL.

49. **It's very hard to go wrong with PostgreSQL.**  
   Rất khó để lựa chọn PostgreSQL trở thành một quyết định sai.

50. **Importantly, this doesn't mean other databases aren't worth knowing. Demonstrating that you understand when they might be useful and their trade-offs can be incredibly valuable.**  
   Điều quan trọng là điều này không có nghĩa các database khác không đáng học. Việc thể hiện rằng bạn hiểu khi nào chúng hữu ích và trade-off của chúng vẫn rất có giá trị.

51. **But if you're preparing for interviews and learning from scratch, stick with PostgreSQL.**  
   Nhưng nếu đang học từ đầu để chuẩn bị phỏng vấn, hãy gắn với PostgreSQL.

52. **There are four database types shown on the screen that are worth knowing.**  
   Có bốn loại database được hiển thị trên màn hình mà bạn nên biết.

53. **We'll review them briefly at a high level because this knowledge is foundational to discussing data modeling.**  
   Chúng ta sẽ xem nhanh ở mức tổng quan vì kiến thức này là nền tảng để thảo luận về data modeling.

54. **We'll cover relational databases.**  
   Chúng ta sẽ nói về relational database.

55. **We'll quickly touch on document databases, key-value stores, and graph databases.**  
   Chúng ta cũng sẽ điểm nhanh document database, key-value store và graph database.

56. **Then we'll get into the substance of the actual modeling.**  
   Sau đó, chúng ta sẽ đi vào phần cốt lõi của việc modeling.

## 3. Relational database

57. **To show how the database type affects your model, we need a simplified example.**  
   Để thấy loại database ảnh hưởng đến model như thế nào, chúng ta cần một ví dụ đơn giản.

58. **We'll use a simplified version of Instagram that only has posts, users, and likes.**  
   Chúng ta sẽ dùng một phiên bản Instagram đơn giản, chỉ có post, user và like.

59. **We'll start with the relational database, where the model is relatively straightforward.**  
   Chúng ta bắt đầu với relational database, nơi model khá trực quan.

60. **You'll have three distinct tables.**  
   Bạn sẽ có ba table riêng biệt.

61. **There is one table for each entity listed in the core entity section.**  
   Mỗi entity đã liệt kê trong phần core entity sẽ có một table.

62. **You'll have a user table.**  
   Bạn sẽ có một table `users`.

63. **It will have an ID as its primary key.**  
   Table này có `id` làm primary key.

64. **You'll also have a post table with a foreign key to the ID of the user who posted it.**  
   Bạn cũng sẽ có table `posts` với foreign key trỏ tới `id` của user đã đăng post đó.

65. **We'll discuss primary and foreign keys later, but I'm calling them out now so you can see the relationships.**  
   Chúng ta sẽ nói thêm về primary key và foreign key sau, nhưng tôi chỉ ra ngay ở đây để bạn thấy các relationship.

66. **You'll then have a likes table with foreign keys to both the user doing the liking and the post being liked.**  
   Tiếp theo là table `likes` với foreign key trỏ tới cả user thực hiện hành động like và post được like.

67. **This structure and set of relationships are important because they prevent orphaned data and make complex queries straightforward.**  
   Cấu trúc cùng tập relationship này rất quan trọng vì chúng ngăn dữ liệu mồ côi và giúp các query phức tạp trở nên trực quan.

68. **This is one reason relational databases are often the go-to choice in system design interviews and system design in general.**  
   Đây là một lý do relational database thường là lựa chọn mặc định trong phỏng vấn system design cũng như trong thiết kế hệ thống nói chung.

## 4. Document database

69. **Next, you have document databases such as MongoDB or Firestore.**  
   Tiếp theo là document database như MongoDB hoặc Firestore.

70. **Instead of separate tables, document databases store data as JSON-like documents or collections with very flexible schemas.**  
   Thay vì các table riêng biệt, document database lưu dữ liệu dưới dạng document hoặc collection giống JSON với schema rất linh hoạt.

71. **That's the key characteristic here.**  
   Đây là đặc điểm cốt lõi.

72. **I've taken the same data from the PostgreSQL relational database example above and displayed it differently here.**  
   Tôi lấy đúng dữ liệu từ ví dụ relational database PostgreSQL phía trên và biểu diễn theo cách khác ở đây.

73. **Instead of three separate tables, we're embedding the post data directly into the user information.**  
   Thay vì ba table riêng biệt, chúng ta nhúng trực tiếp dữ liệu post vào thông tin user.

74. **If you want to load John and his posts, you'll load a single document and get all of that data.**  
   Nếu muốn tải John cùng các post của anh ấy, bạn chỉ cần tải một document và nhận được toàn bộ dữ liệu đó.

75. **We could have modeled the inverse as well.**  
   Chúng ta cũng có thể modeling theo chiều ngược lại.

76. **We could have posts containing the user information, and that would also be fine.**  
   Chúng ta có thể để post chứa thông tin user, và cách đó cũng hợp lệ.

77. **A document database also doesn't force you to denormalize or embed data as I've done here.**  
   Document database cũng không bắt buộc bạn phải denormalize hoặc nhúng dữ liệu như ví dụ này.

78. **You could still have three separate collections: posts, users, and likes, just like the tables above.**  
   Bạn vẫn có thể tạo ba collection riêng biệt là `posts`, `users` và `likes`, giống các table phía trên.

79. **Document databases are often shown with embedded data because, traditionally at least, they don't support joins as robustly as relational databases do.**  
   Document database thường được minh họa bằng dữ liệu nhúng vì ít nhất theo truyền thống, khả năng hỗ trợ join của chúng không mạnh bằng relational database.

80. **Some of you may correctly be thinking, “Wait a minute, Evan, that's not entirely true.”**  
   Một số bạn có thể đang nghĩ rất đúng rằng: “Khoan đã, Evan, điều đó không hoàn toàn chính xác.”

81. **Plenty of document databases support at least some form of joins, and you're absolutely right.**  
   Nhiều document database hỗ trợ ít nhất một dạng join nào đó, và bạn hoàn toàn đúng.

82. **That is true.**  
   Điều đó là đúng.

83. **But historically, this is why more information was typically embedded in a single document: document databases lacked join support, or at least support as robust as relational databases.**  
   Nhưng xét theo lịch sử, đây là lý do người ta thường nhúng nhiều thông tin hơn vào một document: document database thiếu hỗ trợ join, hoặc ít nhất khả năng hỗ trợ không mạnh bằng relational database.

84. **All of that aside, when would you use a document database in a system design interview?**  
   Bỏ qua các chi tiết trên, khi nào bạn nên dùng document database trong phỏng vấn system design?

85. **I'm going to give you a hot take.**  
   Tôi sẽ đưa ra một quan điểm khá thẳng thắn.

86. **The main reason to choose a document database is typically that you want schema flexibility.**  
   Lý do chính để chọn document database thường là bạn cần schema linh hoạt.

87. **You don't know what you'll need to add to this database next.**  
   Bạn không biết tiếp theo sẽ cần bổ sung gì vào database này.

88. **Running an entirely new migration on a SQL database with all those constraints is expensive.**  
   Việc chạy một migration hoàn toàn mới trên SQL database với tất cả constraint đó sẽ tốn kém.

89. **With a document database, we simply add a new key-value pair to all the documents.**  
   Với document database, chúng ta chỉ cần thêm một cặp key-value mới vào các document.

90. **It's flexible.**  
   Cách này linh hoạt.

91. **It's easy.**  
   Cách này dễ thực hiện.

92. **But in a system design interview, you've explicitly narrowed the functional requirements because you only have limited time.**  
   Nhưng trong phỏng vấn system design, bạn đã chủ động thu hẹp functional requirement vì thời gian có hạn.

93. **You've agreed on that narrow scope with your interviewer, and this is what you'll design for the next 35 to 45 minutes.**  
   Bạn đã thống nhất phạm vi hẹp đó với interviewer, và đây là hệ thống bạn sẽ thiết kế trong 35 đến 45 phút tiếp theo.

94. **Therefore, almost by definition, the schema won't evolve unless your interviewer explicitly introduces that requirement, which not many do.**  
   Vì vậy, gần như theo đúng định nghĩa của bài toán, schema sẽ không thay đổi trừ khi interviewer chủ động đưa thêm yêu cầu đó, mà điều này không thường xảy ra.

95. **In the real world, schema flexibility may make sense because you don't know which requirements will appear later.**  
   Trong thực tế, schema linh hoạt có thể hợp lý vì bạn không biết requirement nào sẽ xuất hiện sau này.

96. **Leaving room for that flexibility can make sense there.**  
   Việc chừa không gian cho sự linh hoạt đó có thể hợp lý trong thực tế.

97. **In a system design interview, I think it's less relevant, which neutralizes one of the main reasons to choose a document database over a relational database.**  
   Trong phỏng vấn system design, yếu tố này ít liên quan hơn, nên một trong những lý do chính để chọn document database thay vì relational database gần như bị loại bỏ.

98. **Again, unless you have extensive experience here, as some of you may, use a relational database or PostgreSQL instead.**  
   Một lần nữa, trừ khi bạn có nhiều kinh nghiệm trong lĩnh vực này, hãy chọn relational database, cụ thể là PostgreSQL.

## 5. Key-value store

99. **Key-value stores are the simplest database model to understand.**  
   Key-value store là database model dễ hiểu nhất.

100. **You simply store values and fetch them using an exact key match.**  
   Bạn chỉ cần lưu value và lấy lại bằng cách khớp chính xác key.

101. **They're just key-value pairs.**  
   Chúng đơn giản là các cặp key-value.

102. **It's like a giant hash map where you can only look things up by key.**  
   Nó giống một hash map khổng lồ, nơi bạn chỉ có thể tra cứu dữ liệu bằng key.

103. **For our Instagram example, you might store user data with a key such as `user:1`, which returns all of that user's information.**  
   Trong ví dụ Instagram, bạn có thể lưu dữ liệu user với key như `user:1`, và key đó trả về toàn bộ thông tin của user.

104. **Post data might use a key such as `post:123`.**  
   Dữ liệu post có thể dùng key như `post:123`.

105. **That key returns all the information for the given post.**  
   Key đó trả về toàn bộ thông tin của post tương ứng.

106. **Key-value stores are extremely fast because lookups are so simple, but they're also quite limited.**  
   Key-value store cực kỳ nhanh vì thao tác lookup rất đơn giản, nhưng cũng khá hạn chế.

107. **You can't run queries such as “find all posts from the last week” or “get posts by users I follow.”**  
   Bạn không thể chạy các query như “tìm mọi post trong tuần trước” hoặc “lấy post của những user tôi follow”.

108. **You can only fetch data based on an exact key match.**  
   Bạn chỉ có thể lấy dữ liệu dựa trên key khớp chính xác.

109. **This means you typically denormalize heavily and duplicate data across multiple keys, a concept we'll discuss more shortly.**  
   Điều này có nghĩa bạn thường phải denormalize mạnh và sao chép dữ liệu qua nhiều key; chúng ta sẽ nói thêm về khái niệm này sau.

110. **This is similar to what we discussed for the common document database case.**  
   Cách này tương tự trường hợp document database phổ biến vừa đề cập.

111. **If you want to load a collection of recent posts, you may need a key such as `recent_posts` that you update every time someone posts.**  
   Nếu muốn tải một tập các post gần đây, bạn có thể cần key như `recent_posts` và cập nhật nó mỗi khi có người đăng bài.

112. **Now the post data has been duplicated.**  
   Lúc này, dữ liệu post đã bị sao chép.

113. **It exists in its normal location under a key such as `post:1`.**  
   Dữ liệu vẫn tồn tại ở vị trí thông thường dưới key như `post:1`.

114. **It has also been added to the list of recent posts.**  
   Đồng thời, dữ liệu đó cũng được thêm vào danh sách post gần đây.

115. **Hopefully, you're following the idea.**  
   Hy vọng bạn đang theo kịp ý tưởng này.

116. **The obvious example where key-value stores are extremely valuable is a cache such as Redis, which is perfect for storing hot data, typically in front of a database as shown here.**  
   Ví dụ rõ ràng về nơi key-value store rất hữu ích là cache như Redis, vốn rất phù hợp để lưu hot data, thường nằm phía trước database như minh họa ở đây.

117. **There are also primary databases such as DynamoDB, which is fundamentally a key-value database with many document-like features layered on top.**  
   Cũng có primary database như DynamoDB, về bản chất là key-value database nhưng bổ sung nhiều tính năng giống document database.

118. **So DynamoDB is a key-value document store that sits somewhere between the two models we just described.**  
   Vì vậy, DynamoDB là một key-value document store nằm đâu đó giữa hai model vừa mô tả.

119. **Why does all this matter?**  
   Tại sao tất cả những điều này lại quan trọng?

120. **Evan, bring it back to interviews, right?**  
   Evan, hãy quay lại bối cảnh phỏng vấn nhé?

121. **In practice, you'll rarely use a pure key-value store as your primary database.**  
   Trong thực tế, bạn hiếm khi dùng một key-value store thuần túy làm primary database.

122. **But you'll certainly put one in front of your database as a fast key-value cache.**  
   Nhưng bạn chắc chắn có thể đặt nó phía trước database để làm một key-value cache tốc độ cao.

123. **In this example, I have my server.**  
   Trong ví dụ này, tôi có một server.

124. **All my data is stored in a relational database, but perhaps I also need users' feeds.**  
   Toàn bộ dữ liệu được lưu trong relational database, nhưng có thể tôi cũng cần lưu feed của user.

125. **Those feeds are stored here.**  
   Các feed đó được lưu ở đây.

126. **The feed for user 123 uses that user identifier as its key.**  
   Feed của user `123` sử dụng định danh user đó làm key.

127. **Its value contains all the post information needed for that feed.**  
   Value của key chứa toàn bộ thông tin post cần thiết cho feed đó.

128. **You'll notice that the data is replicated.**  
   Bạn sẽ thấy dữ liệu được sao chép.

129. **The same data exists both here and in the primary database.**  
   Cùng một dữ liệu tồn tại cả ở đây lẫn trong primary database.

130. **But this provides a very fast, usually in-memory lookup for retrieving a user's feed.**  
   Đổi lại, cách này cung cấp thao tác lookup rất nhanh, thường là in-memory, để lấy feed của user.

131. **A key-value store doesn't replace the relational database; it complements the relational database or whatever primary database you use.**  
   Key-value store không thay thế relational database; nó bổ trợ cho relational database hoặc bất kỳ primary database nào bạn sử dụng.

## 6. Wide-column database

132. **Next are wide-column databases, which I just realized I didn't include in the list above.**  
   Tiếp theo là wide-column database, loại mà tôi vừa nhận ra đã không đưa vào danh sách phía trên.

133. **So, apologies to wide-column databases.**  
   Vì vậy, xin lỗi wide-column database.

134. **I'll admit that they're probably the hardest to understand because they break your intuition a little, but I think we can explain them simply.**  
   Tôi thừa nhận đây có lẽ là loại khó hiểu nhất vì nó hơi đi ngược trực giác, nhưng chúng ta vẫn có thể giải thích khá đơn giản.

135. **The key concept in a wide-column database is called a column family.**  
   Khái niệm cốt lõi của wide-column database được gọi là column family.

136. **Instead of having fixed columns for every row as in a relational database, the structure is much more flexible.**  
   Thay vì có các column cố định cho mọi row như relational database, cấu trúc này linh hoạt hơn nhiều.

137. **Each row can have completely different columns.**  
   Mỗi row có thể có các column hoàn toàn khác nhau.

138. **Let that sink in.**  
   Hãy dừng lại một chút để hiểu rõ điều đó.

139. **Each row can have completely different columns.**  
   Mỗi row thực sự có thể có các column hoàn toàn khác nhau.

140. **In our Instagram example, the row represents `user:1`, and its column family is `posts`.**  
   Trong ví dụ Instagram, row đại diện cho `user:1`, còn column family là `posts`.

141. **Within that column family, each post gets its own column.**  
   Bên trong column family đó, mỗi post có một column riêng.

142. **These are two additional columns, one for each post associated with user 1.**  
   Đây là hai column bổ sung, mỗi column tương ứng với một post của user 1.

143. **This may seem unusual and break your intuition, but the motivation is actually quite clever: it's designed to support massive write volume.**  
   Cách này có thể trông lạ và đi ngược trực giác, nhưng động cơ thiết kế khá thông minh: nó nhằm hỗ trợ write volume cực lớn.

144. **It makes writes incredibly fast because you're always appending new columns rather than updating existing data.**  
   Nó giúp thao tác write cực nhanh vì bạn luôn append column mới thay vì update dữ liệu hiện có.

145. **There's no need to modify existing data or seek the location or page that must be updated; you can always append at the end.**  
   Bạn không cần sửa dữ liệu hiện có, cũng không phải tìm vị trí hay page cần update; chỉ cần append vào cuối.

146. **Because of this, wide-column databases are ideal for data with many writes arriving quickly where you don't regularly need ordered queries.**  
   Vì vậy, wide-column database phù hợp với dữ liệu có rất nhiều write đến nhanh và không thường xuyên cần query theo thứ tự.

147. **Examples include time-series data, event logging, scenarios where old data is rarely updated such as IoT sensors, and perhaps analytical workloads.**  
   Ví dụ gồm time-series data, event logging, các tình huống dữ liệu cũ hiếm khi được update như IoT sensor, và có thể cả analytical workload.

148. **Those are all places where wide-column databases make sense.**  
   Đây đều là những trường hợp wide-column database có ý nghĩa.

149. **For an interview, unless you see a case with enormous write volume, you probably won't choose this option.**  
   Trong phỏng vấn, trừ khi thấy một trường hợp có write volume khổng lồ, có lẽ bạn sẽ không chọn phương án này.

150. **Even with enormous write volume, there are other approaches, such as placing a queue in front and batching writes.**  
   Ngay cả khi write volume rất lớn, vẫn có các cách khác như đặt queue phía trước và batch các write.

151. **It depends on the problem.**  
   Lựa chọn phụ thuộc vào bài toán.

152. **But massive write volume is the situation where you may want to choose and learn more about wide-column databases.**  
   Tuy nhiên, write volume rất lớn là tình huống bạn có thể cân nhắc chọn và tìm hiểu thêm về wide-column database.

## 7. Graph database

153. **Last and, frankly, least—at least in my opinion—are graph databases.**  
   Cuối cùng và, nói thẳng ra, kém quan trọng nhất theo quan điểm của tôi là graph database.

154. **Graph databases store data as nodes and edges.**  
   Graph database lưu dữ liệu dưới dạng node và edge.

155. **In our Instagram example, users are nodes.**  
   Trong ví dụ Instagram, user là các node.

156. **They connect through edges representing `posted` or `liked` relationships to another node, which is the post.**  
   Chúng kết nối qua các edge biểu diễn relationship `posted` hoặc `liked` tới một node khác là post.

157. **My strong recommendation is to never use graph databases in an interview.**  
   Khuyến nghị mạnh mẽ của tôi là không bao giờ dùng graph database trong phỏng vấn.

158. **I consider this a common mistake, mostly among junior candidates: they hear a problem that may involve a graph and immediately assume they need a graph database.**  
   Tôi xem đây là một lỗi phổ biến, chủ yếu ở ứng viên junior: họ nghe thấy bài toán có thể liên quan đến graph và lập tức cho rằng cần graph database.

159. **Classic examples include social networks such as Instagram or recommendation engines, where graphs make sense.**  
   Các ví dụ kinh điển gồm social network như Instagram hoặc recommendation engine, nơi graph có vẻ hợp lý.

160. **But here's a fun fact.**  
   Nhưng đây là một thông tin thú vị.

161. **Even Facebook models its social graph using MySQL, which is simply a relational SQL database.**  
   Ngay cả Facebook cũng modeling social graph bằng MySQL, vốn chỉ là một relational SQL database.

162. **If that's good enough for the largest social network in the world, it's probably good enough for your interview.**  
   Nếu cách đó đủ tốt cho social network lớn nhất thế giới, thì có lẽ cũng đủ tốt cho bài phỏng vấn của bạn.

163. **Following the recurring theme, I would avoid graph databases altogether and stick with a relational database.**  
   Theo chủ đề xuyên suốt từ đầu, tôi sẽ tránh hoàn toàn graph database và tiếp tục dùng relational database.

## 8. Guided Practice của Hello Interview

164. **Before we continue, let me quickly tell you about the most popular feature on HelloInterview.com: Guided Practice.**  
   Trước khi tiếp tục, hãy để tôi giới thiệu nhanh tính năng phổ biến nhất trên HelloInterview.com: Guided Practice.

165. **It's an interactive tool that lets you practice system design interviews step by step using the Hello Interview delivery framework.**  
   Đây là công cụ tương tác cho phép bạn luyện phỏng vấn system design từng bước bằng delivery framework của Hello Interview.

166. **You'll work through everything from non-functional requirements, core entities, and API routes to the high-level design and deep dives, drawing on the whiteboard and narrating your response while receiving real-time feedback on what you're doing well and where you can improve from a model that Stephan and I have spent hundreds of hours tuning.**  
   Bạn sẽ đi qua mọi phần, từ non-functional requirement, core entity và API route cho đến high-level design và deep dive; vừa vẽ trên whiteboard, vừa trình bày câu trả lời, đồng thời nhận feedback theo thời gian thực về điểm làm tốt và điểm cần cải thiện từ một model mà Stephan và tôi đã dành hàng trăm giờ tinh chỉnh.

167. **We've expanded the library to 25 of the most common system design interview questions, and we're constantly adding more.**  
   Chúng tôi đã mở rộng thư viện lên 25 câu hỏi phỏng vấn system design phổ biến nhất và vẫn liên tục bổ sung.

168. **Candidates absolutely love this feature.**  
   Các ứng viên thực sự rất thích tính năng này.

169. **I think you will too.**  
   Tôi nghĩ bạn cũng sẽ thích.

170. **Check it out at HelloInterview.com.**  
   Hãy dùng thử tại HelloInterview.com.

171. **The link will be in the description.**  
   Link sẽ nằm trong phần mô tả.

## 9. Ba yếu tố định hướng thiết kế schema

172. **Now that we've covered the database types, let's talk about actually designing the schema.**  
   Sau khi đã tìm hiểu các loại database, hãy nói về cách thực sự thiết kế schema.

173. **In an interview, I ground all of my decisions in three key factors, and I suggest you use a similar approach.**  
   Trong phỏng vấn, tôi đặt mọi quyết định dựa trên ba yếu tố cốt lõi và đề xuất bạn áp dụng cách tương tự.

174. **You should already have defined these factors during requirements gathering or API design.**  
   Bạn đáng ra đã xác định các yếu tố này trong giai đoạn thu thập requirement hoặc thiết kế API.

175. **The first factor is data volume.**  
   Yếu tố đầu tiên là data volume.

176. **This determines where your data will physically live.**  
   Yếu tố này quyết định dữ liệu sẽ tồn tại vật lý ở đâu.

177. **If you're building a social media app with millions or billions of users, as with Instagram, you'll probably need to spread that data across multiple systems.**  
   Nếu đang xây dựng ứng dụng social media có hàng triệu hoặc hàng tỷ user như Instagram, có lẽ bạn cần phân tán dữ liệu qua nhiều hệ thống.

178. **This will drive how you design your schema.**  
   Điều này sẽ định hướng cách bạn thiết kế schema.

179. **It will affect how you design your schema.**  
   Nó sẽ tác động đến thiết kế schema của bạn.

180. **The second factor is your access patterns.**  
   Yếu tố thứ hai là access pattern.

181. **This usually comes from your API, and it's probably the most important factor.**  
   Yếu tố này thường xuất phát từ API và có lẽ là yếu tố quan trọng nhất.

182. **How will your data be queried?**  
   Dữ liệu sẽ được query như thế nào?

183. **A news feed that loads recent posts from followed users suggests that you'll want to denormalize the data or create a specific index so the query can be very fast.**  
   Một news feed tải các post gần đây của những user đang follow cho thấy bạn có thể cần denormalize dữ liệu hoặc tạo index cụ thể để query chạy rất nhanh.

184. **As I said, this comes naturally from the APIs you've defined.**  
   Như đã nói, yếu tố này được suy ra một cách tự nhiên từ các API bạn đã xác định.

185. **Ask yourself which queries each endpoint must support and how to make them fast enough for a good user experience.**  
   Hãy tự hỏi mỗi endpoint phải hỗ trợ những query nào và làm sao để chúng đủ nhanh nhằm mang lại user experience tốt.

186. **The third factor is consistency requirements.**  
   Yếu tố thứ ba là consistency requirement.

187. **This determines how tightly coupled your data can be.**  
   Yếu tố này quyết định dữ liệu có thể được gắn kết chặt đến mức nào.

188. **Financial transactions need strong consistency.**  
   Giao dịch tài chính cần strong consistency.

189. **Therefore, you'd keep related data in the same database, while a user's activity feed can tolerate some eventual consistency.**  
   Vì vậy, bạn sẽ giữ dữ liệu liên quan trong cùng một database, trong khi activity feed của user có thể chấp nhận một mức eventual consistency.

190. **You could distribute that feed data across separate systems, perhaps even a cache like the key-value store we described earlier.**  
   Bạn có thể phân tán dữ liệu feed qua các hệ thống riêng biệt, thậm chí có thể dùng cache như key-value store đã mô tả trước đó.

191. **Next, we'll cover techniques such as entities, keys, normalization, and indexing—the concepts we've been discussing throughout.**  
   Tiếp theo, chúng ta sẽ đi qua các kỹ thuật như entity, key, normalization và indexing, tức những khái niệm đã được nhắc đến xuyên suốt.

192. **These are simply tools and techniques used to address those three key factors.**  
   Đây chỉ là các công cụ và kỹ thuật dùng để xử lý ba yếu tố cốt lõi đó.

## 10. Primary key, foreign key và constraint

193. **Let's talk about structuring your data within tables.**  
   Hãy nói về cách tổ chức dữ liệu bên trong các table.

194. **This comes down to understanding two fundamental concepts.**  
   Việc này phụ thuộc vào việc hiểu hai khái niệm nền tảng.

195. **The first concepts are the primary key and the foreign key.**  
   Hai khái niệm đầu tiên là primary key và foreign key.

196. **A primary key is simply a unique identifier for each record in a table.**  
   Primary key đơn giản là định danh duy nhất cho mỗi record trong table.

197. **It's that simple.**  
   Chỉ đơn giản như vậy.

198. **You can think of it like a Social Security number.**  
   Bạn có thể hình dung nó giống số an sinh xã hội.

199. **Every user in a user table gets exactly one primary key.**  
   Mỗi user trong table `users` có đúng một primary key.

200. **No two users can have the same one.**  
   Không có hai user nào được có cùng một primary key.

201. **In our user table, `user_id` would be the primary key, and it could be a randomly generated ID or a monotonically increasing ID.**  
   Trong table `users`, `user_id` sẽ là primary key; nó có thể là ID được tạo ngẫu nhiên hoặc ID tăng đơn điệu.

202. **What matters is that it's unique.**  
   Điều quan trọng là nó phải duy nhất.

203. **Foreign keys, on the other hand, are how we create relationships between tables.**  
   Ngược lại, foreign key là cách chúng ta tạo relationship giữa các table.

204. **A foreign key is a field in one table that points to the primary key of another table.**  
   Foreign key là một field trong table này trỏ tới primary key của table khác.

205. **In the post table, we'd have `user_id` as a foreign key because it enforces the relationship that the post belongs to that user.**  
   Trong table `posts`, chúng ta có `user_id` làm foreign key vì nó thực thi relationship rằng post thuộc về user đó.

206. **Why do primary keys and foreign keys matter?**  
   Tại sao primary key và foreign key lại quan trọng?

207. **Primary keys ensure that we can always uniquely identify any record.**  
   Primary key đảm bảo chúng ta luôn có thể định danh duy nhất bất kỳ record nào.

208. **Foreign keys enforce what's called referential integrity.**  
   Foreign key thực thi khái niệm gọi là referential integrity.

209. **That's a technical way of saying the database won't let you create a post that references a user who doesn't exist.**  
   Nói đơn giản, database sẽ không cho phép bạn tạo một post tham chiếu tới user không tồn tại.

210. **You can't create a post by an unknown user.**  
   Bạn không thể tạo post được viết bởi một user không xác định.

211. **That's what foreign keys enforce.**  
   Đó là điều foreign key thực thi.

212. **In the actual interview, you usually want to call out your primary and foreign keys.**  
   Trong buổi phỏng vấn thực tế, bạn thường nên chỉ rõ primary key và foreign key.

213. **For Instagram, it would look like this.**  
   Với Instagram, model sẽ trông như sau.

214. **The users table has `id` as its primary key and no foreign keys.**  
   Table `users` có `id` làm primary key và không có foreign key.

215. **For posts, `id` is the primary key, and `user_id` is a foreign key to `id` in the users table.**  
   Với table `posts`, `id` là primary key và `user_id` là foreign key trỏ tới `id` trong table `users`.

216. **Right?**  
   Đúng chứ?

217. **This tells us who created the post.**  
   Relationship này cho biết ai đã tạo post.

218. **For likes and comments, you'll have foreign keys to both `user_id` and `post_id`.**  
   Với like và comment, bạn sẽ có foreign key tới cả `user_id` lẫn `post_id`.

219. **The user ID identifies who is liking, and the post ID identifies the post being liked.**  
   User ID xác định ai thực hiện like, còn post ID xác định post được like.

220. **Comments follow a similar pattern: the person who wrote the comment and the post on which it was written.**  
   Comment cũng theo mô hình tương tự: người viết comment và post nơi comment được viết.

221. **You can see how these relationships are maintained.**  
   Bạn có thể thấy cách các relationship này được duy trì.

222. **I often see candidates get tripped up trying to memorize and recite whether relationships are one-to-many or many-to-many.**  
   Tôi thường thấy ứng viên mắc kẹt khi cố ghi nhớ và đọc lại relationship nào là one-to-many hay many-to-many.

223. **Many textbooks emphasize that this is important.**  
   Nhiều sách giáo khoa nhấn mạnh rằng việc này quan trọng.

224. **In my opinion, it adds unnecessary confusion, as shown by how confused candidates often become when trying to recite it.**  
   Theo tôi, nó tạo thêm sự rối rắm không cần thiết, thể hiện qua việc ứng viên thường bối rối khi cố đọc lại các thuật ngữ đó.

225. **Instead, focus on defining your foreign keys clearly, and the relationships will become obvious.**  
   Thay vào đó, hãy tập trung xác định foreign key thật rõ ràng; các relationship sẽ tự trở nên hiển nhiên.

226. **When you say the posts table has a `user_id` foreign key pointing to users, it's immediately clear that one user can have many posts.**  
   Khi nói table `posts` có foreign key `user_id` trỏ tới `users`, ta lập tức hiểu một user có thể có nhiều post.

227. **When you say the likes table has both `user_id` and `post_id` foreign keys, it's clear that users can like many posts and posts can be liked by many users.**  
   Khi nói table `likes` có cả foreign key `user_id` và `post_id`, ta hiểu user có thể like nhiều post và một post có thể được nhiều user like.

228. **My point is: don't get caught up in the terminology.**  
   Ý của tôi là đừng quá mắc kẹt vào thuật ngữ.

229. **Be explicit about your foreign keys and let the relationships speak for themselves.**  
   Hãy trình bày foreign key rõ ràng và để các relationship tự nói lên ý nghĩa của chúng.

230. **The final concept here is that you can add constraints.**  
   Khái niệm cuối cùng ở đây là bạn có thể bổ sung constraint.

231. **Constraints can enforce that column values are not null, are unique within the table, or satisfy a check; they enforce correctness at the database level.**  
   Constraint có thể đảm bảo value của column không được null, phải unique trong table hoặc phải vượt qua một điều kiện check; chúng thực thi tính đúng đắn ở cấp database.

232. **A very common example is that emails should be unique.**  
   Một ví dụ rất phổ biến là email phải unique.

233. **I've placed this example here to bring us back to the system design interview.**  
   Tôi đặt ví dụ này ở đây để đưa chúng ta trở lại bối cảnh phỏng vấn system design.

234. **Imagine you're creating the high-level design during the interview.**  
   Hãy tưởng tượng bạn đang tạo high-level design trong buổi phỏng vấn.

235. **You reach this point and add a database.**  
   Bạn đến bước này và thêm một database.

236. **You explain to the interviewer which database you're going to use—in our case, PostgreSQL.**  
   Bạn giải thích cho interviewer loại database sẽ sử dụng; trong trường hợp này là PostgreSQL.

237. **Then you might move into the data model.**  
   Sau đó, bạn có thể chuyển sang data model.

238. **I'm going to have a posts table.**  
   Tôi sẽ có một table `posts`.

239. **The posts table will have `post_id` as its primary key and `user_id` as a foreign key.**  
   Table `posts` sẽ có `post_id` làm primary key và `user_id` làm foreign key.

240. **The users table looks like this, with a unique constraint on email, followed by the comments table, and so on.**  
   Table `users` có cấu trúc như thế này với unique constraint trên email, tiếp theo là table `comments`, v.v.

241. **For what it's worth, you don't always have to write out the foreign key.**  
   Thực tế, bạn không phải lúc nào cũng cần ghi rõ foreign key.

242. **I typically don't because it's implied.**  
   Tôi thường không ghi vì relationship đã được ngầm hiểu.

243. **If I have `user_id` here and `user_id` there, the foreign key relationship is quite clear, but in a more junior interview it's good to be explicit.**  
   Nếu tôi có `user_id` ở đây và `user_id` ở table kia, relationship qua foreign key đã khá rõ; tuy nhiên, trong buổi phỏng vấn cấp junior, trình bày tường minh vẫn tốt hơn.

244. **You can write your keys and constraints directly next to the columns as you list them during the interview, alongside the database in your high-level design.**  
   Bạn có thể ghi key và constraint ngay bên cạnh các column khi liệt kê chúng trong buổi phỏng vấn, sát với database trong high-level design.

## 11. Normalization và denormalization

245. **I've mentioned normalization and denormalization several times, so it's time to define them.**  
   Tôi đã nhắc đến normalization và denormalization vài lần, nên giờ là lúc định nghĩa chúng.

246. **Normalization means storing each piece of information in exactly one location.**  
   Normalization nghĩa là mỗi phần thông tin chỉ được lưu ở đúng một vị trí.

247. **User data lives only in the users table and isn't duplicated across other tables.**  
   Dữ liệu user chỉ tồn tại trong table `users` và không bị sao chép sang table khác.

248. **This prevents anomalies where you update a user's email in one place but forget to update it somewhere else.**  
   Cách này ngăn anomaly khi bạn update email của user ở một nơi nhưng quên update ở nơi khác.

249. **Such anomalies lead to inconsistent data.**  
   Những anomaly như vậy dẫn tới dữ liệu không nhất quán.

250. **Denormalization is the opposite.**  
   Denormalization là điều ngược lại.

251. **It deliberately duplicates data across tables, almost always for performance reasons.**  
   Nó chủ động sao chép dữ liệu qua nhiều table, gần như luôn vì lý do performance.

252. **In our example, we have a users table and a posts table.**  
   Trong ví dụ, chúng ta có table `users` và table `posts`.

253. **This is the normalized form.**  
   Đây là dạng đã được normalize.

254. **You can see there is no duplicate data.**  
   Bạn có thể thấy không có dữ liệu bị trùng lặp.

255. **Suppose that whenever we fetch a post, we always want to query the associated user information as well.**  
   Giả sử mỗi khi lấy một post, chúng ta luôn muốn query cả thông tin user liên quan.

256. **One theoretical approach—and be careful, because I warn against it—is to put all of that data in the same table.**  
   Một cách về mặt lý thuyết, nhưng cần thận trọng vì tôi không khuyến khích, là đưa toàn bộ dữ liệu vào cùng một table.

257. **That would be the denormalized version shown here.**  
   Đó là phiên bản denormalized được minh họa ở đây.

258. **Each post contains information about its author, including the username and email.**  
   Mỗi post chứa thông tin về tác giả, gồm username và email.

259. **As noted, if you update John's email here but don't update it there, you may run into problems.**  
   Như đã chỉ ra, nếu update email của John ở đây nhưng không update ở chỗ kia, bạn có thể gặp vấn đề.

260. **The trade-off is quite clear.**  
   Trade-off ở đây khá rõ ràng.

261. **Normalization keeps data consistent, but it requires joins.**  
   Normalization giữ dữ liệu nhất quán nhưng yêu cầu join.

262. **We have to join these two tables.**  
   Chúng ta phải join hai table này.

263. **Denormalization makes reads faster, but it can create consistency problems when data changes.**  
   Denormalization giúp read nhanh hơn nhưng có thể tạo ra vấn đề consistency khi dữ liệu thay đổi.

264. **In a system design interview, I suggest always starting with a clean, normalized model like this one.**  
   Trong phỏng vấn system design, tôi đề xuất luôn bắt đầu bằng một model sạch và normalized như thế này.

265. **Only denormalize when you have a specific performance need that can't be met by indexing, which we'll cover shortly, or another approach.**  
   Chỉ denormalize khi có nhu cầu performance cụ thể mà indexing, hoặc một cách khác, không thể đáp ứng; chúng ta sẽ nói về indexing ngay sau đây.

266. **If you denormalize, it's often best to put the denormalized data in a cache.**  
   Nếu denormalize, thường tốt nhất là đặt dữ liệu denormalized trong cache.

267. **For example, you can keep normalized posts and users tables but store a denormalized version in the cache, accepting some eventual consistency to serve user feeds very quickly.**  
   Ví dụ, bạn có thể giữ các table `posts` và `users` ở dạng normalized nhưng lưu một phiên bản denormalized trong cache, chấp nhận một mức eventual consistency để phục vụ feed của user rất nhanh.

## 12. Indexing

268. **Next, let's talk about indexing.**  
   Tiếp theo, hãy nói về indexing.

269. **Usually, the first step for making data access faster isn't to denormalize but to add indexes.**  
   Thông thường, bước đầu tiên để tăng tốc truy cập dữ liệu không phải là denormalize mà là thêm index.

270. **Indexing is the process of creating data structures within a database that help it find records faster than scanning every row.**  
   Indexing là quá trình tạo các data structure trong database để giúp tìm record nhanh hơn so với scan mọi row.

271. **Here is an example of a B-tree index.**  
   Đây là ví dụ về B-tree index.

272. **I won't explain its internal details, but it is a tree.**  
   Tôi sẽ không đi sâu vào cách nó hoạt động, nhưng về cấu trúc, đây là một tree.

273. **Instead of scanning to find the user Evan, we can walk down the tree to perform the lookup.**  
   Thay vì scan để tìm user Evan, chúng ta có thể đi xuống tree để thực hiện lookup.

274. **This avoids an O(n) scan.**  
   Cách này tránh phải scan với độ phức tạp O(n).

275. **We can quickly find the page containing Evan's information and load it.**  
   Chúng ta có thể nhanh chóng tìm page chứa thông tin của Evan và tải nó.

276. **TL;DR: adding an index makes data access faster, but you must be explicit about which columns to index.**  
   Tóm lại: thêm index giúp truy cập dữ liệu nhanh hơn, nhưng bạn phải chỉ rõ column nào cần index.

277. **You need to be explicit about which columns you're going to add indexes to.**  
   Bạn cần nêu rõ các column sẽ được thêm index.

278. **For Instagram, we'd add indexes that support our most common queries.**  
   Với Instagram, chúng ta sẽ thêm index để hỗ trợ các query phổ biến nhất.

279. **The same principle applies to any system design interview.**  
   Nguyên tắc tương tự áp dụng cho mọi bài phỏng vấn system design.

280. **If we have an endpoint such as `GET /users/{id}/posts`, which retrieves all posts for a given user, we need an index on `user_id` in the posts table.**  
   Nếu có endpoint như `GET /users/{id}/posts` để lấy mọi post của một user, chúng ta cần index trên `user_id` trong table `posts`.

281. **Right?**  
   Đúng chứ?

282. **We want to query all posts created by a given user.**  
   Chúng ta muốn query mọi post do một user cụ thể tạo ra.

283. **The index is how we make that query fast.**  
   Index là cách giúp query đó chạy nhanh.

284. **Perhaps we also want to sort by `created_at`.**  
   Có thể chúng ta cũng muốn sort theo `created_at`.

285. **Then we would add an index there as well.**  
   Khi đó, chúng ta cũng sẽ thêm index cho column đó.

286. **The same applies to comments.**  
   Điều tương tự áp dụng cho comment.

287. **We want to find all comments for a given post.**  
   Chúng ta muốn tìm mọi comment của một post cụ thể.

288. **That's our query.**  
   Đó là query cần hỗ trợ.

289. **Therefore, we should add an index to `post_id`.**  
   Vì vậy, chúng ta nên thêm index cho `post_id`.

290. **If we wanted to find all comments from a given user—which is less common, but might be required by the API—we would add an index to `user_id`.**  
   Nếu muốn tìm mọi comment của một user cụ thể, dù đây là thao tác ít phổ biến hơn nhưng có thể được API yêu cầu, chúng ta sẽ thêm index cho `user_id`.

291. **You can see how your data model and schema evolve during the interview.**  
   Bạn có thể thấy data model và schema phát triển dần trong buổi phỏng vấn như thế nào.

292. **As you work through the high-level design, you define primary keys, foreign keys, and perhaps unique constraints.**  
   Khi đi qua high-level design, bạn xác định primary key, foreign key và có thể cả unique constraint.

293. **You specify which columns have indexes.**  
   Bạn chỉ rõ column nào có index.

294. **This is the final output of the data-modeling portion of your interview.**  
   Đây là kết quả cuối cùng của phần data modeling trong buổi phỏng vấn.

295. **Of course, this sits within the context of your complete design.**  
   Đương nhiên, phần này nằm trong bối cảnh của toàn bộ thiết kế.

296. **We're looking only at the database here.**  
   Ở đây, chúng ta chỉ đang nhìn vào database.

297. **But that's the key idea.**  
   Nhưng đó là ý tưởng cốt lõi.

298. **Work backward from the APIs: inspect each endpoint, ask which query it needs to run, and ensure you have indexes that support those queries efficiently.**  
   Hãy suy ngược từ API: xem từng endpoint, hỏi nó cần chạy query nào, rồi đảm bảo có index hỗ trợ các query đó một cách hiệu quả.

## 13. Sharding

299. **Lastly, we should mention sharding.**  
   Cuối cùng, chúng ta cần đề cập đến sharding.

300. **When your data becomes too large for one database—meaning you've calculated that it can't fit on a single node—you need to shard it across multiple machines.**  
   Khi dữ liệu quá lớn đối với một database, nghĩa là bạn đã tính toán và xác định nó không thể nằm gọn trên một node, bạn cần shard dữ liệu qua nhiều máy.

301. **The key is choosing the right partition strategy to keep related data together.**  
   Điều cốt lõi là chọn đúng partition strategy để giữ dữ liệu liên quan ở cùng nhau.

302. **In our Instagram example, suppose we shard by `post_id`.**  
   Trong ví dụ Instagram, giả sử chúng ta shard theo `post_id`.

303. **Posts with IDs from 0 to 10K might go to one database, 10K to 20K to another, and 20K to 30K to a third.**  
   Các post có ID từ 0 đến 10K có thể vào database thứ nhất, 10K đến 20K vào database thứ hai, và 20K đến 30K vào database thứ ba.

304. **Importantly, we put comments in the same database as their corresponding posts because comments always relate to specific posts.**  
   Quan trọng là chúng ta đặt comment trong cùng database với post tương ứng vì comment luôn gắn với một post cụ thể.

305. **Keeping related data together lets us avoid expensive cross-shard joins.**  
   Giữ dữ liệu liên quan ở cùng nhau giúp tránh các cross-shard join tốn kém.

306. **Fetching a post and its comments is a common operation, so it should require querying only one database.**  
   Lấy một post cùng các comment là thao tác phổ biến, vì vậy chỉ nên cần query một database.

307. **We shouldn't fetch the post from one database and its comments from another.**  
   Chúng ta không nên lấy post từ database này và comment của nó từ database khác.

308. **In an interview, you can complete the data model by specifying the shard key.**  
   Trong phỏng vấn, bạn có thể hoàn thiện data model bằng cách chỉ rõ shard key.

309. **I would say that I'm sharding by `post_id`.**  
   Tôi sẽ nói rằng hệ thống được shard theo `post_id`.

310. **I would label the posts table as sharded or partitioned by `post_id`; the comments table would also be sharded by `post_id` so related data remains co-located in the same database.**  
   Tôi sẽ ghi table `posts` được shard hoặc partition theo `post_id`; table `comments` cũng được shard theo `post_id` để dữ liệu liên quan được co-locate trong cùng database.

311. **The golden rule is to shard by your primary access pattern so you avoid cross-shard queries whenever possible; your shard key affects every query.**  
   Nguyên tắc vàng là shard theo access pattern chính để tránh cross-shard query bất cứ khi nào có thể; shard key ảnh hưởng đến mọi query.

312. **Think very carefully about how you'll access the data.**  
   Hãy suy nghĩ thật kỹ về cách dữ liệu sẽ được truy cập.

## 14. Tổng kết quy trình data modeling trong phỏng vấn

313. **First, great job making it this far.**  
   Trước hết, bạn đã làm rất tốt khi theo dõi đến đây.

314. **Let me take a moment to wrap up.**  
   Hãy để tôi dành một chút thời gian tổng kết.

315. **I want to summarize everything we've discussed as succinctly as possible so you can continue your studies.**  
   Tôi muốn tóm tắt mọi nội dung đã thảo luận thật ngắn gọn để bạn tiếp tục quá trình học.

316. **When defining the data model in a system design interview, you'll do most of the work during the high-level design.**  
   Khi xác định data model trong phỏng vấn system design, bạn sẽ thực hiện phần lớn công việc trong giai đoạn high-level design.

317. **When you first draw the database box, choose a database.**  
   Khi lần đầu vẽ khối database, hãy chọn loại database.

318. **This choice affects how data is stored.**  
   Lựa chọn này ảnh hưởng đến cách dữ liệu được lưu trữ.

319. **Unless you have strong prior opinions or experience, choose a relational database such as PostgreSQL.**  
   Trừ khi có quan điểm hoặc kinh nghiệm vững chắc từ trước, hãy chọn relational database như PostgreSQL.

320. **The second step is to outline the columns.**  
   Bước thứ hai là liệt kê các column.

321. **Write them directly next to the database.**  
   Hãy ghi chúng ngay bên cạnh database.

322. **Include only the columns needed to satisfy the system's functional requirements.**  
   Chỉ đưa vào những column cần thiết để đáp ứng functional requirement của hệ thống.

323. **Don't go overboard.**  
   Đừng làm quá mức cần thiết.

324. **Limit the columns to those that are strictly required.**  
   Hãy giới hạn ở những column thực sự bắt buộc.

325. **Next, go through the columns and add the primary and foreign keys.**  
   Tiếp theo, hãy đi qua các column và thêm primary key cùng foreign key.

326. **This defines the constraints and relationships within your data.**  
   Việc này xác định constraint và relationship trong dữ liệu.

327. **The fourth step is to determine which indexes are needed.**  
   Bước thứ tư là xác định những index cần thiết.

328. **This is derived directly from the APIs you've already outlined.**  
   Các index được suy ra trực tiếp từ những API bạn đã xác định.

329. **If an API loads all posts for a given user, add an index on `user_id` to make that query efficient.**  
   Nếu một API tải mọi post của một user, hãy thêm index trên `user_id` để query đó hiệu quả.

330. **Otherwise, we'd have to read every row in the table and select those with the user ID specified in the API endpoint.**  
   Nếu không, chúng ta phải đọc mọi row trong table rồi lọc các row có user ID được chỉ định trong API endpoint.

331. **Adding an index makes that operation faster.**  
   Thêm index giúp thao tác đó nhanh hơn.

332. **Continue labeling and updating your data model by writing `index` next to the relevant column.**  
   Hãy tiếp tục ghi chú và cập nhật data model bằng cách viết `index` bên cạnh column liên quan.

333. **Next, consider whether you need to denormalize.**  
   Tiếp theo, hãy cân nhắc có cần denormalize hay không.

334. **Always assume that you start with fully normalized data and denormalize only in the rare case where you must significantly improve performance by avoiding joins altogether.**  
   Luôn giả định rằng bạn bắt đầu với dữ liệu được normalize hoàn toàn và chỉ denormalize trong trường hợp hiếm hoi cần tăng performance đáng kể bằng cách loại bỏ join.

335. **If you do this, it will probably be through a cache.**  
   Nếu thực hiện, nhiều khả năng bạn sẽ làm thông qua cache.

336. **For Instagram, you would add a cache containing a denormalized news feed.**  
   Với Instagram, bạn sẽ thêm cache chứa news feed đã được denormalize.

337. **That cache contains all the post information each user needs to load their feed.**  
   Cache đó chứa toàn bộ thông tin post mà mỗi user cần để tải feed.

338. **You can read the “How to Design Instagram” breakdown on HelloInterview.com for more details and an example.**  
   Bạn có thể đọc bài phân tích “How to Design Instagram” trên HelloInterview.com để xem thêm chi tiết và ví dụ.

339. **Lastly, consider whether sharding is needed.**  
   Cuối cùng, hãy cân nhắc có cần sharding hay không.

340. **Sharding is only needed when the amount of data exceeds what can fit in a single database.**  
   Sharding chỉ cần thiết khi lượng dữ liệu vượt quá khả năng chứa của một database.

341. **If it is needed, choose the partition key wisely.**  
   Nếu cần sharding, hãy chọn partition key một cách cẩn thận.

342. **That partition key should avoid cross-shard joins whenever possible.**  
   Partition key đó nên giúp tránh cross-shard join bất cứ khi nào có thể.

343. **For steps three through six, make every decision in the context of the three factors you defined early in the interview.**  
   Với các bước từ ba đến sáu, hãy đưa ra mọi quyết định trong bối cảnh ba yếu tố đã xác định từ đầu buổi phỏng vấn.

344. **Those factors are the necessary access patterns, data volume, and consistency requirements.**  
   Ba yếu tố đó là access pattern cần thiết, data volume và consistency requirement.

345. **If you can do this, you've nailed the data-modeling portion of the interview.**  
   Nếu làm được như vậy, bạn đã hoàn thành xuất sắc phần data modeling của buổi phỏng vấn.

346. **You should feel confident and move on to the more important and interesting parts, such as deep dives and everything else in a system design interview.**  
   Bạn có thể tự tin chuyển sang những phần quan trọng và thú vị hơn như deep dive cùng các nội dung khác của phỏng vấn system design.

347. **Thank you, everybody, for watching.**  
   Cảm ơn mọi người đã theo dõi.

348. **I hope this was informative.**  
   Tôi hy vọng nội dung này hữu ích.

349. **Please leave comments.**  
   Hãy để lại comment.

350. **I'll do my best to respond to as many as I can.**  
   Tôi sẽ cố gắng phản hồi nhiều comment nhất có thể.

351. **Please like and subscribe.**  
   Hãy like và subscribe.

352. **As you know, I always forget to say that, but I won't forget this time.**  
   Như mọi người đã biết, tôi luôn quên nói điều đó, nhưng lần này thì không.

353. **Please like, subscribe, and let me know what you want to see next.**  
   Hãy like, subscribe và cho tôi biết bạn muốn xem chủ đề gì tiếp theo.

354. **We'll try to keep releasing videos at an increasing pace, so I'd love to know what you want to see from me.**  
   Chúng tôi sẽ cố gắng tiếp tục phát hành video với tần suất ngày càng cao, vì vậy tôi rất muốn biết bạn muốn xem nội dung gì từ tôi.

355. **All right, take care and best of luck with your upcoming interviews.**  
   Được rồi, chúc mọi người giữ gìn sức khỏe và gặp nhiều may mắn trong các buổi phỏng vấn sắp tới.
