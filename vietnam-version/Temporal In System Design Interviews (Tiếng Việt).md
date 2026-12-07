# Temporal trong phỏng vấn System Design

> Đã bỏ timestamp, ghép các dòng phụ đề thành câu/cụm có nghĩa và chuẩn hóa khoảng trắng quanh dấu câu. Giữ nguyên trình tự, ví dụ, con số và nội dung giải thích của nguồn. Một số cách dùng từ không rõ được ghi chú ngay tại cặp dịch liên quan, như “maintenance” trong ngữ cảnh phỏng vấn và “timer has started” trong ngữ cảnh timer đã đến hạn. Nguồn kết thúc đầy đủ.

## 1. Vì sao cần công cụ điều phối workflow?

1. **Systems design recruiters love to ask questions about processes where several steps must follow each other in a specific order.**  
   Người phỏng vấn system design rất thích hỏi về những quy trình có nhiều bước phải diễn ra theo một thứ tự cụ thể.

2. **Let's take the example of processing an online purchase.**  
   Hãy lấy ví dụ xử lý một giao dịch mua hàng trực tuyến.

3. **You must reserve the stock before charging the customer, then the payment must be validated before you can arrange shipment.**  
   Bạn phải giữ hàng trước khi thu tiền của khách, rồi xác nhận thanh toán thành công trước khi sắp xếp giao hàng.

4. **The natural question any recruiter will ask you is: what happens if a failure occurs in the middle of the process?**  
   Câu hỏi tự nhiên mà người phỏng vấn sẽ đặt ra là: nếu xảy ra lỗi giữa quy trình thì sao?

5. **If the customer has already paid but your shipping service is down, you should be able to try again later without charging them again.**  
   Nếu khách đã trả tiền nhưng shipping service bị gián đoạn, bạn phải có thể thử lại sau mà không thu tiền của họ lần nữa.

6. **And if the service that coordinates all of this crashes, another service must be able to pick up where it left off.**  
   Nếu service điều phối toàn bộ quy trình bị crash, một service khác phải có thể tiếp tục từ chỗ nó dừng lại.

7. **Well, all of this is much more complex than it seems, believe me.**  
   Tin tôi đi, tất cả những việc này phức tạp hơn vẻ ngoài rất nhiều.

8. **But fortunately, you don't need to build all of this from scratch.**  
   May mắn là bạn không cần tự xây dựng mọi thứ từ đầu.

9. **There are specialized tools in the industry designed specifically to coordinate this type of workflow.**  
   Trong ngành đã có những công cụ chuyên dụng để điều phối loại workflow này.

10. **My favorite, and the one we prefer at Hello Interview, is Temporal.**  
   Công cụ tôi thích nhất, cũng là lựa chọn ưu tiên của chúng tôi tại Hello Interview, là Temporal.

11. **We therefore use Temporal extensively in production for all our multi-step workflows.**  
   Chúng tôi sử dụng Temporal rất nhiều trên production cho toàn bộ các workflow nhiều bước.

12. **It's definitely worth understanding, not only because you might use it in your career, but also because it's a useful tool for systems design interviews.**  
   Bạn nên hiểu công cụ này, không chỉ vì có thể dùng trong công việc mà còn vì nó hữu ích khi phỏng vấn system design.

13. **So, let's dive into the heart of the matter to see how this works.**  
   Giờ hãy đi vào nội dung chính để xem nó hoạt động thế nào.

## 2. Độ phức tạp khi tự điều phối nhiều bước

14. **Before we teach you all about Temporal, let's take a moment to consider what it would be like to build something like this ourselves.**  
   Trước khi tìm hiểu Temporal, hãy thử hình dung nếu tự xây dựng một hệ thống như vậy thì sẽ ra sao.

15. **You could have a queue that passes the work to background processes, and a database to track the progress of each order.**  
   Bạn có thể dùng queue để giao việc cho các tiến trình chạy background, cùng một database để theo dõi tiến độ từng đơn hàng.

16. **Once the customer is debited, we need to record the payment results, then ensure that the shipping task is scheduled immediately.**  
   Sau khi thu tiền khách, ta cần lưu kết quả thanh toán rồi bảo đảm tác vụ giao hàng được lên lịch ngay.

17. **But if we save the results and crash before adding the task to the queue, we need a way to find the blocked commands to restart them.**  
   Nhưng nếu đã lưu kết quả rồi hệ thống crash trước khi thêm tác vụ vào queue, ta cần cách tìm những đơn hàng bị kẹt để cho chúng tiếp tục xử lý.

18. **And when the delivery notification arrives a few days later, we need to link it to the correct order in order to schedule the follow-up email.**  
   Vài ngày sau, khi nhận thông báo giao hàng, ta còn phải gắn nó với đúng đơn hàng để lên lịch gửi email sau giao hàng.

19. **Don't get me wrong, all of this is doable, but we write a huge amount of code just to move the process forward.**  
   Đừng hiểu lầm: tất cả đều làm được, nhưng ta phải viết rất nhiều code chỉ để quy trình tiếp tục chạy.

20. **And with each new step added, we also need to think about how to record progress and recover in case of failure.**  
   Mỗi khi thêm một bước mới, ta lại phải nghĩ cách lưu tiến độ và khôi phục khi có lỗi.

