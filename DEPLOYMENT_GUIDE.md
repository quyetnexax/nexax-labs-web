# Hướng dẫn Publish Website & Verify Ownership cho AdMob

## Bước 1: Publish Website lên Internet

### Cách 1: GitHub Pages (Miễn phí, Được khuyên dùng)

1. **Tạo GitHub Repository:**
   ```bash
   cd /Users/macs/newwebsite
   git init
   git add .
   git commit -m "Initial commit - Nexax Labs website"
   ```

2. **Push lên GitHub:**
   - Tạo repository mới trên GitHub.com
   - Đặt tên: `nexax-labs` hoặc `nexax-website`
   - Chạy lệnh:
   ```bash
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/nexax-labs.git
   git push -u origin main
   ```

3. **Kích hoạt GitHub Pages:**
   - Vào Settings > Pages
   - Source: Deploy from a branch
   - Branch: main → / (root)
   - Save

4. **Website của bạn sẽ online tại:**
   ```
   https://YOUR_USERNAME.github.io/nexax-labs/
   ```

### Cách 2: Netlify (Miễn phí, Dễ dùng nhất)

1. **Truy cập:** https://www.netlify.com
2. **Sign up** (có thể dùng GitHub)
3. **Deploy:**
   - Kéo thả folder `newwebsite` vào Netlify
   - HOẶC deploy từ GitHub repo
4. **Custom Domain (tùy chọn):**
   - Domain free: `nexax-labs.netlify.app`
   - Có thể mua domain riêng: `nexax.global`

### Cách 3: Vercel (Miễn phí, Nhanh)

1. **Truy cập:** https://vercel.com
2. **Import project** từ GitHub
3. **Deploy** - tự động
4. **Domain:** `nexax-labs.vercel.app`

### Cách 4: Firebase Hosting (Google, Tốt cho AdMob)

```bash
# Install Firebase CLI
npm install -g firebase-tools

# Login
firebase login

# Init
cd /Users/macs/newwebsite
firebase init hosting

# Deploy
firebase deploy
```

## Bước 2: Verify Ownership cho AdMob

### Phương pháp 1: HTML File Verification (Dễ nhất)

1. **Lấy verification file từ AdMob:**
   - Vào AdMob Console
   - App settings → Add website
   - Chọn "HTML file upload"
   - Download file (VD: `google1234567890abcdef.html`)

2. **Upload file verification:**
   - Đặt file vào root của website
   - VD: `/Users/macs/newwebsite/google1234567890abcdef.html`
   - Deploy lại website

3. **Verify:**
   - File phải accessible tại: `https://yourdomain.com/google1234567890abcdef.html`
   - Click "Verify" trong AdMob

### Phương pháp 2: Meta Tag (Nhanh)

1. **Lấy meta tag từ AdMob:**
   ```html
   <meta name="google-site-verification" content="YOUR_VERIFICATION_CODE" />
   ```

2. **Thêm vào `<head>` của index.html** (đã chuẩn bị sẵn)

3. **Deploy lại và verify**

### Phương pháp 3: Google Analytics

Nếu đã có Google Analytics trên site → Tự động verify

### Phương pháp 4: Google Tag Manager

Nếu đã có GTM → Tự động verify

## Bước 3: Setup Custom Domain (Tùy chọn)

### Với domain `a.nexax.global`:

1. **Mua domain tại:**
   - Namecheap.com
   - GoDaddy.com
   - Google Domains
   - Cloudflare

2. **Cấu hình DNS:**
   
   **Cho GitHub Pages:**
   ```
   Type: A
   Name: a
   Value: 185.199.108.153
   
   Type: A
   Name: a
   Value: 185.199.109.153
   
   Type: A
   Name: a
   Value: 185.199.110.153
   
   Type: A
   Name: a
   Value: 185.199.111.153
   ```

   **Cho Netlify:**
   ```
   Type: CNAME
   Name: a
   Value: nexax-labs.netlify.app
   ```

3. **Thêm custom domain trong platform:**
   - GitHub: Settings > Pages > Custom domain
   - Netlify: Domain settings > Add custom domain
   - Vercel: Project settings > Domains

4. **Enable HTTPS** (tự động sau vài phút)

## Bước 4: Checklist cho AdMob

✅ Website phải:
- [ ] Online và accessible công khai
- [ ] Có nội dung thực (không phải blank page)
- [ ] Có Privacy Policy page
- [ ] Có Terms of Service page
- [ ] Có Contact information
- [ ] SSL/HTTPS enabled
- [ ] Ownership verified

## Bước 5: Tạo Privacy Policy & Terms (Bắt buộc cho AdMob)

Tôi sẽ tạo sẵn các file này cho bạn trong bước tiếp theo.

## Troubleshooting

### Website không verify được:
1. Đợi 24-48 giờ sau khi domain active
2. Clear cache DNS: `8.8.8.8` và `1.1.1.1`
3. Kiểm tra file verification accessible
4. Đảm bảo HTTPS hoạt động

### AdMob reject website:
1. Thêm đầy đủ Privacy Policy
2. Thêm Terms of Service
3. Đảm bảo có nội dung thực chất (không phải placeholder)
4. Website phải professional và trustworthy

## Lời khuyên

🌟 **Khuyên dùng nhất:** Netlify hoặc Vercel
- Free SSL
- Auto deploy from Git
- Easy custom domain
- Fast CDN
- Không cần technical knowledge nhiều

🔒 **Quan trọng:** 
- Deploy xong phải có HTTPS
- Privacy Policy là BẮT BUỘC cho AdMob
- Website phải có nội dung thực

## Contact Support

Nếu cần hỗ trợ:
- GitHub Pages: https://docs.github.com/pages
- Netlify: https://docs.netlify.com
- Vercel: https://vercel.com/docs
- AdMob: https://support.google.com/admob
