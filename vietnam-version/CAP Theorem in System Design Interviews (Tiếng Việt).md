# Định lý CAP trong phỏng vấn System Design

> Transcript gốc là một dòng dài gần như không có dấu câu. Nội dung dưới đây đã được tách thành các đơn vị tự nhiên và chuẩn hóa những lỗi nhận dạng giọng nói rõ ràng, đồng thời giữ nguyên ý kỹ thuật.

## 1. Giới thiệu

1. **Hey everyone, welcome back to the channel.**  
   Chào mọi người, chào mừng các bạn quay lại với kênh.

2. **I wanted to take a quick moment to discuss the CAP theorem, specifically in the context of system design interviews.**  
   Tôi muốn dành ít phút để nói về định lý CAP, cụ thể là trong bối cảnh phỏng vấn system design.

3. **There is a lot of content about the CAP theorem online, and I am sure you have read some of it.**  
   Trên mạng có rất nhiều nội dung về định lý CAP, và tôi tin rằng bạn đã đọc qua một vài bài.

4. **Most of it makes the topic much more daunting than it needs to be, and does not explain particularly well why it matters in a system design interview.**  
   Phần lớn các nội dung đó khiến chủ đề này trở nên đáng ngại hơn mức cần thiết, đồng thời chưa giải thích rõ vì sao nó quan trọng trong một buổi phỏng vấn system design.

5. **Working with candidates every day as the co-founder of Hello Interview has shown me how much confusion there is around this seemingly simple topic.**  
   Việc làm việc với ứng viên hằng ngày trong vai trò đồng sáng lập Hello Interview cho tôi thấy có rất nhiều nhầm lẫn xoay quanh chủ đề tưởng như đơn giản này.

6. **I want to see if we can clear up that confusion once and for all.**  
   Tôi muốn thử giải quyết dứt điểm những nhầm lẫn đó.

## 2. Định nghĩa cơ bản của CAP

7. **If we turn our attention to the whiteboard, we can start with the basic definition: what is the CAP theorem?**  
   Hãy nhìn lên bảng và bắt đầu với định nghĩa cơ bản: định lý CAP là gì?

8. **The CAP theorem states that you can only have two out of the following three properties: consistency, availability, and partition tolerance.**  
   Định lý CAP phát biểu rằng hệ thống chỉ có thể đạt được hai trong ba thuộc tính sau: consistency, availability và partition tolerance.

9. **In a distributed system, as is almost always the case in system design interviews, you have to choose two of these three.**  
   Trong một distributed system — loại hệ thống gần như luôn xuất hiện trong phỏng vấn system design — bạn phải chọn hai trong ba thuộc tính này.

10. **We will get into more detail later, but at a high level, consistency means that all users see the same data at the same time.**  
    Chúng ta sẽ phân tích kỹ hơn ở phần sau, nhưng ở mức tổng quan, consistency nghĩa là mọi người dùng nhìn thấy cùng một dữ liệu tại cùng một thời điểm.

11. **Availability means that every request receives a response, whether that response is successful or not.**  
    Availability nghĩa là mọi request đều nhận được response, bất kể response đó biểu thị thành công hay thất bại.

12. **Partition tolerance means that the system continues to work despite network failures between nodes.**  
    Partition tolerance nghĩa là hệ thống vẫn hoạt động dù xảy ra lỗi mạng giữa các node.

13. **Why does the CAP theorem matter in a system design interview?**  
    Vì sao định lý CAP lại quan trọng trong một buổi phỏng vấn system design?

14. **The first thing you usually do in a system design interview is align on the requirements with your interviewer.**  
    Việc đầu tiên bạn thường làm trong một buổi phỏng vấn system design là thống nhất các requirement với interviewer.

15. **These include functional requirements, which are the features of the system, and non-functional requirements, which are the qualities of the system.**  
    Chúng bao gồm functional requirement — các tính năng của hệ thống — và non-functional requirement — các đặc tính chất lượng của hệ thống.

