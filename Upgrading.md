# Nâng cấp ACE v11 lên ACE v12 và MQ 9.1 lên MQ 9.2

## Nâng cấp MQ 9.1 lên MQ 9.2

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

3.  **Gỡ Cài Đặt MQ 9.1:**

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

6.  **Cài Đặt MQ 9.2:**

    ```bash
    cd MQServer_9.2
    sudo ./mqlicense.sh -accept
    sudo rpm -ivh MQ*.rpm
    ```

7.  **Kiểm Tra Cài Đặt:**

    ```bash
    rpm -qa | grep MQSeries | sort
    dspmqinst
    mqconfig
    ```

8.  **Thiết Lập Biến Môi Trường MQ 9.2:**

    ```bash
    . /opt/mqm/bin/setmqenv -n Installation1
    ```

9.  **Xóa Thư Mục `mgrs` và `log` Hiện Tại:**

    ```bash
    rm -r /var/mqm/log /var/mqm/qmgrs
    ```

10. **Khôi phục `mgrs` và `log` từ backup (nếu cần thiết):**

    ```bash
    cp -r /path/to/backup/log_backup /var/mqm/log
    cp -r /path/to/backup/qmgrs_backup /var/mqm/qmgrs
    ```

11. **Khởi Động Queue Manager:**

    ```bash
    strmqm AMRET.QMGR
    dspmq -m AMRET.QMGR -x
    ```

## Nâng cấp ACE v11 lên ACE v12

1.  **Backup Thư Mục `/var/mqsi`:**

    ```bash
    cp -r /var/mqsi /path/to/backup/mqsi_backup
    ```

2.  **Kiểm tra vị trí bộ cài ACE V12**

    (Đảm bảo bạn có bộ cài ACE v12)

3.  **Gỡ bỏ ACE V11**

    ```bash
    /opt/IBM/ace-11.0.0.X/uninstall/uninstall
    ```

4.  **Cài đặt ACE V12**

    ```bash
    ./ace-12.0.X.X.run
    ```

5.  **Chấp Nhận Giấy Phép ACE 12:**

    ```bash
    cd /opt/IBM/ace-12.0.X.X
    sudo ./ace make registry global accept license silently
    ```

6.  **Thay Đổi `~/.bash_profile` sang Đường Dẫn ACE 12:**

    (Chỉnh sửa `~/.bash_profile` để đảm bảo biến môi trường `PATH` trỏ đến đường dẫn ACE 12 chính xác)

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
* Thay thế `MQServer_9.2` và `/opt/IBM/ace-12.0.X.X` bằng đường dẫn chính xác.
* Kiểm tra kỹ lưỡng các đường dẫn và tên tệp trước khi thực hiện các lệnh.
* Đảm bảo bạn có bản backup đầy đủ trước khi thực hiện nâng cấp.
* Thay thế `passw0rd` bằng mật khẩu mong muốn của bạn.
* X là số hiệu phiên bản, ví dụ 12.0.4.0.
* Kiểm tra sự tương thích của ACE V12 và MQ 9.2 trước khi nâng cấp.
* Kiểm tra kỹ lưỡng các luồng tích hợp và ứng dụng sau khi nâng cấp để đảm bảo chúng hoạt động bình thường.