<p><span style="font-size: 18px;"><strong>前言</strong></span></p>
<p>今天抽空更新了Cscan，新增对C#编译的EXE动态调用，新增对PowerShell脚本动态调用(无论是否安装PowerShell)</p>
<p>增加一个字符串列表str.txt，用于存放任意字符串，比如帐号密码、路径、后台字典等等，关键看你编写的插件功能。</p>
<p>本文以Base64和Hex加解密为例，演示4.0版本对C# EXE的调用以及对PowerShell的调用，让大家更好的定制功能</p>
<p>C#编译的exe插件名称为netscan.exe，加载优先级次于netscan.dll，PowerShell插件名称为psscan.ps1,优先级次于exe</p>
<p><span style="font-size: 18px;"><strong>示例一、PowerShell插件</strong></span></p>
<p><strong>0x001 PowerShell插件Base64解密</strong></p>
<p>代码</p>
<div class="cnblogs_Highlighter">
<pre class="brush:csharp;gutter:true;">function Cscan (){
param([string]$ip) 
$pass=ConvertFrom-Base64String($ip)
$result=-Join($ip," ",$pass)
return $result
}

# Convert base64 string to string
function ConvertFrom-Base64String([string]$string)
{
    $byteArray = [Convert]::FromBase64String($string)
    [System.Text.UnicodeEncoding]::UTF8.GetString($byteArray)
}
</pre>
</div>
<p>结果</p>
<img src=https://github.com/k8gege/K8CScan/blob/master/Images/EnBase64Psh.png></img>
<p><strong>0x002 PowerShell插件Hex解密</strong></p>
<p>代码</p>
<div class="cnblogs_Highlighter">
<pre class="brush:csharp;gutter:true;">function Cscan (){
param([string]$ip)
$pass=""
$t=$ip
$t -split '(.{2})' |%{ if ($_ -ne "") { $pass+=[CHAR]([CONVERT]::toint16("$_",16))  }}
$result=-Join($ip," ",$pass)
return $result
}
</pre>
</div>
<p>&nbsp;结果</p>
<img src=https://github.com/k8gege/K8CScan/blob/master/Images/deBase64Psh.png></img>
<p>&nbsp;</p>
Cscan5.0已集成
### 21.EnBase64/DeBase64  Base64密码批量加密解密
![](https://github.com/k8gege/K8CScan/blob/master/Images/Base64.PNG)