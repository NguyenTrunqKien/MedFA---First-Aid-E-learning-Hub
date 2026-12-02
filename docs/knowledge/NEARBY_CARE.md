# Cách trang Cơ sở y tế tìm địa điểm gần người dùng

Trang **Cơ sở y tế** nằm cạnh **Liên hệ** trên menu MedFA. Người dùng có thể tìm quanh vị trí thiết bị hoặc chọn một điểm trên bản đồ. Cấu hình mặc định dùng Leaflet với lớp nền Google Maps, yêu cầu nhãn tiếng Việt (`hl=vi`) và vùng Việt Nam (`gl=VN`) để hiển thị tên Hoàng Sa, Trường Sa. Danh mục cơ sở y tế gồm dữ liệu OpenStreetMap (OSM) và các điểm bổ sung tại TP.HCM cùng một số tỉnh lân cận, được đối chiếu trên Google Maps. Hai nút mở Google Maps hoạt động ngay cả khi dự án chưa cấu hình khóa Google. [Trang Cơ sở y tế](../../nearby-care.html)

## Từ vị trí đến danh sách kết quả

1. **Dùng vị trí hiện tại** yêu cầu quyền định vị của trình duyệt. Mở trang qua HTTPS hoặc localhost. Nếu người dùng từ chối quyền, họ vẫn có thể bấm **Chọn điểm trên bản đồ** rồi chọn vị trí cần tìm. Với bàn phím, dùng phím mũi tên để di chuyển bản đồ và nhấn Enter để chọn tâm.
2. Trang tìm trong bán kính **5 km** quanh điểm đã chọn. Người dùng có thể mở rộng đến **10 km**. Kéo hoặc thu phóng bản đồ chỉ thay đổi vùng nhìn. Muốn tìm quanh điểm khác, dùng lại nút chọn điểm.
3. Trang tính khoảng cách đường chim bay, bỏ các kết quả trùng tên cách nhau dưới 100 m và lấy tối đa **10 cơ sở** theo thứ tự gần nhất. Trên bản đồ, ghim đang chọn và các bệnh viện được ưu tiên khi thiếu chỗ hiển thị nhãn. Vì vậy số ghim nhìn thấy có thể ít hơn số mục trong danh sách.
4. Bấm tên cơ sở để đưa ghim về giữa, phóng gần và mở thẻ chi tiết. **Xem trên Google Maps** mở tọa độ của cơ sở. **Chỉ đường** dùng tọa độ đó làm đích đến. Nếu bản ghi có `id` (Google Place ID), cả hai liên kết dùng thêm ID để nhận diện đúng cơ sở, áp dụng cho cả danh mục bổ sung và chế độ Google Places. [Mã xử lý bản đồ và kết quả](../../js/nearby-care.js)

## Trang lấy dữ liệu ở đâu?

| Nguồn | Khi nào được dùng |
| --- | --- |
| Danh mục Việt Nam trong repo | Với điểm nằm trong vùng tra cứu Việt Nam, trang tải danh mục và lọc theo khoảng cách ngay trong trình duyệt. Khi đã tìm thấy cơ sở trong bán kính, trang dùng kết quả này. |
| Overpass | Khi điểm nằm ngoài vùng tra cứu, danh mục không tải được hoặc không có mục nào trong bán kính, trình duyệt gửi truy vấn theo tọa độ đến Overpass. Thời gian chờ tối đa là 8 giây. |
| Bản ghi OSM của từng cơ sở | Khi mở thẻ, trang dùng các thuộc tính đã nhận từ Overpass hoặc tra theo `osmId` của mục trong danh mục. Địa chỉ, điện thoại, giờ hoạt động, lối tiếp cận cho xe lăn và liên kết ảnh Wikimedia Commons xuất hiện khi có dữ liệu phù hợp. |

