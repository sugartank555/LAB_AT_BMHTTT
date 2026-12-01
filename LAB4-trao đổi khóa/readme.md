
# LAB 4 – TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

## 1. Thông tin sinh viên

- **Họ và tên:** Bùi Hải Dương
- **Mã số sinh viên:** 1150080012
- **Lớp:** 11DH_CNPM1
- **Học phần:** An toàn và Bảo mật thông tin
- **Bài thực hành:** LAB 4 – Trao đổi khóa Diffie–Hellman và TCP Socket
- **Môi trường phát triển:** Eclipse IDE, Java JDK 17, Maven, SQL Server 2022 Express

---

## 2. Giới thiệu đề tài

LAB 4 tập trung tìm hiểu giao thức trao đổi khóa Diffie–Hellman và ứng dụng trong việc mã hóa dữ liệu truyền qua mạng TCP Socket.

Chương trình mô phỏng quá trình trao đổi khóa giữa Alice và Bob, sử dụng khóa chung để mã hóa dữ liệu bằng DES, đồng thời xây dựng hệ thống Client–Server sử dụng AES-GCM để bảo vệ thông điệp.

### Mục tiêu thực hiện

- Hiểu nguyên lý hoạt động của giao thức Diffie–Hellman.
- Sinh cặp khóa công khai và khóa riêng.
- Trao đổi khóa công khai giữa Alice và Bob.
- Tính toán bí mật chung từ hai cặp khóa.
- Sử dụng SHA-256 để dẫn xuất khóa DES và AES.
- Mã hóa và giải mã dữ liệu bằng DES-CBC.
- Xây dựng TCP Socket Server và Client bằng Java.
- Mã hóa thông điệp truyền qua mạng bằng AES-GCM.
- Xây dựng giao diện Java Swing cho Server và Client.
- Kết nối SQL Server để lưu lịch sử thao tác.

---

## 3. Công nghệ sử dụng

| Công nghệ | Mục đích |
|---|---|
| Java JDK 17 | Ngôn ngữ lập trình chính |
| Eclipse IDE | Phát triển và chạy chương trình |
| Apache Maven | Quản lý project và thư viện |
| Java Swing | Thiết kế giao diện desktop |
| Diffie–Hellman 2048 bit | Trao đổi khóa bí mật |
| SHA-256 | Dẫn xuất khóa và tạo fingerprint |
| DES/CBC/PKCS5Padding | Mã hóa minh họa bằng khóa chung |
| AES/GCM/NoPadding | Mã hóa và xác thực thông điệp Socket |
| Java Socket API | Xây dựng kết nối TCP Client–Server |
| Microsoft SQL Server 2022 Express | Lưu lịch sử sự kiện |
| Microsoft JDBC Driver | Kết nối Java với SQL Server |

**Lưu ý:** DES được sử dụng để minh họa trong bài thực hành, không phù hợp cho các hệ thống bảo mật hiện đại.

---

## 4. Cấu trúc thư mục project

```text
LAB4_DHSocket/
│
├── pom.xml
├── README.md
│
├── src/
│   └── main/
│       └── java/
│           └── week_04/
│               ├── CryptoUtil.java
│               ├── LocalExchange.java
│               ├── FileTextIO.java
│               ├── DbConfig.java
│               ├── HistoryDao.java
│               ├── SocketProtocol.java
│               ├── ServerWorker.java
│               │
│               ├── socket_Server.java
│               ├── socket_Client.java
│               │
│               ├── frm_Alice.java
│               ├── frm_Bob.java
│               ├── frm_DESCS.java
│               ├── frm_socket_Server.java
│               ├── frm_socket_Client.java
│               ├── frm_KetNoiSQL.java
│               ├── frm_LichSu.java
│               └── frm_Menu.java
│
├── sql/
│   ├── 01_Tao_CSDL.sql
│   ├── 02_Tao_User_SQL.sql
│   └── 03_KiemTra_LichSu.sql
│
├── data_lab4/
│   ├── A.pub
│   ├── B.pub
│   ├── A.txt
│   └── B.txt
│
└── screenshots/
    ├── 00_Menu.png
    ├── 01_Alice.png
    ├── 02_Bob.png
    ├── 03_DESCS.png
    ├── 04_Socket_CLI_Server.png
    ├── 05_Socket_CLI_Client.png
    ├── 06_Socket_Swing_Server.png
    ├── 07_Socket_Swing_Client.png
    ├── 08_SQL_History.png
    └── 09_SQL_SSMS.png
```

