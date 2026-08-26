## Worm Sasser 2004 Research

<p align="center">
&#x20; <img src="./image/Sasser.png" alt="Sasser.png">
</p>

Như tiêu đề của bài viết thì nay tụi mình sẻ mổ xẻ nhanh con **Worm** này , tui k có tính viết bài này lắm vì trong bài này của tui gặp khá nhiều **stuck** : 
+ Code exploit chỉ chứa ruột chứ kp hàng real 100% của con Worm này ! 
+  Payload thất bại vì k thể dùng kỹ thuật Nopsled được ! ( k thể mở backdoor ) 
+ Không chứa code lây nhiễm mạng ( AI có thể giúp nhưng t nản quá hai ơi ) 

Để mà có ích cho mấy ông thì tui nghĩ mình sẽ viết về những cái stuck của tui nhiều hơn , hi vọng nó sẽ giúp mấy ông chưa từng setup mấy cái này có thể né được những ổ gà này TT 

## Root Cause ? 
**1. Lỗi tràn bộ đệm trên Stack (Code-Level)**

-   **Không kiểm soát độ dài chuỗi đầu vào (Unchecked Buffer Copy):** Bên trong thư viện `lsasrv.dll`, hàm xử lý RPC `DsRolepGetComputerRole` (giao diện `dssetup`) khai báo một mảng bộ đệm tĩnh trên Stack. Khi tiếp nhận tham số chuỗi từ gói tin mạng, hàm thực hiện vòng lặp sao chép chuỗi Unicode mà hoàn toàn không kiểm tra độ dài (tương tự như lỗi của hàm `wcscpy` hay `gets` không giới hạn).
    
-   **Ghi đè dòng điều khiển (Control Flow Hijacking):** Dữ liệu chuỗi dài bất thường từ mạng tràn qua biên bộ nhớ, đè nát các biến cục bộ, ghi đè `EBP` và thế chỗ **Return Address (địa chỉ trả về)** của hàm bằng địa chỉ do kẻ tấn công điều khiển.
    

**2. Kiến trúc & phân quyền (Architecture & Privilege)**

-   **Cho phép kết nối nặc danh (Unauthenticated / Null Session):** Dịch vụ LSASS mở ống dẫn `\PIPE\lsarpc` qua cổng SMB 445 cho phép kết nối ẩn danh (Null Session `IPC$`). Kẻ tấn công không cần tài khoản, mật khẩu hay bất kỳ sự tương tác nào từ phía người dùng (zero-click) vẫn có thể kích hoạt luồng xử lý lỗi.
    
-   **Chạy với đặc quyền tối cao (`NT AUTHORITY\SYSTEM`):** `lsass.exe` là tiến trình quản lý bảo mật lõi của Windows nên luôn chạy dưới quyền `SYSTEM`. Do cơ chế kế thừa tiến trình con, ngay khi mã khai thác chiếm được quyền điều khiển CPU và kích hoạt Shellcode, tiến trình `cmd.exe` sinh ra sẽ lập tức sở hữu toàn bộ quyền lực phần cứng mà không cần phải leo thang đặc quyền thêm (Privilege Escalation).
    

**3. Sự vắng bóng của các cơ chế bảo vệ bộ nhớ (Memory Mitigations)**

-   **Không có ASLR (Address Space Layout Randomization):** Toàn bộ các thư viện hệ thống (`netrap.dll`, `msvcrt.dll`, `kernel32.dll`) luôn được nạp vào các địa chỉ cố định sau mỗi lần khởi động máy. Điều này cho phép mã khai thác gắn cứng (hardcode) các địa chỉ "bàn nhún" như `0x751c123c` (`JMP EBX`) hoặc `0x01004600` (`JMP ESP`) để bắn trúng mục tiêu trên hàng triệu máy tính cùng phiên bản.
    
-   **Không có DEP / NX (Data Execution Prevention):** Vùng nhớ Stack thời kỳ đó được cấp quyền thực thi (`PAGE_EXECUTE_READWRITE`). CPU cho phép chạy trực tiếp các lệnh mã máy (Shellcode) nằm ngay trên ngăn xếp.
    
-   **Chưa có Stack Canary (`/GS`):** Trình biên dịch chưa chèn các giá trị kiểm tra tính toàn vẹn (Security Cookies) trước Return Address để phát hiện hành vi ghi đè trước khi lệnh `RET` được thực thi.
    

