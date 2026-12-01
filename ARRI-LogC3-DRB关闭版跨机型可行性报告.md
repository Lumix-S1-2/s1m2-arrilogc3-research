# S1II 的 ARRI LogC3 DR Boost 关闭曲线：松下全画幅跨机型可行性

2026-12-01 · 基于原始固件字节、已有的原厂参数快照、松下和 ARRI 文档，以及离线数值对照。未连接相机，未实拍或刷写。

## 结论

- **要原生录制 LogC3：** S1IIE 的官方 EI 800 曲线和高光截止规格与 S1II 的 DR Boost 关闭档一致，最接近用户手里的曲线；用该机自带的 LogC3 即可。S1RII 也原生支持 LogC3，但高光截止不同。SHX1 出厂内置 LogC3，尚未验证其 Gamma 表字节。
- **要让 S5II、S5IIX、S9 的 V-Log 素材进入 ARRI 调色流程：** 可在后期把 **V-Log/V-Gamut** 转为 **LogC3 EI 800/AWG3**。普通混剪建议用标准 LogC3 转换，保留源素材实际拥有的高光；只有要复现 S1II DR Boost 关闭档时，才加这张表的高光平台。
- **要在机内烘焙：** S5II、S5IIX、S9 可用以 V-Log 为基础的转换用 3D `.cube`，通过 REAL TIME LUT 录制近似结果。这个入口可用，不代表相机会按原生 LogC3 标记文件，也不保证与 S1II 的色彩、曝光选路或高光相同。
- **要把 208 字节 BIN 原样装进另一台相机：** 没有发现官方导入入口。S5IIX V2.7 的 V-Log Gamma 记录确实和 S1II 共用相同结构，甚至逐字节相同，但只证明一个 Gamma 数据结构相同；还没有证据证明可以直接替换成原生 LogC3。S5 V2.9 连这条记录的布局都没有在可见明文中匹配到。

## 1. 拆出来的是什么

对象是 [`LogC3-EI800-DR-Boost-off.bin`](LogC3-EI800-DR-Boost-off.bin)，SHA-256 `7c0845dd803e58fa83ae8aa15724bb36c0637fdfd2752ff727defbc5d0afc779`。来自 S1II（DC-S1M2）解压主程序 `compress_pr_app.bin`：V1.4 `0x1E99C10`、V1.5 `0x1EAE510`，两份原始字节一致。V1.5 表目录的键 `0x65` 指向这条记录；相邻键 `0x66` 指向 DR Boost 开档的另一条曲线。这里的键是内部曲线记录编号，不是照片格调、菜单或录像模式 ID。

208 字节记录由 12 字节头、49 个小端 `uint16` 输入节点和 49 个小端 `uint16` 输出节点组成。输入从 `0` 到 `16383`，末两个节点为 `(15871, 782)` 和 `(16383, 782)`。`782` 是表内输出，不能直接当作视频文件里的码值。[原始节点 CSV](LogC3-EI800-gamma-knots.csv)。

对照 [ARRI EI 800 场景曝光公式][arri-curve]，扣除 LogC3 黑位 `0.092809`，用 `1023` 转换为 10-bit 刻度，只拟合输入比例：`输入表坐标 ≈ 1092.13 × 场景线性曝光`。未限幅节点 RMS 误差约 **0.068 码**；以线性插值扫遍全部 16384 个整数输入，并用同一平台截断参考公式，误差约 **−0.935 至 +0.221 码，RMS 0.168 码**。这是离线模型，不代表已复现相机的定点舍入或其它 ISP 阶段。

在这套模型里，平台是 `0.092809 + 782/1023 ≈ 0.85723`，约为 **877 个全范围 10-bit 码值**；从平台起点反推曝光为 `15871/1092.13 ≈ 14.53`，即灰卡以上约 **6.34 档**。相对于 ARRI EI 800 的参考饱和点 `0.9539`，约少 **1.30 档**，和松下描述一致。松下另列实际视频范围参考高光 **817**，应独立记录：简单套用 `64 + 876 × 0.85723` 只得到约 **815**，这份 BIN 不足以解释最终文件码值的全部差别。

