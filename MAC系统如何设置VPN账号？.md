# 利用Tunnelblick免费开源软件设置OpenVPN账号

## 1. VPN和OpenVPN是什么？
VPN：Virtual Private Network，即在公用网络上建立专用网络，进行加密通讯，适合企业之间或个人与公司之间的安全数据传输。

VPN网关通过对数据包的加密和数据包目标地址的转换实现远程访问。见[百度百科：VPN虚拟专用网络](https://baike.baidu.com/item/虚拟专用网络/8747869?fr=aladdin&fromid=382304&fromtitle=VPN)

OpenVPN 是一个基于 OpenSSL 库的应用层 VPN 实现。OpenVPN允许参与建立VPN的单点使用共享金钥，电子证书，或者用户名/密码来进行身份验证。它大量使用了OpenSSL加密库中的SSLv3/TLSv1 协议函式库。见[百度百科：OpenVPN](https://baike.baidu.com/item/OpenVPN/10718662?fr=aladdin)

SSL是Secure Sockets Layer（安全套接层协议）的缩写，可以在Internet上提供秘密性传输。见[百度百科:SSL](https://baike.baidu.com/item/SSL/320778?fromtitle=SSL协议&fromid=4602579)

OpenSSL 是一个安全套接字层密码库，囊括主要的密码算法、常用的密钥和证书封装管理功能及SSL协议。见[百度百科：OpenSSL](https://baike.baidu.com/item/OpenSSL)

## 2. Tunnelblick是什么？
Tunnelblick是专为MAC设计，免费开源的VPN管理软件，用于管理用户账户，和服务器建立连接。它包容多种VPN，但不提供VPN服务。
更多Tunnelblick信息，请登录[Tunnelblick官网](https://tunnelblick.net/index.html)

## 3. 需求背景
公司异地办公，急需信息同步，为了避免商业机密泄露，不适合使用云盘，因此，私有的网络存储NAS共享(全称Network Attached Storage)成为首选。更多资料见[维基百科](https://en.wikipedia.org/wiki/Network-attached_storage)。
1. 为此，首先，找到一个存储空间，作为文件的存储基地，我们选择NAS网络存储方式，确保私有存储而非云盘存储；
2. 将其设为共享，允许异地访问和存储；
3. 为此，需要开通VPN,建立专属访问通道；
4. 通过建立OpenVPN，可允许参与建立VPN的单点使用共享金钥，电子证书，或者用户名/密码来进行身份验证；
5. 终端用户可通过图形界面软件使用OpenVPN，一般不能使用命令行；
6. Tunnelblick是一种比较好的开源图形界面VPN管理软件，方便用户使用，也方便程序员管理。

## 4.  OpenVPN账户设置过程
1. 登陆[Tunnelblick官网](https://tunnelblick.net/index.html)；
2. 根据提示，下载:

<img src="https://d.pr/i/jSCowM+" width="50%" height="50%" />

3. 双击**Tunnelblick**安装：

<img src="https://d.pr/i/4sZFlC+" width="50%" height="50%" />

4. 选择**打开**

<img src="https://d.pr/i/Xcz4qL+" width="50%" height="50%" />

5. 输入**开机密码**

<img src="https://d.pr/i/EHoe77+" width="50%" height="50%" />

6. 选择**我有配置文件**。*注*：配置文件由你的IT人员提供，一般是client.ovpn。

<img src="https://d.pr/i/PAV66F+" width="50%" height="50%" />

7. 你的VPN供应商或IT人员会提供你4个文件：
> client.ovpn

> ca.crt

> rong.liu.crt (.crt之前改成你自己的名号）

> rong.liu.key (.crt之前改成你自己的名号）

8. 用txt打开**client.ovpn**文件，将里面对应的 **.crt** 和 **.key** 之前的名号改成你自己的名号。

9. 点击**连接**，建立和VPN的连接。完成。