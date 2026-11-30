# Database Indexing trong phỏng vấn System Design

> Transcript gốc gần như được dồn thành một dòng và thiếu dấu câu. Nội dung dưới đây đã được tách thành các đơn vị tự nhiên, đồng thời chuẩn hóa những lỗi nhận dạng giọng nói rõ ràng như `highle` thành `high-level`, `Risk` thành `Redis`, `archeries` thành `R-trees` và `Lucine` thành `Lucene`.

## 1. Giới thiệu

1. **Today we're going to do a really quick high-level overview of database indexing.**  
   Hôm nay chúng ta sẽ xem nhanh tổng quan ở mức high-level về database indexing.

2. **This will include what an index is, what problem an index actually solves, the most common indexes, and when you should use them.**  
   Nội dung sẽ gồm index là gì, index thực sự giải quyết vấn đề nào, các loại index phổ biến nhất và khi nào nên dùng chúng.

3. **As I said, it will be high-level.**  
   Như đã nói, video này chỉ trình bày ở mức high-level.

4. **For much more detail, head over to the Hello Interview website, where we have a deep dive on database indexing.**  
   Nếu muốn tìm hiểu chi tiết hơn, hãy truy cập website Hello Interview, nơi có bài deep dive về database indexing.

5. **I'll be sure to link that in the description. Let's get after it.**  
   Tôi sẽ đặt liên kết trong phần mô tả. Bắt đầu thôi.

## 2. Index giải quyết vấn đề gì?

6. **Before we start talking about indexing, let's understand the problem that indexing solves.**  
   Trước khi nói về indexing, hãy hiểu vấn đề mà index giải quyết.

7. **Data is arranged in a database in pages.**  
   Dữ liệu trong database được tổ chức theo page.

8. **Pages are usually 8 kilobytes of data.**  
   Mỗi page thường chứa khoảng 8 KB dữ liệu.

9. **When you want to find a particular item without an index, the database pulls a page into RAM.**  
   Khi cần tìm một item cụ thể mà không có index, database sẽ đưa một page vào RAM.

10. **It scans through roughly 100 rows or items, looking for the item that we want.**  
    Database quét khoảng 100 row hoặc item để tìm dữ liệu cần thiết.

11. **If it does not find the item, it puts that page back and pulls in the next one.**  
    Nếu không tìm thấy, database trả page đó lại và nạp page tiếp theo.

12. **It repeats this process until it eventually finds the item.**  
    Quá trình này lặp lại cho đến khi item được tìm thấy.

13. **As you are starting to realize, this is a slow process.**  
    Có thể thấy đây là một quy trình chậm.

14. **Suppose our users table has 100 million users and each page has about 100 rows.**  
    Giả sử bảng `users` có 100 triệu user và mỗi page chứa khoảng 100 row.

15. **That gives us one million pages.**  
    Khi đó chúng ta có một triệu page.

16. **Each round trip from SSD to RAM takes about 100 microseconds.**  
    Mỗi lượt đọc từ SSD lên RAM mất khoảng 100 microsecond.

17. **In the worst case, finding the item would take 100 seconds.**  
    Trong trường hợp xấu nhất, việc tìm item sẽ mất 100 giây.

18. **In reality, prefetching and other database optimizations would probably reduce this to around three to five seconds.**  
    Trong thực tế, prefetching và các tối ưu khác của database có thể giảm thời gian xuống khoảng ba đến năm giây.

19. **But the point stands: this is far longer than a user wants to wait for a query by a given input ID.**  
    Tuy nhiên, khoảng thời gian đó vẫn dài hơn nhiều so với mức người dùng chấp nhận khi query bằng một input ID.

20. **Indexes are data structures stored on disk that act as a map.**  
    Index là cấu trúc dữ liệu được lưu trên disk và hoạt động như một bản đồ.