**这条记录只有录制 Gamma。** `LOGC3` 格调、`AWG3` 文件标记、白平衡／色域矩阵、传感器增益、DR Boost、降噪与锐化，以及用于监看的 `ARRI 709` 3D LUT 都是另外的部分。S1II V1.5 的 `39_lut_data.bin` 全零，在主程序里只定位到 `ARRI 709` 的名称，尚未确认它的网格数据。即使复现了曲线，也不能据此复制完整 S1II 成像。

## 2. 逐机型结论

版本依据是[松下全画幅固件索引][firmware]；原生 LogC3 授权机型和最低版本以[松下 DMW-SFU3A 兼容说明][sfua]及各机型手册为准。

| 机型 | 官方原生 LogC3 | 这条曲线的可用路径与判断 |
|---|---|---|
| **S1II / DC-S1M2**（对照） | V1.1 起，DMW-SFU3A | [手册][s1ii]：MOV／兼容的非 RAW Apple ProRes；固定视频范围 `64–940`。DR Boost 关闭时，灰卡 `407`、高光 `817`（视频范围 10-bit）。 |
| **S1IIE / DC-S1M2ES**（V1.5） | V1.1 起，DMW-SFU3A | [手册][s1iie]给出相同的 EI 800、灰卡 `407`、截止 `817`、灰卡以上 `6.3` 档，比 ARRI 参考少 `1.3` 档。**是最接近的原生输出。** 没有该机完整明文 APP 来做 208 B 比对；高原生 ISO 也不同（S1IIE `3200`，S1II `4000`），同曲线不等于同底噪或同色彩。 |
| **S1RII / DC-S1RM2**（V1.6） | V1.2 起，DMW-SFU3A | [手册][s1rii]同为 EI 800、灰卡 `407`；Dynamic Range Expansion (Log) 关／开时，高光约 `730`／`795`，分别在灰卡上 `5.0`／`6.0` 档，均低于目标 `817`。直接用本机原生 LogC3；换曲线不能补回已经截断的细节。 |
| **SHX1 / AU-SHX1** | [官方内置][shx1]，2026 年 12 月起分地区上市 | 官方同列 DR Boost 关／开、LogC3 ISO 范围与 S1II 相符。直接使用原生档位；没有 SHX1 原厂曲线字节和对应高光实测，不能判定与 S1II 相同。 |
| **S5II / DC-S5M2**（V3.7） | 官方未提供 | [REAL TIME LUT][s5ii-style]和[自定义 3D `.cube`][s5ii-lut]可用于 V-Log 转换。手册中 V-Log 基础档配非 `Vlog_709` 自定义 LUT，主要记录路径为 `0–1023` 全范围；不能照 S1II 原生的 `64–940` 解读。已有 V3.7 更新包是加密容器，本次没有该机可查的明文 Gamma 库。 |
| **S5IIX / DC-S5M2X**（V2.7） | 官方未提供 | 同样可用[自定义 `.cube`][s5iix-lut]；按[更新后手册][s5iix-style]，同一自定义 LUT 在 MP4/MOV 与 ProRes 422/HQ 的输出范围可不同，要按录像格式核对。它是本轮**固件数据结构相似性最强**的非原生候选，见下一节。 |
| **S9 / DC-S9**（V2.1） | 官方未提供 | [REAL TIME LUT][s9-style]和[2–33 点 3D `.cube`][s9-lut]是机内近似路线；以 V-Log 为基础的自定义 LUT 按手册走全范围。没有该机明文 Gamma 库或实机结果。 |
| **S5 / S5D**（官方索引列 V2.9） | 官方未提供 | [S5][s5]、[S5D][s5d]原生 V-Log；可后期转换，或用 LUT View Assist 监看。原厂资料未列上述新机的机内烘焙入口。S5 V2.9 的字节核对见下一节；没有把该结果直接当作 S5D 的字节验证。 |
| **S1H、BS1H** | 官方未提供 | 原生 V-Log 后期转换；[S1H][s1h]、[BS1H][bs1h]的 LUT View Assist 属于监看／输出链路，不等于把转换写进内录主文件。BS1H 手册明确使用 `.vlt`，作用于 HDMI/SDI。在 RAW 路线中应先正确解码 RAW，再做色彩变换。 |
| **S1 初代** | 官方未提供 | [DMW-SFU2 开通 V-Log][s1]后走 V-Log 后期／监看路线；SFU2 和 LogC3 的 SFU3A 不是同一个功能。 |
| **S1R 初代** | 官方未提供 | [官方格调][s1r]未列 V-Log，也未列原生 LogC3。不能给 Cinelike 或 HLG 套 V-Log 的输入转换；只能按实际可用的源格调另建转换，不能等同本报告的 V-Log 路线。 |

