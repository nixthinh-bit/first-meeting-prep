# first-meeting-prep

[English](README.md) | **Tiếng Việt**

Một skill cho Claude Code giúp người làm sales chuẩn bị cho buổi họp đầu tiên với khách mới.

## Demo

Lệnh: `/first-meeting-prep Starlink Vietnam`, mục tiêu "qualify nhu cầu", chưa biết ai dự họp, chạy
với profile Lark.

[![Brief họp đầu cho Starlink Services Vietnam, đăng thành Lark Doc](assets/demo-brief.webp)](https://thinhle1.sg.larksuite.com/wiki/FwAywxCx3icColksNFAlaSEeg6c)

Mở [brief đầy đủ trên Lark Doc](https://thinhle1.sg.larksuite.com/wiki/FwAywxCx3icColksNFAlaSEeg6c)
hoặc đọc [bản Markdown](examples/starlink-first-meeting-brief.md). Hãy để ý cách brief xử lý chỗ
thiếu bằng chứng: chưa biết người dự họp nên nó liệt kê các vai trò cần xác định. Số nhân sự và đối
tác ghi "Not found in retrieved sources". Mỗi mục sản phẩm khớp là một giả thuyết kèm câu hỏi để
kiểm tra. Dữ kiện được lấy ngày 2026-10-10 và có thể đã cũ.

Bạn đưa tên một công ty. Skill đi research trên web, cho bạn thấy cái gì tìm được và cái gì không
tìm được, rồi viết một bản brief dài một đến hai trang để đọc trong năm phút trước giờ họp. Brief
nói về công ty đó là ai, vì sao họ nhận cuộc họp này lúc này, ai sẽ ngồi trong phòng, mở đầu thế nào,
nên hỏi gì, và cần chốt gì trước khi ra về.

Skill không gắn với sản phẩm nào. Mọi thứ về sản phẩm bạn bán nằm trong một file duy nhất là
`product-profile.md`. File này càng tốt thì phần "sản phẩm khớp ở đâu" và các câu hỏi qualify càng
sát. Không có file này skill vẫn chạy được ở chế độ chỉ research.

## Bắt đầu nhanh

```bash
git clone https://github.com/nixthinh-bit/first-meeting-prep ~/.claude/skills/first-meeting-prep
cd ~/.claude/skills/first-meeting-prep
cp product-profile.example.md product-profile.md    # hoặc bắt đầu từ profiles/lark.md
```

Sửa `product-profile.md` (hướng dẫn bên dưới), rồi trong Claude Code:

```
/first-meeting-prep Tên công ty
```

Skill chỉ hỏi những gì còn thiếu: pháp nhân và quốc gia nào, ai dự họp, và bạn muốn gì từ buổi họp.
Nó hiện bản nháp trong chat. Chưa có gì được lưu sang nơi khác khi bạn chưa duyệt.

## Thiết lập và cập nhật product profile

`product-profile.md` là nơi duy nhất sản phẩm của bạn xuất hiện. File nằm trong .gitignore nên cách
định vị của bạn không bị đẩy lên repo. Bạn bắt đầu từ một trong hai file:

| Bắt đầu từ | Khi nào |
|---|---|
| `product-profile.example.md` | Bạn bán sản phẩm khác Lark. Nó mô tả một sản phẩm giả lập để bạn thấy mỗi mục cần cụ thể đến đâu. |
| `profiles/lark.md` | Bạn bán Lark (Feishu). Một profile mẫu hoàn chỉnh, chỉ cần chỉnh lại. |

### Điền từng mục

| Mục | Viết gì | Thế nào là tốt |
|---|---|---|
| 1. Bạn bán gì | Một hai câu nêu tên sản phẩm và gói bán | Người lạ đọc vẫn biết đang bán cái gì |
| 2. Ai mua, ai dùng | Các vai trò, vai trong thương vụ, mỗi người quan tâm gì | Có cả người có thể chặn deal, không chỉ người ủng hộ |
| 3. Pain point bạn giải quyết | Bảng: dạng pain point, năng lực, kết quả được phép nói, bằng chứng được phép trích | Dạng pain point là thứ research có thể phát hiện (mở thêm điểm bán, vừa mở rộng, báo cáo thủ công), không phải cảm giác |
| 4. Giới hạn | Những gì khách hay tưởng bạn làm nhưng bạn không làm | Ít nhất ba mục thật thà. Mục này giữ cho brief không hứa quá |
| 5. Claim | Điều được nói và không được nói | Mỗi con số cho phép đều có nguồn |
| 6. Đối thủ | Gặp ai, định vị ra sao, không nên nói gì | Mỗi đối thủ có một câu định vị |
| 7. Khách đủ điều kiện | Các tiêu chí muốn làm rõ khi discovery | Mỗi tiêu chí biến được thành một câu hỏi |
| 8. Từ ngữ | Từ nên dùng, từ nên tránh | Khớp cách khách hàng nói, không phải lời quảng cáo |

Mục 3 là mục skill dựa vào nhiều nhất. Phần sản phẩm khớp trong brief chỉ được dùng các dòng của bảng
này, và chỉ khi research tìm thấy bằng chứng về pain point. Một dòng bạn không bảo vệ được thì xoá đi
còn hơn.

### Giữ cho nó luôn mới

Cập nhật profile khi có thay đổi, không cần theo lịch:

- Có tính năng, gói hoặc mức giá mới: sửa mục 1 và 3.
- Có case study mới: thêm vào cột bằng chứng. Claim không có nguồn có tên thì không được vào brief.
- Thua deal vì một đối thủ, hoặc biết thêm một giới hạn của sản phẩm: thêm vào mục 4 hoặc 6.
- Một brief trượt: tự hỏi mục nào đáng lẽ đã ngăn được, rồi sửa mục đó.

### Kiểm tra lại

Sau khi sửa, chạy skill với một công ty bạn hiểu rõ. Đọc phần 6 của brief. Nếu nó chỉ toàn ý chung
chung thì mục 3 còn mơ hồ. Nếu nó hứa điều bạn không làm thì thêm điều đó vào mục 4.

### Profile làm sẵn cho Lark

`profiles/lark.md` là profile mẫu cho người bán Lark (Feishu), viết từ hiểu biết công khai về sản
phẩm. Nó có sẵn các vai trò mua hàng, chín dạng pain point ghép với năng lực, các giới hạn thật thà
(ERP lõi, hệ thống của cơ quan nhà nước, giao dịch khối lượng lớn), điều được và không được claim,
các đối thủ hay gặp, và tiêu chí qualify. Cột bằng chứng cố ý để trống: hãy thay bằng các case study
mà công ty bạn đã duyệt. Dùng nguyên bản, hoặc làm khuôn mẫu cho sản phẩm của bạn.

## Kết quả nhận được

Một bản brief gồm tám phần: tóm tắt 60 giây, vì sao là lúc này, ai trong phòng họp, ba cách mở đầu,
các câu discovery theo thứ tự, sản phẩm khớp ở đâu, điều không nên nói, và bước tiếp theo cần chốt.
Mẫu nằm ở `references/brief-template.md`.

Cách skill giữ cho kết quả trung thực:
- Mọi con số, tên và ngày tháng đều có nguồn từ lần chạy này. Cái gì không kiểm chứng được thì ghi
  "Not found in retrieved sources."
- Cái gì chỉ là suy luận thì gắn nhãn **H** (giả thuyết) và kèm câu hỏi để kiểm tra.
- Câu hỏi đi trước, claim về sản phẩm đi sau và tối đa ba mục.
- Chỗ trống cũng là một kết quả. "Chưa xác định được ai giữ ngân sách" là thông tin sales làm được việc.

## Adapter giao nhận

Mặc định bản brief đã duyệt được ghi vào `briefs/<công-ty>-<ngày>.md`. Phần đẩy sang công cụ khác
nằm trong `adapters/`. Repo kèm sẵn một adapter cho Lark hoặc Feishu (tạo Doc qua lark-cli). Muốn
thêm Notion, Confluence, Google Docs hoặc email, hãy thêm một thư mục có file `ADAPTER.md` mô tả các
bước. Xem `adapters/README.md`.

## Cấu trúc

```
SKILL.md                    quy trình Claude làm theo
product-profile.example.md  mẫu chung cho product profile
profiles/lark.md            profile mẫu cho người bán Lark
references/
  brief-template.md         khuôn đầu ra
  research-playbook.md      các tầng nguồn, mẫu tìm kiếm, những cái bẫy hay gặp
  product-fit.md            cách viết phần "khớp ở đâu" từ profile của bạn
examples/                   một brief mẫu
adapters/                   các nơi giao nhận tuỳ chọn
```

## Giới hạn

- Skill dựa vào nguồn web công khai. Với công ty tư nhân thường có rất ít thông tin, và brief sẽ nói
  thẳng điều đó.
- Chất lượng tìm kiếm khác nhau theo quốc gia và ngôn ngữ. Cái gì sẽ được nhắc lại với khách thì
  nên kiểm tra lại.
- Skill không thay thế discovery. Việc của nó là làm cho mười phút đầu của buổi họp tốt hơn.

## Giấy phép

MIT. Xem `LICENSE`.
