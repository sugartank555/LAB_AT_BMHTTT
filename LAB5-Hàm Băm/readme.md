# LAB 5 – HÀM BĂM, CHỨNG CHỈ SỐ VÀ BCRYPT

## 1. Thông tin sinh viên

- **Họ và tên:** Bùi Hải Đường
- **Mã số sinh viên:** 1150080012
- **Lớp:** CNTT1
- **Học phần:** An toàn và Bảo mật thông tin
- **Bài thực hành:** LAB 5 – Hàm băm, Chứng chỉ số và BCrypt
- **Môi trường phát triển:** Eclipse IDE, Java JDK 17, Maven, SQL Server 2022 Express

---

## 2. Giới thiệu đề tài

LAB 5 tập trung tìm hiểu và thực hành các thuật toán hàm băm, kiểm tra tính toàn vẹn của dữ liệu, tạo chứng chỉ số X.509 và bảo vệ mật khẩu bằng BCrypt.

Hàm băm là một thuật toán chuyển đổi dữ liệu đầu vào có độ dài bất kỳ thành một giá trị băm có độ dài cố định. Hàm băm có tính một chiều, cùng dữ liệu đầu vào cho cùng kết quả, và khi thay đổi dữ liệu đầu vào thì giá trị băm thường thay đổi đáng kể.

### Mục tiêu thực hiện

- Tìm hiểu nguyên lý hoạt động của hàm băm.
- Thực hiện băm văn bản bằng MD5.
- Thực hiện băm văn bản bằng SHA-1, SHA-256 và SHA-512.
- So sánh độ dài và kết quả của các thuật toán.
- Kiểm tra tính toàn vẹn của tệp bằng SHA-256.
- Phát hiện tệp bị thay đổi thông qua MATCH/MISMATCH.
- Tạo chứng chỉ X.509 tự ký bằng RSA 2048 bit và SHA256withRSA.
- Thực hiện băm và xác minh mật khẩu bằng BCrypt.
- Xây dựng chức năng đăng ký và đăng nhập sử dụng SQL Server.
- Lưu trữ lịch sử băm, thông tin tài khoản và chứng chỉ.
- Thiết kế giao diện Java Swing để thực hiện các chức năng.

---

## 3. Công nghệ sử dụng

| Công nghệ | Mục đích sử dụng |
|---|---|
| Java JDK 17 | Ngôn ngữ lập trình chính |
| Eclipse IDE | Phát triển và chạy chương trình |
| Apache Maven | Quản lý project và thư viện |
| Java Swing | Xây dựng giao diện desktop |
| MessageDigest | Thực hiện MD5, SHA-1, SHA-256, SHA-512 |
| SHA-256 | Kiểm tra tính toàn vẹn tệp |
| RSA 2048 bit | Tạo cặp khóa cho chứng chỉ X.509 |
| SHA256withRSA | Ký chứng chỉ số |
| BouncyCastle | Hỗ trợ tạo chứng chỉ X.509 |
| jBCrypt | Băm và xác minh mật khẩu |
| Microsoft SQL Server 2022 Express | Lưu trữ dữ liệu |
| Microsoft JDBC Driver | Kết nối Java với SQL Server |

**Lưu ý:** MD5 và SHA-1 đã có những điểm yếu về chống va chạm, chỉ sử dụng trong bài thực hành để nghiên cứu và so sánh.

---

## 4. Cấu trúc thư mục project

```text
LAB5_HamBam/
│
├── pom.xml
├── README.md
│
├── src/
│   └── main/
│       └── java/
│           └── week_05/
│               ├── HashUtil.java
│               ├── FileTextIO.java
│               ├── DbConfig.java
│               ├── HistoryDao.java
│               ├── UserDao.java
│               │
│               ├── MD5Util.java
│               ├── SHAUtil.java
│               ├── FileHashUtil.java
│               ├── SSLUtil.java
│               ├── BCryptUtil.java
│               │
│               ├── frm_MD5.java
│               ├── frm_SHA.java
│               ├── frm_FileHash.java
│               ├── frm_SSL.java
│               ├── frm_BCrypt.java
│               ├── frm_KetNoiSQL.java
│               ├── frm_LichSu.java
│               └── frm_Menu.java
│
├── sql/
│   ├── 01_TAO_CSDL.sql
│   ├── 02_TAO_TAI_KHOAN.sql
│   └── 03_KIEM_TRA.sql
│
├── test-data/
│   └── hopdong.txt
│
└── screenshots/
    ├── 00_Menu.png
    ├── 01_MD5.png
    ├── 02_SHA.png
    ├── 03_FileHash_MATCH.png
    ├── 04_FileHash_MISMATCH.png
    ├── 05_X509_Certificate.png
    ├── 06_X509_Details.png
    ├── 07_BCrypt_Dung.png
    ├── 08_BCrypt_Sai.png
    ├── 09_BCrypt_Login.png
    ├── 10_SQL_Server.png
    └── 11_LichSu.png
```