21. **They tell us where an item exists, or on which database page it is stored.**  
    Index cho biết item nằm ở đâu, cụ thể là trên page nào của database.

22. **When a query arrives, we first pull the index into memory and check which page contains the resource.**  
    Khi có query, trước tiên chúng ta nạp index vào memory và kiểm tra page chứa resource.

23. **We then pull in only that particular page, which might be page one in this example.**  
    Sau đó chúng ta chỉ cần nạp đúng page đó, chẳng hạn page 1 trong ví dụ này.

24. **Instead of reading up to a million pages with a sequential or table scan, the index tells us exactly which page to inspect.**  
    Thay vì đọc tới một triệu page bằng sequential scan hoặc table scan, index chỉ ra chính xác page cần kiểm tra.

25. **The natural next question is: what types of indexes exist, and when should we use them?**  
    Câu hỏi tiếp theo là: có những loại index nào và khi nào nên dùng từng loại?

## 3. B-tree index

26. **Let's start with by far the most popular database index: the B-tree.**  
    Hãy bắt đầu với loại database index phổ biến nhất: B-tree.

27. **B-trees are tree structures like the ones you learned about in data structures and algorithms.**  
    B-tree là cấu trúc cây tương tự loại bạn đã học trong môn cấu trúc dữ liệu và thuật toán.

28. **Each node contains a sorted list of values and pointers to another page on disk.**  
    Mỗi node chứa một danh sách value đã được sắp xếp và các pointer tới page khác trên disk.

29. **The pointer may lead to a child node or to an actual data page.**  
    Pointer có thể trỏ tới một child node hoặc một data page thực tế.

30. **Let's illustrate this with an example.**  
    Hãy minh họa bằng một ví dụ.

31. **Suppose we want to select all users whose age is exactly 51.**  
    Giả sử chúng ta muốn lấy tất cả user có tuổi chính xác bằng 51.

32. **To support this query, we built an index on the `age` column of the users table.**  
    Để hỗ trợ query này, chúng ta tạo index trên cột `age` của bảng `users`.

33. **The index contains the different ages of users in the table.**  
    Index chứa các giá trị tuổi khác nhau của user trong bảng.

34. **The first step is to pull the root node into memory.**  
    Bước đầu tiên là nạp root node vào memory.

35. **Each blue box in the example represents a page on disk.**  
    Mỗi ô màu xanh trong ví dụ đại diện cho một page trên disk.

36. **We inspect the root and see that 51 is greater than 50 and less than 90.**  
    Chúng ta kiểm tra root và thấy rằng 51 lớn hơn 50 nhưng nhỏ hơn 90.

37. **That tells us which index page to pull in next.**  
    Thông tin đó cho biết index page nào cần được nạp tiếp theo.

38. **On that page, we see that 51 is less than 55.**  
    Trên page đó, chúng ta thấy 51 nhỏ hơn 55.

39. **The corresponding pointer leads to page three.**  
    Pointer tương ứng trỏ tới page 3.

40. **We pull page three into memory, and that is where all users aged 51 are stored.**  
    Chúng ta nạp page 3 vào memory; đây là nơi chứa tất cả user 51 tuổi.

41. **Now suppose we change the direct-value lookup to a range query.**  
    Bây giờ, giả sử chúng ta đổi phép lookup theo giá trị cụ thể thành một range query.

42. **We pull in the index, inspect the root, and load both relevant blocks into memory because they are greater than 50.**  
    Chúng ta nạp index, kiểm tra root và đưa cả hai block liên quan vào memory vì chúng đều lớn hơn 50.

43. **We then follow the pointers in both blocks.**  
    Sau đó chúng ta đi theo các pointer trong cả hai block.

44. **In this example there are seven pointers, so we load all seven data pages into memory.**  
    Trong ví dụ này có bảy pointer, vì vậy chúng ta nạp cả bảy data page vào memory.

45. **Those pages contain all users matching the range condition.**  
    Các page đó chứa toàn bộ user khớp với điều kiện range.

