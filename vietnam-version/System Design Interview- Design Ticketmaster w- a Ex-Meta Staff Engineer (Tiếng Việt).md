# System Design Interview: Thiết kế Ticketmaster cùng cựu Staff Engineer tại Meta

> Bản dịch theo từng câu/cụm có nghĩa, giữ trình tự và toàn bộ nội dung nguồn, gồm ví dụ, đánh đổi, lời khuyên phỏng vấn và phần giới thiệu/kết thúc. Nguồn gần như không có dấu câu; đã bỏ timestamp, tiếng đệm rỗng, giải mã HTML entity và chia lại các đơn vị để dễ đọc. Một số lỗi nhận dạng rõ nghĩa được chuẩn hóa, như GET, GraphQL, PostgreSQL, Redis, ACID, CDC, SSE, cron job và cache. Các nhận định kỹ thuật, con số và đánh giá cấp độ phỏng vấn được giữ theo người nói, chưa được kiểm chứng hay bổ sung điều kiện; các chỗ người nói không chắc chắn hoặc nguồn diễn đạt mâu thuẫn được ghi rõ. Nguồn kết thúc đầy đủ.

## 1. Giới thiệu và lộ trình phỏng vấn

1. **Welcome everyone welcome to what is the first of hopefully many system design breakdowns today we're going to be walking through a common system design interview question that's asked at many of the top companies so we're going to be designing a ticket booking service like Ticketmaster.**  
   Chào mọi người, đây là video đầu tiên trong loạt phân tích system design mà tôi hy vọng sẽ tiếp tục thực hiện. Hôm nay, chúng ta sẽ cùng giải một câu hỏi phỏng vấn phổ biến ở nhiều công ty hàng đầu: thiết kế dịch vụ đặt vé như Ticketmaster.

2. **So this question is asked a lot at Meta in particular especially in what they call their product design interview though it's also asked quite a bit in the regular system design interview.**  
   Câu hỏi này xuất hiện rất nhiều ở Meta, đặc biệt trong vòng phỏng vấn được gọi là product design, nhưng cũng khá thường gặp trong vòng system design thông thường.

3. **Now I spent 5 years at Meta I was an interviewer a staff engineer there and I'm now the co-founder of Hello Interview which is a site that helps candidates prepare for upcoming interviews largely via mocks with senior FAANG engineers and managers .**  
   Tôi từng làm việc 5 năm tại Meta với vai trò Staff Engineer và người phỏng vấn. Hiện tôi là đồng sáng lập Hello Interview, một trang giúp ứng viên chuẩn bị phỏng vấn, chủ yếu thông qua phỏng vấn thử với các kỹ sư senior và quản lý tại các công ty FAANG.

4. **So between asking this question at Meta and asking it in mock via Hello Interview I probably asked it probably well over 50 times and I've seen exactly where candidates of all levels do well and where they trip up.**  
   Tính cả các buổi phỏng vấn ở Meta lẫn phỏng vấn thử qua Hello Interview, có lẽ tôi đã hỏi bài này hơn 50 lần. Tôi đã thấy rõ ứng viên ở từng cấp độ làm tốt ở đâu và thường vấp ở đâu.

5. **So today we'll walk through this problem in the same structure as if it was a real interview but I'll periodically be interjecting with tips Frameworks Etc kind of lessons learned from those many mocks that I've done across both Meta and Hello Interview.**  
   Hôm nay, chúng ta sẽ đi theo cấu trúc của một buổi phỏng vấn thật. Thỉnh thoảng tôi sẽ xen vào các mẹo, framework và bài học rút ra từ những buổi phỏng vấn tại Meta và Hello Interview.

6. **Lastly before we get started if videos aren't your thing I've also written up a a detailed kind of breakdown of this question on Hello Interview so you can head over there and read this I'll I'll link it below you can see there's also a number of other breakdowns of common questions that you can check out as well so without further Ado let's get into it.**  
   Trước khi bắt đầu, nếu bạn không thích xem video, tôi cũng đã viết một bài phân tích chi tiết câu hỏi này trên Hello Interview. Tôi sẽ để link bên dưới. Ở đó còn có nhiều bài phân tích những câu hỏi phổ biến khác để bạn tham khảo. Giờ thì bắt đầu nhé.

7. **Okay before we jump immediately into designing the system let's talk about the suggested road map and this is the road map I suggest that you follow for any of your system design interviews particularly those that are designing these user facing products like design Ticketmaster is.**  
   Trước khi thiết kế hệ thống, hãy nói về lộ trình đề xuất. Đây cũng là lộ trình tôi khuyên bạn dùng cho các buổi phỏng vấn system design, đặc biệt khi thiết kế sản phẩm hướng tới người dùng như Ticketmaster.

8. **So the first thing that we're going to do is we're going to talk about the requirements this includes the functional requirements kind of the features of the system as well as the non-functional requirements so the qualities of the system.**  
   Đầu tiên, chúng ta xác định yêu cầu: functional requirements, tức các chức năng của hệ thống, và non-functional requirements, tức các đặc tính chất lượng của hệ thống.

9. **And then we'll outline our core entities this is like what is the data that's persisted and exchanged throughout our system we'll go over the apis and then we'll do a high-level design which satisfies our functional requirements so a simple design that satisfies the main features of the system.**  
   Sau đó, chúng ta xác định các thực thể cốt lõi, tức dữ liệu được lưu trữ và trao đổi trong hệ thống. Tiếp theo là API, rồi thiết kế tổng thể đáp ứng functional requirements: một thiết kế đơn giản thực hiện được các chức năng chính.

10. **And we'll conclude with deep Dives and these deep Dives will be a conversation with the interviewer depending on your level the interviewer might even lead this but it's going to go deeper into satisfying those non-functional requirements mainly so this is the plan that we're going to follow and we'll go Section by section the first thing that we'll do is we'll jump right into the requirements.**  
   Cuối cùng là phần đào sâu thiết kế. Đây là cuộc trao đổi với người phỏng vấn; tùy cấp độ của bạn, họ thậm chí có thể chủ động dẫn dắt. Phần này chủ yếu đi sâu vào cách đáp ứng non-functional requirements. Chúng ta sẽ lần lượt đi qua từng phần, bắt đầu từ yêu cầu.

## 2. Functional requirements: đặt vé, xem sự kiện và tìm kiếm

11. **So when your interview starts the first thing that you're going to do is you're going to start by writing down your functional requirements these are the features of the system and they're usually statements like users should be able to.**  
   Khi buổi phỏng vấn bắt đầu, việc đầu tiên là viết ra functional requirements. Đây là các chức năng của hệ thống, thường được diễn đạt theo dạng: “Người dùng có thể…”.

12. **So when you get here hopefully you've had some experience with this system in the past usually they choose really popular systems if you haven't asked the interviewer a lot about the system what is it to do what's most important functionality where are it features how to users use it Etc.**  
   Hy vọng bạn đã từng dùng hệ thống được hỏi; người phỏng vấn thường chọn những hệ thống rất phổ biến. Nếu chưa biết, hãy hỏi kỹ: hệ thống làm gì, chức năng quan trọng nhất là gì, có những tính năng nào và người dùng sử dụng ra sao.

13. **Once you have that good sense then start to list what are the core features the core meaning the ones that are most necessary to make this system work in function.**  
   Khi đã hiểu rõ, hãy liệt kê các chức năng cốt lõi, tức những chức năng thiết yếu để hệ thống hoạt động đúng mục đích.

14. **So in the case of design Ticketmaster the very first most important one is users should be able to book tickets so we'll add book tickets there the Shand of that .**  
   Với Ticketmaster, chức năng quan trọng đầu tiên là người dùng có thể đặt vé. Chúng ta ghi ngắn gọn là “book tickets”.

15. **In order to book a ticket a user needs to be able to view an event so you can imagine viewing an event page seeing a seat map choosing a seat we'll call this viewing an event so view an event view the event details who's performing Etc.**  
   Để đặt vé, người dùng phải xem được một sự kiện. Bạn có thể hình dung họ mở trang sự kiện, xem sơ đồ chỗ ngồi và chọn ghế. Ta gọi chức năng này là “view an event”: xem chi tiết sự kiện, ai biểu diễn và các thông tin liên quan.

16. **And then you can ask yourself well how do they get to we're sort of walking backwards through the user flow how do they get to viewing an event in the first place they need some Discovery they need some search so users should be able to search for events.**  
   Tiếp theo, hãy hỏi: người dùng đến được trang sự kiện bằng cách nào? Ta đang lần ngược luồng sử dụng. Họ cần khả năng khám phá và tìm kiếm, nên yêu cầu tiếp theo là người dùng có thể tìm sự kiện.

17. **And so in my estimation these are the main top three functional requirements you just can search for an event they'll see a drop- down list of events I'll click on one of them this will take them to an event page from here they can book a ticket to that event perfect .**  
   Theo tôi, đây là ba functional requirements chính. Người dùng tìm một sự kiện, thấy danh sách kết quả dạng thả xuống, nhấp vào một mục để mở trang sự kiện, rồi từ đó đặt vé.

18. **These are usually the functional requirements that most candidates end up landing on and the functional requirements that I sort of like push them towards if they're asking questions or need any help.**  
   Đây thường cũng là các yêu cầu mà phần lớn ứng viên xác định được. Nếu họ đặt câu hỏi hoặc cần hỗ trợ, tôi thường hướng họ đến những yêu cầu này.

## 3. Non-functional requirements và cách xác định ưu tiên

19. **Once you've done your functional requirements you're going to do your non-functional requirements and so your non-functional requirements are the qualities of the system they're not features but they're the qualties of the system like scalability availability reliability fault tolerance all these things that I'm sure you've read number of times in the books and the resources.**  
   Sau functional requirements là non-functional requirements. Chúng không phải tính năng mà là các đặc tính của hệ thống, chẳng hạn scalability, availability, reliability và fault tolerance — những điều bạn hẳn đã đọc nhiều lần trong sách và tài liệu.

20. **The biggest mistake that candidates make here though is that they just write those terms they just write availability and scalability and whatever it may be all of these idies this is not always strictly wrong but it's defeating the purpose like all systems have those qualities.**  
   Sai lầm lớn nhất là chỉ viết ra các thuật ngữ như availability, scalability và hàng loạt đặc tính kết thúc bằng “-ity”. Điều này không hẳn sai, nhưng đi chệch mục đích, vì hệ thống nào cũng có những đặc tính đó.

21. **The important part of non-functional requirements is to identify what makes this system unique interesting and challenging and so you should go through those Ides in the context specifically of this problem and we can do that here now.**  
   Điểm quan trọng là xác định điều gì khiến hệ thống này khác biệt, thú vị và khó thiết kế. Vì vậy, hãy xem từng đặc tính trong bối cảnh cụ thể của bài toán. Chúng ta sẽ làm điều đó ngay bây giờ.

22. **So the first question I usually ask myself is Cap theorem in the context of cap theorem is my system going to prioritize availability or is it going to prioritize consistency.**  
   Câu hỏi đầu tiên tôi thường tự đặt ra liên quan đến CAP theorem: hệ thống của mình ưu tiên availability hay consistency?

23. **And kind of the easy right answer here particularly for mid-level candidate is that we're going to prioritize consistency more than availability and the reason for this is because we need to make sure that no ticket is assigned to more than one user we can call this no double booking sheesh typing is bad no double booking.**  
   Câu trả lời đơn giản, phù hợp với ứng viên mid-level, là ưu tiên consistency hơn availability. Lý do là phải bảo đảm không có vé nào được gán cho nhiều hơn một người dùng. Ta gọi yêu cầu này là “no double booking”.

24. **Right so for any given ticket we can only have one user sitting in that seat so consistency is really important for us there however a more nuanced candidate maybe a senior level candidate would actually realize that these two things can coexist and I'm being very careful when I say that they can coexist but in different parts of your system in different parts of your microservice and different parts of your system architecture.**  
   Với mỗi vé, chỉ một người dùng được ngồi ở ghế tương ứng, nên consistency rất quan trọng. Tuy nhiên, ứng viên có góc nhìn sâu hơn, chẳng hạn senior, sẽ nhận ra rằng hai ưu tiên này có thể cùng tồn tại. Tôi nói điều đó một cách thận trọng: chúng có thể cùng tồn tại ở những phần khác nhau của hệ thống, các microservice và kiến trúc.

25. **So what I would amend this to is that we need strong consistency for booking tickets but at the same time we want High availability for search and viewing events that's kind of the right more senior answer there.**  
   Vì vậy, tôi sẽ sửa yêu cầu thành: cần strong consistency cho việc đặt vé, đồng thời cần high availability cho tìm kiếm và xem sự kiện. Đây là câu trả lời phù hợp hơn với cấp senior.

