# Vì sao Shopify chuyển hệ thống giữ hàng tồn kho từ Redis sang MySQL?

> Đã bỏ timestamp, giải mã HTML entity và chuẩn hóa một số lỗi nhận dạng rõ nghĩa như “my sequel” → “MySQL”, “two rights” → “two writes” và “four update skip locked” → “FOR UPDATE SKIP LOCKED”. Bản dịch giữ nội dung và mức độ chắc chắn của người nói: các mô tả về sorted set, Lua script và cách xử lý hết hạn qua bổ sung pool có phần được người nói suy đoán, không phải tất cả đều được bài blog xác nhận. Nguồn có phần kết đầy đủ.

## 1. Vì sao chuyển từ Redis về MySQL?

1. **Hey everyone.**  
   Chào mọi người.

2. **Today I want to break down one of Shopify engineering's latest blog posts where they talk about how they replaced Redis with MySQL in their inventory reservation system.**  
   Hôm nay, tôi muốn phân tích một trong những bài blog gần đây của đội kỹ thuật Shopify, nói về việc họ thay Redis bằng MySQL trong hệ thống giữ hàng tồn kho.

3. **I thought this post when I read it was super interesting, not only because it overlaps with a lot of the patterns that we teach, it's similar to the Ticketmaster breakdown that we have, but because it moves in the opposite direction of maybe what's most common, which is that teams start on MySQL or Postgres, they realize that there is some table or some subsection of their system which doesn't scale to the throughput that they're after, and they move that part out into Redis.**  
   Khi đọc, tôi thấy bài này rất thú vị. Không chỉ vì nó trùng với nhiều mẫu thiết kế chúng tôi giảng dạy, khá giống bài phân tích Ticketmaster, mà còn vì nó đi ngược hướng thường thấy: các nhóm bắt đầu với MySQL hoặc Postgres, nhận ra một table hay một phần hệ thống không đáp ứng được throughput mong muốn, rồi chuyển phần đó sang Redis.

4. **In this case, Shopify ended up taking the opposite approach, and it's good evidence of how much MySQL can really handle scale, MySQL or Postgres, of course, and they did some interesting things in the process.**  
   Trong trường hợp này, Shopify làm theo hướng ngược lại. Đây là minh chứng rõ cho khả năng đáp ứng quy mô lớn của MySQL — và tất nhiên cả Postgres — cùng một số cách xử lý thú vị trong quá trình chuyển đổi.

5. **So, without further ado, let's break it down.**  
   Không dài dòng nữa, hãy cùng phân tích.

## 2. Bài toán giữ hàng trong quá trình checkout

6. **Let me start up by quickly defining the problem that Shopify needed to solve, at least from a product perspective.**  
   Trước tiên, tôi sẽ xác định nhanh bài toán Shopify cần giải quyết, ít nhất từ góc nhìn sản phẩm.

7. **So, when a buyer goes to purchase an item on Shopify, Shopify has to guarantee that that item is actually available for purchase.**  
   Khi người mua đặt mua một mặt hàng trên Shopify, Shopify phải bảo đảm mặt hàng đó thực sự còn để bán.

8. **If they get this wrong, it can fail in one of two different directions.**  
   Nếu làm sai, hệ thống có thể gặp một trong hai kiểu lỗi.

9. **The first failure scenario is that two buyers could think that they both purchased the same last unit.**  
   Trường hợp đầu tiên là hai người mua đều nghĩ rằng mình đã mua được cùng một đơn vị hàng cuối cùng.

10. **And so, now both of them think that they have an item coming, one of them is going to have to have a cancellation and a refund put back on their card later, as well as maybe an apology email.**  
   Cả hai đều nghĩ mình sắp nhận được hàng, nhưng sau đó một người phải bị hủy đơn và hoàn tiền về thẻ, có thể kèm theo email xin lỗi.

11. **The other direction is that you have a buyer who thinks that an item is sold out, but it actually isn't.**  
   Trường hợp còn lại là người mua tưởng mặt hàng đã hết, trong khi thực tế vẫn còn.

12. **And so, now the merchant is losing money because they could have sold that item, but Shopify's incorrectly telling you that it's unavailable.**  
   Khi đó, người bán mất doanh thu vì đáng lẽ có thể bán được hàng, nhưng Shopify lại thông báo sai rằng hàng không còn.

13. **And as Shopify scales, while these things don't happen often, they can compound really quickly.**  
   Khi Shopify mở rộng quy mô, dù những lỗi này không thường xuyên xảy ra, tác động của chúng có thể tích tụ rất nhanh.