## 4. Hash index

46. **The next index worth discussing is the hash index.**  
    Loại index tiếp theo đáng thảo luận là hash index.

47. **A hash index is straightforward: it is essentially a hash map stored on disk.**  
    Hash index khá đơn giản: về cơ bản đây là một hash map được lưu trên disk.

48. **If you need a user with a given email, you pass that email into a hash function.**  
    Nếu cần tìm user theo một email cụ thể, bạn truyền email đó vào hash function.

49. **The resulting hash key maps to a value that points to where the data exists on disk.**  
    Hash key thu được ánh xạ tới một value chứa pointer chỉ vị trí dữ liệu trên disk.

50. **For example, John's full row might exist on page four.**  
    Ví dụ, toàn bộ row của John có thể nằm trên page 4.

51. **The database follows the pointer and pulls page four into memory.**  
    Database đi theo pointer và nạp page 4 vào memory.

52. **In practice, hash indexes are rarely used in production databases.**  
    Trong thực tế, hash index hiếm khi được dùng trong production database.

53. **They offer `O(1)` lookups, which is useful.**  
    Chúng cung cấp lookup với độ phức tạp `O(1)`, đây là một ưu điểm.

54. **However, B-trees perform nearly as well for exact matches.**  
    Tuy nhiên, B-tree có hiệu năng gần tương đương đối với exact match.

55. **B-trees also support range queries and sorting.**  
    B-tree còn hỗ trợ range query và sorting.

56. **Hash indexes are more commonly seen in in-memory stores such as Redis, where disk I/O patterns are less relevant.**  
    Hash index thường xuất hiện trong các in-memory store như Redis, nơi pattern truy cập disk I/O ít quan trọng hơn.

57. **They are useful to understand historically and can be useful for caching and other cases.**  
    Việc hiểu hash index vẫn hữu ích về mặt lịch sử, đồng thời nó phù hợp với caching và một số use case khác.

58. **But in a typical database, you will usually choose a B-tree rather than a hash index.**  
    Tuy nhiên, trong database thông thường, bạn thường chọn B-tree thay vì hash index.

## 5. Khi B-tree không phù hợp với dữ liệu địa lý

59. **B-trees are great for the majority of use cases, but they are not always the right choice.**  
    B-tree phù hợp với phần lớn use case, nhưng không phải lúc nào cũng là lựa chọn đúng.

60. **One important exception is geospatial data, especially when searching regions by latitude and longitude.**  
    Một ngoại lệ quan trọng là dữ liệu geospatial, đặc biệt khi tìm kiếm theo vùng bằng latitude và longitude.

61. **Think of a system design interview such as designing Yelp or finding nearby friends.**  
    Hãy nghĩ tới bài system design như thiết kế Yelp hoặc tìm bạn bè ở gần.

62. **In those systems, you want everything within a given radius of a location.**  
    Trong các hệ thống đó, bạn cần tìm mọi đối tượng nằm trong một bán kính nhất định quanh một vị trí.

63. **Suppose the query asks for locations with latitude between 100 and 400 and longitude between 20 and 200.**  
    Giả sử query yêu cầu các location có latitude từ 100 đến 400 và longitude từ 20 đến 200.

64. **B-trees excel at one-dimensional data, but not at two-dimensional data like this.**  
    B-tree xử lý rất tốt dữ liệu một chiều, nhưng không hiệu quả với dữ liệu hai chiều như trường hợp này.

65. **A B-tree query would retrieve one long strip for latitude and another long strip for longitude.**  
    Query bằng B-tree sẽ lấy một dải dài theo latitude và một dải dài khác theo longitude.

66. **It would load both strips into memory and perform a relatively expensive merge to obtain their intersection.**  
    Hệ thống phải nạp cả hai dải vào memory rồi thực hiện một phép merge tương đối tốn kém để lấy phần giao nhau.

