Telegram，又叫电报，是非常著名的即时通讯软件，因为安全、加密、群组等功能被全世界网友热爱，基本上国内网友科学上网到海外后必备的聊天软件。但是在使用 Telegram 时，部分 Windows / Mac OS 用户会遇到无法连接的情况。其实这是因为 Telegram 未被你的系统代理，简单设置一下就可以解决。

# 解决方法：

为Telegram创建一个本地Socks5代理。

步骤很简单，这里以 Windows 10 和 安卓手机 为例，请看图操作：

# Windows/MacOS 设置教程

打开电报的设置选项（Windows 版请点击左上角三道杠），选择 Setting ，然后选择 “Advanced”。

![](https://i.imgur.com/iTPoQhb.jpg)


在 “Network and proxy” 这一栏选择 “connection type”。

![](https://i.imgur.com/FFXb6E0.jpg)


在新的窗口选择 “use custom proxy“，并创建一个本地代理。

![](https://i.imgur.com/9K9aWmE.jpg)



创建本地 SOCKS5 代理：

服务器地址填写 127.0.0.1（本地网关）。端口号为代理工具的本地监听端口，这里的SOCKS5端口，**Windows请填33333，如果不行就换1080，Mac请填1080**

![](https://i.imgur.com/SpZSXhw.jpg)

用户名和密码请留空，然后点击保存。

然后点击刚刚添加好的本地代理，此时 Telegram 已经可以正常访问。

如果没有反应，请退出 Telegram 重新登陆，再选择本地 SOCKS5 代理。

# 安卓手机 设置教程

打开Telegram的设置选项，请点击App左上角三道杠，选择 Setting ，然后选择 “Data and Storage”。

![](https://i.imgur.com/Xhdi0WP.jpg)


拉到底部，选择 “Proxy settings”。

![](https://i.imgur.com/PKVSfoq.jpg)


选择 “add proxy“，并创建一个本地代理。

![](https://i.imgur.com/1ESMpln.jpg)



创建本地 SOCKS5 代理：

服务器地址填写 127.0.0.1（本地网关）。端口号为代理工具的本地监听端口，这里的SOCKS5端口是 1080

![](https://i.imgur.com/ylSVNTs.jpg)

用户名和密码请留空，然后点击右上角打勾。

然后点击刚刚添加好的本地代理，此时 Telegram 已经可以正常访问。

如果没有反应，请退出 Telegram 重新登陆，再选择本地 SOCKS5 代理。