21. **What we would really like to be able to do, and what Temporal allows us to do, is to write these long, multi-step workflows in the same way that we write the code for a classic application.**  
   Điều ta thực sự muốn, cũng là điều Temporal cho phép, là viết các workflow kéo dài và có nhiều bước giống như viết code cho ứng dụng thông thường.

22. **You just need to call a function to reserve the stock, retrieve its result to pass it to the next step, and then wait when necessary.**  
   Bạn chỉ cần gọi hàm giữ hàng, lấy kết quả để truyền sang bước tiếp theo và chờ khi cần.

23. **Better still, we should be able to describe this entire ordering process in one place, without having to coordinate everything manually via queues, databases, and a multitude of different services.**  
   Tốt hơn nữa, ta có thể mô tả toàn bộ quy trình đặt hàng ở một nơi, thay vì tự điều phối thủ công qua queue, database và nhiều service khác nhau.

24. **As I said, that's exactly what Temporal allows us to do.**  
   Đó chính là điều Temporal cho phép chúng ta làm.

25. **Our entire order processing function then becomes what is called a workflow, and Temporal takes care of all the difficulties.**  
   Toàn bộ hàm xử lý đơn hàng trở thành thứ gọi là workflow, còn Temporal xử lý những phần phức tạp.

26. **It keeps track of its execution so that it can continue despite breakdowns and long waiting periods.**  
   Nó theo dõi quá trình thực thi để workflow có thể tiếp tục dù gặp sự cố hoặc phải chờ rất lâu.

27. **To see how this works, let's examine the code.**  
   Hãy xem code để hiểu cách hoạt động.

## 3. Workflow và activity

28. **Looking at this code, we write two things.**  
   Nhìn vào đoạn code này, ta viết hai loại hàm.

29. **There is the overall function that describes the command process, and then the individual functions that it calls to accomplish each step.**  
   Một hàm tổng thể mô tả quy trình xử lý đơn hàng, cùng những hàm riêng mà nó gọi để thực hiện từng bước.

30. **In Temporal, the overall function is what we call the workflow.**  
   Trong Temporal, hàm tổng thể đó được gọi là workflow.

31. **This is where we describe how the steps fit together, passing the results from one step to the next and waiting if necessary.**  
   Đây là nơi mô tả cách các bước kết hợp với nhau, truyền kết quả từ bước này sang bước sau và chờ khi cần.

32. **However, each step requires implementation.**  
   Tuy nhiên, từng bước vẫn cần được triển khai.

33. **So we can write "debit the customer" in our workflow, but we obviously need, somewhere, the code that actually performs this debit.**  
   Ta có thể viết “thu tiền khách hàng” trong workflow, nhưng rõ ràng vẫn phải có code thực sự thực hiện việc thu tiền ở đâu đó.

34. **This function is what Temporal calls an activity.**  
   Temporal gọi hàm đó là activity.

35. **Thus, stock reservation and shipping requests would each have their own separate activity.**  
   Tương tự, giữ hàng và yêu cầu giao hàng sẽ có các activity riêng.

## 4. Worker, Temporal service và lịch sử thực thi

36. **To understand how this works, let's see what happens when an order starts to be processed and the server crashes along the way.**  
   Để hiểu cách hoạt động, hãy xem điều gì xảy ra khi đơn hàng bắt đầu được xử lý và server bị crash giữa chừng.

37. **Suppose a customer places an order and our backend asks Temporal to start an order processing workflow.**  
   Giả sử khách đặt một đơn hàng và backend yêu cầu Temporal khởi chạy workflow xử lý đơn đó.

38. **The code needs a place to run.**  
   Code cần một nơi để chạy.

39. **We will therefore add a server to our diagram that executes this code.**  
   Vì vậy, ta thêm vào sơ đồ một server thực thi code này.

40. **In Temporal, the process that executes it is what we call the worker, a fairly self-explanatory name.**  
   Trong Temporal, tiến trình thực thi code được gọi là worker, một cái tên khá dễ hiểu.

41. **In this example, the same worker can execute both our workflow and their activities.**  
   Trong ví dụ này, cùng một worker có thể thực thi cả workflow lẫn các activity của nó.

42. **We also need the Temporal service.**  
   Ta còn cần Temporal service.

43. **It is the part of Temporal that will coordinate all this work and, above all, record the progress between the steps for us, so that we do not have to do it.**  
   Đây là thành phần điều phối toàn bộ công việc, và quan trọng nhất là lưu tiến độ giữa các bước thay cho chúng ta.

44. **It has its own durable storage, so the information it records does not depend on the availability of our workers.**  
   Nó có hệ thống lưu trữ bền vững riêng, nên thông tin đã ghi không phụ thuộc vào việc worker còn hoạt động hay không.

45. **Let's return to our example: our workflow begins with reserving the stock.**  
   Quay lại ví dụ: workflow bắt đầu bằng việc giữ hàng.

46. **Temporal arranges for a worker to perform this activity, which calls our stock service, and then retrieves a reservation ID.**  
   Temporal bố trí một worker chạy activity này; activity gọi inventory service rồi lấy về reservation ID.

47. **The worker reports this result to the Temporal service, where it is recorded in the command execution history.**  
   Worker báo kết quả cho Temporal service để ghi vào lịch sử thực thi của workflow.

