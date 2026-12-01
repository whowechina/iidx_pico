# IIDX Pico - Beatmania IIDX 风格的迷你控制器
[Click here for the English version of this guide.]（README.md）

<img src="doc/main.jpg" width="90%">

## 敬请期待
* 炫酷超薄设计
* 多个变种：IIDX Pico、IIDX Teeny、IIDX Jumbo 和 IIDX Itsy。
* 可折叠，带有柔性铰链。
* 现在支持霍尔效应开关和机械开关。
* 可自定义灯光和效果。
* HID 灯光。
* IIDX Visa 卡片夹。
* 所有源文件开放。

## 变更说明
* 所有 IIDX Pico 变种都已经整合到本仓库，以便更好地管理。
* 原先的 IIDX Teeny 仓库则已经封存，不再更新。
* 老的文件已经转移到 Gen1Archive 目录，当然也可以在历史版本中找到。

## 感谢
感谢许多尊敬的爱好者和公司将他们的工具或材料免费或开源（KiCad，OnShape，InkScape，Raspberry 相关工具, 嘉立创等）。

特别感谢社区项目和开发者的帮助，还有如下项目：
* RP_Silicon_KiCad: https://github.com/HeadBoffin/RP_Silicon_KiCad
* Type-C: https://github.com/ai03-2725/Type-C.pretty
* Bluetooth for UM: https://github.com/987123879113/Esp32EntryModel

## 其他项目
你也可以查看我其他的酷炫项目。

<img src="https://github.com/whowechina/popn_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/iidx_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/chu_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/mai_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/diva_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/aic_pico/raw/main/doc/main.gif" height="100px"> <img src="https://github.com/whowechina/groove_pico/raw/main/doc/main.gif" height="100px">  <img src="https://github.com/whowechina/geki_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/musec_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/ju_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/bishi_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/nos_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/voltex_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/chord_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/dance_pico/raw/main/doc/main.jpg" height="100px">
<img src="https://github.com/whowechina/arcade_pico/raw/main/doc/main.jpg" height="100px"> <img src="https://github.com/whowechina/rock_pico/raw/main/doc/main.jpg" height="100px">

* Popn Pico: https://github.com/whowechina/popn_pico
* IIDX Pico: https://github.com/whowechina/iidx_pico
* Chu Pico: https://github.com/whowechina/chu_pico
* Mai Pico: https://github.com/whowechina/mai_pico
* Diva Pico: https://github.com/whowechina/diva_pico
* AIC Pico: https://github.com/whowechina/aic_pico
* Groove Pico: https://github.com/whowechina/groove_pico
* Geki Pico: https://github.com/whowechina/geki_pico
* Musec Pico: https://github.com/whowechina/musec_pico
* Ju Pico: https://github.com/whowechina/ju_pico
* Bishi Pico: https://github.com/whowechina/bishi_pico
* Nos Pico: https://github.com/whowechina/nos_pico
* Voltex Pico: https://github.com/whowechina/voltex_pico
* Chord Pico: https://github.com/whowechina/chord_pico
* Dance Pico: https://github.com/whowechina/dance_pico
* Arcade Pico: https://github.com/whowechina/arcade_pico
* Rock Pico: https://github.com/whowechina/rock_pico

## **声明** ##
我在个人时间内制作了这个项目，没有任何经济利益或赞助。我将继续改进这个项目。我已尽我所能确保所有内容的准确性和功能性，但总有可能出现错误。如果你因使用这个开源项目而造成时间或金钱的损失，我不能负责。感谢你的理解。

## 关于许可证
它是 CC-NC 授权。所以你只能给自己和你的朋友 DIY，不能利用这个项目赚钱，比如收费的代做，出售整机等，连源作者都不敢提的抄袭，或者稍微改改换个名字来打擦边球，这些都是不允许的。注意团购和拼单订购原始元器件是合理的，非盈利的方式卖掉剩余的元器件也是可以接受的。

如果希望找我购买成品或者获取商用授权，请联系我（Discord，QQ 群，闲鱼）。
* Discord 服务器邀请：https://discord.gg/M8f2PPQFEA
* QQ 群：854535476
* 闲鱼：whowe12345