67. **The intersection is the region we actually care about, but we still had to load and merge both long strips.**  
    Phần giao nhau mới là vùng chúng ta thực sự cần, nhưng hệ thống vẫn phải nạp và merge cả hai dải dài.

68. **A more efficient approach is to use specialized geospatial indexes or algorithms applied before indexing.**  
    Cách hiệu quả hơn là dùng geospatial index chuyên biệt hoặc thuật toán xử lý dữ liệu trước khi đánh index.

69. **The three most useful approaches to know for system design interviews are geohashing, quadtrees, and R-trees.**  
    Ba phương pháp quan trọng nhất trong phỏng vấn system design là geohashing, quadtree và R-tree.

## 6. Geohashing

70. **With geohashing, imagine taking a map of the world and splitting it into four parts.**  
    Với geohashing, hãy hình dung bản đồ thế giới được chia thành bốn phần.

71. **We label the parts zero, one, two, and three.**  
    Chúng ta gán nhãn các phần là 0, 1, 2 và 3.

72. **We can recursively split each cell and label its subdivisions in the same way.**  
    Mỗi cell có thể tiếp tục được chia đệ quy và các phần con cũng được gán nhãn theo cách tương tự.

73. **As we continue splitting, we obtain increasing levels of precision.**  
    Càng chia sâu, độ chính xác vị trí càng cao.

74. **For example, the New Mexico area might be `31`, while Albuquerque specifically might be `310`.**  
    Ví dụ, khu vực New Mexico có thể là `31`, còn riêng Albuquerque có thể là `310`.

75. **Once latitude and longitude are converted into one-dimensional strings, nearby locations share similar prefixes.**  
    Sau khi latitude và longitude được chuyển thành chuỗi một chiều, các location gần nhau sẽ có prefix tương tự.

76. **If we want everything near Chihuahua at a given precision, we retrieve nearby geohashes such as `321`, `331`, `312`, and `332`.**  
    Nếu cần tìm mọi thứ gần Chihuahua ở một mức precision nhất định, chúng ta lấy các geohash lân cận như `321`, `331`, `312` và `332`.

77. **Those geohashes share similar prefixes.**  
    Các geohash đó có prefix tương tự nhau.

78. **We create the geohashes and build a B-tree on top of the hash strings.**  
    Chúng ta tạo geohash rồi xây B-tree trên các chuỗi hash đó.

79. **This lets us perform efficient range queries and constant-time or near-constant-time lookups for precise areas.**  
    Cách này cho phép thực hiện range query hiệu quả và lookup vùng cụ thể với thời gian hằng số hoặc gần hằng số.

80. **The numeric labels here are only for illustration; real geohashes are encoded using Base32.**  
    Các nhãn số ở đây chỉ dùng để minh họa; geohash thực tế được encode bằng Base32.

81. **For example, Los Angeles has its own Base32 geohash.**  
    Ví dụ, Los Angeles có một geohash Base32 tương ứng.

## 7. Quadtree

82. **Quadtrees are similar to geohashing because they also split the world recursively.**  
    Quadtree tương tự geohashing vì cũng chia không gian theo cách đệ quy.

83. **There are a couple of subtle differences.**  
    Tuy nhiên, giữa chúng có một số khác biệt nhỏ nhưng quan trọng.

84. **First, a quadtree maps the recursive subdivisions to a tree rather than to a one-dimensional string.**  
    Thứ nhất, quadtree biểu diễn các vùng chia đệ quy bằng một cây thay vì chuỗi một chiều.

85. **Second, the tree only needs to go deeper in places with high density.**  
    Thứ hai, cây chỉ cần đi sâu hơn tại những khu vực có mật độ cao.

86. **Imagine a world map where every dot is a location in our database.**  
    Hãy hình dung một bản đồ thế giới trong đó mỗi chấm là một location trong database.