26. **So when users are searching and they're viewing events they should be highly available and it doesn't really matter if an event was just added and they don't immediately see it within a couple of seconds fine.**  
   Khi tìm kiếm hoặc xem sự kiện, người dùng cần hệ thống luôn sẵn sàng. Nếu một sự kiện vừa được thêm mà phải chờ vài giây mới thấy thì cũng không đáng ngại.

27. **But in the case of booking a ticket if a user in Germany bought a ticket that I'm viewing while I'm here in America I need to know instantly that they booked that ticket or get an error because I can't book that ticket anymore right so strong consistency for booking tickets High availability for searching and doing events .**  
   Nhưng khi đặt vé, nếu một người ở Đức đã mua chiếc vé mà tôi đang xem tại Mỹ, tôi cần biết ngay hoặc nhận lỗi vì không thể đặt vé đó nữa. Tóm lại, strong consistency cho đặt vé và high availability cho tìm kiếm, xem sự kiện.

28. **What else is interesting in this system well we can ask oursel first about the read WR ratio is there anything unique there and in this case we would recognize that reads are much greater than writes so it's probably like 100 to one maybe even a th000 to one probably 100 to one if our conversion rate for booking tickets is maybe around 1%.**  
   Hệ thống còn có điểm gì đáng chú ý? Trước hết là tỷ lệ đọc/ghi. Ở đây, lượng đọc lớn hơn lượng ghi rất nhiều: có thể 100:1, thậm chí 1.000:1; khoảng 100:1 là hợp lý nếu tỷ lệ chuyển đổi thành đặt vé vào khoảng 1%.

29. **So there's going to be a lot more people searching and viewing events then they're all ultimately buying this is going to have consequences on our design that we'll see later on.**  
   Số người tìm kiếm và xem sự kiện sẽ nhiều hơn đáng kể so với số người thực sự mua vé. Điều này sẽ ảnh hưởng đến thiết kế mà chúng ta xem ở phần sau.

30. **The next is like think about how our site is used what's our query access pattern is often how I refer to it so what are what's the Frequency consistency irregularity with which requests are hitting our system.**  
   Tiếp theo, hãy nghĩ về cách website được sử dụng, hay thứ tôi thường gọi là query access pattern: request đi vào hệ thống với tần suất, mức độ đều đặn và biến động ra sao?

31. **And what you would note is that people don't book tickets to events all that much there kind of this regular even consistency until you end up having really popular events and so when Taylor Swift's tour is about to go live or the Super Bowl or the World Cup all of a sudden you have tens maybe even hundreds of millions of people at your front door trying to get the same ticket.**  
   Mọi người không đặt vé quá thường xuyên, nên bình thường lưu lượng khá đều. Nhưng khi có sự kiện rất nổi tiếng, như mở bán tour Taylor Swift, Super Bowl hay World Cup, đột nhiên hàng chục, thậm chí hàng trăm triệu người cùng truy cập để tranh mua một chiếc vé.

32. **So in the context of scaling this is an example where you wouldn't just write scalability but instead scalability is important but it's to handle surges from popular events specifically and so we'll need to design with that in mind scaleability.**  
   Vì vậy, thay vì chỉ ghi “scalability”, hãy ghi cụ thể: hệ thống cần mở rộng để xử lý các đợt tăng tải do sự kiện nổi tiếng. Chúng ta phải thiết kế với yêu cầu đó trong đầu.

33. **Cool awesome so there's there's a long list that you can keep going down these non-functional requirements obviously it's important that we don't use lose data that we remain compliant with gdpr all of these sorts of things but if all of that comes to mind what I usually suggest is that you just note that as below the line so like out of scope you know gdpr oops gdpr compliance I'm not going to write all of these out but fight fault tolerance Etc you sort of get it.**  
   Bạn còn có thể tiếp tục liệt kê nhiều non-functional requirements khác. Rõ ràng, không được mất dữ liệu, cần tuân thủ GDPR và nhiều điều tương tự. Nếu nghĩ đến các yêu cầu đó, tôi thường khuyên ghi chúng ở phần bên dưới, tức ngoài phạm vi ưu tiên. Chẳng hạn GDPR compliance, fault tolerance… Tôi không viết hết, nhưng bạn hiểu ý rồi.

34. **And then once you've done this you can say to the interviewer these are what I'm going to prioritize here's what I've considered out of scope would you like me to reprioritize any of this is there anything from down here you'd like me to move up here anything from down here you'd like me to move down.**  
   Sau đó, bạn có thể nói với người phỏng vấn: đây là những yêu cầu tôi ưu tiên, còn đây là những điều tôi xem là ngoài phạm vi. Anh/chị có muốn tôi thay đổi mức ưu tiên không? Có mục nào cần đưa vào hoặc đưa ra khỏi nhóm ưu tiên không?

35. **Is sort of a nice an way to make sure that you check in you're on the same page with the interviewer and it shows them that you have this larger product thinking that you can think about all of these things that are necessary in designing a system but you also can remain focused on on what really matters for this particular system sweet so with that you've defined the functional and the non-functional requirements.**  
   Đó là cách hay để kiểm tra hai bên đã hiểu thống nhất. Nó cho thấy bạn có tư duy sản phẩm rộng, nghĩ được đến các yếu tố cần thiết khi thiết kế hệ thống, đồng thời vẫn tập trung vào điều quan trọng nhất với bài toán cụ thể này. Như vậy, ta đã xác định xong functional và non-functional requirements.

## 4. Các thực thể cốt lõi

36. **So the next step is for us to Define our core entities and the API I'll do these sort of in the same step here CU they usually come hand in hand usually you won't spend more than like 2 minutes here on core entities and up to five on API .**  
   Tiếp theo, chúng ta xác định core entities và API. Tôi sẽ xử lý chúng gần nhau vì thường hai phần đi đôi với nhau. Thông thường, bạn chỉ dành khoảng 2 phút cho core entities và tối đa 5 phút cho API.

37. **But the purpose of the core entities is to start to get an understanding of what data is persisted in your system and then exchanged by the apis so this is really going to be useful in order to you're going to use these in order to build your apis as well as of course your high level design.**  
   Mục đích của core entities là hiểu dữ liệu nào được lưu trong hệ thống và được trao đổi qua API. Chúng sẽ được dùng để xây dựng API cũng như thiết kế tổng thể.

38. **So you can think here what are the core entities of a system like Ticketmaster well the first thing is we're going to have an event and so admins are going to add these events note that adding events is going to be out of scope we're going to be focused just on sort of like the user flow for our system .**  
   Vậy hệ thống như Ticketmaster có những thực thể cốt lõi nào? Đầu tiên là event. Admin sẽ thêm các event này. Lưu ý, chức năng thêm sự kiện nằm ngoài phạm vi; ta chỉ tập trung vào luồng của người dùng.

39. **But users can add events events themselves need to be hosted somewhere so they're usually hosted at a venue like a stadium and then there's somebody who's performing there's a performer so we'll probably have tables for each of these or collections for each of these.**  
   Nhưng người dùng có thể thêm event. [Nguồn nói “users”, dù ngay trước đó nói admin thêm event.] Bản thân event cần được tổ chức ở đâu đó, thường là một venue như sân vận động; đồng thời có người biểu diễn, tức performer. Có lẽ ta sẽ có table hoặc collection cho từng thực thể này.

40. **And then maybe most importantly you need a ticket so we're going to have a ticket table and this is going to have all of the tickets for a given event so that we can determine whether or not they're available who's purchased them if they've been purchased their price stuff like that so these are our core entities .**  
   Quan trọng nhất có lẽ là ticket. Ticket table chứa toàn bộ vé của từng sự kiện để xác định vé còn trống hay không, ai đã mua nếu vé đã được mua, giá vé và những thông tin tương tự. Đây là các thực thể cốt lõi của chúng ta.

41. **Now one thing that you can do is that you know next to these you can mark down what all of their fields would be name description Etc if you know them at this point I usually suggest and for me if I was going and doing an interview right now I would just stick to the core entities.**  
   Bạn có thể ghi ngay các field bên cạnh từng thực thể, như name, description…, nếu đã biết ở thời điểm này. Nhưng nếu là tôi đi phỏng vấn, tôi sẽ chỉ dừng ở các core entities.

42. **And I would be clear to my interviewer like I'm not going to detail the key fields and columns yet because the reality is I don't I don't quite know them yet I'm too early in my design they're going to evolve naturally.**  
   Tôi sẽ nói rõ với người phỏng vấn rằng chưa mô tả chi tiết các field và column, vì thực tế còn quá sớm để biết chính xác. Chúng sẽ dần hình thành khi thiết kế tiến triển.

43. **So instead I'm just going to get a clear sense of what my core entities are and then as I move into the high level design and you'll see this when we get there we'll be more explicit about exactly the fields that matter but for now I would stop here and with the with the core apis defined I would move on to API.**  
   Thay vào đó, trước hết hãy nắm rõ các thực thể cốt lõi. Khi chuyển sang thiết kế tổng thể, chúng ta sẽ cụ thể hóa những field thực sự quan trọng. Tạm thời dừng ở đây rồi chuyển sang API. [Nguồn nói nhầm “core APIs” ở đoạn chuyển tiếp; ngữ cảnh đang nói đến core entities.]

## 5. API xem sự kiện và tìm kiếm

44. **And so these are strictly speaking the user facing apis these are the API the client is going to be making in order to satisfy the functional requirements and so the way that you do this when you get here is that you should look back at your functional requirements and create an API or in some cases more than one API in order to satisfy each of these requirements.**  
   Cụ thể, đây là các API hướng tới người dùng: client gọi chúng để thực hiện functional requirements. Cách làm là nhìn lại từng yêu cầu và tạo một API, hoặc đôi khi nhiều API, để đáp ứng yêu cầu đó.

45. **And they should exchange return take as input the entities or you know properties fields of these entities so let's run through an example of that book tickets let's do that one last Maybe because it's the most involved let's start with the simplest view an event.**  
   Dữ liệu được trao đổi, trả về hoặc nhận làm đầu vào nên là các entity, hoặc thuộc tính, field của chúng. Hãy xem ví dụ. Đặt vé phức tạp nhất nên để cuối; trước hết bắt đầu với chức năng đơn giản nhất là xem sự kiện.

46. **So in order to view an event I'm going to have a GET call I'm use a rest API that's what you'll typically do in these interviews in most cases though you should consider other options GraphQL being the main other one.**  
   Để xem sự kiện, tôi sẽ dùng một lời gọi GET. Ở đây tôi chọn REST API, cũng là lựa chọn thường gặp trong những buổi phỏng vấn này. Dù vậy, bạn nên cân nhắc các phương án khác, trong đó GraphQL là lựa chọn thay thế chính.

47. **So I'm going to have get event and then I'm going to have this path parameter of event ID and so users can pass in an event ID and what they'll get an exchange is an event object they'll need to get information about that venue they'll need to get information about that performance this is everything needed for us to render a page about this event.**  
   Ta có API GET event với event ID là path parameter. Người dùng truyền event ID và nhận lại một event object, thông tin venue, thông tin performer — mọi thứ cần để hiển thị trang sự kiện.

48. **And then we'll also need a list of tickets this is going to be so that we can render the seat map so like what tickets are available where's their seat Etc so take an event ID and return these entities that's going to be for viewing an event very easy .**  
   Ta cũng cần danh sách ticket để vẽ sơ đồ ghế: vé nào còn trống, vị trí ghế ở đâu… Như vậy, API nhận event ID và trả về các entity này để phục vụ việc xem sự kiện. Rất đơn giản.

49. **Now we can look back up here and we can go next for searching for an event so if you want to search for an event you would do get maybe we'll have a search endpoint and this search endpoint can take in things like maybe a search term this can be free text so something like this and it would also probably take in a location.**  
   Tiếp theo là tìm kiếm sự kiện. Ta có thể dùng GET với một search endpoint. Endpoint này nhận search term dạng văn bản tự do, cùng location.

50. **And so maybe this location is latitude/longitude I'm just going to have it abstracted as location for now maybe we have a type or a category so this is something like is it a sporting event music Etc dot dot dot maybe there's some other query parameters that you would care about date is probably a really important one too right here like date ranges .**  
   Location có thể là latitude/longitude; tạm thời tôi chỉ biểu diễn trừu tượng là location. Có thể thêm type hoặc category, chẳng hạn sự kiện thể thao hay âm nhạc, và những query parameter khác. Date cũng quan trọng, ví dụ một khoảng ngày.