48. **Our workflow receives the results and can then proceed to payment.**  
   Workflow nhận kết quả và có thể chuyển sang thanh toán.

49. **The payment activity then follows the same process.**  
   Activity thanh toán cũng theo quy trình tương tự.

50. **It is scheduled, calls the payment provider, obtains a payment identifier, reports it to Temporal, and once this completion is recorded, our history now contains the result of both steps.**  
   Nó được lên lịch, gọi nhà cung cấp thanh toán, lấy payment ID rồi báo cho Temporal. Khi việc hoàn tất được ghi nhận, lịch sử đã chứa kết quả của cả hai bước.

51. **It is important to note that the actual history also includes many meta-events, such as when the activity was planned, but we will focus on this small set of results for clarity.**  
   Lưu ý, lịch sử thực tế còn có nhiều event mang tính metadata, chẳng hạn thời điểm activity được lên lịch; để dễ hiểu, ta chỉ tập trung vào nhóm kết quả nhỏ này.

## 5. Khôi phục trạng thái bằng replay

52. **At this stage, our workflow has everything it needs to organize the shipment.**  
   Đến đây, workflow có đủ thông tin để sắp xếp giao hàng.

53. **But before he has the opportunity to plan this step, let's suppose our worker crashes.**  
   Nhưng giả sử worker crash trước khi kịp lên lịch bước đó.

54. **Because of this crash, everything that was stored in the memory of this worker is lost, including the local variables that contained the booking and payment identifier.**  
   Mọi dữ liệu trong memory của worker bị mất, kể cả các biến cục bộ chứa reservation ID và payment ID.

55. **However, their values are still present in the history stored within the Temporal service.**  
   Tuy nhiên, các giá trị đó vẫn còn trong lịch sử được lưu ở Temporal service.

56. **Another worker therefore has the opportunity to retrieve them.**  
   Vì vậy, một worker khác có thể lấy lại chúng.

57. **This new worker will start, retrieve the workflow history, and execute our workflow functions from the beginning.**  
   Worker mới khởi động, lấy lịch sử workflow rồi chạy lại hàm workflow từ đầu.

58. **That's where it gets really interesting.**  
   Đây là điểm thực sự thú vị.

59. **It doesn't pick up exactly where it left off.**  
   Nó không tiếp tục thực thi ngay đúng tại vị trí đã dừng.

60. **In reality, he's starting all over again from the beginning.**  
   Thực tế, nó chạy lại từ đầu.

61. **This means that it is again reaching inventory and payment calls, even if both had previously succeeded.**  
   Nghĩa là code lại đi đến các lời gọi giữ hàng và thanh toán, dù cả hai đã thành công trước đó.

62. **But when it reaches each of these calls, the Temporal SDK provides it with the result recorded in the Temporal service history, instead of contacting the external provider to re-execute the activity.**  
   Nhưng khi đi đến từng lời gọi, Temporal SDK trả về kết quả đã ghi trong lịch sử của Temporal service, thay vì liên hệ hệ thống bên ngoài để thực thi lại activity.

63. **Thus, when our code calls the inventory reservation, the SDK gives it the reservation ID from the history and the inventory service never receives a new request.**  
   Vì vậy, khi code gọi giữ hàng, SDK trả reservation ID từ lịch sử và inventory service không nhận request mới nào.

64. **It's quite practical.**  
   Rất tiện lợi.

65. **For the workflow code, the call simply returned a value.**  
   Với code workflow, lời gọi đó đơn giản là trả về một giá trị.

66. **He therefore assigns this value to the local variable, just as he had done initially.**  
   Code gán giá trị này cho biến cục bộ, giống như lần thực thi đầu tiên.

67. **When we reach the customer's billing activity, the same thing happens with the payment identifier.**  
   Khi đi đến activity thu tiền khách, điều tương tự xảy ra với payment ID.

68. **We therefore reconstituted the two variables without reserving anything else or charging the customer again.**  
   Ta đã khôi phục cả hai biến mà không giữ thêm hàng hay thu tiền khách lần nữa.

69. **The code finally reaches this shipping request, which had not been scheduled due to the previous crash, and asks Temporal to schedule this activity.**  
   Cuối cùng, code đi đến yêu cầu giao hàng chưa được lên lịch do lần crash trước và yêu cầu Temporal lên lịch activity đó.

70. **This entire process of replaying part of the workflow to catch up to the point where it crashed is called "replay".**  
   Quá trình chạy lại một phần workflow để bắt kịp vị trí đã crash được gọi là replay.

71. **Once again, a very simple name.**  
   Một lần nữa, tên gọi rất dễ hiểu.

72. **We therefore retrieve the state of the workflow by executing its code with the recorded results until we have caught up.**  
   Ta khôi phục trạng thái workflow bằng cách chạy code với các kết quả đã lưu cho đến khi bắt kịp tiến độ trước đó.

73. **That's why we continue to use local variables in our workflow without having to write code ourselves to save and reload them.**  
   Đó là lý do ta vẫn dùng biến cục bộ trong workflow mà không phải tự viết code lưu và tải lại chúng.

74. **Temporal simply takes care of it for us.**  
   Temporal làm việc đó thay chúng ta.

## 6. Khoảng hở khi thanh toán và idempotency