14. **Now, the product solution here is one that you all know, you've all used it.**  
   Giải pháp ở cấp độ sản phẩm là thứ các bạn đều biết và từng sử dụng.

15. **It's these reservation systems in a transaction and a checkout.**  
   Đó là cơ chế giữ hàng trong quá trình giao dịch và checkout.

16. **Basically, you're going to put something in your cart, and then Shopify is going to hold that aside, it's going to reserve it for you for some period of time while you continue to type in your credit card information and try to make your payment.**  
   Về cơ bản, bạn thêm một món hàng vào giỏ; Shopify tạm tách nó ra và giữ cho bạn trong một khoảng thời gian, trong lúc bạn nhập thông tin thẻ tín dụng và thực hiện thanh toán.

17. **If you complete your payment, then that unit is going to come off the merchant's inventory.**  
   Nếu bạn thanh toán xong, đơn vị hàng đó được trừ khỏi tồn kho của người bán.

18. **You're good, it's yours now.**  
   Vậy là xong, nó thuộc về bạn.

19. **But if the payment fails, or if the clock runs out, you used too much time, then the inventory is going to go back into the pool so that somebody else can have it.**  
   Nhưng nếu thanh toán thất bại hoặc quá thời gian cho phép, đơn vị hàng đó được đưa lại vào pool để người khác có thể mua.

20. **That whole thing is a reservation system.**  
   Toàn bộ cơ chế đó là một hệ thống reservation, tức giữ hàng tạm thời.

## 3. Thiết kế cũ: bộ đếm Redis và tồn kho MySQL

21. **And from a technical perspective, for years Shopify had been using Redis to do this.**  
   Về mặt kỹ thuật, Shopify đã dùng Redis để làm việc này trong nhiều năm.

22. **They had a Redis instance for which every single Redis key was a single piece of inventory.**  
   Họ có một Redis instance, trong đó mỗi key tương ứng với một mặt hàng trong kho.

23. **So, like a blue hoodie.**  
   Ví dụ, một loại áo hoodie màu xanh.

24. **And then the count, or the value of that key, was how much was currently available to sell.**  
   Bộ đếm, tức value của key đó, cho biết số lượng hiện có thể bán.

25. **So, if a user needed to reserve an item, you would decrement that count.**  
   Nếu người dùng cần giữ một đơn vị hàng, ta giảm bộ đếm.

26. **And then if they didn't end up purchasing, you would need to increment that count back.**  
   Nếu cuối cùng họ không mua, ta phải tăng bộ đếm trở lại.

27. **The whole time, the source of truth still lives in MySQL.**  
   Trong suốt quá trình đó, source of truth — nguồn dữ liệu chuẩn — vẫn nằm trong MySQL.

28. **And so, let me walk you through what this would look like.**  
   Để tôi minh họa luồng hoạt động.

29. **Imagine there are 10 hoodies available.**  
   Giả sử còn 10 chiếc hoodie.

30. **So, both Redis and MySQL agree on 10.**  
   Cả Redis và MySQL đều ghi nhận số lượng là 10.

31. **Then a user wants to check out, so they put a hoodie in their cart, which triggers a reservation, and it decrements Redis down to nine.**  
   Một người muốn checkout nên thêm một chiếc hoodie vào giỏ, kích hoạt reservation và làm bộ đếm trong Redis giảm còn 9.

32. **But MySQL stays at 10.**  
   Nhưng MySQL vẫn giữ ở mức 10.

33. **Once they complete their purchase, MySQL also decrements down to nine, and the two are in sync again.**  
   Khi họ mua hàng thành công, số lượng trong MySQL cũng giảm còn 9, và hai bên lại đồng bộ.

34. **That part's pretty straightforward.**  
   Phần đó khá dễ hiểu.

## 4. Suy đoán về xử lý reservation hết hạn trong Redis

35. **Now, what I found interesting when reading it is that the blog doesn't actually touch on what I think is the most interesting part, which is how do you handle the case where the user doesn't complete their payment?**  
   Điều tôi thấy thú vị khi đọc là bài blog không đề cập đến phần mà tôi cho là đáng chú ý nhất: xử lý thế nào khi người dùng không hoàn tất thanh toán?

36. **Maybe time expired, maybe they shut their laptop, walked away, you know, whatever it may be.**  
   Có thể hết thời gian, họ đóng laptop rồi bỏ đi, hoặc vì bất kỳ lý do nào khác.

37. **In these cases, you need something that's going to trigger that increment back to Redis.**  
   Trong những trường hợp này, cần một cơ chế kích hoạt việc tăng lại bộ đếm trong Redis.