51. **These are all the optional fields that you can search for and what this is going to return is that this is going to return I'm going to use this is just pseudo code here derived or inspired by typescript but partial event a list of partial events and the reason that I say partial here and this isn't particularly interesting for the interview you can denote this however you want .**  
   Đây đều là các field tùy chọn để tìm kiếm. Kết quả trả về là danh sách partial event. Tôi đang viết pseudocode theo phong cách TypeScript; cách ký hiệu cụ thể không quá quan trọng trong phỏng vấn, bạn có thể biểu diễn tùy ý.

52. **But just so it's clear this is because I'm going to return just just a limited amount of information from that event like the name the description the performer whatever it may be because I just need enough to show those search results and then you'll click on those search results and and hit this API endpoint to get the full detail .**  
   Để rõ hơn, “partial” nghĩa là chỉ trả về một phần thông tin của event, như tên, mô tả, performer… Ta chỉ cần đủ để hiển thị kết quả tìm kiếm. Khi người dùng nhấp vào kết quả, client gọi API xem sự kiện để lấy đầy đủ chi tiết.

53. **But here's our search endpoint so we have a basic endpoint to satisfy viewing events a basic endpoint to view searching for events and the last thing that we need to do is satisfy booking a ticket so this one's more interesting and the reason that I paused before coming back in into this one is because you'll notice or it's important to notice that booking is actually a two-phase process.**  
   Như vậy, ta có endpoint cơ bản cho xem sự kiện và endpoint cơ bản cho tìm kiếm. Việc cuối cùng là hỗ trợ đặt vé. Đây là phần thú vị hơn, và lý do tôi để lại sau là cần nhận ra đặt vé thực chất gồm hai giai đoạn.

## 6. API đặt vé hai giai đoạn

54. **So if you ever used a Ticketmaster or if you've ever bought an airline ticket you would know that what you usually do is you see a seat map or you see an airplane map you choose a seat and then you go to a second phase where you're actually going to purchase that ticket.**  
   Nếu từng dùng Ticketmaster hoặc mua vé máy bay, bạn sẽ biết: trước tiên xem sơ đồ ghế hoặc sơ đồ máy bay, chọn ghế, rồi sang giai đoạn thứ hai để thực sự mua vé.

55. **And so in that second phase you usually have a timer or a countdown maybe 10 minutes in order to actually purchase that ticket and for that 10 minutes that ticket's reserved for you so you click on a ticket it ends up being reserved you then have 10 minutes to actually book it if you don't book it that ticket goes back to available and that's the same pattern that we'll have here.**  
   Ở giai đoạn thứ hai thường có đồng hồ đếm ngược, có thể 10 phút, để hoàn tất mua vé. Trong 10 phút đó, vé được giữ riêng cho bạn. Bạn nhấp vào vé, vé được giữ chỗ, rồi có 10 phút để đặt mua. Nếu không mua, vé trở lại trạng thái còn trống. Chúng ta cũng sẽ dùng mô hình này.

56. **So in an interview some candidates because they have experience with these sorts of things they've thought about that they know that they know that it's two-phase and that's usually awesome to see but it's not a requirement if I see that a user writes a single endpoint for booking a ticket then I'll point out actually this is going to be a two-phase process and then they'll they'll amend it accordingly.**  
   Trong phỏng vấn, một số ứng viên từng trải nghiệm nên đã biết luồng này có hai giai đoạn; nhận ra điều đó là điểm tốt, nhưng không phải bắt buộc. Nếu ứng viên chỉ viết một endpoint đặt vé, tôi sẽ giải thích rằng cần hai giai đoạn và họ điều chỉnh lại.

57. **So what we'll end up doing here is is we'll have some posts and we'll maybe call it booking and the first endpoint is going to be just to reserve and this is going to take in in the body just a ticket ID.**  
   Ta sẽ có các request POST, có thể đặt dưới booking. Endpoint đầu tiên dùng để reserve và chỉ nhận ticket ID trong request body.

58. **And so there's variations of this problem where maybe you can reserve multiple tickets you can click on multiple seats we're going to make it simple and just say there's a single seat that you click on that seat's associated with a ticket and you're going to get that ticket ID as the input and you're going to want to reserve it.**  
   Một số biến thể cho phép giữ nhiều vé, chọn nhiều ghế. Ở đây ta đơn giản hóa: chỉ nhấp một ghế, ghế gắn với một ticket, lấy ticket ID đó làm đầu vào để giữ chỗ.

59. **You'll notice that I don't have user ID actually in the body here this is on purpose some candidates will put user ID here on it's it's a security concern you wouldn't past or post a user ID in the in the request body because that could be altered I could come in here and then post a reservation on behalf of somebody else so long as I knew that user ID.**  
   Bạn sẽ thấy tôi cố ý không đặt user ID trong body. Một số ứng viên làm vậy, nhưng nó gây lo ngại về bảo mật: user ID trong request body có thể bị sửa. Nếu biết ID người khác, tôi có thể gửi yêu cầu giữ chỗ dưới danh nghĩa họ.

60. **So instead usually user information is kept in the header either via JWT or a session token and that's usually nice to note in your interview kind of shows some technical Excellence but you don't need to spend too much time here.**  
   Thay vào đó, thông tin người dùng thường nằm trong header, thông qua JWT hoặc session token. Nhắc điều này trong phỏng vấn giúp thể hiện sự vững vàng kỹ thuật, nhưng không cần dành quá nhiều thời gian.

61. **Then the second thing that you're going to do that's going to be your reservation this is going to reserve a ticket for 10 minutes and the user client is going to go to a payment page and you're then going to try to fill out that payment and so now we'll have another endpoint to confirm.**  
   Bước giữ chỗ này dành vé cho người dùng trong 10 phút, rồi client chuyển sang trang thanh toán để họ nhập thông tin. Sau đó, ta cần một endpoint khác để confirm.

62. **Again our header is going to have that JWT we're going to need the ticket ID to say which one we're confirming and then we'll have some payment details probably and so we'll offload this to stripe thirdparty payment services.**  
   Header tiếp tục chứa JWT. Ta cần ticket ID để biết xác nhận vé nào và có thể cần thêm payment details. Việc xử lý thanh toán sẽ giao cho dịch vụ bên thứ ba là Stripe.

63. **Stripe has things called payment intents which use common client libraries that you can set up either in react or or raw JavaScript whatever it may be in order to get this payment information and this will be posted back then to your server.**  
   Stripe có khái niệm payment intent và các client library thông dụng có thể dùng trong React hoặc JavaScript thuần để thu thập thông tin thanh toán. Thông tin đó sau đó được gửi về server.

64. **So we have our two endpoints just to recap for booking a ticket the first to reserve and the second to confirm and so maybe this isn't a post CU we're not creating a new entry here maybe this is just a put or a patch respectively but but certainly not the most important thing.**  
   Tóm lại, đặt vé có hai endpoint: reserve trước, confirm sau. Có lẽ endpoint sau không nên là POST vì không tạo bản ghi mới; có thể dùng PUT hoặc PATCH tương ứng. Tuy nhiên, đây chắc chắn không phải điểm quan trọng nhất.

65. **Awesome so that satisfies our core entities and our core apis and then in the next section we're going to use these apis in order to build up our high-level design.**  
   Như vậy, ta đã xác định xong core entities và các API chính. Trong phần tiếp theo, chúng ta sẽ dùng các API này để xây dựng thiết kế tổng thể.

## 7. Thiết kế tổng thể: client, API Gateway và xem sự kiện

66. **All right so at this point you should be about 15 minutes into the interview which leaves you about 20 minutes to do your high-level design and your deep Dives give or take depending on your level maybe it's taking you a little bit longer to get here and that would be totally fine as well but the next step we've done our requirements core entities and apis let's let's get into that high-level design.**  
   Đến đây, bạn nên đã dùng khoảng 15 phút phỏng vấn, còn khoảng 20 phút cho thiết kế tổng thể và đào sâu, tùy cấp độ. Nếu mất thêm một chút thời gian cũng không sao. Ta đã có yêu cầu, core entities và API; giờ chuyển sang thiết kế tổng thể.

67. **So again the high-level Design's goal is to create a simple design that satisfies our three functional requirements so in order to do that zoom out a little bit the first thing our design is going to have is the client it's going to be the user that's interfacing with our service.**  
   Mục tiêu của thiết kế tổng thể là tạo một thiết kế đơn giản đáp ứng ba functional requirements. Thành phần đầu tiên là client, đại diện phía người dùng tương tác với dịch vụ.

68. **And then we're going to opt for a microservices architecture this is by far the most common setup in these types of interviews if you're not sure which to go with which architecture to go with microservices is probably the right call .**  
   Tiếp theo, ta chọn kiến trúc microservices. Đây là cách tổ chức phổ biến nhất trong dạng phỏng vấn này. Nếu chưa chắc nên chọn kiến trúc nào, microservices có lẽ là lựa chọn phù hợp.

69. **So for that reason we're going to have an API Gateway the API gateway's main responsibility is to take incoming API requests and Route them to the correct server the correct micros service it also does some other things we can note those it does authentication it often does rate limiting and then of course as we just mentioned routing is that most important one.**  
   Vì vậy, ta có một API Gateway. Trách nhiệm chính của nó là nhận API request và chuyển đến đúng server, đúng microservice. Nó còn xử lý authentication, thường cả rate limiting, và tất nhiên là routing như vừa đề cập.

70. **So when we build up our high level design what we're going to do is we're just going to go one by one through our API requests and of course our API request mapt back to our functional requirements so we can start with this one viewing an event what happens when the client the user ends up has having a GET request to an event ID in order to view an event well let's draw that out.**  
   Khi xây dựng thiết kế tổng thể, ta sẽ đi lần lượt qua từng API request; mỗi API lại tương ứng với một functional requirement. Bắt đầu từ xem sự kiện: khi client gửi GET request với event ID, hệ thống xử lý thế nào? Hãy vẽ ra luồng đó.

71. **So what would happen is first they're going to hit our API Gateway our API Gateway is going to Route them to the correct micros service in this case I'm going to call it the what am I doing I'm going to call this the event CRUD Service .**  
   Đầu tiên, request đi vào API Gateway. Gateway chuyển request đến đúng microservice; ở đây tôi gọi là Event CRUD Service.

72. **So while it's responsible for creating reading updating and deleting events you know most of those other crowd operations are out of scope for this problem we're just handling that view path but that would be handled in this microservice.**  
   Service này chịu trách nhiệm tạo, đọc, cập nhật và xóa event. Tuy nhiên, phần lớn các thao tác CRUD khác nằm ngoài phạm vi bài toán; chúng ta chỉ xử lý luồng xem sự kiện trong microservice này.

73. **So that request is going to hit this service and then the service is simply going to read off of our database so we'll have a database here and this database is going to store those core entities that we talked about so we're going to have an event table let me zoom in we're going to have an event table.**  
   Request đến service, rồi service đơn giản đọc từ database. Database lưu các thực thể cốt lõi đã nói đến, bắt đầu với event table.

74. **And that event table is going to have an ID it's going to have a foreign key to a venue ID needs to be held somewhere there's going to be some performer or team obviously it'll have a name description dot dot dot bunch of different metadata .**  
   Event table có ID, foreign key trỏ tới venue ID vì sự kiện cần địa điểm tổ chức, performer hoặc đội thi đấu, name, description và nhiều metadata khác.

75. **And then additionally maybe importantly it's also going to have a on to many relationship with all the tickets so this isn't going to actually be the ticket information this is just going to be foreign keys to all of the different tickets cool so that's our event table .**  
   Một điểm quan trọng nữa là event có quan hệ một-nhiều với các ticket. Phần đang được vẽ không phải dữ liệu ticket thực tế mà là liên kết foreign key đến các ticket khác nhau. Đó là event table.

76. **They're less important so we won't spend as much time on them but we mentioned them so we'll have a venue which will have an ID it'll have some location if it's probably going to have a seat map some stuff like that oops and then we'll also have a performer it'll have an ID dot dot dot who cares you know the details there cool.**  
   Venue và performer ít quan trọng hơn nên không cần dành nhiều thời gian, nhưng đã nhắc đến thì ta cũng mô tả. Venue có ID, location, có thể có seat map và các thông tin tương tự. Performer có ID cùng các field khác; chi tiết ở đây không đáng tập trung.

77. **And then while we'll we'll probably come back to it you know we'll also have our ticket table and that ticket table it'll be an ID per ticket probably a seat price Etc right so seat here is like the location and then of course it's going to have a relation back to an event so this is everything that's stored in in this database .**  
   Ta cũng có ticket table và có thể sẽ quay lại sau. Mỗi ticket có ID, vị trí ghế, giá và các thông tin khác. Seat ở đây là vị trí chỗ ngồi. Tất nhiên, ticket còn có quan hệ ngược lại với event. Đây là những dữ liệu lưu trong database.