GH6／GH7 虽然兼容 SFU3A，但属于 M4/3；[L10][l10]为 4/3 型传感器。三者不列入这次全画幅比较。

## 3. 跨机型固件证据

| 输入 | 本次核对 | 结论边界 |
|---|---|---|
| **S1II V1.4／V1.5** | 两条 LogC3 记录逐字节相同。V1.5 主程序 `0x1ED31D0` 为 `LOGC3` 格调名，`0x2433018` 为 `AWG3` 字符串；封装组件另有 LogC3/AWG3 标记。 | 能定位这台机身的 Gamma 记录；未把单表当成完整管线。 |
| **S5IIX V2.7，保留的 V-Log 快照** | [原厂状态快照](evidence/S5IIX-V27-VLog-k78-stock.hex)中偏移 `0x70–0x13F` 是完整的 208 B V-Log `k8` 记录，与 S1II V1.5 `0x1EB0660–0x1EB072F` 完全一致；记录 SHA-256 `cf11845270df1c60bbe1df45ae4c8675a791dab10a01ecdf753a4fdb31cbf9b3`。其 12 字节头也与目标 LogC3 BIN 一致，但 49 个输入节点只有 **3** 个位置相同，49 个输出节点仅 **1** 个位置相同。 | 数据结构相似性有实证；没有完整 S5IIX 明文 APP，只能核对保留下来的这一条记录。没有确认目标曲线、AWG3、曝光定标、其他 V-Log 引用或正确的 LogC3 录制调度在该机齐备。 |
| **S5 V2.9** | 检查本地 `s5_v29_decrypted` 的 47 个非空明文组件；另一份 `data/S5_V29_decoded` 得到同样的扫描结果。搜索两条 LogC3 和参考 V-Log 记录的完整 208 B 字节、LogC3 字符串，以及 `31 0e 0a 00` 开头并符合所知节点形状的记录，均未命中。正对照：`03_program.bin +0x3AD3A4` 找到 `V-Log`，`07_postboot3.bin +0x8EEB4` 找到 `V_LOG`。 | 在受检明文中没找到同表／同布局。不能排除其它结构、压缩子流或初始化生成的曲线；没有证据支持原样替换。 |
| **S1RII、S1IIE、S5II、S9、SHX1** | 本地 S1RII 仅有 `1,789,440` B 的启动 RTOS 片段，未找到目标字节，其范围不足以覆盖完整相机 APP。S5II V3.7 本地包未解包到可验证的明文 Gamma 库。其余没有取得可比较的完整明文。 | 机型能力和截止规格来自手册；字节级可移植性未验证。 |

**固件层判据：** 同样的头和表长，最多证明某个模块可能读得懂这类记录。要证明原生兼容，还要验证目标机的输入曝光比例与黑位、Gamma 节点的定点解释、线性域到 AWG3 的色彩转换、视频范围、格调选路和封装标记。单换 V-Log 表也可能影响引用它的多个模式，或产生仍被按 V-Log/V-Gamut 解读的文件。当前证据支持继续研究格式，不支持把 BIN 作为可部署资产。

## 4. 可复现的跨机型转换

### 不必追求 S1II 的高光截止：用标准后期转换

按素材的实际电平码范围解码，设置输入为 **Panasonic V-Gamut / V-Log**，输出为 **ARRI Wide Gamut 3 / LogC3 EI 800**。这是技术转换；之后再加 ARRI Look 或用 [ARRI 官方 LogC3 LUT][arri-lut]输出 Rec.709。技术转换阶段保留源素材里还存在的高光，不主动套 S1II 的 `0.85723` 限幅。色彩管理项目中避免对同一段素材重复应用输入转换。