38. **Basically, to put this thing back in the pool.**  
   Về cơ bản là đưa đơn vị hàng đó trở lại pool.

39. **Like I said, the blog doesn't cover how, so this is just my guess.**  
   Như đã nói, bài blog không mô tả cách làm, nên đây chỉ là suy đoán của tôi.

40. **But let me walk you through how I think this would happen and what is most likely happening under the hood.**  
   Tôi sẽ trình bày cách tôi nghĩ cơ chế này hoạt động và điều có lẽ đang diễn ra bên trong.

41. **And that's that in Redis, they probably have two data structures.**  
   Có lẽ họ dùng hai cấu trúc dữ liệu trong Redis.

42. **They've got the raw count of the remaining inventory that we’re incrementing and decrementing.**  
   Một là bộ đếm số lượng hàng còn lại mà ta tăng và giảm.

43. **But then alongside it, they probably also keep a sorted set, which is basically just a heap for those who aren't familiar with the sorted set.**  
   Bên cạnh đó, có lẽ họ giữ một sorted set; với những ai chưa biết, người nói mô tả nó về cơ bản giống một heap.

44. **Now, every outstanding reservation, two things are going to happen.**  
   Với mỗi reservation chưa kết thúc, hai việc sẽ diễn ra.

45. **It's going to decrement the count, but it's also going to add that reservation to the sorted set, where the score is the time that it expires.**  
   Hệ thống giảm bộ đếm, đồng thời thêm reservation vào sorted set với score là thời điểm hết hạn.

46. **In doing that, now whatever is sitting at the top of that heap, the top of that sorted set, is always the reservation that's due to expire next.**  
   Nhờ vậy, phần tử ở đầu heap, hay đầu sorted set, luôn là reservation sắp hết hạn tiếp theo.

47. **They can pull off the top of the heap, make sure that that thing is already expired.**  
   Hệ thống có thể lấy phần tử ở đầu heap ra xem nó đã hết hạn chưa.

48. **If it is, get rid of it off the heap, and then go and increment that count of how many things are available to be reserved.**  
   Nếu rồi, loại nó khỏi heap và tăng lại bộ đếm số đơn vị hàng có thể được giữ chỗ.

49. **Now, this cron job is going to work great for the majority of cases, but if you've read any of our content, then something might be coming into your mind, which is that if something selling really, really, really fast, then you don't have to wait for that cron job to add things back to the pool.**  
   Cron job này hoạt động tốt trong phần lớn trường hợp. Nhưng nếu đã đọc các nội dung của chúng tôi, bạn có thể nghĩ đến một vấn đề: khi hàng bán rất nhanh, ta không nên phải chờ cron job chạy mới đưa hàng trở lại pool.

50. **Even if the cron job was running every 10 seconds, you would have a user who's told that there are no hoodies available, when in reality, there should be a hoodie that's back in the pool.**  
   Ngay cả khi cron job chạy mỗi 10 giây, vẫn có thể có người được báo rằng đã hết hoodie, trong khi thực tế đáng lẽ đã có một chiếc được trả lại pool.

51. **The cron job just hasn't run yet, right?**  
   Chỉ là cron job chưa chạy mà thôi.

52. **There's a 10-second lag there.**  
   Ở đây có độ trễ 10 giây.

## 5. Thu hồi hàng hết hạn ngay trong request bằng Lua script

53. **So, what you can do to fix this, this is probably what I would do, is that you could tie this all together in a single atomic transaction.**  
   Để khắc phục, và đây có lẽ là cách tôi sẽ chọn, ta có thể gộp toàn bộ thao tác vào một transaction nguyên tử duy nhất.

54. **Basically, before you take a unit out of the reserve pool, you would look at the head of the heap for anything that's already expired, remove those from the heap, increment them back, and then run your own decrement.**  
   Cụ thể, trước khi lấy một đơn vị hàng khỏi pool giữ hàng, ta kiểm tra đầu heap để tìm các reservation đã hết hạn, xóa chúng khỏi heap, tăng lại bộ đếm tương ứng, rồi mới thực hiện thao tác giảm của request hiện tại.

55. **So, let's say that a user comes in and they reserve a hoodie.**  
   Giả sử một người dùng đến và giữ một chiếc hoodie.

56. **The count would then go from 10 to 9, and they would add their reservation to that heap.**  
   Bộ đếm giảm từ 10 xuống 9, đồng thời reservation của họ được thêm vào heap.

57. **Now, imagine that some time goes by and their time expires.**  
   Sau một thời gian, reservation đó hết hạn.

