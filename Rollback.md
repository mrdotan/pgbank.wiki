# Rollback Thủ Công cho MQ và ACE

Hướng dẫn này mô tả các bước cần thiết để rollback từ MQ 9.2 và ACE 11 về MQ 9.1 và phiên bản ACE trước đó.

## Rollback MQ từ 9.2 về 9.1

1.  **Dừng Node và Queue Manager:**

    ```bash
    mqsistop AMR12.NODE -i
    endmqm -i AMRET.QMGR
    ```

2.  **Backup Thư Mục Log và Queue Manager:**

    ```bash
    cp -r /var/mqm/log /path/to/backup/log_backup
    cp -r /var/mqm/qmgrs /path/to/backup/qmgrs_backup
    ```

3.  **Gỡ Cài Đặt MQ 9.2:**

    ```bash
    sudo rpm -ev `rpm -qa | grep MQSeries`
    ```

4.  **Kiểm Tra Gỡ Cài Đặt:**

    ```bash
    rpm -qa | grep MQSeries
    ```

    (Kết quả phải trống)

5.  **Đảm Bảo Thư Mục `/opt/mqm` Không Tồn Tại:**

    ```bash
    ls /opt/mqm
    ```

    (Nếu tồn tại, hãy xóa nó: `sudo rm -rf /opt/mqm`)

6.  **Cài Đặt MQ 9.1:**

    ```bash
    cd MQServer
    sudo ./mqlicense.sh -accept
    sudo rpm -ivh MQ*.rpm
    ```

7.  **Kiểm Tra Cài Đặt:**

    ```bash
    rpm -qa | grep MQSeries | sort
    dspmqinst
    mqconfig
    ```

8.  **Thiết Lập Biến Môi Trường MQ 9.1:**

    ```bash
    . /opt/mqm/bin/setmqenv -n Installation1
    ```

9.  **Xóa Thư Mục `mgrs` và `log` Hiện Tại:**

    ```bash
    rm -r /var/mqm/log /var/mqm/qmgrs
    ```

10. **Giải Nén Backup `mgrs.zip` và `log.zip`:**

    ```bash
    unzip /path/to/backup/mgrs.zip -d /var/mqm/qmgrs
    unzip /path/to/backup/log.zip -d /var/mqm/log
    ```

11. **Khởi Động Queue Manager:**

    ```bash
    strmqm AMRET.QMGR
    dspmq -m AMRET.QMGR -x
    ```

## Rollback ACE 11

1.  **Backup Thư Mục `/var/mqsi`:**

    ```bash
    cp -r /var/mqsi /path/to/backup/mqsi_backup
    ```

2.  **Kiểm Tra Vị Trí `mqsi.zip`:**

    (Đảm bảo bạn có bản backup `mqsi.zip` chứa phiên bản ACE 11 trước đó)

3.  **Xóa Thư Mục `/var/mqsi/`:**

    ```bash
    rm -rf /var/mqsi/
    ```

    (Bỏ qua bước này nếu không có thay đổi nào trong /var/mqsi cần rollback)

4.  **Giải Nén `mqsi.zip` vào `/var/`:**

    ```bash
    unzip /path/to/backup/mqsi.zip -d /var/
    ```

5.  **Chấp Nhận Giấy Phép ACE 11:**

    ```bash
    cd /u01/IBM/ace-11.0.0.10
    sudo ./ace make registry global accept license silently
    ```

6.  **Thay Đổi `~/.bash_profile` Về Đường Dẫn ACE 11 Cũ:**

    (Chỉnh sửa `~/.bash_profile` để đảm bảo biến môi trường `PATH` trỏ đến đường dẫn ACE 11 chính xác)

7.  **Reload `~/.bash_profile`:**

    ```bash
    source ~/.bash_profile
    ```

8.  **Khởi Động Node:**

    ```bash
    mqsistart AMR12.NODE
    ```

9.  **Thiết Lập Chế Độ Xác Thực và Người Dùng Quản Trị Web:**

    ```bash
    mqsichangeauthmode AMR12.NODE -s active -m mq
    mqsiwebuseradmin AMR12.NODE -c -u mqm -a passw0rd
    ```

**Lưu ý:**

* Thay thế `/path/to/backup/` bằng đường dẫn thực tế đến vị trí backup của bạn.
* Kiểm tra kỹ lưỡng các đường dẫn và tên tệp trước khi thực hiện các lệnh.
* Đảm bảo bạn có bản backup đầy đủ trước khi thực hiện rollback.
* Thay thế `passw0rd` bằng mật khẩu mong muốn của bạn.
* Thay đổi đường dẫn `/u01/IBM/ace-11.0.0.10` thành đường dẫn chính xác của ACE 11 trong hệ thống của bạn.