78. **We can opt for you know here's where that SQL nosql conversation comes in I'll talk a little bit about why that's probably not relevant but at least for this database we talked about consistency being important for tickets in particular there's obviously some decent relationships between this data we've shown that now one to one one to many.**  
   Đây là lúc thường xuất hiện cuộc trao đổi SQL hay NoSQL. Tôi sẽ giải thích vì sao cách tranh luận đó có lẽ không quan trọng. Với database này, consistency rất quan trọng, nhất là với ticket; dữ liệu cũng có các quan hệ một-một và một-nhiều như đã vẽ.

79. **So these are the properties that matter to us I'm going to go with PostgreSQL a SQL database under the justification that one it's it's one that I use frequently and it certainly satisfies our requirements here for ACID properties on tickets allows for the ability to do transactions and a you know it's it's good for these SQL queries where we'll have to have some mild relationships.**  
   Đó mới là những đặc tính cần quan tâm. Tôi chọn PostgreSQL, một SQL database, vì thường xuyên dùng nó và nó đáp ứng yêu cầu: tính chất ACID cho ticket, khả năng thực hiện transaction và hỗ trợ những truy vấn có quan hệ giữa dữ liệu.

80. **But it's worth knowing that like a nosql database would have been fine here too you could have chose DynamoDB and actually in your interview no SQL versus SQL is kind of an old debate like it's it's not that interesting what's more interesting is the qualities of the database that you need.**  
   Tuy nhiên, NoSQL cũng có thể phù hợp, chẳng hạn DynamoDB. Trong phỏng vấn, SQL so với NoSQL là cuộc tranh luận khá cũ và không quá thú vị. Điều đáng trao đổi hơn là những đặc tính database bạn thực sự cần.

81. **Because the reality is most of the things that a SQL database can do a nosql database can do nowaday and most of days that is things that a SQL database can do and no SQL database can do so you can have ACID properties on DynamoDB for example totally fine.**  
   Thực tế, nhiều khả năng của SQL database ngày nay cũng có ở NoSQL database và ngược lại. Chẳng hạn, DynamoDB cũng có thể cung cấp tính chất ACID, nên lựa chọn đó hoàn toàn có thể chấp nhận được.

82. **Actually in the interview it sometimes not even sometimes it shows the candidates seniority when they understand that's kind of not a relevant debate like many mid-level candidates will go SQL versus no SQL and sort of try to break all of this down whereas the more senior candidates just say here are the qualities of the database that I need either of these would have worked in this case I'm going to go with PostgreSQL because it's the one that I'm I'm most familiar with and it'll do just fine for the job cool great and we move on .**  
   Trong phỏng vấn, nhận ra cuộc tranh luận đó không còn quá phù hợp còn thể hiện mức độ senior. Nhiều ứng viên mid-level cố phân tích SQL so với NoSQL, còn ứng viên senior hơn chỉ nêu các đặc tính cần có, nói rằng cả hai đều dùng được, rồi chọn PostgreSQL vì quen thuộc và đủ đáp ứng công việc. Như vậy là tốt và có thể chuyển tiếp.

83. **So this is this is that appropriate time to map out the fields and the columns I mentioned that we would come back to this at this point I put them right next to my database because typically they evolve and you'll see this they'll evolve in this design too but this is what we know for now.**  
   Đây là thời điểm phù hợp để mô tả field và column như tôi đã hẹn. Tôi đặt chúng cạnh database vì chúng thường tiếp tục thay đổi trong quá trình thiết kế, và bài này cũng vậy. Đây là những gì chúng ta biết ở hiện tại.

84. **So coming back to that get request a user is going to want to view an event so they're going to hit our event CRUD service we'll get the event details the venue and the performer from a join as well as you know the tickets that are available and we'll return that back to the client so very simple that satisfies our first API endpoint here.**  
   Quay lại GET request: người dùng muốn xem sự kiện nên request đến Event CRUD Service. Service lấy event details, join để lấy venue và performer, lấy các ticket còn trống, rồi trả về client. Rất đơn giản, và như vậy đã đáp ứng endpoint đầu tiên.

## 8. Tìm kiếm cơ bản và luồng đặt vé

85. **The second one is our search endpoint our search endpoint for that let's do this I'm going to move these down a little bit maybe okay and then I'm going to add a search service so I'm going to add a search service and for now in our high-level design I'm going to do this as simple as humanly possible and that means that I'm just going to do this.**  
   Endpoint thứ hai là tìm kiếm. Ta thêm một Search Service. Trong thiết kế tổng thể ban đầu, tôi sẽ triển khai theo cách đơn giản nhất có thể.

86. **So a user is going to search for something let's maybe copy this so that it's close and clear they're going to search for something and at least based on term type date Etc this can just be a SQL query so it can be something like select star from our DB where type in whatever and term or you know name like whatever our term is you kind of get the picture here this would work.**  
   Người dùng tìm kiếm theo term, type, date… Trước mắt, đây có thể chỉ là một SQL query: SELECT các bản ghi trong database có type phù hợp và name khớp với term thông qua LIKE. Bạn hiểu ý của truy vấn minh họa này; nó có thể hoạt động.

87. **Now for what it's worth this totally sucks and it's incredibly slow and the reason it's incredibly slow is these wild cards here mean that we need to scan this entire database we need to do an entire DB scan to see if any of the names match whatever term was inputed here that's not going to cut it.**  
   Tuy nhiên, cách này rất chậm. Các wildcard khiến ta phải quét toàn bộ database để kiểm tra tên nào khớp với từ khóa đầu vào. Điều đó sẽ không đáp ứng được yêu cầu lâu dài.

88. **But for now in my high-level design I'm going to leave it like this and I'm going to come back to this and I might even say that in the interview I'm going to say this isn't going to cut it I'm going to come back and optimize this once I've satisfied all of my functional requirements first so that's our very simple search case .**  
   Tạm thời tôi vẫn giữ nó trong thiết kế tổng thể và sẽ quay lại sau. Khi phỏng vấn, tôi cũng sẽ nói rõ: cách này chưa đủ tốt; tôi sẽ tối ưu sau khi đã đáp ứng mọi functional requirement. Đó là luồng tìm kiếm đơn giản ban đầu.

89. **The last thing that we need to do is we need to satisfy booking so again two-step booking flow reserve a ticket and then confirm the purchase of that so in order to do this I am going to add a new service which is going to be my booking service.**  
   Cuối cùng là đặt vé, vẫn với luồng hai bước: giữ vé rồi xác nhận mua. Để làm việc này, tôi thêm Booking Service.

90. **And so that first request is going to come in this is going to be that kind of reserve request that reserve request comes in and what do we do the first thing that we do is we update our database so this is going to be a single direction we update our database here .**  
   Request đầu tiên là reserve. Khi nhận request, việc đầu tiên ta làm là cập nhật database.

91. **Such that for this ticket ID remember this Reserve came with a ticket ID so for this ticket ID we'll look up that Row in our table and then we'll update a status column so we'll add a new column for status and this is going to be either available reserved or booked and so we'll update it in this case to reserve served and then our user will return to the client saying success 200.**  
   Request reserve có ticket ID. Ta tìm row tương ứng trong ticket table và cập nhật một column mới là status. Status có thể là available, reserved hoặc booked. Trong bước này, ta chuyển nó thành reserved rồi trả về client kết quả thành công, HTTP 200.

92. **And then the next request that's going to come in is that purchase request or that confirm request it's also going to take in a ticket ID as well as those payment details right so that guy's going to come in now we're going to use stripe a third party payment processor .**  
   Request tiếp theo là purchase hoặc confirm. Nó cũng nhận ticket ID cùng payment details. Ta sẽ dùng Stripe làm bên thứ ba xử lý thanh toán.

93. **In almost all of these cases you can abstract out away the payment unless it's an interview that's like specific for a payment team or has specifics to do with you needing to design a payment system but we're just going to use stripe.**  
   Trong hầu hết bài toán như vậy, bạn có thể trừu tượng hóa phần thanh toán, trừ khi phỏng vấn cho đội chuyên về payment hoặc đề bài yêu cầu thiết kế hệ thống thanh toán. Ở đây, ta chỉ dùng Stripe.

94. **Because it's interesting the way that this works is that you actually call out to stripe with the payment information you're going to post to stripe and then stripe is going to handle that payment asynchronously it needs to call out to the credit card companies determine whether or not it can be paid for it happens very quickly for what it's worth but it handles that asynchronously.**  
   Một điểm thú vị là cách tích hợp: bạn gửi POST đến Stripe với thông tin thanh toán. Stripe xử lý bất đồng bộ, liên hệ các công ty thẻ tín dụng để xác định có thể thanh toán hay không. Việc đó diễn ra rất nhanh, nhưng vẫn được xử lý bất đồng bộ.

95. **And then it calls back to your system not by responding to this single request but actually via a web hook that you've set up so you're going to register a call back URL and you'll have some endpoints in your booking service Wrong Way Around you'll have some endpoint in your booking service which is exposed for this to call back to.**  
   Sau đó Stripe gọi lại hệ thống, không phải bằng response của request ban đầu mà qua webhook bạn thiết lập. Bạn đăng ký callback URL và có một endpoint được mở trên Booking Service để nhận callback đó.

96. **So just good to know but but not necessary maybe for the interview the point is we'll get the payment information we'll call out to stripe stripe will handle that reach out to the credit card companies Etc the bank and then respond with what happened.**  
   Đây là điều nên biết, dù có thể không bắt buộc trong phỏng vấn. Ý chính là ta nhận payment information, gọi Stripe; Stripe làm việc với công ty thẻ, ngân hàng rồi thông báo kết quả.

97. **And it's going to respond if that response is that it was successfully able to pay then great what we're going to do then is we're going to reach back out to our database go to the ticket table and update this status now to booked amazing.**  
   Nếu kết quả cho biết thanh toán thành công, ta quay lại database, vào ticket table và cập nhật status thành booked.

98. **And it would probably not only be booked but we'll also have like a user ID here who actually booked it and now this ticket is no longer available it's assigned to that user maybe we'd send them an email all of this I'm going to consider that out of scope but that's what's going to happen in the happy path here so this is sort of our high level design.**  
   Có lẽ ta còn thêm user ID để biết ai đã mua. Vé không còn khả dụng và được gán cho người dùng đó. Có thể gửi email cho họ, nhưng tôi xem phần đó là ngoài phạm vi. Đây là happy path của thiết kế tổng thể.

## 9. Vé giữ chỗ hết hạn: timestamp và cron job

99. **But a a stute listeners Watchers would have realized that there's something wrong with this two-phase booking process right now.**  
   Những người xem tinh ý sẽ nhận ra luồng đặt vé hai giai đoạn hiện có vấn đề.

100. **And specifically what's wrong is that if a user were to click on a seat and then go to the payment page and on the payment page they have that 10-minute countdown what happens if that 10 minutes is exceeded what happens if they just closed their laptop and we're done they decided they didn't actually want this ticket.**  
   Cụ thể, người dùng chọn ghế rồi đến trang thanh toán với đồng hồ đếm ngược 10 phút. Nếu quá 10 phút thì sao? Nếu họ đóng laptop và quyết định không mua vé nữa thì sao?

101. **Well in our case what would happen is that this status would stay reserved forever and what that means is that when we show users the seat map we'd be quering our database for tickets that are available which would exclude the reserved of course and that seat would basically just be infinitely reserved for that user which is wrong and that doesn't meet our requirements of it needing to expire after 10 minutes.**  
   Trong thiết kế hiện tại, status sẽ mãi là reserved. Khi hiển thị seat map, ta query các ticket available nên loại bỏ vé reserved. Kết quả là ghế bị giữ vô thời hạn cho người dùng đó, trái với yêu cầu hết hạn sau 10 phút.

102. **So how could we handle that the first thing that we could do is that we can add an additional call here with the time stamp with the time stamp of when oh my gosh with the time stamp of when this thing was reserved so reserved timestamp.**  
   Xử lý thế nào? Đầu tiên, ta có thể thêm một column lưu thời điểm vé được giữ chỗ: reserved timestamp.

103. **And now what we can do is that when we read the database to see what's available this query would look like select all tickets where the status is available and or excuse me or it's reserved but the re reserved time stamp is more than 10 minutes ago so we made this query a little bit more complicated but this would absolutely work .**  
   Khi đọc database để xem vé còn trống, query sẽ lấy các ticket có status available, hoặc có status reserved nhưng reserved timestamp đã cách hiện tại hơn 10 phút. Truy vấn phức tạp hơn một chút nhưng hoàn toàn hoạt động được.

