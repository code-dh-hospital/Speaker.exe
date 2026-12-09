<div align="center">

# Nhật ký thay đổi</div>

<div align="center" style="font-size:xx-small">(✨: Tính năng, chức năng mới. 🐛: Chỉnh lỗi. ☑: Giải quyết công việc, issue) </div>

#

## [v.1.26.1209.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612092-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612092-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612092-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành lại tính năng YEUCAU#1093 (bản v.1.26.1209.1 build xong nhưng link tải OneDrive / GoogleStorage / NasDHSolutions vẫn báo `Error: no valid parameter`): ô **Chọn loa phát** cho chọn nhiều loa (phân khu), ví dụ `91` + `92` dùng chung 1 loa; số gọi tại quầy của phân khu có file `{phân khu}_tiento_uutien.wav` thì đọc giọng ưu tiên (`{pk}_tiento_uutien` + STT + `{pk}_hauto_uutien` + số quầy), không có file thì gọi như hiện tại. Chọn 1 loa giữ nguyên cách gọi cũ.
- 🐛: Không đổi mã nguồn so với v.1.26.1208.0, chỉ build lại để có link tải.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1093#issuecomment-58276 (hdhiswork/YEUCAU#1093)
- 📗: Không đổi CSDL. Cấu hình phân khu ưu tiên = chép `92_tiento_uutien.wav`, `92_hauto_uutien.wav` (`94_*` cho khu 275) vào thư mục cài đặt Speaker. Mô tả: [Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md) ([Local Relative](../../Mo-ta-he-thong/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md))
- 📕: Speaker -> Chọn loa phát `91, 92` -> Register (Đăng ký KCB) bấm gọi số quầy 91 / 92.

## [v.1.26.1209.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612091-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612091-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612091-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành lại tính năng YEUCAU#1093 (bản v.1.26.1209.0 build xong nhưng link tải OneDrive / GoogleStorage / NasDHSolutions vẫn báo Error: no valid parameter): ô **Chọn loa phát** cho chọn nhiều loa (phân khu), ví dụ 91 + 92 dùng chung 1 loa; số gọi tại quầy của phân khu có file {phân khu}_tiento_uutien.wav thì đọc giọng ưu tiên ({pk}_tiento_uutien + STT + {pk}_hauto_uutien + số quầy), không có file thì gọi như hiện tại. Chọn 1 loa giữ nguyên cách gọi cũ.
- 🐛: Không đổi mã nguồn so với v.1.26.1208.0, chỉ build lại để có link tải.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1093#issuecomment-58116 (hdhiswork/YEUCAU#1093)
- 📗: Không đổi CSDL. Cấu hình phân khu ưu tiên = chép 92_tiento_uutien.wav, 92_hauto_uutien.wav (94_* cho khu 275) vào thư mục cài đặt Speaker. Mô tả: [Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md) ([Local Relative](../../Mo-ta-he-thong/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md))
- 📕: Speaker -> Chọn loa phát 91, 92 -> Register (Đăng ký KCB) bấm gọi số quầy 91 / 92.

## [v.1.26.1209.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612090-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612090-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612090-NasDHSolutions.json)</sup></sup></sub>
- ✨: Phát hành lại tính năng YEUCAU#1093 (bản v.1.26.1208.0 build xong nhưng link tải OneDrive / GoogleStorage / NasDHSolutions báo `Error: no valid parameter`): ô **Chọn loa phát** cho chọn nhiều loa (phân khu), ví dụ `91` + `92` dùng chung 1 loa; số gọi tại quầy của phân khu có file `{phân khu}_tiento_uutien.wav` thì đọc giọng ưu tiên (`{pk}_tiento_uutien` + STT + `{pk}_hauto_uutien` + số quầy), không có file thì gọi như hiện tại. Chọn 1 loa giữ nguyên cách gọi cũ.
- 🐛: Không đổi mã nguồn so với v.1.26.1208.0, chỉ build lại để có link tải.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1093#issuecomment-57930 (hdhiswork/YEUCAU#1093)
- 📗: Không đổi CSDL. Cấu hình phân khu ưu tiên = chép `92_tiento_uutien.wav`, `92_hauto_uutien.wav` (`94_*` cho khu 275) vào thư mục cài đặt Speaker. Mô tả: [Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md) ([Local Relative](../../Mo-ta-he-thong/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md))
- 📕: Speaker -> Chọn loa phát `91, 92` -> Register (Đăng ký KCB) bấm gọi số quầy 91 / 92.

