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

**Nhóm người dùng:** sinh viên bận học, muốn luyện tiếng Anh trong lúc rảnh ngắn (giả định, dựa trên trải nghiệm cá nhân).

**JTBD chính:** Khi chỉ rảnh khoảng 10 phút giữa các buổi học, tôi muốn luyện tiếng Anh bằng bài ngắn, được nhắc và được sửa phát âm, ngữ pháp ngay, để không bỏ cuộc và tiến bộ dần.

**Trước đây người dùng làm việc này bằng cách** (trải nghiệm cá nhân):

- Học sách giáo trình hoặc sổ từ vựng.
- Xem video dạy tiếng Anh trên YouTube, TikTok.
- Không làm gì, hẹn "mai học".

Chỗ phiền nhất: những lúc cần kiểm phát âm hay ngữ pháp thì không có người có chuyên môn để nhờ mọi lúc mọi nơi.

| Lực | Câu hỏi | Trả lời | Link / giả định |
| --- | --- | --- | --- |
| Đẩy | Cách cũ có điều gì phiền? | Không có người có chuyên môn để kiểm phát âm, ngữ pháp mọi lúc mọi nơi; tự học thì dễ hẹn "mai học" | Trải nghiệm cá nhân |
| Kéo | Sản phẩm này hút người dùng ở điểm nào? | Bài ngắn kèm streak (chuỗi ngày học liên tiếp) giữ nhịp học mỗi ngày: năm 2022 công ty cho biết hơn 6 triệu người có streak từ 7 ngày. Luyện nói được tăng thêm: tỷ lệ bài trả lời được bằng giọng nói đã gấp đôi từ đầu 2026, và Video Call đang được mở cho mọi thuê bao Super. Khóa tiếng Anh có giải thích câu trả lời (Explain My Answer) và góp ý phát âm | [Blog Duolingo về streak, 31/01/2022](https://blog.duolingo.com/how-duolingo-streak-builds-habit/), [thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm); hai dạng phản hồi ở khóa tiếng Anh: tôi thấy khi dùng thử app |
| Thói quen | Điều gì giữ người dùng ở cách cũ? | Video ngắn miễn phí, lướt tiện tay; sách vở đã quen; trì hoãn không tốn công | Giả định |
| Nỗi lo | Người dùng lo gì khi đổi sang sản phẩm này? | (1) Chấm phát âm không đáng tin: một số người dùng phàn nàn đọc đúng vẫn bị báo sai. (2) Học lâu mà không dùng được ngoài đời. (3) Bị thông báo thúc ép đến mức ngại mở app | (1) [Review Trustpilot, 08–09/2026](https://uk.trustpilot.com/review/duolingo.com?search=pronunciation); (2) [Review Trustpilot, 11/2026](https://uk.trustpilot.com/review/duolingo.com?search=pronunciation); (3) [The Mycenaean, 26/03/2026](https://www.themycenaean.org/2026/03/duolingo-the-worst-language-app-out-there/). Đây là ý kiến cá nhân, Trustpilot không kiểm chứng nội dung |

**Lực mạnh nhất:** lực **kéo**, vì bài ngắn và streak giải đúng chỗ cả ba cách cũ đều hụt: không có gì nhắc người học quay lại, nên dễ hẹn "mai học". Với sinh viên bận học, đây là điều quyết định họ có học đều hay không (giả định: [số liệu streak](https://blog.duolingo.com/how-duolingo-streak-builds-habit/) là của người dùng nói chung, không riêng sinh viên). Về sửa phát âm, ngữ pháp, khi dùng thử khóa tiếng Anh tôi thấy cả Explain My Answer và góp ý phát âm, dù [danh sách khóa trong blog 01/01/2026](https://blog.duolingo.com/explain-my-answer-now-free/) chưa nêu tiếng Anh. Tôi vẫn xếp phần này sau streak, vì một số người dùng phàn nàn chấm phát âm chưa đáng tin (xem nỗi lo).

## §3 Wrapper hay moat

### Bậc 1 · Bóc lớp

| Lớp | Câu hỏi để kiểm | Có? | Bằng chứng |
| --- | --- | --- | --- |
| Model nền | Dùng model của ai? Tự làm hay đi thuê? | Thuê model tạo sinh, tự làm model cá nhân hóa | Max ra mắt trên GPT-4 ([thông cáo 14/03/2023](https://investors.duolingo.com/news-releases/news-release-details/duolingo-max-shows-future-ai-education)). Nay đa số tương tác chạy được trên model trọng số mở ([họp nhà đầu tư 03/11/2026](https://www.fool.com/earnings/call-transcripts/2026/11/04/duolingo-duol-q3-2026-earnings-call-transcript/)). Model riêng Birdbrain chọn độ khó ([blog 07/10/2020](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain/)) |
| Giao diện và prompt | Lớp bọc trực tiếp quanh model | Có | Roleplay: chuyên gia viết tình huống, lời mở đầu và hướng hội thoại cho AI ([TechCrunch 14/03/2023](https://techcrunch.com/2023/03/14/duolingo-launches-new-subscription-tier-with-access-to-ai-tutor-powered-by-gpt-4/)). Dùng thử khóa tiếng Anh: tôi thấy Explain My Answer và góp ý phát âm |
| Quy trình | Có gắn với cách khách làm việc, nhiều bước, nhiều người không? | Có, chủ yếu cho một người | Lộ trình nhiều chặng thiết kế theo chuẩn CEFR ([blog 14/09/2022](https://blog.duolingo.com/how-duolingo-experts-work-with-ai/)); streak giữ nhịp học mỗi ngày ([blog 31/01/2022](https://blog.duolingo.com/how-duolingo-streak-builds-habit/)) |
| Tích hợp vào việc hằng ngày | Có nằm trong công cụ khách dùng mỗi ngày không? | Có một phần | Widget màn hình chính và thông báo đẩy; công ty cho biết một nửa người cài widget có streak từ 6 tháng ([blog 29/08/2023](https://blog.duolingo.com/widget-feature/)). Chưa tìm thấy bằng chứng nối với lịch hay email |
| Dữ liệu riêng của khách | Có dữ liệu chỉ khách này có, bên khác khó lấy không? | Có | Birdbrain học từ các bài người học đã làm ([blog 07/10/2020](https://blog.duolingo.com/learning-how-to-help-you-learn-introducing-birdbrain/)); lãnh đạo coi dữ liệu học của lượng người dùng lớn là lợi thế ([họp 03/11/2026](https://www.fool.com/earnings/call-transcripts/2026/11/04/duolingo-duol-q3-2026-earnings-call-transcript/)) |
| Cách đánh giá chất lượng | Ai định nghĩa thế nào là "tốt"? Có người trong ngành chấm không? | Có, nhưng có điểm trừ | Chuyên gia thiết kế chương trình ([blog 14/09/2022](https://blog.duolingo.com/how-duolingo-experts-work-with-ai/)); công ty dẫn nghiên cứu cho thấy học tiếng Pháp, Tây Ban Nha trên Duolingo có kết quả tương đương bậc đại học Mỹ ([blog 13/06/2022](https://blog.duolingo.com/duolingo-technology-innovations/)). Điểm trừ: năm 2025 công ty chấp nhận chất lượng giảm đôi chút để đi nhanh ([The Register 29/04/2025](https://www.theregister.com/software/2025/04/29/duolingo-ditches-more-contractors-in-ai-first-refocus/646340)) |
| Kênh và lòng tin | Khách đến từ đâu? Vì sao khách tin? | Có | Truyền miệng là động lực tăng trưởng chính ([thư Q4/2025](https://www.sec.gov/Archives/edgar/data/1562088/000162828026012246/q4fy25duolingo12-31x25shar.htm)); hợp tác với game Brawl Stars, Eggy Party ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)) |
| Phụ thuộc model | Đổi sang model hãng khác có dễ không? | Đổi khá dễ | Với đa số người dùng, model mở tốt gần bằng model hàng đầu, vài trường hợp vẫn cần model hàng đầu; chi phí Video Call giảm từ khoảng 0,30 USD xuống dưới 0,01 USD mỗi cuộc ([họp 03/11/2026](https://www.fool.com/earnings/call-transcripts/2026/11/04/duolingo-duol-q3-2026-earnings-call-transcript/)) |

**Lớp giúp người dùng làm JTBD tốt hơn:** dữ liệu riêng (bài đúng trình độ) và giao diện luyện nói (đánh giá của tôi).

**Lớp tạo ra lực giữ mạnh nhất:** quy trình có streak, đi cùng widget và thông báo (đánh giá của tôi, khớp với lực kéo ở §2).

### Bậc 2 · Thử "model ngày mai"

Nếu model nền ngày mai tự làm được tính năng chính (luyện hội thoại, sửa lỗi), lớp này còn giúp khách tốt hơn ở điểm nào?

| Lớp | Nhãn (bù model yếu / bền) | Vì sao |
| --- | --- | --- |
| Model nền | Bù model yếu | Đây là phần đi thuê; model mạnh hơn thì ai cũng thuê được (Birdbrain tính vào lớp dữ liệu) |
| Giao diện và prompt | Bù model yếu | Tình huống viết sẵn giúp AI đi đúng hướng; model giỏi hơn sẽ tự dẫn hội thoại theo trình độ người học |
| Quy trình | Bền | Ô chat trả lời khi được hỏi; lộ trình và streak cho người học biết hôm nay làm gì và có lý do quay lại |
| Tích hợp vào việc hằng ngày | Bền, nhưng yếu | Nhắc đúng lúc là việc nằm ngoài model, song một số người thấy phiền (xem nỗi lo ở §2) |
| Dữ liệu riêng của khách | Bền | Model mạnh đến đâu cũng không tự có lịch sử lỗi sai và tiến độ của từng người học |
| Cách đánh giá chất lượng | Bền | Cần người quyết định dạy gì trước, thế nào là đạt trình độ, rồi kiểm bằng dữ liệu học; riêng việc tự viết bài tập thì model làm thay được |
| Kênh và lòng tin | Bền | Thương hiệu và truyền miệng không đến từ việc model giỏi |
| Phụ thuộc model | Bù model yếu (không tạo khác biệt) | Đổi model giúp giảm chi phí, nhưng đối thủ cũng đổi được |

Tổng: 5 lớp bền, 3 lớp bù model yếu.

### Bậc 3 · Thử "chép trong 6 tháng"

Chỉ làm với các lớp bền. Cột "cần gì" và "chép trong 6 tháng" là đánh giá của tôi (giả định).

| Lớp bền | Muốn chép thì cần gì | Nước đi thật của hãng model (link) | Ghép khớp với lớp nào | Chép trong 6 tháng? |
| --- | --- | --- | --- | --- |
| Quy trình | Người thiết kế chương trình, nhiều lần thử nghiệm, thời gian để người học thành thói quen | 08/2025 Google ra Guided Learning, gia sư dẫn từng bước kèm câu đố ([TechCrunch 06/08/2025](https://techcrunch.com/2025/08/06/google-takes-on-chatgpts-study-mode-with-new-guided-learning-tool-in-gemini/)); Google Translate thêm luyện ngoại ngữ có theo dõi tiến độ hằng ngày ([TechCrunch 26/08/2025](https://techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/)) | Dữ liệu, đánh giá chất lượng | Chép được khung, khó chép thói quen |
| Tích hợp vào việc hằng ngày | Chủ yếu là công sức kỹ thuật | 01/2025 ChatGPT cho người dùng trả phí đặt việc nhắc lặp lại, báo bằng thông báo đẩy ([TechCrunch 14/01/2025](https://techcrunch.com/2025/01/14/chatgpt-now-lets-you-schedule-reminders-and-recurring-tasks)) | Streak | Chép được |
| Dữ liệu riêng của khách | Rất nhiều người học, nhiều bài làm, nhiều năm tích lũy | Công cụ luyện của Google Translate đã điều chỉnh theo trình độ và mục tiêu ([TechCrunch 26/08/2025](https://techcrunch.com/2025/08/26/google-translate-takes-on-duolingo-with-new-language-learning-tools/)) | Birdbrain chọn bài cho lộ trình | Khó chép lịch sử đã tích lũy |
| Cách đánh giá chất lượng | Chuyên gia dạy ngôn ngữ, chuẩn trình độ, dữ liệu để kiểm | 04/2025 Google thử nghiệm Little Language Lessons trên Gemini ([blog Google 29/04/2025](https://blog.google/outreach-initiatives/education/little-language-lessons/)) | Quy trình, dữ liệu | Khó, mất thời gian |
| Kênh và lòng tin | Nhiều năm xây thương hiệu, người dùng giới thiệu nhau | 08/2025 Google tặng sinh viên ở Mỹ, Nhật, Indonesia, Hàn, Brazil một năm gói AI Pro ([TechCrunch 06/08/2025](https://techcrunch.com/2025/08/06/google-takes-on-chatgpts-study-mode-with-new-guided-learning-tool-in-gemini/)) | Streak, truyền miệng | Khó chép thương hiệu, nhưng hãng model đã có sẵn kênh lớn |

**Chỗ ghép khớp** (lập luận của tôi, giả định): dữ liệu học → Birdbrain chọn bài đúng sức → lộ trình bài ngắn → streak → widget và thông báo kéo người học quay lại → thêm dữ liệu. Chép riêng widget hay bài hội thoại thì dễ; chép cả vòng này thì khó vì cần người dùng quay lại trong thời gian dài.

Đối chiếu: dù hãng model đã bước vào, quý 3/2026 người dùng hằng ngày của Duolingo vẫn tăng 29% ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)). Con số này không chứng minh vòng ghép trên là nguyên nhân (giả định).

### Bậc 4 · Kết luận

**Độ dày:** Dày

> Lớp bọc của Duolingo dày, vì luyện hội thoại và giải thích lỗi thì model làm được, nhưng dữ liệu học, lộ trình bài ngắn, streak, nhắc học và thương hiệu ghép thành một vòng giữ người học quay lại. Kết luận này sai nếu trong 12 tháng tới một trợ lý của hãng model đưa ra lộ trình học ngoại ngữ có chuỗi ngày và nhắc học, đồng thời mức tăng người dùng hằng ngày của Duolingo xuống dưới 10% so cùng kỳ trong hai quý liên tiếp.

Lưu ý: riêng phần luyện hội thoại bằng AI thì mỏng, vì nó không còn giữ được một tầng giá riêng (xem nước đi 11/2026 ở §1; giả định về nguyên nhân). Kết luận "dày" nói về khả năng sản phẩm còn đứng được, chưa chứng minh người học giỏi tiếng Anh hơn. Ngưỡng 10% là mức tôi đặt ra, so với 29% của quý 3/2026.

## §4 Dự đoán (6–12 tháng tới)

- **Dự đoán:** trước 30/11/2027, Duolingo không mở gói đăng ký mới đắt hơn Super mà điểm bán chính là hội thoại với AI; phần thu thêm sẽ đi qua các khoản gắn với thói quen học, như sự kiện sưu tập và mua trong app.
- **Dựa trên lớp nào ở §3:** bớt dựa vào lớp giao diện và prompt (bù model yếu) để giữ giá, đầu tư tiếp vào quy trình (streak, gắn kết) và kênh.
- **Lập luận (trỏ về một nước đi ở §1 hoặc một lực ở §2):**
  - Nước đi 11/2026 ở §1: công ty bỏ gói Max vì Video Call không giới hạn đã thuộc Super ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)).
  - Chi phí mỗi cuộc Video Call đã giảm mạnh nhờ model trọng số mở ([họp 03/11/2026](https://www.fool.com/earnings/call-transcripts/2026/11/04/duolingo-duol-q3-2026-earnings-call-transcript/)); đối thủ cũng dùng được model như vậy nên khó thu giá cao chỉ nhờ hội thoại AI (giả định).
  - Lực kéo ở §2 là bài ngắn và streak. Công ty cho biết sẽ tiếp tục đều đặn các sự kiện sưu tập ([thư Q3/2026](https://www.sec.gov/Archives/edgar/data/1562088/000162828026069474/q3fy26duolingo9-30x26share.htm)); phần này công ty đã nói trước, nên phần dự đoán chính là về gói giá.
  - Rủi ro làm dự đoán sai: cùng thư đó nói công ty đang dần chú trọng doanh thu hơn.
- **Cách kiểm:** đến 30/11/2027, xem bảng giá trên app và các thư cổ đông. Dự đoán sai nếu công ty mở một gói mới đắt hơn Super bán chủ yếu bằng hội thoại AI.

## §5 AI log

| Việc | AI hay bạn? | Kiểm lại thế nào |
| --- | --- | --- |
| Soạn khung tiêu đề của memo.md và README từ đề bài, tạo repo và đẩy file | AI (Claude Code) | AI kiểm repo ở chế độ Public và tải được memo.md khi không đăng nhập |
| Gợi ý sản phẩm để chọn | AI gợi ý, tôi chọn Duolingo | Tôi chọn theo tiêu chí sản phẩm gần gũi |
| §1: tìm nguồn, tóm tắt nước đi và bối cảnh, gắn trích nguồn | AI (Claude Code) | AI mở link gốc đối chiếu. Một chỗ lệch: Motley Fool 27/02/2026 viết Video Call đã có ở Super, thư Q3/2026 viết đang mở dần; bài theo thư Q3/2026 |
| §1: chọn 3 trong 5 nước đi | Tôi | Tôi tự chọn từ bảng 5 nước đi |
| §1: viết cột "Vì sao đây là nước đi lớn" và lý do chọn sản phẩm | AI (Claude Code) viết theo yêu cầu của tôi | Ý suy luận về nguyên nhân được ghi "giả định" |
| §2: câu JTBD và cách cũ | AI đề xuất phương án; tôi chọn, nêu cách cũ đã dùng và chỗ phiền nhất, duyệt câu JTBD chỉnh lại | Đối chiếu với trải nghiệm của tôi |
| §2: tìm review, nguồn và soạn bảng bốn lực | AI (Claude Code); tôi duyệt | AI mở trang nguồn đối chiếu, thấy blog không nêu tiếng Anh trong danh sách khóa có Explain My Answer nên ban đầu coi đây là chỗ còn thiếu. Tôi thử app thấy khóa tiếng Anh có tính năng này và góp ý phát âm, nên đã sửa §2 |
| §2: chọn lực mạnh nhất | Tôi chọn lực kéo; AI viết câu lý do | Tôi chọn sau khi xem bốn phương án kèm điểm yếu |
| §3: tìm bằng chứng cho 8 lớp và nước đi của hãng model | AI (Claude Code) | AI mở trang nguồn đối chiếu |
| §3: đề xuất nhãn bền hay bù model yếu, đánh giá khả năng chép, chỗ ghép khớp | AI đề xuất, tôi duyệt | Phần đánh giá được ghi rõ là đánh giá hoặc "giả định" |
| §3: kết luận độ dày và câu "sai nếu" | AI đề xuất câu và ngưỡng 10%; tôi chọn "Dày" | Câu "sai nếu" có thời hạn và ngưỡng số để kiểm được |
| §4: đề xuất dự đoán và lập luận | AI đề xuất hai phương án và viết lập luận; tôi chọn A, rồi đổi sang B sau khi kiểm | AI tìm trên web không thấy khóa tiếng Anh có phản hồi sửa lỗi bằng AI, nhưng tôi thử app thấy đã có cả hai dạng, nên bỏ dự đoán A |
| Kiểm lại toàn bộ link trong bài trước khi nộp | AI (Claude Code) | Ngày 30/11/2026 mở lại 20 link, dò từ khóa chính (ngày, con số, tên tính năng): đều tìm thấy. Dò từ khóa không thay cho việc đọc toàn bộ trang |
| Tự kiểm lại link và thử trên app | Tôi | Tôi mở hai thư cổ đông (§1), review Trustpilot (§2), bản ghi họp nhà đầu tư (§3) và blog Explain My Answer; thử khóa tiếng Anh trên app thì thấy cả Explain My Answer và góp ý phát âm, khác với phần AI viết trước đó |