58. **Then, another user comes to check out, and what they do is that they go first check the head of that heap, they see that there is a reservation that's already expired, so they remove it from the heap and they run the increment, so we're back up to 10, and then they run their own decrement.**  
   Một người khác đến checkout. Đầu tiên, hệ thống kiểm tra đầu heap, thấy một reservation đã hết hạn nên xóa nó và tăng bộ đếm trở lại 10, rồi mới giảm bộ đếm cho người mua mới.

59. **All of this can be part of what's called a Lua script in Redis.**  
   Toàn bộ việc này có thể được thực hiện trong một Lua script của Redis.

60. **So, that full chunk happens atomically, just like a transaction in a database.**  
   Như vậy, cả khối thao tác diễn ra nguyên tử, giống một transaction trong database.

61. **If you do it this way, then you never have the problem where you're turning away a buyer because of a reservation that's already dead, right?**  
   Làm như vậy, bạn sẽ không từ chối người mua chỉ vì một reservation vốn đã hết hiệu lực.

62. **The expired stuff gets cleaned up right at the moment somebody actually wants it, and the cron job is just there maybe as a backstop to clean things up periodically in the background.**  
   Các reservation hết hạn được dọn ngay khi có người thực sự cần hàng; cron job có thể chỉ đóng vai trò dự phòng để dọn dẹp định kỳ ở background.

## 6. Vấn đề đồng bộ hai hệ thống và tranh chấp row

63. **Okay, so back to Shopify.**  
   Giờ quay lại Shopify.

64. **This is what was running in production, or at least our best guess of what was running in production.**  
   Đây là cơ chế đã chạy trên production, hoặc ít nhất là suy đoán hợp lý nhất của chúng ta về cơ chế trên production.

65. **And it's a totally reasonable design, right?**  
   Đó hoàn toàn là một thiết kế hợp lý.

66. **The reason that you reach for Redis in the first place is that it can handle really high read and write throughput on a single key.**  
   Lý do ban đầu chọn Redis là nó xử lý được throughput đọc và ghi rất cao trên cùng một key.

67. **If that count were just a row in MySQL, then every checkout for that item would be fighting over the same row, and at scale, that's where things start to really slow down and back up.**  
   Nếu bộ đếm chỉ là một row trong MySQL, mọi lượt checkout cho mặt hàng đó sẽ tranh chấp cùng row; ở quy mô lớn, đây là nơi hệ thống bắt đầu chậm đi và các request bị dồn lại.

68. **But the problem this introduced, and this was the motivation for why they wanted to evolve into this new system we'll go into in a second, is that you now have two systems that have to be kept in sync, Redis and MySQL.**  
   Nhưng vấn đề mà thiết kế này tạo ra, cũng là động lực để chuyển sang hệ thống mới sắp nói đến, là bạn có hai hệ thống phải luôn đồng bộ: Redis và MySQL.

69. **And so, when a payment succeeds, you deduct that inventory from MySQL, but then you also have to go over to Redis, and you have to pull that reservation off of the heap.**  
   Khi thanh toán thành công, bạn trừ tồn kho trong MySQL, nhưng đồng thời phải sang Redis để xóa reservation khỏi heap.

70. **Cuz if you were to leave it sitting there, they would eventually expire, and then the cron job, or whoever came next, would increment it back to the pool of units that are still available, right?**  
   Nếu để nó nằm đó, cuối cùng nó sẽ hết hạn; cron job hoặc request tiếp theo lại tăng số lượng đó vào pool hàng còn khả dụng.

71. **So, that's two writes in two different systems, and there's no easy way to wrap those in a single atomic step.**  
   Như vậy là hai lần ghi trên hai hệ thống khác nhau, và không có cách đơn giản để gộp chúng thành một bước nguyên tử.

72. **And so, if there's ever a crash or a failure between those two things, then you can be left in an inconsistent state where the two disagree on how many things can be sold.**  
   Nếu có crash hoặc lỗi xảy ra giữa hai thao tác, hệ thống có thể rơi vào trạng thái không nhất quán: hai bên ghi nhận khác nhau về số lượng còn có thể bán.

73. **So, in an ideal world, you would love for all of this to exist in just a single data store as part of a single transaction.**  
   Trong điều kiện lý tưởng, ta muốn toàn bộ những việc này nằm trong một data store và thuộc cùng một transaction.

74. **And in fact, this is exactly what Shopify had originally tried.**  
   Thực tế, đây chính là điều Shopify đã thử từ đầu.

