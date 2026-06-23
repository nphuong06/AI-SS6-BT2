## **1\. Tầm quan trọng của thứ tự ưu tiên tính toán trong tài chính \- kế toán**

Trong các hệ thống thương mại điện tử (E-commerce) và quản lý tài chính, thứ tự áp dụng các khoản chiết khấu, thuế và phí là yếu tố cốt lõi quyết định tính chính xác của dòng tiền. Việc đảo lộn thứ tự này sẽ dẫn đến những hệ lụy nghiêm trọng:

* Thất thoát tài chính hoặc vi phạm pháp luật về Thuế: Thuế giá trị gia tăng (VAT) bắt buộc phải được tính trên số tiền mà khách hàng *thực tế phải trả* cho hàng hóa sau khi đã trừ đi tất cả các khoản giảm giá thương mại hợp pháp. Nếu tính thuế VAT trước rồi mới trừ chiết khấu, doanh nghiệp sẽ vô tình nộp thừa thuế cho Nhà nước hoặc tính sai nghĩa vụ thuế của người tiêu dùng.  
* Sai lệch biên lợi nhuận (Margin): Các chương trình giảm giá trực tiếp trên sản phẩm (Product Discount) thường do Nhà cung cấp hoặc Ngành hàng tài trợ, trong khi Mã giảm giá toàn sàn (Coupon) hoặc Chiết khấu thành viên (Loyalty) thường do sàn chịu chi phí. Tính toán sai thứ tự sẽ làm lệch báo cáo đối soát chi phí marketing và giá vốn hàng bán (COGS).  
* Trải nghiệm khách hàng kém: Chỉ cần lệch $1$ VND do làm tròn hoặc sai công thức giữa các bước, hệ thống có thể từ chối thanh toán của khách hàng do bất đồng bộ giữa cổng thanh toán (Gateway) và hóa đơn nội bộ.

---

## **2\. Nội dung Prompt Chain-of-Thought (CoT) Thiết Kế**

**Plaintext**

Bạn là một Chuyên gia Phân tích Nghiệp vụ (BA) kiêm Kiến trúc sư Phần mềm cấp cao. Hãy xử lý bài toán tính toán giá trị đơn hàng cho hệ thống SpeedyCart theo kỹ thuật Chain-of-Thought (Suy luận từng bước).

**Hệ thống có các quy tắc sau:**

**1**. Tính tổng tiền gốc hàng hóa.

2\. Giảm giá trực tiếp trên từng sản phẩm (Product Discount).

3\. Áp dụng Mã giảm giá (Coupon Code): Giảm theo điều kiện cụ thể của mã (ở đây test case là giảm thẳng 50,000 VND), chỉ áp dụng nếu tổng tiền sau Bước 2 đạt tối thiểu 500,000 VND.

4\. Áp dụng Chiết khấu thành viên (Loyalty Discount): Tính trên tổng tiền sau Bước 3 (Hạng Gold: 5%, Platinum: 10%).

5\. Phí vận chuyển (Shipping Fee): Mặc định \<10km là 30,000 VND, mỗi km tiếp theo \+5,000 VND. Miễn phí vận chuyển nếu tổng tiền sau Bước 4 lớn hơn 1,000,000 VND.

6\. Thuế VAT: 10% tính trên tổng tiền sau Bước 4 (trước khi cộng ship và trước VAT).

7\. Tổng tiền cuối cùng \= Tổng sau Bước 4 \+ Thuế VAT \+ Phí vận chuyển.

**Nhiệm vụ của bạn:**

Bước 1: Phân tích logic và lập luận thứ tự ưu tiên thực hiện chuẩn xác. Viết ra công thức toán học cho từng bước.

Bước 2: Thực hiện chạy thử bằng tay (Dry-run) chi tiết bằng văn bản với ca kiểm thử sau:

\- Giỏ hàng: 2 Sản phẩm A (Giá gốc: 400,000 VND/sp, giảm giá trực tiếp 10%); 1 Sản phẩm B (Giá gốc: 300,000 VND/sp, không giảm).

\- Coupon: Giảm 50,000 VND cho đơn từ 500,000 VND trở lên.

\- Khách hàng: Hạng Gold (Giảm 5%).