75. **In this example, the worker crashed after Temporal had already recorded the payment result.**  
   Trong ví dụ này, worker crash sau khi Temporal đã ghi nhận kết quả thanh toán.

76. **But the payment provider and Temporal are of course separate systems.**  
   Nhưng nhà cung cấp thanh toán và Temporal tất nhiên là hai hệ thống riêng biệt.

77. **Therefore, there is a very narrow time window.**  
   Do đó, tồn tại một cửa sổ thời gian rất hẹp.

78. **There is a time when the customer could have been charged, but Temporal has not yet been notified to record it in its history.**  
   Có thể khách đã bị trừ tiền nhưng Temporal chưa được thông báo để ghi kết quả vào lịch sử.

79. **It is in this very narrow niche that you need to be vigilant, because it means that it can still happen that you perform an activity twice.**  
   Đây là khoảng hở cần chú ý, vì nó có nghĩa là một activity vẫn có thể được thực thi hai lần.

80. **Therefore, you must ensure that your activities are idempotent so that, in the case of the bank card, we do not charge the customer twice for the same order.**  
   Vì vậy, bạn phải bảo đảm activity có tính idempotent, để trong trường hợp thanh toán thẻ, khách không bị thu tiền hai lần cho cùng một đơn hàng.

81. **For this, we can use an idempotence key, assuming that our payment provider supports one, which is the case for all major ones.**  
   Ta có thể dùng idempotency key, với điều kiện nhà cung cấp thanh toán hỗ trợ; các nhà cung cấp lớn đều có cơ chế này.

82. **We choose a key for this specific payment and include it in the request.**  
   Ta chọn một key cho giao dịch thanh toán cụ thể này và gửi kèm request.

83. **If we need to try again, we send the same payment details with the same key, allowing the provider to recognize the request and avoid processing a new charge.**  
   Nếu cần thử lại, ta gửi cùng thông tin thanh toán và cùng key để nhà cung cấp nhận ra request, tránh tạo thêm một lần thu tiền mới.

84. **Of course, the key must also survive the replay attempt.**  
   Tất nhiên, key cũng phải giữ nguyên khi replay.

85. **You could therefore simply derive it from the order ID or payment transaction ID, so that each attempt uses exactly the same value.**  
   Bạn có thể tạo key dựa trên order ID hoặc payment transaction ID để mỗi lần thử đều dùng đúng cùng một giá trị.

86. **Generating a random key each time, as is sometimes seen, would mean that the activity runs with a different key and appears as a new attempt, even if it is the same payment.**  
   Nếu mỗi lần đều tạo một key ngẫu nhiên mới, như đôi khi vẫn thấy, activity sẽ chạy với key khác và trông như một lần thanh toán mới dù thực chất vẫn là giao dịch cũ.

87. **We must also respect the provider's rules, including the length of time they keep these keys.**  
   Ta còn phải tuân thủ quy tắc của nhà cung cấp, bao gồm thời gian họ lưu các key này.

88. **But ultimately, that's what it means to make an operation idempotent.**  
   Về bản chất, đó là ý nghĩa của việc làm cho một thao tác có tính idempotent.

89. **Repeating it will have exactly the same effect as performing it only once.**  
   Lặp lại thao tác tạo ra tác động giống hệt như chỉ thực hiện một lần.

90. **Temporal will retry the activity, but the code we place there must be able to be executed safely, in case we fall into that window.**  
   Temporal sẽ retry activity, nhưng code trong activity phải có thể chạy lại an toàn nếu rơi vào cửa sổ thời gian đó.

91. **This applies to everything, not just payments.**  
   Điều này áp dụng cho mọi loại thao tác, không chỉ thanh toán.

92. **For example, creating a shipment deserves the same attention, because we don't want to send two packages simply because one reply got lost.**  
   Ví dụ, tạo yêu cầu giao hàng cũng cần được chú ý tương tự, vì ta không muốn gửi hai kiện hàng chỉ do một response bị thất lạc.

## 7. Retry policy và lỗi nghiệp vụ

93. **Practical, Temporal allows us to configure the retry policy in order to control the waiting time between attempts and when to stop the process.**  
   Temporal cho phép cấu hình retry policy để kiểm soát thời gian chờ giữa các lần thử và khi nào cần dừng.

94. **This also allows us to decide which errors need to be retried.**  
   Ta cũng có thể quyết định lỗi nào nên retry.

95. **For example, a temporary network problem can be resolved, but a permanently declined credit card must be reported to the workflow so that we can handle this failed order.**  
   Ví dụ, lỗi mạng tạm thời có thể được khắc phục, nhưng trường hợp thẻ bị từ chối vĩnh viễn phải được báo về workflow để xử lý đơn hàng thất bại.

96. **We could, for example, release the stock instead of continuing the shipment.**  
   Chẳng hạn, ta có thể nhả phần hàng đã giữ thay vì tiếp tục giao hàng.

## 8. Tính deterministic của workflow

97. **Okay, let's take a step back: for these rereads, in order to rebuild our workflow and for it to catch up to the moment when it originally crashed, the code must make consistent decisions, even when we reread it later or under different conditions.**  
   Lùi lại một chút: để replay có thể tái dựng workflow và bắt kịp thời điểm crash ban đầu, code phải đưa ra các quyết định nhất quán, kể cả khi chạy lại sau đó hoặc trong điều kiện khác.

