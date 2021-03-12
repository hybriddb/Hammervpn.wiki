Telegram，又叫电报，是非常著名的即时通讯软件，因为安全、加密、群组等功能被全世界网友热爱，基本上国内网友科学上网到海外后必备的聊天软件。但是在使用 Telegram 时，部分 Windows / Mac OS 用户会遇到无法连接的情况。其实这是因为 Telegram 未被你的系统代理，简单设置一下就可以解决。

解决方法：

为电报创建一个本地Socks5代理。

步骤很简单，这里以 Windows 10 为例，请看图操作：

打开电报的设置选项（Windows 版请点击左上角三道杠），选择设置，然后选择 “高级”。

![](https://i.imgur.com/0N2R82n.png)
Telegram设置

在 “网络与代理” 这一栏选择 “连接类型”。

![](https://i.imgur.com/2zpydm0.png)
Telegram设置

在新的窗口选择 “使用自定义代理“，并创建一个本地代理。

![](https://i.imgur.com/dsZP3Xa.png)
Telegram设置


创建本地 SOCKS5 代理：

服务器地址填写 127.0.0.1（本地网关）。端口号为代理工具的本地监听端口，这里的SOCKS5端口是 1080

![](https://i.imgur.com/maBVsdF.png)
Telegram设置

用户名和密码请留空，然后点击保存。

然后点击刚刚添加好的本地代理，此时 Telegram 已经可以正常访问。

如果没有反应，请退出 Telegram 重新登陆，再选择本地 SOCKS5 代理。