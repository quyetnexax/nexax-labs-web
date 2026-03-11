# Deploy Nhanh với Netlify (Cách dễ nhất)

## Bước 1: Chuẩn bị
Đảm bảo tất cả files trong folder `/Users/macs/newwebsite/`

## Bước 2: Deploy
1. Vào https://www.netlify.com
2. Sign up (dùng email hoặc GitHub)
3. Kéo thả folder `newwebsite` vào Netlify Drop

## Bước 3: Lấy URL
- Netlify sẽ tạo URL: `https://random-name.netlify.app`
- Có thể đổi tên: Site settings > Change site name → `nexax-labs`
- URL mới: `https://nexax-labs.netlify.app`

## Bước 4: Verify với AdMob

### Cách 1: Meta Tag (Khuyên dùng)
1. Vào AdMob > App settings > Website verification
2. Chọn "HTML tag" method
3. Copy code: `<meta name="google-site-verification" content="ABC123..." />`
4. Mở file `index.html`
5. Tìm dòng: `<!-- <meta name="google-site-verification" content="YOUR_VERIFICATION_CODE" /> -->`
6. Bỏ comment và thay YOUR_VERIFICATION_CODE:
   ```html
   <meta name="google-site-verification" content="ABC123..." />
   ```
7. Kéo folder vào Netlify lại (auto update)
8. Click "Verify" trong AdMob

### Cách 2: HTML File
1. Download file verification từ AdMob (VD: `googlea1b2c3d4.html`)
2. Copy file vào folder `newwebsite`
3. Kéo folder vào Netlify lại
4. File phải accessible: `https://nexax-labs.netlify.app/googlea1b2c3d4.html`
5. Click "Verify" trong AdMob

## Bước 5: Custom Domain (Tùy chọn)
Nếu muốn dùng domain `a.nexax.global`:
1. Mua domain (Namecheap, GoDaddy, Cloudflare)
2. Trong Netlify: Domain settings > Add custom domain
3. Nhập: `a.nexax.global`
4. Copy DNS records từ Netlify
5. Vào domain registrar, thêm DNS records
6. Đợi 24h để DNS propagate
7. Auto HTTPS enabled

## Checklist để AdMob accept:
✅ Website online và accessible
✅ Có Privacy Policy (đã có: privacy-policy.html)
✅ Có Terms of Service (đã có: terms-of-service.html)
✅ Có contact info (đã có)
✅ HTTPS enabled (Netlify tự động)
✅ Verified ownership (làm bước 4)

## Test
Sau khi deploy, test:
- Homepage: https://nexax-labs.netlify.app
- Privacy: https://nexax-labs.netlify.app/privacy-policy.html
- Terms: https://nexax-labs.netlify.app/terms-of-service.html

## Troubleshooting
- **Verification failed?** Đợi 10-15 phút sau khi deploy
- **404 error?** Kiểm tra file name chính xác
- **DNS not working?** Đợi 24-48h

## Thời gian
- Deploy: 2 phút
- Verification: 5 phút
- Custom domain: 1-24 giờ (nếu dùng)

Xong! 🎉