### 要复现这张表：用线性域矩阵，再应用原始节点

1. 将 V-Log/V-Gamut 按正确的文件范围解码至归一化的 V-Log RGB，再用松下公式反解场景线性 RGB。不要把 Y′ 码值直接查 Gamma 表。
2. 用松下 [V-Gamut→XYZ][vlog-spec] 和 ARRI [XYZ→AWG3][arri-curve] 的 D65 矩阵相乘，在**线性 RGB**中应用。两者同为 D65，无须因这一步再做白点适配。列向量的合成矩阵为：

   ```text
   [ +1.092001  -0.100674  +0.008672 ]
   [ -0.072658  +0.983773  +0.088885 ]
   [ -0.014946  +0.053426  +0.961519 ]
   ```

3. 将每个 AWG3 线性通道乘 `1092.13`，用 CSV 中的 **DR Boost off** 节点线性插值。实验中把表外输入夹到 `0–16383`，然后用 `0.092809 + 插值输出/1023` 得到归一化 LogC3。这种下限夹取是一种近似做法，不是已确认的原厂负值／超色域策略。用于真实后期时可先在线性空间处理负通道与超色域，避免用简单截断改变高饱和颜色。
4. 输出范围由后期导出或机身录像格式决定。S1II 原生 LogC3（MOV／兼容的 ProRes）指定 `64–940`；用 REAL TIME LUT 烘焙的文件，应看目标机对应格式的文档并用实际片段确认。不要把已由软件扩展成全范围的值再扩展一次。

以松下与 ARRI 公式的 **10-bit 全范围等效值**为单位，几个可用的数值对照：

| 场景参考 | V-Log 输入 | 标准 LogC3 输出 | S1II DR Boost 关模型 |
|---|---:|---:|---:|
| 黑 | 127.88 | 94.94 | 94.94 |
| 18% 灰 | 433.05 | 400.00 | 399.64 |
| 90% 白 | 601.70 | 572.30 | 571.95 |
| 灰卡上 6.34 档，约 14.53 线性曝光 | 899.20 | 876.72 | 876.94 |
| 32 线性曝光（用于展示上限差别） | 983.87 | 963.38 | 876.94 |

**只转 Gamma 会错色。** 例如线性 V-Gamut 输入 `(0.50, 0.18, 0.09)`，直接逐通道套同表约得 `(509, 400, 329)`；先转换到 AWG3 再套表约得 `(514, 380, 327)`，光此例绿通道就相差约 **20 码**。中性灰测试看不出这个错误。

### 在 S5II／S5IIX／S9 机内烘焙的条件

把“V-Log 反解 → AWG3 → 输出 LogC3”整体采样成 **3D `.cube`**，使用目标机支持的基础格调 `#LUMIXPHOTOSTYLE VLOG`、按手册使用全范围文件。标签声明 LUT 的**输入**；写 `LOGC3` 不能让没有原生 LogC3 的机身生成 LogC3。从 V-Log 起步时不要直接用 ARRI 的 **LogC3→Rec.709** 监看 LUT，否则输入曲线和色域都不对。

用目标 BIN 的限幅模型做了离线网格采样，比较理想三线性插值与逐像素计算的误差；未加入机身定点精度、内部重采样或编码量化：

| 网格 | 中性灰阶 RMS / 最大误差 | RGB 测试网格 RMS / 95% / 最大误差 |
|---|---:|---:|
| 17³ | 0.50 / 3.23 码 | 12.73 / 15.48 / 182.19 码 |
| 33³ | 0.22 / 2.95 码 | 6.06 / 3.11 / 126.31 码 |

中性样本为归一化输入 `k/1023`（`k=128…898`）；RGB 样本为每通道 `k/40`（`k=5…34`）的 27,000 个组合，共 81,000 个通道误差。大误差出现在极端色差输入、带负系数的矩阵与黑位夹取交界附近；这个分布不是实拍画面。**33³ 是机内测试的更好起点，但灰阶接近不等于饱和色接近。** 要交付可继续调色的素材，保留原始 V-Log、在浮点后期转换比烘焙 Log 叠 Log 更稳妥。

## 5. 怎样验收实拍结果

