<div align="center">

# Lunna Web Stack V4

**Agent Skill xây dựng, tối ưu và triển khai website — ưu tiên chi phí hợp lý, bảo mật và hiệu năng.**

[English](README.md) · **Tiếng Việt** · [SKILL.md](skills/lunna-web-stack/SKILL.md) · [Báo lỗi](https://github.com/hunglunnanew/lunna-web-stack/issues)

[![GitHub stars](https://img.shields.io/github/stars/hunglunnanew/lunna-web-stack?style=flat-square&color=6366f1)](https://github.com/hunglunnanew/lunna-web-stack/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/hunglunnanew/lunna-web-stack?style=flat-square&color=6366f1)](https://github.com/hunglunnanew/lunna-web-stack/forks)
[![Validate skill](https://github.com/hunglunnanew/lunna-web-stack/actions/workflows/validate.yml/badge.svg)](https://github.com/hunglunnanew/lunna-web-stack/actions/workflows/validate.yml)

</div>

## Lunna Web Stack là gì?

Một bộ hướng dẫn có thể tái sử dụng cho AI coding agent, giúp biến yêu cầu xây dựng hoặc nâng cấp website thành quy trình kỹ thuật có kiểm chứng: khảo sát dự án, chọn kiến trúc, lập trình, kiểm thử, đo hiệu năng và triển khai preview khi được cấp quyền.

Skill không bắt buộc sử dụng mọi nền tảng cùng lúc. Agent sẽ ưu tiên kiến trúc đơn giản nhất đáp ứng nhu cầu thực tế.

## Điểm nổi bật

- **Full-stack:** hỗ trợ website mới và nâng cấp dự án đã có.
- **Edge-first:** cân nhắc CDN, edge API, caching và vị trí máy chủ dựa trên nhu cầu.
- **Cost-aware:** kiểm tra giới hạn miễn phí, điều kiện sử dụng và rủi ro phát sinh phí trước khi cấp tài nguyên.
- **Security-first:** bảo vệ secrets, phân quyền, RLS, caching dữ liệu riêng tư và kiểm tra phụ thuộc.
- **Đo lường:** so sánh kết quả trước/sau, không tự bịa benchmark hoặc trạng thái deploy.
- **Bàn giao rõ ràng:** yêu cầu báo cáo, tài liệu cài đặt, kiến trúc và môi trường mẫu.

## Cài đặt nhanh

Sao chép toàn bộ thư mục `skills/lunna-web-stack` (gồm cả `references/`) vào workspace website.

Chạy các lệnh dưới đây từ thư mục chứa dự án website của bạn; thay `my-website` bằng tên thư mục thực tế.

### Windows PowerShell — Codex

```powershell
git clone https://github.com/hunglunnanew/lunna-web-stack.git
Set-Location .\my-website
New-Item -ItemType Directory -Force .agents/skills | Out-Null
Copy-Item -Recurse -Force ../lunna-web-stack/skills/lunna-web-stack .agents/skills/
```

### Linux / macOS — Codex

```bash
git clone https://github.com/hunglunnanew/lunna-web-stack.git
cd my-website
mkdir -p .agents/skills
cp -R ../lunna-web-stack/skills/lunna-web-stack .agents/skills/
```

### Google Antigravity

Đặt skill trong `.agent/skills/` nếu phiên bản hiện tại hỗ trợ đường dẫn đó. Nếu agent chưa nhận diện skill, mở trực tiếp [SKILL.md](skills/lunna-web-stack/SKILL.md) và yêu cầu làm theo.

Xem [hướng dẫn cài đặt đầy đủ](skills/lunna-web-stack/INSTALL.md). Khả năng nhận diện skill phụ thuộc phiên bản agent và chưa được kiểm thử trực tiếp trên Codex/Antigravity trong repo này.

## Prompt mẫu

**Xây dựng website mới**

> Sử dụng skill lunna-web-stack để xây dựng website này. Phân tích yêu cầu, chọn kiến trúc phù hợp, triển khai từng bước, kiểm thử và tạo tài liệu bàn giao. Ưu tiên gói miễn phí đủ điều kiện, không phát sinh phí khi chưa có phê duyệt.

**Tối ưu website đang chạy**

> Sử dụng lunna-web-stack để audit dự án hiện tại. Giữ nguyên chức năng, đo baseline, tối ưu performance, bảo mật và chi phí. So sánh kết quả trước/sau và triển khai preview nếu đã được cấp quyền.

**Chọn kiến trúc hosting**

> Sử dụng lunna-web-stack để so sánh Cloudflare, Vercel, Render và các dịch vụ dữ liệu phù hợp với dự án. Kiểm tra tài liệu chính thức hiện hành, giải thích lựa chọn và ghi rõ các giới hạn.

## Kiến trúc theo nhu cầu

| Nhu cầu | Công nghệ được cân nhắc |
| --- | --- |
| Website tĩnh / SPA | React, Vite, Cloudflare static hosting |
| SSR / SEO | Next.js, Vercel hoặc Cloudflare Workers với adapter phù hợp |
| API | Hono, Workers, backend hiện có, Render |
| Database / Auth | Supabase PostgreSQL, Supabase Auth, D1 |
| Cache | HTTP cache, Upstash Redis khi có lợi ích đo được |
| Storage và media | R2, Supabase Storage, Cloudinary |
| Kiểm thử / CI / monitoring | GitHub Actions, Playwright, Vitest hoặc công cụ tương đương |

Xem [ma trận kiến trúc](skills/lunna-web-stack/references/architecture.md) để biết tiêu chí chọn từng nền tảng.

## Quy trình

```text
Khảo sát → Đo baseline → Chọn kiến trúc → Triển khai cục bộ
                    → Kiểm thử → Preview được cấp quyền → Báo cáo
```

| File đầu ra được yêu cầu | Nội dung |
| --- | --- |
| `REPORT.md` | Kết quả thực tế, benchmark, rủi ro, trở ngại và bước tiếp theo |
| `SETUP.md` | Hướng dẫn cấu hình, chạy và triển khai |
| `ARCHITECTURE.md` | Kiến trúc và lý do lựa chọn công nghệ |
| `.env.example` | Tên biến môi trường và placeholder, không chứa secrets |

Các file trên là đầu ra skill yêu cầu agent tạo cho **dự án đích**, không phải file đã được tạo sẵn trong repo này.

## Chất lượng và giới hạn

- Mục tiêu tham khảo: LCP p75 ≤ 2,5 giây, INP p75 ≤ 200 ms, CLS p75 ≤ 0,1 và Lighthouse mobile ≥ 90 khi khả thi. Đây là mục tiêu, không phải kết quả thực đo hoặc bảo đảm.
- Cần tài khoản, CLI hoặc connector được cấp quyền để deploy.
- Không tự phát sinh phí, thay DNS production, xóa dữ liệu hoặc công bố thông tin bí mật.
- Giới hạn free tier và điều kiện thương mại phải xác minh lại theo tài liệu nhà cung cấp.

Đọc [tiêu chuẩn kiểm thử và báo cáo](skills/lunna-web-stack/references/acceptance.md).

## Đóng góp

Nếu bạn phát hiện lỗi hoặc có một case study hữu ích, hãy gửi [Issue](https://github.com/hunglunnanew/lunna-web-stack/issues/new) với bối cảnh, phiên bản agent và kết quả có thể tái hiện. Đừng gửi credentials hoặc dữ liệu riêng tư.

Nếu skill hữu ích, hãy để lại một ⭐ để người khác dễ tìm thấy dự án.

**Phát triển bởi [hunglunnanew](https://github.com/hunglunnanew).**