**4. Môi trường mạng "phẳng" và không có tường lửa (Network Exposure)**

-   **Tường lửa (Firewall) tắt mặc định:** Trên Windows 2000 và Windows XP trước Service Pack 2, Windows Firewall không được bật sẵn. Cổng 445 và 139 luôn mở toang ra mạng.
    
-   **IP Public trực tiếp:** Thời kỳ 2004, máy tính thường cắm trực tiếp vào modem ADSL để nhận IP Public mà không có NAT (Network Address Translation) che chắn. Sâu Sasser chỉ cần mở 128 luồng sinh IP ngẫu nhiên là có thể đâm thẳng vào hàng triệu máy tính trên toàn cầu.


## STUCK IN SETUP

**1 / Tải bản OS phù hợp !** 
 
Đầu tiên là về môi trường , làm ơn hãy luôn hỏi trong đầu câu này giúp tui **“Có chắc tải đúng bản OS bị lỗi chưa ?”** x 9999. Đó giờ tui chưa setup all in vào mục tiêu và vul cụ thể giống trường hợp này , v nên chỉ vì lơ là nghĩ rằng bản ISO này đã phù hợp r chắc ksao đâu cứ tải về thui ! Tải ~5-10p Cài vào máy ảo thêm ~30p-1h rồi chợt nhận ra rằng , cái bản .iso đó cần tải là ngôn ngữ English TT hiểu cảm giác yomost của tui rứa TT Cũng may là tui vừa đợi setup vừa làm lab khác và nghe nhạc chứ thật ra giận đỏ mặt là có thật ! Ơ mà làm sao tui phát hiện ra mình tải k đúng á ? Đơn giản thui , vì trong đoạn mã exploit tui tìm được , nó có hardcode 1 số lệnh nhảy eip quan trọng , chỉ cần mở debug lên check là biết ngay :

<p align="center">
&#x20; <img src="./image/stuck 1.png" alt="stuck1.png">
</p>

<p align="center">
&#x20; <img src="./image/stuck 2.png" alt="stuck2.png">
</p>

Mấy ông thấy **lệnh nhảy vào ESP tại offset 01004600 chứ ?** Đó , tui tải 1 bản windows OEM gì đó mà đáng ra phải tải đúng bản English , nên thành ra khi bật debug lên thì lệnh nhảy đó sẽ k tồn tại. Qua mỗi bản Win thì mấy cha nội coder lại thêm bớt sửa xóa sẽ làm cho mã asm sinh ra khác nhau TT ( thế là gần 2 tiếng setup công cốc TT ).

**2 / Setup OS từ từ !** 

Tui biết bấm next next là ngon nhất nhưng nếu bước này hiện bất cứ cái gì lên ở bước setup , hãy làm ơn cap màn hình ném vào AI , tuy tui không bị stuck lắm khúc này nhưng nó đã làm tui cũng khá cọc , trong khi AI nó có dữ liệu lớn nên nó sẽ khuyên mình nên click vào cái gì , nên ấn next ở những giai đoạn nào , well điều đó tui nghĩ chắc chắn sẽ an toàn và nhanh hơn việc ae mình cứ ấn next liên tục !!! 

**3 / Snapshot**

Vì tui là newbie nên đây cũng là lần đầu tui dùng snapshot và thật là mừng rớt nước mắt khi có cái này , nó giúp tui đỡ cọc cằn khi đợi thằng Windows XP mở lên :DD , vậy nên lời khuyên là khi mấy ông setup xong OS , cài tool đặt breakpoint đầy đủ , thì hãy chụp nhẹ 1 cái snapshot nhé ~ nó tốn đâu đó khoảng vài trăm mb thui :33 Bù lại nó giúp mấy ông debug lia lịa nếu sai breakpoint / OS crash ! 


## STUCK IN EXPLOIT

Như đã nói , code tui tìm được chỉ chứa viên đạn hiểm ác bay vào tiến trình **lsass** , ừ thì cũng có thêm code backdoor kèm theo nhưng k work mina ơi TT . Tác giả nói đã work trên các bản windows khác mà ổng thử , ừ thì tui nghĩ chắc bản mình dùng k work nên tải hết và setup các bản khác ( tốn ~ 1 ngày TT ) , tuy nhiên éo cái nào work hết á mina TT 