104. **Now this is an okay option the one downside of this option is that you make your database and your data model here a bit confusing you have a status of Reserve while things aren't actually in a reserve status and you need to keep these two things consistent with one another that sort of sucks.**  
   Đây là phương án chấp nhận được, nhưng có nhược điểm: database và data model hơi khó hiểu. Status ghi reserved trong khi vé thực tế không còn được giữ chỗ, và bạn phải giữ hai thông tin này nhất quán với nhau. Điều đó khá bất tiện.

105. **So there's something else that we can do and we can introduce for example a cron job here and this cron job might run every 10 minutes or so and it's responsible for querying the database for every ticket querying the database for every ticket that's in a reserve status and then checking its Reserve time stamp and if it's been more than 10 minutes since the resered time stamp then it's going to set the status back to available.**  
   Một cách khác là thêm cron job chạy khoảng mỗi 10 phút. Job query database để lấy các ticket có status reserved, kiểm tra reserved timestamp, và nếu đã quá 10 phút thì đặt status về available.

106. **So that's what this cron job would do now this works and is totally a valid approach and in fact for mid-level candidates this is this is kind of a passing approach for the interview.**  
   Đó là nhiệm vụ của cron job. Cách này hoạt động, hoàn toàn hợp lệ và với ứng viên mid-level có thể đủ để đạt trong phỏng vấn.

107. **Now for senior and certainly staff principal and Beyond this wouldn't quite be enough and the reason it wouldn't be enough is because there's a Delta that gets introduced here we'll call it n between the time when a ticket should have been unreserved and the time when our cron job Ran.**  
   Nhưng với senior, và chắc chắn với Staff, Principal trở lên, như vậy chưa đủ. Lý do là xuất hiện một độ trễ, gọi là n, giữa thời điểm đáng lẽ vé phải hết giữ chỗ và thời điểm cron job chạy.

108. **So if our cron job ran every 10 minutes or so and we had a ticket that was supposed to be unreserved at noon but our cron job didn't run again until 12:09 then n equals 9 we had 9 minutes where this thing was should have been available but instead it was reserved and ultimately the ticket was reserved for 19 minutes not just 10 as was expected.**  
   Ví dụ cron job chạy mỗi 10 phút. Một vé lẽ ra phải được trả lại lúc 12:00 nhưng job đến 12:09 mới chạy, thì n = 9. Suốt 9 phút đó, vé lẽ ra phải available nhưng vẫn reserved. Cuối cùng, vé bị giữ 19 phút thay vì 10 phút như dự kiến.

## 10. Distributed lock bằng Redis và TTL

109. **So we need something that's a bit more real time and to do this we can do something a bit more sophisticated we can get rid of the cron job we can actually get rid of the reserve time stamp as well as well as this Reserve status and instead we're going to introduce a distributed lock.**  
   Vì vậy, ta cần giải pháp gần thời gian thực hơn. Ta có thể bỏ cron job, bỏ reserved timestamp và cả status reserved, thay bằng distributed lock.

110. **So we'll call this our ticket lock and we can use Redis you can use kind of any in memory cache here but what this is going to be used for is that when a ticket gets reserved instead of updating our ticket table at all we're just going to keep track of that here and we're going to keep track of it with a TTL.**  
   Ta gọi nó là ticket lock và có thể dùng Redis, hoặc một in-memory cache phù hợp. Khi vé được reserve, thay vì cập nhật ticket table, ta chỉ theo dõi việc giữ chỗ ở đây bằng TTL.

111. **So we'll have some key value pair of ticket ID to maybe just a Boolean of true that part doesn't doesn't matter and then a TTL of 10 minutes and so that means that after 10 minutes this key value pair is immediately going to be deleted from our database.**  
   Ta lưu một cặp key-value, key là ticket ID, value có thể chỉ là boolean true; chi tiết value không quan trọng ở đây. TTL là 10 phút. Sau 10 phút, cặp key-value này sẽ bị xóa khỏi kho dữ liệu.

112. **So how would this work when a user tries to reserve a ticket from that first API request we're not going to write to the database at all instead we're simply going to put that ticket in our lock we're going to lock that ticket for 10 minutes by setting the ticket ID with a TTL of 10 minutes awesome now if 10 minutes elapses or actually maybe let me not keep my head of Myself by doing that we know now things are locked.**  
   Luồng hoạt động thế nào? Khi người dùng gửi API request đầu tiên để reserve, ta không ghi database mà chỉ đặt ticket vào kho lock, khóa ticket bằng key ticket ID với TTL 10 phút. Như vậy, ta biết vé đã được giữ chỗ.

113. **And so in our event CRUD service when we want to for a given event get all of the tickets for that event and see whether or not they're available we would need to First query our database for all tickets that have a status of available.**  
   Trong Event CRUD Service, khi cần lấy các ticket của event và xem chúng còn trống không, đầu tiên ta query database lấy các ticket có status available.

114. **And then for each of those ticket IDs we would need to look them up in Redis to see if they're reserved if they are we would remove them from that list of available tickets and send it back to our client great.**  
   Sau đó, với từng ticket ID, ta kiểm tra Redis xem nó có đang được giữ chỗ không. Nếu có, loại nó khỏi danh sách vé khả dụng rồi trả danh sách còn lại về client.

115. **Now in the case of that user who closed their laptop you know before they were able to confirm their payment this is going to expire immediately at 10 minutes so if a user at 10 minutes and 1 second 10 seconds whatever it wants is going to be queries to get our seat map again and to get the available tickets now when we cross reference it with a ticket lock that ticket ID is no longer going to be there.**  
   Với người dùng đóng laptop trước khi xác nhận thanh toán, lock sẽ hết hạn ở mốc 10 phút. Nếu người khác query lại seat map và các vé còn trống sau 10 phút 1 giây hay 10 giây, khi đối chiếu ticket lock, ticket ID đó không còn tồn tại nữa.

116. **And as a result that ticket is going to be available and it's going to be shown to the client for them to be able to book it easy so this is a super easy elegant solution to use a distributed lock here.**  
   Vì vậy, vé trở lại khả dụng và xuất hiện trên client để người khác đặt. Đây là một giải pháp distributed lock đơn giản và gọn gàng.

117. **And the reason that we use a distributed lock as opposed to maybe just keeping this in memory in the booking service is because there's going to be multiple instances of this booking service right this isn't a single machine this isn't a single compute resource this is going to horizontally scale and they all need to have the same consistent singular view of the lock.**  
   Ta dùng distributed lock thay vì chỉ lưu trong memory của Booking Service vì service có nhiều instance. Nó không phải một máy hay một tài nguyên tính toán duy nhất mà sẽ scale ngang; mọi instance cần cùng nhìn thấy một trạng thái lock nhất quán.

118. **And so that's why we separate this out and have it as it kind of as its own in memory cache here hopefully that makes sense this sort of the optimal the optimal answer .**  
   Đó là lý do tách lock thành một in-memory cache riêng. Hy vọng bạn hiểu; theo người nói, đây là câu trả lời tối ưu cho phần này.

119. **I'll mention just quickly sometimes candidates will ask or want to go into an interviewer may ask like what happens if this lock goes down well if this lock goes down then you put have the following issue one we'd immediately bring a new one up we would detect that this is down and we would immediately bring a new one up.**  
   Tôi nói thêm một tình huống mà ứng viên hoặc người phỏng vấn có thể hỏi: nếu kho lock ngừng hoạt động thì sao? Ta phát hiện lỗi và lập tức khởi tạo một instance mới.

120. **But that means that any users that reserved a ticket in that last 10 minutes lost their reservation and so in theory for a 10-minute window we could have several users go to a payment page and try to book the same ticket.**  
   Nhưng điều đó có nghĩa là mọi người đã giữ vé trong 10 phút vừa qua đều mất reservation. Về lý thuyết, trong một cửa sổ 10 phút, nhiều người có thể cùng đến trang thanh toán và cố mua một vé.

121. **Now because this is a a PostgreSQL DB here and we still have the ACID properties on the right to available or booked meaning one write needs to complete before another one could read it whoever ends up submitting that purchase first is going to win and the other one's going to get an error.**  
   Vì phía sau là PostgreSQL và việc ghi trạng thái available hoặc booked vẫn có các tính chất ACID, người hoàn tất yêu cầu mua trước sẽ thắng, người còn lại nhận lỗi. Người nói diễn giải ở đây rằng một lần ghi cần hoàn thành trước khi lần đọc khác thấy kết quả.

122. **And this is a a bad user experience it sucks for those users in that 10-minute window they're going to have a bad user experience and this is a conversation that we would have with the product team like is this okay is it okay that in the unlikely event we have a a disaster where our lock goes down then we'll have a small 10-minute period where we're not going to lose our consistency guarantees but our users are going to have a bad experience.**  
   Đây là trải nghiệm không tốt với những người trong cửa sổ 10 phút đó. Ta cần trao đổi với đội sản phẩm: liệu có chấp nhận rằng khi xảy ra sự cố hiếm gặp làm kho lock bị mất, hệ thống vẫn giữ được bảo đảm consistency nhưng người dùng gặp trải nghiệm xấu trong một khoảng ngắn hay không?

123. **And I would probably argue that this is fine for what it's worth.**  
   Cá nhân tôi có lẽ sẽ cho rằng đánh đổi đó chấp nhận được.

124. **Okay so this is now our high-level Design This satisfies all of our functional requirements it's not perfect it doesn't scale searches is not great but we'll handle all of that next in our deep Dives.**  
   Đây là thiết kế tổng thể, đáp ứng mọi functional requirement. Nó chưa hoàn hảo, chưa mở rộng tốt và tìm kiếm còn kém, nhưng chúng ta sẽ xử lý tiếp trong phần đào sâu.

## 11. Cách chọn nội dung đào sâu

125. **Okay now for the fun part so with the Deep Dives this is where senior and staff in particular candidates really earn their keep if you're a mid-level candidate what you have right here on the board already might be passing especially if you got that Redis lock most mid-level candidates don't get that far most mid-level candidates land on the on the cron job solution that we discussed.**  
   Giờ đến phần thú vị. Đào sâu là nơi ứng viên senior và Staff thực sự thể hiện năng lực. Với ứng viên mid-level, những gì đã có trên bảng có thể đã đủ đạt, nhất là nếu nghĩ ra Redis lock. Phần lớn ứng viên mid-level chỉ dừng ở giải pháp cron job đã trao đổi.

126. **But you're close here if you're a mid-level candidate your interviewer might ask you a little bit more about how you would scale the system they might ask about search being slow Etc answer those questions well and you probably have this in the back .**  
   Nếu ở cấp mid-level, bạn đã khá gần mức đạt. Người phỏng vấn có thể hỏi thêm cách scale hệ thống hoặc xử lý tìm kiếm chậm. Trả lời tốt những câu đó thì có lẽ bạn sẽ vượt qua.

127. **In any case especially for senior and staff candidates this is the place where you're going to show off your chops where you're going to show off that you can go deep and your goal should be to find one to three places where you can show off that depth.**  
   Dù vậy, đặc biệt với senior và Staff, đây là nơi chứng minh khả năng đi sâu. Mục tiêu nên là tìm từ một đến ba điểm để thể hiện chiều sâu đó.

128. **I'm going to go into detail on a couple of such places but by no means are these the only places they're not the ones an interviewer is explicitly looking for it's really up to you to decide where you lead the conversation from here.**  
   Tôi sẽ phân tích một vài điểm như vậy, nhưng đây không phải những hướng duy nhất hay các mục mà người phỏng vấn nhất định chờ bạn đề cập. Bạn chủ động quyết định hướng dẫn dắt cuộc trao đổi từ đây.

129. **Now the process that you should take when you hit the non-functional or excuse me when you hit the Deep Dives is to reference your non-functional requirements and look at them and see what's missing and that should really inform where you go next with your Deep dive.**  
   Khi vào phần đào sâu, hãy nhìn lại non-functional requirements, xem thiết kế còn thiếu gì và dùng điều đó để định hướng bước tiếp theo.

130. **So we talked a lot about how search wasn't optimized and that's the first place that I want to start and actually you'll notice that oh I went back and added it here already but we originally didn't have low latency search and this was a miss.**  
   Ta đã nói nhiều lần rằng tìm kiếm chưa được tối ưu, nên tôi muốn bắt đầu từ đó. Bạn sẽ thấy tôi đã quay lại bổ sung yêu cầu low latency search; ban đầu tôi đã bỏ sót yêu cầu này.

