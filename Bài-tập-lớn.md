Nhóm 13
Nội dung: Xây dựng website giới thiệu và đặt hàng thiết bị điện tử trực tuyến
# Introduction:

Trong bối cảnh kinh tế thị trường hiện nay, việc mỗi công ty, cửa hàng hay thậm chí cá nhân có một hoặc nhiều trang web là điều không còn xa lạ. Sự phát triển mạnh mẽ của internet và thương mại điện tử đã biến việc tạo ra một trang web trở thành một phần quan trọng trong việc kết nối và tương tác với khách hàng, mở rộng doanh nghiệp và tiếp cận thị trường toàn cầu. Tuy nhiên, việc xây dựng một trang web chỉ là bước đầu. Quá trình khai khác dữ liệu từ các trang web này để biến chúng thành thông tin hữu ích và giúp đưa ra quyết định chiến lược là một thách thức mới mẻ và hứa hẹn. Điều này đặc biệt quan trọng trong lĩnh vực bán hàng trực tuyến, nơi thông tin về sản phẩm, giá cả và người dùng có giá trị lớn. Chính vì lý do này, em đã chọn đề tài "Xây dựng website bán điện thoại – Mobile Store" - Trang web này không chỉ giúp người tiêu dùng dễ dàng tìm kiếm, so sánh và mua sắm các sản phẩm điện thoại, mà còn mang lại giá trị thông qua việc phân tích dữ liệu và cải thiện trải nghiệm mua sắm.

# UML project
1. Sơ đồ cấu trúc (Structural Diagram)

