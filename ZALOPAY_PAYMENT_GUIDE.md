# 🚀 Hướng dẫn sử dụng tính năng thanh toán ZaloPay

## 📋 Tổng quan
Đã cập nhật hệ thống thanh toán từ MoMo sang ZaloPay với tính năng quét mã QR thời gian thực.

## ✨ Tính năng mới

### 🔄 Thay đổi từ MoMo sang ZaloPay
- ✅ Thay thế "Thanh toán qua Momo" thành "Thanh toán qua ZaloPay"
- ✅ Cập nhật tất cả giao diện người dùng và admin
- ✅ Cập nhật ChatBot với thông tin ZaloPay mới

### 📱 Tính năng quét mã QR
- ✅ **Mã QR động**: Tạo mã QR với thông tin thanh toán thời gian thực
- ✅ **Đếm ngược 15 phút**: Hiển thị thời gian còn lại
- ✅ **Progress bar**: Hiển thị tiến trình thời gian
- ✅ **Làm mới mã QR**: Tạo mã mới khi hết hạn
- ✅ **Thông tin chi tiết**: Hiển thị số tiền, mã đơn hàng, hướng dẫn

## 🎯 Cách sử dụng

### 👤 Cho người dùng
1. **Chọn sản phẩm** → Thêm vào giỏ hàng
2. **Điền thông tin** → Chọn "Thanh toán qua ZaloPay"
3. **Quét mã QR** → Mở ZaloPay → Quét mã
4. **Xác nhận thanh toán** → Nhấn "Đã thanh toán thành công"



### 👨‍💼 Cho admin
1. **Tạo đơn hàng** → Chọn "Thanh toán qua ZaloPay"
2. **Quản lý đơn hàng** → Xem trạng thái thanh toán

## 🔧 Cấu trúc code

### 📁 Files đã cập nhật
```
FE_Shop_Watch-React/src/
├── pages/user/Checkout.tsx          # Giao diện thanh toán user
├── pages/admin/OrderManager/CreateOrder.tsx  # Tạo đơn hàng admin
├── pages/admin/ImportBillManager/ImportBillManager.tsx  # Nhập hàng
├── components/ChatBot/ChatBot.tsx   # ChatBot với thông tin ZaloPay
├── components/Payment/QRCodePayment.tsx  # Component QR Code mới
└── components/ChatBot/ChatBot.css   # CSS cho ChatBot
```

### 🆕 Component mới: QRCodePayment
```typescript
interface QRCodePaymentProps {
  visible: boolean;
  onCancel: () => void;
  onSuccess: () => void;
  amount: number;
  orderId: string;
}
```

## 🎨 Giao diện

### 📱 Modal QR Code
- **Header**: Tiêu đề + Đếm ngược thời gian
- **Progress bar**: Hiển thị tiến trình 15 phút
- **QR Code**: Mã QR 200x200px ở giữa với border
- **Thông tin**: Số tiền, mã đơn hàng, thời gian
- **Hướng dẫn**: Cách sử dụng ZaloPay
- **Buttons**: Hủy, Làm mới, Đã thanh toán

### 🤖 ChatBot cập nhậtthanh
- **Câu hỏi mới**: "zalopay", "qr code"
- **Thông tin cập nhật**: Thay MoMo bằng ZaloPay
- **8 nút câu hỏi nhanh**: Layout 4x2

## ⚙️ Cấu hình

### 🔑 Dữ liệu QR Code (Test Dev)
```json
{
  "amount": 1500000,
  "orderId": "HuyWatch_1703123456789",
  "description": "Thanh toán đơn hàng HuyWatch - 21/12/2023",
  "merchantId": "HuyWatch_Store",
  "timestamp": "2023-12-21T10:30:00.000Z",
  "expiryTime": "2023-12-21T10:45:00.000Z"
}
```

### ⏰ Thời gian
- **Hiệu lực**: 15 phút (900 giây)
- **Đếm ngược**: Hiển thị mm:ss
- **Hết hạn**: Tự động làm mờ QR code

