# S1M2 ARRI LogC3 EI 800 录制 Gamma

本项目整理松下 LUMIX S1II（DC-S1M2）的 LogC3 曲线提取、固件定位和跨机型可行性研究。

- [完整跨机型报告：DR Boost 关闭版](ARRI-LogC3-DRB关闭版跨机型可行性报告.md)
- [DR Boost 关闭版原始 BIN](LogC3-EI800-DR-Boost-off.bin) · [开启版原始 BIN](LogC3-EI800-DR-Boost-on.bin)
- [49 个原始节点 CSV](LogC3-EI800-gamma-knots.csv) · [S5IIX V2.7 原厂 V-Log 对照快照](evidence/S5IIX-V27-VLog-k78-stock.hex)
- [SHA-256 校验清单](SHA256SUMS.txt) · [S1M2 主研究仓库](https://github.com/Lumix-S1-2/s1m2-research)

## 原始曲线与固件位置

以下两条记录从 S1M2 解压主程序 `compress_pr_app.bin` 直接切出。V1.4 与 V1.5 的记录逐字节一致；偏移均为该文件内的偏移。

| 文件 | 曲线记录 ID | V1.4 偏移 | V1.5 偏移 | SHA-256 |
|---|---:|---:|---:|---|
| `LogC3-EI800-DR-Boost-off.bin` | `0x65` | `0x1e99c10` | `0x1eae510` | `7c0845dd803e58fa83ae8aa15724bb36c0637fdfd2752ff727defbc5d0afc779` |
| `LogC3-EI800-DR-Boost-on.bin` | `0x66` | `0x1e99b40` | `0x1eae440` | `6aebc38bd9e0368853cdfc99fc053e90bb71e190df35920f43daff7bf1c5fa85` |

每条记录共 208 字节：12 字节头，随后是 49 个小端 `u16` 输入节点及 49 个小端 `u16` 输出节点。`LogC3-EI800-gamma-knots.csv` 逐项列出原始节点。输入节点范围为 `0–16383`；输出零点是这一级 Gamma 表的内部零点，不能把数值直接当作 MOV 文件里的 Y′ 码值。

曲线按 [ARRI EI 800 场景曝光公式](https://www.arri.com/resource/blob/31918/66f56e6abb6e5b6553929edf9aa7483e/2017-03-alexa-logc-curve-in-vfx-data.pdf) 对照：扣除公式黑位并只拟合输入比例，未限幅节点的 RMS 误差分别为 0.068 和 0.159 个 10-bit 码。输出平台分别为 782 和 833；按同一参考模型解释，对应比 ARRI EI 800 高光上限低约 1.30 和 0.63 档，与 [松下 S1M2 手册](https://eww.pavc.panasonic.co.jp/dscoi/DC-S1M2/html/DC-S1M2_DVQP3227_eng/0190.html) 的 DR Boost 关／开说明一致。开关归属由这个对照确定，未通过实机寄存器或录制验证。

这两条记录只包含录制 Gamma。`ARRI 709` 是独立的监看 3D LUT；完整照片格调还涉及色域和其它图像处理参数。固件中找到了 `ARRI 709` 的名称，但没有确认其 3D 节点的来源或文件偏移。

## 枚举、封装和菜单定位

| V1.5 组件 | 文件偏移 | 内容 |
|---|---:|---|
| `09_postboot3_r.bin` | `0x583FB0–0x5840B8` | 34 项 Gamma 名称指针。表项 `11` 是 `CINELIKE_A2`，`33` 是 `ARRI_LOGC3`。终点为最后一项指针的起始地址。 |
| `09_postboot3_r.bin` | `0x5840B8` → `0x5E1350` | `ARRI_LOGC3` 的 8 字节小端地址 `50 73 d1 21 01 00 00 00` 指向对应名称；V1.4 为 `0x5850A8` → `0x5E2340`。 |
| `09_postboot3_r.bin` | `0x228A60`、`0x260A90` | STC→MP4 和 STC→VCL 的 Gamma 转换函数；输入 `33` 各有返回 `33` 的分支。 |
| `compress_pr_app.bin` | `0x1ED31D0`、`0x2433018` | `LOGC3` 基础格调标识和 `AWG3` 字符串。 |
| `compress_pr_app.bin` | `0x1EA9A40`、`0x1EA9A88` | 内部键 `0x65` / `0x66` 后各跟一个指向对应录制 Gamma 表的 64 位指针。 |
| `compress_pr_app.bin` | `0x1291670` | UTF-16LE 的 `ARRI 709` 名称。 |
| `11_postboot5_r.bin` | `0x142EA8`、`0x146568`、`0x168D30` | `Data.lut_arrilog`、照片格调菜单项、`arri_logc3` 名称。 |

另一张流传截图把 Gamma 表标为 `0x55EF20` 起、共 33 项。S1II V1.4 在该截图所示区间是全零，V1.5 是函数签名字符串；实际 Gamma 表在上面列出的位置。松下 **V3.7** 为 DC-S5M2 的版本号，截图是否来自该 S5II 固件未验证。

## 同一模块的 4:4:4 核查

`09_postboot3_r.bin` 的 `0x37CC3C`、`0x37CB48` 分别生成 ProRes 4444 的 `ap4h` 和 4444 XQ 的 `ap4x` MOV 描述，V1.4 与 V1.5 都有。解压主程序也包含 AVC-Intra 444 的素材元数据，以及 8／10／12／14-bit 的 YUV 4:4:4 内部缓冲区格式。两版各 1,542 条 `RCP_MODE` 中均未找到指向具体分辨率和帧率的 4:4:4 录制档位；编码链路和实机录制仍未验证。
