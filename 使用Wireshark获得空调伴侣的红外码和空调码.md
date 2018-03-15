### 需要软件：

* Wireshark
* PC上的安卓模拟器
* 能够运行miio的环境，用于解析抓到的文件

### 前期准备：

* 将电脑和空调伴侣连接到同一个网络中
* 确定电脑上的Wireshark可以运行，安卓模拟器中米家App可以运行，且已经登陆了绑定空调伴侣的账号

### 步骤：

1. 启动模拟器，在米家App中进入空调伴侣的界面，预备

![mijia_app](https://github.com/LASER-Yi/homebridge-mi-acpartner/raw/master/img/toturial/mijia_app.png)

2. 启动Wireshark，根据需要选择嗅探的设备（一般是Wi-Fi或者有线连接），在上方的 **"Apply a display filter"** 中输入如下规则：

```
udp.dstport == 54321 or udp.srcport == 54321
```

![wireshark_pre](https://github.com/LASER-Yi/homebridge-mi-acpartner/raw/master/img/toturial/wireshark_pre.png)

然后点击蓝色的鲨鱼鳍按键，开始嗅探，如果设置没有出现问题，这时候就可以看见模拟器中的米家App与空调伴侣的通信了

![wireshark_caching](https://github.com/LASER-Yi/homebridge-mi-acpartner/raw/master/img/toturial/wireshark_caching.png)

3. 保存得到的数据：首先点击红色停止图标结束嗅探，然后在Wireshark中选择File ->  Export Packet Dissections -> As JSON，将嗅探得到的数据保存成一个文件。

![Screen Shot 2018-03-15 at 20.18.46](https://github.com/LASER-Yi/homebridge-mi-acpartner/raw/master/img/toturial/Screen%20Shot%202018-03-15%20at%2020.18.46.png)

3. 解析得到的数据：在能运行miio的环境下启动终端，尝试输入``miio —version``，如果有以下反应，则说明miio可以工作

![shell_pre](https://github.com/LASER-Yi/homebridge-mi-acpartner/raw/master/img/toturial/shell_pre.png)

如果miio无法运行，使用npm安装miio

```shell
sudo npm install -g miio
```

5. 确定miio可以工作后，进行此步骤：确定刚刚保存好的文件位置，然后输入以下命令：

```shell
miio protocol json-dump [文件路径] --token [空调伴侣token]
```

如果miio出现以下结果，则说明抓包成功

![Screen Shot 2018-03-15 at 20.32.00](https://github.com/LASER-Yi/homebridge-mi-acpartner/raw/master/img/toturial/Screen%20Shot%202018-03-15%20at%2020.32.00.png)

接下来，只需根据自己需要，启动Wireshark时使用米家App更改空调状态，抓取自己所需的信息即可。