Thư mục `screenshots` được bổ sung ảnh minh chứng sau khi thực hiện các bài thực hành trên máy.

---

## 5. Quá trình thực hiện

### Bước 1: Chuẩn bị môi trường

Cài đặt và cấu hình:

- Eclipse IDE
- Java JDK 17
- Apache Maven
- Microsoft SQL Server 2022 Express
- SQL Server Management Studio

Kiểm tra Java:

```bash
java -version
javac -version
```

Tạo Maven Project với cấu hình:

```text
Project Name: LAB5_HamBam
Group ID: vn.edu.lab
Artifact ID: LAB5_HamBam
Version: 1.0-SNAPSHOT
Packaging: jar
Package: week_05
```

Các thư viện sử dụng trong `pom.xml`:

- `mssql-jdbc`
- `bcprov-jdk18on`
- `bcpkix-jdk18on`
- `jbcrypt`

### Bước 2: Xây dựng lớp HashUtil

Lớp `HashUtil.java` cung cấp các chức năng băm dữ liệu dùng chung.

Các phương thức chính:

- `hashText()`: Băm chuỗi UTF-8.
- `hashFile()`: Tính giá trị băm của tệp.
- `toHex()`: Chuyển dữ liệu byte sang chuỗi HEX.

Chương trình sử dụng `MessageDigest` có sẵn trong Java để thực hiện các thuật toán.

### Bước 3: Xây dựng lớp FileTextIO

Lớp `FileTextIO.java` hỗ trợ:

- Mở tệp văn bản UTF-8.
- Lưu tệp văn bản.
- Đọc và ghi nội dung thông qua JFileChooser.

### Bước 4: Xây dựng các chức năng LAB 5

Tạo các lớp xử lý và giao diện riêng cho MD5, SHA, File Hash, X.509 và BCrypt.

### Bước 5: Tích hợp SQL Server

Tạo database `LAB5_HamBam` với ba bảng:

- `dbo.HashHistory`
- `dbo.PasswordUsers`
- `dbo.CertificateHistory`

Ứng dụng sử dụng JDBC và PreparedStatement để thực hiện các thao tác truy vấn và lưu dữ liệu.

### Bước 6: Xây dựng menu chính

Tạo `frm_Menu.java` để mở tất cả các chức năng của LAB 5 từ một cửa sổ.

---

## 6. Bài 5.1 – Hàm băm MD5

### 6.1. Giới thiệu

MD5 là thuật toán băm tạo ra giá trị băm 128 bit, tương ứng với 32 ký tự HEX.

MD5 có tính một chiều và cho kết quả cố định với cùng dữ liệu đầu vào. Tuy nhiên, MD5 đã có những lỗ hổng về chống va chạm nên không còn phù hợp cho những ứng dụng cần bảo mật cao.

### 6.2. Quá trình thực hiện

1. Mở giao diện `frm_MD5.java`.
2. Nhập dữ liệu vào ô Plaintext.
3. Nhấn nút MD5 Hash.
4. Chương trình tính giá trị băm.
5. Hiển thị kết quả dưới dạng HEX.
6. Nếu kết nối SQL Server, chương trình ghi lịch sử băm vào database.

### 6.3. Dữ liệu kiểm thử

```text
Plaintext: abc
```

**Kết quả chuẩn:**

```text
900150983cd24fb0d6963f7d28e17f72
```

Độ dài: 32 ký tự HEX.

Kiểm tra chuỗi rỗng:

```text
Plaintext:
```

Kết quả:

```text
d41d8cd98f00b204e9800998ecf8427e
```

### 6.4. Nhận xét

- Cùng dữ liệu đầu vào luôn tạo cùng giá trị băm.
- Thay đổi `abc` thành `abd` khiến giá trị băm thay đổi.
- Kết quả MD5 luôn dài 128 bit.
- MD5 phù hợp để minh họa nguyên lý hàm băm nhưng không nên sử dụng để lưu mật khẩu.

