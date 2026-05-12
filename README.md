# Bài tập 3 - Logic Đơn thuốc & Cascade

## Phân tích

`Prescription` là object cha, `PrescriptionDetail` là object con. Khi tạo một đơn thuốc mới, các detail bên trong cũng đang ở trạng thái transient, tức là chưa được Hibernate quản lý và chưa có khóa chính trong database.

Nếu gọi `session.save(prescription)` nhưng quan hệ `@OneToMany` không có cascade, Hibernate chỉ lưu `Prescription`. Các `PrescriptionDetail` vẫn chưa được lưu, trong khi chúng lại được tham chiếu bởi đơn thuốc. Vì vậy Hibernate có thể báo `TransientObjectException: object references an unsaved transient instance`.

Dùng `cascade = CascadeType.ALL` để thao tác trên đơn thuốc được lan xuống detail:

- `persist/save`: lưu đơn thuốc và tự lưu các detail.
- `merge`: cập nhật cả cha và con.
- `remove`: xóa đơn thuốc và xóa detail.

`orphanRemoval = true` giúp detail bị xóa khỏi collection cũng bị xóa thật khỏi database.

Nên dùng `FetchType.LAZY` cho danh sách chi tiết vì một đơn thuốc có thể có nhiều dòng. Khi chỉ xem thông tin đơn thuốc, Hibernate không cần tải ngay toàn bộ detail, tránh query nặng và tránh lấy dữ liệu không cần thiết.

## Thực thi

Mapping chính nằm ở:

- `src/main/java/com/re/ss13/bt3/entity/Prescription.java`
- `src/main/java/com/re/ss13/bt3/entity/PrescriptionDetail.java`
- `src/main/java/com/re/ss13/bt3/entity/Medicine.java`

## Sơ đồ luồng dữ liệu `session.save(prescription)`

```text
Java object
Prescription
  details[0] -> PrescriptionDetail -> Medicine đã tồn tại
  details[1] -> PrescriptionDetail -> Medicine đã tồn tại
       |
       v
session.save(prescription)
       |
       v
Hibernate kiểm tra Prescription là transient
       |
       v
INSERT INTO prescriptions (...)
       |
       v
CascadeType.ALL lan thao tác save xuống details
       |
       v
Mỗi PrescriptionDetail nhận prescription_id của đơn cha
       |
       v
INSERT INTO prescription_details (...)
       |
       v
commit transaction
```