Bản danh mục hiện tại có **2.804 cơ sở**: **2.693 bản ghi gốc OSM** trích ngày **15/11/2026**, cộng **111 cơ sở mới** đối chiếu trên Google Maps ngày **02/12/2026**; ngoài ra, một bản ghi OSM được cập nhật tên nhưng vẫn giữ nguyên mã đối tượng. Tọa độ OSM của cơ sở dạng vùng là tâm khung bao, có thể khác vị trí cổng vào. Danh mục là bản lưu tĩnh. Khi thay dữ liệu, giữ các trường `name`, `type`, `lat`, `lng` và mã đối tượng `osmId` để thẻ chi tiết tiếp tục tra đúng cơ sở. `snapshot` ghi ngày bản xuất OSM; `supplements.verifiedOn` ghi ngày đối chiếu phần bổ sung. Dữ liệu OSM © OpenStreetMap contributors, theo ODbL 1.0; các trường bổ sung từ Google Maps có nguồn và điều khoản riêng trong `sourceLicenses`. [Danh mục MedFA](../../data/nearby-care-vn.json) · [Bản xuất HOT/HDX](https://data.humdata.org/dataset/hotosm_vnm_health_facilities) · [Giấy phép ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)

### Đợt bổ sung TP.HCM ngày 02/12/2026

- Đối chiếu **48 điểm ứng viên** trên Google Maps, thêm **5 bệnh viện** và **31 trạm y tế**; bỏ qua **11 điểm đã có** trong OSM. So sánh tên, chi nhánh và vị trí để không thêm lại cơ sở mang tên khác ở cùng địa điểm.
- Bệnh viện mới gồm **Hoàn Mỹ Sài Gòn**, **Đa khoa Quốc tế Sài Gòn**, **Vinmec Central Park**, **Hồng Đức II** và **Hồng Đức III**. Các điểm trạm tập trung tại Tân Bình, Bình Thạnh, Gò Vấp, Thủ Đức, Quận 1, Quận 6, Quận 11, Bình Tân và Dĩ An. Đây là đợt bổ sung có chọn lọc, chưa phải danh sách đầy đủ toàn thành phố.
- Cập nhật một bản ghi **Bệnh viện Ngọc Phú** tại 316C Phạm Hùng thành **Bệnh viện Đa khoa Tâm Anh - Quận 8**, giữ tên cũ trong `aliases` và giữ `osmId` để truy nguyên.
- Mỗi bản ghi bổ sung có `source`, `sourceUrl`, `verifiedOn`, tên, loại, địa chỉ và tọa độ. `id` được lưu khi Google Maps cung cấp Place ID; `tags.phone` được lưu khi có số liên hệ. Tọa độ lấy từ ghim địa điểm trên Google Maps, không lấy tâm khung nhìn (`@lat,lng`).
- Tên phường/quận trong một số hồ sơ Maps vẫn là tên cũ; không tự suy diễn tên hành chính mới. Không nhập đánh giá, ảnh, giờ mở cửa hoặc mặc định cơ sở có cấp cứu 24 giờ. Khi cập nhật bản xuất OSM, giữ lại các bản ghi bổ sung theo nguồn và kiểm tra trùng lại.

### Đợt bổ sung các tỉnh lân cận ngày 02/12/2026

- Thêm **8 bệnh viện** được đối chiếu trên Google Maps: 2 ở Bình Dương, 1 ở Đồng Nai, 3 ở Long An, 1 ở Tây Ninh và 1 ở Tiền Giang. Danh sách gồm Hoàn Mỹ Bình Dương, Medic - BD, Thuận Mỹ ITO Đồng Nai, Long An Segaero, Vạn An, Xuyên Á Long An, Xuyên Á Tây Ninh và Tâm Minh Đức.
- Trước khi thêm, so khớp tên và vị trí với danh mục OSM; bỏ các kết quả đã có, kể cả khi tên hiển thị trên Maps khác. Mỗi bản ghi mới có tọa độ lấy từ liên kết địa điểm trên Maps, Place ID, địa chỉ, nguồn và ngày đối chiếu; số điện thoại được lưu khi Maps hiển thị.
- Đây vẫn là lựa chọn các bệnh viện lớn, không phải kiểm kê đầy đủ TP.HCM hay các tỉnh lân cận. Khi cập nhật, tiếp tục kiểm tra thay đổi tên, cơ sở đã đóng cửa và điểm trùng với bản xuất OSM mới.

### Các lượt rà soát mở rộng ngày 02/12/2026

- Thêm **10 cơ sở** ở TP.HCM và vùng lân cận: Bệnh viện Bình Thạnh cơ sở 2, Bệnh viện Sante, Bệnh viện Đa khoa Củ Chi cơ sở 2, Medic City Hóc Môn, Trung tâm Y tế Dự phòng Cần Giờ, Thuận Mỹ TDM, Bệnh viện Phục hồi chức năng Bình Dương, cơ sở khám theo yêu cầu Long Khánh, Phòng khám Đa khoa Sài Gòn - Long Khánh và Phòng khám Ái Nghĩa Long Khánh.
- Rà thêm **35 cơ sở** tại Tân Uyên, Bến Cát, Dĩ An, Thủ Dầu Một, Trảng Bom, Đức Hòa, Cần Giuộc, Trảng Bàng, Gò Dầu, Cai Lậy, Gò Công và Phú Mỹ. Bổ sung các bệnh viện Bình Minh, Health Care Nam Tân Uyên, An Phước Sài Gòn, Phương Nam, Quân y 33, An Việt, Nam Anh và Hoàn Hảo; cùng các trung tâm y tế, trạm y tế, phòng khám, điểm tiêm chủng và xét nghiệm còn thiếu.
- Rà tiếp **15 cơ sở** tại Xuân Lộc, Định Quán, Bà Rịa, Tân An và Mỹ Tho, gồm cơ sở 2 Trung tâm Y tế Xuân Lộc, các trạm y tế xã ở Xuân Lộc, Phòng khám Việt Hương, hai bệnh viện mắt tại Bà Rịa, Bệnh viện Vạn An 1, Bệnh viện Mắt Tiền Giang và Trung tâm Y khoa Diag.
- Rà các quận ven TP.HCM và thành phố lân cận, thêm **7 cơ sở**: Trung tâm Y khoa Diag Quang Trung và Trung Chánh tại Hóc Môn, Phòng khám Đa khoa Nam Sài Gòn và phòng khám BS. Nguyễn Viết Minh Đức tại Bình Chánh, Bệnh viện Mắt Sài Gòn Biên Hòa, Phòng khám Đa khoa Đông Sài Gòn VSLĐ và Bệnh viện Mắt Sài Gòn Đồng Nai.
- Các lượt rà soát chỉ thêm ghim có Place ID và tọa độ địa điểm trên Maps; bỏ kết quả thú y, kết quả ở ngoài khu vực, pin cùng khuôn viên và cơ sở đã có trong danh mục. Danh sách vẫn là dữ liệu chọn lọc, không khẳng định đã bao phủ mọi cơ sở đang hoạt động.

## Cấu hình Google Maps nếu cần

Để trống thẻ meta `google-maps-browser-key` để dùng Leaflet. Nếu muốn hiển thị Google Maps và tìm bằng Google Places, bật **Maps JavaScript API** và **Places API (New)** cho project Google Cloud có thanh toán. Điền khóa trình duyệt vào thuộc tính `content` của thẻ meta, giới hạn khóa theo hai API và các tên miền hoặc cổng localhost được dùng. Việc mở liên kết Google Maps từ một thẻ cơ sở độc lập với lựa chọn này. [Cấu hình trong HTML](../../nearby-care.html) · [Hướng dẫn thiết lập của Google](https://developers.google.com/maps/documentation/javascript/get-api-key)

Lớp nền Leaflet hiện thử tải tile trực tiếp qua HTTPS từ `mt0`–`mt3.google.com`, theo cách được đề xuất trong ảnh tham khảo. Đây là endpoint không được Google công bố như một API tích hợp, có thể thay đổi hoặc ngừng phục vụ; khi triển khai chính thức cần chuyển sang API có khóa và tuân thủ yêu cầu sử dụng, ghi nguồn của nhà cung cấp. Chế độ Google Maps có khóa cũng đặt `language=vi&region=VN`, độc lập với ngôn ngữ trình duyệt. Vietbando là phương án thay thế khi có khóa dịch vụ. [Google localization](https://developers.google.com/maps/documentation/javascript/localization) · [Google Maps FAQ](https://developers.google.com/maps/faq) · [Đăng ký Vietbando](https://api.vietbando.com/Home/Help)

## Kiểm tra sau khi sửa

- **Định vị và chọn điểm.** Thử cả khi cho phép và từ chối quyền vị trí. Chọn một điểm gần Bệnh viện Chợ Rẫy và kiểm tra bán kính 5 km, sau đó mở rộng đến 10 km.
- **Danh sách và ghim.** Chọn một cơ sở ở cuối danh sách, kiểm tra bản đồ phóng đến đúng ghim, đóng thẻ rồi bấm lại cùng ghim. Thu nhỏ bản đồ để kiểm tra nhãn và cuộn danh sách để kiểm tra tiêu đề đứng yên.
- **Mạng và dữ liệu thiếu.** Bản đồ nền, tìm qua Overpass và tải chi tiết OSM là các yêu cầu riêng. Nếu thấy bản đồ nhưng danh sách báo lỗi, kiểm tra yêu cầu tải JSON hoặc Overpass trong Network. Nếu chỉ thiếu giờ hoạt động, kiểm tra trường `opening_hours` trên bản ghi OSM của địa điểm.
- **Giao diện.** Kiểm tra trên màn hình hẹp và đổi Việt–Anh sau khi đã có kết quả. Kiểu hiển thị, chuỗi giao diện và biểu tượng được quản lý riêng. [CSS](../../css/nearby-care.css) · [Bản dịch](../../js/translations.js) · [Biểu tượng](../../assets/icons/care.svg)
- **Tên quần đảo.** Thu nhỏ và di chuyển đến Hoàng Sa, Trường Sa; kiểm tra nhãn ở nhiều mức zoom và khi trình duyệt dùng tiếng Anh. Nhãn nằm trong ảnh tile của nhà cung cấp, không thể đổi bằng bản dịch giao diện.
