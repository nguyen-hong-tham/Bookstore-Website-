# GoodBookClub - Nền Tảng Bán Sách Trực Tuyến

> Website bán sách trực tuyến hiện đại với giao diện responsive, hệ thống quản lý hoàn chỉnh cho admin và trải nghiệm mua sắm tuyệt vời cho người dùng.

![HTML5](https://img.shields.io/badge/HTML5-E34C26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![LocalStorage](https://img.shields.io/badge/LocalStorage-FFD700?style=flat&logoColor=white)

---

## Mục Lục

- [Tính Năng Chính](#tính-năng-chính)
- [Công Nghệ Sử Dụng](#công-nghệ-sử-dụng)
- [Cấu Trúc Dự Án](#cấu-trúc-dự-án)
- [Hướng Dẫn Sử Dụng](#hướng-dẫn-sử-dụng)
- [Hệ Thống Tài Khoản](#hệ-thống-tài-khoản)
- [Cấu Trúc Dữ Liệu](#cấu-trúc-dữ-liệu)
- [Tính Năng Chi Tiết](#tính-năng-chi-tiết)
- [Hướng Phát Triển](#hướng-phát-triển)
- [Người Phát Triển](#người-phát-triển)

---

## Tính Năng Chính

### Phía Người Dùng

#### Trang Chủ
- Hiển thị danh sách sản phẩm với phân trang
- Tìm kiếm theo tên sách
- Lọc nâng cao theo danh mục, khoảng giá, sắp xếp tăng/giảm
- Responsive menu categories

#### Giỏ Hàng
- Thêm/xóa sản phẩm
- Tăng/giảm số lượng
- Thêm ghi chú cho sản phẩm
- Tính toán tổng tiền tự động
- Lưu giỏ hàng theo từng user

#### Mua Hàng
- Xem chi tiết sản phẩm trong modal
- Mua ngay hoặc thêm vào giỏ
- Nhập thông tin giao hàng
- Chọn ngày nhận hàng (hôm nay, ngày mai, ngày kia)
- Tính phí vận chuyển (30.000 VND)
- Xác nhận đơn hàng

#### Tài Khoản Người Dùng
- Đăng ký tài khoản mới
- Đăng nhập bằng số điện thoại + mật khẩu
- Xem/chỉnh sửa thông tin cá nhân
- Thay đổi mật khẩu
- Xem lịch sử đơn hàng
- Quản lý địa chỉ giao hàng

#### Lịch Sử Đơn Hàng
- Xem danh sách đơn hàng đã mua
- Chi tiết sản phẩm trong đơn
- Thống kê giá, số lượng

### Phía Admin

#### Dashboard
- Thống kê số lượng khách hàng
- Thống kê số lượng sản phẩm
- Báo cáo doanh thu tổng hợp

#### Quản Lý Sản Phẩm
- Thêm sản phẩm mới
- Sửa thông tin sản phẩm (tiêu đề, giá, mô tả, danh mục)
- Xóa/khóa sản phẩm
- Tìm kiếm sản phẩm
- Lọc theo danh mục
- Phân trang

#### Quản Lý Khách Hàng
- Xem danh sách user
- Lọc theo tình trạng (hoạt động, bị khóa)
- Khóa/mở khóa tài khoản
- Tìm kiếm khách hàng
- Lọc theo ngày tham gia
- Tạo tài khoản mới

#### Quản Lý Đơn Hàng
- Xem danh sách đơn hàng
- Lọc theo trạng thái (chưa xử lý, đã xử lý)
- Tìm kiếm theo mã đơn/tên khách
- Cập nhật trạng thái đơn
- Xem chi tiết đơn hàng
- Lọc theo khoảng thời gian

#### Thống Kê
- Báo cáo bán hàng theo danh mục
- Sắp xếp tăng/giảm doanh thu
- Lọc theo ngày

---

## Công Nghệ Sử Dụng

### Frontend
| Công Nghệ | Mục Đích |
|-----------|---------|
| **HTML5** | Cấu trúc trang web semantic |
| **CSS3** | Styling, animation, grid/flexbox |
| **JavaScript (Vanilla)** | Logic, DOM manipulation, event handling |
| **Font Awesome 4.7 & 6.5** | Icon library |

### Lưu Trữ Dữ Liệu
| Công Nghệ | Mục Đích |
|-----------|---------|
| **LocalStorage** | Lưu trữ products, accounts, orders, currentuser |

### Không Sử Dụng
- Framework/Library (React, Vue, Angular)
- Build tools (Webpack, Vite)
- Backend API (Pure frontend)
- Database (Client-side storage only)

---

## Cấu Trúc Dự Án

```
bookstore-website/
│
├── index.html                    # Trang chủ & user pages
├── index.js                      # Logic trang chủ (1031 dòng)
├── admin.html                    # Trang admin panel (463 dòng)
├── admin.js                      # Logic admin (978 dòng)
│
├── data.js                       # Khởi tạo dữ liệu mẫu (742 dòng)
├── checkout.js                   # Logic thanh toán (349 dòng)
│
├── style.css                     # CSS trang chủ
├── admin.css                     # CSS admin
├── responsive.css                # Responsive cho trang chủ
├── admin-responsive.css           # Responsive cho admin
├── toast.css                     # Toast notification style
│
├── image/                        # Thư mục hình ảnh
│   ├── Logo.jpg
│   ├── 1.jpg - 20.jpg           # Ảnh sách
│   └── ...
│
├── test/                         # Thư mục test
│   ├── on.html
│   ├── on.scss
│   └── on.css
│
├── PROJECT_SUMMARY.md            # Tóm tắt dự án
└── README.md                     # File này
```

---

## Hướng Dẫn Sử Dụng

### Yêu Cầu
- Trình duyệt web hiện đại (Chrome, Firefox, Edge, Safari)
- JavaScript được bật
- Không cần cài đặt gì thêm

### Cách Chạy

#### 1. Download/Clone Project
```bash
git clone https://github.com/nguyen-hong-tham/bookstore-website.git
cd bookstore-website
```

#### 2. Mở Trang Chủ
- Double-click vào file `index.html`
- Hoặc chuột phải → Open with Browser

#### 3. Truy Cập Admin Panel
- Double-click vào file `admin.html`
- Hoặc sau khi đăng nhập admin, click "Quản lý cửa hàng"

#### 4. Dữ Liệu Mẫu
- Dữ liệu sẽ tự động khởi tạo lần đầu tiên
- Có sẵn 20 sách mẫu từ các danh mục

---

## Hệ Thống Tài Khoản

### Tài Khoản Admin Mẫu

| Loại | Giá Trị |
|------|--------|
| **Số điện thoại** | `0123456789` |
| **Mật khẩu** | `admin123` |
| **Loại tài khoản** | Admin (userType: 1) |

### Cách Tạo Tài Khoản User

1. Click **"Đăng ký"** tại trang chủ
2. Nhập thông tin:
   - Họ và tên (≥ 3 ký tự)
   - Số điện thoại (10 số)
   - Mật khẩu (≥ 6 ký tự)
   - Xác nhận mật khẩu
3. Check "Tôi đồng ý với các điều khoản"
4. Click "Đăng ký"

### Quy Tắc Validation

**Đăng Ký:**
- ✓ Họ và tên: 3-50 ký tự
- ✓ Số điện thoại: Chính xác 10 số
- ✓ Mật khẩu: Minimum 6 ký tự
- ✓ Xác nhận mật khẩu: Phải khớp
- ✓ Không cho phép số điện thoại trùng

**Đăng Nhập:**
- Số điện thoại: 10 số
- Mật khẩu: ≥ 6 ký tự
- Kiểm tra tài khoản bị khóa

---

## Cấu Trúc Dữ Liệu

### Sản Phẩm (Products)

```javascript
{
    id: number,              // ID sản phẩm (duy nhất)
    status: number,          // 1: bình thường, 0: đã xóa/khóa
    title: string,           // Tên sách
    img: string,             // Đường dẫn ảnh (image/[1-20].jpg)
    category: string,        // Danh mục: "Tiểu thuyết", "Self help", "Truyện ngắn", "Kinh dị"
    price: number,           // Giá (VND)
    desc: string             // Mô tả chi tiết
}

// Ví dụ
{
    id: 1,
    status: 1,
    title: "Bạch Dạ Hành",
    img: "image/1.jpg",
    category: "Tiểu thuyết",
    price: 150000,
    desc: "Kosuke, chủ một tiệm cầm đồ bị sát hại..."
}
```

### Người Dùng (Users/Accounts)

```javascript
{
    fullname: string,        // Họ và tên
    phone: string,           // Số điện thoại (ID duy nhất)
    password: string,        // Mật khẩu
    email: string,           // Email (tùy chọn)
    address: string,         // Địa chỉ giao hàng (tùy chọn)
    status: number,          // 1: hoạt động, 0: bị khóa
    join: Date,              // Ngày tạo tài khoản
    cart: Array,             // Giỏ hàng: [{id, soluong, note}, ...]
    userType: number         // 0: user thường, 1: admin
}

// Ví dụ
{
    fullname: "Nguyễn Hồng Thắm",
    phone: "0123456789",
    password: "password123",
    email: "user@example.com",
    address: "Hà Nội",
    status: 1,
    join: Date.now(),
    cart: [],
    userType: 0
}
```

### Đơn Hàng (Orders)

```javascript
{
    id: number,              // ID đơn hàng (tự sinh)
    userId: string,          // Số điện thoại user
    products: Array,         // [{id, title, price, soluong, note}, ...]
    tongtien: number,        // Tổng tiền (tính phí vận chuyển)
    phivanchuyen: number,    // Phí vận chuyển (30000 VND)
    ngaydat: Date,           // Ngày đặt hàng
    ngaynhan: Date,          // Ngày nhận hàng dự kiến
    trangthai: string,       // "Chưa xử lý" hoặc "Đã xử lý"
    diachi: string,          // Địa chỉ giao hàng
    ghichu: string           // Ghi chú thêm
}

// Ví dụ
{
    id: 1,
    userId: "0123456789",
    products: [
        {id: 1, title: "Bạch Dạ Hành", price: 150000, soluong: 2, note: "..."}
    ],
    tongtien: 330000,
    phivanchuyen: 30000,
    ngaydat: Date.now(),
    ngaynhan: Date(tomorrow),
    trangthai: "Chưa xử lý",
    diachi: "Hà Nội",
    ghichu: ""
}
```

### LocalStorage Keys

| Key | Kiểu | Mô Tả |
|-----|------|-------|
| `products` | Array | Danh sách tất cả sản phẩm |
| `accounts` | Array | Danh sách tất cả tài khoản |
| `currentuser` | Object | User đang đăng nhập |
| `order` | Array | Danh sách đơn hàng |

---

## Tính Năng Chi Tiết

### **A. Trang Chủ (index.html)**

#### 1. **Header**
```javascript
// Tìm kiếm sản phẩm
searchProducts()              // Tìm, lọc, sort sản phẩm

// Menu categories
showCategory(category)        // Lọc theo danh mục

// Authentication
kiemtradangnhap()            // Kiểm tra user đã login
checkAdmin()                  // Kiểm tra user là admin
```

#### 2. **Xem Sản Phẩm**
```javascript
// Chi tiết sản phẩm
detailProduct(id)            // Mở modal chi tiết

// Giỏ hàng
addCart(id)                  // Thêm sản phẩm vào giỏ
deleteCartItem(id, el)       // Xóa sản phẩm khỏi giỏ
openCart()                   // Mở modal giỏ hàng
showCart()                   // Render giỏ hàng

// Tính toán
getCartTotal()               // Tính tổng tiền giỏ
updateAmount()               // Update số lượng badge
```

#### 3. **Thanh Toán**
```javascript
// Thanh toán
thanhtoanpage(option, product)    // Render trang thanh toán
dathangngay()                      // Đặt hàng ngay
```

#### 4. **Tài Khoản**
```javascript
// User management
myAccount()                  // Xem thông tin tài khoản
userInfo()                   // Load thông tin user
changeInformation()          // Lưu thay đổi thông tin
orderHistory()               // Xem lịch sử đơn hàng
logOut()                     // Đăng xuất
```

#### 5. **Validation**
```javascript
emailIsValid(email)          // Kiểm tra email
// Plus: Validation form đăng ký/đăng nhập tích hợp sẵn
```

### **B. Admin Panel (admin.html)**

#### 1. **Dashboard**
```javascript
checkLogin()                 // Kiểm tra quyền admin
getAmoumtProduct()          // Lấy số sản phẩm
getAmoumtUser()             // Lấy số khách hàng
getMoney()                  // Tính tổng doanh thu
```

#### 2. **Quản Lý Sản Phẩm**
```javascript
showProduct()               // Hiển thị danh sách sản phẩm
addProduct()                // Thêm sản phẩm mới
editProduct(id)             // Sửa sản phẩm
deleteProduct(id)           // Xóa sản phẩm
searchProduct()             // Tìm kiếm sản phẩm
```

#### 3. **Quản Lý User**
```javascript
showUser()                  // Hiển thị danh sách user
lockUser(phone)             // Khóa/mở khóa user
deleteUser(phone)           // Xóa user
searchUser()                // Tìm kiếm user
```

#### 4. **Quản Lý Đơn Hàng**
```javascript
showOrder()                 // Hiển thị danh sách đơn
findOrder()                 // Tìm kiếm đơn hàng
updateOrderStatus(id)       // Cập nhật trạng thái
viewOrderDetail(id)         // Xem chi tiết đơn
```

#### 5. **Thống Kê**
```javascript
thongKe()                   // Báo cáo bán hàng
```

---

## Các Danh Mục Sản Phẩm

| Danh Mục | Số Sách | Ví Dụ |
|----------|---------|--------|
| Tiểu Thuyết | 5 | Bạch Dạ Hành, Núi Chuột Quét, Xứ Tuyết, Billy Summers, Bóng Ma Ký Ức |
| Self-Help | 3 | Atomic Habits, The 7 Habits of Highly Effective People, ... |
| Kinh Dị | 7 | Tên Sát Nhân Mercedes, If It Bleeds, Ring, IT, Carrie, ... |
| Truyện Ngắn | 5 | ... |

**Tổng cộng:** 20 sách mẫu

---

## Cách Dữ Liệu Được Lưu

### Khởi Tạo
```javascript
// data.js - Lần đầu mở website
function createProduct() {
    if (localStorage.getItem('products') == null) {
        // Tạo danh sách 20 sách
        localStorage.setItem('products', JSON.stringify(products));
    }
}
```

### Khi Thêm Sản Phẩm
```javascript
// Admin thêm sản phẩm
localStorage.setItem('products', JSON.stringify(updatedProducts));
```

### Khi Đăng Ký/Đăng Nhập
```javascript
// Lưu user hiện tại
localStorage.setItem('currentuser', JSON.stringify(user));

// Lưu danh sách tất cả users
localStorage.setItem('accounts', JSON.stringify(accounts));
```

### Khi Đặt Hàng
```javascript
// Lưu đơn hàng
localStorage.setItem('order', JSON.stringify(orders));
```

---

## Responsive Design

### Breakpoints
- Mobile: < 768px
- Tablet: 768px - 1024px
- Desktop: > 1024px

### Features
- Hamburger menu cho mobile
- Flexible grid/flexbox layout
- Touch-friendly buttons
- Readable font sizes
- Optimized images

---

## Tính Năng Chi Tiết

### **Technical Skills**

| Kỹ Năng | Ứng Dụng |
|---------|---------|
| **DOM Manipulation** | Tạo/xóa/cập nhật elements |
| **Event Handling** | Click, input, change events |
| **LocalStorage API** | Lưu trữ và lấy dữ liệu |
| **JSON** | Stringify/Parse objects |
| **Array Methods** | Filter, find, map, forEach, some |
| **String Methods** | includes, toLowerCase, split |
| **Date Object** | Tính toán ngày tháng |
| **Form Validation** | Regex, length checks |
| **CSS Grid/Flexbox** | Layout responsive |
| **CSS Animation** | Transitions, keyframes |
| **Modal/Popup** | Dynamic UI elements |
| **Search & Filter** | Real-time filtering |
| **Pagination** | Phân trang dữ liệu |
| **Currency Formatting** | Format số tiền VND |

### Soft Skills

- Phân tích yêu cầu - Hiểu rõ user stories
- UI/UX Thinking - Thiết kế user-friendly
- Testing - Kiểm tra các edge cases
- Code Organization - Cấu trúc code rõ ràng
- Problem Solving - Giải quyết vấn đề logic
- Time Management - Quản lý thời gian project
- Self-Learning - Tự học công nghệ mới

---

## Hướng Phát Triển

### Phase 1: Refactor & Architecture
- [ ] Tách code thành modules (ES6 import/export)
- [ ] Implement component-based structure
- [ ] Add routing system (History API / Hash routing)
- [ ] Centralize state management

### **Phase 2: Backend Integration**
- [ ] Setup Node.js + Express server
- [ ] Create RESTful API endpoints
- [ ] Implement authentication (JWT)
- [ ] Add real database (MongoDB/MySQL)

### **Phase 3: Enhanced Features**
- [ ] Payment gateway (VNPay, Momo)
- [ ] Email notifications
- [ ] Product reviews & ratings
- [ ] Wishlist functionality
- [ ] Advanced search filters
- [ ] Product recommendations

### Phase 4: DevOps & Optimization
- Setup CI/CD pipeline
- Docker containerization
- Performance optimization
- SEO optimization
- Progressive Web App (PWA)
- Analytics integration

### Phase 5: Scaling
- Multi-language support (i18n)
- Real-time notifications (WebSocket)
- Admin dashboard with charts
- Inventory management
- Discount & coupon system

---

## Troubleshooting

### Vấn Đề: Dữ liệu không hiển thị
```javascript
// Xóa old data và khởi tạo lại
localStorage.clear();
// Reload trang
location.reload();
```

### Vấn Đề: Không thể đăng nhập
- Kiểm tra số điện thoại đúng 10 số
- Mật khẩu phải ≥ 6 ký tự
- Kiểm tra tài khoản không bị khóa

### Vấn Đề: Giỏ hàng mất khi refresh
- Giỏ hàng được lưu trong `currentuser`
- Kiểm tra LocalStorage có bị disabled

### Xóa Toàn Bộ Dữ Liệu
```javascript
// Mở DevTools Console (F12)
localStorage.clear();
```

---

## Thống Kê Dự Án

| Metric | Giá Trị |
|--------|--------|
| **HTML Lines** | ~1,171 (index + admin) |
| **CSS Lines** | ~800+ (4 files) |
| **JavaScript Lines** | ~2,048+ (3 files) |
| **Total Size** | ~50 KB (uncompressed) |
| **Load Time** | < 1s (local) |
| **Browser Support** | All modern browsers |
| **Mobile Friendly** |  Yes |
| **Accessibility** | Partial |

---

## Learnings & Insights

### Điều Học Được
1. Xây dựng SPA không dùng framework
2. Quản lý state với LocalStorage
3. DOM manipulation hiệu quả
4. Responsive design patterns
5. Form validation & error handling
6. User experience best practices
7. Code organization & maintainability

### Thách Thức
1. File JS quá dài (1000+ lines) - cần refactor
2. Không có real-time data sync
3. Limited storage (~5-10MB)
4. No security validation (client-side only)
5. No data persistence across devices

### Giải Pháp Nên Áp Dụng
- Chuyển sang component-based architecture
- Implement module pattern
- Tách business logic thành service layer
- Add backend API
- Use proper authentication (JWT)
- Implement database transactions

---

## Liên Hệ & Thông Tin

**Developer:** Nguyễn Hồng Thắm  
**GitHub:** [@nguyen-hong-tham](https://github.com/nguyen-hong-tham)  
**Repository:** [Bookstore-Website](https://github.com/nguyen-hong-tham/Bookstore-Website-)  
**Email:** nguyenhoong@example.com  

---

## License

Dự án này được tạo cho mục đích học tập và thực hành kỹ năng lập trình web.

---

## Ghi Chú Cho Nhà Tuyển Dụng

Dự án này thể hiện:

- Kiến thức vững chắc về JavaScript, HTML, CSS fundamentals  
- Kỹ năng giải quyết vấn đề thông qua logic phức tạp  
- Tư duy thiết kế - UX/UI thinking  
- Khả năng tự học - không phụ thuộc vào framework  
- Tinh thần hoàn thiện - chi tiết từng chức năng  
- Code quality - code rõ ràng, dễ hiểu  

Phù hợp cho vị trí:
- Frontend Developer (Junior/Mid)
- Web Developer
- JavaScript Developer
- Full-stack Developer (với backend skills)

---

Các thành viên đã làm chung tay xây dựng dự án này:
Đỗ Tấn Lộc, Lương Thị Thùy Quyên, Trần Hảo Điền