98. **To clarify this, let's add a cut-off time for shipping to our example.**  
   Để làm rõ, hãy thêm giờ chốt nhận hàng vào ví dụ.

99. **If we process the order before 5:00 PM, we request same-day collection.**  
   Nếu xử lý đơn trước 17:00, ta yêu cầu đơn vị vận chuyển đến lấy hàng ngay trong ngày.

100. **Otherwise, we request a collection for the following day.**  
   Nếu không, ta yêu cầu lấy hàng vào ngày hôm sau.

101. **The initial worker could make this decision at 4:59 PM, and thus schedule a pickup for the same day.**  
   Worker ban đầu có thể đưa ra quyết định lúc 16:59, nên lên lịch lấy hàng trong ngày.

102. **Let's now suppose that this worker crashes and a replacement worker takes over, reviewing everything at 5:03 PM.**  
   Giả sử worker đó crash và worker thay thế tiếp quản, replay toàn bộ lúc 17:03.

103. **If our workflow reads the new worker's current clock, it will then take the branch for the following day.**  
   Nếu workflow đọc giờ hiện tại từ đồng hồ của worker mới, nó sẽ đi vào nhánh lấy hàng ngày hôm sau.

104. **But we have already scheduled the pickup for the same day.**  
   Nhưng ta đã lên lịch lấy hàng ngay trong ngày rồi.

105. **We are supposed to reconstruct the execution exactly as it happened the first time, but here, our code has diverged.**  
   Ta cần tái dựng quá trình thực thi đúng như lần đầu, nhưng ở đây code đã đi theo hướng khác.

106. **That is why workflows in Temporal must be deterministic.**  
   Đó là lý do workflow trong Temporal phải có tính deterministic, tức tính xác định.

107. **This means that during the review, decisions must remain consistent with the execution recorded in the Temporal history.**  
   Nghĩa là trong quá trình replay, các quyết định phải nhất quán với quá trình thực thi đã ghi trong lịch sử Temporal.

108. **Fortunately, Temporal tries to make this as simple as possible.**  
   May mắn là Temporal cố gắng làm việc này đơn giản nhất có thể.

109. **They know that this is a complex part of workflows, which is why the Temporal SDK provides secure functions for workflows, such as a secure clock that will give you a consistent time at the corresponding point during any replay.**  
   Họ biết đây là phần phức tạp của workflow, nên Temporal SDK cung cấp các hàm an toàn để dùng trong workflow, chẳng hạn đồng hồ trả về thời gian nhất quán tại cùng một điểm tương ứng trong mọi lần replay.

110. **Therefore, we are not at risk of accidentally changing our decision simply because we are recovering from a crash.**  
   Nhờ đó, ta không vô tình thay đổi quyết định chỉ vì đang khôi phục sau crash.

111. **But this does not only apply to clocks; Database queries or external API calls can all create the same problem.**  
   Điều này không chỉ áp dụng với đồng hồ; query database và gọi API bên ngoài đều có thể tạo ra cùng vấn đề.

112. **If our shipping decision depends on an API response, calling that API again during replay could give us a different response.**  
   Nếu quyết định giao hàng phụ thuộc vào response của một API, gọi lại API đó khi replay có thể trả về response khác.

113. **This is yet another reason why these calls need to be integrated into activities, because once the result is recorded in the workflow history, the same response can be reused during replays, again and again, right?**  
   Đây là một lý do nữa để đặt những lời gọi này trong activity: khi kết quả đã được lưu vào lịch sử workflow, cùng một response có thể được tái sử dụng qua nhiều lần replay.

## 9. Signal: chờ thông báo giao hàng

114. **Okay, let's get back to our order.**  
   Giờ quay lại đơn hàng.

115. **We have arranged the shipment and the next step in our workflow is to wait for delivery.**  
   Ta đã sắp xếp giao hàng, và bước tiếp theo trong workflow là chờ hàng được giao tới khách.

116. **The carrier may notify our backend via a webhook, but we need a way to pass that notification to the workflow of that order.**  
   Đơn vị vận chuyển có thể thông báo cho backend qua webhook, nhưng ta cần chuyển thông báo đó đến workflow của đúng đơn hàng.

117. **Basically, injecting information into the workflow to tell it: "Hey, it's time to continue."**  
   Về cơ bản, ta đưa thông tin vào workflow để báo: “Đã đến lúc tiếp tục”.

118. **Temporal offers us a way to do this.**  
   Temporal cung cấp một cơ chế để làm việc này.

119. **That's called a signal.**  
   Cơ chế đó được gọi là signal.

120. **A signal is a message that we send to an existing workflow, and we write a handler in that workflow to decide what to do when the signal arrives.**  
   Signal là message gửi tới một workflow đang tồn tại; ta viết handler trong workflow để quyết định xử lý thế nào khi signal đến.

121. **For our example, we can start with a variable named "delivered", initialized to false.**  
   Trong ví dụ, ta bắt đầu với biến `delivered` được khởi tạo bằng `false`.

