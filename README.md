# youme_ebook
<table>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/a0495e2a-88e2-4018-bdf8-c0bd06e3cbe8" alt="主界面" width="100%" /><br />
      <b>主界面</b>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/c44b2cf1-d5c8-470e-8bff-ff225e385600" alt="电子书" width="100%" /><br />
      <b>电子书</b>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/b7c79324-8879-41bb-9d8a-4bd070e61aef" alt="本地音乐" width="100%" /><br />
      <b>本地音乐</b>
    </td>
    <td align="center" width="50%">
      <img src="https://github.com/user-attachments/assets/e6990949-f735-493d-869e-b1382b0f1c99" alt="音箱" width="100%" /><br />
      <b>音箱</b>
    </td>
  </tr>
</table>

A firmware for BR23(AC695N) pinyin learning tablet.

为BR23拼音学习机制作的固件。

硬件平台：杰理 AC6956C (BR23) + ST7305 400x300 单色反射屏 + ST3269 电容触屏

# 核心功能一览

1. 电子书阅读器：支持 UTF-8 / GBK 编码、不限后缀尝试打开、拼音/大小/时间排序、继续上次阅读、单页单向顺序极速翻页、页边距实时预览微调、首行缩进、行距/段距、自动翻页、书签与进度跳转、阅读内快捷控制本地音乐、动态切换外置 /FONT/*.fnt 字库。
2. 应用九宫格：画板（导出 1-bit BMP 至 /PIC）、图片浏览（支持 1-bit / 24-bit BMP 与长文件名）、计算器、骰子/硬币、扫雷（初级 9x9 / 高级 16x16）、2048 与三合(1+2=3) 双模式、数独（支持 /APP/sudoku*.txt 外部题库）、数织（支持 5~15 格与 /APP/nonogram*.txt 外部题库及难度筛选）、华容道（传统曹操 + 4x4/5x5 数字）。
3. 本地音乐：支持 MP3 / WAV / FLAC 播放、16x12 2Hz 频谱、亚秒级 .lrc 歌词同步、歌曲列表（5 秒回位）、延迟精准快进快退、断点记忆、EQ 音效、定时关闭、后台播放与蓝牙耳机发射（EMITTER）。
4. 音箱模式：蓝牙音箱（支持忘记设备重新配对）与电脑 USB 声卡（支持音量、静音及上一曲/播放暂停/停止/下一曲多媒体键）。
5. 文件管理：浏览、零拷贝移动、删除、多选批量操作、TXT/音频/FNT 自动归类提示、U 盘连接电脑。
6. 系统设置与防砖保护：四向屏幕旋转、高低对比度、反显、2Hz 低功耗刷新、按键反转、触屏四点校准、本机信息一键进入刷机模式、开机按住音量键进安全模式、长按电源键 8 秒硬件复位。

内置字库与无卡支持
- 固件已内置 32.9 KB 开源双字号中文 UI 点阵字库（12px Fusion Pixel + 16px GNU Unifont，0 字节 RAM 占用），不插 TF 卡也可完整显示中文界面；外置动态列表与电子书正文自动无缝调用 TF 卡 /FONT/ 字库。

# 初次使用

1. 备份你的tf卡文件，格式化tf卡为fat32
2. 点击上方的Code ——> Download Zip，解压并把它们放到tf卡里面，此时你tf卡目录应如下所示：
```markdown
  (tf卡根目录)
  ├─ APP
  ├─ BOOK
  ├─ FONT
  ├─ MUSIC
  └─ PIC 
```
3. 用USB数据线连接电脑，确保电脑中显示USB存储设备或者USB Composite Device，如果没有显示可以去设备管理器中寻找。
4. 下载[最新版固件](https://github.com/mikunoyoume/youme_ebook/releases)，解压后打开 一键刷机.bat，按屏幕提示进行刷机。
5. 提示OK后拔掉数据线，长按电源键开机。
其他操作请参阅内置的使用说明.txt。

# SAFEMODE 安全模式

本固件内置安全模式，开机时长按音量-/+均可手动进入，在重启4次以后也会自动进入。

此时按音量-会进入刷机模式，按音量+进入U盘模式，按电源键关机。

如果烧录失败无法进入安全模式，请用jieli烧录器进行救砖。

# 致谢与引用

本项目基于开源社区的硬件资料与开源字库构建，特此致谢：

1. 硬件与底层参考
杰理 AC695N (BR23) Soundbox SDK：提供基础芯片外设、FAT32 文件系统、蓝牙与音频解码框架。
RLCD_AC695N / ST7305 & ST3269 社区参考资料：参考了 ST7305 4.2 英寸单色反射屏初始化序列与 ST3269 电容触控引脚定义。

2. 开源字库声明（内置 UI 点阵及 /FONT/ 目录）
本固件内置的 UI 点阵子集与随仓库发布的 /FONT/*.fnt 点阵字库均由以下开源字体转换生成，遵循各自原开源字体协议免费分发：
 - Fusion Pixel Font（缝合像素字体 12px） — 遵循 SIL Open Font License 1.1
 - Ark Pixel Font（方舟像素字体 12px） — 遵循 SIL Open Font License 1.1
 - GNU Unifont — 遵循 SIL Open Font License 1.1 / GPLv2+ with Font Exception
 - Noto Sans CJK SC（思源黑体） — 遵循 SIL Open Font License 1.1
 - Noto Serif CJK SC（思源宋体） — 遵循 SIL Open Font License 1.1
 - LXGW WenKai Screen（霞鹜文楷屏幕阅读版） — 遵循 SIL Open Font License 1.1

# 免费分享与使用声明

本固件完全免费分享，仅供个人爱好者学习研究与自用刷机。
除上述开源字体遵循各自开源协议外，本固件本体保留所有权利（All Rights Reserved），严禁任何个人、商家或店铺将本固件用于商业售卖、付费代刷、捆绑硬件加价销售或倒卖。
刷机前请确认已备份原机资料并了解长按电源键 8 秒硬件复位与安全模式救砖方式；刷机及使用过程中遇到问题欢迎提交 Issue 反馈。
