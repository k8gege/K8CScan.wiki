## ActiveMQ GetShell CVE-2016-3088

### 0x000 漏洞信息
漏洞编号: CVE-2016-3088<br>
漏洞原理: ActiveMQ 中的 FileServer 服务允许用户通过 PUT/MOVE方法上传文件到指定目录<br>
影响版本: Apache ActiveMQ 5.0.0 – 5.13.2<br>
### 0x001 获取路径
PUT /fileserver/%20/%20<br>
![](https://github.com/k8gege/K8CScan/blob/master/ExpGenerator/Demo/ActiveMQGetShell1.PNG)
### 0x002 上传shell
![](https://github.com/k8gege/K8CScan/blob/master/ExpGenerator/Demo/ActiveMQGetShell2.PNG)
### 0x003 移动shell
![](https://github.com/k8gege/K8CScan/blob/master/ExpGenerator/Demo/ActiveMQGetShell3.PNG)
### 0x004 Cscan调用
![](https://github.com/k8gege/K8CScan/blob/master/ExpGenerator/Demo/ActiveMQGetShell4.PNG)
### 0x005 连接shell
![](https://github.com/k8gege/K8CScan/blob/master/ExpGenerator/Demo/ActiveMQGetShell5.PNG)