87. **If this were Yelp, each dot could represent a business.**  
    Nếu đây là Yelp, mỗi chấm có thể đại diện cho một business.

88. **We split the world into four grids and create a tree node with four children.**  
    Chúng ta chia thế giới thành bốn vùng và tạo một tree node có bốn child.

89. **Each child points to all businesses within its grid, represented here by the red, green, blue, and yellow groups.**  
    Mỗi child trỏ tới tất cả business trong vùng tương ứng, được minh họa bằng các nhóm đỏ, xanh lá, xanh dương và vàng.

90. **Suppose the blue cell has a high density of businesses.**  
    Giả sử cell màu xanh dương có mật độ business cao.

91. **With a quadtree, you specify a value `K`.**  
    Với quadtree, bạn xác định một giá trị `K`.

92. **If a cell contains more than `K` items, it is recursively split again.**  
    Nếu một cell chứa nhiều hơn `K` item, cell đó tiếp tục được chia đệ quy.

93. **In the example, the blue cell contains more than five items, so it is split into four children.**  
    Trong ví dụ, cell màu xanh dương chứa hơn năm item nên được chia thành bốn child.

94. **If one of those children still contains more than five items, it is split into another four children.**  
    Nếu một child vẫn chứa hơn năm item, child đó lại được chia thành bốn child khác.

95. **To find a particular business, we traverse the tree through the corresponding regions.**  
    Để tìm một business cụ thể, chúng ta duyệt cây qua các vùng tương ứng.

96. **Like a B-tree, this index structure is ultimately stored on disk.**  
    Tương tự B-tree, cấu trúc index này cuối cùng được lưu trên disk.

## 8. R-tree

97. **Lastly, we have R-trees, which are closely related to quadtrees.**  
    Cuối cùng là R-tree, một cấu trúc có quan hệ gần với quadtree.

98. **The general concept is similar, but an R-tree does not rigidly split the world into four equal parts.**  
    Ý tưởng tổng quát tương tự, nhưng R-tree không chia cứng không gian thành bốn phần bằng nhau.

99. **Instead, it dynamically clusters locations, businesses, or other nearby objects in the database.**  
    Thay vào đó, nó gom cụm động các location, business hoặc object gần nhau trong database.

100. **These larger groupings may overlap slightly.**  
     Các vùng lớn được gom nhóm có thể chồng lấn một phần.

101. **We still traverse a tree to obtain increasing precision.**  
     Chúng ta vẫn duyệt một cây để tăng dần độ chính xác.

102. **In the example, we move from the larger box `M`, to box `I`, and finally to the businesses or locations in `F`.**  
     Trong ví dụ, chúng ta đi từ box lớn `M` sang box `I`, rồi cuối cùng tới các business hoặc location trong `F`.

103. **The difference is that the space does not have to be split strictly into equal quarters.**  
     Điểm khác biệt là không gian không bắt buộc phải được chia cứng thành bốn phần bằng nhau.

104. **R-trees are more dynamic and fairly complex, so we will not cover their implementation details here.**  
     R-tree linh hoạt hơn nhưng cũng khá phức tạp, vì vậy video này không đi sâu vào chi tiết triển khai.

## 9. Chọn geospatial index

105. **Looking across these three strategies, geohashing is very popular today.**  
     Trong ba chiến lược trên, geohashing hiện rất phổ biến.

106. **It is available in systems such as Redis, and many production databases rely on it.**  
     Geohashing có trong các hệ thống như Redis và được nhiều production database sử dụng.

107. **It is fast because it can reuse existing database indexes such as B-trees, with an encoding algorithm in front.**  
     Cách này nhanh vì có thể tái sử dụng database index sẵn có như B-tree, kết hợp với một thuật toán encode ở phía trước.

108. **Quadtrees were foundational to the development of geospatial indexes, but they are not used as often in production today.**  
     Quadtree đặt nền móng cho sự phát triển của geospatial index, nhưng hiện không còn được dùng nhiều trong production.