131. **So this was something that I missed originally in the non-functional requirements I realized it as I was designing the system and it's totally okay to go back and edit it that's something that you can do and should do in the interview that's great so what's the first one that we're going to handle here low latency search.**  
   Tôi nhận ra thiếu sót khi thiết kế. Quay lại sửa yêu cầu là điều hoàn toàn bình thường, và bạn có thể cũng như nên làm vậy trong buổi phỏng vấn. Vậy mục đầu tiên là tìm kiếm với latency thấp.

## 12. Elasticsearch và inverted index

132. **So we come back and our current solution we know is slow the current solution is slow because we do a full table scan on a query like this so this is our API endpoint for search I'm just going to move it out of the way I'm going to delete that.**  
   Giải pháp hiện tại chậm vì truy vấn như đã vẽ đòi hỏi full table scan. Tôi sẽ dời endpoint tìm kiếm sang chỗ khác và xóa phần truy vấn cũ trên sơ đồ.

133. **And the common solution to search problems like this is to introduce a search optimized database and a very popular one and one that I recommend you use in your interviews is called Elasticsearch.**  
   Giải pháp phổ biến cho dạng tìm kiếm này là thêm một database được tối ưu cho search. Một lựa chọn rất phổ biến mà tôi khuyên dùng trong phỏng vấn là Elasticsearch.

134. **And so the way that Elasticsearch works is along with other things it builds an inverted index to make searching documents by terms really quickly so you can imagine that we have an event an event has some text for the name and the description and maybe all of these other things that describe the event and what we're going to do is we're going to tokenize that string or those sets of strings and create terms from them.**  
   Ngoài các cơ chế khác, Elasticsearch xây dựng inverted index để tìm document theo term rất nhanh. Hãy hình dung event có văn bản trong name, description và những field mô tả khác. Ta tokenize một hoặc nhiều chuỗi đó để tạo ra các term.

135. **So you could imagine that the string might be the Philadelphia Eagles are playing in a wild card match up against the Broncos this that and the other I guess that couldn't happen NFC versus AFC but you get my point we would turn that into Philadelphia Eagles playoff Wild Card all those terms.**  
   Ví dụ, chuỗi mô tả có thể nói Philadelphia Eagles thi đấu một trận wild card với Broncos. Thực ra ví dụ này không đúng vì khác NFC và AFC, nhưng bạn hiểu ý: ta tách thành những term như Philadelphia, Eagles, playoff, wild card…

136. **And then we can map those in a hash map of sorts to the documents or in our case the events that those show up in so the word playoff shows up in event one event two and event three and then maybe the word swift like Taylor Swift shows up in event five event six six and event n you get the point.**  
   Sau đó, có thể hình dung một cấu trúc dạng hash map ánh xạ mỗi term đến các document, tức event, có chứa nó. Chẳng hạn “playoff” có trong event 1, 2, 3; còn “swift”, như Taylor Swift, có trong event 5, 6, 9.

137. **And so now you have this really quick lookup such that if somebody searches in description for playoff then we can easily return to them all the events that mentioned playoffs and show them the relevant events based on their search term.**  
   Khi ai tìm “playoff” trong description, ta tra rất nhanh để lấy mọi event có nhắc đến playoff và trả về các sự kiện phù hợp với từ khóa.

138. **And this can be combined not just on description not just on name we would probably search term on each of those Elasticsearch also has support for geospatial queries it actually uses a combination of quad trees and geohashing if I'm not mistaken don't quote me on that but I'm pretty sure.**  
   Không chỉ description, ta cũng có thể tìm term trong name và các field khác. Elasticsearch còn hỗ trợ geospatial query. Nếu tôi nhớ đúng, nó dùng kết hợp quadtree và geohashing; đừng xem lời này là khẳng định chắc chắn, nhưng tôi khá tin là vậy.

139. **And so you can do these sorts of things like searching for location and terms and dates at the same time and it'll use the varying indexes that it's created whether these inverted indexes or geospatial indexes to make it as quick as possible.**  
   Nhờ vậy, bạn có thể đồng thời tìm theo location, term và date. Hệ thống dùng các index phù hợp đã tạo, như inverted index hoặc geospatial index, để truy vấn nhanh nhất có thể.

140. **So Elasticsearch is a really effective solution to make these search queries as quick as possible so we can delete this line and instead we'll search using Elasticsearch.**  
   Elasticsearch là giải pháp hiệu quả để tăng tốc các truy vấn này. Ta bỏ đường truy vấn cũ và chuyển sang tìm kiếm bằng Elasticsearch.

## 13. Đồng bộ dữ liệu từ database chính sang Elasticsearch

141. **And so then the question becomes how do we get data into Elasticsearch and how do we make sure that data is consistent with what's in our primary database.**  
   Câu hỏi tiếp theo: đưa dữ liệu vào Elasticsearch thế nào và làm sao bảo đảm dữ liệu đó nhất quán với database chính?

142. **And so it's important to note that it's not best practice to use Elasticsearch as your primary data store this is usually on the back of durability concerns and it has no support for like complex transaction management .**  
   Lưu ý rằng dùng Elasticsearch làm primary data store không phải thông lệ tốt. Theo người nói, nguyên nhân thường liên quan đến độ bền dữ liệu và việc không hỗ trợ quản lý transaction phức tạp.

143. **Actually we use the Elasticsearch as a primary data store for our first startup and we learned the hard way that it didn't work out very well so I know this from first and experience .**  
   Ở startup đầu tiên, chúng tôi từng dùng Elasticsearch làm primary data store và phải trả giá để nhận ra rằng cách đó không hiệu quả. Đây là kinh nghiệm trực tiếp của tôi.

144. **So as a result of that we need some way to make sure that if anything changes in our primary database that change gets propagated to Elasticsearch and so there's a couple ways that we can do that.**  
   Vì vậy, cần một cơ chế để mọi thay đổi trong database chính được truyền sang Elasticsearch. Có một vài cách thực hiện.

145. **The simplest way is that we just handle this all in our application code so in this case anytime an event is added anytime an event is added we'll write it to our PostgreSQL DB and we'll also write it to Elasticsearch.**  
   Cách đơn giản nhất là xử lý hết trong application code. Mỗi khi thêm event, ta ghi vào PostgreSQL và đồng thời ghi vào Elasticsearch.

146. **Now this puts some complex logic kind of complex logic in your application code here because you'll need to make sure what happens if this write fails then you don't want this write to happen What happens if this write fails then you probably need to retry this write or back out reverse that first write so there's some things to consider there depending on your product requirements but that's definitely a viable solution.**  
   Nhưng nó đưa logic tương đối phức tạp vào ứng dụng: nếu một lần ghi thất bại, có thể không nên thực hiện lần ghi kia. Nếu lần còn lại thất bại, có thể phải retry hoặc hoàn tác lần ghi đầu tiên. Có nhiều điều cần cân nhắc theo yêu cầu sản phẩm, nhưng đây vẫn là phương án khả thi.

147. **Another common solution that you'll see pop up a lot is using what's called change data capture so change data capture or CDC as it's often referred to do is a process for which changes to a primary data store can be put onto a stream and then those change events can be consumed and something can be done with them.**  
   Một phương án phổ biến khác là change data capture, thường viết tắt CDC. Đây là quá trình đưa các thay đổi của primary data store lên một stream để thành phần khác consume change event và xử lý chúng.

148. **So in this case anytime something changes that change event will be put on a stream we can consume it and then update Elasticsearch with whatever that change was.**  
   Trong bài này, mỗi thay đổi được đưa lên stream. Ta consume event đó rồi cập nhật Elasticsearch theo nội dung thay đổi.

149. **So in interviews this is often times just abstracted to be this you know you can just do that Tech technically speaking like this is a large abstraction you know this is a stream there would have to be some worker that does the right here but often times this is good enough in the interview you might want to clarify that this is an abstraction but that would work well.**  
   Trong phỏng vấn, người ta thường trừu tượng hóa toàn bộ thành một đường kết nối như trên sơ đồ. Về kỹ thuật, đó là mức trừu tượng khá lớn: phải có stream và worker thực hiện việc ghi. Tuy nhiên, mức thể hiện này thường đã đủ trong phỏng vấn; bạn có thể nói rõ đây là một phần được trừu tượng hóa.

150. **The one thing to be aware of with CDC and particularly with writes to Elasticsearch is that it has a limit on the number of writes that it could take per second because it's updating these indexes on each write.**  
   Điều cần chú ý với CDC, đặc biệt khi ghi vào Elasticsearch, là giới hạn số lần ghi mỗi giây vì mỗi lần ghi phải cập nhật các index.

151. **So for services that you're systems that you're going to be designing for which there are a lot of updates to Elasticsearch then you'll need to do something smarter here like have a queue have some batching whatever.**  
   Với hệ thống cập nhật Elasticsearch rất nhiều, bạn cần cách xử lý khéo hơn, như queue, batching…

152. **But in our case you would note in the interview that events venues performers like these don't change a lot they hardly ever change and not only do they not change a lot but they're hardly ever added maybe at most an admin adds tens hundreds maybe even thousands a day but that's absolutely nothing .**  
   Nhưng ở bài này, event, venue và performer rất ít thay đổi. Chúng cũng hiếm khi được thêm mới: nhiều nhất có thể admin thêm vài chục, vài trăm, thậm chí vài nghìn mục mỗi ngày; mức đó vẫn rất nhỏ.

153. **So we don't necessarily need the queue there we can just update Elasticsearch on each change to our primary database.**  
   Vì vậy, không nhất thiết phải có queue ở đây. Ta có thể cập nhật Elasticsearch mỗi lần primary database thay đổi.

## 14. Cache cho truy vấn phổ biến

154. **So in doing that our search is pretty dang quick this is great the introduc of introduction of Elasticsearch was perfect I'll spend just a moment going into how we can make this maybe even faster your interviewer might ask you what about popular queries what about if everybody is searching for Taylor Swift how can we make that as quick as possible .**  
   Như vậy, tìm kiếm đã rất nhanh; thêm Elasticsearch là phù hợp. Tôi sẽ nói thêm một chút về cách tăng tốc nữa. Người phỏng vấn có thể hỏi: nếu mọi người cùng tìm Taylor Swift, làm sao trả về kết quả nhanh nhất cho truy vấn phổ biến đó?

155. **So the answer to that is usually caching now you need to recognize that in our system we're not doing any ranking or recommendation for users so if two users search for the same thing they're going to get the same result that's important and that's very important to note for caching of course .**  
   Câu trả lời thường là caching. Cần nhận ra hệ thống này không xếp hạng hay đưa ra đề xuất riêng cho từng người dùng. Hai người tìm cùng thứ sẽ nhận cùng kết quả. Đây là điểm rất quan trọng khi cân nhắc cache.

156. **And so there's a couple ways that we can handle this the first is that for Elasticsearch here you might be using and you probably are using OpenSearch AWS is OpenSearch this is like a fully managed Elasticsearch cluster.**  
   Ta có một vài cách. Có thể bạn đang dùng OpenSearch của AWS, mà người nói mô tả như một Elasticsearch cluster được quản lý hoàn toàn.

157. **And OpenSearch supports something called node query caching I believe that's what it's called again maybe don't quote me look that up but I think that's what it's called.**  
   OpenSearch hỗ trợ một cơ chế mà tôi nhớ tên là node query caching. Có lẽ là tên đó; một lần nữa, bạn nên tra lại chứ đừng xem tôi nói là chắc chắn.

158. **And what this is is that this is a cache on each of the instances of your Elasticsearch cluster each of your shards and it caches the top 10K queries to that shard in a least recently used cache so you can enable that I think just via the config and that's a great option quick dirty easy and that's going to work great so that's going to of option one.**  
   Theo mô tả của người nói, mỗi instance, mỗi shard trong cluster có cache riêng, lưu 10.000 truy vấn hàng đầu của shard bằng cơ chế least recently used. Có thể chỉ cần bật qua config. Đây là phương án đầu tiên: nhanh, dễ và hoạt động tốt.

159. **Another thing that you can do of course is that you could add Redis or Memcached here and you could cache your search term or some normalization of your search search term as well as the search results then that would work fine as well then you just need to make sure that you invalidate appropriately when there are updates made things like that so that's an option.**  
   Một cách khác là thêm Redis hoặc Memcached. Ta cache search term, hoặc một dạng đã chuẩn hóa của nó, cùng kết quả tìm kiếm. Cách này cũng ổn, miễn là invalidate cache thích hợp khi có cập nhật.