122. **Then, when the delivery signal arrives, the delivery signal manager sets this value to true, and our main function uses the Temporal wait mechanism to pause until this condition is met.**  
   Khi signal giao hàng đến, handler đặt giá trị này thành `true`; hàm chính dùng cơ chế chờ của Temporal để tạm dừng cho đến khi điều kiện được đáp ứng.

123. **Now, there is no need to check repeatedly with code, because Temporal can organize its re-execution as soon as this new information arrives.**  
   Ta không cần viết code kiểm tra lặp đi lặp lại, vì Temporal có thể sắp xếp cho workflow chạy tiếp ngay khi có thông tin mới.

124. **That's really great.**  
   Điều này rất hữu ích.

125. **In this way, while the package is in transit, the workflow remains open, but does not occupy any dedicated worker or thread.**  
   Trong lúc kiện hàng đang được vận chuyển, workflow vẫn mở nhưng không chiếm riêng một worker hay thread nào.

126. **The worker can process other orders.**  
   Worker có thể xử lý những đơn hàng khác.

127. **It may not be the same worker, but he will eventually take over once the signal is received.**  
   Khi signal đến, một worker sẽ tiếp tục xử lý; không nhất thiết là worker ban đầu.

128. **A few days later, the carrier calls our webhook.**  
   Vài ngày sau, đơn vị vận chuyển gọi webhook của chúng ta.

129. **Our back-end uses order information to identify the appropriate workflow and send it the delivery signal.**  
   Backend dùng thông tin đơn hàng để xác định workflow tương ứng và gửi signal báo đã giao hàng.

130. **Temporal records the message in its history and schedules the workflow processing, then the manager sets the "delivered" variable to true, allowing the main function to resume after the wait.**  
   Temporal ghi message vào lịch sử và lên lịch xử lý workflow. Sau đó, handler đặt biến `delivered` thành `true`, cho phép hàm chính tiếp tục sau điểm chờ.

131. **Since the signal is stored in our history, it can also be replayed.**  
   Vì signal được lưu trong lịch sử, nó cũng có thể được replay.

132. **Thus, if another worker needs to rebuild this workflow, the processing of the recorded signal restores the delivery state.**  
   Nếu worker khác cần tái dựng workflow này, việc xử lý lại signal đã lưu sẽ khôi phục trạng thái giao hàng.

133. **We did not lose the notification simply because the original worker is no longer there.**  
   Thông báo không bị mất chỉ vì worker ban đầu không còn.

## 10. Durable timer: chờ ba ngày trước khi gửi email

134. **Okay, now we know the package has arrived, but we want to give the customer, say, three days to try the product before asking for feedback, right?**  
   Giờ ta biết kiện hàng đã đến, nhưng muốn cho khách khoảng ba ngày dùng thử sản phẩm trước khi hỏi ý kiến phản hồi.

135. **Give him time to see if he likes it.**  
   Hãy để họ có thời gian xem có thích sản phẩm không.

136. **This time, we wait for a known duration.**  
   Lần này, ta chờ trong một khoảng thời gian xác định.

137. **Our workflow can therefore use Temporal's "sleep" function.**  
   Workflow có thể dùng hàm `sleep` của Temporal.

138. **Nothing could be simpler.**  
   Rất đơn giản.

139. **This looks like a classic "sleep" in our code, but it creates a persistent timer in the Temporal service.**  
   Nó trông giống một lời gọi `sleep` thông thường trong code, nhưng thực chất tạo một timer được lưu bền vững trong Temporal service.

140. **Temporal records the timer's expiration date, and our workflow can stop its execution until that precise moment to continue.**  
   Temporal ghi thời điểm timer hết hạn; workflow có thể tạm ngừng thực thi cho đến đúng thời điểm đó rồi tiếp tục.

141. **Just as with waiting for delivery, we do not need workers to remain inactive for 3 days.**  
   Giống như lúc chờ giao hàng, ta không cần để worker ngồi chờ suốt 3 ngày.

142. **When the deadline arrives, Temporal records the timer triggering, then schedules the workflow re-execution.**  
   Khi đến hạn, Temporal ghi nhận event timer được kích hoạt rồi lên lịch cho workflow chạy lại.

143. **Our function can then continue after the break and schedule the activity, which will then send the notification email.**  
   Hàm có thể tiếp tục sau điểm chờ và lên lịch activity gửi email thông báo.

144. **Once completed, the order workflow is closed.**  
   Sau khi hoàn tất, workflow của đơn hàng được đóng lại.

145. **Very important point: the timer state is also stored permanently, so it survives restarts.**  
   Điểm rất quan trọng là trạng thái timer cũng được lưu bền vững, nên vẫn còn sau khi khởi động lại.

146. **If the Temporal service is unavailable at the due date, the email may be delayed, but the timer can be retrieved when the service returns.**  
   Nếu Temporal service không hoạt động vào lúc đến hạn, email có thể bị gửi muộn, nhưng timer vẫn có thể được khôi phục khi service hoạt động trở lại.

147. **And if we restart the workflow after the timer has started, the history tells us that the wait is already over.**  
   Nếu workflow chạy lại sau khi timer đã kích hoạt, lịch sử cho biết thời gian chờ đã kết thúc. [Nguồn dùng “timer has started”; theo ngữ cảnh các câu liền trước và sau, đoạn này đang nói đến timer đã kích hoạt khi đến hạn.]