109. **R-trees, on the other hand, are used in production systems.**  
     Ngược lại, R-tree được sử dụng trong các hệ thống production.

110. **For example, PostGIS, the extension that enables geospatial indexing in PostgreSQL, uses R-trees.**  
     Ví dụ, PostGIS, extension hỗ trợ geospatial indexing trong PostgreSQL, sử dụng R-tree.

111. **In a system design interview, two-dimensional latitude and longitude data should prompt you to introduce a geospatial index.**  
     Trong phỏng vấn system design, khi gặp dữ liệu hai chiều gồm latitude và longitude, bạn nên nghĩ tới geospatial index.

112. **You can tell the interviewer that you understand the differences among these approaches and specify the one you want for the situation.**  
     Bạn có thể nói với interviewer rằng mình hiểu sự khác nhau giữa các phương pháp và chọn loại phù hợp với tình huống cụ thể.

## 10. Inverted index cho full-text search

113. **Let's look at another case where a B-tree may not be the right database index.**  
     Hãy xem một trường hợp khác mà B-tree có thể không phải database index phù hợp.

114. **Suppose we want to select all businesses that contain “pizza” anywhere in their name.**  
     Giả sử chúng ta muốn lấy tất cả business có từ “pizza” ở bất kỳ vị trí nào trong tên.

115. **A B-tree is not ideal because its values are sorted.**  
     B-tree không phù hợp vì các value trong đó được sắp xếp.

116. **For strings, that means they are sorted lexicographically.**  
     Với string, điều này nghĩa là chúng được sắp xếp theo thứ tự từ điển.

117. **A B-tree would work well for a prefix search, such as names that start with “pizza.”**  
     B-tree hoạt động tốt với prefix search, chẳng hạn tìm các tên bắt đầu bằng “pizza”.

118. **But if “pizza” can appear anywhere in the name, we have no choice but to perform a full table scan.**  
     Nhưng nếu “pizza” có thể xuất hiện ở bất kỳ vị trí nào trong tên, chúng ta buộc phải thực hiện full table scan.

119. **That means pulling in and inspecting every page again.**  
     Điều đó nghĩa là phải nạp và kiểm tra lại mọi page.

120. **Instead, we should create an inverted index.**  
     Thay vào đó, chúng ta nên tạo inverted index.

121. **Inverted indexes are useful whenever you need to search text.**  
     Inverted index phù hợp khi cần tìm kiếm trên text.

122. **Imagine three documents: “B-trees are fast and reliable,” “hash tables are fast but limited,” and “B-trees handle range queries as well.”**  
     Hãy hình dung ba document: “B-tree nhanh và đáng tin cậy”, “hash table nhanh nhưng có giới hạn” và “B-tree cũng xử lý được range query”.

123. **We build a map from every word or token to all documents in which it appears.**  
     Chúng ta tạo một map từ mỗi word hoặc token tới tất cả document chứa nó.

124. **If we search for “fast,” we look up that token and retrieve all documents mapped to it.**  
     Nếu tìm từ “fast”, chúng ta lookup token đó và lấy toàn bộ document được ánh xạ tới nó.

125. **The map may contain pointers to the pages where those documents exist in memory or on disk.**  
     Map có thể chứa pointer tới các page lưu document trong memory hoặc trên disk.

126. **We pull those pages into memory and return the matching rows.**  
     Chúng ta nạp các page đó vào memory rồi trả về những row khớp điều kiện.

127. **Inverted indexes are used by systems such as Elasticsearch and PostgreSQL full-text search.**  
     Inverted index được dùng trong các hệ thống như Elasticsearch và tính năng full-text search của PostgreSQL.

128. **Whenever you are doing full-text search, you generally want an inverted index.**  
     Khi thực hiện full-text search, thông thường bạn sẽ cần inverted index.