**Ảnh minh chứng:**

![Kết quả MD5](screenshots/01_MD5.png)

---

## 7. Bài 5.2 – Các hàm băm SHA

### 7.1. Giới thiệu

Họ hàm băm SHA gồm nhiều thuật toán với độ dài kết quả khác nhau.

| Thuật toán | Độ dài bit | Số ký tự HEX |
|---|---:|---:|
| SHA-1 | 160 | 40 |
| SHA-256 | 256 | 64 |
| SHA-512 | 512 | 128 |

### 7.2. Quá trình thực hiện

1. Mở `frm_SHA.java`.
2. Nhập Plaintext.
3. Nhấn SHA Hash.
4. Chương trình tính đồng thời SHA-1, SHA-256 và SHA-512.
5. Hiển thị giá trị của từng thuật toán.
6. Ghi lịch sử vào SQL Server nếu đã kết nối.

### 7.3. Dữ liệu kiểm thử

```text
Plaintext: abc
```

**SHA-1:**

```text
a9993e364706816aba3e25717850c26c9cd0d89d
```

**SHA-256:**

```text
ba7816bf8f01cfea414140de5dae2223b00361a396177a9cb410ff61f20015ad
```

**SHA-512:**

```text
ddaf35a193617abacc417349ae20413112e6fa4e89a97ea20a9eeee64b55d39a2192992a274fc1a836ba3c23a3feebbd454d4423643ce80e2a9ac94fa54ca49f
```

### 7.4. Nhận xét

- SHA-1 tạo chuỗi 40 ký tự HEX.
- SHA-256 tạo chuỗi 64 ký tự HEX.
- SHA-512 tạo chuỗi 128 ký tự HEX.
- Thay đổi dữ liệu đầu vào khiến kết quả băm thay đổi.
- SHA-256 và SHA-512 có khả năng chống va chạm tốt hơn SHA-1.

**Ảnh minh chứng:**

![Kết quả SHA](screenshots/02_SHA.png)

---

## 8. Bài 5.3 – Kiểm tra tính toàn vẹn tệp tin

### 8.1. Giới thiệu

Bài thực hành sử dụng SHA-256 để kiểm tra xem tệp tin có bị thay đổi nội dung hay không.

Chương trình tính giá trị băm của tệp và lưu vào file `.sha256`.

Khi cần kiểm tra, chương trình băm lại tệp rồi so sánh với giá trị đã lưu.

### 8.2. Dữ liệu kiểm thử

Tạo tệp `hopdong.txt` với nội dung:

```text
Hợp đồng số 01/2026. Bên A trả cho bên B 10.000.000 đồng.
```

### 8.3. Kiểm tra tệp nguyên vẹn

Các bước:

1. Mở `frm_FileHash.java`.
2. Nhấn Choose File.
3. Chọn `hopdong.txt`.
4. Nhấn File Hash.
5. Nhấn Save Hash để tạo `hopdong.txt.sha256`.
6. Nhấn Verify Hash.

**Kết quả mong đợi:**

```text
MATCH
Tệp KHÔNG bị thay đổi so với lúc Save Hash.
```

**Ảnh minh chứng:**

![File Hash MATCH](screenshots/03_FileHash_MATCH.png)

### 8.4. Kiểm tra tệp bị sửa

Mở `hopdong.txt` trong Notepad và sửa:

```text
10.000.000 đồng
```

Thành:

```text
90.000.000 đồng
```

Lưu tệp rồi nhấn Verify Hash lần nữa mà không cập nhật file `.sha256`.

**Kết quả mong đợi:**

```text
MISMATCH
Tệp ĐÃ BỊ THAY ĐỔI so với lúc Save Hash!
```

**Ảnh minh chứng:**

![File Hash MISMATCH](screenshots/04_FileHash_MISMATCH.png)

### 8.5. Nhận xét

- SHA-256 có thể phát hiện sự thay đổi của nội dung tệp.
- Khi nội dung không thay đổi, kết quả Verify là MATCH.
- Khi nội dung bị sửa, kết quả Verify là MISMATCH.
- Phương pháp này phù hợp kiểm tra tính toàn vẹn khi giá trị băm tham chiếu được bảo vệ khỏi chỉnh sửa.

---