**Ghi chú:** Thư mục `data_lab4` được tạo khi chạy chương trình. Các file khóa và dữ liệu phát sinh không cần đưa lên GitHub. Thư mục `screenshots` chứa ảnh chụp kết quả thực tế.

---

## 5. Quá trình thực hiện

### Bước 1: Chuẩn bị môi trường

Cài đặt và cấu hình:

- Eclipse IDE
- Java JDK 17
- Apache Maven
- SQL Server 2022 Express
- SQL Server Management Studio

Kiểm tra Java:

```bash
java -version
javac -version
```

Tạo Maven Project với cấu hình:

```text
Project Name: LAB4_DHSocket
Group ID: vn.edu.lab
Artifact ID: LAB4_DHSocket
Version: 1.0-SNAPSHOT
Packaging: jar
Package: week_04
```

Thêm Microsoft JDBC Driver vào `pom.xml`.

### Bước 2: Xây dựng các lớp hỗ trợ

**CryptoUtil.java**

Cung cấp các chức năng:

- Sinh khóa Diffie–Hellman 2048 bit.
- Tính bí mật chung.
- Chuyển đổi HEX và Base64.
- Tạo fingerprint SHA-256.
- Dẫn xuất khóa DES 8 byte và AES 16 byte.
- Mã hóa và giải mã DES-CBC.
- Mã hóa và giải mã AES-GCM.

**LocalExchange.java**

Hỗ trợ trao đổi khóa giữa Alice và Bob thông qua các file trong `data_lab4`.

**FileTextIO.java**

Thực hiện đọc và ghi file văn bản UTF-8.

### Bước 3: Xây dựng giao diện Alice và Bob

Tạo hai form:

- `frm_Alice.java`
- `frm_Bob.java`

Chức năng:

1. Generate Key.
2. Display Public Key của đối phương.
3. Make Secret Key.
4. Tạo fingerprint.
5. Dẫn xuất và lưu khóa DES.

### Bước 4: Xây dựng DESCS

Tạo `frm_DESCS.java` với các chức năng:

- Open Alice's Key.
- Open Bob's Key.
- Encrypt.
- Decrypt.
- Save to File.
- Open File.

### Bước 5: Xây dựng TCP Socket Console

Tạo `socket_Server.java` và `socket_Client.java`.

Server mở cổng TCP `12345`, chờ Client kết nối và thực hiện trao đổi khóa Diffie–Hellman.

Sau khi trao đổi khóa, Client mã hóa thông điệp bằng AES-GCM trước khi gửi. Server nhận Ciphertext và giải mã để khôi phục Plaintext.

### Bước 6: Xây dựng TCP Socket Swing

Tạo giao diện:

- `frm_socket_Server.java`
- `frm_socket_Client.java`

Server sử dụng `ServerWorker` chạy trên luồng nền nhằm tránh làm treo giao diện khi chờ kết nối.

### Bước 7: Tích hợp SQL Server

Tạo database `LAB4_DHSocket` và bảng `dbo.EventHistory`.

Ứng dụng ghi lịch sử các thao tác thành công hoặc thất bại.

### Bước 8: Xây dựng menu chính

Tạo `frm_Menu.java`, cho phép mở các chức năng của LAB 4 từ một cửa sổ duy nhất.

---

## 6. Bài 4.1 – Trao đổi khóa Diffie–Hellman

### 6.1. Nguyên lý hoạt động

Diffie–Hellman cho phép hai bên tạo được cùng một bí mật chung thông qua việc trao đổi khóa công khai.

Ví dụ số học:

```text
p = 23
g = 5

Alice:
a = 6
A = 5^6 mod 23 = 8

Bob:
b = 15
B = 5^15 mod 23 = 19

Shared Secret:
Alice: K = 19^6 mod 23 = 2
Bob:   K = 8^15 mod 23 = 2
```

Hai bên tính được cùng một giá trị `K = 2` dù không trao đổi khóa riêng.

Trong chương trình thực hành, Diffie–Hellman sử dụng khóa 2048 bit.

### 6.2. Quá trình demo Alice và Bob