129. **In a system design interview, mention a technology that supports inverted indexes when the system must search over full text.**  
     Trong phỏng vấn system design, nếu hệ thống cần tìm kiếm full text, hãy đề cập một công nghệ hỗ trợ inverted index.

## 11. Checklist chọn index trong phỏng vấn

130. **To wrap up, it is unlikely that an actual interview will go deeply into the implementation of every index.**  
     Tóm lại, một buổi phỏng vấn thực tế khó có khả năng đi sâu vào cách triển khai từng loại index.

131. **What matters most is recognizing where queries may be inefficient.**  
     Điều quan trọng nhất là nhận ra query nào có thể không hiệu quả.

132. **You should know which columns need indexes and whether a special index is required for a particular case.**  
     Bạn cần biết cột nào nên được đánh index và trường hợp nào yêu cầu một loại index chuyên biệt.

133. **A useful decision flow starts by asking whether you need efficient data access.**  
     Một decision flow hữu ích bắt đầu bằng câu hỏi: bạn có cần truy cập dữ liệu hiệu quả không?

134. **If the answer is no, a full table scan can be acceptable.**  
     Nếu câu trả lời là không, full table scan có thể chấp nhận được.

135. **If the answer is yes, ask whether the table has a large number of rows.**  
     Nếu câu trả lời là có, hãy hỏi tiếp bảng có nhiều row hay không.

136. **If it does not, you can still use a full table scan because loading and reading those pages is not much work.**  
     Nếu bảng không có nhiều row, bạn vẫn có thể dùng full table scan vì chi phí nạp và đọc các page không lớn.

137. **If it does have many rows, the next question is what type of data you are querying.**  
     Nếu bảng có nhiều row, câu hỏi tiếp theo là bạn đang query loại dữ liệu nào.

138. **For text data, use an inverted index.**  
     Với text data, hãy dùng inverted index.

139. **Elasticsearch, Lucene, PostgreSQL full-text search, and similar technologies can provide one.**  
     Elasticsearch, Lucene, PostgreSQL full-text search và các công nghệ tương tự có thể cung cấp inverted index.

140. **For location data, use a geospatial index.**  
     Với location data, hãy dùng geospatial index.

141. **Examples include Redis with geohashing and the PostGIS extension for PostgreSQL.**  
     Ví dụ gồm Redis với geohashing và extension PostGIS cho PostgreSQL.

142. **Elasticsearch also has a geospatial implementation that uses geohashing and R-tree-related techniques, although the speaker is not certain of the exact combination.**  
     Elasticsearch cũng có cơ chế geospatial sử dụng geohashing và các kỹ thuật liên quan đến R-tree, dù người nói không chắc về tổ hợp triển khai chính xác.

143. **If you need very fast exact matches in memory, consider a hash index.**  
     Nếu cần exact match rất nhanh trong memory, hãy cân nhắc hash index.

144. **Even then, be aware that a B-tree may still be the better option.**  
     Ngay cả khi đó, cần lưu ý rằng B-tree vẫn có thể là lựa chọn tốt hơn.

145. **For almost everything else, choose a B-tree.**  
     Với gần như mọi trường hợp còn lại, hãy chọn B-tree.

## 12. Kết luận

146. **That wraps up our quick deep dive into database indexing.**  
     Nội dung trên khép lại phần deep dive ngắn về database indexing.

147. **We'll make more short-form videos like this and also return to long-form content.**  
     Chúng tôi sẽ thực hiện thêm các video dạng ngắn như thế này và cũng quay lại với nội dung dạng dài.

148. **Let me know in the comments what you think and whether you have any questions.**  
     Hãy cho tôi biết suy nghĩ hoặc câu hỏi của bạn trong phần bình luận.

149. **I'll see you all soon. Good luck with your interviews.**  
     Hẹn sớm gặp lại mọi người. Chúc các bạn may mắn trong những buổi phỏng vấn.