Vậy rốt cuộc nó làm được gì ? Tới đây tui mới thấy chán nè , cảm giác nó mang lại cho tui chẳng khác gì 1 app ring 3 bị tràn bộ đệm rồi crash nhưng lại ở ring 0. Mà màn hình xanh bị crash thì tui đã nhìn chán r nên thành ra hơi buồn vì code exploit của tác giả k work trên máy tui TT 

***Để nói dễ hiểu nghen :***
 Exploit này sẽ bắn 1 gói tin SMB giả mạo vào cổng 445 ( cổng này ngày xưa mở public ngầm ) , khi đi qua 1 số hàm khác thì gói tin này sẽ đi ngang tiến trình **lsass**  và tiến trình này bị lỗi tràn bộ đệm nên payload đã ghi đè xuống dưới RAM ( chắc là do thiếu check ở thời đó - do tui quá nản nên k đi xâu thêm , sợ tẩu hỏa nhập ma ;DD ) , payload trong gói giả mạo SMB có chứa backdoor và 1 cầu tuột **NOP sled** , sau khi chèn xong , đoạn code sẽ khéo léo ghi đè EIP = địa chỉ 1 lệnh nhảy / call mà lệnh nhảy đó sẽ vô tình ( ăn may ) trỏ đúng vào tọa độ shellcode đó ! , lúc đó khi nhảy vào sẽ thực thi đoạn shell mở cổng backdoor ra bên ngoài ! 
 
Kịch bản màu hường nó là như vậy , tuy nhiên loay hoay bên trong suốt 1 tuần hơn , tui mới nhận ra rằng , trước khi vào **lsass** thì gói tin SMB sẽ đi qua 1 thằng ku tiếp nhận và thằng ku đó chỉ nhận tối đa 1 kích thước cố định thui , nên là thành ra đoạn payload mà tui dùng đã bị cắt khoảng 30% phần đuôi TT mà ở phần đuôi đó sẽ có 1 lệnh nhảy ngược lên shell code. Đọc tới đây mấy ông nghĩ tui give up hả ? K hề tui đã spam nát con AI :D nhưng mà thời này k có tri thức thì dùng AI sẽ như shit thui =DD  ~ mất thêm 1 ngày , tui bực quá nên phải chấp nhận đọc hiểu toàn bộ logic code ~ mất nữa ngày ! 

Sau khi đã hiểu bố cục của code tui mới bắt đầu có kiến thức để ra lệnh nó sửa code đúng chỗ và vẫn k work ! Vì như tui nói ở trên là tụi mình bị giới hạn gói tin SMB , mà đó chỉ là 1 nữa vấn đề , nữa còn lại đó chính là ghi đè EIP , dù sửa payload to nhỏ nhưng khi ghi đè EIP , cần phải tuân thủ những thứ sau đây :DD 

+ Phải nhảy vào đúng payload nhưng vì địa chỉ payload lúc đó có khi còn chưa tồn tại vì cần OS xử lý và nạp vào RAM !
=> Nếu nhảy vội vào payload lúc nó chưa được đẻ ra sẽ dẫn tới nhảy vào vùng rác => CrashOS 

+ Phương án thứ 2 là code 1 lệnh nhảy ngược lên đầu payload , VD : 
offset 1 : ...
**offset 2** : payload
offset 3 : ... 
offset 4 : jump **offset 2** 
Nhưng không được vì bị giới hạn gói tin SMB :DD 

+ Phương án thứ 3  là tìm 1 lệnh nhảy thanh ghi nào đó đang chứa địa chỉ gần payload nhưng hỡi ôi , trong OS thanh ghi nhảy múa liên tục thì có chúa mới biết thanh ghi nào sẽ may mắn chứa đúng **offset payload** 

## END
Thế là việc tui làm lần này chỉ có thể tràn bộ đệm vào 1 tiến trình quan trọng của OS khiến nó bị crash , chỉ v thui vì nếu mà tái hiện được 100% thì sẽ có nhiều cái để tụi mình nói hơn :33  , viết tới đây đêm nay tui ngủ sẽ k còn gặp ác mộng nữa , cảm ơn mina đã đọc :DDD 

Coi cho vui : https://www.youtube.com/watch?v=QIoqxAUpM6o nha mina
