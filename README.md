# BTL-PTUD_TREN_TBDD <br>
# MÔN: PHÁT TRIỂN ỨNG DỤNG TRÊN THIẾT BỊ DI ĐỘNG - TEE0419 <br>
# Họ tên: Lê Tuấn Anh <br>
# MSSV: k225480106001 <br>
# Lớp: K58KMT <br>
### PHẦN 1: ỨNG DỤNG TRÊN MIT APP INVENTOR <br>
## 1.1. Giới thiệu <br>
MIT App Inventor là công cụ lập trình trực quan (visual programming) cho phép tạo ứng dụng Android bằng cách kéo thả các thành phần giao diện và ghép các khối lệnh (block) mà không cần viết code truyền thống. <br>

Link truy cập: https://ai2.appinventor.mit.edu <br>

## 1.2. Mô tả App <br>
App gồm 3 Screen:<br>
<img width="926" height="223" alt="image" src="https://github.com/user-attachments/assets/ebdb2cbf-0bb3-4893-b91c-c70d4f9cbb05" /> <br>

## 1.3. Thanh công cụ có gì? <br>
Giao diện MIT App Inventor gồm các thành phần chính:<br>
<img width="1047" height="329" alt="image" src="https://github.com/user-attachments/assets/bca2cc01-9f78-4856-a2e1-a1543b45d2e2" /><br>

## 1.4. Kéo thả + Thay đổi thuộc tính<br>
Quy trình kéo thả:<br>
1 Chọn component từ Palette (ví dụ: Button, Label, TextBox)<br>
2 Kéo (drag) component đó và thả (drop) vào vùng Viewer (màn hình điện thoại)<br>
3 Component sẽ xuất hiện trên giao diện và được thêm vào cây Components<br>
Thay đổi thuộc tính:<br>
- Click chọn component trong Viewer hoặc Components<br>
- Nhìn sang bảng Properties bên phải<br>
- Chỉnh sửa các thuộc tính: Text (nội dung), FontSize (cỡ chữ), TextColor (màu chữ), BackgroundColor (màu nền), Width/Height (kích thước), Image (hình ảnh)...<br>
Mục đích: Thiết kế giao diện ứng dụng một cách trực quan, không cần viết code XML hay CSS.<br>

## 1.5. Block - Lập trình bằng khối lệnh<br>
Bản chất việc kéo thả Block:<br>
- Chuyển sang chế độ Blocks (nút góc trên bên phải)<br>
- Mỗi block đại diện cho một lệnh/hàm/sự kiện/giá trị trong lập trình<br>
- Các block được ghép nối với nhau như các mảnh puzzle để tạo thành logic chương trình<br>
- Hình dạng block quy định cách ghép: block sự kiện (màu vàng) chứa block lệnh bên trong, block giá trị (màu xanh/hồng) gắn vào chỗ trống của block lệnh<br>
Ví dụ block đã sử dụng trong app:<br>
<img width="692" height="359" alt="image" src="https://github.com/user-attachments/assets/656ea50e-e1ac-4a99-bd7b-9e234b266f0a" /><br>

when Button1.Click do<br>
    open another screen screenName "GiaiToan"<br>
when ButtonGiai.Click do<br>
    if (TextBox1.Text = 0) and (TextBox2.Text = 0) then<br>
        set LabelKetQua.Text to "Phương trình vô số nghiệm"<br>
    else if (TextBox1.Text = 0) then<br>
        set LabelKetQua.Text to "Phương trình vô nghiệm"<br>
    else<br>
        set LabelKetQua.Text to join("x = ", (-1 * TextBox2.Text) / TextBox1.Text)<br>
        
## 1.6. Ưu điểm so với viết code<br>
<img width="1162" height="380" alt="image" src="https://github.com/user-attachments/assets/e4d2529b-dfce-4250-ad25-77392a8f3ead" /><br>

## 1.7. Nhược điểm so với viết code<br>
<img width="820" height="315" alt="image" src="https://github.com/user-attachments/assets/957e1c43-548c-45d3-bb65-efd3af604819" /><br>

