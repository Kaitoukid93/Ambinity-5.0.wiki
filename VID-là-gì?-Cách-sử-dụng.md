## Khái niệm
* VID là viết tắt của Virtual ID dùng để đánh số "ảo" cho từng mắt LED "thật"
* Sự cần thiết của VID đối với hiệu ứng ColorPalete (Sáng theo dải màu) là bắt buộc
* Theo mặc định nếu VID trùng với PID(Position ID) tức là trùng với vị trí thực tế của LED thì hiệu ứng sẽ chạy theo một đường tuyến tính
từ đầu đến cuối
* Nếu manipulate VID một cách thông minh sẽ cho ra các kiểu chạy đặc sắc dựa vào vị trí của các thiết bị đặt cạnh nhau
> Các thiết bị tận dụng tốt nhất VID là Fan, LED cạnh bàn hoặc các loại led ma trận do tổng chiều dài LED là rất lớn và tổng chiều dài thực tế cũng lớn
## Sử dụng
1. Vào thẻ của thiết bị cần điều chỉnh, chuyển chế độ sang Color Palette, nếu thiết bị có nhiều Output(đầu ra) thì chọn `Set all output` để đặt cho tất cả các LED được cắm vào
2. Chọn vào `Custom` ở mục `ORDER`, một của sổ sẽ bật ra
3. Cửa sổ sẽ hiển thị đầu ra hiện tại, để hiển thị các đầu ra khác thuộc thiết bị, chọn `Hiện tất cả đầu ra`
4. Nếu các thiết bị chồng chéo lên nhau là do chưa setup không gian (Surface), `truy cập Surface Editor để chỉnh lại`
5. Nhấn phím B sau đó trỏ vào từng LED để set VID
6. Thay đổi số VID sẽ thay đổ số đầu tiên khi trỏ vào LED, thay đổi khoảng cách sẽ thay đổi bước nhảy giữa các LED, khoảng cách càng lớn, hiệu ứng càng bao quát, khoảng cách càng nhỏ, hiệu ứng càng chi tiết (Zoom in, Zoom out)
