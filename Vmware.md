# Các chế độ mạng trong vmware
+ Chế độ Bridge: ở chế độ này thì card mạng trên máy ảo sẽ được gắn vào VMnet0 và VMnet0 này liên kết trực tiếp với card mạng vật lý. Ở chế độ này máy ảo sẽ kết nối internet thông qua lớp card mạng vật lý và có **chung lớp mạng với card mạng vật lý**, vì vậy máy khác trong mạng lan có thể truy cập được.

+ Chế độ NAT: ở chế độ này thì card mạng của máy ảo kết nối với VMnet8, VNnet8 cho phép máy ảo đi internet thông qua cơ chế NAT (NAT device). Lúc này lớp **mạng bên trong máy ảo khác hoàn toàn với lớp mạng của card vật lý bên ngoài**. IP của card mạng sẽ được cấp bởi DHCP VMnet8 cấp, trong trường hợp bạn muốn thiết lập IP tĩnh cho card mạng máy ảo bạn phải đảm bảo chung lớp mạng với VNnet8 thì máy ảo mới có thể đi internet.
![](https://github.com/trantronghien/linux-learn/raw/master/src/NAT-va-Bridged.jpg)

+ Cơ chế Host-only: ở cơ chế này máy ảo được kết nối với VMnet có tính có tính năng Host-only, trong trường hợp hình này là VMnet1 (bạn có thể add nhiều VMnet Host-only). VNnet Host-only kết nối ra một card mạng ảo tương ứng ngoài máy thật (như đã nói ở phần trên, khi ta add một VMnet thì có một card tương ứng với VMnet sẽ được tạo ra ở phần trên. Trường hợp này là VMware Network Adapter VMnet1). Ở chế độ này máy ảo không có kết nối internet. IP của máy ảo được cấp bởi DHCP của VMnet tương ứng.Trong nhiều trường hợp đặc biệt cần cấu hình riêng, ta có thể tắt DHCP trên VMnet và cấu hình IP bằng tay cho máy ảo.

#Fix lỗi Xung đột docker và vmware trên win 10
## vmware 
### vmware không chạy được khi những thành phần này được enable
+ Credential Guard/Device Guard is enabled.
+ Windows Sandbox is enabled
+ Virtual machine platform is enabled
+ WSL2 is enabled
+ Hyper-V is enabled
### Cách khắc phục disable những thành phần trên

+ step 1: gpedit.msc -> Computer Configuration - Administrative Templates - System - Device Guard - Turn on Virtualization Based Security (disable)
+ step 2: mở cmd administrator run lần lượt
```
      bcdedit /create {0cb3b571-2f2e-4343-a879-d86a476d7215} /d "DebugTool" /application osloader
      bcdedit /set {0cb3b571-2f2e-4343-a879-d86a476d7215} path "\EFI\Microsoft\Boot\SecConfig.efi"
      bcdedit /set {bootmgr} bootsequence {0cb3b571-2f2e-4343-a879-d86a476d7215}
      bcdedit /set {0cb3b571-2f2e-4343-a879-d86a476d7215} loadoptions DISABLE-LSA-ISO,DISABLE-VBS
      bcdedit /set hypervisorlaunchtype off
```

## docker
+ muốn docker chạy được phải bật Hyper-V 

### Cách khắc phục
```
==> mở powershell administrator run lần lượt
+ dism.exe /Online /Enable-Feature:Microsoft-Hyper-V /All
+ dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
+ dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
+ bcdedit /set hypervisorlaunchtype auto
+ tìm gpedit.msc -> Computer Configuration - Administrative Templates - System - Device Guard - Turn on Virtualization Based Security (enable)
+ cuối cùng reset windown
```
