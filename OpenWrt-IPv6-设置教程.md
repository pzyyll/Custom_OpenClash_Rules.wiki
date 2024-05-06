# 前言
## 首先确保你的宽带光猫是桥接模式，且 OpenWrt 是主路由。
不提供二级路由或者旁路由环境设置的教程，我个人始终坚持认为如果一个主路由可以满足使用需求的情况下，用旁路由纯粹就是脱裤子放屁。  
流控和多拨从来就不是家庭环境和类家庭环境下的刚需，99%的使用需求都可以用一个 OpenWrt 主路由来解决，增加旁路由纯粹就是给自己找麻烦。  
如无必要，勿增实体。  
## 关于 DNS  
强烈建议使用三大运行商通告的 DNS，不论是解析速度还是结果的科学性，都不是第三方 DNS 可以比拟的。  
且运行商 DNS 只用于解析中国大陆域名，不存在污染问题，没必要折腾 DNS 插件去搞所谓的优选。   
## 关于 IPv6  
现在三大运行商的家宽基本都提供 IPv6 地址，首先确定你的宽带能够获得 IPv6-PD 地址才能适用本教程。如果不能的话，请寻求其他的解决方案。  

# IPv6 设置教程  
由于 OpenWrt 和 Lean's Lede 的设置界面不同，两种固件都提供了相应的截图，请根据你的设置界面在下方教程中找对应的设置。  
  
## OpenWrt  
本人使用的是 ImmortalWrt 的 SNAPSHOT 版本，OpenWrt 设置同理  

### WAN 口设置  
不需要新建 WAN6，已有的 WAN6 接口要删除。  
然后直接在 WAN 口的高级设置中，开启 IPv6 的选项，并勾选使用运行商通告的 DNS。  
注意 IPv6 分配长度设为禁用。委托 IPv6 前缀勾选(不勾的话 lan 是没有 IPv6 地址的)。下面的 IPv6 首选项不要填，填了会获取不到地址的。  
![](https://github.com/Aethersailor/Custom_OpenClash_Rules/blob/main/doc/ipv6/openwrt/pics/v6-1.png)  
![](https://github.com/Aethersailor/Custom_OpenClash_Rules/blob/main/doc/ipv6/openwrt/pics/v6-2.png)  
在 WAN 接口的 DHCP 中检查设置，确保 DHCP > IPv6 设置已经关闭  
![](https://github.com/Aethersailor/Custom_OpenClash_Rules/blob/main/doc/ipv6/openwrt/pics/v6-3.png)  
保存并应用设置后，你的接口界面中应该会出现一个虚拟的 wan_6接口。注意此接口是无法编辑设置的。    
![](https://github.com/Aethersailor/Custom_OpenClash_Rules/blob/main/doc/ipv6/openwrt/pics/wan.png)  
注意红框中的 IPv6-PD 地址，获取到了这个地址才能进行下一步操作。 
如果你没有 PD 地址，说明你的 PD 地址被上一级路由占用了，或者干脆你的运行商没给。如果是前者，不适用本教程。如果是后者，直接打你光猫上的电话联系运维师傅（不要打10000号等电话，浪费时间），和运维师傅确认宽带是否能提供 IPv6-PD 地址。 