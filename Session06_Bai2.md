
# BÀI TẬP 2


# PHÂN TÍCH NGHIỆP VỤ VÀ THIẾT KẾ THUẬT TOÁN TÍNH TIỀN ĐƠN HÀNG SPEEDYCART

## 1. Bối cảnh

Khi khách hàng tiến hành thanh toán đơn hàng trên hệ thống SpeedyCart, hệ thống cần áp dụng nhiều loại khuyến mãi, chiết khấu, thuế và phí vận chuyển để xác định số tiền cuối cùng khách hàng phải thanh toán.

Do các quy tắc có sự phụ thuộc lẫn nhau nên thứ tự thực hiện đóng vai trò rất quan trọng. Nếu thực hiện sai thứ tự có thể dẫn đến:

- Tính sai giá trị đơn hàng.
- Tính sai thuế VAT.
- Thất thoát doanh thu.
- Gây tranh chấp với khách hàng.
- Vi phạm quy định kế toán và thuế.

---

# 2. Phân tích thứ tự thực hiện nghiệp vụ

## 2.1 Danh sách quy tắc

Hệ thống cần xử lý các quy tắc sau:

1. Tính tổng tiền gốc của giỏ hàng.
2. Áp dụng giảm giá sản phẩm (Product Discount).
3. Áp dụng Coupon.
4. Áp dụng Chiết khấu thành viên (Loyalty Discount).
5. Tính Phí vận chuyển.
6. Tính Thuế VAT.
7. Tính Tổng tiền cuối cùng.

---

## 2.2 Thứ tự thực hiện đúng

### Bước 1: Tính tổng tiền gốc

Tính tổng giá trị ban đầu của tất cả sản phẩm trong giỏ hàng.

```
Gross Subtotal
```

↓

### Bước 2: Áp dụng giảm giá sản phẩm

Giảm giá trực tiếp trên từng sản phẩm.

Ví dụ:

- Áo giá 400.000 VNĐ giảm 10%
- Giá thực tế còn 360.000 VNĐ

Kết quả:

```
After Product Discount
```

↓

### Bước 3: Áp dụng Coupon

Coupon chỉ được xét sau khi đã áp dụng giảm giá sản phẩm.

Điều kiện:

- Giá trị đơn hàng sau giảm giá sản phẩm phải ≥ 500.000 VNĐ.

Kết quả:

```
After Coupon
```

↓

### Bước 4: Áp dụng Chiết khấu thành viên

Tính trên số tiền còn lại sau Coupon.

| Hạng thành viên | Mức giảm |
|---------------|-----------|
| Gold | 5% |
| Platinum | 10% |

Kết quả:

```
After Loyalty Discount
```

↓

### Bước 5: Tính phí vận chuyển

Dựa trên tổng tiền sau tất cả chiết khấu.

Quy tắc:

- Đơn hàng > 1.000.000 VNĐ → Miễn phí vận chuyển.
- Ngược lại:
    - 10 km đầu: 30.000 VNĐ
    - Mỗi km tiếp theo: +5.000 VNĐ

Kết quả:

```
Shipping Fee
```

↓

### Bước 6: Tính VAT

VAT được tính trên giá trị đơn hàng sau khi đã áp dụng toàn bộ chiết khấu.

```
VAT = 10%
```

Kết quả:

```
VAT Amount
```

↓

### Bước 7: Tính tổng cuối cùng

```
Final Total
```

---

# 3. Công thức tính toán

## 3.1 Tổng tiền gốc

```
GrossSubtotal = Σ(UnitPrice × Quantity)
```

---

## 3.2 Giảm giá sản phẩm

```
ProductDiscount
    = Σ(LineAmount × ProductDiscountRate)
```

Trong đó:

```
LineAmount = UnitPrice × Quantity
```

---

## 3.3 Tổng tiền sau giảm giá sản phẩm

```
AfterProductDiscount
    = GrossSubtotal - ProductDiscount
```

---

## 3.4 Coupon

### Điều kiện

```
AfterProductDiscount >= 500.000
```

### Coupon phần trăm

```
CouponDiscount
    = min(
        AfterProductDiscount × 10%,
        100.000
      )
```

### Coupon cố định

```
CouponDiscount
    = FixedAmount
```

---

## 3.5 Tổng tiền sau Coupon

```
AfterCoupon
    = AfterProductDiscount - CouponDiscount
```

---

## 3.6 Chiết khấu thành viên

### Gold

```
LoyaltyDiscount
    = AfterCoupon × 5%
```

### Platinum

```
LoyaltyDiscount
    = AfterCoupon × 10%
```

---

## 3.7 Tổng tiền sau Loyalty Discount

```
AfterLoyalty
    = AfterCoupon - LoyaltyDiscount
```

---

## 3.8 Phí vận chuyển

### Miễn phí vận chuyển

```
If AfterLoyalty > 1.000.000
    ShippingFee = 0
```

### Có tính phí

