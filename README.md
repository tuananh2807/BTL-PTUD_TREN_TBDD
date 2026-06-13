# BTL-PTUD_TREN_TBDD
MÔN: PHÁT TRIỂN ỨNG DỤNG TRÊN THIẾT BỊ DI ĐỘNG - TEE0419
Họ tên: Lê Tuấn Anh
MSSV: k225480106001
Lớp: K58KMT
### PHẦN 1: ỨNG DỤNG TRÊN MIT APP INVENTOR
## 1.1. Giới thiệu
MIT App Inventor là công cụ lập trình trực quan (visual programming) cho phép tạo ứng dụng Android bằng cách kéo thả các thành phần giao diện và ghép các khối lệnh (block) mà không cần viết code truyền thống.
Link truy cập: https://ai2.appinventor.mit.edu
## 1.2. Mô tả App
App gồm 3 Screen:
<img width="926" height="223" alt="image" src="https://github.com/user-attachments/assets/ebdb2cbf-0bb3-4893-b91c-c70d4f9cbb05" />
## 1.3. Thanh công cụ có gì?
Giao diện MIT App Inventor gồm các thành phần chính:
<img width="1047" height="329" alt="image" src="https://github.com/user-attachments/assets/bca2cc01-9f78-4856-a2e1-a1543b45d2e2" />
## 1.4. Kéo thả + Thay đổi thuộc tính
Quy trình kéo thả:
1 Chọn component từ Palette (ví dụ: Button, Label, TextBox)
2 Kéo (drag) component đó và thả (drop) vào vùng Viewer (màn hình điện thoại)
3 Component sẽ xuất hiện trên giao diện và được thêm vào cây Components
Thay đổi thuộc tính:
- Click chọn component trong Viewer hoặc Components
- Nhìn sang bảng Properties bên phải
- Chỉnh sửa các thuộc tính: Text (nội dung), FontSize (cỡ chữ), TextColor (màu chữ), BackgroundColor (màu nền), Width/Height (kích thước), Image (hình ảnh)...
Mục đích: Thiết kế giao diện ứng dụng một cách trực quan, không cần viết code XML hay CSS.
## 1.5. Block - Lập trình bằng khối lệnh
Bản chất việc kéo thả Block:
- Chuyển sang chế độ Blocks (nút góc trên bên phải)
- Mỗi block đại diện cho một lệnh/hàm/sự kiện/giá trị trong lập trình
- Các block được ghép nối với nhau như các mảnh puzzle để tạo thành logic chương trình
- Hình dạng block quy định cách ghép: block sự kiện (màu vàng) chứa block lệnh bên trong, block giá trị (màu xanh/hồng) gắn vào chỗ trống của block lệnh
Ví dụ block đã sử dụng trong app:
<img width="692" height="359" alt="image" src="https://github.com/user-attachments/assets/656ea50e-e1ac-4a99-bd7b-9e234b266f0a" />
when Button1.Click do
    open another screen screenName "GiaiToan"
when ButtonGiai.Click do
    if (TextBox1.Text = 0) and (TextBox2.Text = 0) then
        set LabelKetQua.Text to "Phương trình vô số nghiệm"
    else if (TextBox1.Text = 0) then
        set LabelKetQua.Text to "Phương trình vô nghiệm"
    else
        set LabelKetQua.Text to join("x = ", (-1 * TextBox2.Text) / TextBox1.Text)