## 9. Bài 5.4 – Tạo chứng chỉ X.509

### 9.1. Giới thiệu

X.509 là định dạng chứng chỉ số được sử dụng để liên kết khóa công khai với thông tin nhận dạng của chủ thể.

Chương trình sử dụng:

- RSA 2048 bit.
- Thuật toán ký SHA256withRSA.
- Chứng chỉ tự ký (Self-Signed).
- Thời hạn chứng chỉ 365 ngày.
- Định dạng PEM.

### 9.2. Dữ liệu kiểm thử

| Trường | Giá trị |
|---|---|
| CN | lab5.local |
| O | Truong Dai hoc |
| OU | Khoa CNTT |
| L | Ho Chi Minh |
| ST | Ho Chi Minh |
| C | VN |

### 9.3. Quá trình thực hiện

1. Mở `frm_SSL.java`.
2. Nhập thông tin chứng chỉ.
3. Nhấn Generate Certificate.
4. Chương trình sinh cặp khóa RSA 2048 bit.
5. Tạo chứng chỉ X.509 tự ký.
6. Hiển thị Subject, Issuer, Serial, Validity và Fingerprint.
7. Nhấn Save Certificate.
8. Lưu chứng chỉ dưới dạng PEM.

### 9.4. Kết quả mong đợi

```text
Subject   : CN=lab5.local, O=Truong Dai hoc, ...
Issuer    : Giống Subject
Serial    : Giá trị ngẫu nhiên
Algorithm : SHA256withRSA
Key       : RSA 2048 bit
Validity  : 365 ngày
```

Nội dung chứng chỉ được xuất dưới dạng:

```text
-----BEGIN CERTIFICATE-----
[Base64 Certificate Data]
-----END CERTIFICATE-----
```

Kiểm tra bằng Windows:

```cmd
certutil -dump lab5_certificate.crt
```

**Ảnh minh chứng:**

![Chứng chỉ X509](screenshots/05_X509_Certificate.png)

![Chi tiết chứng chỉ](screenshots/06_X509_Details.png)

### 9.5. Nhận xét

- Chứng chỉ X.509 chứa khóa công khai và thông tin chủ thể.
- Chứng chỉ tự ký có Subject và Issuer giống nhau.
- Chứng chỉ được ký bằng SHA256withRSA.
- Fingerprint SHA-256 giúp nhận diện nội dung chứng chỉ.
- Chứng chỉ tự ký phục vụ thử nghiệm, không được mặc định tin cậy như chứng chỉ do CA hợp lệ cấp.

---

## 10. Bài 5.5 – Băm mật khẩu bằng BCrypt

### 10.1. Giới thiệu

BCrypt là thuật toán băm mật khẩu được thiết kế để tăng chi phí tính toán, làm chậm quá trình thử đoán mật khẩu.

Chương trình sử dụng thư viện jBCrypt với cost bằng 12.

BCrypt tự sinh salt ngẫu nhiên, do đó cùng một mật khẩu có thể cho ra các chuỗi băm khác nhau.

### 10.2. Dữ liệu kiểm thử

```text
Username: sinhvien01
Password: MatKhau@123
```

### 10.3. Quá trình thực hiện

1. Mở `frm_BCrypt.java`.
2. Nhập Username và Password.
3. Nhấn Hash Password.
4. Chương trình sinh chuỗi BCrypt.
5. Nhấn Verify Password.
6. Kiểm tra kết quả đúng hoặc sai.
7. Kết nối SQL Server.
8. Thực hiện Register SQL và Login SQL.

### 10.4. Kết quả băm mật khẩu

Chuỗi BCrypt có dạng:

```text
$2a$12$[Salt và Hash]
```

Độ dài thông thường: 60 ký tự.

Khi băm cùng mật khẩu `MatKhau@123` hai lần, chương trình tạo ra hai chuỗi băm khác nhau.

Nguyên nhân là mỗi lần băm sử dụng salt ngẫu nhiên mới.

### 10.5. Kiểm thử Verify

**Trường hợp 1: Mật khẩu đúng**

```text
Password: MatKhau@123
Result: ĐÚNG mật khẩu
```

**Trường hợp 2: Mật khẩu sai**

```text
Password: MatKhau@124
Result: SAI mật khẩu
```

**Trường hợp 3: Mật khẩu quá ngắn**

```text
Password: 123
Result: Mật khẩu phải có ít nhất 8 ký tự.
```