1. **同场景对照。** 固定镜头、光照、手动白平衡、曝光时间和光圈；用灰卡对齐曝光，不用跨机型相同 ISO 数字代替实测。记录机型、固件、原生 ISO、DR 设置、编码器和码率。参考机用 S1II 原生 LogC3、DR Boost 关；S1IIE 可作另一原生对照。
2. **比较三路。** 同一目标机保留不烘焙的 10-bit V-Log；单独拍 REAL TIME LUT；把第一份 V-Log 用浮点后期转换，作为同机基准。监看另用 View Assist，避免评估时叠加第二个显示 LUT。
3. **分别核对灰阶、颜色和文件。** 让灰阶从黑位通过 18% 灰到截断，观察亮部平台、暗阶和压缩后的条带；用色卡、肤色和高饱和 LED 检查色偏与负通道处理。在后期侧核对位深、数值范围、矩阵和色彩空间／传递函数标记；若元数据与烘焙输出不符，在调色工程里显式指定。对目标机源素材已剪掉的亮部，不把格式变换当作恢复。

**优先级：** 有原生 LogC3 的机身直接拍原生；S5II／S5IIX／S9 用 **V-Log 原片＋后期转换**；确实要当场交付或做监看时，再为对应机型与记录格式制作 33³ 转换 LUT，并用上述对照确认结果。

[firmware]: https://av.jpn.support.panasonic.com/support/global/cs/dsc/download/index4.html
[sfua]: https://av.jpn.support.panasonic.com/support/global/cs/dsc/download/fts/enhance/gh6_gh7/index.html
[s1ii]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S1M2/html/DC-S1M2_DVQP3227_eng/0190.html
[s1iie]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S1M2ES/html/DC-S1M2ES_DVQP3355_eng/0190.html
[s1rii]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S1RM2/html/DC-S1RM2_DVQP3245_eng/0198.html
[shx1]: https://eu.connect.panasonic.com/gb/en/broadcast-proav/professional-camcorders/au-shx1
[s5ii-lut]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S5M2/html/DC-S5M2_DVQP2839_eng/0071.html
[s5ii-style]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S5M2/html/DC-S5M2_DVQP2839_eng/0178.html
[s5iix-lut]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S5M2X/html/DC-S5M2X_DVQP2992_eng/0072.html
[s5iix-style]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S5M2X/html/DC-S5M2X_DVQP2992_eng/0182.html
[s9-style]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S9/html/DC-S9_DVQP3138_eng/0071.html
[s9-lut]: https://eww.pavc.panasonic.co.jp/dscoi/DC-S9/html/DC-S9_DVQP3138_eng/0074.html
[s5]: https://www.panasonic.com/au/consumer/lumix-cameras-video-cameras/lumix-s-series-full-frame-cameras-learn/article/cinema-quality-video-performance.html
[s5d]: https://www.panasonic.com/uk/consumer/cameras-camcorders/lumix-mirrorless-cameras/lumix-s-full-frame-cameras/dc-s5dn.specs.html
[s1h]: https://help.na.panasonic.com/wp-content/uploads/2023/02/DCS1H_DVQP2021ZA_ENG.pdf
[bs1h]: https://eww.pavc.panasonic.co.jp/dscoi/DC-BS1H/PP_E_GC_GW_GD/DC-BS1H_DVQP2566_eng/chapter07_05.htm
[s1]: https://av.jpn.support.panasonic.com/support/global/cs/dsc/download/ff/dl/s1.html
[s1r]: https://www.panasonic.com/uk/consumer/cameras-camcorders/lumix-mirrorless-cameras/lumix-s-full-frame-cameras/dc-s1rm.specs.html
[l10]: https://help.na.panasonic.com/answers/features-and-specifications-lumix-point-shoot-dc-l10/
[arri-curve]: https://www.arri.com/resource/blob/31918/66f56e6abb6e5b6553929edf9aa7483e/2017-03-alexa-logc-curve-in-vfx-data.pdf
[vlog-spec]: https://pro-av.panasonic.net/en/cinema_camera_varicam_eva/support/pdf/VARICAM_V-Log_V-Gamut.pdf
[arri-lut]: https://www.arri.com/en/learn/camera-systems/technical-downloads
