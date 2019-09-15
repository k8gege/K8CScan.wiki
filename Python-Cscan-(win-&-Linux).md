<p><span style="font-size: 18px;"><strong>0x000 简介</strong></span></p>
<p>K8Cscan扫描器Python版支持Windows和Linux系统</p>
<p>详情参考：<a href="https://www.cnblogs.com/k8gege/p/10519321.html" target="_blank">https://www.cnblogs.com/k8gege/p/10519321.html</a></p>
<p><strong><span style="font-size: 18px;">0x001 功能</span></strong></p>
<p>1.MS17-010漏洞检测</p>
<p>2.SMB协议版本探测</p>
<p>3.存活主机扫描</p>
<p>4.DLL插件扫描(可加载Cscan已发布的DLL，<span style="color: #ff00ff;">注：该功能仅限Windows且.net版本&gt;=4.0</span>)</p>
<p>PS:由于Cscan功能较多，发现Py可调用.net编写的DLL，偷懒先加载现有插件。</p>
<p>虽然思路一样，但有些功能实现起来不一样，比方其它语言均可ICMP协议实现ping</p>
<p>当然python也可以，但是Py的Socket Raw一定要管理员权限，为了保证任意权限下可用</p>
<p>所以PY版我采用调用系统ping命令这种非常次的方法，来实现内网存活主机的扫描。</p>
<p>没办法我们不是那种可以扛自己的设备去现场接条网线施工的人，打下的权限未必高权限。</p>
<p>很多时候同样的功能由于实现方式不一样，有些工具任意权限下可用，有些仅管理员可用。</p>
<p><strong><span style="font-size: 18px;">0x001 代码</span></strong></p>
<p><a href="https://github.com/k8gege/K8CScan/blob/master/K8Cscan.py" target="_blank"><span style="font-size: 18px;">https://github.com/k8gege/K8CScan/blob/master/K8Cscan.py</span></a></p>
<p><strong><span style="font-size: 18px;">0x003 用法</span></strong></p>
<p><strong>例子1: SMB漏洞之MS17-010扫描</strong></p>
<p><img src="https://img2018.cnblogs.com/blog/1463611/201907/1463611-20190709210252011-1031488078.png" alt="" /></p>
<p><strong>例子2：DLL扫描之Cscan操作系统探测插件</strong></p>
<p>根目录下放osscan.rar中的netscan40.dll即可（其它dll同理,windows下不建议python版）PY受好者请继续</p>
<p>如图所示探测到内网Win7三台、Win10两台、2012一台及主机名、路由一台（开放WEB服务，产品版本等）</p>
<p><img src="https://img2018.cnblogs.com/blog/1463611/201907/1463611-20190709211330221-584267949.png" alt="" /></p>
<p><strong>例子3：SMB版本探测</strong>(可用于判断操作系统，因Linux默认不开启)</p>
<p><img src="https://img2018.cnblogs.com/blog/1463611/201907/1463611-20190709210312888-556868711.png" alt="" /></p>
<p>SMB版本对应操作系统(可用于判断操作系统，因Linux默认不开启)</p>
<div class="cnblogs_Highlighter">
<pre class="brush:python;gutter:true;">Scan Smb Version
192.11.22.118   SMBv3.0   Win8.1
192.11.22.7       SMBv3.0   Win10
192.11.22.41     SMBv2.1   (Win7)

SMBv1   XP or 2003

Kali开启SMB后
192.11.22.54    SMBv3.0
192.11.22.54    KALI            [Win 6.1]
抓包显示为 Windows Server 2003 3790 Service Pack 2
</pre>
</div>
<p><strong>例子4：Kali下使用</strong></p>
<p><img src="https://img2018.cnblogs.com/blog/1463611/201907/1463611-20190709215929352-242820062.png" alt="" /></p>
<p>&nbsp;</p>
<p><span style="color: #ff00ff;"><strong><span style="font-size: 18px;">&nbsp;0x004 下载</span></strong></span></p>
<p><a href="https://github.com/k8gege/K8CScan/blob/master/K8Cscan.py" target="_blank">https://github.com/k8gege/K8CScan/blob/master/K8Cscan.py</a></p>
<p><a href="https://github.com/k8gege/K8tools/blob/master/K8Cscan.py" target="_blank">https://github.com/k8gege/K8tools/blob/master/K8Cscan.py</a></p>
<p>&nbsp;</p>