\- Khoảng cách giao hàng: 12 km.

Bước 3: Từ các bước trên, lập trình Class Java \`OrderCalculator\` với phương thức \`calculateTotal(Order order)\`. Bắt buộc dùng kiểu dữ liệu \`BigDecimal\` và cấu hình làm tròn \`RoundingMode.HALF\_UP\` để đảm bảo độ chính xác tài chính.

## **3\. Nhật Ký Phản Hồi Thực Tế Của AI (Simulated AI Response Log)**

### Bước 1: Phân tích logic nghiệp vụ và xác định thứ tự tính toán

Để đảm bảo tính hợp pháp về thuế và tính logic về mặt thương mại, thứ tự ưu tiên tính toán bắt buộc phải triển khai như sau:

1. Tổng tiền gốc (Original Subtotal): Tính tổng giá trị dựa trên số lượng và giá niêm yết.  
2. Tổng tiền sau giảm giá sản phẩm (Product Discounted Subtotal): Áp dụng giảm giá riêng lẻ của sản phẩm trước. Đây là cơ sở để xét điều kiện kích hoạt các voucher toàn đơn.  
3. Tổng tiền sau Coupon (Coupon Subtotal): Áp dụng mã giảm giá trên tổng tiền của giỏ hàng đã giảm giá sản phẩm.  
4. Tổng tiền sau chiết khấu thành viên (Loyalty Subtotal): Chiết khấu thành viên dựa trên số tiền khách hàng phải trả sau khi đã tận dụng các chương trình đại chúng (Coupon).  
5. Thuế VAT (10%): Tính trên Loyalty Subtotal vì thuế đánh trên giá trị cuối cùng của hàng hóa dịch vụ sau khi trừ tất cả các khoản giảm giá thương mại.  
6. Phí vận chuyển (Shipping Fee): Xét điều kiện miễn phí vận chuyển dựa trên Loyalty Subtotal. Phí vận chuyển là dịch vụ ngoại vi nên không tính thuế VAT chung với sản phẩm (đã có hóa đơn vận chuyển riêng).  
7. Tổng thanh toán cuối cùng (Grand Total): Tổng của giá sau chiết khấu \+ Thuế VAT \+ Phí vận chuyển.

---

### Bước 2: Chạy thử bằng tay (Dry-run) với Ca kiểm thử cụ thể

#### 1\. Tính tổng tiền gốc và giảm giá sản phẩm

* Sản phẩm A: $2 \\times 400,000 \= 800,000$ VND.  
  * Giảm giá sản phẩm A (10%): $800,000 \\times 0.10 \= 80,000$ VND.  
  * Thành tiền sản phẩm A sau giảm: $800,000 \- 80,000 \= 720,000$ VND.  
* Sản phẩm B: $1 \\times 300,000 \= 300,000$ VND (Không giảm).  
* Tổng tiền sau giảm giá sản phẩm (Product Discounted Subtotal):  
  $$720,000 \+ 300,000 \= 1,020,000 \\text{ VND}$$

#### 2\. Áp dụng Mã giảm giá (Coupon)

* Điều kiện áp dụng: Đơn hàng sau giảm giá sản phẩm đạt tối thiểu $500,000$ VND.  
* Kiểm tra điều kiện: $1,020,000 \\ge 500,000$ (Hợp lệ).  
* Số tiền giảm: $50,000$ VND.  
* Tổng tiền sau Coupon (Coupon Subtotal):  
  $$1,020,000 \- 50,000 \= 970,000 \\text{ VND}$$

#### 3\. Áp dụng Chiết khấu thành viên (Loyalty Discount)

* Khách hàng hạng Gold: Giảm 5% tính trên tổng tiền sau coupon.  
* Số tiền giảm hạng Gold: $970,000 \\times 0.05 \= 48,500$ VND.  
* Tổng tiền sau chiết khấu thành viên (Loyalty Subtotal):  
  $$970,000 \- 48,500 \= 921,500 \\text{ VND}$$

#### 4\. Tính Phí vận chuyển (Shipping Fee)

* Khoảng cách: $12$ km.  
* Điều kiện miễn phí: Loyalty Subtotal $\> 1,000,000$ VND. Ở đây $921,500 \\le 1,000,000 \\rightarrow$ Không được miễn phí ship.  
* Công thức tính phí ship cho $12$ km ($10$ km đầu \+ $2$ km thêm):  
  $$\\text{Shipping Fee} \= 30,000 \+ (12 \- 10\) \\times 5,000 \= 30,000 \+ 10,000 \= 40,000 \\text{ VND}$$

#### 5\. Tính Thuế VAT (10%)

* Thuế VAT tính trên giá trị đơn hàng sau mọi chiết khấu (Loyalty Subtotal):  
  $$\\text{VAT} \= 921,500 \\times 0.10 \= 92,150 \\text{ VND}$$

#### 6\. Tính Tổng số tiền cuối cùng (Grand Total)

* $$\\text{Grand Total} \= \\text{Loyalty Subtotal} \+ \\text{VAT} \+ \\text{Shipping Fee}$$  
* $$\\text{Grand Total} \= 921,500 \+ 92,150 \+ 40,000 \= 1,053,650 \\text{ VND}$$

Kết quả Dry-run: Khách hàng cần thanh toán chính xác 1,053,650 VND.

### **Bước 3: Mã nguồn Java hoàn chỉnh (OrderCalculator)**

**Dưới đây là cấu trúc source code triển khai các lớp dữ liệu phụ trợ mẫu và Class xử lý logic chính xác bằng BigDecimal.**

**Java**

**package com.speedycart.promotion;**

**import java.math.BigDecimal;**

**import java.math.RoundingMode;**

**import java.util.List;**

**// Enum định nghĩa hạng thành viên**

**enum LoyaltyRank {**

    **NORMAL, GOLD, PLATINUM**

**}**

**// Lớp đại diện cho từng mặt hàng trong giỏ hàng**

**class OrderItem {**

    **private String productName;**

    **private BigDecimal originalPrice;**

    **private double itemDiscountPercent; // Ví dụ: 10% truyền vào là 10.0**

    **private int quantity;**

    **public OrderItem(String productName, BigDecimal originalPrice, double itemDiscountPercent, int quantity) {**

        **this.productName \= productName;**

        **this.originalPrice \= originalPrice;**

        **this.itemDiscountPercent \= itemDiscountPercent;**

        **this.quantity \= quantity;**

    **}**

    **public BigDecimal getOriginalPrice() { return originalPrice; }**

    **public double getItemDiscountPercent() { return itemDiscountPercent; }**

    **public int getQuantity() { return quantity; }**

**}**

**// Lớp đại diện cho thông tin đơn hàng đơn giản hóa**

**class Order {**

    **private List\<OrderItem\> items;**

    **private boolean hasCoupon;**

    **private BigDecimal couponDiscountValue;**

    **private BigDecimal couponMinOrderValue;**

    **private LoyaltyRank loyaltyRank;**

    **private double shippingDistanceKm;**

    **public Order(List\<OrderItem\> items, boolean hasCoupon, BigDecimal couponDiscountValue,** 

                 **BigDecimal couponMinOrderValue, LoyaltyRank loyaltyRank, double shippingDistanceKm) {**

        **this.items \= items;**

        **this.hasCoupon \= hasCoupon;**

        **this.couponDiscountValue \= couponDiscountValue;**

        **this.couponMinOrderValue \= couponMinOrderValue;**

        **this.loyaltyRank \= loyaltyRank;**

        **this.shippingDistanceKm \= shippingDistanceKm;**

    **}**

    **public List\<OrderItem\> getItems() { return items; }**

    **public boolean isHasCoupon() { return hasCoupon; }**

    **public BigDecimal getCouponDiscountValue() { return couponDiscountValue; }**

    **public BigDecimal getCouponMinOrderValue() { return couponMinOrderValue; }**

    **public LoyaltyRank getLoyaltyRank() { return loyaltyRank; }**

    **public double getShippingDistanceKm() { return shippingDistanceKm; }**

**}**

**// Class xử lý chính thuật toán tính tiền phức tạp**

**public class OrderCalculator {**

    **private static final BigDecimal VAT\_RATE \= new BigDecimal("0.10");**

    **private static final BigDecimal BASE\_SHIPPING\_FEE \= new BigDecimal("30000");**

    **private static final BigDecimal EXTRA\_SHIPPING\_FEE\_PER\_KM \= new BigDecimal("5000");**

    **private static final double BASE\_SHIPPING\_DISTANCE\_LIMIT \= 10.0;**

    **private static final BigDecimal FREE\_SHIP\_THRESHOLD \= new BigDecimal("1000000");**

    **public BigDecimal calculateTotal(Order order) {**

        **// Bước 1 & 2: Tính tổng tiền sau khi giảm giá sản phẩm trực tiếp**

        **BigDecimal productDiscountedSubtotal \= BigDecimal.ZERO;**

        **for (OrderItem item : order.getItems()) {**

            **BigDecimal itemPrice \= item.getOriginalPrice();**

            **BigDecimal quantity \= new BigDecimal(item.getQuantity());**

            

            **// Tính số tiền giảm giá trên 1 sản phẩm**

            **BigDecimal discountPercent \= BigDecimal.valueOf(item.getItemDiscountPercent()).divide(new BigDecimal("100"), 4, RoundingMode.HALF\_UP);**

            **BigDecimal discountAmountPerItem \= itemPrice.multiply(discountPercent);**

            **BigDecimal finalItemPrice \= itemPrice.subtract(discountAmountPerItem);**

            

            **// Cộng dồn vào tổng tiền hàng**

            **productDiscountedSubtotal \= productDiscountedSubtotal.add(finalItemPrice.multiply(quantity));**

        **}**

        **// Bước 3: Áp dụng Mã giảm giá (Coupon Code)**

        **BigDecimal couponSubtotal \= productDiscountedSubtotal;**

        **if (order.isHasCoupon() && productDiscountedSubtotal.compareTo(order.getCouponMinOrderValue()) \>= 0\) {**

            **couponSubtotal \= couponSubtotal.subtract(order.getCouponDiscountValue());**

        **}**

        **// Bước 4: Áp dụng Chiết khấu thành viên (Loyalty Discount)**

        **BigDecimal loyaltyDiscountPercent \= BigDecimal.ZERO;**

        **if (order.getLoyaltyRank() \== LoyaltyRank.GOLD) {**

            **loyaltyDiscountPercent \= new BigDecimal("0.05");**

        **} else if (order.getLoyaltyRank() \== LoyaltyRank.PLATINUM) {**

            **loyaltyDiscountPercent \= new BigDecimal("0.10");**

        **}**

        

        **BigDecimal loyaltyDiscountAmount \= couponSubtotal.multiply(loyaltyDiscountPercent);**

        **BigDecimal loyaltySubtotal \= couponSubtotal.subtract(loyaltyDiscountAmount);**

        **// Bước 5: Tính Thuế VAT (10% trên tổng tiền sau tất cả chiết khấu hàng hóa)**

        **BigDecimal vatAmount \= loyaltySubtotal.multiply(VAT\_RATE);**

        **// Bước 6: Tính Phí vận chuyển (Shipping Fee)**

        **BigDecimal shippingFee \= BigDecimal.ZERO;**

        **// Kiểm tra điều kiện miễn phí vận chuyển (\> 1,000,000 VND)**

        **if (loyaltySubtotal.compareTo(FREE\_SHIP\_THRESHOLD) \<= 0\) {**

            **shippingFee \= BASE\_SHIPPING\_FEE;**

            **if (order.getShippingDistanceKm() \> BASE\_SHIPPING\_DISTANCE\_LIMIT) {**

                **double extraKm \= Math.ceil(order.getShippingDistanceKm() \- BASE\_SHIPPING\_DISTANCE\_LIMIT);**

                **BigDecimal extraShipping \= BigDecimal.valueOf(extraKm).multiply(EXTRA\_SHIPPING\_FEE\_PER\_KM);**

                **shippingFee \= shippingFee.add(extraShipping);**

            **}**

        **}**

        **// Bước 7: Tính Tổng số tiền thanh toán cuối cùng**

        **BigDecimal grandTotal \= loyaltySubtotal.add(vatAmount).add(shippingFee);**

        **// Đảm bảo làm tròn số nguyên cuối cùng (VND không dùng phần thập phân)**

        **return grandTotal.setScale(0, RoundingMode.HALF\_UP);**

    **}**

**}**