160. **Another option and the option that I would probably take here just because it's it's quick and easy is that your system probably already has a CDN for the static images which was scope for us but you know most systems will have it.**  
   Một phương án khác mà có lẽ tôi sẽ chọn vì nhanh và đơn giản là tận dụng CDN. Hệ thống thường đã có CDN cho ảnh tĩnh; phần ảnh nằm ngoài phạm vi bài này nhưng hầu hết hệ thống đều có.

161. **And so we can have a CDN here and what the CDN is going to do is that the CDN can cache these API calls so it can cache this API call and its results and usually when you cache an API endpoint in a CDN it's for a short period of time 30 seconds to a minute or so.**  
   CDN có thể cache lời gọi API này cùng kết quả. Thông thường, cache một API endpoint trên CDN chỉ giữ trong khoảng ngắn, như 30 giây đến 1 phút.

162. **But that way if a lot of people are searching for the same exact search term then you can just return those results immediately by hitting that CDN which is of course geographically located close to them so this is wicked fast .**  
   Khi nhiều người tìm chính xác cùng một từ khóa, ta có thể trả kết quả ngay từ CDN ở vị trí địa lý gần họ. Cách này cực nhanh.

163. **A couple downsides to note here Pros it's super fast great for those super popular events in particular but this becomes less useful the more permutations you have of your search query.**  
   Tuy nhiên, cần nhìn cả ưu lẫn nhược điểm. Nó rất nhanh và đặc biệt hữu ích với sự kiện cực kỳ nổi tiếng, nhưng càng có nhiều tổ hợp query thì hiệu quả càng giảm.

164. **So like we already have a lot of things here type date location if this was latitude/longitude then this would kind of take this out of the picture because it would be a user's latitude/longitude that would have too much precision and thus we would never have any overlap two users would never hit the same.**  
   Ở đây đã có type, date, location. Nếu location là latitude/longitude riêng của mỗi người với độ chính xác cao, cách này gần như không hữu dụng: hai người hầu như không gọi cùng truy vấn nên không có sự trùng lặp để cache hit.

165. **But if this was something like San Francisco okay and then turn and so like maybe that would be small enough that you would have enough cache hits but the more query terms that you have here the more query parameters the less likely you're going to get cache hits and the more likely that you're just wasting space in the CDN so that's definitely something to consider.**  
   Nếu location chỉ là “San Francisco” cộng với term, có lẽ số tổ hợp đủ ít để có nhiều cache hit. Nhưng càng có nhiều query parameter, xác suất cache hit càng thấp và càng có nguy cơ chỉ lãng phí dung lượng CDN. Đây là điều phải cân nhắc.

166. **And then of course as I mentioned earlier if the system evolved such that it gave personal recommendations then this wouldn't suffice because this would mean that everybody who searched the same you know search with the same API call here they would get the same results and that wouldn't be true for our system anymore because people should get personalized results.**  
   Nếu về sau hệ thống có đề xuất cá nhân hóa, cách trên cũng không còn đủ. Cache chung theo API call khiến mọi người gọi cùng truy vấn đều nhận cùng kết quả, trong khi hệ thống lúc đó cần trả kết quả riêng cho mỗi người.

167. **So these are all the sorts of things that you can mention in the interview and it's impressive just throw some of these things out there if they're contextually relevant.**  
   Đó là những điểm bạn có thể đề cập trong phỏng vấn. Nêu ra một vài đánh đổi như vậy khi đúng ngữ cảnh sẽ tạo ấn tượng tốt.

168. **Okay so we talked a lot about search there that's the search deep dive looking back at our non functional requirements low latency search check we met that okay great I'm actually going to go out of order here just because I want to focus on maybe some of the most fun and interesting ones and I'm going to go to scalability to handle surges from popular events so let's take a moment to lead the conversation then in that direction.**  
   Ta đã đào sâu khá nhiều về search. Nhìn lại non-functional requirements: low latency search đã được đáp ứng. Tiếp theo, tôi sẽ đổi thứ tự một chút để tập trung vào một phần thú vị khác: mở rộng hệ thống khi các sự kiện nổi tiếng tạo ra đợt tăng tải.

## 15. Sơ đồ ghế bị cũ và cập nhật theo thời gian thực

169. **So the first thing that you'll notice is taking a step back and focusing on the user experience when user comes to our website and they click on an event they're going to see those event details about the event venue performer and they're going to see a seat map and the seat map is going to show them seats that are available and seats that are already booked and they can click on those that are available.**  
   Trước hết, hãy lùi lại và nhìn vào trải nghiệm người dùng. Khi mở website rồi nhấp vào sự kiện, họ thấy thông tin event, venue, performer và seat map. Seat map thể hiện ghế còn trống, ghế đã được đặt; người dùng nhấp vào ghế còn trống.

170. **And so the way that this would work in our system right now is that they would query our event CRUD service we would query to get our event venue and performer and then we would query to get the tickets for that event with their available or book status.**  
   Hiện tại, client query Event CRUD Service. Ta lấy event, venue, performer, rồi lấy các ticket của event cùng status available hoặc booked.

171. **And then we would need to cross reference that available or book status with tickets that might be in our lock so anything that's in our lock needs to be moved from available to reserved or just booked so that the client knows that it can't book it so we would do all of that and give it back to the client.**  
   Sau đó, đối chiếu với các ticket trong kho lock. Vé nào đang bị lock phải được biểu diễn là reserved hoặc không còn đặt được để client biết không thể mua. Ta làm tất cả việc đó rồi trả về client.

172. **Now the issue with this is that we made that API call we loaded that up on the client and now immediately the client sees an accurate representation but after 1 second 2 seconds 5 Seconds 5 minutes 10 minutes it's grown stale and now they can be clicking on seats that appear to be available but they're no longer available and we're going to have to immediately give the user an error and that's a really bad experience.**  
   Vấn đề là sau lời gọi API, tại thời điểm vừa tải xong, client có một bản mô tả chính xác. Nhưng sau 1 giây, 2 giây, 5 giây, 5 phút hay 10 phút, dữ liệu đã cũ. Người dùng có thể nhấp vào ghế trông còn trống nhưng thực tế đã hết, và ta buộc phải trả lỗi ngay. Trải nghiệm đó rất tệ.

173. **So particularly for these more popular events that would happen a lot like a lot of people are buying tickets so it could go stale really quickly.**  
   Với sự kiện nổi tiếng, điều này xảy ra thường xuyên vì rất nhiều người mua vé; dữ liệu cũ đi rất nhanh.

174. **So the first thing that we could do here is we could try to make that map real time and this means that anytime a ticket becomes reserved or moved to book then we update the client to mark that seat in real time as no longer available and we could do that a couple of ways.**  
   Cách đầu tiên là làm seat map cập nhật theo thời gian thực. Mỗi khi ticket chuyển sang reserved hoặc booked, ta cập nhật client để đánh dấu ghế đó không còn khả dụng. Có một vài cách làm.

175. **The first thing that we could do and would probably be the most simple is we could just use long polling so long polling is the client opens up or sends in an HTTP request and then that request is kept open for usually like 30 seconds to a minute or so for the server to be able to respond .**  
   Cách đơn giản nhất có lẽ là long polling. Client gửi HTTP request và server giữ request mở, thường khoảng 30 giây đến 1 phút, để có thể trả về khi cần.

176. **And this can happen in a while loop so you kind of just keep long polling keep long polling so the server can keep sending things back and keep sending things back and in our case keep the seats updated.**  
   Client có thể lặp lại quá trình này trong vòng lặp: liên tục long poll để server tiếp tục trả thông tin, trong bài này là cập nhật ghế.

177. **So that's one option it would be super cheap it's easy to implement requires no additional infrastructure especially if users are not on this page for a long time this is great if users are on this page for a minute to 5 minutes this is perfect.**  
   Phương án này rất rẻ, dễ triển khai và không cần thêm hạ tầng. Đặc biệt nếu người dùng chỉ ở trang trong thời gian ngắn, khoảng 1 đến 5 phút, thì rất phù hợp.

178. **If we find from our analytics that users sit on these Pages for a really long time 5 10 20 30 minutes hours then we may need a slightly more sophisticated approach and that sophisticated approach could be to open up a a persistent connection.**  
   Nếu analytics cho thấy người dùng thường ở lại rất lâu, như 5, 10, 20, 30 phút hoặc hàng giờ, có thể cần cách tinh vi hơn: mở một persistent connection.

179. **So your mind might have gone to websockets and that would be an option A websocket is a bidirectional persistent connection but instead we could probably go for Server-Sent Events or SSE.**  
   Bạn có thể nghĩ đến WebSocket; đây cũng là một lựa chọn. WebSocket là kết nối lâu dài hai chiều. Nhưng ta có thể chọn Server-Sent Events, tức SSE.

180. **And so while not similar maybe in implementation they're similar and that they are a persistent connection between the client and the server such that the server can send information to the client not only when the client sends a request.**  
   Dù cách triển khai có thể khác, chúng giống nhau ở chỗ duy trì kết nối giữa client và server để server gửi thông tin đến client mà không phải đợi client gửi request mỗi lần.

181. **So in the beginning open up that connection and then the CL or the server can push information over that SSE connection kind of whenever it wants so long as the connection's still open.**  
   Ban đầu mở kết nối, sau đó server có thể đẩy thông tin qua SSE bất cứ lúc nào miễn là kết nối vẫn mở.

182. **And the difference the key difference aside from their implementation between websockets and SSE is that websockets are fully bidirectional SSE is unidirectional so it's only server to client and that's all that we need here right we only need our server to be able to tell our client that new seats have been taken.**  
   Ngoài chi tiết triển khai, khác biệt chính là WebSocket hoàn toàn hai chiều, còn SSE một chiều từ server đến client. Ở đây, ta chỉ cần server báo cho client biết ghế nào vừa được lấy, nên SSE đã đủ.

183. **So that's something that you could do and you could talk about this in the interview I'm going to set up SSE connections persistent connections between my API Gateway my event CRUD service and my client and every single time there's a change to either of these on the status of available or booked or on my reserved I'm going to push that change over to my client.**  
   Bạn có thể nói trong phỏng vấn rằng sẽ thiết lập SSE, tức các kết nối lâu dài qua API Gateway, Event CRUD Service và client. Mỗi lần status available/booked trong database hoặc trạng thái giữ chỗ thay đổi, ta đẩy thay đổi về client.

184. **And the implementation there is actually a bit more complex it's probably out of scope for this interview but that's kind of the degree that you would probably go into and that'll be fine.**  
   Triển khai thực tế phức tạp hơn một chút và có lẽ nằm ngoài phạm vi buổi phỏng vấn này. Mức giải thích như vậy thường đã đủ.

## 16. Virtual waiting queue cho sự kiện cực kỳ nổi tiếng

185. **And then your interviewer might point out or maybe you would notice proactively that this is great but when Taylor Swift the Super Bowl the World Cup comes around the user experience is going to be that they get to that page and it immediately goes black.**  
   Người phỏng vấn có thể chỉ ra, hoặc bạn chủ động nhận thấy: cách này tốt, nhưng với Taylor Swift, Super Bowl hay World Cup, người dùng vừa mở trang là thấy các ghế gần như lập tức chuyển hết sang màu tối.

186. **They'll see all these available seats and then within you know a couple couple milliseconds it's just going to go black because everything got booked because you had 100,000 or a million people all trying to fight for the same 10,000 to 100,000 seats and so that's not great so what can we do to fix that issue.**  
   Ban đầu họ thấy nhiều ghế còn trống, rồi chỉ vài mili giây sau tất cả đã được đặt. Có 100.000 hoặc một triệu người tranh nhau 10.000 đến 100.000 ghế. Điều đó không tốt; ta giải quyết thế nào?

187. **Now the solution there is that we need to introduce a choke point we basically need to protect our backend Services introduce a choke point improve the user experience by doing so and that choke point would be by way of what's referred to as a virtual waiting queue.**  
   Giải pháp là đưa vào một điểm điều tiết lưu lượng để bảo vệ backend service và qua đó cải thiện trải nghiệm người dùng. Điểm điều tiết này là virtual waiting queue, tức hàng chờ ảo.

188. **So what you would end up with is let's see if I can make room for this you can move all of this over and introduce here a virtual waiting queue.**  
   Ta dời các thành phần trên sơ đồ để thêm virtual waiting queue vào đây.

189. **And so this virtual waiting queue could be only enabled for really popular Events maybe it's admin enabled there's some config here and an admin determines what events we should introduce a virtual waiting queue for.**  
   Hàng chờ ảo có thể chỉ bật cho những sự kiện rất nổi tiếng. Có thể admin quyết định thông qua config sự kiện nào cần hàng chờ.

