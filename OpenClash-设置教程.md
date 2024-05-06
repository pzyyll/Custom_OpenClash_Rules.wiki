# 介绍  
## 本教程所实现的效果  
严格按照本教程的内容去设置你的 OpenClash 插件，无需套娃其他工具（如Mosdns）即可实现以下功能：  
1. **完美的 DNS 解析分流**,大陆域名使用运行商 DNS 或者你设置的 DNS 进行解析，国外域名使用节点服务器的 DNS 进行解析，取得理论上的最佳解析结果；  
2. **DNS 无污染，无泄漏**；  
3. **丰富的分流规则**，具备大陆和国外分流功能，流媒体/ChatGPT 等服务均可以选择特定地区节点分流或者特定节点分流，可以搭配 OpenClash 的流媒体解锁探测功能使用。  
4. **大陆域名和 IP 均会绕过 OpenClash 内核**，加快访问速度提升下载性能；  
5. 在宽带拥有 IPv6 以及机场支持 IPv6 的情况下，**实现 OpenClash 和 IPv6 的完美兼容**。  
### 关于 IPv6
在确保你的节点支持 IPv6 出站的情况下，搭配本仓库另一个教程实现 OpenClash 和 IPv6 的完美兼容  
https://github.com/Aethersailor/Custom_OpenClash_Rules/wiki/OpenWrt-IPv6-设置教程  
不清楚自己的节点是否支持 IPv6 的话，可以向机场客服发工单来确定，或者按照教程内容进行设置后测试节点如果不具备 IPv6 出站能力再关闭 OpenClash 的 IPv6 功能  
### 关于 DNS  
强烈建议使用三大运行商通告的 DNS，不论是解析速度还是结果的科学性，都不是第三方 DNS 可以比拟的  
且按照本教程设置后，运行商 DNS 只用于解析中国大陆域名，不存在污染问题  
如果一定要使用第三方 DNS，教程中对应步骤会提及如何进行设置  
### 关于广告拦截
按照本仓库教程，只使用 OpenClash 一个插件，且中国大陆域名均绕过了 OpenClash 内核，因此无法依靠 OpenClash 的规则来完成广告拦截  
所以本教程使用了 Dnsmasq 的 hosts 文件来实现广告拦截功能  
具体见本人的另一个仓库：[https://github.com/Aethersailor/OpenWrt-AutoUpdateHosts](https://github.com/Aethersailor/Custom_OpenClash_Rules/wiki/OpenWrt-AutoUpdateHosts)
使用以上仓库的一键安装脚本，即可实现每日自动合并广告拦截的 hosts 信息至 OpenWrt 的功能
# OpenClash 设置教程  
严格按照文字和图片中的内容进行设置，其他选项不清楚如何设置的，照抄即可。