# Tài liệu các nút (Buttons)

## Mục lục
- [Tổng quan](#tổng-quan)
- [Các loại nút](#các-loại-nút)
- [Hướng dẫn sử dụng](#hướng-dẫn-sử-dụng)

---

## Tổng quan

Tài liệu này mô tả các nút (buttons) được sử dụng trong ứng dụng booking-film-aerie, bao gồm chức năng và cách sử dụng của từng nút.

---

## Các loại nút

### 1. Nút Primary (Chính)

**Mô tả:** Nút chính được sử dụng cho các hành động quan trọng nhất trên trang.

**Tác dụng:**
- Thực hiện hành động chính của trang/form
- Thu hút sự chú ý của người dùng
- Ví dụ: Đặt vé, Thanh toán, Đăng ký

**Giao diện:**
- Màu nền: Blue (#3B82F6)
- Màu chữ: Trắng
- Hiệu ứng hover: Màu xanh đậm hơn (#2563EB)
- Bo góc: 8px

**Code mẫu:**
```tsx
<button className="bg-blue-500 hover:bg-blue-600 text-white font-semibold py-3 px-6 rounded-lg transition duration-200">
  Đặt vé ngay
</button>
```

---

### 2. Nút Secondary (Phụ)

**Mô tả:** Nút phụ dùng cho các hành động thứ yếu.

**Tác dụng:**
- Hành động bổ sung, không quan trọng bằng nút chính
- Ví dụ: Hủy, Quay lại, Xem thêm

**Giao diện:**
- Màu nền: Xám nhạt (#E5E7EB)
- Màu chữ: Xám đậm (#374151)
- Hiệu ứng hover: Màu xám đậm hơn (#D1D5DB)
- Bo góc: 8px

**Code mẫu:**
```tsx
<button className="bg-gray-200 hover:bg-gray-300 text-gray-700 font-semibold py-3 px-6 rounded-lg transition duration-200">
  Hủy
</button>
```

---

### 3. Nút Success (Thành công)

**Mô tả:** Nút xác nhận hoặc hoàn tất hành động.

**Tác dụng:**
- Xác nhận đặt vé thành công
- Hoàn tất thanh toán
- Gửi form

**Giao diện:**
- Màu nền: Xanh lá (#10B981)
- Màu chữ: Trắng
- Hiệu ứng hover: Xanh lá đậm (#059669)
- Bo góc: 8px

**Code mẫu:**
```tsx
<button className="bg-green-500 hover:bg-green-600 text-white font-semibold py-3 px-6 rounded-lg transition duration-200">
  Xác nhận
</button>
```

---

### 4. Nút Danger (Nguy hiểm)

**Mô tả:** Nút cho các hành động nguy hiểm, cần thận trọng.

**Tác dụng:**
- Xóa dữ liệu
- Hủy đặt vé
- Đăng xuất

**Giao diện:**
- Màu nền: Đỏ (#EF4444)
- Màu chữ: Trắng
- Hiệu ứng hover: Đỏ đậm (#DC2626)
- Bo góc: 8px

**Code mẫu:**
```tsx
<button className="bg-red-500 hover:bg-red-600 text-white font-semibold py-3 px-6 rounded-lg transition duration-200">
  Xóa
</button>
```

---

### 5. Nút Outline (Viền)

**Mô tả:** Nút chỉ có viền, không có màu nền.

**Tác dụng:**
- Hành động ít quan trọng
- Tiết kiệm không gian trực quan
- Ví dụ: Xem chi tiết, Tìm hiểu thêm

**Giao diện:**
- Viền: Blue (#3B82F6)
- Màu chữ: Blue (#3B82F6)
- Hiệu ứng hover: Nền xanh nhạt, chữ trắng
- Bo góc: 8px

**Code mẫu:**
```tsx
<button className="border-2 border-blue-500 text-blue-500 hover:bg-blue-500 hover:text-white font-semibold py-3 px-6 rounded-lg transition duration-200">
  Xem chi tiết
</button>
```

---

### 6. Nút Icon

**Mô tả:** Nút chỉ có biểu tượng, không có text.

**Tác dụng:**
- Tiết kiệm không gian
- Hành động nhanh
- Ví dụ: Like, Share, Menu

**Giao diện:**
- Hình vuông hoặc tròn
- Kích thước: 40x40px
- Hiệu ứng hover: Thay đổi màu nền

**Code mẫu:**
```tsx
<button className="w-10 h-10 rounded-full hover:bg-gray-100 flex items-center justify-center transition duration-200">
  <svg>...</svg>
</button>
```

---

### 7. Nút Disabled (Vô hiệu hóa)

**Mô tả:** Nút không thể click được.

**Tác dụng:**
- Ngăn người dùng thực hiện hành động khi điều kiện chưa đủ
- Ví dụ: Thanh toán khi chưa chọn ghế

**Giao diện:**
- Màu xám nhạt
- Opacity: 50%
- Không có hiệu ứng hover
- Cursor: not-allowed

**Code mẫu:**
```tsx
<button
  disabled
  className="bg-gray-300 text-gray-500 font-semibold py-3 px-6 rounded-lg cursor-not-allowed opacity-50"
>
  Đặt vé
</button>
```

---

## Hướng dẫn sử dụng

### Khi nào dùng nút nào?

1. **Primary Button:** Dùng cho 1 hành động chính trên mỗi trang/màn hình
2. **Secondary Button:** Dùng cho hành động phụ, đi kèm với Primary
3. **Success Button:** Dùng khi xác nhận hành động thành công
4. **Danger Button:** Dùng cho hành động xóa, hủy quan trọng
5. **Outline Button:** Dùng khi muốn nhẹ nhàng hơn, ít nổi bật
6. **Icon Button:** Dùng khi không gian hạn chế hoặc hành động rõ ràng
7. **Disabled Button:** Tự động áp dụng khi điều kiện không đủ

### Quy tắc chung

- Tối đa 1 Primary Button trên 1 màn hình
- Text nút phải rõ ràng, mô tả hành động (động từ + danh từ)
- Kích thước phù hợp với thiết bị (mobile/desktop)
- Luôn có hiệu ứng transition mượt mà
- Disabled state phải rõ ràng, dễ nhận biết

---

## Ví dụ thực tế

### Trang đặt vé phim

```tsx
// Nút chọn ghế
<button className="border-2 border-blue-500 text-blue-500 hover:bg-blue-500 hover:text-white font-semibold py-2 px-4 rounded-lg transition duration-200">
  Chọn ghế
</button>

// Nút tiếp tục
<button className="bg-blue-500 hover:bg-blue-600 text-white font-semibold py-3 px-8 rounded-lg transition duration-200">
  Tiếp tục
</button>

// Nút hủy
<button className="bg-gray-200 hover:bg-gray-300 text-gray-700 font-semibold py-3 px-8 rounded-lg transition duration-200">
  Quay lại
</button>
```

### Trang thanh toán

```tsx
// Nút xác nhận thanh toán
<button className="bg-green-500 hover:bg-green-600 text-white font-semibold py-3 px-8 rounded-lg transition duration-200">
  Xác nhận thanh toán
</button>

// Nút hủy đặt vé
<button className="bg-red-500 hover:bg-red-600 text-white font-semibold py-3 px-8 rounded-lg transition duration-200">
  Hủy đặt vé
</button>
```

---

**Cập nhật lần cuối:** 2025-11-30
