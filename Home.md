Welcome to the Polkit-Pkexec wiki!
Pwnkit Polkit Pkexec 


***
Giới thiệu
***

Polkit là bộ công cụ mặc định được cái đặt trên rất nhiều phiên bản phân phôi linux để kiểm soát và xử lý các đặc quyền trên hệ thống. Nó được
sử dụng để cho phép các tiến trình không có đặc quyền giao tiếp với các tiến trình có đặc quyền quy trình.
Pokit Pkexec được biết đến với cái tên CVE-2021-2034. Lỗ hổng này được dùng để leo thang phân quyền trong các ứng dụng hay những câu 
lệnh trong nhân unix (linux). Câu lệnh "pkexec" cho phép một User A có thể thực thi câu lệnh với quyền của User B. User B có thể mang giá trị của
root nếu value username không được xác định.


***
Phân tích
***

Polkit được chạy cmd với cú pháp câu lệnh: 
	pkexec [ -user username ] PROGRAM [ AGRUMENTS ...]
Ứng dụng được chạy trên ngôn ngữ lập trình C, nên chúng ta có thể hiểu được flow code của ứng dụng từ đó sẽ dễ dàng hiểu vấn đề để giải quyết. Polkit sử
dụng cấu trúc STACK theo nguyên lý LIFO(Last in, First out), dùng để lưu trữ phần tử của 1 mảng ARGV và ENVP

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/df501e1c-31fa-4597-990d-a88e3fd76afc)

Các phần tử ARGV và ENVP được sắp xếp liền kề (các phần từ kế tiếp phần tử cuối cùng cua mảng ARGV (ARGV[ARGC]) chính là phần tử bắt đầu của mảng ENVP (ENVP[0])).

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/d6489fce-7e3f-450d-bd22-0e98f67686af)

Giả sử chúng ta chạy chương trình pkexec thỏa mãn điều kiện sau:

* argv là một mảng trống: {NULL}
* envp bao gồm: {“somefile”, “PATH=execdir”, NULL}
* Tạo một file thực thi trong đường dẫn execdir là execdir/somefile, đường dẫn này lại nằm ở đường dẫn hiện tại (current working directory).
Khi đó stack frame của hàm main() sẽ được biểu diễn như sau:

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/93736826-79e7-480a-94a0-f35a9f12c880)

Để có thể leo quyền thông qua Polkit thì chúng ta cần phải set được id của root, chúng ta sẽ dùng out of bound write và read (2 bài phân tích trước). Nhưng để có thể out of bound, chúng ta cần biết phương thức giao tiếp của polkit. Đó chính là thư viện gconv

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/f37b12a6-3421-4591-967d-ed9891c43a0e)

Chương trình pkexec như đã phân tích ở trên sẽ viết lại envp[0] từ exploit thành GCONV_PATH=./exploit - một biến môi trường mới. Tiếp theo, tại bước validate các biến môi trường mà chúng ta cung cấp, từ envp[0] đến envp[2]. Tại envp[2], ví dụ ta đặt SHELL=/not/in/etc/shells, khi đó qua bước validate thì chương trình sẽ xác nhận đây không phải một SHELL path hợp lệ, do đó sẽ trigger hàm g_printerr() để in ra lỗi. Hàm g_printerr() sẽ nhảy đến envp[3], thấy CHARSET=NOT_UTF8, không phải là UTF-8, do đó nó lại trigger tiếp hàm iconv_open() để giúp nó chuyển dạng encoding của thông báo lỗi về dạng NOT_UTF8. Hàm iconv_open() sẽ tham chiếu đến conversion file, được quy định là sẽ nằm ở biến môi trường GCONV_PATH. Mà GCONV_PATH lại chứa đường dẫn mã khai thác mà ta đã đặt từ trước, do iconv_open() sẽ nạp vào mã khai thác vào và thực thi nó, đồng nghĩa là chúng ta đã leo root thành công. 


***

các bước thực hiện 


***

Như đã phân tích các luồng thực hiện code của polkit, chúng ta sẽ có ý tưởng như sau :
* Biến argv thành một mảng trống chỉ có 1 phần tử NULL.

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/b9c82655-01ba-4cd8-8dd5-86e4d213ba4f)

* Đẩy vào mảng envp các giá trị như sau: {“exploit”, “PATH=GCONV_PATH=.”, “SHELL=<an arbitrary excutable file>”, “CHARSET=<something other than "UTF- 
  8">”, NULL}.

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/5276e0e4-cb46-4730-9533-03803cfb2144)

* Tạo một đường dẫn có tên là GCONV_PATH=..

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/153794cc-b889-4343-bda2-6c0a2bbed77b)

* Tạo một file thực thi trong đường dẫn GCONV_PATH=., giả sử nó tên là exploit, và trong đấy chứa các câu lệnh ta cần chạy với quyền root như bash chẳng 
  hạn, để đường dẫn cuối cùng sẽ là GCONV_PATH=./exploit.

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/23e08121-bf5f-4346-bb92-c3973189eb35)

Với user ducnorth, sau khi chạy command id

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/108a05e9-16e3-4b68-affc-be649499c77b)

Sau khi thực hiện leo quyền 

![image](https://github.com/ducnorth2712/Polkit-Pkexec/assets/112828799/591cca0f-a308-418f-aaf7-ad8af342f82a)