16. **When discussing non-functional requirements, you should start with the CAP theorem.**  
    Khi thảo luận non-functional requirement, bạn nên bắt đầu từ định lý CAP.

17. **Ask yourself whether this system needs to prioritize consistency or availability.**  
    Hãy tự hỏi hệ thống này cần ưu tiên consistency hay availability.

18. **That is the relevant question because partition tolerance is mandatory in a distributed system.**  
    Đây là câu hỏi cần quan tâm vì partition tolerance là thuộc tính bắt buộc đối với distributed system.

19. **We have therefore already chosen one of the three properties.**  
    Như vậy, chúng ta đã mặc nhiên chọn một trong ba thuộc tính.

20. **The question you need to wrestle with is simply whether your system prioritizes consistency or availability.**  
    Câu hỏi bạn cần giải quyết chỉ còn là hệ thống sẽ ưu tiên consistency hay availability.

21. **This decision matters because it will significantly influence the design choices you make later in the deep dives.**  
    Quyết định này quan trọng vì nó sẽ ảnh hưởng đáng kể tới các lựa chọn thiết kế ở phần deep dive sau đó.

## 3. Vì sao consistency và availability xung đột

22. **Why are consistency and availability at odds with each other, and why can we not simply have both?**  
    Vì sao consistency và availability lại xung đột, và tại sao chúng ta không thể đơn giản chọn cả hai?

23. **Let us look at an example that will hopefully answer that question.**  
    Hãy xem một ví dụ để làm rõ câu hỏi này.

24. **Imagine that you host a website with two servers, one in the USA and one in Europe.**  
    Giả sử bạn vận hành một website với hai server: một đặt tại Mỹ và một đặt tại châu Âu.

25. **User A writes data to the server they are connected to in the United States.**  
    User A ghi dữ liệu vào server mà họ đang kết nối tại Mỹ.

26. **Suppose the write updates their public profile, perhaps by changing their name.**  
    Giả sử thao tác write này cập nhật public profile, chẳng hạn thay đổi tên của họ.

27. **That data is then replicated to the server in Europe.**  
    Sau đó, dữ liệu được replicate sang server tại châu Âu.

28. **When User B reads User A's public profile, they can see the latest data and the updated name.**  
    Khi User B đọc public profile của User A, họ sẽ thấy dữ liệu mới nhất và tên đã được cập nhật.

29. **Now suppose the network connection between the two servers is severed.**  
    Bây giờ, giả sử kết nối mạng giữa hai server bị gián đoạn.

30. **More importantly, suppose it fails before the updated data can be replicated from the US server to the European server.**  
    Quan trọng hơn, giả sử kết nối bị lỗi trước khi dữ liệu mới kịp replicate từ server ở Mỹ sang server ở châu Âu.

31. **At this point, the system has a decision to make when User B tries to read the data.**  
    Tại thời điểm này, hệ thống phải đưa ra quyết định khi User B đọc dữ liệu.

32. **Option A is to return an error because the European server has stale data and we do not want the user to read it.**  
    Phương án A là trả về lỗi vì server tại châu Âu đang giữ stale data và chúng ta không muốn người dùng đọc dữ liệu đó.

33. **Option B is to let the user view the stale data.**  
    Phương án B là vẫn cho người dùng xem stale data.

34. **In the event of a network failure, if we stop serving the data, the system has prioritized strong consistency.**  
    Khi xảy ra lỗi mạng, nếu hệ thống ngừng phục vụ dữ liệu thì hệ thống đã ưu tiên strong consistency.

35. **If we accept the risk of showing the old name until the connection recovers and the replicas catch up, the system has prioritized availability.**  
    Nếu chấp nhận rủi ro hiển thị tên cũ cho tới khi kết nối phục hồi và các replica đồng bộ kịp, hệ thống đã ưu tiên availability.

## 4. Khi nào cần ưu tiên consistency

36. **What are some cases where we would choose option A and stop serving data because consistency is more important?**  
    Những trường hợp nào khiến chúng ta chọn phương án A và ngừng phục vụ dữ liệu vì consistency quan trọng hơn?