## 如何制作
### 转盘需要的材料
* 1x 5mm\*2mm 圆形磁铁，必须是径向充磁的。
* 1x 61804-2RS 深沟球轴承 （20x32x7mm），选便宜的即可。
* 2x 6705-2RS（替换方案）深沟球轴承（25x32x4mm），仅适用于 IIDX Jumbo，摆动更小。
* 1x WS2812B LED RGB 灯带。请选择灯珠密集的型号。对于 IIDX Pico 和 IIDX Jumbo，我推荐每米 80 个以上灯珠；对于 IIDX Teeny，我推荐每米 120 个以上灯珠。
* 1x M2.5*6 螺丝和六角螺母，用来把转盘座，磁铁座和轴承固定在一起。
* 4x M3*8mm 螺丝，用于把轴承座固定到底座。
* 4x M3*12mm 螺丝，用于固定转盘。
* 2x M3*8mm 螺丝和六角螺母，用于固定标志面板。
* 1x 为 IIDX Pico 或者 IIDX Jumbo 切割的黑色亚克力转盘。
* 一些 10mm 直径的防滑硅胶垫，同样也用于键盘部分。
* 硅胶管，内直径 25mm，外直径 27mm，用来当作铰链。
* 较软的排线，需要 7 根线并排在一起。建议使用 28AWG 粗细的硅胶排线。
* 一些布基的醋酸胶带，用来固定电线。

### PCB 和键盘部分的材料
* 1x 树莓派 Pico（或者官方正版 Pico W，如果你想要蓝牙功能的话）。如果你是要做 Itsy 的话，请使用 "Supermini RP2040 Zero" 模块 - 它看起来像 RP2040 Zero，但只有正面有元器件。  
  https://www.raspberrypi.com/products/raspberry-pi-pico
* 11x 凯华巧克力 V1 或者 V2 键盘矮轴。我建议给 7 个主按键使用线性轴体。  
  https://www.kailhswitch.com/mechanical-keyboard-switches/low-profile-key-switches/burnt-orange-switch.html  
  https://www.kailhswitch.com/mechanical-keyboard-switches/key-switches/kailh-low-profile-switch-choc-v2.html
* 7x 凯华 2.0U 矮轴巧克力卫星轴。  
  https://chosfox.com/products/kailh-1350-choc-switch-6-25u-stabilizer-set
* 2x 松下 EVQP1K05M 微动开关，仅针对 IIDX Pico 和 IIDX Jumbo。  
  https://www3.panasonic.biz/ac/e/dl/catalog/index.jsp?series_cd=3473&part_no=EVQP1K05M
* 6x 松下 EVQP1K05M 或 ALPS 的 SKPMAPE010 微动开关，仅针对 IIDX Teeny。  
  https://www3.panasonic.biz/ac/e/dl/catalog/index.jsp?series_cd=3473&part_no=EVQP1K05M  
  https://tech.alpsalpine.com/e/products/detail/SKPMAPE010/
* 1x USB Type-C 插座（918-418K2023S40001 或 KH-TYPE-C-16P）。
* 1x AS5600（SOP8）、MT6701CT-STD（SOP8）或 TMAG5273（SOT23-6）霍尔角度传感器芯片。使用 MT6701 时，如果 PCB 上没有 JP1 跳线请剪掉它的引脚 8（Z/CSN）；使用 AS5600 时，如果 PCB 上有 JP1 跳线请用焊锡将其短接。
* RGB LED 灯
  * IIDX Pico 和 IIDX Jumbo（光效更好的方案）
    * 28x WS2812B-1516 或 WS2812B-2020 LED 灯珠，用于主按钮，引脚顺序必须是下图所示这种。  
      <img src="doc/ws2812b_2020.png" width="300px">
    * 4x WS2812B-3528 （也叫 WS2812B-2835），用于辅助按钮。
  * IIDX Pico 和 IIDX Jumbo （好焊省事的方案）
    * 11x WS2812B-3528 （也叫 WS2812B-2835），就不需要焊那 28 个超小的 LED 了。
  * IIDX Teeny
    * 18 WS2812B-3528 （也叫 WS2812B-2835）。
* 4x 0603 5.1kohm 贴片电阻，用于 USB 口和 I2C 上拉。
* 6x 0603 0.1uF 电容，用于 IIDX Pico 和 IIDX Jumbo；IIDX Teeny 只需要 4 颗。
* 4x 凯华矮轴 1U 键帽，仅适用于 IIDX Pico 和 IIDX Jumbo。
* 4x M3*8mm 螺丝和六角螺母，用于固定外壳。

