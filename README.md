# Nexax Labs Website

Website chuyên nghiệp cho công ty nghiên cứu và phát triển công nghệ với thiết kế hiện đại.

## Cấu trúc dự án

```
newwebsite/
├── index.html      # Trang chính của website
├── style.css       # File CSS cho styling
└── README.md       # Hướng dẫn sử dụng
```

## Cách sử dụng

### 1. Xem website trên trình duyệt
- Mở file `index.html` bằng trình duyệt web (Chrome, Firefox, Safari, v.v.)
- Hoặc kéo thả file `index.html` vào cửa sổ trình duyệt

### 2. Chỉnh sửa nội dung

#### Thay đổi tiêu đề website:
Mở file `index.html` và tìm dòng:
```html
<h1 class="site-title">Nexax Labs</h1>
```
Thay "Nexax Labs" bằng tên công ty của bạn.

#### Thêm bài viết/nghiên cứu mới:
Trong file `index.html`, tìm phần `<!-- Posts Section -->` và thêm:
```html
<article class="post">
    <h3 class="post-title">Tiêu đề nghiên cứu của bạn</h3>
    <p class="post-meta">Ngày đăng: 10/03/2026 | Danh mục: Công nghệ</p>
    <div class="post-content">
        <p>Nội dung nghiên cứu của bạn ở đây...</p>
    </div>
    <a href="#" class="read-more">Đọc tiếp →</a>
</article>
```

#### Thay đổi màu sắc:
Mở file `style.css` và tìm dòng:
```css
background: linear-gradient(135deg, #1e3c72 0%, #2a5298 50%, #7e22ce 100%);
```
Thay đổi mã màu (#1e3c72, #2a5298, #7e22ce) theo ý thích của bạn.

### 3. Thêm logo và ảnh đại diện

- Đặt file logo vào thư mục `newwebsite/` với tên `logo-placeholder.png`
- Đặt file avatar/ảnh đại diện với tên `avatar-placeholder.png`
- Website sẽ tự động hiển thị các ảnh này

### 4. Chạy website trên local server (tùy chọn)

Nếu bạn muốn chạy website trên server local:

```bash
# Sử dụng Python 3
cd /Users/macs/newwebsite
python3 -m http.server 8000
```

Sau đó mở trình duyệt và truy cập: `http://localhost:8000`

### 5. Đăng website lên internet

Bạn có thể đăng website miễn phí trên:
- **GitHub Pages** (miễn phí)
- **Netlify** (miễn phí)
- **Vercel** (miễn phí)
- **Firebase Hosting** (miễn phí)

## Tính năng

✅ Thiết kế responsive (tự động điều chỉnh cho mobile, tablet, desktop)
✅ Header với logo và menu điều hướng chuyên nghiệp
✅ Phần hiển thị nghiên cứu và dự án
✅ Sidebar với thông tin công ty và liên hệ
✅ Footer với thông tin copyright
✅ Màu sắc gradient công nghệ (xanh dương/tím)
✅ Hiệu ứng hover mượt mà
✅ 3 bài nghiên cứu mẫu về AI, Blockchain, IoT
✅ Card liên hệ với thông tin công ty

## Tùy chỉnh menu

Để thay đổi các mục trong menu, tìm phần `<nav class="main-nav">` trong file `index.html`:

```html
<nav class="main-nav">
    <ul>
        <li><a href="#home">Trang chủ</a></li>
        <li><a href="#posts">Nghiên cứu</a></li>
        <li><a href="#projects">Dự án</a></li>
        <li><a href="#about">Về chúng tôi</a></li>
        <li><a href="#contact">Liên hệ</a></li>
    </ul>
</nav>
```

## Nội dung hiện tại

Website hiện bao gồm:
- **3 bài nghiên cứu mẫu:**
  1. Công nghệ AI và Machine Learning
  2. Blockchain & Web3 Technologies
  3. Internet of Things (IoT) Solutions
  
- **Thông tin công ty:**
  - Email: admin@a.nexax.global
  - Phone: +84972381151
  - Location: Vietnam

## Hỗ trợ

Nếu cần giúp đỡ thêm, hãy liên hệ hoặc tham khảo các tài nguyên học HTML/CSS online.

---

**Chúc bạn thành công với website của mình! 🚀**