```
ShippingFee
    = 30.000
      + max(0, DistanceKm - 10)
      × 5.000
```

---

## 3.9 Thuế VAT

```
VAT
    = AfterLoyalty × 10%
```

---

## 3.10 Tổng thanh toán cuối cùng

```
FinalTotal
    = AfterLoyalty
      + ShippingFee
      + VAT
```

---

# 4. Dry-Run bằng tay

## 4.1 Dữ liệu đầu vào

### Sản phẩm A

| Thuộc tính | Giá trị |
|------------|----------|
| Giá gốc | 400.000 |
| Số lượng | 2 |
| Giảm giá | 10% |

### Sản phẩm B

| Thuộc tính | Giá trị |
|------------|----------|
| Giá gốc | 300.000 |
| Số lượng | 1 |
| Giảm giá | 0% |

### Thông tin khách hàng

| Thuộc tính | Giá trị |
|------------|----------|
| Coupon | 50.000 |
| Hạng thành viên | Gold |
| Khoảng cách giao hàng | 12 km |

---

## Bước 1: Tính tổng tiền gốc

### Sản phẩm A

```
400.000 × 2
= 800.000
```

### Sản phẩm B

```
300.000 × 1
= 300.000
```

### Tổng

```
GrossSubtotal
= 800.000 + 300.000
= 1.100.000
```

---

## Bước 2: Giảm giá sản phẩm

### Sản phẩm A

```
800.000 × 10%
= 80.000
```

### Sản phẩm B

```
0
```

### Tổng giảm giá

```
ProductDiscount
= 80.000
```

### Sau giảm giá

```
AfterProductDiscount
= 1.100.000 - 80.000
= 1.020.000
```

---

## Bước 3: Áp dụng Coupon

Kiểm tra điều kiện:

```
1.020.000 >= 500.000
```

→ Đủ điều kiện.

Coupon:

```
50.000
```

Sau Coupon:

```
AfterCoupon
= 1.020.000 - 50.000
= 970.000
```

---

## Bước 4: Chiết khấu thành viên Gold

```
970.000 × 5%
= 48.500
```

Sau Loyalty:

```
AfterLoyalty
= 970.000 - 48.500
= 921.500
```

---

## Bước 5: Tính phí vận chuyển

Khoảng cách:

```
12 km
```

### 10 km đầu

```
30.000
```

### 2 km tiếp theo

```
2 × 5.000
= 10.000
```

### Tổng phí ship

```
ShippingFee
= 30.000 + 10.000
= 40.000
```

Kiểm tra miễn phí:

```
921.500 < 1.000.000
```

→ Không được miễn phí.

---

## Bước 6: Tính VAT

```
VAT
= 921.500 × 10%
= 92.150
```

---

## Bước 7: Tính tổng cuối cùng

```
FinalTotal
= 921.500
+ 40.000
+ 92.150
```

```
= 1.053.650
```

---

# 5. Kết quả Dry-Run

| Thành phần | Giá trị (VNĐ) |
|------------|--------------:|
| Tổng tiền gốc | 1.100.000 |
| Giảm giá sản phẩm | -80.000 |
| Sau giảm giá sản phẩm | 1.020.000 |
| Coupon | -50.000 |
| Sau Coupon | 970.000 |
| Loyalty Gold (5%) | -48.500 |
| Sau Loyalty | 921.500 |
| Shipping Fee | +40.000 |
| VAT (10%) | +92.150 |
| **TỔNG THANH TOÁN** | **1.053.650** |

---

# 6. Pseudocode thuật toán

```text
grossSubtotal = calculateGrossSubtotal()

productDiscount = calculateProductDiscount()

afterProductDiscount =
    grossSubtotal - productDiscount

couponDiscount =
    calculateCoupon(afterProductDiscount)

afterCoupon =
    afterProductDiscount - couponDiscount

loyaltyDiscount =
    calculateLoyalty(afterCoupon)

afterLoyalty =
    afterCoupon - loyaltyDiscount

shippingFee =
    calculateShipping(
        distanceKm,
        afterLoyalty
    )

vat =
    afterLoyalty * 10%

finalTotal =
    afterLoyalty
    + shippingFee
    + vat

return finalTotal
```

---

# 7. Kết luận

Thứ tự xử lý chính xác là:

```text
Tổng tiền gốc
    ↓
Giảm giá sản phẩm
    ↓
Coupon
    ↓
Chiết khấu thành viên
    ↓
Phí vận chuyển
    ↓
VAT
    ↓
Tổng thanh toán cuối cùng
```

Với dữ liệu kiểm thử đã cho:

```text
Tổng thanh toán cuối cùng
= 1.053.650 VNĐ
```

Thuật toán trên đảm bảo:

- Đúng quy tắc nghiệp vụ.
- Không tính sai thuế.
- Không thất thoát doanh thu.
- Dễ mở rộng thêm loại khuyến mãi mới.
- Phù hợp triển khai bằng Java BigDecimal trong môi trường Production.