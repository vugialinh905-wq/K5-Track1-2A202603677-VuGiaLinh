# Lab Ngày 16 · Teardown sản phẩm AI: lớp bọc mỏng hay dày?

- **Sản phẩm:** Duolingo
- **Họ tên:** Vũ Gia Linh
- **Mã học viên:** 2A202603677
- **Vì sao chọn sản phẩm này:** Duolingo là ứng dụng gần gũi và dùng thử được; AI nằm ngay trong trải nghiệm học (luyện hội thoại, giải thích câu trả lời) ([thông cáo 14/03/2023](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)) và công ty công bố nhiều nước đi có mốc thời gian (xem §1), nên dễ kiểm câu hỏi "model mạnh lên thì sản phẩm còn đứng ở đâu".

> Điều gì khẳng định cũng cần có link, hoặc ghi rõ là "giả định".

## §1 Timeline

Ít nhất 3 nước đi lớn: ra mắt, đổi hướng, thêm tính năng lớn, đổi giá, đổi nhóm khách. Bản vá lỗi không tính.

| Thời điểm | Nước đi | Bối cảnh lúc đó | Vì sao đây là nước đi lớn | Link |
| --- | --- | --- | --- | --- |
| 03/2023 | Ra gói Duolingo Max dùng GPT-4, gồm Roleplay (luyện hội thoại) và Explain My Answer (giải thích câu trả lời); ban đầu có trên iOS ở Mỹ và một số thị trường ([thông cáo 14/03/2023](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)) | OpenAI ra GPT-4 cùng ngày ([TechCrunch 14/03/2023](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4/)); Duolingo đã hợp tác với OpenAI từ 09/2022 để làm tính năng trên GPT-4 ([thông cáo 14/03/2023](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)) | Người trả gói Max được luyện hội thoại và hỏi giải thích câu trả lời ngay trong app, còn công ty có thêm một tầng giá cao hơn Super để thu tiền từ AI ([thông cáo 14/03/2023](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)) | [Thông cáo Duolingo](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education), [TechCrunch](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4/) |
| 02/2026 | Đổi chiến lược: ưu tiên tăng người dùng hơn doanh thu, đưa Video Call (hội thoại AI) xuống gói Super, chấp nhận bỏ hơn 50 triệu USD doanh số đặt mua ([thư Q4/2025](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)); công bố cuối 02/2026 ([Motley Fool 27/02/2026](https://www.fool.com/investing/2026/02/27/why-duolingo-stock-plunged-today/)) | Người dùng hằng ngày tăng chậm lại trong 2025, dự báo 2026 khoảng 20%; công ty cho rằng một phần do tăng quảng cáo và lời mời mua gói ([thư Q4/2025](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)). Trước đó, 08/2025, Google Translate thêm tính năng luyện ngoại ngữ ([TechCrunch 26/08/2025](https://techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/)) | Công ty đổi ưu tiên từ thu tiền sang tăng người dùng: chịu giảm doanh số ngắn hạn để mở luyện nói với AI cho khoảng 10 lần số người học, hướng tới 100 triệu người dùng hằng ngày vào 2028 ([thư Q4/2025](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)) | [Thư cổ đông Q4/2025](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm), [Motley Fool (ngày công bố)](https://www.fool.com/investing/2026/02/27/why-duolingo-stock-plunged-today/), [TechCrunch về Google](https://techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/) |
| 11/2026 | Bỏ gói cao nhất Duolingo Max: ngừng bán mới, chuyển người dùng Max cá nhân sang Super gói gia đình cùng giá ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)) | Video Call không giới hạn thuộc gói Super (đang mở dần, dự kiến xong trong 2026); chi phí AI trên mỗi đơn vị đang giảm; quý 3/2026 người dùng hằng ngày đạt 64,9 triệu, tăng 29% ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)), công bố 03/11/2026 ([thông cáo 03/11/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26xpres.htm)) | Tính năng AI từng giúp bán gói đắt nhất nay nằm trong Super, nên công ty bỏ hẳn một tầng giá; giả định: hội thoại với AI đang thành tính năng phổ thông, khó tự nó giữ được giá cao | [Thư cổ đông Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm), [Thông cáo Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26xpres.htm) |