## 1.6. Ưu điểm so với viết code
<img width="1162" height="380" alt="image" src="https://github.com/user-attachments/assets/e4d2529b-dfce-4250-ad25-77392a8f3ead" />
## 1.7. Nhược điểm so với viết code
<img width="820" height="315" alt="image" src="https://github.com/user-attachments/assets/957e1c43-548c-45d3-bb65-efd3af604819" />
## 1.8. Backpack - Copy/Paste Block
- Backpack là biểu tượng hình cặp sách ở góc trên bên phải trong chế độ Blocks
- Cách sử dụng:
Kéo block cần copy vào biểu tượng Backpack
Chuyển sang screen khác hoặc project khác
Mở Backpack và kéo block ra
- Lợi ích: Tái sử dụng logic giữa các screen hoặc project, tiết kiệm thời gian
## 1.9. Kết quả chạy trên thiết bị thực tế
Dưới đây là các hình ảnh kiểm thử ứng dụng MIT App Inventor chạy trên điện thoại:
1. Màn hình About:
<img width="459" height="994" alt="image" src="https://github.com/user-attachments/assets/08da88df-c127-4a8c-b42a-aad8b097f669" />
2. Màn hình Giải toán:
<img width="487" height="1056" alt="image" src="https://github.com/user-attachments/assets/aac82218-9245-4522-b41e-0aaf7e30c516" />
3. Màn hình WebView:
<img width="502" height="1087" alt="image" src="https://github.com/user-attachments/assets/2b8a1ef4-7106-4d24-be28-b413b6800ee9" />
## các bước làm bài.
Bước 1: Tạo project mới.
<img width="440" height="338" alt="image" src="https://github.com/user-attachments/assets/2b2091f8-be7d-4647-a2d7-b5337eb82fdc" />
Bước 2: giới thiệu bản thân 
1. Upload ảnh :
- Nhìn cột phải dưới → mục Media → nhấn Upload File
- Chọn ảnh của bạn từ máy tính → nhấn OK
- Thấy tên file ảnh hiện ra trong Media (như ảnh 1 thấy IMG_6166.JPG)
2. Kéo component Image:
- Palette (cột trái) → mục User Interface → kéo Image thả vào Viewer
- Nhìn Properties (cột phải): 
+ Picture → click vào → chọn file ảnh vừa upload
+ Width = Fill parent
+ Height = 330 pixels
<img width="769" height="375" alt="image" src="https://github.com/user-attachments/assets/619b8e45-c787-4f38-aa12-baf41f50e41e" />
Bước 2.1: Kéo Label tên
- Kéo Label từ Palette → thả vào Viewer (bên dưới ảnh)
- Properties: 
+ Text = Lê Tuấn Anh
+ FontBold = tick vào
+ FontSize = 14
+ TextAlignment = center : 1
+ Width = Fill parent
<img width="732" height="361" alt="image" src="https://github.com/user-attachments/assets/257b457e-4a72-48d7-a6bb-cbb3e5ce9ddf" />
Bước 2.2: Kéo 2 Button
- Button 1:
+ Kéo Button → thả vào Viewer
+ Properties → Text = Giải toán  
+ Width = Fill parent
- Button 2:
+ Kéo Button nữa → thả vào
+ Text = WebViewScreen
+ Width = Fill parent
<img width="692" height="342" alt="image" src="https://github.com/user-attachments/assets/b15d10a3-32ac-4644-b6c3-3e9f8d97b853" />
Bước 3: Tạo Screen GiaiToan
Screens ấn + sau đó nhập: GiaiToan
3.1 Tạo tiêu đề
Từ User Interface kéo Label vào màn hình.
Thiết lập:
Text= Giải phương trình ax + b = 0
Width= Fill Parent
TextAlignment= Center
FontBold= tích
FontSize= 17
3.2 Tạo hàng nhập A
- Kéo Horizontal Arrangement
Bên trái: Layout → Horizontal Arrangement Kéo vào dưới tiêu đề.
Thiết lập:
Width= Fill Parent
- Thêm Label
Kéo Label vào bên trong Horizontal Arrangement.
Thiết lập:
Text= nhập A
Width= 60 Pixels
- Thêm TextBox
Kéo TextBox vào cùng Horizontal Arrangement.
Thiết lập:
Width= Fill Parent
Hint= Nhập A
3.3 Tạo hàng nhập B
Lặp lại bước trên.
Horizontal Arrangement thứ 2
Bên trong gồm:
Label
Text = nhập B
Width = 60 Pixels
TextBox
Hint = Nhập B
Width = Fill Parent
3.4 Tạo nút Giải phương trình
Kéo:
Button
xuống dưới.
Thiết lập:
Text= iải phương trình
Width= Fill Parent
Height= 50 Pixels
3.5 Tạo Label kết quả
Kéo thêm Label.
Thiết lập:
Text= ết quả sẽ hiển thị ở đây
TextColor= Đỏ
FontBol= tích
Width= Fill Parent
<img width="692" height="347" alt="image" src="https://github.com/user-attachments/assets/6390ee2f-0c13-418d-b9cc-ca13ff7d5153" />
Bước 4: tạo  WebViewScreen
<img width="691" height="336" alt="image" src="https://github.com/user-attachments/assets/77a893f4-ca34-4469-916b-175249c6cb43" />
Bước 5: tạo block cho about
<img width="692" height="359" alt="image" src="https://github.com/user-attachments/assets/eb0e9df1-7cf1-47d4-859c-12117b85b4e2" />
Bước 6: tạo block cho giải toán
<img width="692" height="412" alt="image" src="https://github.com/user-attachments/assets/49b2b8e8-8df8-4b6f-89b6-930eb108209b" />
bước 7: truy cập webview trên điện thoại
<img width="475" height="1029" alt="image" src="https://github.com/user-attachments/assets/be7208fd-d319-4850-934d-1711f4e0e6c7" />
Dưới đây là các hình ảnh kiểm thử ứng dụng MIT App Inventor chạy trên điện thoại:
1. Màn hình About:
<img width="459" height="994" alt="image" src="https://github.com/user-attachments/assets/16f02ae6-2446-4166-b7b1-21440e8f47dc" />
2.Màn hình Giải toán:
<img width="487" height="1056" alt="image" src="https://github.com/user-attachments/assets/f1a17fd6-315f-4e0a-9d9d-daf3b8f2e068" />
3.Màn hình WebView:
<img width="502" height="1087" alt="image" src="https://github.com/user-attachments/assets/3b23d1ee-5aa4-4bea-b21a-62dd7fef9e63" />
### PHẦN 2: ỨNG DỤNG TRÊN ANDROID STUDIO
## 2.1. Android Manifest.xml
1.1 Chức năng của AndroidManifest.xml
AndroidManifest.xml là tệp cấu hình quan trọng nhất của một ứng dụng Android. Tệp này cung cấp cho hệ điều hành Android các thông tin cần thiết để quản lý và vận hành ứng dụng.
Các chức năng chính của AndroidManifest.xml bao gồm:
- Khai báo tên gói (Package Name) của ứng dụng.
- Khai báo các Activity, Service, Broadcast Receiver và Content Provider.
- Xác định Activity khởi động khi ứng dụng được mở.
- Khai báo các quyền (Permissions) mà ứng dụng cần sử dụng.
- Thiết lập biểu tượng, giao diện và chủ đề (Theme) của ứng dụng.
- Khai báo các tính năng phần cứng hoặc phần mềm mà ứng dụng yêu cầu.
Trong ứng dụng bài tập lớn này, AndroidManifest.xml được sử dụng để:
- Khai báo các Activity gồm:
+ MainActivity
+ PA_BanThan
+ GiaiToan
+ WebView
- Xác định màn hình khởi động của ứng dụng.
- Cấp quyền truy cập Internet để gửi dữ liệu JSON lên API và hiển thị trang web trong WebView.
1.2 Cách khai báo và xin quyền ứng dụng
Android áp dụng cơ chế phân quyền nhằm bảo vệ dữ liệu và quyền riêng tư của người dùng. Mỗi ứng dụng chỉ được sử dụng các tài nguyên mà nó đã được cấp quyền.
Có hai nhóm quyền chính:
a. Normal Permissions
Là các quyền ít ảnh hưởng đến dữ liệu người dùng và được cấp tự động khi cài đặt ứng dụng.
Ví dụ:
+ INTERNET
+ ACCESS_NETWORK_STATE
+ VIBRATE
Khai báo:
<uses-permission android:name="android.permission.INTERNET"/>
Trong đề tài này, quyền INTERNET được sử dụng để:
+ Gửi dữ liệu JSON đến API.
+ Nhận dữ liệu phản hồi từ máy chủ.
+ Hiển thị trang web bằng WebView.
b. Dangerous Permissions
Là các quyền liên quan đến dữ liệu cá nhân và cần được người dùng chấp thuận khi ứng dụng đang chạy.
Ví dụ:
+ CAMERA
+ RECORD_AUDIO
+ READ_CONTACTS
+ ACCESS_FINE_LOCATION
Khai báo trong AndroidManifest.xml:
<uses-permission android:name="android.permission.CAMERA"/>
Sau đó phải yêu cầu người dùng cấp quyền trong lúc chạy ứng dụng.
1.3 Kiểm tra quyền trong code Java
Từ Android 6.0 (API Level 23), các quyền thuộc nhóm Dangerous Permissions phải được kiểm tra và yêu cầu cấp quyền trong quá trình chạy ứng dụng.
Quy trình thực hiện gồm:
Bước 1: Kiểm tra quyền
if (ContextCompat.checkSelfPermission(
        this,
        Manifest.permission.CAMERA)
        != PackageManager.PERMISSION_GRANTED) {

}
Nếu kết quả khác PERMISSION_GRANTED nghĩa là ứng dụng chưa được cấp quyền.
Bước 2: Yêu cầu cấp quyền
ActivityCompat.requestPermissions(
        this,
        new String[]{
                Manifest.permission.CAMERA
        },
        100);
