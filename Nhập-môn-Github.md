Đây là note giúp các bạn dễ dàng hiểu được github và cách sử dụng chúng để dễ dàng sử dụng trong những dự án của NKSC cũng như của riêng bạn.

# Github là gì ?
Theo Wikipedia thì Github là một kho lưu trữ mã nguồn miễn phí. Nói dễ hiểu thì Github cho phép bạn lấy code người khác về hoàn toàn nhanh gọn và dễ dàng với mức phí bằng không.

# Github có gì ?
Github có rất nhiều tính năng nhưng 3 tính năng thường thấy nhất của Github là:
### Lưu trữ:
Việc lưu trữ code trên Github cũng khá giống với lưu trữ văn bản hoặc hình ảnh lên Drive thôi. Nhưng Github có một khác biệt nổi trội là Github lưu trữ theo ngôn ngữ lập trình mà code của bạn viết (thật ra là nó check cái đuôi của file thôi lol).
### Tham khảo:
Có 3 thứ lập bất kì trình viên không thể thiếu: một cái máy tính, Stackoverflow, và Github. Github, như mình đã nói phía trên, cho phép bạn "lụm" code của người khác về cực kì nhanh và rẻ. Nhiều lập trình viên lão làng thường gợi ý bạn lấy code của những người đi trước thay vì chật vật tự viết lại để có được hiệu suất tốt nhất (trừ khi bạn muốn viết lại để hiểu rõ hơn hoặc luyện tư duy).

**Lưu ý:** hiểu code rồi hẵng copy chứ không hiểu thì coi chừng, nổ cả dự án đấy !
### Chỉnh sửa:
Khi code của bạn nằm trên Github ở chế độ công khai thì sẽ có vô số người có thể va ánh mắt vào code ấy. Lỡ đâu một lão làng nào đấy bỗng thấy bạn sai bét nhè hoặc code dỡ dáy thì Github có tính năng đóng góp cho creator băng **pull requests**. Ông lão làng ấy sẽ sửa lại code của bạn sao cho đẹp đẽ hoặc chính xác hơn, sau đó Github sẽ gửi thông báo cho bạn, bạn đọc code, thấy "ơ hợp lý thế nhờ" và apply cái code ấy lên code cũ của mình. Tính năng này cực kì hữu dụng khi có dự án nhóm, thành viên có thể đóng góp code (nếu chia ra code từng phần).

**Lưu ý:** nếu có pull requests thì nhớ đọc kĩ, không thì apply code của thằng ất ơ nào đấy là toang đó !


# Hướng dẫn sử dụng Github đơn giản
Mình recommend các bạn sử dụng phần mềm Git(*) để dễ dàng sử dụng trên desktop.
Các bạn tải và cài đặt bình thường (bấm next hoài thôi lol). Sau đấy để sử dụng thì chỉ cần bấm chuột phải vào bất cứ đâu trống, trên thanh menu của bạn sẽ có thêm 2 options là Git GUI Here và Git Bash Here. Hãy bấm vào **Git Bash Here** để mở ra một cửa sổ gần giống với terminal dành riêng cho git.

## Tạo repo:
Repo (viết tắt của repository: cái kho) như là tìm một cái thùng nào đấy để quăng hết vào bên trong mọi thứ liên quan đến dự án của mình. Khá đơn giản và dễ nhớ với lệnh:
```
git init
```
Lệnh này giúp cho bạn tạo ra hidden folder **.git** để liên kết với github của bạn.

**Lưu ý:** sau khi sử dụng lệnh này sẽ không được update lên github mà phải qua các lệnh khác.

## Clone repo:
Clone là chức năng như tải xuống, điểm đặc biệt là sau khi clone về và chỉnh sửa, các bạn có thể pull requests hoặc commit vào chính repo cũ. Lệnh để sử dụng clone:
```
git clone <link của repo đấy>
```
Ví dụ, nếu ta muốn clone project này xuống thì:
```
git clone https://github.com/ptnksteamclub/Introduce-to-Github
```

## Upload:
### Đơn giản hóa:
Để hiểu được những khái niệm phía dưới hoạt động thế nào, mình sẽ tạo ra 3 thư mục lớn liên kiết với nhau. Mình gọi 3 thư mục là A - B - C. Với A là thư mục trên github chúng ta thấy, C là thư mục đã clone về trên desktop của chúng ta, và B là thư mục trung gian nằm ở trên git. C chỉ đẩy được lên B, và B chỉ đẩy được lên A thôi mặc dù ta clone từ A xuống C.

### Add - commit - push:
#### Add:
Bạn sẽ upload một hoặc nhiều tập tin hoặc thư mục từ C lên B bằng cách đánh lệnh:
```
git add <tên thư mục hoặc tập tin>
```
hoặc nếu bạn muốn upload toàn bộ:
```
git add *
```
#### Commit:
Bước add và commit luôn đi song song với nhau, vì thế bạn phải commit ngay sau khi add (giống như xác nhận bạn muốn add vậy). Với cú pháp:
```
git commit -m "<nội dung>"
```
Phần nội dung như là một cái note nho nhỏ để người cùng làm việc với bạn hiểu bạn vừa thay đổi, thêm, bớt thứ gì trong dự án của cả hai. Mặc dù phần nội dung có thể bỏ trống nhưng mình khuyên bạn nên ghi vào dù có là dự án một người để tạo thành thói quen sau này.
#### Push:
Sau khi đã upload hết lên B thì ta lại push từ B lên A. Cú pháp lần này là:
```
git push origin master
```
bạn có thể thay đổi master thành bất kì nhánh (branch(**)) nào bạn muốn. Còn origin chính là tập tin là B của chúng ta.



# Ghi chú và link tham khảo:
(*) https://git-scm.com/downloads

(**) https://guides.github.com/introduction/flow/

Link dễ tham khảo hơn nếu đã nắm rõ các khái niệm: https://rogerdudler.github.io/git-guide/index.vi.html

Xóa files trong github: https://help.github.com/en/github/managing-large-files/removing-files-from-a-repositorys-history

Link fanpage NKSC: https://www.facebook.com/ptnksteam