148. **We would not end up triggering another 3-day delay.**  
   Ta sẽ không vô tình bắt đầu thêm một khoảng chờ 3 ngày nữa.

## 11. Task queue và cách phân chia worker

149. **Very well, we have seen Temporal organize the execution of code into several stages of this process.**  
   Như vậy, ta đã thấy Temporal điều phối việc thực thi code qua nhiều giai đoạn của quy trình này.

150. **But before we specifically address the use of Temporal in maintenance, let's see how this work reaches the worker.**  
   Nhưng trước khi nói cụ thể về việc dùng Temporal trong phỏng vấn, hãy xem công việc được chuyển đến worker thế nào. [Nguồn dùng “maintenance”; ngữ cảnh đang nói về phỏng vấn system design.]

151. **To look under the hood, Temporal uses task queues.**  
   Bên trong, Temporal sử dụng task queue.

152. **Our workers are interrogating these queues to find work.**  
   Worker poll các queue này để tìm việc.

153. **We give a name to a queue and configure the workers to listen to it.**  
   Ta đặt tên cho queue và cấu hình worker lắng nghe queue đó.

154. **When a task is available, a worker retrieves it and executes the corresponding code.**  
   Khi có task, một worker lấy task và chạy phần code tương ứng.

155. **The distinction between workflows and activities also appears here.**  
   Sự khác nhau giữa workflow và activity cũng xuất hiện ở đây.

156. **A workflow task requires the worker to execute the workflow code to determine the next steps.**  
   Workflow task yêu cầu worker chạy code workflow để xác định các bước tiếp theo.

157. **In our order example, this means deciding that it is time to invoice the customer and requesting the payment activity.**  
   Trong ví dụ đơn hàng, đó là quyết định đã đến lúc thu tiền khách và yêu cầu chạy activity thanh toán.

158. **An activity task then requires a worker to actually perform this payment function and call the supplier.**  
   Sau đó, activity task yêu cầu worker thực sự chạy hàm thanh toán và gọi nhà cung cấp.

159. **The worker simply executes the workflow until it reaches a waiting point, such as the end of the payment activity.**  
   Worker chỉ chạy workflow cho đến khi gặp điểm cần chờ, chẳng hạn chờ activity thanh toán hoàn tất.

160. **He is then free to deal with other tasks.**  
   Sau đó, worker được giải phóng để xử lý task khác.

161. **When the payment result arrives, Temporal schedules a new workflow task so that the order can continue.**  
   Khi có kết quả thanh toán, Temporal lên lịch một workflow task mới để đơn hàng tiếp tục được xử lý.

162. **For small applications, the same group of workers, the same pool of workers, can handle both types of tasks.**  
   Với ứng dụng nhỏ, cùng một nhóm worker, tức cùng một worker pool, có thể xử lý cả hai loại task.

163. **But if certain activities require specific resources, we can direct them to a separate queue with suitable workers.**  
   Nhưng nếu một số activity cần tài nguyên chuyên biệt, ta có thể chuyển chúng đến queue riêng với các worker phù hợp.

164. **For example, in a video processing workflow, it can coordinate an upload while the transcoding activity is running on another group of machines.**  
   Ví dụ, trong workflow xử lý video, workflow có thể điều phối việc upload, còn activity transcoding chạy trên một nhóm máy khác.

165. **Therefore, we can add transcoding workers without having to scale the rest of the system.**  
   Nhờ đó, ta thêm worker transcoding mà không phải scale phần còn lại của hệ thống.

## 12. Cache trạng thái và sticky execution

166. **There is another important thing to know under the hood: I admitted to simplifying things slightly earlier, the worker does not necessarily need to replay the entire history each time.**  
   Còn một chi tiết nội bộ quan trọng: trước đó tôi đã đơn giản hóa một chút; worker không nhất thiết phải replay toàn bộ lịch sử ở mọi lần xử lý.

167. **It can keep the workflow state in memory cache, and Temporal attempts to send the next task to that specific worker.**  
   Nó có thể cache trạng thái workflow trong memory, và Temporal cố gắng gửi task tiếp theo đến chính worker đó.

168. **This is called persistent execution, or "sticky execution".**  
   Nguồn gọi cơ chế này là “persistent execution”, hay “sticky execution”.

169. **Replaying is therefore the means of reconstructing the state when the cache is not available, for example after a failure or if the state has been deleted to free up memory.**  
   Replay là cách tái dựng trạng thái khi cache không còn, chẳng hạn sau sự cố hoặc khi trạng thái bị loại khỏi cache để giải phóng memory.

170. **But if there has been no failure and this worker still exists, we can continue to send it activities and it will be able to use its cached state.**  
   Nếu không có sự cố và worker này vẫn tồn tại, ta có thể tiếp tục gửi việc đến nó và tận dụng trạng thái đã cache. [Nguồn dùng “activities” ở đây; đoạn này đang nói chung về việc tiếp tục xử lý trên worker có cache.]

## 13. Cách đưa Temporal vào bài phỏng vấn system design

171. **All right.**  
   Được rồi.

172. **Take a deep breath.**  
   Hít thở một chút nhé.

173. **I know it was intense and that it was going quite fast.**  
   Tôi biết phần vừa rồi khá dày và diễn ra khá nhanh.

