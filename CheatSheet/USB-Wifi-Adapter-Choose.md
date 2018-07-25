## 目录

## 支持 Sierra 的 USB 无线网卡选择
### 单频 2.4G
* 有 Realtek RTL8188cu、RTL8192cu，如 TP-Link TL-WN821N、TP-Link TL-WN823N 等，但是芯片太老，不易买到，新的批次一般采用的都是 MT7601U
* MediaTek MT7601、MT7601U，如小米 wifi、小度 WiFi、360随身WiFi 2/3 等

### 双频
* 有 Realtek RTL8812AU、RTL8814AU。RTL8812AU 是 2T2R，双频都是 2×2,因此支持到 400 + 867 = 1200M；而RTL8814AU，是 4T4R，支持 MU-MIMO，2.4g 是 4×4，5g 是 3×3，因此支持到 600 + 1300 = 1900M，应该是目前最好的无线芯片了
    - RTL8812AU 的有 TP-Link TL-WDN6200、EDUP EP-AC1638、EP-AC1606 等
    - RTL8814AU 的有 D-LINK DWA-192、ASUS USB-AC68、TP-LINK TL-WDN7200H 等
* MediaTek MT7612U，也是 2T2R， 如 NETGEAR A6210 等

注意有些 2T2R 型号的网卡是 RTL8812AU 和 MT7612U 混用，注意辨别。联发科的芯片对 Linux 支持不太好，在 MAC 上的 wifi 管理界面也不咋样，总之不建议使用联发科芯片。

Realtek 驱动可以到 TP-LINK 英文官网下载，MediaTek 驱动可以到其官网下载。如果官方并没有提供 MacOS 的驱动，则可以找相同芯片的其它型号网卡的驱动。

针对 RTL8814AU MacOS 上的驱动，有 ALFA AWUS1900、TP-Link Archer T9UH、EDUP EP-AC1622、D-Link DWA-192 等。