## §2 JTBD và bốn lực

**JTBD chính:** Khi ______, tôi muốn ______, để ______.

**Trước đây người dùng làm việc này bằng cách:** 

| Lực | Câu hỏi | Trả lời | Link / giả định |
| --- | --- | --- | --- |
| Đẩy | Cách cũ có điều gì phiền? |  |  |
| Kéo | Sản phẩm này hút người dùng ở điểm nào? |  |  |
| Thói quen | Điều gì giữ người dùng ở cách cũ? |  |  |
| Nỗi lo | Người dùng lo gì khi đổi sang sản phẩm này? |  |  |

**Lực mạnh nhất:** ______, vì ______.

## §3 Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Câu hỏi để kiểm | Có? | Bằng chứng |
| --- | --- | --- | --- |
| Model nền | Dùng model của ai? Tự làm hay đi thuê? |  |  |
| Giao diện và prompt | Lớp bọc trực tiếp quanh model |  |  |
| Quy trình | Có gắn với cách khách làm việc, nhiều bước, nhiều người không? |  |  |
| Tích hợp vào việc hằng ngày | Có nằm trong công cụ khách dùng mỗi ngày không? |  |  |
| Dữ liệu riêng của khách | Có dữ liệu chỉ khách này có, bên khác khó lấy không? |  |  |
| Cách đánh giá chất lượng | Ai định nghĩa thế nào là "tốt"? Có người trong ngành chấm không? |  |  |
| Kênh và lòng tin | Khách đến từ đâu? Vì sao khách tin? |  |  |
| Phụ thuộc model | Đổi sang model hãng khác có dễ không? |  |  |

**Lớp giúp người dùng làm JTBD tốt hơn:** 

**Lớp tạo ra lực giữ mạnh nhất:** 

### Bậc 2 · Thử "model ngày mai"

Nếu model nền ngày mai tự làm được tính năng chính, lớp này còn giúp khách tốt hơn ở điểm nào?

| Lớp | Nhãn (bù model yếu / bền) | Vì sao |
| --- | --- | --- |
|  |  |  |

### Bậc 3 · Thử "chép trong 6 tháng"

Chỉ làm với các lớp bền.

| Lớp bền | Muốn chép thì cần gì | Nước đi thật của hãng model (link) | Ghép khớp với lớp nào |
| --- | --- | --- | --- |
|  |  |  |  |

### Bậc 4 · Kết luận

**Độ dày:** _(mỏng / vừa / dày)_

> Lớp bọc của [sản phẩm] [mỏng / vừa / dày], vì [lý do]. Kết luận này sai nếu [điều gì xảy ra].

## §4 Dự đoán (6–12 tháng tới)

- **Dự đoán:** 
- **Dựa trên lớp nào ở §3:** 
- **Lập luận (trỏ về một nước đi ở §1 hoặc một lực ở §2):** 

## §5 AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
| --- | --- | --- |
| Soạn khung tiêu đề của memo.md và README từ đề bài, tạo repo và đẩy file | AI (Claude Code) |  |
| Gợi ý sản phẩm để chọn | AI gợi ý, tôi chọn Duolingo |  |
| §1: tìm nguồn, tóm tắt nước đi và bối cảnh | AI (Claude Code) | AI đã mở các link gốc để đối chiếu. Tôi kiểm lại: _(bạn điền)_ |
| §1: chọn 3 trong 5 nước đi | Tôi |  |
| Gắn trích nguồn vào phần đầu và §1 | AI (Claude Code) | AI đối chiếu với các trang đã mở. Tôi kiểm lại: _(bạn điền)_ |
| §1: viết cột "Vì sao đây là nước đi lớn" và lý do chọn sản phẩm | AI (Claude Code) viết | Tôi kiểm lại: _(bạn điền)_ |