75. **The post is a bit terse about this, but it says that their earlier attempts had failed, and that the single row with a quantity column couldn't handle the contention.**  
   Bài viết nói khá ngắn gọn, nhưng cho biết các lần thử trước thất bại vì một row duy nhất với column quantity không chịu được mức độ tranh chấp.

76. **So, if you could imagine that in MySQL, they have two different tables or two different rows.**  
   Hãy hình dung trong MySQL có hai table hoặc hai row khác nhau.

77. **One that has the reservation count, and one that has the actual total inventory count, right?**  
   Một bên lưu số lượng reservation, bên kia lưu tổng tồn kho thực tế.

78. **Take what was in Redis and put it in MySQL.**  
   Tức là lấy phần đang nằm trong Redis và chuyển vào MySQL.

79. **Now, every single checkout for that hoodie is an update competing for the same row.**  
   Lúc này, mọi lượt checkout cho chiếc hoodie đó đều là một thao tác update tranh chấp cùng row.

80. **And MySQL hands out a row lock to one transaction at a time.**  
   MySQL chỉ cấp row lock cho một transaction tại một thời điểm.

81. **So, your buyers just end up in a single file line waiting for whoever is in front of them to end up committing, right?**  
   Vì vậy, người mua xếp thành một hàng nối tiếp, chờ transaction của người phía trước commit.

## 7. Tách row và dùng SKIP LOCKED

82. **So, the next and natural thing that people tend to do is that you try to take that single row, maybe it's a row of quantity 10, and you would turn it into 10 distinct rows.**  
   Bước tiếp theo mà mọi người thường nghĩ đến là lấy row duy nhất đó, chẳng hạn một row có quantity bằng 10, rồi tách thành 10 row riêng biệt.

83. **This is a really logical thing to do because it's breaking up the thing that you're competing for.**  
   Điều này rất hợp lý vì đã chia nhỏ đối tượng đang bị tranh chấp.

84. **Now, not everybody is competing for a single row, they're competing against the 10 rows.**  
   Giờ mọi người không còn tranh nhau một row duy nhất mà có 10 row để lấy.

85. **But the issue is what happens when you actually go to write that query.**  
   Nhưng vấn đề xuất hiện khi bạn thực sự viết query.

86. **So, you end up doing a `SELECT ... FOR UPDATE` statement to lock the row yourself, but then every one of those queries is still grabbing just the first available row.**  
   Bạn dùng câu lệnh `SELECT ... FOR UPDATE` để khóa row, nhưng mỗi query vẫn cố lấy row khả dụng đầu tiên.

87. **And so, the second buyer locks up behind the first one, the third one locks up behind them, and you haven't actually solved anything.**  
   Thế là người mua thứ hai chờ sau người thứ nhất, người thứ ba lại chờ sau họ, và thực ra bạn chưa giải quyết được gì.

88. **There's all these rows under that they could go grab, but they don't know that, right?**  
   Vẫn còn nhiều row phía sau có thể lấy, nhưng các query không biết chuyển sang đó.

89. **Now, the big breakthrough here, and this is maybe, you know, one of the top three most interesting things from the Shopify blog, is that this all changed in 2018 when MySQL 8 shipped a new feature called `SKIP LOCKED`.**  
   Bước đột phá, và có lẽ là một trong ba điểm thú vị nhất của bài blog Shopify, đến vào năm 2018 khi MySQL 8 có tính năng mới là `SKIP LOCKED`.

90. **Now, when your query is scanning for a row to lock and it hits one that somebody already has, instead of just waiting there like it did before for the transaction to finish, it just steps right over it and it keeps looking for the next free one.**  
   Khi query quét tìm row để khóa và gặp row đã bị bên khác khóa, thay vì đứng chờ transaction kia hoàn tất như trước, nó bỏ qua và tiếp tục tìm row trống tiếp theo.

91. **So, now two buyers who are going for the same hoodie, they can land on those two different rows like we wanted.**  
   Nhờ vậy, hai người mua cùng một loại hoodie có thể lấy hai row khác nhau như mong muốn.

92. **And both of them can commit at the same time.**  
   Và cả hai có thể commit đồng thời.

## 8. Luồng giữ hàng hoàn toàn trong MySQL

93. **Now, the new simple flow for five hoodies is going to look something like this.**  
   Luồng mới với 5 chiếc hoodie sẽ như sau.

94. **Instead of one row with five on it, you've got five rows sitting in a reservation table and one row for each hoodie.**  
   Thay vì một row ghi số lượng 5, ta có 5 row trong reservation table, mỗi row tương ứng một chiếc hoodie.

