<div align="center">

<img src="assets/logo.png" alt="Logo Zalforce" width="112">

# Zalforce

**Quản lý nhiều tài khoản Zalo, Messenger và Telegram trong một ứng dụng Windows,<br>kèm CRM, chiến dịch, quy trình tự động, trợ lý AI và giao việc cho nhân viên.**

[![Phiên bản](https://img.shields.io/github/v/release/Kienduoc/zalforce?label=phi%C3%AAn%20b%E1%BA%A3n&color=0b57f0)](https://github.com/Kienduoc/zalforce/releases/latest)
[![Ngày phát hành](https://img.shields.io/github/release-date/Kienduoc/zalforce?label=ph%C3%A1t%20h%C3%A0nh&color=0b57f0)](https://github.com/Kienduoc/zalforce/releases)
![Windows 10/11 64-bit](https://img.shields.io/badge/Windows-10%20%7C%2011%20(64--bit)-0b57f0)
![Có gói Miễn phí](https://img.shields.io/badge/g%C3%B3i-Mi%E1%BB%85n%20ph%C3%AD%20%7C%20Pro-1f9d3a)

[**Tải bản mới nhất**](https://github.com/Kienduoc/zalforce/releases/latest) ·
[Tính năng](#tính-năng) ·
[Cài đặt](#cài-đặt) ·
[Gói](#gói-miễn-phí-và-gói-pro) ·
[Dữ liệu](#dữ-liệu-và-quyền-riêng-tư) ·
[Hỏi đáp](#hỏi-đáp) ·
[Liên hệ](#liên-hệ)

</div>

![Màn hình chính của Zalforce](assets/banner.png)

## Tính năng

![Tin nhắn từ Zalo, Messenger và Telegram đi vào Zalforce, nơi có hộp thư chung, CRM, quy trình tự động, trợ lý AI, quản lý nhân viên và báo cáo](assets/tinh-nang.png)

| Nhóm | Làm được gì |
| --- | --- |
| Hộp thư chung | Gộp hội thoại của nhiều tài khoản, tin nhắn nhanh, nhãn, ghi chú, lấy lại tin nhắn cũ từ điện thoại |
| CRM và chiến dịch | Danh bạ khách, lịch sử chăm sóc, gửi tin theo nhịp, thống kê từng chiến dịch |
| Quy trình tự động | Kéo thả điều kiện và hành động, chạy mô phỏng trước khi bật |
| Trợ lý AI | Gợi ý trả lời bằng khóa ChatGPT, Claude hoặc Gemini của bạn |
| Nhân viên | Phân quyền, giao việc, lịch làm việc, kết nối qua mạng nội bộ hoặc Internet |
| Kết nối | KiotViet, Sapo, Haravan, Nhanh.vn, Pancake POS, SePay, Casso, webhook và API |

> [!NOTE]
> Bản 27 chưa có WhatsApp và Instagram. Giao diện có tiếng Việt, tiếng Anh và tiếng Trung giản thể.

## Cài đặt

1. Mở [trang phát hành](https://github.com/Kienduoc/zalforce/releases/latest) và tải file `Zalforce-Setup-<phiên bản>.exe`.
2. Chạy file vừa tải, chọn thư mục cài.
3. Mở Zalforce, bấm **Thêm tài khoản** và đăng nhập kênh chat của bạn.

> [!IMPORTANT]
> Bộ cài chưa có chữ ký số nên Windows có thể hiện "Windows protected your PC". Chỉ tải từ trang phát hành của kho này và đối chiếu mã SHA-256 ghi ở đó. Khi mã khớp, bấm **More info**, rồi **Run anyway**.

<details>
<summary>Cách xem mã SHA-256 của file vừa tải</summary>

Mở PowerShell trong thư mục chứa file rồi chạy lệnh sau, thay đúng tên file:

```powershell
Get-FileHash .\Zalforce-Setup-27.0.4.exe -Algorithm SHA256
```

</details>

### Cập nhật

Từ bản 27.0.2, Zalforce tìm bản mới khi mở ứng dụng và mỗi giờ, rồi tự tải về. Muốn kiểm tra ngay, bấm **Kiểm tra cập nhật** cạnh số phiên bản ở góc trên. Bản mới được cài khi bạn bấm **Khởi động lại & cài đặt**, hoặc khi bạn thoát hẳn ứng dụng.

## Gói Miễn phí và gói Pro

![Gói Miễn phí: 3 tài khoản chat, 3 nhân viên, 30 việc đang mở, 300 lượt AI mỗi tháng. Gói Pro: tài khoản và nhân viên theo mã, việc và lượt AI không giới hạn. Ba bước lấy mã Pro: gửi mã máy, nhận mã, dán vào ứng dụng](assets/goi.png)

Từ bản 27.0.5, cài xong là dùng được gói Miễn phí, không giới hạn thời gian và không cần đăng ký. Bốn con số trong hình là giới hạn của gói này; các tính năng còn lại dùng như nhau ở cả hai gói. Trợ lý AI chạy bằng khóa của chính bạn tại nhà cung cấp AI, nên phí AI do nhà cung cấp đó tính.

Gói Pro mở giới hạn bằng mã kích hoạt. Mỗi máy cần một mã riêng. Bấm huy hiệu gói ở góc trên, hoặc mở **Cài đặt → Giới thiệu → Thanh toán & kích hoạt**, để xem mức đã dùng, lấy mã máy và nhập mã.

Máy nhân viên mở workspace của máy chủ thì số tài khoản chat, nhân viên và công việc tính theo gói của máy chủ. Điều khoản sử dụng đầy đủ nằm ở [EULA.md](EULA.md).

## Dữ liệu và quyền riêng tư

![Dữ liệu và phiên đăng nhập lưu trên máy bạn; ứng dụng chỉ nối tới kênh chat, GitHub và dịch vụ bạn tự bật](assets/du-lieu.png)

Zalforce không gửi thống kê sử dụng. Một số tài nguyên giao diện, như phông chữ và danh mục tỉnh thành, được tải từ dịch vụ công cộng. Khi bạn bật AI hoặc dịch tin nhắn, nội dung liên quan sẽ được gửi tới đúng nhà cung cấp bạn chọn.

## Hỏi đáp

<details>
<summary><b>Hết hạn Pro thì dữ liệu có mất không?</b></summary>

Không. Máy trở về gói Miễn phí, ứng dụng vẫn mở và dữ liệu giữ nguyên. Nếu máy đang có nhiều tài khoản chat hơn giới hạn, bạn chọn tài khoản nào tiếp tục kết nối; các tài khoản còn lại tạm dừng nhận và gửi tin, tin nhắn cũ vẫn xem được, và chạy lại khi có mã mới.

</details>

<details>
<summary><b>Tôi đang dùng thử 30 ngày ở bản cũ thì sao?</b></summary>

Máy đã chạy Zalforce lần đầu trước ngày 05/01/2027 vẫn dùng đầy đủ tính năng đủ 30 ngày, sau đó chuyển sang gói Miễn phí. Mã kích hoạt đã cấp vẫn dùng được đến hết hạn.

</details>

<details>
<summary><b>300 lượt AI được tính thế nào?</b></summary>

Mỗi lần Zalforce gọi trợ lý AI và nhận được trả lời là một lượt, kể cả trả lời tự động và quét công việc từ nhóm chat. Số lượt tính theo tháng dương lịch, về 0 vào ngày 1. Ứng dụng báo khi dùng tới 240 lượt và khi hết 300 lượt.

</details>

<details>
<summary><b>Đổi máy hoặc cài lại Windows thì sao?</b></summary>

Mã gắn với từng máy. Đổi máy hoặc cài lại Windows thường làm mã máy thay đổi, khi đó bạn gửi mã máy mới để được hỗ trợ.

</details>

<details>
<summary><b>Ứng dụng báo "Bản cài Zalforce trên máy này đã bị thay đổi" thì làm gì?</b></summary>

Từ bản 27.0.4, Zalforce tự kiểm tra các file của mình khi chạy. Thông báo này hiện khi một file của ứng dụng đã bị sửa hoặc hỏng. Hãy tải lại bộ cài từ [trang phát hành](https://github.com/Kienduoc/zalforce/releases/latest) rồi cài đè. Dữ liệu, tài khoản đã đăng nhập và mã kích hoạt được giữ nguyên.

</details>

<details>
<summary><b>Có bản cho macOS hoặc Linux không?</b></summary>

Hiện chỉ phát hành bản Windows 64-bit.

</details>

<details>
<summary><b>Tài khoản Zalo có bị hạn chế không?</b></summary>

Zalforce không phải ứng dụng chính thức của Zalo, Facebook hay Telegram. Gửi tin hàng loạt hoặc kết bạn quá nhanh có thể khiến tài khoản bị hạn chế theo quy định của từng nền tảng. Hãy giữ nhịp gửi vừa phải và chỉ nhắn cho người đã đồng ý nhận tin.

</details>

<details>
<summary><b>Kho này có mã nguồn không?</b></summary>

Không. Kho này chứa bộ cài, tài liệu và nơi nhận báo lỗi.

</details>

## Liên hệ

**Nguyễn Đức Kiên** · Điện thoại/Zalo: [0981 689 892](https://zalo.me/0981689892)

Báo lỗi hoặc góp ý tính năng tại [mục Issues](https://github.com/Kienduoc/zalforce/issues/new/choose). Xem thêm [lịch sử thay đổi](CHANGELOG.md), [hỗ trợ](SUPPORT.md) và [cách báo lỗ hổng bảo mật](SECURITY.md).

## Giấy phép và nguồn gốc

Bản quyền © 2026 Nguyễn Đức Kiên. Zalforce được xây dựng từ [Deplao 26.12.2](https://github.com/babyvibe/deplao-builder/tree/v26.12.2) của babyvibe, phát hành theo giấy phép MIT. Zalforce là sản phẩm độc lập, không do tác giả Deplao phát hành hay bảo trợ. Giấy phép của các thành phần đi kèm nằm trong [NOTICE.md](NOTICE.md).

Zalo, Facebook, Messenger, Telegram và các tên khác là nhãn hiệu của chủ sở hữu tương ứng.
