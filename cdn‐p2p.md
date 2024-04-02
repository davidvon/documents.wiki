# p2p::C++
* https://github.com/bchu7796/p2p-file-sharing
* https://github.com/adiitya/p2pstream
* https://github.com/aavegmit/p2p
* https://github.com/MacroGu/p2p_comm

# cdn_p2p::Javascript
* https://github.com/PearInc/PearPlayer.js
* https://github.com/PeerConnect/peer-connect
* https://github.com/titpetric/PeerLive

# cdn_p2p::Python
* https://github.com/Iragne/PCDN
* https://github.com/BhaveyM/p2p_CDN

# cdn_p2p::Go
* https://github.com/FoxNick/P2PHLSave

# 使用 webtorrent.js 脚本让 mpv 实现边下边播
* https://www.bilibili.com/read/cv24378620/
* https://www.nxrte.com/jishu/webrtc/31077.html

# WebRTC
![image](https://github.com/davidvon/documents/assets/3729111/e1459522-835a-4648-a966-c06ce0ee49ac)
[WebRTC概念介绍](https://www.cnblogs.com/rustfisher/p/15528327.html)
https://developer.baidu.com/article/details/3096630

![image](https://github.com/davidvon/documents/assets/3729111/085198c5-fe59-4911-84b5-961736a3c967)
流程解析（搭配 STUN 協定）
* 裝置 A 透過 STUN server 取得本地私有 IP 以及公有 IP
* 裝置 B 透過 STUN server 取得本地私有 IP 以及公有 IP
* 裝置 A 發送 offer SDP，並設定為本地 SDP
* 裝置 B 收到 offer SDP，並設定為遠端 SDP
* 裝置 B 發送 answer SDP，並設定為本地 SDP
* 裝置 A 收到 answer SDP，並設定為遠端 SDP
* 裝置 A 傳送 ICE 候選位址
* 裝置 B 寫入裝置 A ICE 候選位址
* 裝置 B 傳送 ICE 候選位址
* 裝置 A 寫入裝置 B ICE 候選位址
* P2P 連線建立，進行即時媒體串流（音訊、視訊）