**Bước 1:** Mở hai cửa sổ Alice và Bob.

**Bước 2:** Alice nhấn `Alice's Key Generate`.

Chương trình tạo cặp khóa và lưu Public Key vào:

```text
data_lab4/A.pub
```

**Bước 3:** Bob nhấn `Bob's Key Generate`.

Bob sử dụng cùng tham số DH của Alice và lưu Public Key vào:

```text
data_lab4/B.pub
```

**Bước 4:** Alice nhấn `Bob's Key Display`, Bob nhấn `Alice's Key Display`.

**Bước 5:** Cả hai nhấn `Make Secret Key`.

**Bước 6:** Cả hai nhấn `Encrypt Secret Key`.

### 6.3. Kết quả mong đợi

| Thành phần | Alice | Bob |
|---|---|---|
| Shared Secret | Giống Bob | Giống Alice |
| Fingerprint SHA-256 | Trùng Bob | Trùng Alice |
| DES Key | Trùng Bob | Trùng Alice |

Ví dụ fingerprint và khóa DES từ tài liệu hướng dẫn:

```text
Alice fingerprint: 786DA3BBD229EA2F
Bob fingerprint:   786DA3BBD229EA2F

Alice DES Key: 95264EEF24F5F710
Bob DES Key:   95264EEF24F5F710
```

Các giá trị thực tế thay đổi theo mỗi lần tạo khóa.

**Ảnh minh chứng:**

![Alice Diffie-Hellman](screenshots/01_Alice.png)

![Bob Diffie-Hellman](screenshots/02_Bob.png)

---

## 7. DESCS – Mã hóa bằng khóa chung

**Thuật toán:** DES/CBC/PKCS5Padding.

Chương trình sử dụng khóa DES được dẫn xuất từ bí mật chung Diffie–Hellman.

### Dữ liệu kiểm thử

```text
Plaintext: Thong diep bi mat cua Alice gui Bob
Key: Nạp từ A.txt hoặc B.txt
```

### Các bước thực hiện

1. Mở `frm_DESCS`.
2. Nhấn Open Alice's Key.
3. Nhập Plaintext.
4. Nhấn Encrypt.
5. Xóa Plaintext.
6. Nhấn Open Bob's Key.
7. Nhấn Decrypt.
8. Kiểm tra kết quả.

### Kết quả mong đợi

```text
Plaintext ban đầu:
Thong diep bi mat cua Alice gui Bob

Ciphertext:
[Chuỗi Base64 được tạo ngẫu nhiên]

Plaintext sau giải mã:
Thong diep bi mat cua Alice gui Bob
```

Chương trình cũng hỗ trợ lưu bản mã và mở lại từ file `.txt`.

Nếu sử dụng khóa sai, chương trình có thể báo lỗi giải mã hoặc tạo ra dữ liệu không hợp lệ. DES-CBC không cung cấp cơ chế xác thực dữ liệu.

**Ảnh minh chứng:**

![DESCS](screenshots/03_DESCS.png)

---

## 8. Bài 4.2 – Diffie–Hellman với TCP Socket

### 8.1. Nguyên lý

Ứng dụng sử dụng TCP Socket để kết nối Server và Client.

Quy trình:

1. Server mở cổng TCP 12345.
2. Client kết nối đến Server.
3. Hai bên trao đổi Public Key Diffie–Hellman.
4. Hai bên tạo cùng khóa AES.
5. Client mã hóa thông điệp bằng AES-GCM.
6. Server nhận Ciphertext và giải mã.
7. Client ngắt kết nối.

### 8.2. Demo Socket Console

Chạy Server trước:

```text
socket_Server.java
```

Kết quả mong đợi:

```text
SERVER: dang nghe cong TCP 12345 ...
```

Sau đó chạy Client:

```text
socket_Client.java
```

Nhập:

```text
Hello Server
Xin chao Lab 4
exit
```

**Kết quả mong đợi phía Client:**

```text
CLIENT: da ket noi 127.0.0.1:12345

Nhap thong diep: Hello Server
Da gui ciphertext: [Base64]

Nhap thong diep: Xin chao Lab 4
Da gui ciphertext: [Base64]

CLIENT: da ngat ket noi.
```

**Kết quả mong đợi phía Server:**