Hệ thống sẽ hiển thị hộp thoại xin phép người dùng.
Bước 3: Nhận kết quả
@Override
public void onRequestPermissionsResult(
        int requestCode,
        String[] permissions,
        int[] grantResults) {

    super.onRequestPermissionsResult(
            requestCode,
            permissions,
            grantResults);

    if (requestCode == 100) {

        if (grantResults.length > 0 &&
                grantResults[0]
                        == PackageManager.PERMISSION_GRANTED) {

            Toast.makeText(
                    this,
                    "Đã cấp quyền",
                    Toast.LENGTH_SHORT
            ).show();

        } else {

            Toast.makeText(
                    this,
                    "Từ chối quyền",
                    Toast.LENGTH_SHORT
            ).show();
        }
    }
}
Trong ứng dụng bài tập lớn này, quyền INTERNET thuộc nhóm Normal Permission nên chỉ cần khai báo trong AndroidManifest.xml và không cần xử lý Runtime Permission. Tuy nhiên, việc tìm hiểu cơ chế Runtime Permission là cần thiết để phát triển các ứng dụng sử dụng camera, vị trí GPS hoặc bộ nhớ thiết bị trong tương lai.
2.Vòng đời ứng dụng Android (Activity Lifecycle)
2.1Các trạng thái trong vòng đời ứng dụng
Android quản lý mỗi Activity thông qua các trạng thái sau:
<img width="762" height="644" alt="image" src="https://github.com/user-attachments/assets/8aff5be2-c05a-4042-94c5-dc43c63c0ad3" />
<img width="214" height="503" alt="image" src="https://github.com/user-attachments/assets/28354710-eb04-429d-a0aa-0841eaa06e13" />
2.2Vai trò của hàm onCreate()
onCreate() là hàm được gọi đầu tiên khi Activity được tạo.
Chức năng chính:
+ Khởi tạo giao diện bằng setContentView(). 
+ Liên kết các thành phần giao diện với mã Java bằng findViewById(). 
+ Khởi tạo dữ liệu ban đầu. 
+ Gán các sự kiện cho Button, EditText, WebView,...
3.Giao diện (XML Layout) và Resource Reference
3.1. Cấu trúc Layout và các đối tượng chứa (Container/Gravity)
- Layout là thành phần dùng để sắp xếp các đối tượng giao diện. 
- Một số Layout phổ biến: 
+ LinearLayout: sắp xếp theo hàng hoặc cột. 
+ RelativeLayout: sắp xếp theo vị trí tương đối. 
+ ConstraintLayout: bố cục linh hoạt, tối ưu hiệu năng. 
- Thuộc tính gravity dùng để căn chỉnh vị trí các thành phần trong Layout. 
3.2. Tham chiếu biến (Reference) thay vì Hardcode
- Android sử dụng Resource ID để tham chiếu đến giao diện và tài nguyên. 
- Tránh viết cứng (Hardcode) dữ liệu trong mã nguồn. 
- Truy cập đối tượng bằng: 
Button btn = findViewById(R.id.btnSolve);
- Giúp mã nguồn dễ bảo trì và tái sử dụng.
3.3. Cơ chế tự động điều chỉnh theo Location, Language, Theme
- Android hỗ trợ nhiều ngôn ngữ thông qua thư mục values. 
- Tự động thay đổi nội dung theo ngôn ngữ thiết bị. 
- Hỗ trợ chế độ sáng/tối (Light/Dark Theme). 
- Tự động điều chỉnh giao diện theo kích thước màn hình và khu vực người dùng. 
4. Xử lý sự kiện (Event) trong Android
4.1. Tương tác với Layout từ Code
- Sử dụng findViewById() để liên kết giao diện với mã Java. 
- Cho phép đọc dữ liệu, thay đổi nội dung hoặc xử lý tương tác người dùng. 
Ví dụ:
TextView txt = findViewById(R.id.txtResult);