## 1.8. Backpack - Copy/Paste Block<br>
- Backpack là biểu tượng hình cặp sách ở góc trên bên phải trong chế độ Blocks<br>
- Cách sử dụng:<br>
Kéo block cần copy vào biểu tượng Backpack<br>
Chuyển sang screen khác hoặc project khác<br>
Mở Backpack và kéo block ra<br>
- Lợi ích: Tái sử dụng logic giữa các screen hoặc project, tiết kiệm thời gian<br>

## 1.9. Kết quả chạy trên thiết bị thực tế<br>
Dưới đây là các hình ảnh kiểm thử ứng dụng MIT App Inventor chạy trên điện thoại:<br>

# 1. Màn hình About:<br>
<img width="459" height="994" alt="image" src="https://github.com/user-attachments/assets/08da88df-c127-4a8c-b42a-aad8b097f669" /><br>

# 2. Màn hình Giải toán:<br>
<img width="487" height="1056" alt="image" src="https://github.com/user-attachments/assets/aac82218-9245-4522-b41e-0aaf7e30c516" /><br>

# 3. Màn hình WebView:<br>
<img width="502" height="1087" alt="image" src="https://github.com/user-attachments/assets/2b8a1ef4-7106-4d24-be28-b413b6800ee9" /><br>

## các bước làm bài.<br>
# Bước 1: Tạo project mới.<br>
<img width="440" height="338" alt="image" src="https://github.com/user-attachments/assets/2b2091f8-be7d-4647-a2d7-b5337eb82fdc" /><br>

# Bước 2: giới thiệu bản thân <br>
# 1. Upload ảnh :<br>
- Nhìn cột phải dưới → mục Media → nhấn Upload File<br>
- Chọn ảnh của bạn từ máy tính → nhấn OK<br>
- Thấy tên file ảnh hiện ra trong Media (như ảnh 1 thấy IMG_6166.JPG)<br>

# 2. Kéo component Image:<br>
- Palette (cột trái) → mục User Interface → kéo Image thả vào Viewer<br>
- Nhìn Properties (cột phải): <br>
+ Picture → click vào → chọn file ảnh vừa upload<br>
+ Width = Fill parent<br>
+ Height = 330 pixels<br>
<img width="769" height="375" alt="image" src="https://github.com/user-attachments/assets/619b8e45-c787-4f38-aa12-baf41f50e41e" /><br>

# Bước 2.1: Kéo Label tên<br>
- Kéo Label từ Palette → thả vào Viewer (bên dưới ảnh)<br>
- Properties: <br>
+ Text = Lê Tuấn Anh<br>
+ FontBold = tick vào<br>
+ FontSize = 14<br>
+ TextAlignment = center : 1<br>
+ Width = Fill parent<br>
<img width="732" height="361" alt="image" src="https://github.com/user-attachments/assets/257b457e-4a72-48d7-a6bb-cbb3e5ce9ddf" /><br>

# Bước 2.2: Kéo 2 Button<br>
- Button 1:<br>
+ Kéo Button → thả vào Viewer<br>
+ Properties → Text = Giải toán  <br>
+ Width = Fill parent<br>
- Button 2:<br>
+ Kéo Button nữa → thả vào<br>
+ Text = WebViewScreen<br>
+ Width = Fill parent<br>
<img width="692" height="342" alt="image" src="https://github.com/user-attachments/assets/b15d10a3-32ac-4644-b6c3-3e9f8d97b853" /><br>

# Bước 3: Tạo Screen GiaiToan<br>
Screens ấn + sau đó nhập: GiaiToan<br>

# 3.1 Tạo tiêu đề<br>
Từ User Interface kéo Label vào màn hình.<br>
Thiết lập:<br>
Text= Giải phương trình ax + b = 0<br>
Width= Fill Parent<br>
TextAlignment= Center<br>
FontBold= tích<br>
FontSize= 17<br>

# 3.2 Tạo hàng nhập A<br>
- Kéo Horizontal Arrangement<br>
Bên trái: Layout → Horizontal Arrangement Kéo vào dưới tiêu đề.<br>
Thiết lập:<br>
Width= Fill Parent<br>
- Thêm Label<br>
Kéo Label vào bên trong Horizontal Arrangement.<br>
Thiết lập:<br>
Text= nhập A<br>
Width= 60 Pixels<br>
- Thêm TextBox<br>
Kéo TextBox vào cùng Horizontal Arrangement.<br>
Thiết lập:<br>
Width= Fill Parent<br>
Hint= Nhập A<br>