### 10.6. Đăng ký và đăng nhập SQL Server

Nhấn Register SQL để lưu Username và BCrypt Hash vào bảng `dbo.PasswordUsers`.

Sau đó nhấn Login SQL để xác thực thông tin.

**Kết quả mong đợi:**

- Đăng ký tài khoản thành công.
- Đăng nhập đúng mật khẩu thành công.
- Sai mật khẩu bị từ chối.
- Username trùng được phát hiện.
- Database không lưu mật khẩu dạng văn bản gốc.

**Ảnh minh chứng:**

![BCrypt đúng](screenshots/07_BCrypt_Dung.png)

![BCrypt sai](screenshots/08_BCrypt_Sai.png)

![BCrypt Login](screenshots/09_BCrypt_Login.png)

---

## 11. SQL Server – Lưu trữ và quản lý dữ liệu

### 11.1. Thông tin kết nối

| Thuộc tính | Giá trị |
|---|---|
| SQL Server | SQL Server 2022 Express |
| Instance | SUGAR |
| Server | 127.0.0.1 |
| Port | 14333 |
| Database | LAB5_HamBam |
| User | lab5_user |
| Authentication | SQL Server Authentication |

Mật khẩu SQL được nhập khi chạy chương trình và không nên đưa trực tiếp vào repository công khai.

### 11.2. Các bảng trong database

**Bảng HashHistory**

Lưu lịch sử băm dữ liệu.

Các trường:

- Id
- Algorithm
- InputType
- FileName
- HashValue
- CreatedAt

**Bảng PasswordUsers**

Lưu thông tin tài khoản BCrypt:

- Id
- Username
- PasswordHash
- CreatedAt

**Bảng CertificateHistory**

Lưu thông tin chứng chỉ:

- Id
- SubjectDN
- SerialHex
- Sha256Fingerprint
- CreatedAt

### 11.3. Kiểm tra dữ liệu

Trong SSMS, thực hiện:

```sql
USE LAB5_HamBam;
GO

SELECT TOP (20)
    Id, Algorithm, InputType,
    FileName, HashValue, CreatedAt
FROM dbo.HashHistory
ORDER BY Id DESC;

SELECT TOP (20)
    Username, PasswordHash, CreatedAt
FROM dbo.PasswordUsers
ORDER BY Id DESC;

SELECT TOP (20)
    SubjectDN, SerialHex,
    Sha256Fingerprint, CreatedAt
FROM dbo.CertificateHistory
ORDER BY Id DESC;
GO
```

**Kết quả mong đợi:**

- Bảng HashHistory lưu lịch sử MD5, SHA và File Hash.
- Bảng PasswordUsers chứa Username và BCrypt Hash.
- Bảng CertificateHistory chứa thông tin chứng chỉ X.509.
- Có thể xem 50 dòng lịch sử băm mới nhất từ giao diện Java Swing.

**Ảnh minh chứng:**

![SQL Server](screenshots/10_SQL_Server.png)

![Lịch sử](screenshots/11_LichSu.png)

---

## 12. Hướng dẫn chạy project bằng Eclipse

### Bước 1: Import project

Mở Eclipse IDE.

Chọn:

```text
File → Import → Maven → Existing Maven Projects
```

Chọn thư mục:

```text
LAB5_HamBam
```

Nhấn Finish.

### Bước 2: Cập nhật Maven

Nhấp chuột phải project:

```text
Maven → Update Project → OK
```

Đợi Maven tải các thư viện cần thiết.

### Bước 3: Chạy menu chính

Mở:

```text
src/main/java/week_05/frm_Menu.java
```

Nhấp chuột phải:

```text
Run As → Java Application
```

Chương trình sẽ hiển thị menu chính.

### Bước 4: Chạy từng bài

Từ menu chọn:

- 5.1 MD5
- 5.2 SHA
- 5.3 File Hash
- 5.4 Chứng chỉ X.509
- 5.5 BCrypt

### Bước 5: Chuẩn bị SQL Server

Mở SQL Server Management Studio và chạy lần lượt:

```text
sql/01_TAO_CSDL.sql
sql/02_TAO_TAI_KHOAN.sql
```

Sau đó mở Kết nối SQL Server từ menu Java, nhập thông tin và bấm Test Connection.

Sau khi thực hiện các bài, có thể chạy:

```text
sql/03_KIEM_TRA.sql
```

