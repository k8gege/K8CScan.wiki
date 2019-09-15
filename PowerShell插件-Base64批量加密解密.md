<p>&nbsp;</p>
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
<p><img src="https://img2018.cnblogs.com/blog/1463611/201908/1463611-20190809203416833-784972766.png" alt="" /></p>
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
<p><img src="https://img2018.cnblogs.com/blog/1463611/201908/1463611-20190809203517263-637558394.png" alt="" /></p>
<p>&nbsp;</p>