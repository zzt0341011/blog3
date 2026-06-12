Stash 是一款专为 Apple 设备（iOS、tvOS、macOS 和 visionOS）设计的基于规则的代理客户端，它被称为 Clash Premium 内核的最佳实现客户端之一。简单来说，如果你是 Clash 配置规则的用户，Stash 提供了一个功能强大且高度适配的图形用户界面（GUI），让你在 Apple 设备上更好地管理和使用 Clash 的各项功能。

其他基于clash核心的软件。比如，[flclash](https://flclash.xyz/),[hiddify next](https://hiddify.me),[v2box](https://v2box.pro),[shadorocket](https://apps.apple.com/us/app/shadowrocket/id932747118)

Stash 紧跟开源社区的发展，支持多种流行的代理协议，包括但不限于 Shadowsocks (SS)、VMess、Trojan、Hysteria、VLESS、TUIC、WireGuard 等。

Stash 可以在 iOS、tvOS 和 macOS 上为局域网内的其他设备提供代理服务，支持 HTTP 代理和 SOCKS 代理。macOS 和 tvOS 版本还支持网关模式（透明代理）。

## stash软件提示配置文件无效

每当使用clash订阅的时候，有时候会出现，提示文件配置无效的情况，

![Snipaste_33333.jpg](https://getfreevpn.info/img/Snipaste_33333-1.jpg)

## 解决方法 正确的配置文件

订阅连接：

https://gitlab.com/api/v4/projects/liu902332%2Faaa/repository/files/ceshi.yaml/raw?ref=main&private_token=glpat-Ld1woxEozmniR1uiRPox

文件内容：

```
#当前12个协议节点配置模版，按需求修改，如某协议节点不用，则无需删除，确保三区代理分流中没有该name节点名称即可
proxies:
#==============================（vless-reality-vision节点）
- name: 保加利亚--rea--200G             #可自定义名称
  type: vless
  server: bjly.mene.lol                             #解析的域名或IP
  port: 53518                                 #自定义的端口
  uuid: 931884c4-494f-4f35-ae55-10ae38f3da95   #自定义的uuid
  network: tcp
  udp: true
  tls: true
  flow: xtls-rprx-vision
  servername: tesla.com                   #自定义的第三方域名
  reality-opts: 
    public-key: zFZlzd84FwymBun_YXSLNNz83vGJnUGi_34doZWr3Ac    #自定义的public-key
    short-id: b83ffb                        #自定义的short-id
  client-fingerprint: chrome                  #自定义的浏览器指纹

```


## 机场推荐

* 以下机场按照流量付费，网站里有软件的使用和安装教程
* 购买流量以后，不限制时间，流量用完为止

| 名 称 | 价 格 | 流 量 | 节点数 |
| :--- | :--- | :--- | :--- |
| [魔戒](https://mojie.kim/register?aff=BpCuERz0) | 1元 | 2G | 48个 |
| [皮卡丘](https://pkhub.net/#/register?code=A6O9EIj0) | 4.5元 | 10G | 42个 |
| [网际快车](https://wjkc66.vip?c=REZUOC) | 7元 | 20G | 54个 |
| [一分](https://xn--4gqx1hgtfdmt.com/#/register?code=Aqr3awfK) | 12元 | 100G | 40个 |
| [农夫山泉](https://www.nfsq.us/#/register?code=i1fXTMYk) | 15元 | 200G | 30个 |
| [飞兔](https://www.xn--9kq10e0y7h.site/index.html?register=TtwX5VXt) | 30元 | 100G | 80个 |
| [宝贝云](https://web1.bby011.com/#/register?code=8xTTMr2f) | 55元 | 600G | 64个 |
| [ofopp](https://kk.ofopp.net/#/register?code=A2UmuXR8) | 40元 | 100G | 70个 |
| [千速猫](https://tmsreta.top/#/register?code=mmgD0jY7) | 68元 | 512G | 46个 |
| [奈云](https://www.v2ny.me?path=register&code=05XjPGu5) | 98元 | 280G | 140个 |

- leeulen60@gmail.com
