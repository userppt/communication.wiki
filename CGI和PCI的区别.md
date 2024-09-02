## CGI（Cell Global Identity）：

CGI是一个用于全球范围内唯一标识一个小区的标识符。
它通常由多个部分组成，包括MCC（Mobile Country Code，移动国家码）、MNC（Mobile Network Code，移动网络码）、LAC（Location Area Code，位置区码）和Cell Identity。
CGI不仅用于识别小区，还用于移动性管理，如小区选择、重选和切换等过程。
在4G LTE和5G NR中，CGI可能包括额外的标识符，如跟踪区域码（Tracking Area Code）。
## PCI（Physical Cell Identity）：

PCI是一个在单个位置区域内用于唯一标识一个小区的标识符。
它是一个较小的数值，通常是一个0到503的整数（在LTE中），用于在小区内部区分不同的小区。
PCI对于小区内部的资源分配和调度非常重要，因为它是调度信息和控制信息的一部分。
在LTE和5G NR中，PCI用于小区内部的参考信号的生成，这对于用户设备的信号测量和小区选择至关重要。

### 区别
CGI是全球唯一的，而PCI是局部唯一的，仅在同一位置区域内有效。
通俗的讲，CGI是宏观的概念，PCI是微观的概念（物理层）