# 3.3 Tạo hàng nhập B<br>
Lặp lại bước trên.<br>
Horizontal Arrangement thứ 2<br>
Bên trong gồm:<br>
Label<br>
Text = nhập B<br>
Width = 60 Pixels<br>
TextBox<br>
Hint = Nhập B<br>
Width = Fill Parent<br>

# 3.4 Tạo nút Giải phương trình<br>
Kéo:<br>
Button<br>
xuống dưới.<br>
Thiết lập:<br>
Text= iải phương trình<br>
Width= Fill Parent<br>
Height= 50 Pixels<br>

# 3.5 Tạo Label kết quả<br>
Kéo thêm Label.<br>
Thiết lập:<br>
Text= ết quả sẽ hiển thị ở đây<br>
TextColor= Đỏ<br>
FontBol= tích<br>
Width= Fill Parent<br>
<img width="692" height="347" alt="image" src="https://github.com/user-attachments/assets/6390ee2f-0c13-418d-b9cc-ca13ff7d5153" /><br>

# Bước 4: tạo  WebViewScreen<br>
<img width="691" height="336" alt="image" src="https://github.com/user-attachments/assets/77a893f4-ca34-4469-916b-175249c6cb43" /><br>

# Bước 5: tạo block cho about<br>
<img width="692" height="359" alt="image" src="https://github.com/user-attachments/assets/eb0e9df1-7cf1-47d4-859c-12117b85b4e2" /><br>

# Bước 6: tạo block cho giải toán<br>
<img width="692" height="412" alt="image" src="https://github.com/user-attachments/assets/49b2b8e8-8df8-4b6f-89b6-930eb108209b" /><br>

# bước 7: truy cập webview trên điện thoại<br>
<img width="475" height="1029" alt="image" src="https://github.com/user-attachments/assets/be7208fd-d319-4850-934d-1711f4e0e6c7" /><br>

# Dưới đây là các hình ảnh kiểm thử ứng dụng MIT App Inventor chạy trên điện thoại:<br>
# 1. Màn hình About:<br>
<img width="459" height="994" alt="image" src="https://github.com/user-attachments/assets/16f02ae6-2446-4166-b7b1-21440e8f47dc" /><br>

# 2.Màn hình Giải toán:<br>
<img width="487" height="1056" alt="image" src="https://github.com/user-attachments/assets/f1a17fd6-315f-4e0a-9d9d-daf3b8f2e068" /><br>

# 3.Màn hình WebView:<br>
<img width="502" height="1087" alt="image" src="https://github.com/user-attachments/assets/3b23d1ee-5aa4-4bea-b21a-62dd7fef9e63" /><br>


### PHẦN 2: ỨNG DỤNG TRÊN ANDROID STUDIO<br>
## 2.1. Android Manifest.xml<br>
# 1.1 Chức năng của AndroidManifest.xml<br>
AndroidManifest.xml là tệp cấu hình quan trọng nhất của một ứng dụng Android. Tệp này cung cấp cho hệ điều hành Android các thông tin cần thiết để quản lý và vận hành ứng dụng.<br>
Các chức năng chính của AndroidManifest.xml bao gồm:<br>
- Khai báo tên gói (Package Name) của ứng dụng.<br>
- Khai báo các Activity, Service, Broadcast Receiver và Content Provider.<br>
- Xác định Activity khởi động khi ứng dụng được mở.<br>
- Khai báo các quyền (Permissions) mà ứng dụng cần sử dụng.<br>
- Thiết lập biểu tượng, giao diện và chủ đề (Theme) của ứng dụng.<br>
- Khai báo các tính năng phần cứng hoặc phần mềm mà ứng dụng yêu cầu.<br>
Trong ứng dụng bài tập lớn này, AndroidManifest.xml được sử dụng để:<br>
- Khai báo các Activity gồm:<br>
+ MainActivity<br>
+ PA_BanThan<br>
+ GiaiToan<br>
+ WebView<br>
- Xác định màn hình khởi động của ứng dụng.<br>
- Cấp quyền truy cập Internet để gửi dữ liệu JSON lên API và hiển thị trang web trong WebView.<br>

