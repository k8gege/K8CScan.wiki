### 19.IpcScan Windows密码爆破(Wmi被拒绝时可尝试Ipc)
Example: Cscan 192.168.1.8/24 IpcScan <br>
网上有文章说wmi可完全替代ipc用于内网横向移动，这个说法完全是错误的。
可以试一下wmiexec.vbs连接提示拒绝访问,无论是用内置WmiScan模块还是调用VBS都无法扫描
![](https://github.com/k8gege/K8CScan/blob/master/Images/IpcScan.PNG)