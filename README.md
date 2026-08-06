from textwrap import dedent
html=dedent("""
<!doctype html><html lang="vi"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>NCKH Dashboard</title>
<style>
body{margin:0;font-family:Inter,Arial,sans-serif;background:#f6f8fb;color:#1f2937}
header{background:#fff;position:sticky;top:0;padding:18px 32px;box-shadow:0 2px 10px rgba(0,0,0,.08)}
.wrap{max-width:1400px;margin:auto;padding:28px}
.hero{display:grid;grid-template-columns:2fr 1fr;gap:22px}
.card{background:#fff;border-radius:18px;padding:22px;box-shadow:0 4px 18px rgba(0,0,0,.06);margin-bottom:24px}
.grid{display:grid;grid-template-columns:1fr 1fr;gap:24px}
.member{min-height:760px}
h1,h2,h3{margin-top:0}
.badge{display:inline-block;background:#e8f1ff;padding:5px 10px;border-radius:99px}
textarea{width:100%;min-height:120px;border:1px solid #d8dee9;border-radius:10px;padding:10px;resize:vertical}
input[type=text]{width:100%;padding:8px;border:1px solid #d8dee9;border-radius:8px}
table{width:100%;border-collapse:collapse}
th,td{border:1px solid #e5e7eb;padding:8px;vertical-align:top}
th{background:#f8fafc}
.section{margin:18px 0}
.check{margin:10px 0}
</style></head><body>
<header><h1>📚 Greenwashing Research Workspace</h1>
<div class=badge>Meeting với GVHD • Deadline 08:00 sáng mai</div></header>
<div class=wrap>
<div class=hero>
<div class=card>
<h2>📌 Lưu ý của GVHD</h2>
<ul>
<li>Mọi đề xuất đều phải dựa trên nghiên cứu đã công bố.</li>
<li>Không tự thiết kế thang đo hay stimulus nếu không có cơ sở kế thừa.</li>
<li>Mỗi nhận định cần ghi rõ: Tác giả • Năm • DOI/Link.</li>
<li>Tập trung hướng <b>thực nghiệm → phân tích dữ liệu (SEM/Hồi quy...)</b>.</li>
</ul></div>
<div class=card>
<h2>🎯 Mục tiêu</h2>
<ol><li>Chốt đối tượng</li><li>Chốt thang đo</li><li>Thiết kế thực nghiệm</li><li>Phân tích dữ liệu</li><li>Tổng hợp báo cáo</li></ol>
</div></div>
<div class=grid>
""")
members=[
("TV1 – Lan Anh","Đối tượng khảo sát",
["Đối tượng","Tiêu chí chọn mẫu","Phạm vi","Phương pháp lấy mẫu","Cỡ mẫu","Cơ sở nghiên cứu"]),
("TV2 – Bửu","Thang đo & Bảng câu hỏi",
["Literature Review","PGW","Green Skepticism","Green Purchase Intention","Đối chiếu biến","Bảng thang đo"]),
("TV3 – Lộc","Phương pháp nghiên cứu & Euréka",
["Review nghiên cứu thực nghiệm","Cách chia nhóm","Stimulus","Đề xuất phương pháp","Thông tin Euréka"]),
("TV4 – Mai","Thiết kế thực nghiệm",
["Nghiên cứu tham khảo","Stimulus đề xuất","Quy trình khảo sát","Cách chia nhóm","Khác biệt giữa các nhóm","Đánh giá tính khả thi"]),
("TV5 – Minh","Phân tích & Tổng hợp",
["Review Regression/SEM","Cách đưa dữ liệu thực nghiệm vào mô hình","Nghiên cứu tham khảo","Đề xuất phân tích","Tổng hợp nhóm"])
]
for m,title,secs in members:
    html+=f'<div class="card member"><h2>{m}</h2><div class=badge>{title}</div>'
    for s in secs:
        html+=f'<div class=section><h3>{s}</h3><div class=check><input type=checkbox> Hoàn thành</div><input type=text placeholder="Tên bài báo / DOI / Link"><br><br><textarea placeholder="Ghi chú, tóm tắt, kết quả review..."></textarea></div>'
    html+='</div>'
html+="</div><div class='card'><h2>📚 Bảng tài liệu chung</h2><table><tr><th>Tên bài báo</th><th>Tác giả</th><th>Năm</th><th>DOI/Link</th><th>Ghi chú</th></tr>"
for i in range(8):
    html+="<tr><td></td><td></td><td></td><td></td><td></td></tr>"
html+="</table></div></div></body></html>"
path="/mnt/data/NCKH_Greenwashing_Research_Workspace_v2.html"
open(path,"w",encoding="utf8").write(html)
print(path)