# 1.2 Cách khai báo và xin quyền ứng dụng<br>
Android áp dụng cơ chế phân quyền nhằm bảo vệ dữ liệu và quyền riêng tư của người dùng. Mỗi ứng dụng chỉ được sử dụng các tài nguyên mà nó đã được cấp quyền.<br>

# Có hai nhóm quyền chính:<br>
# a. Normal Permissions<br>
Là các quyền ít ảnh hưởng đến dữ liệu người dùng và được cấp tự động khi cài đặt ứng dụng.<br>
# Ví dụ:<br>
+ INTERNET<br>
+ ACCESS_NETWORK_STATE<br>
+ VIBRATE<br>
Khai báo:<br>
<uses-permission android:name="android.permission.INTERNET"/><br>
Trong đề tài này, quyền INTERNET được sử dụng để:<br>
+ Gửi dữ liệu JSON đến API.<br>
+ Nhận dữ liệu phản hồi từ máy chủ.<br>
+ Hiển thị trang web bằng WebView.<br>

# b. Dangerous Permissions<br>
Là các quyền liên quan đến dữ liệu cá nhân và cần được người dùng chấp thuận khi ứng dụng đang chạy.<br>
# Ví dụ:<br>
+ CAMERA<br>
+ RECORD_AUDIO<br>
+ READ_CONTACTS<br>
+ ACCESS_FINE_LOCATION<br>
Khai báo trong AndroidManifest.xml:<br>
<uses-permission android:name="android.permission.CAMERA"/><br>
Sau đó phải yêu cầu người dùng cấp quyền trong lúc chạy ứng dụng.<br>

# 1.3 Kiểm tra quyền trong code Java<br>
Từ Android 6.0 (API Level 23), các quyền thuộc nhóm Dangerous Permissions phải được kiểm tra và yêu cầu cấp quyền trong quá trình chạy ứng dụng.<br>

# Quy trình thực hiện gồm:<br>
# Bước 1: Kiểm tra quyền<br>
if (ContextCompat.checkSelfPermission(<br>
        this,<br>
        Manifest.permission.CAMERA)<br>
        != PackageManager.PERMISSION_GRANTED) {<br>

}<br>
Nếu kết quả khác PERMISSION_GRANTED nghĩa là ứng dụng chưa được cấp quyền.<br>

# Bước 2: Yêu cầu cấp quyền<br>
ActivityCompat.requestPermissions(<br>
        this,<br>
        new String[]{<br>
                Manifest.permission.CAMERA<br>
        },<br>
        100);<br>
Hệ thống sẽ hiển thị hộp thoại xin phép người dùng.<br>

# Bước 3: Nhận kết quả<br>
@Override<br>
public void onRequestPermissionsResult(<br>
        int requestCode,<br>
        String[] permissions,<br>
        int[] grantResults) {<br>

    super.onRequestPermissionsResult(<br>
            requestCode,<br>
            permissions,<br>
            grantResults);<br>

    if (requestCode == 100) {<br>

        if (grantResults.length > 0 &&<br>
                grantResults[0]<br>
                        == PackageManager.PERMISSION_GRANTED) {<br>

            Toast.makeText(<br>
                    this,<br>
                    "Đã cấp quyền",<br>
                    Toast.LENGTH_SHORT<br>
            ).show();<br>

        } else {<br>

            Toast.makeText(<br>
                    this,<br>
                    "Từ chối quyền",<br>
                    Toast.LENGTH_SHORT<br>
            ).show();<br>
        }<br>
    }<br>
}<br>
Trong ứng dụng bài tập lớn này, quyền INTERNET thuộc nhóm Normal Permission nên chỉ cần khai báo trong AndroidManifest.xml và không cần xử lý Runtime Permission.<br>
Tuy nhiên, việc tìm hiểu cơ chế Runtime Permission là cần thiết để phát triển các ứng dụng sử dụng camera, vị trí GPS hoặc bộ nhớ thiết bị trong tương lai.<br>