```text
SERVER: dang nghe cong TCP 12345 ...

Client ket noi thanh cong.

Ciphertext nhan duoc: [Base64]
Plaintext giai ma: Hello Server

Ciphertext nhan duoc: [Base64]
Plaintext giai ma: Xin chao Lab 4

Client da ngat ket noi.
```

Các chuỗi Ciphertext thay đổi giữa các lần chạy do nonce ngẫu nhiên.

**Ảnh minh chứng:**

![Socket CLI Server](screenshots/04_Socket_CLI_Server.png)

![Socket CLI Client](screenshots/05_Socket_CLI_Client.png)

### 8.3. Demo Socket Swing

Mở `frm_socket_Server.java`.

**Thông số Server:**

```text
Port: 12345
```

Nhấn Start.

Tiếp theo mở `frm_socket_Client.java`.

**Thông số Client:**

```text
Host: 127.0.0.1
Port: 12345
```

Nhấn Connect.

Nhập:

```text
Xin chao Lab 4
```

Nhấn Send to Server.

**Kết quả mong đợi:**

- Client kết nối thành công.
- Server nhận Ciphertext Base64.
- Server giải mã được `Xin chao Lab 4`.
- Hai bên hiển thị fingerprint AES giống nhau.
- Client có thể Disconnect và Server có thể Stop.

**Ảnh minh chứng:**

![Socket Swing Server](screenshots/06_Socket_Swing_Server.png)

![Socket Swing Client](screenshots/07_Socket_Swing_Client.png)

---

## 9. SQL Server – Lưu lịch sử sự kiện

### 9.1. Cấu hình kết nối

| Thuộc tính | Giá trị |
|---|---|
| SQL Server | SQL Server 2022 Express |
| Instance | SUGAR |
| Server | 127.0.0.1 |
| Port | 14333 |
| Database | LAB4_DHSocket |
| User | lab4_user |
| Authentication | SQL Server Authentication |

Mật khẩu được nhập trên form kết nối, không lưu trực tiếp trong mã nguồn Java.

### 9.2. Tạo database

Trong SQL Server Management Studio, chạy các script:

```text
sql/01_Tao_CSDL.sql
sql/02_Tao_User_SQL.sql
```

Database chứa bảng:

```text
dbo.EventHistory
```

Các trường dữ liệu:

| Trường | Ý nghĩa |
|---|---|
| id | Mã sự kiện |
| event_time | Thời điểm thực hiện |
| actor | Tác nhân |
| action_name | Tên thao tác |
| result_status | Trạng thái kết quả |

### 9.3. Kiểm tra lịch sử bằng SQL

```sql
USE LAB4_DHSocket;
GO

SELECT TOP (50)
    id,
    event_time,
    actor,
    action_name,
    result_status
FROM dbo.EventHistory
ORDER BY id DESC;
GO

SELECT
    actor,
    action_name,
    COUNT(*) AS SoLan
FROM dbo.EventHistory
GROUP BY actor, action_name
ORDER BY actor, action_name;
GO
```

### Kết quả mong đợi

- Có lịch sử Generate Key.
- Có lịch sử Make Secret Key.
- Có lịch sử Encrypt và Decrypt.
- Có lịch sử Server nhận kết nối.
- Có lịch sử Client gửi thông điệp.
- Các sự kiện có trạng thái SUCCESS hoặc FAIL.

Không lưu Plaintext, Private Key hay Shared Secret vào database.

**Ảnh minh chứng:**

![SQL History](screenshots/08_SQL_History.png)

![SQL SSMS](screenshots/09_SQL_SSMS.png)

---

## 10. Hướng dẫn chạy project bằng Eclipse

### Bước 1: Import project

Mở Eclipse IDE:

```text
File → Import → Maven → Existing Maven Projects
```

Chọn thư mục:

```text
LAB4_DHSocket
```

Nhấn Finish.

### Bước 2: Cập nhật Maven

Nhấp chuột phải project:

```text
Maven → Update Project → OK
```

Kiểm tra project sử dụng Java JDK 17.

### Bước 3: Chạy menu chính

Mở:

```text
src/main/java/week_04/frm_Menu.java
```

Nhấp chuột phải:

```text
Run As → Java Application
```

### Bước 4: Chạy các chức năng

Các bài có thể mở trực tiếp từ menu.