95. **Now, when a buyer goes to check out, they're going to open a transaction, they're going to grab one of these rows with `FOR UPDATE SKIP LOCKED` this time.**  
   Khi người mua checkout, hệ thống mở transaction và lần này lấy một row bằng `FOR UPDATE SKIP LOCKED`.

96. **They're going to pull it out of that pool, they're going to write a hold saying that that unit belongs to them at checkout, and they're going to commit.**  
   Hệ thống lấy row đó khỏi pool, ghi một bản ghi giữ hàng cho biết đơn vị hàng này được dành cho người mua trong lúc checkout, rồi commit.

97. **So, now you only have four left.**  
   Lúc này pool còn 4 row.

98. **If the payment does go through, then you deduct that hoodie from the merchant's inventory and you can retire the hold, and both of those two things can happen as one transaction in the same database.**  
   Nếu thanh toán thành công, ta trừ chiếc hoodie khỏi tồn kho của người bán và kết thúc bản ghi giữ hàng; cả hai thao tác có thể nằm trong một transaction của cùng database.

99. **If the payment fails, you delete the hold and you put the row back into the pool and you're back to five.**  
   Nếu thanh toán thất bại, ta xóa bản ghi giữ hàng và đưa row trở lại pool, nâng số lượng về 5.

## 9. Giới hạn pool ở 1.000 row

100. **But, very interestingly, this introduces a new problem, right?**  
   Nhưng điều thú vị là cách này tạo ra một vấn đề mới.

101. **When you're talking about millions of merchants who themselves have thousands of items, each of which have hundreds or thousands or tens of thousands of units of inventory per item, then the row count just got huge.**  
   Với hàng triệu người bán, mỗi người có hàng nghìn mặt hàng, mỗi mặt hàng lại có hàng trăm, hàng nghìn hoặc hàng chục nghìn đơn vị tồn kho, số row sẽ trở nên khổng lồ.

102. **We used to have a single row per item even if there were 10,000 units.**  
   Trước đây, mỗi mặt hàng chỉ cần một row, dù có đến 10.000 đơn vị.

103. **Now, that's 10,000 rows.**  
   Bây giờ, nó cần 10.000 row.

104. **Multiply that by all these different and you're looking at millions and millions and millions of rows.**  
   Nhân lên với tất cả các mặt hàng và người bán đó, bạn sẽ có hàng triệu, hàng triệu row.

105. **What's worse is that almost all of these rows are just sitting there doing nothing.**  
   Tệ hơn là gần như toàn bộ các row này chỉ nằm đó mà không làm gì.

106. **A merchant might have 10,000 hoodies in the warehouse, but they're never going to have 10,000 people checking out at the exact same moment.**  
   Một người bán có thể có 10.000 chiếc hoodie trong kho, nhưng sẽ chẳng có 10.000 người cùng checkout chính xác tại một thời điểm.

107. **And so, you're carrying all these millions of idle rows per merchant to serve maybe a few dozen reservations that could be competing at the exact same time, which just means that you have a bigger database which needs to be replicated, backed up, maintained, and of course paid for.**  
   Bạn phải duy trì hàng triệu row nhàn rỗi cho mỗi người bán chỉ để phục vụ có lẽ vài chục reservation có thể tranh chấp đồng thời. Điều đó khiến database lớn hơn, cần được replicate, backup, bảo trì và tất nhiên phải trả tiền để vận hành.

108. **So, what Shopify ended up doing was something I thought was pretty clever.**  
   Cách Shopify xử lý cuối cùng là điều tôi thấy khá thông minh.

109. **They capped it.**  
   Họ đặt giới hạn.

110. **So, now no matter how much inventory a merchant actually has, there are never more than 1,000 rows in that pool at any given time for that given item, right?**  
   Bất kể người bán thực sự có bao nhiêu hàng, pool của một mặt hàng tại bất kỳ thời điểm nào cũng không vượt quá 1.000 row.

111. **And then it just gets refilled out of the merchant's real inventory as it starts to drain.**  
   Khi pool vơi dần, hệ thống bổ sung từ tồn kho thực của người bán.

112. **So, you have 1,000 there, if a bunch of people reserve and buy things and it ends up going down to 500, whatever, then we can come in, fill it back up to 1,000.**  
   Ví dụ, ban đầu có 1.000 row; nhiều người giữ và mua hàng khiến số lượng giảm còn khoảng 500, thì ta bổ sung lại lên 1.000.

113. **That 1,000 in effect just ends up being how many hoodies can be reserved at once.**  
   Về thực chất, con số 1.000 là số chiếc hoodie có thể được giữ đồng thời.

114. **That's like your contention number.**  
   Nó tương ứng với mức độ tranh chấp mà bạn muốn đáp ứng.

