Phần 1 — Phân tích logic
1. Vì sao Line Coverage cao nhưng vẫn có nhiều bug logic?

Một dự án có thể đạt 90% Line Coverage nhưng vẫn còn nhiều lỗi logic vì Line Coverage chỉ đo xem dòng code có được chạy qua hay không, chứ không kiểm tra xem mọi luồng xử lý có được kiểm thử đầy đủ hay không.

Nói cách khác, nếu một dòng code có chứa điều kiện if, chỉ cần test chạy qua dòng đó một lần thì Line Coverage có thể tính là dòng đó đã được cover. Nhưng điều đó không có nghĩa là cả hai trường hợp true và false của điều kiện đã được kiểm thử.

Ví dụ:

if (orderAmount >= 500000) {
discount = 50000;
}

Nếu test chỉ kiểm tra đơn hàng 600000, thì dòng if được chạy qua. Line Coverage có thể tính là đã cover dòng này. Nhưng test chưa kiểm tra trường hợp đơn hàng dưới 500000, ví dụ 400000. Nếu logic ở nhánh không được giảm giá có lỗi, Line Coverage không thể phát hiện.

Đây là lý do vì sao dự án có thể có Line Coverage cao nhưng vẫn gặp bug trong staging. Bộ test có thể đã chạy qua nhiều dòng code, nhưng chưa kiểm tra đủ các nhánh nghiệp vụ quan trọng như:

Đơn hàng hợp lệ / không hợp lệ
Thanh toán thành công / thất bại
Sản phẩm còn hàng / hết hàng
Mã giảm giá hợp lệ / hết hạn / sai điều kiện
Khách hàng thường / khách hàng VIP
Có phí vận chuyển / miễn phí vận chuyển

Với hệ thống Quản lý Đơn hàng, bug logic thường nằm ở các điều kiện rẽ nhánh. Ví dụ:

Nếu đơn hàng trên 500.000 thì miễn phí ship
Nếu tồn kho không đủ thì không cho đặt hàng
Nếu trạng thái đơn hàng là CANCELLED thì không cho thanh toán
Nếu mã giảm giá hết hạn thì không được áp dụng

Nếu chỉ nhìn Line Coverage, nhóm phát triển có thể tưởng rằng code đã được kiểm thử tốt. Nhưng thực tế, nhiều nhánh lỗi hoặc giá trị biên chưa từng được test.

2. Phân biệt Line Coverage và Branch Coverage
   Line Coverage là gì?

Line Coverage đo tỷ lệ dòng code đã được thực thi khi chạy test.

Công thức đơn giản:

Line Coverage = Số dòng đã chạy / Tổng số dòng có thể chạy

Ví dụ:

public int calculateDiscount(int amount) {
int discount = 0;

    if (amount >= 500000) {
        discount = 50000;
    }

    return discount;
}

Nếu test gọi:

calculateDiscount(600000);

thì các dòng trong method đều có thể được chạy. Line Coverage có thể rất cao.

Tuy nhiên, test này chỉ kiểm tra đơn hàng đủ điều kiện giảm giá. Nó chưa kiểm tra trường hợp:

calculateDiscount(400000);

Tức là chưa kiểm tra nhánh không được giảm giá.

Branch Coverage là gì?

Branch Coverage đo xem các nhánh logic có được kiểm thử đầy đủ hay không.

Với mỗi câu lệnh điều kiện như:

if (condition) {
// true branch
} else {
// false branch
}

Branch Coverage quan tâm rằng cả hai nhánh sau đều phải được test:

condition = true
condition = false

Với switch, Branch Coverage kiểm tra từng case.

Với try-catch, Branch Coverage quan tâm cả luồng thành công và luồng lỗi.

Với vòng lặp, Branch Coverage có thể giúp nhận ra test đã kiểm tra trường hợp vòng lặp chạy 0 lần, 1 lần, hoặc nhiều lần hay chưa.

3. Vì sao Branch Coverage quan trọng hơn trong việc tìm lỗi logic?

Line Coverage trả lời câu hỏi:

Dòng code này đã được chạy chưa?

Branch Coverage trả lời câu hỏi quan trọng hơn:

Các quyết định logic trong code đã được kiểm tra đủ các hướng chưa?

Trong hệ thống Quản lý Đơn hàng, lỗi nghiêm trọng thường không xuất hiện vì một dòng code chưa chạy, mà vì một nhánh logic chưa được kiểm thử.

Ví dụ:

if (stockQuantity >= orderQuantity) {
createOrder();
} else {
throw new OutOfStockException();
}