4.2. Hai cách viết code xử lý sự kiện (Click Button, Text...)
Cách 1: Anonymous Listener
btnSolve.setOnClickListener(v -> {
    solveEquation();
});
Cách 2: Activity implements OnClickListener
public class MainActivity extends AppCompatActivity
        implements View.OnClickListener
- Phù hợp khi xử lý nhiều sự kiện trong cùng một Activity.
5. Thư mục Assets trong Android
5.1. Khái niệm và đặc điểm của Assets
- Thư mục assets dùng để lưu các tệp dữ liệu đi kèm ứng dụng. 
- Có thể chứa: 
+ File JSON 
+ File TXT 
+ HTML 
+ Hình ảnh 
+ Âm thanh 
- Các tệp trong Assets không được biên dịch thành Resource ID.



5.2. Cú pháp truy cập và lợi ích của ứng dụng Offline
Truy cập tệp trong Assets:
InputStream is =
        getAssets().open("data.json");
Lợi ích:
- Dữ liệu được lưu sẵn trong ứng dụng. 
- Không cần Internet để sử dụng. 
- Tăng tốc độ truy xuất dữ liệu. 
- Phù hợp với các ứng dụng từ điển, học tập và tra cứu ngoại tuyến.
6.Qúa trình làm bài  
6.1App 1
Bước 1: Tạo Project mới
Bước 2: Tạo assets
<img width="568" height="387" alt="image" src="https://github.com/user-attachments/assets/971ff174-98b9-461b-bde9-94312f6d2cef" />
Bước 3: Tạo file dictionary.json
<img width="692" height="328" alt="image" src="https://github.com/user-attachments/assets/eee86b9a-c9d2-4ceb-8c20-c4c90e34747f" />
Bước 4: Thiết kế activity_main.xml
<img width="570" height="472" alt="image" src="https://github.com/user-attachments/assets/edc91b3f-aae0-4dbb-a3f0-46b62063c2b5" />
Bước 5: Tạo Word.java
<img width="691" height="471" alt="image" src="https://github.com/user-attachments/assets/3506c348-126b-482b-ae8f-87baa54b2ca5" />
Bước 6: tạo WordAdapter.java
<img width="692" height="460" alt="image" src="https://github.com/user-attachments/assets/b9642864-ba15-4723-9606-83cd57a415b3" />
Bước 7: Tạo item_word.xml
<img width="692" height="452" alt="image" src="https://github.com/user-attachments/assets/d9dc8a0c-96ef-4f1f-b51c-cb7344d37bfc" />
Bước 8: Dán code vào WordAdapter.java
<img width="692" height="505" alt="image" src="https://github.com/user-attachments/assets/5a5ae543-e3c7-483d-a0ca-23ff037ca242" />
Bước 9. Kết quả chạy Ứng dụng Từ Điển
<img width="691" height="471" alt="image" src="https://github.com/user-attachments/assets/975b9fe5-e8a0-4d27-a568-5a6382de6ae8" />
6.2. app 2
<img width="692" height="444" alt="image" src="https://github.com/user-attachments/assets/d488e0b2-24d9-4200-9da4-e791c4eaf4b3" />
BƯỚC 1: Tạo Activity GiaiToan
<img width="691" height="432" alt="image" src="https://github.com/user-attachments/assets/c11dceea-4517-4223-9211-f1b5dff907be" />
BƯỚC 2: Tạo Activity WebView
<img width="692" height="425" alt="image" src="https://github.com/user-attachments/assets/185b4c72-99f2-4bbd-96f8-e22643219d55" />
Bước 3: Bước 1: Tạo giao diện MainActivity
<img width="692" height="492" alt="image" src="https://github.com/user-attachments/assets/0bd66809-5241-451c-b8be-fbee262af122" />
Bước 4: Code MainActivity
<img width="692" height="483" alt="image" src="https://github.com/user-attachments/assets/31ec2f0f-b8ee-4c54-ad4b-04293056a528" />
Bước 5: Tạo giao diện PA_BanThan
<img width="692" height="501" alt="image" src="https://github.com/user-attachments/assets/1ee3733e-5e07-47fd-bf0c-4884887b4c89" />
Bước 6: Tạo giao diện Giải Toán
<img width="692" height="502" alt="image" src="https://github.com/user-attachments/assets/5b493a91-87cc-467b-a829-96e493ea39c1" />
Bước 7: Kết quả chạy Ứng dụng 3 Activity trên Android Studio:
1.Màn hình About (MainActivity):
<img width="526" height="1013" alt="image" src="https://github.com/user-attachments/assets/31efb63c-ac4d-413c-98a7-91908bbdc836" />
2.Màn hình Giải Toán (GiaiToanActivity):
<img width="526" height="937" alt="image" src="https://github.com/user-attachments/assets/9b59a309-9589-4e93-ad6b-279e5db3b82b" />
3.Màn hình WebView (WebViewActivity):
<img width="528" height="911" alt="image" src="https://github.com/user-attachments/assets/38b8be32-40c9-47f9-a1a9-8ad31936e96d" />
### KẾT LUẬN
1. Những kiến thức đã học được
Thông qua quá trình thực hiện bài tập lớn, em đã tìm hiểu và thực hành được nhiều kiến thức quan trọng trong phát triển ứng dụng Android bằng Android Studio.
Các kiến thức đã tiếp thu bao gồm:
+ Hiểu được cấu trúc của một dự án Android.
+ Sử dụng Android Studio để thiết kế và xây dựng ứng dụng.
+ Thiết kế giao diện bằng XML Layout.
+ Xây dựng ứng dụng với nhiều Activity và chuyển đổi giữa các màn hình.
+ Hiểu và vận dụng vòng đời Activity trong Android.
+ Xử lý các sự kiện tương tác của người dùng như nhấn nút và nhập dữ liệu.
+ Sử dụng WebView để hiển thị nội dung website trong ứng dụng.
+ Gửi dữ liệu lên máy chủ thông qua API bằng phương thức HTTP POST.
+ Làm việc với dữ liệu JSON để trao đổi thông tin giữa ứng dụng và hệ thống bên ngoài.
+ Khai báo quyền truy cập Internet trong AndroidManifest.xml.
+ Hiểu vai trò của thư mục Assets và Resource trong Android.
+ Thực hành kiểm thử và chạy ứng dụng trên máy ảo Android Emulator.
Qua bài tập, em đã có cái nhìn tổng quan về quy trình xây dựng một ứng dụng Android hoàn chỉnh từ khâu thiết kế giao diện, lập trình chức năng đến kiểm thử và triển khai.
2. Khó khăn gặp phải
Trong quá trình thực hiện đề tài, em gặp một số khó khăn như:
+ Chưa quen với môi trường Android Studio và cấu trúc dự án Android.
+ Quá trình cài đặt Android SDK và Android Emulator tốn nhiều thời gian.
+ Khó khăn trong việc xử lý lỗi Build và cấu hình Gradle.
+ Gặp lỗi khi chuyển đổi giữa các Activity.
+ Khó khăn khi làm việc với API và dữ liệu JSON.
+ Chưa có nhiều kinh nghiệm trong việc thiết kế giao diện đẹp và tối ưu cho nhiều kích thước màn hình.
Tuy nhiên, thông qua việc tìm hiểu tài liệu và thực hành nhiều lần, các vấn đề trên đã được khắc phục và ứng dụng đã hoàn thành đúng yêu cầu đề bài.
3. Hướng phát triển
Trong tương lai, ứng dụng có thể được mở rộng thêm các chức năng như:
+ Thiết kế giao diện hiện đại và thân thiện hơn với người dùng.
+ Bổ sung cơ sở dữ liệu SQLite hoặc Firebase để lưu trữ dữ liệu.
+ Hỗ trợ nhiều dạng bài toán hơn thay vì chỉ giải phương trình bậc nhất.
+ Hiển thị lịch sử các lần tính toán.
+ Tăng cường kiểm tra dữ liệu đầu vào và xử lý ngoại lệ.
+ Tích hợp đăng nhập và quản lý người dùng.
+ Nâng cao khả năng trao đổi dữ liệu với Web API.
+ Đóng gói và phát hành ứng dụng trên Google Play Store.
Việc tiếp tục phát triển các tính năng trên sẽ giúp ứng dụng hoàn thiện hơn và có khả năng áp dụng trong thực tế.