Để xem dữ liệu của ba bảng.

---

## 13. Tổng hợp kết quả kiểm thử

| STT | Bài thực hành | Kết quả mong đợi | Trạng thái thực tế |
|---|---|---|---|
| 1 | MD5 | Hash `abc` đúng 32 ký tự HEX | Cần xác nhận |
| 2 | SHA-1 | Hash `abc` đúng 40 ký tự HEX | Cần xác nhận |
| 3 | SHA-256 | Hash `abc` đúng 64 ký tự HEX | Cần xác nhận |
| 4 | SHA-512 | Hash `abc` đúng 128 ký tự HEX | Cần xác nhận |
| 5 | File Hash | Tệp nguyên vẹn MATCH | Cần xác nhận |
| 6 | File Hash | Tệp bị sửa MISMATCH | Cần xác nhận |
| 7 | X.509 | Tạo chứng chỉ tự ký thành công | Cần xác nhận |
| 8 | BCrypt | Hash và Verify mật khẩu đúng | Cần xác nhận |
| 9 | BCrypt | Sai mật khẩu bị từ chối | Cần xác nhận |
| 10 | SQL Server | Register/Login và lưu lịch sử | Cần xác nhận |

Trạng thái thực tế được cập nhật sau khi chạy demo và thu thập ảnh minh chứng.

---

## 14. Nhận xét và đánh giá

### Kiến thức đạt được

Qua quá trình thực hiện LAB 5, bài thực hành giúp củng cố những kiến thức:

- Hiểu nguyên lý hoạt động của hàm băm.
- Phân biệt hàm băm với thuật toán mã hóa.
- So sánh độ dài và đặc điểm của MD5, SHA-1, SHA-256, SHA-512.
- Sử dụng SHA-256 để kiểm tra tính toàn vẹn tệp.
- Hiểu cấu trúc và chức năng của chứng chỉ X.509.
- Tạo chứng chỉ tự ký bằng RSA và SHA-256.
- Sử dụng BCrypt để bảo vệ mật khẩu.
- Hiểu vai trò của salt và cost trong BCrypt.
- Kết nối Java với SQL Server qua JDBC.
- Xây dựng giao diện Java Swing để thực hiện các chức năng bảo mật.

### Hạn chế

- MD5 và SHA-1 không phù hợp với các hệ thống cần khả năng chống va chạm mạnh.
- Chứng chỉ X.509 được tạo ở dạng tự ký, chưa được CA tin cậy xác nhận.
- Chưa xây dựng hệ thống quản lý chứng chỉ số hoàn chỉnh.
- Chức năng BCrypt và SQL Server phục vụ mục đích thực hành.
- Ứng dụng chạy trên desktop, chưa triển khai trên web.

---

## 15. Kết luận

LAB 5 giúp tìm hiểu và thực hành các kỹ thuật liên quan đến hàm băm, kiểm tra tính toàn vẹn dữ liệu, chứng chỉ số và bảo vệ mật khẩu.

Thông qua các bài MD5, SHA, File Hash, X.509 và BCrypt, sinh viên có thể hiểu rõ hơn cách sử dụng thuật toán mật mã trong việc bảo vệ thông tin.

Bên cạnh đó, việc xây dựng giao diện Java Swing và tích hợp SQL Server giúp củng cố kỹ năng lập trình Java, quản lý tệp, xử lý dữ liệu và truy vấn cơ sở dữ liệu.

Bài thực hành tạo nền tảng cho việc nghiên cứu các cơ chế bảo mật nâng cao như chữ ký số, xác thực người dùng, chứng chỉ số và bảo vệ dữ liệu trong hệ thống thông tin.

---

## 16. Tài liệu tham khảo

1. Tài liệu hướng dẫn thực hành LAB 5 – Hàm băm, Chứng chỉ số và BCrypt.
2. Oracle Java Cryptography Architecture Documentation.
3. Oracle Java MessageDigest Documentation.
4. BouncyCastle Cryptography Documentation.
5. jBCrypt Java Library.
6. Microsoft JDBC Driver for SQL Server Documentation.

---

**Sinh viên thực hiện:** Bùi Hải Dương  
**MSSV:** 1150080012  
**Lớp:** CNTT1  
**Học phần:** An toàn và Bảo mật thông tin  
**Bài thực hành:** LAB 5 – Hàm băm, Chứng chỉ số và BCrypt