## 🚀 Tính năng nâng cao

### 🔄 Làm mới mã QR
- Khi hết hạn → Nút "Làm mới mã QR" được kích hoạt
- Tạo mã mới với thời gian 15 phút
- Reset progress bar và đếm ngược



### 📊 Progress Bar
- **Màu xanh**: Đang hoạt động
- **Màu đỏ**: Đã hết hạn
- **Tiến trình**: Từ 0% đến 100%

### 💬 ChatBot thông minh
- **Nhận diện từ khóa**: "zalopay", "qr code", "thanh toán"
- **Trả lời tự động**: Thông tin chi tiết về ZaloPay
- **Hướng dẫn**: Cách quét mã QR

## 🔒 Bảo mật

### 🛡️ Tính năng bảo mật
- **Mã QR động**: Thay đổi theo thời gian
- **Thời gian hạn chế**: 15 phút tự động hết hạn
- **Mã đơn hàng unique**: Tránh trùng lặp
- **Validation**: Kiểm tra dữ liệu đầu vào

## 📱 Responsive

### 📱 Mobile
- **Modal**: 450px width, centered
- **QR Code**: 200x200px
- **Buttons**: Touch-friendly
- **Text**: Readable trên mobile

### 💻 Desktop
- **Layout**: Tối ưu cho màn hình lớn
- **Hover effects**: Tương tác chuột
- **Keyboard**: Hỗ trợ phím tắt

## 🎯 Lưu ý quan trọng

### ⚠️ Test Development
- Đây là tính năng test dev
- QR code chưa kết nối thực tế với ZaloPay API
- Chỉ mô phỏng quy trình thanh toán

### 🧪 Công cụ Test ZaloPay
ZaloPay cung cấp các công cụ test tương tự Stripe:

#### 📱 **ZaloPay Sandbox Environment**
- **Sandbox API**: Môi trường test riêng biệt
- **Test Merchant ID**: ID merchant dành cho test
- **Test QR Codes**: QR codes không thực hiện giao dịch thật
- **Test Webhooks**: Webhook test để nhận callback

#### 🔧 **ZaloPay Developer Tools**
- **ZaloPay Developer Portal**: https://docs.zalopay.vn/
- **Sandbox Credentials**: Thông tin đăng nhập test
- **Test Cards**: Thẻ test để thanh toán
- **Test Accounts**: Tài khoản test

#### 📋 **Cách tích hợp Test Mode**
```javascript
// Ví dụ cấu hình test mode
const ZALOPAY_CONFIG = {
  isTestMode: process.env.NODE_ENV === 'development',
  merchantId: process.env.NODE_ENV === 'development' 
    ? 'TEST_MERCHANT_ID' 
    : 'PRODUCTION_MERCHANT_ID',
  apiUrl: process.env.NODE_ENV === 'development'
    ? 'https://sandbox.zalopay.vn/api'
    : 'https://api.zalopay.vn'
};
```

#### 🎯 **Test Flow**
1. **Đăng ký Developer Account** → ZaloPay Developer Portal
2. **Tạo Sandbox Project** → Lấy test credentials
3. **Tích hợp Test API** → Sử dụng sandbox endpoints
4. **Test QR Code Generation** → Tạo QR codes test
5. **Test Payment Flow** → Mô phỏng thanh toán hoàn chỉnh

### 🔄 Tích hợp thực tế
- Cần kết nối ZaloPay API
- Cần merchant ID thực
- Cần xử lý webhook callback
- Cần validation thanh toán

## 🎉 Kết luận

Tính năng thanh toán ZaloPay đã được triển khai thành công với:
- ✅ Giao diện đẹp và thân thiện
- ✅ Trải nghiệm người dùng tốt
- ✅ Tính năng đầy đủ và ổn định
- ✅ Code sạch và dễ bảo trì
- ✅ Responsive trên mọi thiết bị

---

**HuyWatch Team** 🚀
*Cập nhật: 21/12/2023*