### 如果你想做霍尔效应（磁轴）版本
* 每个按钮下面一颗 WS2812B-3528 LED 灯珠这个选项就不可行了，因为它和磁轴脚位冲突；
* 1x ADG708BRUZ，8 选 1 模拟开关，TSSOP-16 封装 (U4)。
* 1x LP5907MFX-4.5 或 TPS7A2042PDBVR LDO（低压差稳压器），SOT23-5 封装 (U6)，注意看下一行。
* 1x LM4040 并联电压基准，请选用 2.0\~2.1V (用于 4.2V LDO) 或 2.2\~2.5V (用于 4.5V LDO) 基准电压的型号，SOT23-3 封装 (U5)。
* 7x SS49E 或兼容的线性霍尔效应传感器，SOT23-3 封装 (H1-H7)。
* 1x 10ohm 电阻，0603 封装 (R5)，R6 留空即可。
* 1x 3.3V 稳压二极管（齐纳管），SOD-123 或 SOD-123F 封装，如 BZT52H-C3V3 (Z1)。
* 7x 矮磁轴，佳达隆/NuPhy 的磁玉 Mini 或者磁玉 Pro Mini，或者凯华的星磁 Mini，或者其他兼容的品牌型号。(SW1-SW7)。
* 一些 0.1uF 0603 贴片电容 (所有剩余电容位置)。
* 下图展示了霍尔效应版本的焊接。  
  <img src="doc/he_pcb.png" width="60%">

