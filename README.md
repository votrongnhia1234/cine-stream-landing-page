# CineStream Landing Page

> Một landing page đầy chất điện ảnh dành cho dịch vụ streaming hư cấu CineStream, xây dựng hoàn toàn bằng HTML, CSS
> và JavaScript thuần.

![CineStream Preview](CineStream.png)

## ✨ Overview

CineStream là trang giới thiệu lấy cảm hứng từ Netflix với hero section ấn tượng, carousel phim yêu thích, lưới phim
top-rated và phần Series động. Mọi hiệu ứng, từ sticky header tới scroll animation, đều được xử lý bằng CSS/JS thuần
nên bạn có thể triển khai dễ dàng ở bất kỳ static host nào (GitHub Pages, Netlify, Vercel…).

## 🧩 Key Features

- Cinematic hero với CTA kép “Watch Now / More Info” và gradient overlay đậm chất sci-fi.
- Ticker “Favorite” dùng marquee tùy chỉnh, lặp vô hạn và tạm dừng khi hover.
- Grid phim “Top Rated” & “Series” responsive với thẻ glassmorphism, rating icon và lazy entrance animation.
- Sticky header có blur/glass effect xuất hiện sau khi scroll 50px.
- Scroll-trigger animation bằng `IntersectionObserver` để movie card và title fade-up mượt mà.
- Hook sẵn cho hiệu ứng loader & parallax hero (chỉ cần thêm markup `.loader-wrapper` và `.hero-bg` theo nhu cầu).

## 🛠 Tech Stack

| Layer         | Details                                                                               |
| ------------- | ------------------------------------------------------------------------------------- |
| Markup        | HTML5 semantic sections (`header`, `section`, `footer`)                               |
| Styling       | Modern CSS (Flexbox, Grid, custom properties, glassmorphism) + Google Font **Outfit** |
| Icons         | Font Awesome 6 CDN                                                                    |
| Interactivity | Vanilla JavaScript (`IntersectionObserver`, scroll listeners)                         |

## 🚀 Getting Started

1. **Clone / Download**

   ```bash
   git clone https://github.com/votrongnhia1234/cine-stream-landing-page.git
   cd landingPage

   ```

2. Serve locally (chọn 1)

   - Mở trực tiếp index.html bằng trình duyệt (static assets only).
   - Hoặc chạy server nhẹ:

     npx serve .

     # hoặc

     python -m http.server 5173

3. Tùy chỉnh nội dung
   - Cập nhật copy và hình ảnh ngay trong index.html.
   - Điều chỉnh palette, typography trong style.css.

## 📁 Project Structure

landingPage/

├── index.html

├── style.css

└── script.js

## 🔧 Customisation Tips

- Color palette: chỉnh các biến trong :root (--accent-color, --bg-color, …) để đổi vibes.
- Hero background: thay URL trong .hero (line ~70) để đổi poster.
- Loader & parallax: thêm markup .loader-wrapper và .hero-bg trong index.html để kích hoạt logic đã khai báo trong
  script.js.
- Content: cập nhật danh sách phim bằng cách thêm/bớt .movie-card trong các grid tương ứng.
