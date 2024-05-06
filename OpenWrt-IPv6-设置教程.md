# 首先确保你的宽带是桥接模式，且 OpenWrt 是主路由。
不提供旁路由环境设置的教程，我个人始终坚持认为如果一个主路由可以满足使用需求的情况下，用旁路由纯粹就是脱裤子放屁。  
流控和多拨从来就不是家庭环境和类家庭环境下的刚需，99%的使用需求都可以用一个 OpenWrt 主路由来解决，增加旁路由纯粹就是给自己找麻烦。  
如无必要，勿增实体。  
  
由于 OpenWrt 和 Lean's Lede 的设置界面不同，两种固件都提供了相应的截图，请根据你的设置界面在下方教程中找对应的设置。  
  
# OpenWrt
## WAN 口设置  
不需要新建 WAN6，直接在 WAN 口的高级设置中，开启获取 IPv6 的功能， 
![](https://github.com/Aethersailor/Custom_OpenClash_Rules/blob/main/doc/ipv6/openwrt/pics/v6-1.png)