37. **The first example is a booking platform for airline tickets, events, or hotels.**  
    Ví dụ đầu tiên là nền tảng đặt vé máy bay, vé sự kiện hoặc phòng khách sạn.

38. **Imagine that User A's write reserves seat 6A on an airplane, and then the network connection fails.**  
    Giả sử thao tác write của User A đặt ghế 6A trên máy bay, rồi kết nối mạng bị lỗi.

39. **User B is trying to book a seat on the same flight.**  
    User B đang cố đặt ghế trên cùng chuyến bay đó.

40. **If we show User B that seat 6A is still available when it is not, the result could be catastrophic.**  
    Nếu hệ thống hiển thị cho User B rằng ghế 6A vẫn còn trống trong khi thực tế không phải vậy, hậu quả có thể rất nghiêm trọng.

41. **User B could also book seat 6A, and both users would arrive at the airport expecting to sit in the same seat.**  
    User B cũng có thể đặt ghế 6A, khiến cả hai người tới sân bay và đều nghĩ rằng mình sẽ ngồi ở cùng một ghế.

42. **In that case, we choose consistency over availability.**  
    Trong trường hợp đó, chúng ta chọn consistency thay vì availability.

43. **Another example is an inventory system such as Amazon.**  
    Một ví dụ khác là inventory system như Amazon.

44. **Imagine that only one item remains and User A buys the last toothbrush.**  
    Giả sử chỉ còn một sản phẩm và User A mua chiếc bàn chải đánh răng cuối cùng.

45. **If a network failure occurs, User B might still see one item available and buy it as well.**  
    Nếu xảy ra lỗi mạng, User B có thể vẫn thấy còn một sản phẩm và cũng đặt mua nó.

46. **We would then have one item but two users who both believe they bought it, which is catastrophic.**  
    Khi đó, chúng ta chỉ có một sản phẩm nhưng lại có hai người dùng đều tin rằng họ đã mua được nó; đây là lỗi nghiêm trọng.

47. **Financial systems are another common example.**  
    Financial system là một ví dụ phổ biến khác.

48. **Suppose User A buys a stock through the US server while User B buys or sells the same stock.**  
    Giả sử User A mua một cổ phiếu qua server tại Mỹ, còn User B mua hoặc bán cùng cổ phiếu đó.

49. **The stock price, especially for a low-float stock, may change depending on the size of that transaction.**  
    Giá cổ phiếu, đặc biệt với cổ phiếu có lượng lưu hành thấp, có thể thay đổi tùy theo quy mô của giao dịch đó.

50. **The order book must remain up to date, so we need strong consistency.**  
    Order book phải luôn được cập nhật, vì vậy chúng ta cần strong consistency.

51. **We should show User B an error rather than show out-of-date information.**  
    Hệ thống nên trả lỗi cho User B thay vì hiển thị thông tin đã lỗi thời.

## 5. Khi nào nên ưu tiên availability

52. **If strong consistency is not required, you would generally choose availability.**  
    Nếu không cần strong consistency, nhìn chung bạn sẽ chọn availability.

53. **This list is not exhaustive, but the overwhelming majority of cases can tolerate some stale data.**  
    Danh sách này không bao quát mọi trường hợp, nhưng phần lớn hệ thống có thể chấp nhận dữ liệu cũ trong một khoảng thời gian.

54. **Our first example with profile data belongs to this category.**  
    Ví dụ ban đầu về dữ liệu profile thuộc nhóm này.

55. **If User B sees the wrong name for a short period, it is usually not a serious problem.**  
    Nếu User B nhìn thấy tên cũ trong một khoảng thời gian ngắn thì thường không có vấn đề nghiêm trọng.

56. **In a social media app, User A might publish or update a post while User B does not see that change immediately.**  
    Trong ứng dụng mạng xã hội, User A có thể đăng hoặc cập nhật một bài viết trong khi User B chưa nhìn thấy thay đổi đó ngay lập tức.

57. **That delay is not a big deal.**  
    Độ trễ đó không phải vấn đề lớn.