### 第一步 - 购买
* 主 PCB  
  到 [嘉立创](https://jlcpcb.com/) 或者你喜欢的其他 PCB 厂商下单。请确保板厚为 **1.2mm**，这一点非常重要！
* IIDX Pico 和 IIDX Jumbo 用的亚克力转盘。   
  你需要找到一个亚克力供应商，然后使用对应的文件来切割亚克力转盘，请使用 3mm 厚度的黑色亚克力板材。  
  你也可以 3D 打印转盘，但是它们容易变形。

### 第二步 - 3D 打印
#### 键盘部分
下面部分，FDM 打印，PLA，0.4 喷嘴，0.2mm 层厚。
* 键盘底座（"Keyboard Base *.stl）, PLA/PETG 透明，2 到 3 层墙。
* 键盘面板（"Keyboard Panel.stl"）, PLA/PETG 透明，2 到 3 层墙，如果你有多色打印系统，请用黑色材料来打印面板装饰和文字部分（高度 3mm 以上部分）。

#### 转盘部分 
下面部分，FDM 打印，PLA，0.4 喷嘴，0.2mm 层厚，3 到 4 层墙。
* 底座（"Turntable \* - Base.stl"）, 20-40% 填充率。
* 轴承座（"Turntable - Bearing Seat"）, 40% to 60% 填充率。
* 磁铁座（"Turntable - Magnet Seat"）, 40% to 60% 填充率。
* 转盘座（"Turntable - Disc Seat"）, 40% to 60% 填充率。
* IIDX Teeny 用的转盘（"Turntable Teeny - Disc"），80% 以上的填充率，选择同心圆纹路并使用纹理 PEI 打印平台来获得更好的表面效果。
* 标志面板（"Turntable * - Banner"）, 20-40% 填充率。如果你有多色打印系统，请用黑色材料来打印文字部分。
* 提醒：用于 IIDX Jumbo 双轴承版本的文件，文件名里带有 "Jumbo 2B" 字样。
* IIDX Jumbo 和 IIDX Pico 也可以打印转盘，但是它们容易变形，请优先选择前面提到的亚克力方案。

#### 键帽
* 键帽（"Keycap *.stl", 选择和你方案相匹配的），推荐树脂打印，但普通 FDM 打印也勉强能用。

### 第三步 - 焊接和组装的提示
* 键盘部分
  * 树莓派 Pico 的两个 USB 引脚很容易被忽略，它们在另一侧，很难焊接，且容易在焊接孔中留下气泡。一个小技巧是使用最尖的焊铁头，缓慢的上锡。  
    <img src="doc/solder_usb_txrx.jpg" width="400px">
  * 一旦你焊接好了 Pi Pico，你就可以上传固件并测试键盘了。请在焊接和组装过程中频繁测试。
  * 主 PCB 上有两个小的传感器板，一个是给 AS5600 用的，另一个是给 TMAG5273 用的。你只需要其中一个。测试成功后，你可以把它掰下来，后面要装到转盘上。
  * 这个游戏手柄测试页面可以用于测试。你可以在 AS5600 或 TMAG5273 上移动螺丝刀头来看看轴的移动。  
    https://greggman.github.io/html5-gamepad-test/
  * 参考这个文档来安装矮轴卫星轴。  
    https://docs.keeb.io/choc-stabs  
    这里有个小技巧。因为 PCB 的焊盘是支持巧克力 V1 和 V2 的，所以对于巧克力 V1 会有一些摇摆空间，这样就很难对齐。所以先不要焊接轴体，当卫星轴，轴体和键帽都安装好后，键帽按到底，然后焊接轴体。这样就会更好的对齐。

* 转盘
  * 这部分的安装参考下图，比较简单。  
    <img src="doc/turntable_1.jpg" width="400px">  
    <img src="doc/turntable_2.jpg" width="400px">
  * 传感器板用薄的双面胶贴在底座上。
  * 对于 IIDX Jumbo 的双轴承版本，你需要把两个 6705-2RS 轴承堆叠在一起。
  * 轴承原本摩擦很小，如果需要更多阻尼，可以加一些中等粘度的阻尼脂，但不要加太多。轴承型号中的 "2RS" 表示它是橡胶密封的，所以很容易打开橡胶盖并加入阻尼脂。
  * RGB LED 灯带粘在圆形 LED 墙上，顺时针或者逆时针都可以。
  * 7 线的排线，其中 3 线用于 RGB 灯带，另外 4 线用于传感器板。  
    <img src="doc/turntable_3.jpg" width="400px">
  * 硅胶管用来作为铰链连接转盘和键盘，排线会从管子穿过。你需要一个 7mm 或者 8mm 的打孔器在硅胶管上打孔，以匹配转盘底座和键盘两侧的挂钩。

### 霍尔效应版本的注意事项
* 如果你用凯华星磁轴，你需要使用 704 RTV 硅胶粘合剂将磁轴固定在 PCB 上，以防止其晃动。
* 磁轴的校准需要在命令行下进行。
* 触发和复位的行程距离也只能在命令行界面中配置。它们存储在配置文件中，这意味着你可以在不同的配置文件之间切换，并为每个配置文件设置不同的触发行程。

### 固件
* UF2 文件在 `Production\Firmware` 文件夹中，IIDX Pico/Teeny/Jumbo 共享同一个 IIDX Pico 固件。
* 首次烧写，请按住 BOOTSEL 按钮连接到 USB，会出现一个名为 "RPI-RP2" 的磁盘。将 UF2 固件二进制文件拖入其中。注意 IIDX Pico/Teeny/Jumbo 的底部有一个小孔，它正对着 BOOTSEL 按钮。
* 如果已经烧录过 IIDX Pico 固件，你可以使用命令行中的 "update" 或者在插入 USB 的时候按住两个 AUX 按钮来进入更新模式。
* 要访问命令行，你可以使用这个 Web 串口终端连接到 IIDX Pico 的 USB 串口。（注意："?" 是帮助）  
  https://googlechromelabs.github.io/serial-terminal/
* 刚装好的时候，需要设置一下转盘的 LED 灯数量，具体参考手册中的 SETUP 模式。
* 开机时按住 E1+E2 可以在 Pico W 上启动蓝牙配对。
* 你可以设置灯光亮度，转盘灯效主题，按键灯效主题。
* [Nice Looking Manual Here]（doc/IIDX_Pico_Manual.pdf）  
  <img src="doc/manual.gif" width="80%">

### 我写的工具
* 游戏手柄测试 - 你可以用它来检查所有按钮和轴是否正常工作。  
  https://whowechina.github.io/iidx_pico/Tools/gamepad_test.html
* 命令行工具 - 你可以使用这个工具访问控制器内置的 CLI 端口。  
  https://whowechina.github.io/iidx_pico/Tools/cli_tool.html

### 福利 - IIDX Visa 卡片夹
<img src="doc/iidx_visa.jpg" width="40%">  

* IIDX Visa 卡片夹是 IIDX Pico 的一个额外设计。它可以用来放置你的信用卡大小的街机卡。
* 打印底座和面板，给面板上的图案和文字部分分配不同的颜色。`_insert` 版本的意思是需要使用热熔螺母。`_flat` 版本的意思是使用沉头螺丝。建议使用透明材料。
* 如果你选择了 `_insert` 的版本，底座部分需要 4 个 M1.2\*1.5mm\*2mm（螺纹尺寸\*长度\*直径）的热熔螺母。
* 4 个 M1.2\*3mm 的螺丝用来把面板和底座固定在一起。如果你选择了 `_flat` 版本，请使用 M1.2\*3mm 的沉头螺丝。

## CAD 源文件
我使用的是 OnShape 的免费订阅。它很强大，但不能将原始设计存档到本地，所以我只能在这里分享链接。STL/DXF/DWG 文件是从这个在线文档导出的。  
https://cad.onshape.com/documents/ed99bfa5b4aec5d3ea6e6ed6/w/9a87f8b714078597b4ef5e3c/e/2e27bace5a421a921473c027