115. **We'll be able to survive a blast and 1,000 people trying to buy all at once.**  
   Ta có thể chịu được một đợt tăng tải với 1.000 người cùng cố mua một lúc.

116. **But, the real count still lives in the inventory table where it always has, and the pool is just sized for a concurrency that's reasonable as opposed to millions, right?**  
   Nhưng số lượng hàng thực vẫn nằm trong inventory table như trước; pool chỉ được định cỡ cho một mức concurrency hợp lý thay vì hàng triệu.

117. **As for the refill, that ends up just happening on the reserve path.**  
   Việc bổ sung lại diễn ra ngay trong luồng xử lý reserve.

118. **And so, during a big enough flash sale, you could drain that pool completely, but then a checkout goes to grab a row and there's nothing there, and that request does the refill itself before then retrying to pull something from the pool, right?**  
   Trong một đợt flash sale đủ lớn, pool có thể cạn hoàn toàn. Khi một request checkout muốn lấy row nhưng không còn row nào, chính request đó thực hiện bổ sung rồi thử lấy lại từ pool.

119. **That 1,000 number seems a little arbitrary, and but they chose it just by looking at peak reservation rates.**  
   Con số 1.000 có vẻ hơi tùy ý, nhưng họ chọn nó bằng cách quan sát tốc độ reservation lúc cao điểm.

120. **So, they saw that the most that ever comes in was maybe something like a couple hundred.**  
   Họ thấy mức cao nhất có lẽ chỉ khoảng vài trăm.

121. **Let's add a buffer, make it 1,000.**  
   Vậy thì thêm một khoảng dự phòng và chọn 1.000.

122. **That's how they ended up at that number.**  
   Đó là cách họ đi đến con số này.

## 10. Suy đoán về việc bổ sung pool và reservation hết hạn

123. **So, what happens now when a reservation expires though?**  
   Vậy giờ khi reservation hết hạn thì điều gì xảy ra?

124. **The post doesn't say this in detail, but it gives us enough to be able to reverse engineer probably what's happening.**  
   Bài viết không mô tả chi tiết, nhưng cung cấp đủ thông tin để chúng ta suy ngược lại cơ chế có lẽ đang được dùng.

125. **Because it does tell us that the replenishment process refills the pool from the inventory ledger.**  
   Cụ thể, bài viết cho biết quá trình bổ sung lấy dữ liệu từ sổ theo dõi tồn kho, tức inventory ledger, để nạp lại pool.

126. **So, when that replenishment runs, it has to answer one question.**  
   Khi chạy, quá trình bổ sung phải trả lời một câu hỏi.

127. **How many units should be reservable right now?**  
   Ngay lúc này, có bao nhiêu đơn vị hàng nên được phép giữ?

128. **And that number is just the merchant's inventory that hasn't sold yet minus whatever is still held by a reservation that hasn't expired, and then of course cap it at 1,000.**  
   Con số đó bằng lượng hàng người bán chưa bán được, trừ đi lượng đang được giữ bởi các reservation chưa hết hạn, rồi giới hạn tối đa ở mức 1.000.

129. **So, let's put some numbers on it again with an example.**  
   Hãy minh họa lại bằng một ví dụ có số cụ thể.

130. **Say a merchant had 800 hoodies that haven't been sold, and 200 buyers are sitting in checkout with live reservations.**  
   Giả sử người bán còn 800 chiếc hoodie chưa bán, và 200 người đang checkout với reservation còn hiệu lực.

131. **Well, 800 minus 200 is 600 units that could be reserved right now, which is under the cap of 1,000, so 600 rows is what belongs in that pool.**  
   800 trừ 200 bằng 600 đơn vị có thể được giữ ngay lúc này. Con số đó thấp hơn giới hạn 1.000, nên pool cần có 600 row.

132. **If there are 400 rows already in the pool at that moment, then the replenishment would just insert 200 more rows.**  
   Nếu lúc đó pool đã có 400 row, quá trình bổ sung chỉ cần insert thêm 200 row.

133. **Now, imagine that 50 of those buyers just shut their laptop and their reservations end up expiring.**  
   Bây giờ, giả sử 50 người trong số đó đóng laptop và reservation của họ hết hạn.

134. **Well, the nice thing with the system is that nothing has to go clean that up because the next time the replenishment runs, only 150 reservations are still live.**  
   Điểm hay là không cần một tác vụ riêng đi dọn chúng, vì ở lần bổ sung tiếp theo chỉ còn 150 reservation còn hiệu lực.