190. **But at a high level in abstraction what happens is that you have a million people or so that all try to buy the tlor Swift tickets and instead of seeing that event detail page they enter a waiting queue and they get a message that says thanks for your interest you're in the queue we'll let you know when you're out .**  
   Ở mức tổng thể, khi khoảng một triệu người cố mua vé Taylor Swift, thay vì thấy ngay trang chi tiết sự kiện, họ được đưa vào hàng chờ với thông báo: cảm ơn đã quan tâm, bạn đang trong hàng chờ, chúng tôi sẽ báo khi đến lượt.

191. **And they get put in this queue and this queue could just be Redis here that would probably be a cheap lightweight implementation you can use Redis sorted set so that it's a priority queue based on the time that they arrived other implementations make this random so it's a bit more fair and it's not just the users who are closest to our company servers that maybe get in first.**  
   Hàng chờ có thể triển khai bằng Redis, khá nhẹ và rẻ. Dùng Redis sorted set để tạo priority queue theo thời điểm đến. Một số cách triển khai chọn ngẫu nhiên để công bằng hơn, tránh việc chỉ những người gần server công ty nhất mới vào trước.

192. **But in any case you'll have that set and then you'll probably have some event driven logic such that you know once we have 100 seats booked we let the first 100 people in once we have 100 seats that are booked we let the next 100 or thousand whatever it may be.**  
   Dù chọn cách nào, ta có tập dữ liệu đó cùng logic event-driven. Chẳng hạn khi 100 ghế được đặt, ta cho 100 người đầu vào; khi thêm 100 ghế được đặt, ta cho nhóm tiếp theo, có thể 100 hoặc 1.000 người tùy cách điều tiết.

193. **And you pull those people off of the queue maybe you put their user ID or their session or you assigned them a token and you pull that off this virtual waiting queue and then you can notify the users maybe over that same SSE connection that you created prior that they're ready to go and then that user can be let in and that user can book.**  
   Ta lấy những người đó ra khỏi queue. Queue có thể lưu user ID, session hoặc token được cấp. Sau đó thông báo cho người dùng, có thể qua chính kết nối SSE đã tạo, rằng đã đến lượt; họ được vào và đặt vé.

194. **So this is actually a really nice example where this is a simple solution it's a simple solution but it's a sophisticated solution and it shows that often times like the best answer isn't the most technically complex but instead it solves the problem in a simple and maybe creative way so the virtual waiting Q There is great .**  
   Đây là ví dụ hay về một giải pháp đơn giản nhưng thể hiện tư duy chín chắn. Câu trả lời tốt nhất thường không phải phương án phức tạp nhất về kỹ thuật, mà là cách giải quyết vấn đề đơn giản và có thể sáng tạo. Virtual waiting queue là một giải pháp như vậy.

## 17. Scale ngang, tính toán có mục đích và sharding

195. **Okay those are those are some great deep Dives we can come back and look strong consistency for booking tickets we actually already covered that in our functional requirements when we were dealing with booking we introduced our Redis lock so we got to that one early we covered that we have strong consistency that's wonderful.**  
   Đó là những hướng đào sâu khá tốt. Nhìn lại yêu cầu strong consistency cho đặt vé: ta đã xử lý trong phần thiết kế chức năng khi thêm Redis lock. Theo người nói, yêu cầu consistency đã được đáp ứng sớm.

196. **High availability for searching and viewing as well as our read to write ratio being in the favor of reads significantly so this is where you might just get the normal questions of like how would you scale the system or maybe you proactively talk about it.**  
   Còn high availability cho tìm kiếm, xem sự kiện và tỷ lệ đọc lớn hơn ghi rất nhiều. Từ đây, người phỏng vấn có thể hỏi cách scale hệ thống, hoặc bạn chủ động nói về nó.

197. **As an interviewer I usually find these discussions kind of the least interesting and that's because here's what you're going to say you're going to say something like I use AWS API Gateway here which is managed it has its own load balancer so this is scaling each of these have their own load balancers and dynamically Scale based on memory consumption or CPU consumption so these scale horizontally that's great .**  
   Với vai trò người phỏng vấn, tôi thường thấy phần trao đổi này kém thú vị nhất, vì câu trả lời thường là: dùng AWS API Gateway được quản lý, có load balancer riêng nên có thể scale; mỗi service cũng có load balancer và tự động tăng giảm instance theo memory hoặc CPU. Như vậy, các service scale ngang được.

198. **For my databases here maybe you talk about sharding this would be an appropriate time actually to even do some math .**  
   Với database, bạn có thể trao đổi về sharding. Đây thực ra cũng là thời điểm phù hợp để làm một vài phép tính.

199. **Actually quick aside on math astute Watchers might have realized that I didn't do any back of the envelope estimations after my non-functional requirements this is on purpose actually recommend this.**  
   Nói thêm về tính toán: người xem tinh ý sẽ thấy tôi không làm back-of-the-envelope estimation ngay sau non-functional requirements. Đây là chủ ý và cũng là điều tôi khuyên làm.

200. **So most candidates will do some back of the envelope estimations there and it'll be things like QPS and daily active users and storage and at the end of it they'll go wow okay it's a lot so it's going to be a big system and then they'll keep going.**  
   Nhiều ứng viên ước lượng QPS, daily active users và storage ở bước đó, rồi kết luận: “Ồ, hệ thống lớn đấy”, sau đó tiếp tục.

201. **I didn't learn anything about the candidate the candidate didn't learn anything that would inform their design they were just checking a box so I considered this useless I consider this math without a purpose.**  
   Tôi không biết thêm gì về ứng viên, và ứng viên cũng không rút ra được điều gì có thể định hướng thiết kế. Họ chỉ đang đánh dấu một mục trong checklist. Tôi xem đó là tính toán không có mục đích và không hữu ích.

202. **So math is good but my recommendation is that you only do calculations if the result of the calculations will have a direct influence on your design and usually the right time to do that is either in your high level design or in your deep Dives.**  
   Tính toán là tốt, nhưng tôi khuyên chỉ làm khi kết quả trực tiếp ảnh hưởng đến thiết kế. Thời điểm thích hợp thường là trong thiết kế tổng thể hoặc phần đào sâu.

203. **So for example maybe I do some math here now and I won't because I don't want this video to go a little too long but I could do some math to see what the storage is here in this PostgreSQL DB to make a determination as to whether we need to Shard or not or it could fit into you know a single PostgreSQL instance.**  
   Ví dụ, ở đây ta có thể tính dung lượng lưu trữ trong PostgreSQL để quyết định có cần shard hay chỉ một instance đã đủ. Tôi sẽ không tính cụ thể vì không muốn video quá dài.

204. **And so if I came to the conclusion that we did need to Shard then I would have a conversation about what I need to Shard on and maybe that's event ID because that's what the majority of my queries are in.**  
   Nếu kết luận cần sharding, tôi sẽ trao đổi về shard key. Có thể là event ID vì phần lớn truy vấn dựa vào nó.

205. **Or if we're sharding and then Distributing these shards geographically maybe I do it over venue ID if there's High correlation between people searching for events that are in venues close to them then maybe that makes sense too.**  
   Nếu còn phân bố shard theo địa lý, có thể chọn venue ID. Khi người dùng thường tìm sự kiện tại những địa điểm gần mình, lựa chọn này cũng có thể hợp lý.

206. **So you would weigh that again no wrong no right answer it's a discussion maybe to have with the interviewer weigh the pros and cons but that's something that you could talk about there too so that's the general scaling conversation.**  
   Bạn cần cân nhắc các mặt. Không có câu trả lời đúng hoặc sai tuyệt đối; đây là cuộc trao đổi với người phỏng vấn để đánh giá ưu và nhược điểm. Bạn có thể đề cập hướng này trong phần scaling tổng quát.

## 18. Cache dữ liệu sự kiện và kết luận

207. **And then given that reads are so much higher than writes another thing that we could do is to reduce the read load on our PostgreSQL DB here and especially because event venue and performer never change or very infrequently change it makes them a great candidate to just cache them to hell.**  
   Vì lượng đọc cao hơn lượng ghi rất nhiều, ta còn có thể giảm tải đọc trên PostgreSQL. Event, venue và performer gần như không đổi hoặc rất hiếm khi đổi, nên đặc biệt phù hợp để cache mạnh tay.

208. **So we could have Redis here and we can cache those events venues and performers in Redis make sure that if we make any updates to our database then we'll have to invalidate or update our cache as well.**  
   Ta có thể thêm Redis và cache event, venue, performer ở đó. Khi cập nhật database, phải invalidate hoặc cập nhật cache tương ứng.

209. **There doesn't need to be an eviction policy like least frequently used or least recently used or anything because we can probably fit them all in there or maybe we just do events that are you know upcoming or within the last four months and in the next 2 years whatever it may be you introduce some bounds there.**  
   Theo người nói, có lẽ không cần eviction policy như LFU hay LRU vì toàn bộ dữ liệu có thể vừa trong cache. Hoặc ta giới hạn phạm vi: chỉ các sự kiện sắp diễn ra, hay sự kiện trong 4 tháng vừa qua và 2 năm tới. Bạn có thể đặt một ranh giới phù hợp.

210. **But now this makes this view API call this one wicked fast because we can just cache a key value pairer of an event ID to the event venue and performer relevant to it.**  
   Điều này làm API xem sự kiện rất nhanh. Ta chỉ cần cache cặp key-value từ event ID đến dữ liệu event, venue và performer liên quan.

211. **And then we only need to make a query to get tickets cuz that's the one that's Dynamic so we'll we'll not cache that one in this case.**  
   Sau đó chỉ còn phải query ticket, vì đây là phần thay đổi liên tục. Trong trường hợp này, ta không cache ticket.

212. **Awesome okay so that's a little taste of some of the deep Dives that you could do I think what we end up here is a pretty solid design if you did this you certainly passed a mid-level interview with flying flying flying colors this is overkill for a mid-level interview by far.**  
   Đó là một số ví dụ về những hướng có thể đào sâu. Tôi nghĩ thiết kế cuối cùng khá vững. Nếu thực hiện được như vậy, bạn chắc chắn vượt qua vòng mid-level rất tốt; thực tế còn vượt xa yêu cầu của cấp này.

213. **You definitely pass a senior interview that's great you probably pass a Staff interview depending on how well you executed how well you were able to answer some questions and if you showed some depth in other places and you know Principals usually evaluated at the same level of staff so you pass that as well .**  
   Bạn cũng đủ khả năng vượt qua phỏng vấn senior, và có lẽ cả Staff, tùy chất lượng trình bày, khả năng trả lời câu hỏi và chiều sâu thể hiện ở các phần khác. Theo người nói, Principal thường được đánh giá ở mức tương tự Staff trong vòng này, nên cũng có thể đạt.

214. **Okay last thing here is that when you conclude you should be able to look at your design concretely and you should be able to say does this satisfy all of my functional requirements and does it satisfy all of my non-functional requirements.**  
   Điều cuối cùng: khi kết thúc, hãy nhìn lại thiết kế một cách cụ thể và hỏi nó có đáp ứng mọi functional requirement và mọi non-functional requirement không.

215. **If you can say yes to both of those things then you should feel confident just put your hands up you should say I know I passed this interview I can't wait to get the call back obviously don't say that and you're probably hired so that's the process that you should follow.**  
   Nếu trả lời có cho cả hai, bạn nên tự tin. Bạn có thể giơ tay và nói: “Tôi biết mình đã vượt qua, rất mong nhận được cuộc gọi báo kết quả” — tất nhiên đừng thực sự nói vậy. Có lẽ bạn sẽ được tuyển. Đó là quy trình nên theo.

216. **All right thanks everyone for watching I really hope you found this valuable if you did let me know in the comments I want to do more of these and if people are finding value out of them then that'll encourage me to keep pumping them out .**  
   Cảm ơn mọi người đã xem. Tôi hy vọng video hữu ích. Nếu thấy có giá trị, hãy cho tôi biết trong phần bình luận. Tôi muốn làm thêm nhiều video như thế này, và phản hồi tích cực sẽ khuyến khích tôi tiếp tục.

217. **Also if there's anything that I did wrong if you think was silly was a bad design decision or if you just have general questions please leave those in the comments I'd love to chat about it but thanks so much for watching and good luck with your upcoming interviews take care.**  
   Nếu tôi làm sai điều gì, bạn thấy một quyết định thiết kế chưa hợp lý, hoặc đơn giản có câu hỏi, hãy để lại bình luận. Tôi rất muốn trao đổi. Cảm ơn đã theo dõi và chúc bạn may mắn với những buổi phỏng vấn sắp tới. Chào mọi người.
