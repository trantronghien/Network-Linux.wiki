# vmware 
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
# docker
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