## [v.1.26.1208.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612080-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612080-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12612080-NasDHSolutions.json)</sup></sup></sub>
- ✨: Speaker (`FrmMain`): ô **Chọn loa phát** cho chọn nhiều loa (phân khu), ví dụ `91` + `92` dùng chung 1 loa; lưu cấu hình máy dạng `91,92` (máy cũ lưu 1 loa vẫn đọc đúng); lấy hàng chờ `goibenh.loaphat IN (…)` theo thứ tự bấm gọi; nút xóa hàng chờ xóa mọi loa đã chọn. Tên file ghi âm ghép theo **phân khu của dòng gọi**; số gọi tại quầy (`Register`) có file `{phân khu}_tiento_uutien.wav` thì đọc giọng ưu tiên (`{pk}_tiento_uutien` + STT + `{pk}_hauto_uutien` + số quầy), không có file thì gọi như hiện tại. Chọn 1 loa giữ nguyên cách gọi cũ.
- 🐛: Không.
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/1093
- 📗: Chỉ sửa `Speaker` (`FrmMain.cs`, `FrmMain.Designer.cs`, `FrmMain.resx`: `cboLoa` thành `CheckedComboBox`). Không đổi CSDL, không sửa Register / Ordinal / DLL. Cấu hình phân khu ưu tiên = chép `92_tiento_uutien.wav`, `92_hauto_uutien.wav` (`94_*` cho khu 275) vào thư mục cài đặt Speaker. Mô tả: [Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md](https://github.com/dhhiswork/Mo-ta-he-thong/blob/main/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md) ([Local Relative](../../Mo-ta-he-thong/he-thong-so-thu-tu/Mo-ta-yeucau-1093-speaker-loa-phat-nhieu-phan-khu-uu-tien.md))
- 📕: Speaker -> Chọn loa phát `91, 92` -> Register (Đăng ký KCB) bấm gọi số quầy 91 / 92. Launcher `DebugIssues/Issue1093.Speaker_LoaPhatNhieuPhanKhu` Direct 21/21 ĐẠT (hàng chờ thử bằng BEGIN - INSERT - ROLLBACK):
  - ![Ô Chọn loa phát chọn nhiều: 91, 92](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1093/debug-image-speaker-frmmain-chon-nhieu-loa-phat.png)
  - ![Tên file ghi âm theo phân khu và hàng chờ nhiều phân khu](https://nnotmymmhysawugaoegv.supabase.co/storage/v1/object/public/image-debug/issues/issue-1093/debug-image-speaker-frmmain-ten-file-uu-tien-theo-phan-khu.png)

## [v.1.26.1007.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12610070-NasDHSolutions.json)</sup></sup></sub> <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12610070-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12610070-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12610070-NasDHSolutions.json)</sup></sup></sub>
- ✨: Tích hợp chuẩn hóa giao diện bản quyền DH.HIS Speaker (Gọi loa bệnh nhân) khi kích hoạt DHHIS_BANQUYEN
- 🐛: Đồng bộ nhận diện thương hiệu DH.HIS, thanh trạng thái 4 ô logoDH và tiêu đề Form Home
- ☑: https://i.dh-his.com/hdhiswork/DUAN/issues/34#issuecomment-47093 (hdhiswork/DUAN#34)
- 📗: Không thay đổi CSDL
- 📕: Chuẩn hóa nhận diện thương hiệu DH.HIS theo biến môi trường DHHIS_BANQUYEN = 1
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-statusbar-thanhtrangthai-dhhis.png)
![](https://xgtqkapnwmjscfabjeod.supabase.co/storage/v1/object/public/votranh415/issues/issue-34/debug-image-libraryapp-frmhome-tieude-12phanhe.png)

## [v.1.26.0120.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12601200-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12601200-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12601200-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Speaker chức năng gọi bệnh không phân biệt được bệnh nhân ưu tiên (BV Ô Môn)
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/695

## [v.1.26.0105.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12601050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12601050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12601050-NasDHSolutions.json)</sup></sup></sub>
- 🐛: Lỗi - Register, Speaker gọi bệnh không đúng theo cấu hình
- 🐛: Fix lỗi speaker đọc bị mất chữ
- ☑: https://i.dh-his.com/hdhiswork/LOI/issues/680

## [v.1.25.0413.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12504130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12504130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12504130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Thực hiện bắt chức năng gọi bệnh theo hạn key chức năng riêng.

## [v.1.25.0227.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502270-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502270-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502270-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Gọi bệnh vào phòng khám và hiển thị thêm thông tin đối với bệnh nhân ưu tiên
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/38

## [v.1.25.0213.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502130-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502130-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502130-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: Gọi bệnh tại Register cho chọn Loa phát riêng theo từng phân khu - BV Sa Đéc
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/42

![](https://i.imgur.com/Vy6URZz.png)

## [v.1.25.0204.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502040-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502040-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12502040-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu: - Mở chức năng lấy số thứ tự từ Kios cho Trung tâm y tế huyện Hồng Dân
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkios`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.1.25.0122.0]()
- ✨: Yêu cầu: - Mở chức năng lấy số thứ tự từ Kios cho Trung tâm y tế huyện Hồng Dân
- ✨: Sử dụng chức năng kiểm tra chức năng riêng để mở chức năng theo yêu cầu: `OTH.Adapter.Common.HisPrivateCode.MabvIsUsePrivateCodeBy` với key là `dhkios`
- ☑: https://i.dh-his.com/hdhiswork/YEUCAU/issues/31

## [v.1.25.0112.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12501121-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12501121-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12501121-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chỉnh lỗi gọi bệnh vào phòng làm cận lâm sàng

## [v.1.25.0112.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12501120-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12501120-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12501120-NasDHSolutions.json)</sup></sup></sub>
- ✨: Chỉnh lỗi gọi bệnh vào phòng làm cận lâm sàng.

## [v.1.24.1231.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412311-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412311-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412311-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh tốc độ gọi bệnh (BV Tam Phúc)

## [v.1.24.1231.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412310-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412310-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412310-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh tốc độ gọi bệnh.

## [v.1.24.1229.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412291-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412291-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412291-NasDHSolutions.json)</sup></sup></sub>
- ✨: Hiệu chỉnh tốc độ đọc giảm khoảng thời gian dừng.

## [v.1.24.1229.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412290-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412290-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412290-NasDHSolutions.json)</sup></sup></sub>
- ✨: Cập nhật Speaker hỗ trợ năm 2025

## [v.1.24.1225.2]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412252-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412252-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412252-NasDHSolutions.json)</sup></sup></sub>
- 🐛: thăng thời gian delay khi đọc

## [v.1.24.1225.1]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412251-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412251-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412251-NasDHSolutions.json)</sup></sup></sub>
- 🐛: thăng thời gian delay khi đọc

## [v.1.24.1225.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412250-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412250-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412250-NasDHSolutions.json)</sup></sup></sub>
- 🐛: thăng thời gian delay khi đọc

## [v.1.24.1218.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412180-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412180-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412180-NasDHSolutions.json)</sup></sup></sub>
✨: Yêu cầu - Triển khai Kios TTYT quận Cái Răng
✨: Mở chức năng gọi bệnh trên Speaker với mabvbh = 92006
☑: https://github.com/dhhiswork/YeuCau/issues/42

## [v.1.24.1214.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412140-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412140-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412140-NasDHSolutions.json)</sup></sup></sub>
push test

## [v.1.24.1205.0]() <sub><sup><sup>[⬇️OneDrive](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412050-OneDrive.json) [⬇️GoogleStorage](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412050-GoogleStorage.json) [⬇️NasDHSolutions](https://code-dh-hospital.github.io/directTo/?&redirect_url=https%3A%2F%2Fo-dh-007-default-rtdb.asia-southeast1.firebasedatabase.app%2FdirectTo%2FSpeakerexe%2F12412050-NasDHSolutions.json)</sup></sup></sub>
- ✨: Yêu cầu - Triển khai Kios và phát thuốc hiển thị ra Tivi Bệnh viện Tâm Phúc
- ✨: Mở chức năng nhận bệnh trên Speaker với `mabvbh = 60152`
- ☑: https://github.com/dhhiswork/YeuCau/issues/34

## [v.1.24.1021.1]()
- ✨: Yêu cầu - Hỗ trợ thay đổi cách gọi bệnh nhân vào quầy tiếp nhận và vào phòng khám
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/707

## [v.1.24.1021.0]()
push test

## [v.1.24.0926.0]()
- ✨: Mở chức năng gọi bệnh tại phòng khám - BV Sa Đéc
![](https://i.imgur.com/PGcWAY4.png)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/660

## [v.1.24.0924.1]()
- 🐛: Cấu hình loa phát 91 để gọi chung cho 23 phân khu 91,92 BV Thốt Nốt (push lại)
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/649

## [v.1.24.0924.0]()
- 🐛: Cấu hình loa phát 91 để gọi chung cho 23 phân khu 91,92 BV Thốt Nốt
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.1.24.0923.0]()
- 🐛: Cấu hình loa phát 91 để gọi chung cho 3 phân khu 91,92,93 BV Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.1.24.0920.0]()
- ✨: Mở chức năng gọi bệnh cho BV BV Thốt Nốt
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/649

## [v.1.24.0919.0]()
- ✨: Mở chức năng gọi bệnh cho BV Sa Đéc
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/648

## [v.1.24.0606.4]()
- 🐛: fix lỗi không gọi được khi cấu hình theo loa phát
- 📕: Chỉnh sửa SQL lấy thông tin từ bảng current.goibenh

## [v.1.24.0606.3]()
- 🐛: fix lỗi không gọi được khi cấu hình theo loa phát
- 📕: Chỉnh sửa SQL lấy thông tin từ bảng current.goibenh
    sql ban đầu  :  sql = sql + " module in (" + this.sModule + ") ";
    sql thay đổi :	 sql = sql + " module in ('" + this.sModule + "') ";

## [v.1.24.0606.2]()
- 🐛: fix lỗi không gọi được khi cấu hình theo loa phát
- 📕: Chỉnh sửa SQL lấy thông tin từ bảng current.goibenh
   * sql ban đầu  :  sql = sql + " module in (" + this.sModule + ") ";
   * sql thay đổi :	 sql = sql + " module in ('" + this.sModule + "') ";

## [v.1.24.0606.1]()
- 🐛: fix lỗi không gọi được khi cấu hình theo loa phát
- 📕: Chỉnh sửa SQL lấy thông tin từ bảng current.goibenh
   * sql ban đầu  :  sql = sql + " module in (" + this.sModule + ") ";
   * sql thay đổi :	 sql = sql + " module in ('" + this.sModule + "') ";

## [v.1.24.0606.0]()
- 🐛: fix lỗi không gọi được khi cấu hình theo loa phát
- 📕: Chỉnh sửa SQL lấy thông tin từ bảng current.goibenh
   * sql ban đầu  :  sql = sql + " module in (" + this.sModule + ") ";
   * sql thay đổi :	 sql = sql + " module in ('" + this.sModule + "') ";

## [v.1.24.0605.0]()
- 🐛: Update thời gian đọc đối với gọi bệnh nhân ưu tiên
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0604.0]()
- ✨: Cập nhật chức năng gọi bệnh bằng dll DH.GoiBenh.dll
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368

## [v.1.24.0526.0]()
- ✨: Thêm chức năng gọi bệnh cho Trà Cú
- ☑: https://github.com/dh-hos/To_Lap_Trinh/issues/368