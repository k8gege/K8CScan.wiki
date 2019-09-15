### 前言
Cscan5.0支持Cobalt Strike,内置10个扫描功能<br>
加载脚本K8Cscan.cna,通过Cscan help查看用法<br>
批量IP或IP段，需上传ip.txt或ip24.txt依次类推<br>
单个ip或单个C段,直接ip或ip/24,无需文件上传<br>
其它插件,则需上传文件到目标CS当前工作目录<br>
### 应用场景
CS命令行下扫描目标内网,无需代理转发扫描资产信息、开放服务等<br>
跳板扫描外网资产(即无需代理直接通过在控机器扫描其它目标资产)<br>
### 1.SmbScan MS17-010漏洞扫描
IP、SMB漏洞、机器名、操作系统版本<br>
![SmbScan](https://github.com/k8gege/K8CScan/blob/master/Images/SmbScan.PNG)
### 2.OSscan 操作系统探测
通过SMB、多端口、Banner等方式探测（存活主机、主机名、域名、操作系统版本、开放服务等）<br>
![OSscan](https://github.com/k8gege/K8CScan/blob/master/Images/OSscan.PNG)
### 3.存活主机扫描
IP、Mac、机器名<br>
![OnlinePC](https://github.com/k8gege/K8CScan/blob/master/Images/OnlinePC.PNG)
### 4.WebScan Web扫描
内网站点扫描，获取服务器Banner、网页标题<br>
![WebScan](https://github.com/k8gege/K8CScan/blob/master/Images/WebScan.PNG)
### 5.FtpScan FTP密码扫描
需上传user.txt和pass.txt至beacon工作目录<br>
![FtpScan](https://github.com/k8gege/K8CScan/blob/master/Images/FtpScan.PNG)
### 6.WmiScan Win密码扫描
Wmi方式批量爆破内网主机帐密,需上传user.txt和pass.txt至工作目录<br>
![WmiScan](https://github.com/k8gege/K8CScan/blob/master/Images/WmiScan.PNG)
### 7.CiscoScan 思科设备扫描
(IP、设备型号、主机名、Boot、硬件版本)<br>
![CiscoScan](https://github.com/k8gege/K8CScan/blob/master/Images/CiscoScan.PNG)
### 8.UrlScan C段域名URL扫描
通过源码获取域名或URL，但不验证IP,适用于内网扫描时，目标域名指向外网IP<br>
或者通过域名判断内网站点是何产品，比如出现cisco.com域名，说明此为cisco设备<br>
![UrlScan](https://github.com/k8gege/K8CScan/blob/master/Images/UrlScan.PNG)
### 9.SameWeb C段旁站扫描
通过源码获取域名并验证IP，返回正确的同服站点,非bing或爱站等方式,即内网不可上网也可扫描<br>
验证IP主要适用于，外网扫描时旁站，因为获取的域名指向外网时，无法通过IP判断是否属于同服<br>
![SameWeb](https://github.com/k8gege/K8CScan/blob/master/Images/SameWeb.PNG)
### 10.WeblogicExp & WeblogicPoc
Weblogic漏洞扫描两个模块,一个是只扫描是否存在漏洞，另一个是扫描并且GetShell<br>
![WeblogicExp](https://github.com/k8gege/K8CScan/blob/master/Images/WeblogicExp.PNG)