58. **Consider a service such as Yelp, where businesses are reviewed.**  
    Hãy xét một dịch vụ như Yelp, nơi người dùng đánh giá các doanh nghiệp.

59. **A business might update its information while a customer sees slightly outdated business data for a few seconds or perhaps a minute.**  
    Một doanh nghiệp có thể cập nhật thông tin trong khi khách hàng vẫn thấy dữ liệu cũ trong vài giây hoặc có thể tới một phút.

60. **That is acceptable because we would rather keep the business page available than hide it over one menu item that is briefly out of date.**  
    Điều đó có thể chấp nhận được vì chúng ta muốn trang doanh nghiệp luôn truy cập được hơn là ẩn cả trang chỉ vì một món trong menu bị cũ trong vài giây.

61. **The same applies to Netflix when a movie description is changed or a new movie is added.**  
    Điều tương tự áp dụng cho Netflix khi phần mô tả phim được thay đổi hoặc một phim mới được thêm vào.

62. **It is fine if a user in Europe does not see the change for a few seconds, or briefly sees stale data.**  
    Người dùng tại châu Âu chưa thấy thay đổi trong vài giây, hoặc tạm thời thấy stale data, là điều chấp nhận được.

## 6. Đưa quyết định CAP vào phần requirement

63. **During the non-functional requirements discussion, ask one simple question: does this system need strong consistency?**  
    Khi thảo luận non-functional requirement, hãy đặt một câu hỏi đơn giản: hệ thống này có cần strong consistency không?

64. **Does every user need to see the same state of the system at any given time?**  
    Có bắt buộc mọi người dùng phải nhìn thấy cùng một trạng thái hệ thống tại mọi thời điểm không?

65. **Would it be catastrophic if they did not?**  
    Nếu họ nhìn thấy trạng thái khác nhau thì hậu quả có nghiêm trọng không?

66. **If the answer is yes, prioritize consistency over availability.**  
    Nếu câu trả lời là có, hãy ưu tiên consistency thay vì availability.

67. **If the answer is no, prioritize availability over consistency.**  
    Nếu câu trả lời là không, hãy ưu tiên availability thay vì consistency.

68. **Once you have made that decision in the non-functional requirements, you need to understand how it influences the design.**  
    Sau khi đưa ra quyết định trong phần non-functional requirement, bạn cần hiểu nó ảnh hưởng tới thiết kế như thế nào.

## 7. Thiết kế hệ thống ưu tiên strong consistency

69. **If you choose strong consistency, there are several design implications to keep in mind.**  
    Nếu chọn strong consistency, bạn cần lưu ý một số tác động lên thiết kế.

70. **You might need to implement distributed transactions.**  
    Bạn có thể phải triển khai distributed transaction.

71. **For example, if the system has both a cache and a database, you need to keep them strongly consistent.**  
    Ví dụ, nếu hệ thống có cả cache và database, bạn cần giữ chúng nhất quán chặt chẽ với nhau.

72. **You must guarantee that when a write happens to one, the corresponding write happens to the other.**  
    Bạn phải đảm bảo rằng khi một write xảy ra ở một nơi thì write tương ứng cũng xảy ra ở nơi còn lại.

73. **A distributed transaction can be used to provide that guarantee.**  
    Distributed transaction có thể được dùng để cung cấp đảm bảo đó.

74. **You might also limit the system to a single node, such as a single database instance.**  
    Bạn cũng có thể giới hạn hệ thống ở một node duy nhất, chẳng hạn một database instance duy nhất.

75. **With one instance, there are no cross-instance propagation issues.**  
    Khi chỉ có một instance, hệ thống không gặp vấn đề propagation giữa nhiều instance.

76. **For an airline ticket booking system, you might calculate that one database is sufficient.**  
    Với hệ thống đặt vé máy bay, bạn có thể tính toán và kết luận rằng một database là đủ.

77. **That database could be PostgreSQL or another SQL database that supports atomic transactions.**  
    Database đó có thể là PostgreSQL hoặc một SQL database khác hỗ trợ atomic transaction.