![cautruc drawio](https://github.com/dinorap/WEB_NC_NHOM_13/assets/94616528/73d27a73-d993-4b8f-bbd3-7efb8cca6f1d)

2. Sơ đồ chi tiết (Behavioral Diagram)
(sequence diagram, activity diagram...)

# Database:
(6 bước)

# Analysis
1. Thông tin cá nhân (Entity), gồm thuộc tính, trường gì (Fields, properties)
2. Quan hệ giữa các thực thể
3. Xác định các trường khóa của các thực thể
4. Xác định các miền giá trị cho các trường
5. Chuẩn hóa CSDL, 3NF
6. Sử dụng hệ quản lý CSDL để xây dựng thực thể, thuộc tính, liên hệ

# Web Developments:
1. Technologies
Front end:
Back end:
Database:
2. Chức năng chính
2.1 Chức năng Đăng ký - Đăng nhập & Quên mật khẩu
Form đăng ký
Người dùng muốn đặt hàng mua hàng ,quản lý thông tin của mình thì đầu tiên phải có tài khoản của mình và tại giao diện đăng ký người dùng nhập đầy đủ toàn bộ các thông tin và đúng định dạng thì mới có thể đăng ký sau khi hoàn thành ấn đăng ký tài khoản của bạn sẽ được tạo và được tự động đăng nhập vào tài khoản của mình 
và mật khẩu của bạn sẽ được bảo mật bằng hàm băng sha256 được giới thiệu ở Chương 2 phân tích thiết kế hệ thống
 
Hình 46: Giao diện form đăng ký
 
Form đăng nhập
Khi đã có tài khoản người dùng có thể đăng nhập vào tài khoản để thực hiện các giao dịch thanh toán đặt hàng hoạc thêm vào giỏ hàng của mình những sản phẩm ưng ý ngoài ra khi đăng nhập người dùng có thể quản lý thông tin của mình thay đổi các thông tin và đổi mật khẩu sẽ được nói đến ở phần sau 
 
Hình 47: Giao diện form đăng nhập
Trong trường hợp người dùng quên mật khẩu của mình chúng ta có thể ấn vào quên mật khẩu để được cấp lại mật khẩu của mình  
Ngoài ra trong trường hợp bạn vi phạm các tiêu chuẩn của trang web tài khoản của bạn sẽ bị khóa bởi người quản lý khi đó nếu bạn có thắc mắc hãy liên hệ với người quản trị bằng cách sử dụng mục chat hoạc liên hệ tới đường dây nóng. Khi bị khóa tài khoản của bạn sẽ không đăng nhập Dưới đây là tài khoản của bạn đã bị khóa
 
Hình 48: Giao diện form báo lỗi đăng nhập
Form quên mật khẩu
	Sau khi ấn quên mật khẩu ta có giao diện như dưới ở đây người dùng sẽ điền emai đã đăng kí và hệ thống sẽ gửi cho người dùng mật khẩu mới qua email đã được nhập .
 
Hình 49: Giao diện form đặt lại mật khẩu

Đây là trường hợp người dùng nhập không đúng định dạng hoạc sai email mà mình đã đăng ký và nó không tồn tại trên cơ sở dữ liệu của web 
 
Hình 50: Thông báo sai định dạng email
Hình ảnh bên dưới là đã xác nhận quên mật khẩu mới thành công mật khảu đã được gửi tới email của bạn hãy kiểm tra email để nhận mật khẩu mới
 
Hình 51: Thông báo hoàn thành quên mật khẩu
 
Đây là nội dung được gửi tự động từ hệ thống tới email người dùng
 
Hình 52: Nội dung quên mật khẩu
3.2 Giao diện trang cá nhân
Sau khi đăng nhập thành công người dùng nếu muốn thay đổi thông tin cá nhân hay mật khẩu,người dùng có thể vào phần tài khoản và chọn trang người dùng. Tại đây ngoài ra còn có phần thống kê tổng số tiền và sản phẩm đã mua cùng với trạng thái các đơn hàng mà bạn đã đặt mua 
 
Hình 53: Form thông tin khách hàng
Người dùng nhấn vào đổi mật khẩu thì sẽ hiện lên form như dưới người dùng phải điền đầy đủ và chính xác một số thông tin yêu cầu thì mới thay đổi được mật khẩu.
 
Hình 54: Form đổi mật khẩu
Người dùng muốn đổi thông tin cá nhân thì nhấn vào icon sửa đổi sau đó điền thông tin muốn thay đổi và nhấn đồng ý thì hệ thống sẽ cập nhật thông tin.
3.3 Giao diện trang chủ 
Giao diện chính của web phần người dùng
Giao diện chương trình hiển thị tất cả các menu chức năng của hệ thống cho phép người dùng thao tác với hệ thống. Tùy theo từng quyền của người dùng mà khi đăng nhập vào hệ thống mà chương trình hiển thị chức năng tương ứng. Những người không phải là admin của hệ thống thì không có quyền truy cập vào trang “ Quản trị ” của hệ thống.
Tại giao diện chính sẽ hiển thị một số khung sản phẩm như : các sản phẩm nổi bật nhất dựa trên số sao và đánh giá , các sản phẩm mới dựa trên ngày mới ra mắt, hay giảm giá ,khuyến mãi ,giá rẻ …
 
 
Hình 55: Giao diện trang chủ
Phần tìm kiếm
Tìm kiếm theo tên sản phẩm. Tại đây người dùng sẽ nhập tên điện thoại, tên điện thoại hoặc 1 hay nhiều ký tự liên quan đến sản phẩm mà người dùng muốn tìm hoạc chọn các từ khóa sẵn có và phần tìm kiếm này có cơ chế hoạt động dựa trên tính năng tự động hoàn thành so sánh các ký tự được nhập vào với tên các sản phẩm trong cơ sở dữ liệu nếu có ký tự giống sẽ được hiển thị lên danh sách gợi ý cho người dùng chọn.
 
Hình 56: Giao diện tìm kiếm
Danh sách gợi ý sau khi có từ khóa trùng với danh sách sản phẩm của web
 
Hình 57: Giao diện gợi ý tìm kiếm
Phần Bộ lọc
	Khi người dùng chọn bất cứ 1 bộ lọc nào thì web sẽ tự động chọn lọc những sản phẩm liên quan đến các tiêu chí người dùng chọn ví dụ khi người dùng chọn vào iphone sẽ có một hàm dựa trên cơ sở dữ liệu của danh sách sản phẩm chọn ra toàn bộ các sản phẩm có nhà sản xuất là iphone để hiển thị cho người dùng ngoài ra còn có giá tiền ,khuyến mãi ,sao, các thông số kỹ thuật của máy và khi chọn vào thì lại có pop-down các thông tin nhỏ hơn .Ngoài ra người dùng có thể chọn nhiều tiêu chí lọc cùng lúc như giá tiền tử 2-4 triệu và trên 3 sao …
 
Hình 58: Giao diện bộ lọc
Menu pop-down của bộ lọc
 
Hình 59: Giao diện pop-down bộ lọc
3.4 Các trang liên quan khác
Trang tin tức: Nơi cập nhật các thông tin công nghệ từ các nguồn , các thông tin khuyến mãi của web , các sản phẩm mới chuẩn bị ra mắt …
  
Hình 60: Giao diện tin tức
Trang tuyển dụng: Nơi người quản lý sẽ đăng thông tin về tuyển dụng các tiêu chí tuyển dụng , nơi tuyển dụng , ví trí ,quyền lợi mức lương … dành cho các bạn đang có nhu cầu việc làm .
 
 
Hình 61: Giao diện trang tuyển dụng 
Tại mục 6 bạn có thể ấn vào link để điền các thông tin liên hệ và công việc mình muốn ứng tuyển chi nhánh muốn làm việc…vào form của chúng tôi như sau :
 
Hình 62: Form tuyển dụng 
Trang giới thiệu: Nơi web tuyên bố tầm nhìn nguồn gốc lịch sử của của hàng các thông tin về của hàng , cũng là nơi để công bố các thông tin sự kiện hay những thay đổi cửa cửa hàng tới người dùng 
 
Hình 63: Giao diện trang giới thiệu
Trang bảo hành: Nơi bạn có thể tìm kiếm những thông tin về cửa hàng số điện thoại địa chỉ nơi có thể mang sản phẩm đến để bảo hành khi xảy ra sự cố hỏng hóc . bạn chỉ cần click vào địa chỉ được hiện trong bảng nó sẽ hiện thẳng ra google địa chỉ của nơi bảo hành trên google map
 
Hình 64: Giao diện trang bảo hành
Trang liên hệ: Nơi chứa toàn bộ thông tin liên hệ của cửa hàng và địa chỉ được hiển thị trên bản đồ nơi bạn chỉ cần nhấp vào đó là có chỉ dẫn tới tận cửa hàng. Ngoài ra còn có mục liên hệ - góp ý
	Khi người dùng có thắc mắc hay góp ý về website thì hãy điền form góp ý liên hệ ở phía dưới. Sau khi điền đầy đủ thông tin ở liên hệ - góp ý thì click nút “Gửi” để gửi góp ý tới website.
 
Hình 65: Giao diện trang liên hệ
Sau khi góp ý được gửi đi hệ thống sẽ tự động nhận các thông tin mà gừi dùng đã nhập và gửi toàn bộ những thông tin đó về email tổng của trang web và mọi lời góp ý hoạc cần liên hệ sẽ được người quản lý tra xét và dựa trên các thông tin đó để phản hồi lại người dùng dưới đây là mẫu email mà hệ thống đã phản hồi và lưu trữ lại trên emai của web và chức năng này hoạt động dựa trên Email.js là một dịch vụ và thư viện của JavaScript điều này đã được em nhắc tới ở Chương 2. 
 
Hình 66: Nội dung liên hệ
3.5 Giao diện sản chi tiết phẩm
Mô tả giao diện chi tiết sản phẩm sản phẩm: Khi ấn vào xem chi tiết sản phẩm mọi thông số kỹ thuật sẽ được hiển thị và với mỗi loại khuyến mãi khác nhau sẽ có 1 phần thông tin quà tặng và khuyến mãi khác nhau 
 
Hình 67: Giao diện sản phẩm chi tiết
Khi ấn vào ảnh của sản phẩm chúng ta có thể xem được ảnh chi tiết sản phẩm qua từng góc độ khác nhau của sản phẩm 
  
Hình 68: Hình ảnh chi tiết sản phẩm 
Sản phẩm gợi ý bạn có thể thích : Đây là nơi sẽ hiển thị các sản phẩm được chọn lọc theo hàm chọn lọc của web theo các tiêu chí giá cả không chênh với sản phẩm đang xem quá nhiều , các thông số kỹ thuật giống nhau ,cùng hãng ,cùng loại khuyến mãi đánh giá và số sao cao … và mỗi loại sẽ được tính điểm riêng và chọn ra 10 sản phẩm có tổng điểm cao nhất để hiển thị ra khung .
 
Hình 69: Giao diện sản phẩm gợi ý 
Đánh giá và bình luận về sản phẩm: Đấy là nơi đánh giá chất lượng sản phẩm và các bình luận hỏi đáp ý kiến phản hồi mức độ hài lòng với sản phẩm này … và cũng là nơi ngưởi quản trị trả lời thắc mắc của người dùng 
 
Hình 70: Giao diện đánh giá và bình luận 
3.6 Giao diện giỏ hàng
Giỏ hàng người dùng: Khi người dùng thêm sản phẩm vào giỏ hàng chỉ số giỏ hàng có bao nhiêu sản phẩm đang chờ cũng sẽ được cập nhập ở bên cạnh icon giỏ hàng để người dùng dễ theo dõi.
 
 
Hình 71: Giỏ hàng
Bên trong giỏ hàng : Đây là nơi lưu trữ các sản phẩm đã được thêm vào giỏ đợi người dùng ưng ý và thanh toán tại đây sẽ có các thông tin cơ bản về sản phẩm như số thứ tự , tên sản phẩm ,giá sản phẩm ,số lượng , thời gian thêm vào giỏ hàng và mục xóa sản phẩm khỏi giỏ. Ngoài các thông số cơ bản còn có các chức năng như khi người dùng di chuột vào tên sản phẩm sẽ hiển thị hình ảnh của sản phẩm để người dùng dễ nhận biết và khi ấn vào sẽ chuyển người dùng qua trang chi tiết của sản phẩm để người dùng lựa chọn và quyết định kỹ càng hơn và nút tăng giảm số lượng sản phẩm ở đây ta cũng có thể nhập trong input để mua được số lượng lớn sản phẩm mà ko cần thao tác quá nhiều . Và bổ sung thêm mục xóa hết toàn bộ sản phẩm ra khỏi giỏ hàng . Sau khi đã chọn được sản phẩm ưng ý người dùng chọn thanh toán 
 
Hình 72: Giao diện giỏ hàng
Xác nhận thanh toán: Sau khi thanh toán người dùng sẽ nhập đầy đủ toàn bộ thông tin cá nhân để thuận lợi và dễ dàng trao đổi qua lại giữa 2 bên trong quá trình mua bán và vận chuyển . Phần địa chỉ tỉnh huyện xã … được sử dụng từ api của provinces.open-api.vn . không những vậy còn có thể nhập mã giảm giá để nhận được các khuyến mãi của cửa hàng
 
Hình 73: Form nhập thông tin mua hàng
Mỗi lần thanh toán mua hàng em đều bắt khách hàng nhập lại thông tin của mình mọi người sẽ cảm thấy bất tiện hơn là sử dụng các địa chỉ đã lưu của lần trước nhưng đây lại là định hướng từ ban đầu của em là do thị trường điện thoại là một mặt hàng lâu dài có khi cả tháng vài tháng chúng ta mới đổi điện thoại 1 lần khi đó chúng ta có thể đã ở địa chỉ mới có email mới , số điện thoại mới hoạc chúng ta đặt điện thoại cho người thân mà chúng ta lại chọn nhầm giao vào địa chỉ cũ đã được lưu lúc đó xử lý sẽ rất tốn thời gian và công sức cho cả hai bên . Và đối với những người buôn bán thường xuyên thì đây lại tạo sự linh động và sự chính xác cho mỗi lần giao dịch cho họ vì họ có thể giao dịch tại nhiều địa điểm khác nhau và với số lượng lớn thì cũng cần 1 sự chính xác cao mỗi lần nhập thông tin .
3.7 Chat messenger
Nơi để người dùng chat trao đổi thông tin mua bán và hỏi đáp trực tiếp với sự hỗ trợ của nhân viên trực web giải đáp các vẫn đề và thắc mắc của người dùng được ứng dụng bằng plugin chat của facebook
 
Hình 74: Giao diện chat box
3.8 Giao diện Admin
Trang chủ:
Sau khi đăng nhập thành công bằng tài khoản admin,hệ thống sẽ hiện thị trang chủ của admin.Ở đây người quản trị có thể thấy được số lượng bán ra và doanh thu của cửa hàng.
 
Hình 75: Giao diện trang chủ admin
Sản Phẩm:
Trong phần giao diện sản phẩm admin có thể thấy được các loại hàng hiện có sẵn trong cửa hàng từ mã,tên,giá thành của sản phẩm…
 
Hình 76: Giao diện sản phẩm 
Ở đây admin có thể thêm sản phẩm mới bằng cách click vào Thêm sản phẩm:
Sau khi ấn thêm hệ thống sẽ hiện thị form để admin có thể điền thông tin của sản phẩm vào cửa hàng:
 
Hình 77: Form thêm sản phẩm
Ngoài ra admin có thể sửa hoặc xóa các sản phẩm trong phần Hành động:
		Đây là giao diện sửa sản phẩm: thay đổi thông tin sản phầm với yêu cầu không trùng mã sản phẩm và tên sản phẩm khác
 
Hình 78: Form sửa sản phẩm
		Còn khi admin thực hiện xóa sản phẩm hệ thống sẽ thông báo để admin xác nhận lại:
 
Hình 79: Form xác thực sửa ,xóa sản phẩm
		Ngoài ra nếu admin muốn tìm kiếm nhanh các sản phẩm admin có thể nhập nội dung tìm kiếm thông qua thanh tìm kiếm.Ở đây admin có thể tìm kiếm theo tên hoặc theo mã.
 
Hình 80: Giao diện tìm kiếm sản phẩm
Đơn Hàng:
		Trong phần đơn hàng admin có thể thấy các thông tin cơ bản về sản phẩm và thông tin địa chỉ của người đặt hàng…
 
Hình 81: Giao diện đơn hàng
		Trong đây admin cũng có thể tìm kiếm các đơn hàng theo thời gian,theo mã đơn,tên khách hàng và trạng thái.
 
Hình 82: Giao diện tìm kiếm đơn hàng
		Admin có quyền duyệt sản phẩm bằng cách dùng các tác vụ ở phần trạng thái.Ở đây có duyệt đơn và hủy đơn.
		Sau khi admin duyệt thì cửa hàng sẽ giao hàng và khi sản phẩm đến tay người dùng,trên tài khoản của người dùng sẽ cập nhật trạng thái của đơn hàng.
Khách hàng:
		Trong phần khách hàng ở đây admin có thểm kiểm soát được các tài khoản mà khách hàng đã đăng kí.
 
Hình 83: Giao diện khách hàng
	Admin có thể khóa hoặc xóa các tài khoản mà khách hàng không muốn sử dụng nữa hoặc do vi phạm tiêu chuẩn của web hay các tài khoản ảo. Bằng cách lựa chọn các tác vụ trong phần Hành động.
    
Hình 84: Giao diện khóa , xóa tài khoản 
		Cũng giống như các tác vụ trên admin cũng có thể tìm kiếm tài khoản nhanh bằng cách nhập các kí tự để tìm kiếm…
 
Hình 85: Giao diện tìm kiếm tài khoản 
		Cuối cùng admin cũng có thể tạo các tài khoản mới cho các khách hàng chưa biết tạo tài khoản hay các khách hàng đến trực tiếp cửa hàng mà chưa có tài khoản bằng cách click vào Thêm người dùng
		Sau khi click vào thêm người dùng admin sẽ nhập các thông tin cơ bản để tạo tài khoản: 
 
Hình 86: Form thêm tài khoản 
		Sau khi thêm hệ thống sẽ thông báo cho admin biết tài khoản đã được tạo thành công. 
Tin tức: 
Thêm sửa xóa tin tức, đường dẫn tới các tin tức mới nhất 
 
Hình 87: Giao diện tin tức 
 
3.9 Giao diện trên thiết bị di động 
	Giao diện được tích hợp trên đa nền tảng vd trên nền tảng mobile:
 
Hình 88: Giao diện trên thiết bị di động
 
3.10 Giao diện Chat AI 
	Nơi để người dùng hỏi các câu hỏi và nhận được câu trả lời 24/7 của AI mà không phải chờ đợi thời gian từ nhân viên tư vấn.Giúp tiết kiệm được thời gian nhân lực …
 
Hình 89: Giao diện Chat AI


# Web Deployment:

https://mobliestore88.000webhostapp.com/
