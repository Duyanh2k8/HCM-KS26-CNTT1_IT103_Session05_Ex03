# Sửa bảng điều phối hàng chờ khám bệnh và kiểm nội dung AI viết
[XEM BÀI LÀM Ở ĐÂY](https://www.figma.com/design/snGgvLhHjeb39gkS7LMvPq/Untitled?node-id=0-1&t=CXW52eSyl1EFiUzJ-1)

### Ảnh bước 4
<img width="1280" height="675" alt="image" src="https://github.com/user-attachments/assets/08474e2b-fdb3-4440-b548-ca1c122d73cd" />

- AI viết sai thẻ `Section/Queue` > `Card/Patient Q-002` > `Text/Fee Q-002`. AI đã viết sai đối tượng không có BHYT là 40.000đ thay vì 200.000đ theo quy tắc thu phí khám. Tôi đã sửa lại 40.000đ thành 200.000đ
- Prompt cho AI:
```
Quy tắc thu phí: Áp dụng phí khám 40.000đ nếu bệnh nhân có BHYT và 200.000đ nếu bệnh nhân không có BHYT.
```