78. **Everyone then sees the same data because all reads go to the same instance.**  
    Khi đó, mọi người nhìn thấy cùng một dữ liệu vì tất cả read đều đi tới cùng một instance.

79. **You may also need to accept higher latency.**  
    Bạn cũng có thể phải chấp nhận latency cao hơn.

80. **Users might see spinners while the system waits for data to propagate between instances.**  
    Người dùng có thể thấy spinner trong lúc hệ thống chờ dữ liệu propagate giữa các instance.

81. **Traditional relational database management systems such as PostgreSQL and other SQL databases are common options.**  
    Các relational database management system truyền thống như PostgreSQL và những SQL database khác là lựa chọn phổ biến.

82. **Google Spanner is another strong option.**  
    Google Spanner là một lựa chọn tốt khác.

83. **Choosing consistency does not mean that you cannot use NoSQL.**  
    Chọn consistency không có nghĩa là bạn không thể dùng NoSQL.

84. **Many NoSQL databases offer strong-consistency modes; DynamoDB is one example.**  
    Nhiều NoSQL database cung cấp chế độ strong consistency; DynamoDB là một ví dụ.

85. **Some people debate whether that is the right choice, but in my opinion it is completely acceptable.**  
    Một số người tranh luận liệu đó có phải lựa chọn phù hợp hay không, nhưng theo tôi thì nó hoàn toàn chấp nhận được.

## 8. Thiết kế hệ thống ưu tiên availability

86. **If you choose availability, you can use multiple replicas and scale the system horizontally.**  
    Nếu chọn availability, bạn có thể dùng nhiều replica và scale hệ thống theo chiều ngang.

87. **You can have multiple read replicas and accept propagation delay between them.**  
    Bạn có thể có nhiều read replica và chấp nhận độ trễ propagation giữa chúng.

88. **Eventual consistency is acceptable in this design.**  
    Eventual consistency là mức nhất quán chấp nhận được trong thiết kế này.

89. **Change data capture, or CDC, is eventually consistent by definition and is fine to use here.**  
    Change data capture, hay CDC, theo định nghĩa hoạt động theo eventual consistency và phù hợp để dùng trong trường hợp này.

90. **You might use DynamoDB without its strong-consistency mode and configure it across multiple Availability Zones.**  
    Bạn có thể dùng DynamoDB mà không bật chế độ strong consistency và cấu hình hệ thống trên nhiều Availability Zone.

91. **Technologies such as Cassandra are optimized for high availability and are also good choices.**  
    Các công nghệ như Cassandra được tối ưu cho high availability và cũng là lựa chọn phù hợp.

## 9. Góc nhìn nâng cao: từng phần của hệ thống có thể chọn khác nhau

92. **Before we wrap up, there is some nuance that matters for senior-level candidates.**  
    Trước khi kết thúc, có một số điểm tinh tế quan trọng đối với ứng viên cấp senior trở lên.

93. **Junior or mid-level candidates may want to stop here if the extra detail becomes confusing.**  
    Ứng viên cấp junior hoặc mid-level có thể dừng ở đây nếu phần chi tiết bổ sung khiến vấn đề trở nên khó hiểu.

94. **Although availability and consistency are at odds, different parts of the same system can prioritize different requirements.**  
    Dù availability và consistency xung đột với nhau, các phần khác nhau trong cùng một hệ thống vẫn có thể ưu tiên các requirement khác nhau.

95. **Ticketmaster is a good example.**  
    Ticketmaster là một ví dụ điển hình.

96. **For booking tickets, we prioritize consistency because we cannot allow double booking.**  
    Với chức năng đặt vé, chúng ta ưu tiên consistency vì không thể cho phép double booking.

97. **Two users cannot both believe they own the same seat.**  
    Không thể để hai người dùng cùng tin rằng họ sở hữu một ghế.

98. **Other parts of the system should prioritize availability, such as CRUD operations on events.**  
    Những phần khác của hệ thống nên ưu tiên availability, chẳng hạn các thao tác CRUD trên event.

