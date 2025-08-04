Stash 是一款专为 Apple 设备（iOS、tvOS、macOS 和 visionOS）设计的基于规则的代理客户端，它被称为 Clash Premium 内核的最佳实现客户端之一。简单来说，如果你是 Clash 配置规则的用户，Stash 提供了一个功能强大且高度适配的图形用户界面（GUI），让你在 Apple 设备上更好地管理和使用 Clash 的各项功能。

其他基于clash核心的软件。比如，[flclash](https://flclash.xyz/),[hiddify next](https://hiddify.me),[v2box](https://v2box.pro),[shadorocket](https://apps.apple.com/us/app/shadowrocket/id932747118)

Stash 紧跟开源社区的发展，支持多种流行的代理协议，包括但不限于 Shadowsocks (SS)、VMess、Trojan、Hysteria、VLESS、TUIC、WireGuard 等。

Stash 可以在 iOS、tvOS 和 macOS 上为局域网内的其他设备提供代理服务，支持 HTTP 代理和 SOCKS 代理。macOS 和 tvOS 版本还支持网关模式（透明代理）。

## stash软件提示配置文件无效

每当使用clash订阅的时候，有时候会出现，提示文件配置无效的情况，

![Snipaste_33333.jpg](../../../_resources/Snipaste_33333.jpg)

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

| 机场名称 | 价格 | 备注     |
|------|----------|--------------|
| [魔戒](https://www.mojie.me/#/register?code=BpCuERz0)    | 15元     | 130G不限时 |
| [农夫山泉](https://www.nfsq.us/#/register?code=i1fXTMYk)    | 15元     | 200G不限时       |
| [宝贝云](https://web1.bby011.com/#/register?code=8xTTMr2f)    | 55元     | 600G不限时   |
| [矿泉水](https://5ldpe1hbmgj4ryv9.600mlt.cc/register?code=noYz548c)    | 10元     | 80G不限时   |
| [新谷歌](https://xingoogle0.cc/auth/register?code=in46IT)    | 20元     | 360G半年       |
| [闪电猫](https://webinv02.sc-aff.cc/auth/register?code=ZqlwT1UL)    | 98元     | 1年360G |
| [土拔鼠](https://tuboshu.io/auth/register?code=6ulsZW)    | 500元     | 1年5700G |
| [网际快车](https://wjkc66.vip?c=REZUOC)    | 7元     | 20G不限时       |
| [牛逼](https://6.66jc.top/#/login?code=sT9kLfc6)    | 13元     | 200G不限时       |
| [五毛](https://www.freebb.me/#/register?code=HNjWYnFT)    | 24元     | 1000G不限时       |
| [直连](https://bnb.lat/buy/3)    | 5usdt     | 1年不限量       |

- leeulen60@gmail.com