135. **And so, the number it lands on is 650, and those 50 units are back in the pool.**  
   Kết quả tính được là 650, và 50 đơn vị hàng đó trở lại pool.

136. **And that's basically just the same inline trick we’re talking about in the Redis scenario, where the buyer who needs the inventory is the one who goes and reclaims it, who refills the pool, as opposed to waiting for some external cron job to do it on a schedule.**  
   Về cơ bản, đây cũng là thủ thuật xử lý ngay trong request mà ta đã nói ở phương án Redis: người mua cần hàng là người kích hoạt việc thu hồi và bổ sung pool, thay vì chờ một cron job bên ngoài chạy theo lịch.

## 11. Bài học và kết luận

137. **Okay, so just to wrap up, a couple things here stood out to me that I want to make sure I emphasize as your takeaways.**  
   Để kết thúc, có một vài điểm nổi bật tôi muốn nhấn mạnh để các bạn ghi nhớ.

138. **First, most teams assume that MySQL and Postgres can't handle their scale, so they pull the hot paths out into an in-memory store to shed that load.**  
   Đầu tiên, nhiều nhóm cho rằng MySQL và Postgres không đáp ứng được quy mô của mình, nên chuyển các luồng xử lý chịu tải cao sang in-memory store để giảm tải.

139. **And I want to be clear that is a completely reasonable thing to do.**  
   Tôi muốn nói rõ rằng đó là lựa chọn hoàn toàn hợp lý.

140. **Redis was the right call for Shopify for years, and their post says outright that it handled their throughput great.**  
   Redis đã là lựa chọn đúng cho Shopify trong nhiều năm; chính bài viết cũng nói rõ rằng nó đáp ứng throughput của họ rất tốt.

141. **What ended up pushing Shopify over the edge was not the scale.**  
   Điều cuối cùng khiến Shopify quyết định chuyển đổi không phải là quy mô.

142. **It was that the reservation and the inventory lived in two different systems, and so whenever the payment succeeded, they had to do two writes that couldn't commit together.**  
   Mà là reservation và tồn kho nằm trong hai hệ thống khác nhau, nên mỗi khi thanh toán thành công, họ phải thực hiện hai lần ghi không thể commit cùng nhau.

143. **One lesson for you to take away is that if two things have to be atomic, then they really have to live in the same data store.**  
   Một bài học rút ra là: nếu hai thao tác phải nguyên tử cùng nhau, chúng thực sự cần nằm trong cùng một data store.

144. **The other big takeaway is that MySQL and Postgres can handle way more throughput than people think nowadays.**  
   Bài học lớn còn lại là MySQL và Postgres ngày nay có thể đáp ứng throughput cao hơn nhiều so với mọi người nghĩ.

145. **The chances are your site, whatever you're building, is not doing the same volume as Shopify.**  
   Rất có thể website hay sản phẩm bạn đang xây dựng không có lưu lượng lớn bằng Shopify.

146. **And so, if they can handle this sort of volume, there's a really high chance you can, too, and it's a totally reasonable place for you to start.**  
   Nếu họ đáp ứng được lượng tải như vậy, khả năng cao hệ thống của bạn cũng có thể làm được; đây hoàn toàn là một lựa chọn hợp lý để bắt đầu.

147. **The last thing I'll emphasize is that Shopify first ruled out MySQL, and they were reasonable or right to do so.**  
   Điểm cuối cùng tôi muốn nhấn mạnh là ban đầu Shopify đã loại MySQL, và quyết định đó khi ấy hợp lý, thậm chí là đúng.

148. **`SKIP LOCKED` didn't exist yet.**  
   Lúc đó chưa có `SKIP LOCKED`.

149. **The database then changed, not their reasoning.**  
   Sau đó, database thay đổi, chứ không phải cách lập luận của họ thay đổi.

150. **And so, if you're a team that made decisions a long time ago, it's worth coming back and revisiting the technologies to see how much they've evolved and whether some of the complexity that you added to a system could now be reversed into something much more simple.**  
   Nếu nhóm bạn đã đưa ra quyết định từ lâu, nên quay lại xem công nghệ đã tiến triển đến đâu và liệu có thể thay phần phức tạp từng thêm vào hệ thống bằng một giải pháp đơn giản hơn nhiều hay không.

151. **And so if you enjoyed this, check out the other blog posts that we've written about so far and we'll have a lot more coming soon.**  
   Nếu thấy nội dung này hữu ích, hãy xem những bài blog khác mà chúng tôi đã phân tích; sắp tới sẽ còn nhiều bài nữa.

152. **Take care.**  
   Chào mọi người.