99. **If a user updates an event description, it is acceptable for that update to be eventually consistent.**  
    Nếu người dùng cập nhật mô tả event, việc thay đổi đó đạt consistency theo thời gian là chấp nhận được.

100. **It is more important that people can always view the event.**  
     Điều quan trọng hơn là người dùng luôn có thể xem event.

101. **In an interview, you can explain that you prioritize availability for searching and viewing events, but consistency for booking tickets.**  
     Trong buổi phỏng vấn, bạn có thể giải thích rằng mình ưu tiên availability cho việc tìm kiếm và xem event, nhưng ưu tiên consistency cho việc đặt vé.

102. **Tinder is another example of a system with different consistency needs.**  
     Tinder là một ví dụ khác về hệ thống có các nhu cầu consistency khác nhau.

103. **Matching needs consistency.**  
     Chức năng matching cần consistency.

104. **If User A swipes on me in Europe and I then swipe on them in the United States, the application should immediately show that we matched.**  
     Nếu User A swipe tôi ở châu Âu rồi tôi swipe lại họ tại Mỹ, ứng dụng phải hiển thị ngay rằng hai người đã match.

105. **When you are the second person to swipe, you expect to see the match immediately.**  
     Khi bạn là người swipe thứ hai, bạn kỳ vọng nhìn thấy kết quả match ngay lập tức.

106. **The system therefore needs a consistent view of who has swiped on whom.**  
     Vì vậy, hệ thống cần một view nhất quán về việc ai đã swipe ai.

107. **Profile data has a different requirement.**  
     Dữ liệu profile có requirement khác.

108. **If a user changes their profile picture, it is acceptable for someone else to see the old picture for a few seconds or minutes.**  
     Nếu người dùng thay ảnh profile, việc người khác vẫn nhìn thấy ảnh cũ trong vài giây hoặc vài phút là chấp nhận được.

109. **For Tinder, I would tell the interviewer that I prioritize availability for viewing and updating profile data, but consistency for match data.**  
     Với Tinder, tôi sẽ nói với interviewer rằng mình ưu tiên availability cho việc xem và cập nhật dữ liệu profile, nhưng ưu tiên consistency cho dữ liệu match.

## 10. Các mức consistency khác nhau

110. **There is one more relevant point in this advanced section.**  
     Phần nâng cao này còn một điểm quan trọng nữa.

111. **In discussions of the CAP theorem, people often say “consistency” when they really mean strong consistency.**  
     Khi thảo luận định lý CAP, mọi người thường nói “consistency” nhưng thực chất đang nói tới strong consistency.

112. **Strong consistency means that every read reflects the most recent write.**  
     Strong consistency nghĩa là mọi read đều phản ánh write mới nhất.

113. **That is the model we have been discussing so far.**  
     Đây chính là mô hình chúng ta đã thảo luận từ đầu.

114. **When you hear consistency in this context, think of strong consistency.**  
     Khi nghe từ consistency trong bối cảnh này, hãy hiểu là strong consistency.

115. **In reality, however, there are several levels of consistency.**  
     Tuy nhiên, trên thực tế có nhiều mức consistency khác nhau.

116. **If you want to demonstrate nuance in an interview, you can discuss these different levels in your system.**  
     Nếu muốn thể hiện khả năng phân tích sâu trong buổi phỏng vấn, bạn có thể thảo luận các mức consistency khác nhau trong hệ thống.

117. **Causal consistency ensures that related events appear in the same order.**  
     Causal consistency đảm bảo các sự kiện có quan hệ nhân quả xuất hiện theo cùng một thứ tự.

118. **For example, a comment that replies to another comment cannot appear before the comment it is replying to.**  
     Ví dụ, một comment trả lời comment khác không thể xuất hiện trước comment mà nó đang trả lời.

119. **It is acceptable if comments take some time to arrive and not everyone sees all comments at once.**  
     Việc comment mất một khoảng thời gian mới xuất hiện và không phải ai cũng thấy toàn bộ comment cùng lúc là chấp nhận được.