# 2.Vòng đời ứng dụng Android (Activity Lifecycle)<br>
# 2.1 Các trạng thái trong vòng đời ứng dụng<br>
Android quản lý mỗi Activity thông qua các trạng thái sau:<br>
<img width="762" height="644" alt="image" src="https://github.com/user-attachments/assets/8aff5be2-c05a-4042-94c5-dc43c63c0ad3" /><br>
<img width="214" height="503" alt="image" src="https://github.com/user-attachments/assets/28354710-eb04-429d-a0aa-0841eaa06e13" /><br>

# 2.2 Vai trò của hàm onCreate()<br>
onCreate() là hàm được gọi đầu tiên khi Activity được tạo.<br>
Chức năng chính:<br>
+ Khởi tạo giao diện bằng setContentView(). <br>
+ Liên kết các thành phần giao diện với mã Java bằng findViewById(). <br>
+ Khởi tạo dữ liệu ban đầu. <br>
+ Gán các sự kiện cho Button, EditText, WebView,...<br>

# 3.Giao diện (XML Layout) và Resource Reference<br>
# 3.1. Cấu trúc Layout và các đối tượng chứa (Container/Gravity)<br>
- Layout là thành phần dùng để sắp xếp các đối tượng giao diện. <br>
- Một số Layout phổ biến: <br>
+ LinearLayout: sắp xếp theo hàng hoặc cột. <br>
+ RelativeLayout: sắp xếp theo vị trí tương đối. <br>
+ ConstraintLayout: bố cục linh hoạt, tối ưu hiệu năng. <br>
- Thuộc tính gravity dùng để căn chỉnh vị trí các thành phần trong Layout. <br>

# 3.2. Tham chiếu biến (Reference) thay vì Hardcode<br>
- Android sử dụng Resource ID để tham chiếu đến giao diện và tài nguyên. <br>
- Tránh viết cứng (Hardcode) dữ liệu trong mã nguồn. <br>
- Truy cập đối tượng bằng: <br>
Button btn = findViewById(R.id.btnSolve);<br>
- Giúp mã nguồn dễ bảo trì và tái sử dụng.<br>

# 3.3. Cơ chế tự động điều chỉnh theo Location, Language, Theme<br>
- Android hỗ trợ nhiều ngôn ngữ thông qua thư mục values. <br>
- Tự động thay đổi nội dung theo ngôn ngữ thiết bị. <br>
- Hỗ trợ chế độ sáng/tối (Light/Dark Theme). <br>
- Tự động điều chỉnh giao diện theo kích thước màn hình và khu vực người dùng. <br>

# 4. Xử lý sự kiện (Event) trong Android<br>
# 4.1. Tương tác với Layout từ Code<br>
- Sử dụng findViewById() để liên kết giao diện với mã Java. <br>
- Cho phép đọc dữ liệu, thay đổi nội dung hoặc xử lý tương tác người dùng. <br>
# Ví dụ:<br>
TextView txt = findViewById(R.id.txtResult);<br>

# 4.2. Hai cách viết code xử lý sự kiện (Click Button, Text...)<br>
# Cách 1: Anonymous Listener<br>
btnSolve.setOnClickListener(v -> {
    solveEquation();
});

# Cách 2: Activity implements OnClickListener<br>
public class MainActivity extends AppCompatActivity
        implements View.OnClickListener
- Phù hợp khi xử lý nhiều sự kiện trong cùng một Activity.<br>

# 5. Thư mục Assets trong Android<br>
# 5.1. Khái niệm và đặc điểm của Assets<br>
- Thư mục assets dùng để lưu các tệp dữ liệu đi kèm ứng dụng. <br>
- Có thể chứa: <br>
+ File JSON <br>
+ File TXT <br>
+ HTML <br>
+ Hình ảnh <br>
+ Âm thanh <br>
- Các tệp trong Assets không được biên dịch thành Resource ID.<br>

# 5.2. Cú pháp truy cập và lợi ích của ứng dụng Offline<br>
Truy cập tệp trong Assets:<br>
InputStream is =
        getAssets().open("data.json");
        