Riêng Socket CLI cần chạy hai file Java:

```text
socket_Server.java
socket_Client.java
```

Chạy Server trước, sau đó mới chạy Client.

### Bước 5: Kết nối SQL Server

Chạy script tạo database và tài khoản trong SSMS.

Mở **Kết nối SQL Server** trên menu, nhập thông tin và nhấn Test Connection.

Sau khi kết nối thành công, thực hiện các thao tác rồi mở **Xem lịch sử** để kiểm tra.

---

## 11. Bảng tổng hợp kiểm thử

| STT | Nội dung | Kết quả mong đợi | Trạng thái thực tế |
|---|---|---|---|
| 1 | Alice Generate Key | Tạo A.pub | Cần xác nhận |
| 2 | Bob Generate Key | Tạo B.pub | Cần xác nhận |
| 3 | Make Secret Key | Hai khóa chung giống nhau | Cần xác nhận |
| 4 | Fingerprint | Alice và Bob trùng nhau | Cần xác nhận |
| 5 | DESCS Encrypt | Tạo Ciphertext Base64 | Cần xác nhận |
| 6 | DESCS Decrypt | Khôi phục đúng Plaintext | Cần xác nhận |
| 7 | Socket CLI | Gửi và nhận thông điệp | Cần xác nhận |
| 8 | Socket Swing | Kết nối và truyền dữ liệu | Cần xác nhận |
| 9 | SQL Server | Kết nối thành công | Cần xác nhận |
| 10 | EventHistory | Lưu lịch sử các thao tác | Cần xác nhận |

Các trạng thái cần được cập nhật sau khi chạy và chụp ảnh minh chứng thực tế trên máy.

---

## 12. Nhận xét và đánh giá

### Kiến thức đạt được

Qua quá trình thực hiện LAB 4, bài thực hành giúp củng cố các kiến thức:

- Nguyên lý trao đổi khóa Diffie–Hellman.
- Sự khác biệt giữa Public Key, Private Key và Shared Secret.
- Dẫn xuất khóa mã hóa từ bí mật chung.
- Sử dụng DES-CBC và AES-GCM.
- Thiết lập kết nối TCP Socket bằng Java.
- Xây dựng ứng dụng Client–Server.
- Sử dụng luồng nền để xử lý kết nối mạng.
- Kết nối SQL Server thông qua JDBC.
- Lưu trữ và truy vấn lịch sử sự kiện.

### Hạn chế

- Diffie–Hellman cơ bản chưa xác thực danh tính hai bên.
- Giao thức có thể bị tấn công Man-in-the-Middle nếu khóa công khai bị thay thế.
- DES không còn phù hợp với yêu cầu bảo mật hiện đại.
- Chương trình phục vụ mục đích học tập, chưa triển khai PKI hoặc chứng chỉ số.
- Socket được thử nghiệm chủ yếu trên localhost.

---

## 13. Kết luận

LAB 4 giúp tìm hiểu giao thức Diffie–Hellman và cách ứng dụng bí mật chung vào việc mã hóa dữ liệu.

Thông qua chương trình Alice–Bob, sinh viên hiểu được quá trình trao đổi khóa công khai và tạo khóa chung mà không cần gửi trực tiếp khóa bí mật qua mạng.

Việc kết hợp Diffie–Hellman với DES và AES-GCM cho thấy cách sử dụng khóa chung trong các hệ thống truyền thông mã hóa.

Bên cạnh đó, bài thực hành giúp nâng cao kỹ năng lập trình Java, Java Swing, TCP Socket, xử lý đa luồng, JDBC và Microsoft SQL Server.

---

## 14. Tài liệu tham khảo

1. Tài liệu hướng dẫn thực hành LAB 4 – Trao đổi khóa Diffie–Hellman và TCP Socket.
2. Oracle Java Cryptography Architecture Documentation.
3. Oracle Java Networking API Documentation.
4. Microsoft JDBC Driver for SQL Server Documentation.
5. RFC 2631 – Diffie-Hellman Key Agreement Method.

---

**Sinh viên thực hiện:** Bùi Hải Dương  
**MSSV:** 1150080012  
**Học phần:** An toàn và Bảo mật thông tin  
**Bài thực hành:** LAB 4 – Trao đổi khóa Diffie–Hellman và TCP Socket