120. **However, nobody should see a reply and its parent comment in the reverse order.**  
     Tuy nhiên, không ai được nhìn thấy comment trả lời và comment cha theo thứ tự đảo ngược.

121. **A third model is read-your-own-writes consistency.**  
     Mô hình thứ ba là read-your-own-writes consistency.

122. **It means that I, as a user, have a consistent view of what I have just done, even if other users may see something different.**  
     Mô hình này nghĩa là tôi, với tư cách người dùng, luôn thấy nhất quán những gì mình vừa thực hiện, dù người dùng khác có thể thấy trạng thái khác.

123. **Returning to the USA-Europe example, User A should immediately see their own profile update.**  
     Quay lại ví dụ Mỹ–châu Âu, User A phải nhìn thấy ngay thay đổi trên profile của chính mình.

124. **Otherwise, User A may think the system is broken.**  
     Nếu không, User A có thể nghĩ rằng hệ thống bị lỗi.

125. **The system needs read-your-own-writes consistency for User A, but it does not need strong consistency for everyone.**  
     Hệ thống cần read-your-own-writes consistency đối với User A, nhưng không cần strong consistency cho tất cả người dùng.

126. **User B in Europe can still see the old profile temporarily, and that is acceptable.**  
     User B tại châu Âu vẫn có thể tạm thời nhìn thấy profile cũ, và điều đó chấp nhận được.

127. **The lowest level discussed here is eventual consistency.**  
     Mức thấp nhất được đề cập ở đây là eventual consistency.

128. **When we choose availability over consistency, we are not saying that the system will never be consistent.**  
     Khi chọn availability thay vì consistency, chúng ta không nói rằng hệ thống sẽ không bao giờ nhất quán.

129. **We are saying that we accept eventual consistency and allow the system some time to converge to a consistent state.**  
     Chúng ta nói rằng mình chấp nhận eventual consistency và cho phép hệ thống có một khoảng thời gian để hội tụ về trạng thái nhất quán.

130. **Being specific about these models can demonstrate senior- or staff-level thinking in an interview.**  
     Việc trình bày cụ thể các mô hình này có thể thể hiện tư duy ở cấp senior hoặc staff trong buổi phỏng vấn.

## 11. Kết thúc

131. **Thanks for watching, and I hope this was useful.**  
     Cảm ơn bạn đã theo dõi, hy vọng nội dung này hữu ích.

132. **Let me know in the comments what you think of this new format.**  
     Hãy cho tôi biết trong phần bình luận bạn nghĩ gì về format mới này.

133. **The video ended up being longer than I expected; I originally thought it would be five minutes.**  
     Video cuối cùng dài hơn tôi dự kiến; ban đầu tôi nghĩ nó chỉ kéo dài khoảng năm phút.

134. **I may make more videos like this periodically when I learn that a topic is confusing to people.**  
     Tôi có thể tiếp tục làm định kỳ những video như thế này khi nhận ra một chủ đề nào đó đang khiến nhiều người bối rối.

135. **As always, we have many useful breakdowns and deeper dives on similar topics at hello interview.com.**  
     Như thường lệ, tại hello interview.com có nhiều bài phân tích và deep dive hữu ích về các chủ đề tương tự.

136. **At the end of November 2024, depending on when you watch this, we will also launch more content as part of a premium offering.**  
     Vào cuối tháng 11 năm 2024, tùy thời điểm bạn xem video, chúng tôi cũng sẽ ra mắt thêm nội dung trong gói premium.

137. **People frequently ask for more content, and the free content and YouTube channel will continue.**  
     Mọi người thường xuyên yêu cầu thêm nội dung; phần nội dung miễn phí và kênh YouTube vẫn sẽ tiếp tục.

138. **There will also be more content for people who want to pay for premium, so keep an eye out for it at the end of the month.**  
     Đồng thời sẽ có thêm nội dung cho những người muốn trả phí cho gói premium, vì vậy hãy chờ thông tin vào cuối tháng.

139. **Awesome. All right, folks, good luck with your interviews.**  
     Tuyệt vời. Chúc mọi người may mắn trong các buổi phỏng vấn.
