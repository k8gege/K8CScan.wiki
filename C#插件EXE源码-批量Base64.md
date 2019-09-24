<p><span style="font-size: 18px;"><strong>前言</strong></span></p>
<p>今天抽空更新了Cscan，新增对C#编译的EXE动态调用，新增对PowerShell脚本动态调用(无论是否安装PowerShell)</p>
<p>增加一个字符串列表str.txt，用于存放任意字符串，比如帐号密码、路径、后台字典等等，关键看你编写的插件功能。</p>
<p>本文以Base64和Hex加解密为例，演示4.0版本对C# EXE的调用以及对PowerShell的调用，让大家更好的定制功能</p>
<p>C#编译的exe插件名称为netscan.exe，加载优先级次于netscan.dll，PowerShell插件名称为psscan.ps1,优先级次于exe</p>
<p><span style="font-size: 18px;"><strong>示例二、C#编译的EXE插件</strong></span></p>
<p><strong>0x003 C# EXE插件之Base64加密</strong></p>
<p>代码</p>
<div class="cnblogs_Highlighter">
<pre class="brush:csharp;collapse:true;;gutter:true;">namespace netscan
{
    class Program
    {
        public static void Main(string[] args)
        {
            if (args.Length &lt; 0)
                Console.WriteLine("args is null");
            else
            //Console.WriteLine("ExeDemo "+args[0]);
            {
                string str=args[0];
                Console.WriteLine(str+"\t"+Base64_encode(str));
            }
                
        }

        private static string Base64_encode(string str)
        {
            byte[] bytes = Encoding.UTF8.GetBytes(str);
            string Base64_encode = Convert.ToBase64String(bytes);
            return Base64_encode;

            //return Convert.ToBase64String(System.Text.Encoding.Default.GetBytes("K8拉登哥哥"));

        }
    }
}
</pre>
</div>
<p>&nbsp;结果</p>
<p><img src="https://img2018.cnblogs.com/blog/1463611/201908/1463611-20190809203320386-1415285571.png" alt="" /></p>
<p><strong>0x004 C# EXE插件之Base64解密</strong></p>
<p>代码</p>
<div class="cnblogs_Highlighter">
<pre class="brush:csharp;collapse:true;;gutter:true;">namespace netscan
{
    class Program
    {
        public static void Main(string[] args)
        {
            if (args.Length &lt; 0)
                Console.WriteLine("args is null");
            else
            //Console.WriteLine("ExeDemo "+args[0]);
            {
                string str=args[0];
                //Console.WriteLine(str+"\t"+Base64_encode(str));
                Console.WriteLine(str + "\t" + Base64_decode(str));

            }
                
        }

        private static string Base64_encode(string str)
        {
            byte[] bytes = Encoding.UTF8.GetBytes(str);
            string Base64_encode = Convert.ToBase64String(bytes);
            return Base64_encode;

            //return Convert.ToBase64String(System.Text.Encoding.Default.GetBytes("K8哥哥"));

        }

        private static string Base64_decode(string str)
        {

            try
            {
                byte[] bytes = Convert.FromBase64String(str);
                return System.Text.Encoding.UTF8.GetString(bytes);
            }
            catch
            {
                return "Base64 Decode Fail";
            }
        }
    }
</pre>
</div>
<p>&nbsp;结果</p>
<p><img src="https://img2018.cnblogs.com/blog/1463611/201908/1463611-20190809202806436-443193048.png" alt="" /></p>
<p>&nbsp;</p>

Cscan5.0已集成
### 21.EnBase64/DeBase64  Base64密码批量加密解密
![](https://github.com/k8gege/K8CScan/blob/master/Images/Base64.PNG)