174. **You're probably wondering, "That's nice, Evan, but I have a systems design interview soon, so what do I need to know about Temporal?"**  
   Có lẽ bạn đang nghĩ: “Hay đấy, Evan, nhưng tôi sắp phỏng vấn system design, vậy cần biết gì về Temporal?”.

175. **Well, if you introduce Temporal when designing an application, you generally won't need to explain its inner workings in detail.**  
   Nếu đưa Temporal vào thiết kế ứng dụng, bạn thường không cần giải thích chi tiết cách nó hoạt động bên trong.

176. **But understanding how to recover work after a failure is a useful system design skill, and you might even be asked to design a workflow system like Temporal.**  
   Tuy nhiên, hiểu cách khôi phục công việc sau sự cố là một kỹ năng system design hữu ích; bạn thậm chí có thể được yêu cầu thiết kế một hệ thống workflow giống Temporal.

177. **I mean, it's a fairly common system design maintenance issue anyway.**  
   Đây cũng là một câu hỏi phỏng vấn system design khá phổ biến. [Nguồn viết “system design maintenance issue”; ngữ cảnh cho thấy đang nói đến câu hỏi phỏng vấn.]

178. **For most design questions involving multi-step workflows, I would start with the process you want to manage, then explain where coordination becomes complex.**  
   Với phần lớn bài thiết kế có workflow nhiều bước, tôi sẽ bắt đầu từ quy trình cần quản lý, rồi giải thích phần điều phối trở nên phức tạp ở đâu.

179. **Once these requirements are established, you might have a reason to introduce Temporal.**  
   Khi đã xác định các yêu cầu đó, bạn có cơ sở để đưa Temporal vào.

180. **You could say something like this.**  
   Bạn có thể trình bày như sau.

181. **I would represent each order with a workflow with activities for stock calls, payment, and shipping.**  
   Tôi sẽ biểu diễn mỗi đơn hàng bằng một workflow, với các activity cho việc gọi inventory service, thanh toán và giao hàng.

182. **Temporal would then be able to track progress, allowing us to resume after a worker fails.**  
   Temporal theo dõi tiến độ để ta có thể tiếp tục xử lý sau khi worker gặp sự cố.

183. **And when the carrier confirms delivery, our backend would send a signal to the order workflow.**  
   Khi đơn vị vận chuyển xác nhận đã giao hàng, backend gửi signal đến workflow của đơn hàng.

184. **That's it, at a global level.**  
   Ở mức tổng thể, chỉ cần như vậy.

185. **And from there, you can explain the details that matter to your design.**  
   Sau đó, bạn giải thích những chi tiết quan trọng đối với thiết kế.

186. **For payments, I would mention the idempotence key so that it is clear that we are dealing with duplicate risks.**  
   Với thanh toán, tôi sẽ nhắc đến idempotency key để thể hiện rõ rằng ta đã tính đến nguy cơ xử lý trùng lặp.

187. **If the interviewer asks what happens in the event of a permanent payment failure, we can show how our workflow releases the stock.**  
   Nếu người phỏng vấn hỏi về trường hợp thanh toán thất bại vĩnh viễn, ta có thể chỉ ra cách workflow nhả hàng đã giữ.

188. **These types of business decisions remain our responsibility, don't they?**  
   Những quyết định nghiệp vụ này vẫn là trách nhiệm của chúng ta.

189. **Temporal isn't going to do it all by himself for us.**  
   Temporal không tự làm hết thay ta.

190. **Furthermore, and just as importantly, you do not need to introduce Temporal for every background task.**  
   Một điểm cũng quan trọng không kém: bạn không cần dùng Temporal cho mọi background task.

191. **If we just need to resize an image, a queue and a worker are probably enough, right?**  
   Nếu chỉ cần thay đổi kích thước một ảnh, có lẽ một queue và một worker đã đủ.

192. **Temporal is excellent for complex, long-term workflows that often require waiting for something or strong coordination.**  
   Temporal rất phù hợp với workflow phức tạp, kéo dài, thường phải chờ đợi hoặc cần được điều phối chặt chẽ.

## 14. Tài liệu tham khảo và lời kết

193. **That's for Temporal in the context of a system design interview.**  
   Đó là những điều về Temporal trong bối cảnh phỏng vấn system design.

194. **I really hope you found this helpful.**  
   Tôi thực sự hy vọng nội dung này hữu ích.

195. **We have a full written analysis on hellointerview.com regarding Temporal if you want to delve deeper.**  
   Chúng tôi có bài phân tích đầy đủ về Temporal trên hellointerview.com nếu bạn muốn tìm hiểu sâu hơn.

196. **We also have a complete model for multi-step workflows, for which Temporal is, of course, just one solution among others.**  
   Chúng tôi cũng có tài liệu đầy đủ về mẫu thiết kế workflow nhiều bước; Temporal tất nhiên chỉ là một trong các giải pháp.

197. **Go and check that out too.**  
   Bạn hãy tham khảo cả phần đó.

198. **As always, good luck with your upcoming interviews and I look forward to seeing you very soon.**  
   Như mọi khi, chúc bạn may mắn trong những buổi phỏng vấn sắp tới và hẹn sớm gặp lại.

199. **Take care of yourself.**  
   Giữ gìn sức khỏe nhé.