# Lợi ích:<br>
- Dữ liệu được lưu sẵn trong ứng dụng. <br>
- Không cần Internet để sử dụng. <br>
- Tăng tốc độ truy xuất dữ liệu. <br>
- Phù hợp với các ứng dụng từ điển, học tập và tra cứu ngoại tuyến.<br>

# 6.Qúa trình làm bài  <br>

# 6.1App 1<br>

# Bước 1: Tạo Project mới<br>

# Bước 2: Tạo assets<br>
<img width="568" height="387" alt="image" src="https://github.com/user-attachments/assets/971ff174-98b9-461b-bde9-94312f6d2cef" /><br>

# Bước 3: Tạo file dictionary.json<br>
<img width="692" height="328" alt="image" src="https://github.com/user-attachments/assets/eee86b9a-c9d2-4ceb-8c20-c4c90e34747f" /><br>

# Bước 4: Thiết kế activity_main.xml<br>
<img width="570" height="472" alt="image" src="https://github.com/user-attachments/assets/edc91b3f-aae0-4dbb-a3f0-46b62063c2b5" /><br>

# Bước 5: Tạo Word.java<br>
<img width="691" height="471" alt="image" src="https://github.com/user-attachments/assets/3506c348-126b-482b-ae8f-87baa54b2ca5" /><br>

# Bước 6: tạo WordAdapter.java<br>
<img width="692" height="460" alt="image" src="https://github.com/user-attachments/assets/b9642864-ba15-4723-9606-83cd57a415b3" /><br>

# Bước 7: Tạo item_word.xml<br>
<img width="692" height="452" alt="image" src="https://github.com/user-attachments/assets/d9dc8a0c-96ef-4f1f-b51c-cb7344d37bfc" /><br>

# Bước 8: Dán code vào WordAdapter.java<br>
<img width="692" height="505" alt="image" src="https://github.com/user-attachments/assets/5a5ae543-e3c7-483d-a0ca-23ff037ca242" /><br>

# Bước 9. Kết quả chạy Ứng dụng Từ Điển<br>
<img width="691" height="471" alt="image" src="https://github.com/user-attachments/assets/975b9fe5-e8a0-4d27-a568-5a6382de6ae8" /><br>

# 6.2. app 2<br>
<img width="692" height="444" alt="image" src="https://github.com/user-attachments/assets/d488e0b2-24d9-4200-9da4-e791c4eaf4b3" /><br>

# BƯỚC 1: Tạo Activity GiaiToan<br>
<img width="691" height="432" alt="image" src="https://github.com/user-attachments/assets/c11dceea-4517-4223-9211-f1b5dff907be" /><br>

# BƯỚC 2: Tạo Activity WebView<br><br>
<img width="692" height="425" alt="image" src="https://github.com/user-attachments/assets/185b4c72-99f2-4bbd-96f8-e22643219d55" /><br>

# Bước 3: Bước 1: Tạo giao diện MainActivity<br>
<img width="692" height="492" alt="image" src="https://github.com/user-attachments/assets/0bd66809-5241-451c-b8be-fbee262af122" /><br>

# Bước 4: Code MainActivity<br>
<img width="692" height="483" alt="image" src="https://github.com/user-attachments/assets/31ec2f0f-b8ee-4c54-ad4b-04293056a528" /><br>

# Bước 5: Tạo giao diện PA_BanThan<br>
<img width="692" height="501" alt="image" src="https://github.com/user-attachments/assets/1ee3733e-5e07-47fd-bf0c-4884887b4c89" /><br>

# Bước 6: Tạo giao diện Giải Toán<br>
<img width="692" height="502" alt="image" src="https://github.com/user-attachments/assets/5b493a91-87cc-467b-a829-96e493ea39c1" /><br>

# Bước 7: Kết quả chạy Ứng dụng 3 Activity trên Android Studio:<br>
1.Màn hình About (MainActivity):<br>
<img width="526" height="1013" alt="image" src="https://github.com/user-attachments/assets/31efb63c-ac4d-413c-98a7-91908bbdc836" /><br>