Nếu test chỉ kiểm tra trường hợp còn hàng, Line Coverage có thể vẫn cao. Nhưng nhánh hết hàng chưa được test. Khi lên staging, người dùng đặt số lượng vượt tồn kho thì hệ thống có thể xử lý sai.

Branch Coverage giúp phát hiện các lỗ hổng như:

Chưa test đơn hàng hết hàng
Chưa test mã giảm giá sai
Chưa test thanh toán thất bại
Chưa test đơn hàng bị hủy
Chưa test trạng thái đơn hàng không hợp lệ
Chưa test giá trị biên như 0, 1, 499999, 500000

Vì vậy, trong một hệ thống có nhiều nghiệp vụ rẽ nhánh, Branch Coverage thường phản ánh chất lượng test tốt hơn Line Coverage.

Tuy nhiên, Branch Coverage cũng không phải là tất cả. Một dự án tốt nên kết hợp:

Line Coverage
Branch Coverage
Condition Coverage
Mutation Testing
Kiểm thử giá trị biên
Kiểm thử nghiệp vụ happy path và unhappy path

Nhưng nếu phải chọn một chỉ số quan trọng hơn để phát hiện bug logic, Branch Coverage thường hữu ích hơn Line Coverage.

4. Ví dụ 1 — Line Coverage cao nhưng thiếu nhánh kiểm tra mã giảm giá
   Mã nguồn ví dụ
   public int calculateFinalAmount(int orderAmount, boolean couponValid) {
   int finalAmount = orderAmount;

   if (couponValid) {
   finalAmount = orderAmount - 50000;
   }

   return finalAmount;
   }
   Test hiện tại
   @Test
   void calculateFinalAmount_validCoupon_success() {
   int result = calculateFinalAmount(300000, true);

   assertThat(result).isEqualTo(250000);
   }
   Phân tích Line Coverage

Test trên chạy qua các dòng:

int finalAmount = orderAmount;
if (couponValid) {
finalAmount = orderAmount - 50000;
}
return finalAmount;

Vì couponValid = true, toàn bộ dòng code chính đều được thực thi. Line Coverage có thể rất cao, thậm chí gần 100% cho method này.

Nhưng bộ test chưa kiểm tra trường hợp:

couponValid = false

Tức là chưa kiểm tra khi mã giảm giá không hợp lệ.

Bug logic có thể bị bỏ sót

Giả sử developer sửa code sai thành:

public int calculateFinalAmount(int orderAmount, boolean couponValid) {
int finalAmount = orderAmount;

    if (couponValid) {
        finalAmount = orderAmount - 50000;
    } else {
        finalAmount = orderAmount - 10000;
    }

    return finalAmount;
}

Với nghiệp vụ đúng, mã giảm giá không hợp lệ thì không được giảm tiền. Nhưng code sai lại giảm 10.000.

Nếu test chỉ có couponValid = true, lỗi này sẽ không bị phát hiện.

Branch Coverage phát hiện thế nào?

Branch Coverage sẽ báo rằng điều kiện:

if (couponValid)

mới chỉ được kiểm tra nhánh true, chưa kiểm tra nhánh false.

Cần bổ sung test:

@Test
void calculateFinalAmount_invalidCoupon_noDiscount() {
int result = calculateFinalAmount(300000, false);

    assertThat(result).isEqualTo(300000);
}

Sau khi thêm test này, cả hai nhánh của if đều được kiểm thử.

5. Ví dụ 2 — Line Coverage cao nhưng thiếu kiểm thử giá trị biên phí vận chuyển
   Mã nguồn ví dụ
   public int calculateShippingFee(int distanceKm) {
   int fee = 0;

   if (distanceKm >= 10) {
   fee = distanceKm * 5000;
   }

   return fee;
   }

Nghiệp vụ giả định:

Dưới 10km: miễn phí vận chuyển
Từ 10km trở lên: 5.000 VND/km
Test hiện tại
@Test
void calculateShippingFee_distanceGreaterThanTen_success() {
int fee = calculateShippingFee(20);

    assertThat(fee).isEqualTo(100000);
}
Phân tích Line Coverage

Test với distanceKm = 20 sẽ chạy qua:

int fee = 0;
if (distanceKm >= 10) {
fee = distanceKm * 5000;
}
return fee;

Nhìn vào Line Coverage, method này có thể đạt 100% vì tất cả dòng đều được thực thi.

Nhưng test chưa kiểm tra trường hợp:

distanceKm < 10

Ví dụ:

calculateShippingFee(5)
Bug logic có thể bị bỏ sót

Giả sử developer viết sai điều kiện:

public int calculateShippingFee(int distanceKm) {
int fee = 0;

    if (distanceKm > 10) {
        fee = distanceKm * 5000;
    }

    return fee;
}

Với code sai này:

calculateShippingFee(10)

sẽ trả về 0, trong khi đúng phải là:

10 * 5.000 = 50.000

Test với 20km vẫn pass. Line Coverage vẫn có thể cao. Nhưng lỗi tại giá trị biên 10km không bị phát hiện.

Branch Coverage phát hiện thế nào?

Branch Coverage sẽ cho thấy điều kiện:

if (distanceKm >= 10)

cần được kiểm tra cả hai hướng:

true branch: distanceKm >= 10
false branch: distanceKm < 10

Ngoài ra, với logic nghiệp vụ có ngưỡng biên, cần bổ sung test cho các giá trị:

9km
10km
11km

Ví dụ test nên có:

@Test
void calculateShippingFee_distanceLessThanTen_freeShipping() {
int fee = calculateShippingFee(9);

    assertThat(fee).isEqualTo(0);
}

@Test
void calculateShippingFee_distanceExactlyTen_hasShippingFee() {
int fee = calculateShippingFee(10);

    assertThat(fee).isEqualTo(50000);
}

Nhờ đó, test không chỉ chạy qua dòng code, mà còn kiểm tra đúng các hướng logic và giá trị biên.

6. Ví dụ 3 — Line Coverage cao nhưng bỏ sót nhánh xử lý ngoại lệ

Có thể dùng thêm ví dụ với try-catch, vì trong hệ thống đơn hàng thường có lỗi thanh toán, lỗi kết nối kho, lỗi gateway ngân hàng.

Mã nguồn ví dụ
public String processPayment(Order order) {
try {
paymentGateway.pay(order.getTotalAmount());
return "PAID";
} catch (PaymentException exception) {
return "PAYMENT_FAILED";
}
}
Test hiện tại
@Test
void processPayment_success() {
when(paymentGateway.pay(100000)).thenReturn(true);

    String result = processPayment(order);

    assertThat(result).isEqualTo("PAID");
}
Điểm thiếu sót

Test chỉ kiểm tra luồng thanh toán thành công. Nếu gateway ném PaymentException, nhánh catch chưa được kiểm thử.

Line Coverage có thể vẫn cao với các phần xử lý chính. Nhưng nếu nhánh lỗi có bug, ví dụ trả sai trạng thái:

return "PAID";

trong catch, test hiện tại không phát hiện được.

Branch Coverage sẽ yêu cầu kiểm tra thêm nhánh exception:

@Test
void processPayment_gatewayThrowsException_returnPaymentFailed() {
when(paymentGateway.pay(100000))
.thenThrow(new PaymentException("Gateway error"));

    String result = processPayment(order);

    assertThat(result).isEqualTo("PAYMENT_FAILED");
}
Kết luận

Line Coverage cao là một tín hiệu tốt, nhưng không đủ để kết luận bộ test chất lượng cao.

Một dự án có thể đạt 90% Line Coverage nhưng vẫn có nhiều bug logic vì:

Chỉ kiểm tra happy path
Không kiểm tra unhappy path
Không kiểm tra nhánh else
Không kiểm tra exception
Không kiểm tra giá trị biên
Không kiểm tra trạng thái dữ liệu đặc biệt
Không kiểm tra các luồng nghiệp vụ phức tạp

Trong bối cảnh hệ thống Quản lý Đơn hàng, QA không nên chỉ báo cáo Line Coverage. Cần theo dõi thêm Branch Coverage để đảm bảo các nhánh logic quan trọng đều được kiểm thử.

Định hướng cải thiện bộ test nên là:

Giữ Line Coverage ở mức hợp lý, ví dụ >= 80%
Tăng Branch Coverage cho các module nghiệp vụ quan trọng
Bổ sung test cho happy path và unhappy path
Bổ sung test cho giá trị biên
Bổ sung test cho exception path
Ưu tiên test các nghiệp vụ có rủi ro cao như thanh toán, tồn kho, giảm giá, hủy đơn

Với mục tiêu ít hơn 2 lỗi nghiêm trọng mỗi tháng trên staging, việc chỉ dựa vào Line Coverage là chưa đủ. Branch Coverage và kiểm thử nghiệp vụ theo kịch bản thực tế mới là yếu tố quan trọng giúp giảm bug logic lọt sang môi trường staging.