# 2.Màn hình Giải Toán (GiaiToanActivity):<br>
<img width="526" height="937" alt="image" src="https://github.com/user-attachments/assets/9b59a309-9589-4e93-ad6b-279e5db3b82b" /><br>

# 3.Màn hình WebView (WebViewActivity):<br>
<img width="528" height="911" alt="image" src="https://github.com/user-attachments/assets/38b8be32-40c9-47f9-a1a9-8ad31936e96d" /><br>

### KẾT LUẬN<br>
# 1. Những kiến thức đã học được<br>
Thông qua quá trình thực hiện bài tập lớn, em đã tìm hiểu và thực hành được nhiều kiến thức quan trọng trong phát triển ứng dụng Android bằng Android Studio.<br>
Các kiến thức đã tiếp thu bao gồm:<br>
+ Hiểu được cấu trúc của một dự án Android.<br>
+ Sử dụng Android Studio để thiết kế và xây dựng ứng dụng.<br>
+ Thiết kế giao diện bằng XML Layout.<br>
+ Xây dựng ứng dụng với nhiều Activity và chuyển đổi giữa các màn hình.<br>
+ Hiểu và vận dụng vòng đời Activity trong Android.<br>
+ Xử lý các sự kiện tương tác của người dùng như nhấn nút và nhập dữ liệu.<br>
+ Sử dụng WebView để hiển thị nội dung website trong ứng dụng.<br>
+ Gửi dữ liệu lên máy chủ thông qua API bằng phương thức HTTP POST.<br>
+ Làm việc với dữ liệu JSON để trao đổi thông tin giữa ứng dụng và hệ thống bên ngoài.<br>
+ Khai báo quyền truy cập Internet trong AndroidManifest.xml.<br>
+ Hiểu vai trò của thư mục Assets và Resource trong Android.<br>
+ Thực hành kiểm thử và chạy ứng dụng trên máy ảo Android Emulator.<br>
Qua bài tập, em đã có cái nhìn tổng quan về quy trình xây dựng một ứng dụng Android hoàn chỉnh từ khâu thiết kế giao diện, lập trình chức năng đến kiểm thử và triển khai.<br>

# 2. Khó khăn gặp phải<br>
Trong quá trình thực hiện đề tài, em gặp một số khó khăn như:<br>
+ Chưa quen với môi trường Android Studio và cấu trúc dự án Android.<br>
+ Quá trình cài đặt Android SDK và Android Emulator tốn nhiều thời gian.<br>
+ Khó khăn trong việc xử lý lỗi Build và cấu hình Gradle.<br>
+ Gặp lỗi khi chuyển đổi giữa các Activity.<br>
+ Khó khăn khi làm việc với API và dữ liệu JSON.<br>
+ Chưa có nhiều kinh nghiệm trong việc thiết kế giao diện đẹp và tối ưu cho nhiều kích thước màn hình.<br>
Tuy nhiên, thông qua việc tìm hiểu tài liệu và thực hành nhiều lần, các vấn đề trên đã được khắc phục và ứng dụng đã hoàn thành đúng yêu cầu đề bài.<br>

# 3. Hướng phát triển<br>
Trong tương lai, ứng dụng có thể được mở rộng thêm các chức năng như:<br>
+ Thiết kế giao diện hiện đại và thân thiện hơn với người dùng.<br>
+ Bổ sung cơ sở dữ liệu SQLite hoặc Firebase để lưu trữ dữ liệu.<br>
+ Hỗ trợ nhiều dạng bài toán hơn thay vì chỉ giải phương trình bậc nhất.<br>
+ Hiển thị lịch sử các lần tính toán.<br>
+ Tăng cường kiểm tra dữ liệu đầu vào và xử lý ngoại lệ.<br>
+ Tích hợp đăng nhập và quản lý người dùng.<br>
+ Nâng cao khả năng trao đổi dữ liệu với Web API.<br>
+ Đóng gói và phát hành ứng dụng trên Google Play Store.<br>
Việc tiếp tục phát triển các tính năng trên sẽ giúp ứng dụng hoàn thiện hơn và có khả năng áp dụng trong thực tế.<br>
