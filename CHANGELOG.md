# 变更记录 / Changelog

按版本记录。每条写**做了什么**和**为什么**；数字原值在 `cairn/LOG.md`。
下游重新 pin 时读这里：`consumers.yaml` 里登记的条目，数值或键名每变一次，这里就有一行 `` `<引用>` = <值> ``（铁律 4，`tests/test_consumers.py` 守着）。

## 未发布

`reader.py` 没动。

- **d2d_link 为 #83 重新 pin，已在 d2d_link#19 pin 到 `76f321f` 并验收（见下）**：它 vendor 的 `data/ucie.yaml` 变了——`ucie.forwarded_clock` 的 note、quote、section 改了（值与单位没动），新增 `ucie.forwarded_clock_by_rate` 与 `ucie.forwarded_clock_phase_ui`（见下面 #83 一节）。原有条目的值一个没动，它的指纹不该动；它钉在 quote 上的那一段 `32 | 16, 8; 24 | 12, 6; 16 | 8; 12 | 6; 8 | 4; 4 | 2` 原样留着。
- **jcas60 为 #80 重新 pin，已在 jcas60#39 pin 到 `f25d122` 并验收（见下）；fmcw_radar 为 #80 重新 pin，已在 fmcw_radar#69 pin 到 `852c41c` 并验收（见下）**：两者都 vendor 的 `data/radar_targets.yaml` 在它们的 pin（`7340e8e`）之后变了——只在末尾新增 15 条（人体与会动的杂波，见下面 #80 一节），原有 5 条的值都没动（只有 `target_rcs.deep2019_pedestrian_77g` 的 note 末句改为指向新的实测条目），所以 fmcw_radar 按条登记的引用不变、两家的指纹都不该动。fmcw_radar 用不上这些条目，下次 pin 时一起即可。新文件 `data/materials.yaml`（5 条）还没有谁 vendor；jcas60 要读墙的反射就把它加进 vendor 清单。`mmw60_trx`、d2d_link vendor 的文件没动。
- **fmcw_radar 为 #65、#66 重新 pin，已在 fmcw_radar#48 pin 到 `7340e8e` 并验收（见下）；jcas60 也已在 jcas60#18 pin 到 `7340e8e` 并验收（见下）；`mmw60_trx` 需重新 pin（本库 #65、#66），已在 mmw60_trx#96 pin 到 `0189ee4` 并验收（见下）**：三者都 vendor 的 `data/frontend60.yaml` 新增两条 derived（#65：`rx60.rx_moody2023_rapp_p`、`rx60.amp_spasaro2024_rapp_p`）与 16 条 spec（#66，见下；新前缀 `array60`）。原有条目一条没动，指纹不该动。fmcw_radar 要读前一条换掉它的占位 p；jcas60、mmw60_trx 现在不读。
- **fmcw_radar 为 #46 重新 pin，已在 fmcw_radar#46 pin 到 `98b1d1b` 并验收（见下）；jcas60 也已在 jcas60#13 pin 到 `98b1d1b` 并验收（见下）；`mmw60_trx` 需重新 pin（fmcw_radar#46），已在 mmw60_trx#96 pin 到 `0189ee4` 并验收（见下）**：三者都 vendor 的 `data/regulatory.yaml` 新增 `fcc15255.radar_occupied_bandwidth` 与 `fcc2.occupied_bandwidth`，`fcc15255.radar_61_61p5` 的 note 加了一句指向它们。原有条目的值都没动：fmcw_radar 按条登记的 44 个 `fcc15255.*` 引用不变，指纹不该动。jcas60、mmw60_trx 不读这几条。
- **fmcw_radar 为 #59 重新 pin（补记），已一并 pin 到 `98b1d1b` 并验收（见下）**：下一行漏了它。fmcw_radar 也 vendor `data/frontend60.yaml`，#59 在里面新增 3 条 `rx60.*`，原有条目没动，它登记的引用不变、指纹不该动。2026-11-26 在 fmcw_radar#46 的答复里告诉了它，PIN `98b1d1b` 把 #54、#59、#46 的三个文件一并跟上。
- **jcas60 为 #59 重新 pin，已在 jcas60#12 pin 到 `da54721`、jcas60#13 跟到 `98b1d1b` 并验收（见下）；`mmw60_trx` 需重新 pin（#59），已在 mmw60_trx#96 pin 到 `0189ee4` 并验收（见下）**：两者都 vendor 的 `data/ieee80211.yaml` 与 `data/frontend60.yaml` 变了：新增 `edmg.golay_sequences_long` 与 3 条 `rx60.*`；`ieee80211bf.dmg_bistatic_ppdu` 的 `spacing` **改了值**（更正，见下）并加了字段；`dmg.phy_timing` 的 `brpifs_s` **改了值** 2.0e-05 → 4.4e-05（更正，见下）。jcas60 读 `dmg.phy_timing#brpifs_s`（C 行的空口时间与对照表），它的数会动；mmw60_trx 只读这条的 `sbifs_s` 与 `control_preamble_s`，也不读其余几条。
- **jcas60 为 #57 重新 pin，已在 jcas60#5 pin 到 `3a6e190` 并验收（见下）；`mmw60_trx` 需重新 pin（#57），已在 mmw60_trx#96 pin 到 `0189ee4` 并验收（见下）**：两者都 vendor 的 `data/ieee80211.yaml` 变了：`dmg.golay_sequences` 的 128 / 64 长序列**值变了**（更正，见下），32 长的两条移到新键 `dmg.golay_sequences_32`（未核实）；`edmg.trn_field`、`ieee80211bf.dmg_monostatic_ppdu` 多了字段；新增 `ieee80211bf.dmg_bistatic_ppdu`。jcas60 读 `dmg.golay_sequences`，它的波形会动；mmw60_trx 的 Golay 是它自己的构造，不读这条。（**更正**，mmw60_trx 在 #77 指出：后半句写的时候就不对。mmw60_trx 自 `442fabd`（2026-11-25 上午，比本库 #57 合并早）起由 `mmw60.ay.edmg.golay_pair_128` 读这条的 `ga128` / `gb128` / `d_128` / `w_128`，它的 L-CEF 建在上面，所以 #57 的更正让它 L-CEF 的 1152 个码片里 576 个变了（9 段 × 64，SC、OFDM 两种排法都是）。它的链路仿真不发 legacy 部分，指纹不动；它 SC 的训练序列仍是自己的构造。）
- **jcas60 为 #54 重新 pin，已在 jcas60#3 pin 到 `0d17de6` 并验收（见下）**。
- **`mmw60_trx` 需重新 pin（#54 第二部分），已在 mmw60_trx#96 pin 到 `0189ee4` 并验收（见下）；jcas60 已在 jcas60#3 pin 到 `0d17de6`（见下）**：两者都 vendor 的 `data/ieee80211.yaml` 新增 7 条（见下），原有条目一条没动，指纹不该动。fmcw_radar、d2d_link 不 vendor 这个文件。
- **fmcw_radar、jcas60 为 #54 重新 pin，都已完成：jcas60#3 pin 到 `0d17de6`，fmcw_radar#46 pin 到 `98b1d1b`（见下）**：两者都 vendor 的 `data/atmosphere.yaml` 在它们的 pin（`18241cd`、`f9ce3f2`）之后变了：`itu_p676.gamma_o_dry_sea_level` 多了 60.48 GHz 一点（14.993 dB/km），原有 7 点的值不变，所以 fmcw_radar 按条登记的两个引用（60、77.5 GHz）不动，指纹也不该动。mmw60_trx、d2d_link 不涉及。
- **fmcw_radar 为 #50 重新 pin，已在 fmcw_radar#26 pin 到 `18241cd`、#27 接入并验收（见下）**；它新 vendor 了 `data/regulatory.yaml`。
- **`mmw60_trx` 需重新 pin（#50），已在 mmw60_trx#96 pin 到 `0189ee4` 并验收（见下）**：它 vendor 的 `data/regulatory.yaml` 在 `65ff5e4` 之后变了：新增 10 条 `fcc15255.radar_*`，原有 4 条只改了 `fcc15255.eirp_avg_dbm` 的 note（指向新条目），值都没动，所以它的指纹不该动。它用不上这些条目，下次 pin 时一起即可。fmcw_radar 现在不 vendor 这个文件，接入时加上；d2d_link 不涉及。
- **`mmw60_trx` 需重新 pin（#48），已在 mmw60_trx#76 pin 到 `65ff5e4` 并验收（见下）**：`data/ieee80211.yaml` 在 `25b2c5e` 之后变了，只新增 6 条（见下），原有条目一条没动，所以它的指纹不该动。其余 8 个 vendor 文件没变。fmcw_radar、d2d_link 不 vendor 这个文件。
- **`mmw60_trx` 要为 #43 重新 pin，已在 mmw60_trx#67 pin 到 `563cff4` 并验收（见下）**：`data/ieee80211.yaml` 在 `a9af261` 之后变了（#43，见下）。值变了的有三条：`dmg.control_phy` 的 `stf_chips` 5120 → 6400；`dmg.phy_timing` 的 `data_preamble_s` 1.745e-06 → 1.891e-06、`control_preamble_s` 3.564e-06 → 4.291e-06；`edmg.short_ssw` 的各字段位宽（总长仍 48 位），并多了 `itxss_mu_*` 两列。
- fmcw_radar、d2d_link vendor 的文件没动。
- **`mmw60_trx` 要为 ρ = 2 的更正再 pin 一次，已在 mmw60_trx#70 pin 到 `25b2c5e` 并验收（见下）**：`data/ieee80211.yaml` 在 `563cff4` 之后变了，只是 `dmg.data_encoding`：note 改正、新增 `sc_rho2_codeword`、`sc_rho2_pn` 两个字段，原有字段的值不变（见下面"更正"一节）。

### 验收：fmcw_radar 跟上 #80（重新 pin 到 `852c41c`）
- 它没有在本库开 issue，是在自己的 0.2.46（fmcw_radar#69，2026-12-24）里顺带换的：提交 `067005e`（父 `bf04650`），同一个提交里也换了 polar_tx 的 pin。`852c41c` 是本库 #82 合并后的 main，相对它原来的 `7340e8e` 只有 `data/radar_targets.yaml` 变了（#80 末尾多的 15 条）。
- 7 个 vendor 文件（`reader.py` 与六张表）去掉 2 行出处头后与 `852c41c` 逐字节相同，`067005e` 与它 2027-01-01 的 main `bcfbe96` 都核了；之后没有提交再动它的 vendor 目录。
- 指纹（隔离这一次换 pin：`bf04650` 对"`bf04650` + `067005e` 的 vendor 文件"，各在自己的目录里跑自己的 `tools/fingerprint.py`；BLAS 单线程）：3846 个值逐位相同，没有一段录成错误。与它 LOG 里写的"spec_sources `852c41c` 不动数"一致。
- 它的来源表自 `e5e3549` 起没动，按条登记的 69 个引用不变；新增的 15 条它不读。
- `consumers.yaml`：fmcw_radar at `bcfbe96`、pin `852c41c`、issue fmcw_radar#69，文件不变。它 vendor 的文件在 `852c41c` 之后没有再变（#83 只动了 `ucie.yaml`），现在不落后。

### 验收：#83（d2d_link 重新 pin 到 `76f321f`，速率 / 4 的速率档改成按键读）
- d2d_link#19 合并为 `417abd8`（父 `e6e0ae1`；改动在 `836a607`，0.19.5）：换 pin 与改读法在同一个提交里。3 个 vendor 文件（`reader.py`、`data/ucie.yaml`、`legacy_keys/d2d_link.yaml`）去掉 2 行出处头后与 `76f321f` 逐字节相同；它的 `vendor_check --strict` 对着本库报 3 verbatim（另 6 个是别的姊妹库的文件，这里没有克隆，跳过）。
- 指纹（`e6e0ae1` 与 `417abd8` 各在自己的目录里跑自己的 `tools/fingerprint.py`，工具逐字节相同；BLAS 单线程）：4319 个值逐位相同，与它报的一致。不装 scikit-rf 时它的工具跳过 Touchstone 那一段，只录到 4187 个（也逐位相同）；装上后是 4319。
- 它的用法：`spec.forwarded_clock_table()` 用 `ref` 读 `ucie.forwarded_clock_by_rate` 的 `clock_ghz@data_rate_gtps` 与 `quad_clock_ghz@quad_data_rate_gtps`（这里跑出来是 24 / 32 GT/s → 6 / 8 GHz），代码里写死的 `(24, 32)` 删了；`ucie.forwarded_clock_phase_ui` 只有一条测试读 `phase_2_minus_phase_1_ui`。都是只查找，不按条登记。`phase_*_deg`、`deskew` 它没有读。
- `consumers.yaml`：d2d_link at `417abd8`、pin `76f321f`、issue d2d_link#19，文件不变。本库关 #83。

### #83（d2d_link）：前向时钟的 Phase-1 / Phase-2 是两根时钟线各自的相位（改 1 条的文字，新增 1 spec + 1 derived）
- **起因**：`ucie.forwarded_clock` 的 note 原来写"速率 / 4 的一档（6 / 8 GHz，4 路交织，相位 45° / 135°）"，没说是谁的相位。d2d_link 0.15.0–0.18.8 把它读成一根时钟上的两个采样相位，把速率 / 4 建成一根时钟、在沿之间内插，读出一个不存在的改善（x1 残余 365.5 → 334.2 fs、眼宽 0.783 → 0.798 UI）；0.19.0 按原图改成正交的两根线后报回。
- **重读原文**（Hot Chips 2023 教程，2026-12-30）：slide 57 的表有 Phase -1、Phase-2、De-skew 三列，原 quote 只摘了前两列；同页框图里 TXCK 到 RXCK 之间是两根线，分别标 Phase-1、Phase-2，RXCK 之后才是 Phase Gen 与 2/4 Phases；slide 58 的时序图把两根画成两条波形，名为 Quad Clock Phase -1 / Phase - 2（这两个名字在 PDF 的文字层里）。d2d_link 的读法成立。
- **`ucie.forwarded_clock`**（值、单位、标签不变）：note 写明是两根线的相位——速率 / 2 时 90° / 270°（互补），速率 / 4 时 45° / 135°（正交）——以及原文没写的三件（角度相对谁、速率 / 4 时每一相是否差分、slide 57 与 58 没有互相指明）；quote 补上整张表与框图上的标注；section 加 slide 58。
- **新增 `ucie.forwarded_clock_by_rate`**（spec）：那张表按速率读。`clock_ghz` 六个速率都有（2 / 4 / 6 / 8 / 12 / 16 GHz），`quad_clock_ghz` 只在 `quad_data_rate_gtps` = 24 / 32（6 / 8 GHz）；`deskew` 在 4 / 8 GT/s 是 Optional，12 GT/s 起 Required。d2d_link 写在代码里的 `(24, 32)` 可以改成按键读。
- **新增 `ucie.forwarded_clock_phase_ui`**（derived）：角度按时钟周期折成 UI。两档的周期是 2 UI 与 4 UI，Phase-1 都是 0.5 UI、Phase-2 都是 1.5 UI，两根线相隔 1 UI；所以速率 / 4 时每个 UI 仍有一个沿，不需要在沿之间内插。
- **没有建条目的**：发端 `PI + DCC` 校正后剩多少、收端 `Phase Gen` 直接用四个沿还是再生成，原文只有框图上的方块，没有数。slide 58 还有时钟 postamble 16 UI / 32 UI 与门控的 8 UI 边界，没有人要，没建。
- 条目 227 → 229（spec 203 / derived 24 / survey 2）。

### 验收：#80（jcas60 重新 pin 到 `f25d122`，vendor 清单加上 `data/materials.yaml`）
- jcas60#39 压缩为 `34efaaf`（父 `82bb902`）只换 pin（同一个提交里它也把 fmcw_radar 的 pin 换到 `8ab2283`）。7 个 vendor 文件（`reader.py` 与六张表）去掉出处头后与 `f25d122` 逐字节相同；它的 main `75465e7`（jcas60#44）上仍相同。它的 `vendor_check --strict`：22 个文件全 verbatim；`tests/test_vendor.py` 9 个测试通过。
- 指纹（`82bb902` 与 `34efaaf` 各在自己的目录里跑自己的 `tools/fingerprint.py`，工具逐字节相同；BLAS 单线程）：6045 个值里 6044 个逐位相同，动的只有 `table.text`——示例 00 末尾印着 fmcw_radar 的 pin 的那一行，与本库的条目无关。它回报里写的总数是 5480，那是它里程碑 2 之前的个数，实际录到 6045；结论相同。
- 它 vendor 的六张表共 142 条（spec 126 / derived 15 / survey 1），本库用自己的读取器数过，相同。它自己复算了四条 derived（108 个反射损耗差 ≤ 0.005 dB；三段占比；吊扇转速；风吹植被的 rms）。
- 它的用法（按键读，不按条登记；写在它的里程碑 2 第 2–4 步，jcas60#40–#42）：20 条里读了 13 条——`target_rcs.human_parts_abadpour2023_77g` 与它的占比、`human_gait.seifert2020_limb_velocity_24g`、`target_rcs.human_tr38901`、`target_rcs.human_jrc2013_24_77g`（后两条只进灵敏度行，总 RCS 它的用户定了保持 −10 dBsm）；`itu_p2040.*` 三条与 `tgad_cm.reflection_loss`；`clutter.*` 四条。本库在答复里给的墙的等效 RCS 算式（π·R²·|Γ|²）它记成了本地的 assumed。
- `consumers.yaml`：jcas60 at `34efaaf`、pin `f25d122`、issue jcas60#39、文件加 `data/materials.yaml`。它验收后关了 #80。fmcw_radar 仍在 `7340e8e`，上面那一行的"`fmcw_radar` 需重新 pin（#80）"留着。

### #80（jcas60）：场景的数——墙的反射、人体作为分布目标、会动的杂波（新增 20 条：15 spec + 5 derived）
- **新文件 `data/materials.yaml`**（5 条）。`itu_p2040.material_properties`：ITU-R P.2040-4（09/2025）Table 3 里 13 种材料的 a、b、c、d 与反射系数公式；`itu_p2040.permittivity_60ghz`、`itu_p2040.reflection_loss_60ghz`（derived）：60 GHz 的复介电常数与半无限介质的菲涅耳反射，法向入射混凝土 −8.12 dB、石膏板 −12.17 dB、木 −15.32 dB、玻璃 −7.31 dB（砖的拟合只到 40 GHz，是外推）。`tgad_cm.reflection_loss`：TGad 信道模型（IEEE 802.11-09/0334r8）的 60 GHz 实测统计，一次反射均值 −10 dB、均方根 4 dB，二次 −16 / 5 dB；`tgad_cm.material_reflection_ntu2009`：五种板材 10°–80° 的反射损耗实测（09/0995r1）。
- **人体整体 RCS**（`data/radar_targets.yaml`）。`target_rcs.human_jrc2013_24_77g`：JRC 实测两名成年人，76–81 GHz 的频率 / 方位平均 −3.5 到 −6.9 dBsm；`target_rcs.human_tr38901`：3GPP TR 38.901 Rel-19（ETSI V19.5.0）的人体 RCS 模型，均值 −1.37 dBsm、对数正态 3.94 dB，覆盖 0.5–100 GHz；`target_rcs.human_zhang2025_10_36g`（10–36 GHz 暗室单站，近似各向同性，起伏 2.13 dB）；`target_rcs.human_nist2026_28g`（28 GHz 双站的散射点统计与 8 dB 起伏）。
- **人体分部位**。`target_rcs.human_parts_abadpour2023_77g`：KIT 在 76–81 GHz 实测的头 / 躯干 / 腿 RCS（五人加一个假人），躯干最强、腿低 0–4.2 dB、头低 5.5–11.5 dB；`target_rcs.human_parts_share_abadpour2023_77g`（derived）：三段的占比，五人里躯干 45–62 %、腿 23–47 %、头 5–15 %；`target_rcs.human_scattering_centres_abadpour2023_77g`：带坐标的前四个散射中心；`target_rcs.human_tgbf_cm`：TGbf 信道模型怎样摆人（17 个关节各一个点，每点"假定 8dB"）。
- **步态速度**。`human_gait.seifert2020_limb_velocity_24g`：跑步机上 19 人，肢体相对躯干的径向速度峰值——步速 1.1 m/s 时脚 2.63、踝 2.14、膝 1.26 m/s；`human_gait.abdulatif2017_foot_velocity`：地面行走脚趾相对地面 4.5 m/s；`human_gait.deep2019_range_doppler_77g`：77 GHz 实测，四肢使回波在距离上围绕躯干铺开约 1.5 m，微多普勒到 5 m/s。
- **会动的杂波**。`clutter.ceiling_fan_tip_speed_doe`：美国能源部法规（10 CFR 430 附录 U）里家用吊扇的叶尖速度上限 12.2 / 16.3 m/s；`clutter.ceiling_fan_rpm_at_tip_limit`（derived）：52 in 吊扇在上限时 176 / 235 RPM；`clutter.windblown_icm` 与 `clutter.windblown_velocity_rms`（derived）：Billingsley 的风吹植被多普勒谱（经 MDPI 论文转述），风速 1 m/s 时速度均方根约 0.11 m/s。
- **没有查到的**（写进 ROADMAP 的 jcas60 一节）：手臂单列的 RCS 与速度、躯干速度的起伏、57–71 GHz 的人体实测、起伏对到 Swerling 哪一类；粗糙墙面的散射损耗、静止反射体相对人体的电平；吊扇叶片的 RCS 与叶片数、窗帘与室内植物的任何实测。
- 新前缀 `itu_p2040`、`tgad_cm`、`human_gait`、`clutter`；`tests/test_iron_rules.py` 的 `FILE_PREFIXES` 与 `RECOMPUTE`（5 条 derived 都只用共享条目复算）、`keys.lock`、AGENTS.md 同步。条目 207 → 227（spec 187 → 202，derived 18 → 23，survey 2）。

### 验收：#77（mmw60_trx 重新 pin 到 `0189ee4`）
- mmw60_trx#96 压缩合并为 `cf2cf0a`（父 `c8f587e`），除了换 pin，只动了出处头、基线 JSON、CI、测试（含一条钉住 D / W 的新测试）与它自己的文档；它在本库开 #77 回报。合并提交的树与本库预核的 PR 头 `4b3b41b` 相同。
- 9 个文件去掉出处头后与 `0189ee4` 逐字节相同；它的 `vendor_check --strict` 报这 9 个 verbatim（另 109 个 wifitrx 文件因这里没有克隆而跳过）。表的条数：ieee80211 58 → 68、frontend60 7 → 28、regulatory 4 → 16。
- 指纹（`c8f587e` 对 `4b3b41b`，各用自己的 `tools/fingerprint.py`，两份逐字节相同，BLAS 单线程）：122 个值逐位相同，另 1 个 numba 项两边都报错。
- 动了它波形的只有 #57 的 Golay 更正：L-CEF 1152 码片里 576 个变了，链路仿真不发 legacy 部分，所以指纹不动（见 #57 那行的更正）。它 32 长的一对改读 `dmg.golay_sequences_32`；`brpifs_s` 的更正它不读。
- `consumers.yaml`：mmw60_trx at `cf2cf0a`、pin `0189ee4`、issue mmw60_trx#96，文件仍是那 9 个。上面 #50、#54 第二部分、#57、#59、fmcw_radar#46、#65 / #66 的"需重新 pin"都已标上。
- `dmg.golay_sequences` 的 note 里那个数（前 16 → 前 17）没改，等下次 `ieee80211.yaml` 因别的事改动（ROADMAP）。

### 登记：#75（fmcw_radar 的噪声系数可按接收增益读图，pin 不变）
- fmcw_radar#51（0.2.38，rebase 合并；jcas60 在 fmcw_radar#50 要的 36 dB 增益档）加了开关 `frontend.nf_from: table | figure`：`figure` 时 NF 取 `rx60.radar_iwr6843_fig7_2` 图上配置那一档的读数，只取图上 30 / 36 / 40 / 44 / 48 dB 五点，别的增益载入配置时拒绝，不插值。默认仍是 `table`，读 `rx60.radar_iwr6843#nf_db` 的 12 dB。
- 复核：引用落在 `3620703`，at 取它合并后的 `e5e3549`（来源表逐字节相同，sha256 与它报的一致）；它的 pin 仍是 `7340e8e`，vendor 目录自 `317beae` 起没动，本库 `src/` 自 `7340e8e` 起没动，所以不涉及重新 pin、没有录指纹。69 条引用的值都等于 `ref()`；写法照已登记的 `p1db_inband_dbm@gain_db=40`（同一张图，`field` + `select`）。
- 新登记 5 个引用（fmcw_radar 共 69 个）：
  - `rx60.radar_iwr6843_fig7_2#nf_db@gain_db=30` = 15.6
  - `rx60.radar_iwr6843_fig7_2#nf_db@gain_db=36` = 12.2
  - `rx60.radar_iwr6843_fig7_2#nf_db@gain_db=40` = 11.0
  - `rx60.radar_iwr6843_fig7_2#nf_db@gain_db=44` = 10.5
  - `rx60.radar_iwr6843_fig7_2#nf_db@gain_db=48` = 10.3
- `consumers.yaml`：fmcw_radar at `e5e3549`、pin `7340e8e`、issue fmcw_radar#51。fixture 换成 `fmcw_radar.sources.e5e3549.yaml`（删去 `802495c` 那份）。
- 图上 40 dB 增益处 11.0 dB、最高增益 10.3 dB，表里的典型值写 12 dB，原文没有解释；本库条目的 note 早已写了这一点，它的条目 note 也照写，没有替原文下结论。

### 登记：#73（fmcw_radar 的 60 GHz 收发天线增益改读单元值，pin 不变）
- fmcw_radar#49（rebase 合并）把 `60g_sensing.tx_gain_dbi` / `rx_gain_dbi` 从占位 10 dBi 换成 `antenna60.bgt60atr24aip_aip` 的单个收 / 发天线 typ 3.5 dBi（λ/2 阵里一个单元；与 jcas60 取的 `bgt60tr13c_aip` typ 同值，它取这一条是因为它的引用只能按"键 + 字段"取标量）。
- 复核：引用落在 `e4068bf`，at 取 `802495c`（只多记了 issue 号，来源表逐字节相同，sha256 与它报的一致）；它的 pin 仍是 `7340e8e`，vendor 目录自 `317beae` 起没动，本库 `src/` 自 `7340e8e` 起没动，所以不涉及重新 pin、没有录指纹。64 条引用的值都等于 `ref()`。
- 新登记 2 个引用（fmcw_radar 共 64 个）：
  - `antenna60.bgt60atr24aip_aip#gain_tx_dbi_typ` = 3.5
  - `antenna60.bgt60atr24aip_aip#gain_rx_dbi_typ` = 3.5
- `consumers.yaml`：fmcw_radar at `802495c`、pin `7340e8e`、issue fmcw_radar#49。fixture 换成 `fmcw_radar.sources.802495c.yaml`（删去 `317beae` 那份）。
- 它指出 `antenna60.bgt60tr13c_aip` 的半功率宽度（RX E 65° / H 35°）按 41253 / (θE·θH) 估方向性约 12.6 dBi（TX 12.0），远高于同表单天线 3.5 dBi 与 λ/2 格子口径上限 4.97 dBi；原文没有解释。值不改，note 待下次 `frontend60.yaml` 改动时补一句（ROADMAP）。

### 验收：#66（jcas60 重新 pin 到 `7340e8e`，用上阵列单元、耦合与失配）
- jcas60#18 压缩为 `9c325bf`（父 `fd930ef`）只换 pin；jcas60#19（`7761d19`）用上。6 个 vendor 文件去掉出处头后与 `7340e8e` 逐字节相同，用上那一步没有再动 vendor 目录。`vendor_check --strict`：21 个文件全 verbatim；另报的 7 个过时 pin 都是 fmcw_radar / mmw60_trx 的文件，来自这里的旧本地克隆。
- 指纹（三处各用自己的 `tools/fingerprint.py`，工具逐字节相同；BLAS 单线程）：`fd930ef` → `9c325bf`（只换 pin）2954 个值逐位相同；`9c325bf` → `7761d19`（用上）值从 2954 增到 3272，725 个不同：示例 02 的 `arrays` 403 个、示例 03 的 `rxarray` 321 个，另 1 个是对照表的文本哈希（它自己的 assumed 表多列了两条，表里的数没动）。
- 它的用法（都写在它的 assumed 表里，按键读）：单元增益基线取 `antenna60.bgt60tr13c_aip` 的 typ 3.5 dBi（min / max 与 `antenna60.li2021_pcb5x5_center_element` 的 5.0 dBi 作灵敏度行），32 个单元才到通信限值（原 10 dBi 时 8 个）；`antenna60.li2021_onchip9x9_scan` 核它的 cos 单元方向图（60° 处 6.02 dB 落在 E 7.9 / H 5.8 之间）；三个 `tx_rx_isolation_db_typ` 作对照行；`array60.awr2243_mismatch` 与 `array60.chauhan2021_rx_channel` 当 rms 失配（它的 note 写明前者是 77 GHz 的变化量、后者是单通道误差且相位是最大值）。Adela 的两条与互耦没有用上（没有相位）。
- `consumers.yaml`：jcas60 at `7761d19`、pin `7340e8e`、issue jcas60#18。它验收后关了 #66。

### 验收：#65（fmcw_radar 重新 pin 到 `7340e8e`，接收机压缩膝部换成有出处的数）
- fmcw_radar#48 合并：重新 pin 是它 main 上的单独提交 `6ebbb90`（父 `074e150`），接入是 `317beae`（0.2.36）；两者与 PR 分支上本库先核过的 `356717e`、`59252b7` 文件树相同。7 个 vendor 文件去掉出处头后与 `7340e8e` 逐字节相同；`vendor_check --strict` 本库 7 个文件全 verbatim（26 个 polar_tx 文件因这里没有克隆而跳过）。
- 指纹（三处各用自己的 `tools/fingerprint.py`，工具逐字节相同；BLAS 单线程）：`074e150` → `6ebbb90`（只换 pin）2647 个值逐位相同；`6ebbb90` → `317beae`（接入）169 个变，全在四个开着泄漏的用例里（`radar_60g_mimo` 56、`radar_60g_sensing_leakage` 37、合成的 `leakage_hpf` 38、`leakage_hpf_blanked` 38），与它报的一致。
- 它取了 `p_free_gain`（1.618），不是主值 1.544：理由是主值的口径把已压缩 0.139 dB 的最小输入点当零基准，放开小信号增益后残差 0.143 → 0.085 dB，也与 jcas60 同一个数。它的测试用自己的限幅函数复算残差，与本库 `residual_*_free_gain_db` 一致到 0.002 dB（测试时读 vendor 副本，不抄进表，不逐条登记）。
- 新登记 1 个引用（原来是占位、没有引用；fmcw_radar 共 62 个）：
  - `rx60.rx_moody2023_rapp_p#p_free_gain` = 1.618
- `consumers.yaml`：fmcw_radar at `317beae`、pin `7340e8e`、issue fmcw_radar#48。fixture 换成 `fmcw_radar.sources.317beae.yaml`（删去 `074e150` 那份）。

### #66（jcas60）：60 GHz 封装内天线（阵列里的单元）、天线级耦合、移相器与通道失配
- 公开材料（Infineon / TI 数据手册、应用笔记与勘误，arXiv 论文）里查到的，建 11 条 spec，每段引文由生成脚本逐字核对：
  - 单元：`antenna60.bgt60tr13c_aip`（单个收 / 发天线 2.0 / 3.5 / 5.0 dBi，半功率宽度 RX E 50 / 65 / 80°、H 20 / 35 / 50°，接收间距 2.5 mm = λ/2）、`antenna60.bgt60atr24aip_aip`（3.5 dBi typ，视场 108° / 115°）、`antenna60.bgt60cutr13aip_aip`（3.0 dBi typ，间距 2.35 mm）、`antenna60.bgt60ltr11aip_aip`（单天线 6 dBi，−6 dB 宽 ±50° / ±70°）、`antenna60.iwr6843aop_evm`（~5 dBi，视场 ±60° 为双程 6 dB 宽）。
  - 耦合（只有幅度）：天线级收发隔离 BGT60ATR24AIP 与 BGT60CUTR13AIP 各 typ 25 dB（后者的 product brief 写 30 dB）、BGT60LTR11AIP 35 dB @ 61.25 GHz；芯片通道级 40 dB；`isolation.iwr6843aop_tx_coupling_nf`：三路发射全功率时 Rx2 / Rx4 噪声系数恶化约 2.7 dB（TI 勘误 ANA#31）。
  - 移相器与失配：`array60.iwr6243_phase_shifter`（5.625° × 64，精度 −11.25 至 +16.875°）、`array60.bgt60cutr13aip_phase_shifter`（4.5°，0–42 档，BPSK 相位误差 ≤ 6°）、`array60.chauhan2021_rx_channel`（单通道 rms 幅度误差 < 0.4 dB、相位误差 < 6°）、`array60.iwr6843aop_aoa_mismatch`（只在视轴校准时测角误差 ~8°，ANA#30）、`array60.awr2243_mismatch`（**76–81 GHz**：通道间失配随温度变化 ±0.5 dB / ±3°，校准后移相器 INL 约 ±2°）。
- 没有查到：逐单元的耦合 S_ij（幅度与相位）、相邻单元互耦随间距的变化、耦合的群时延；整阵扫到 ±45° / ±60° 的实测扫描损失；45° / 60° 处单元增益的文字值（TI、Infineon 只有图）；57–71 GHz 器件通道之间的增益 / 相位失配（校准前后都没有）。
- 读不到（PR #68 时）：Adela 的博士论文（TU/e 2019，pure.tue.nl）当时下载被拒；par.nsf.gov、IET（Wiley）、PMC 上的候选当时未试。
- **补充（用户 2026-12-01 同意下载）**：Adela 的博士论文（TU/e 2019，开放获取，第 3、4 章即两篇 IEEE TAP 论文原文）建了 2 条：
  - `isolation.adela2019_onchip_tx_rx`：60 GHz 单芯片雷达片上天线（两个接收相距 λ/2）的**逐个接收单元实测收发耦合**，从 Fig. 3.22 读图（±0.5 dB）：TX→RX1 57.5–60 GHz 约 −21 到 −22 dB，TX→RX2 58–59 GHz −17.0 到 −17.6 dB，两单元差约 4 dB；原文 61–64 GHz 大于 30 dB、最差约 17 dB。只有幅度。
  - `isolation.adela2019_patch_coupling_vs_spacing`：两个并排贴片 60 GHz **仿真**互耦随间距，Fig. 4.3 读图（±0.5 dB）：λ/2 处 E 面 −18.0、H 面 −21.0 dB，2 λ0 处 −22.8 / −40.1 dB；原文写 0.3–3.2 λ0，图画到 4.2 λ0，按图记。
  - par.nsf.gov 的 5 篇：3 篇（10274956、10274958、10295748）是带 IEEE Xplore 水印的出版版本，按本库对 Xplore PDF 的规矩当时没有用（用户 2026-12-02 同意使用，见下）；另 2 篇（10060050 期刊接受稿、10498849）没有水印，但不对题，未建条目。IET（Wiley）站点 403；PMC 返回人机验证页：都没有读到。
- **补充（用户 2026-12-02 同意使用 Xplore 版本）**：Li et al., IEEE AWPL 20(4), 2021 两篇建 3 条：
  - `antenna60.li2021_pcb5x5_center_element`：5×5 PCB 贴片阵（间距 0.6 λ0）的**中心单元在阵列里**的实测视轴增益约 5.0 dBi（Fig. 11 读图，仿真方向性 5.45 dBi）；整阵 18.5 dBi，仿真扫描 ±40° / ±45°。
  - `isolation.li2021_pcb5x5_coupling`：同一阵中心单元与周围 8 个单元的仿真 |S1n|（60 GHz，Fig. 5(b) 读图）：同列 −19.1 / −20.2 dB，同行 −35.5 / −37.8 dB，对角 −29.0 … −37.2 dB；原文没有标 E 面方向，没有相位。
  - `antenna60.li2021_onchip9x9_scan`：9×9 片上阵（间距 0.55 λ0）整阵扫描的仿真峰值（Fig. 5 读图）：E 面 0 / 40 / 60° 为 24.0 / 21.2 / 16.1 dBi，H 面 23.7 / 22.4 / 17.9 dBi，60° 时比 cos θ 包络多掉 3–5 dB；实测只有视轴 23.3 dBi。
  - 10295748（4×4 SiP 阵，只有仿真）没有取。
- 新前缀 `array60`（`frontend60.yaml`）。共享表 191 → 202 条（spec 171 → 182）；测试 209 个（207 通过，2 跳过）。论文补充后 202 → 204 条（spec 184），测试 210 个（208 通过，2 跳过）；Li 2021 补充后 204 → 207 条（spec 187），测试 211 个（209 通过，2 跳过）。

### #65（fmcw_radar）：两条实测压缩曲线的 Rapp 膝部 p
- 新增 `rx60.rx_moody2023_rapp_p`、`rx60.amp_spasaro2024_rapp_p`（derived）。形式是幅度 Rapp F(A) = A / (1 + (A/A_sat)^(2p))^(1/(2p))，与 `tgad_em.pa_model_shape`、fmcw_radar 的 `link/compression.py` 同一个 p；全部读图点对增益下降做最小二乘，1 dB 点钉在原文的 IP1dB。
- 主值按 fmcw_radar 指定的口径（小信号增益取最小输入那一点）：Moody 2023 p = 1.544（残差 rms 0.143 / 最大 0.225 dB，11 点），Spasaro 2024 p = 0.904（0.032 / 0.048 dB，16 点）。另一组小信号增益一起拟合（jcas60 在 #59 用的口径）：1.618（0.085 / 0.199 dB，G0 25.621 dB）与 0.898（0.005 / 0.011 dB，G0 9.952 dB）。两组都由 `RECOMPUTE` 用纯 Python 复算（黄金分割搜 p），把 p 改 0.01 测试即红。
- 读法（fmcw 问的三处）：Moody 的 Fig. 7(b) 纵轴是 "SSB Conversion Gain (dB)"、横轴 "Input RF power (dBm)"，整条接收机 RF 探针输入、基带输出；作者的报告 OSTI 2004750 第 18 页 "IP1dB limited by mixer GM-cell of -21.5dBm IP1dB"。压缩测量时的中频、是否单音：原文没有（Fig. 6 的增益扫频用 1 GHz 中频）。AM/PM：Moody 原文与报告都没有。BGT60TR13C 的 P1dB 在 Table 55 "RF FE Specifications … measured at die PAD interface"，条件栏空着；测试信号、增益档、中频在高通截止之上还是之下：原文没有。
- 共享表 189 → 191 条（derived 16 → 18）；测试 207 个（205 通过，2 跳过）。

### 验收：#59（jcas60 重新 pin 到 `da54721`，再跟到 `98b1d1b`）
- jcas60#12 压缩合并为 `348c536`：分支上 `fd35a2b` 写预期，`2879073` 只换 pin 到 `da54721`，`6020559` 用上（压缩提交与 `6020559` 内容相同）。jcas60#13 压缩合并为 `f7fece6`（父 `348c536`），只换 pin 到 `98b1d1b`（与分支 `89bc906` 内容相同）。
- vendor 文件：`2879073` 与 `f7fece6` 的 6 个文件去掉出处头后，分别与 `da54721`、`98b1d1b` 逐字节相同。`f7fece6` 上跑它的 `vendor_check --strict`：21 个文件全 verbatim；另报 7 个过时的 pin，都是 fmcw_radar 与 mmw60_trx 的文件，来自这里两个旧克隆的 HEAD（11-13 的 `ffc703e`、`b16b6a0`），与本库无关。
- 指纹（四处各用自己的 `tools/fingerprint.py`，四份工具逐字节相同；BLAS 单线程）：#12 只换 pin 的一步 `fd35a2b` → `2879073`，2332 个值里只有 `table.text` 一个哈希变，表文本的差别就是对照表的 `dmg.phy_timing#brpifs_s` 2e-05 → 4.4e-05 与 C 行那句 "no BRPIFS (20 us)" → "(44 us)"，与它报的一致；#13 `348c536` → `f7fece6`，2529 个值全同，两个文件逐字节相同。
- 它的用法：`brpifs_s` 只进了一句说明与引用清单，没有哪行的数靠它；压缩曲线用全部点拟合 Rapp，p = 0.898 / 1.618（本库单点 0.86 / 1.48），ay 单站压缩判据 43.24 → 35.45 / 41.93 dB（表里 p 仍用占位 2，留给用户定）；TRN_BL = 256 干净区 10.90 → 21.80 m；C 行建成一帧一次交换，空口 4.51 → 5.67 %。L-STF 那一条定为做不了。
- `consumers.yaml`：jcas60 at `f7fece6`、pin `98b1d1b`、issue jcas60#13。它在 #59 里验收后关了 #59。

### 验收：fmcw_radar#46（fmcw_radar 重新 pin 到 `98b1d1b`，接入占用带宽）
- 重新 pin 是它 main 上的单独提交 `019520a`（父 `d1c48bd`），接入是 `074e150`。7 个 vendor 文件去掉出处头后与 `98b1d1b` 逐字节相同；`019520a` 到 `074e150` 之间 vendor 目录没动。本地跑它的 `vendor_check --strict`：本库的 7 个文件全部 verbatim，没有过时的 pin；另有 26 个 polar_tx 的文件因为这里没有 polar_tx 的克隆而跳过（与本库无关；它在自己的环境里报 37 verbatim、0 skipped）。
- 指纹：`d1c48bd`、`019520a`、`074e150` 三处各用自己的 `tools/fingerprint.py`（三份工具逐字节相同），各 2647 个值，三个文件逐字节相同。每个目录确实读自己的 vendor 副本：它的 vendor 表 37 → 42 条（`regulatory` +2、`frontend60` +3）。
- 它判档仍按指令扫频，实测的 99 % 占用频段只进报告（默认配置 58.020–61.980 GHz，3.9596 GHz，指令边内 20.2 MHz）。
- 新登记 3 个引用（fmcw_radar 共 61 个，其中 `fcc15255.*` 46 个）；后两个是文字值，它的表按原样逐字核对：
  - `fcc2.occupied_bandwidth#power_outside_each_limit_pct` = 0.5
  - `fcc15255.radar_occupied_bandwidth#quantity` = occupied bandwidth (47 CFR 2.1049)
  - `fcc15255.radar_occupied_bandwidth#codified` = only the sweep condition (15.255(i)(2); 15.31(c) excepts 15.255); the occupied-bandwidth sentence is in R&O para. 62, not in the rule text
- `consumers.yaml`：fmcw_radar at `074e150`、pin `98b1d1b`、issue fmcw_radar#46。fixture 换成 `fmcw_radar.sources.074e150.yaml`（删去 `5ffbafd` 那份）。

### fmcw_radar#46：占用带宽（§2.1049）与 FCC 23-35 第 62 段
- 新增 `fcc2.occupied_bandwidth`（spec）：`power_outside_each_limit_pct` = 0.5。§2.202(a) 与 §2.1049 是同一句："the mean powers radiated are each equal to 0.5 percent of the total mean power radiated by a given emission"。quote 带 §2.1049 的 (h)、(i)（测试信号）与 §2.1041（Part 15 设备的测量方法由该设备的条文规定）。新前缀 `fcc2`（47 CFR 第 2 部分），登记在 `regulatory.yaml`。
- 新增 `fcc15255.radar_occupied_bandwidth`（spec，值是文字）：第 62 段要求在合规测量里实测占用带宽，口径 §2.1049，依据 §15.201(b)（脚注 167）；quote 含第 61 段 Valeo 的意见（含 chirp 的过冲与回扫）、脚注 163、第 22 段、§15.255(c)(2)(v)、(f)、(i)(2) 与 §15.31(c)。`codified`：写进条文的只有"扫频开着测"（§15.255(i)(2)），占用带宽这一句附录 B 与现行 §15.255 都没有，只在 R&O 正文里。
- fmcw 问的四处读法写在后者的 note：判档用什么带宽、(f) 的带宽口径、占用带宽用什么检波与平均、是否只在发射期间测——原文都没有；R&O 第 22、9 段讲 61.0–61.5 GHz 档时用 occupied bandwidth，但没有引 §2.1049；§15.255 自己定义的带宽只有 (c)(3) 脉冲雷达的 −10 dB 与 (e)(2) 非雷达设备的 −6 dB 两种。§15.31(a)(3) 指定的 ANSI C63.10-2020 不公开，没读。
- `fcc15255.radar_61_61p5` 的 note 加一句指向这两条，值不变。
- 共享表 187 → 189 条（spec 169 → 171）；测试 200 个（198 通过，2 跳过）。

### #59（jcas60）：接收机压缩曲线、长 256 / 512 的 Golay 对、BRP 帧；更正双站 PPDU 的间隔
- **接收机压缩**（公开论文与数据手册，与标准无关）：新增 `rx60.amp_spasaro2024_compression`（arXiv:2406.12115，22 nm FDSOI 57.25 GHz 放大器，文中 IP1dB −21.8 dBm；Fig. 5(b) 读图 16 点，±0.02 dB）、`rx60.rx_moody2023_compression`（Sandia OSTI 3022982，45 nm RF SOI 60–75 GHz 接收机在 67 GHz，文中 IP1dB −21.5 dBm、OP1dB 3 dBm；Fig. 7(b) 读图 11 点，±0.1 dB）、`rx60.radar_bgt60tr13c`（英飞凌数据手册 V2.4.9 Table 55：RX P1dB min −10 / typ −5 dBm，TX→RX 隔离 typ 50 dB，不含封装）。两条曲线在 P1dB 以上 3 dB 处压缩约 1.7 / 2.2 dB。AM/PM、对 60 GHz 接收机拟合 Rapp 的论文、同时给 P1dB 与 IIP3 的 60 GHz 晶体管接收链：没有查到。
- **长 Golay 对**：新增 `edmg.golay_sequences_long`（第 1 流的 Ga / Gb 256、512）。TGay SFD 6.10.2 与 17/0430r0（#189）给 D_K；W_K 256 = [−1 −1 −1 −1 +1 −1 −1 +1]、512 = [−1 −1 −1 −1 +1 −1 −1 +1 +1]。递推倒序后逐位等于 SFD Table 41–44 的 i = 1 表；在给定 D 下穷举全部 W，只有这一组能生成这些表。
- **更正 `ieee80211bf.dmg_bistatic_ppdu`**：#57 时 `spacing` 只写 "BRPIFS"；22/0327r1 写明同一方连发的 BRP 帧之间隔 SIFS，响应方在 BRPIFS（上限，下限 SIFS）内回。`spacing` 改写，新增 `same_sta_spacing` = SIFS、`reply_spacing` = BRPIFS；"Bistatic Instance Request / Response" 按 LB272（23/0896r3）改称 DMG Sensing Request / Response。
- **BRP 帧的补充**（`ieee80211bf.dmg_bistatic_ppdu` 新字段）：`frame_type`（Action No Ack，22/1495r6）、`body_octets`（BRP Request 4、DMG Beam Refinement 元素 9、EDMG BRP Request 元素 12、BRP Sensing 元素 8；后两个公开文件里本库没核到原句，用户对照标准确认）、`min_data_sc_blocks` = 18（TGad 10/1291r2 CID 1097）、`edmg_min_data_sc_blocks`（TGay 18/0400r0，#408）、`first_brp_mcs` = 0（0433r2 9.6.0f）、`reply_per_exchange`。MAC 头字节数、整帧长度、其后 BRP 包的 MCS：公开材料里没有。
- **更正 `dmg.phy_timing` 的 BRPIFS**：20 µs → 44 µs。#33 时取自 0433r2 Table 90（aBRPIFS 20usec）；公开材料另有两处写 44 µs：TGad SB001 对 D5.0 的意见 CID 6297（12/0020r19："no later than a BRPIFS (44 us) after the request frame"）与 TGay 17/0418r1（"SIFS=3 us; BRPIFS=44 us"）。从 20 改到 44 的文件公开材料里没有。用户 2026-11-26 对照标准确认 44 µs。quote 去掉 Table 90 的 BRPIFS 一格，加上这两句。#33、#43 时用户核对 `phy_timing` 两次都没指出这一格。
- **没有查到**：L-STF 的 17 段各是什么（公开材料只有"15 改 17 段"，TGad 10/1291r2 CID 508）。jcas60 的取材限制是不请用户提供标准原文，所以在 #59 答"没有查到"。
- 用户 2026-11-26 对照 IEEE 802.11bf 与 802.11-2024 核对 Golay 256 / 512 与 BRP 的各行，一致；`dmg.phy_timing` 复核时先回"一致"，单问 BRPIFS 时确认是 44 µs（见上）。
- 共享表 183 → 187 条（spec 165 → 169）；测试 199 个（197 通过，2 跳过）。

### 验收：#57（jcas60 重新 pin 到 `3a6e190`）
- jcas60 在 jcas60#5 合并 `f54dc21`（父 `d16b6b1`）；重新 pin 是它分支上单独的提交 `ab7a81e`（父 `5739fba`），只改 vendor 文件、测试与示例的期望输出。6 个文件去掉出处头后与 `3a6e190` 逐字节相同；本地跑它的 `vendor_check --strict`：16 verbatim、1 adapted（fmcw_radar 的代码，与本库无关）。它 vendor 的表 96 → 98 条，未核实 0 → 1（`dmg.golay_sequences_32`）。
- 指纹：`5739fba` 对 `ab7a81e`，各用自己的 `fingerprint.py`，993 个值里 284 个变，与它报的一致；变的都是用到 Golay 码片的量（压缩表各行、单站的增益、L-CEF / TRN 的码片与谱）。它没有读 `ga32` 等 32 长的四个字段。
- `consumers.yaml`：jcas60 at `f54dc21`、pin `3a6e190`、issue jcas60#5。

### 更正：#48、#50、#54 三次验收的指纹复核当时没有测到被比的那一份
- mmw60_trx、fmcw_radar、jcas60 的 `tools/fingerprint.py` 都把**它自己所在仓库**的 `src` 插到 `sys.path` 最前面。本库那三次用父提交那一份工具去录另一个目录，录到的仍是父提交，所以"逐位相同"是同一份代码比自己，没有测到重新 pin。#57 的复核里同样的录法给出"993 个值 0 个变"，与 jcas60 报的 284 个不符，才查出来。
- 2026-11-26 重做，每个目录用它自己的那份工具（两边的工具文件逐字节相同）：mmw60_trx #48（`f547d8d` 对"`f547d8d` + `147ef1d` 的 vendor 文件"）69 个值相同；fmcw_radar #50（`8bd37e4` 对 `036bb9b`）2153 个值相同；jcas60 #54（`fce7447` 对"`fce7447` + `abb216d` 的 vendor 文件"）507 个值相同。三次的结论不变，现在才算真的测过。更早的几次验收是在各自的目录里跑各自的工具，不受影响。
- 以后的录法：在被录的那个目录里运行它自己的 `tools/fingerprint.py`；要用同一份工具时，先确认两边的工具文件相同。

### 更正：`dmg.golay_sequences` 的 128 / 64 长序列（#57 查出，用户对照标准确认）
- #48 时这条取自 2010 年的 TGad 0433r2：128 长 D = [64 32 16 1 8 2 4]、W = [+1 +1 +1 +1 −1 −1 +1]，64 长 D = [32 16 1 8 2 4]、W = [−1 +1 +1 −1 +1 −1]。#57 查"第 1 流的 Golay 对"时，TGay 的 SFD 11-15/1358r9（6.10.2 NOTE 2）与 11-17/0430r0 都写明 i = 1 的 Ga^1_128 / Gb^1_128、Ga^1_64 / Gb^1_64 等于 802.11 的 DMG 序列，而它们的 D / W（128：[1 8 2 4 16 32 64] / [−1 −1 −1 −1 +1 −1 −1]；64：[2 1 4 8 16 32] / [+1 +1 −1 −1 +1 −1]）生成的序列与 0433r2 的表各有一半位置不同（Ga128 前 16 个相同，第 17 个起不同；**更正**，mmw60_trx 在 #77 指出：应是前 17 个相同、第 18 个（0 起的下标 17）起不同，本库复算一致；Gb128 第一个不同在下标 4，Ga64、Gb64 都在下标 2）。SFD 印的四张表与它的 D / W 递推逐位相同。用户对照 IEEE 802.11-2024 确认标准是 SFD 这一版。#48 那次 N6 的核对没有覆盖到逐个序列值。
- 改了：`ga128`、`gb128`、`ga64`、`gb64`、`d_128`、`w_128`、`d_64`、`w_64` 换成 SFD 的；cite / section / quote / note 改写。0433r2 又一处是旧版（前两处是 STF 的 1920 码片与 AGC 的 4 个 Ga64）。
- 32 长的 `ga32`、`gb32`、`d_32`、`w_32`（控制 PHY 的扩频）公开材料里没有定稿、这次也没有核对，移到新键 `dmg.golay_sequences_32`，标 survey（未核实）；`dmg.golay_sequences` 不再有这四个字段。
- 不受影响：`dmg.cef_golay_layout`（只是拼法）；用新表拼出的 Gu512 / Gv512 仍只是周期互补；`dmg.trn_field` 的 CE 段仍逐码片等于 SC 包的 CEF；EDMG 的 768 / 2304 码片不变。

### 验收：#54（jcas60 重新 pin 到 `0d17de6`）
- jcas60 在 jcas60#3 合并 `abb216d`（父提交 `fce7447`），重新 pin 与它自己的改动在同一个提交里，本库把重新 pin 单独拆出来核：在 `fce7447` 上只换进 `abb216d` 的 vendor 文件与 `vendor/__init__.py`，用 `fce7447` 的 `fingerprint.py` 各录一次，507 个值相同。6 个文件去掉出处头后与 `0d17de6` 逐字节相同；本地跑它的 `vendor_check --strict`：15 个 verbatim、1 个 adapted（它自己的 `__init__.py`）。它 vendor 的表 89 → 96 条，未核实 0 条。
- 它按键读了 60.48 GHz 点（ay 的 SNR −0.0034 dB）与 `ieee80211bf.*` 的若干字段，逐项对它的感知帧：6 项对得上、3 项"条目没有定"、1 项"没有条目"（双站的 PPDU，见 #57）。
- `consumers.yaml`：jcas60 at `abb216d`、pin `0d17de6`、issue jcas60#3。

### #57（jcas60）：EDMG TRN 场的细节、双站感知的 PPDU
- 只读公开文件（TGbf 22/0327r1 #87、22/0132r6 #92、22/1915r5 #221、23/1081r3 #358、SFD 21/0504r12；TGay SFD 15/1358r9、17/0430r0 #189）。用户对照 IEEE 802.11bf 与 802.11-2024 核对 T1–T4，未指出不一致。
- `edmg.trn_field` 加字段：`stream1_golay`（i = 1 的 Ga_N / Gb_N 就是 DMG 的，N = 64、128）、`modulation`（旋转 π/2-BPSK）、`rotation_origin`（n 从哪里起算原文没有说）。
- `ieee80211bf.dmg_monostatic_ppdu` 加字段：`trn_type`（没有限定 TRN-R / TRN-T / TRN-R/T）、`psdu`（协调单站时有 PSDU，RA = TA）、`waveform_scope`（任意波形的条件针对整个 TRN 场）、`coordinated_trn_waveform`、`request_trn_subfields`（协调单站时保留）。
- 新增 `ieee80211bf.dmg_bistatic_ppdu`（spec）：BRP-RX/TX、BRP-TX 或 BRP-RX PPDU 带 TRN 场，没有 Sync 场；发端发起与收端发起的帧序（隔 BRPIFS）；TRN 格式由发 TRN 的一方用 TXVECTOR 选；反馈在 BRP Response 帧里；协调双站由 PCP/AP 逐个发 Bistatic Instance Request。
- 共享表 181 → 183 条（spec 164 → 165，survey 1 → 2）；测试 195 个（193 通过，2 跳过）。

### #54（jcas60）第二部分：802.11bf 在 60 GHz（DMG / EDMG）的感知，DMG / EDMG 的 TRN 场
- 标准与草案的许可禁止输入 AI，全部取自 mentor.ieee.org 的公开文件：TGbf 的 SFD 11-21/0504r12，被动议采纳的 PDT 与意见处理（22/0243r6 #75、22/0370r3 #88、22/0947r3 与 22/0966r1 #115、22/1112r1 #124、22/1524r4 #145、22/1523r3 #176、22/1830r3 #183、22/2058r0 #207、22/1915r5 #221、23/0751r1 #310、23/0702r1 #320、23/1081r3 #358、23/1544r2 #423、23/2008r3 #488、24/1351r2 #578，动议号取自 11-20/1874r96、11-23/0410r96）；TGay 的 17/0430r0（#189）、17/0007r1（#152）、17/1806r3（#392）；TGad 的 10/0433r2。TGbf 清单里 DMG 相关的约 110 个文件，两个子代理分读，每句引文本库都回原文对过（生成脚本逐段核对，1806r3 的公式图转写除外）。用户 2026-11-25 对照 IEEE 802.11bf 与 802.11-2024 逐行核对 S1–S7，一致。
- 新增 7 条 spec（前缀 `ieee80211bf.` 是新的，登记进 `FILE_PREFIXES` 与 AGENTS.md）：
  - `ieee80211bf.dmg_sensing_types`：单站、协调单站、双站、协调双站、多站、被动，各自谁发、谁收、谁协调；单站是否要求全双工原文没有说。
  - `ieee80211bf.dmg_sensing_scheduling`：感知过程 > burst > 测量交换（原称 instance），每次交换限一个 TXOP 或 SP；DMG Sensing Scheduling 子元素的字段与字节数（SA 投票后 Interburst 2、Intraburst 1 字节，单位 µs，0 表示未指定；Number Bursts 0 表示一直重复到拆除）。例：`ref("ieee80211bf.dmg_sensing_scheduling#octets@field=intraburst_interval")` → 1。
  - `ieee80211bf.edmg_multistatic_ppdu`：EDMG BRP PPDU 在数据域与 TRN 之间插 Sync 场；每个 Sync 子字段 18 个 TRN_BL × N_CB 的 Golay 序列；只用于单流 SC；同一次交换里最多再跟 3 个。
  - `ieee80211bf.dmg_monostatic_ppdu`：任何 DMG 或 EDMG PPDU 都可用；TRN 场里放任意波形的 4 个条件（长度、按 128 Tc 平均的功率、按 10 MHz 平均的谱密度、连续 Ga128 / Gb128 不超过 6 个）。
  - `ieee80211bf.dmg_sensing_bandwidth`：多站在 4.32 / 6.48 / 8.64 GHz 上 Sync 与 TRN 占 2 / 3 / 4 个信道；协调单站的 BW 字段；DMG 只限 2.16 GHz 与信道聚合两件没有查到。
  - `dmg.trn_field`：每个 TRN_LEN = AGC 4 × 5 × Ga64 + CE 9 × 128 + TRN 4 × [Ga128 −Gb128 Ga128 Gb128 Ga128] = 4992 码片。0433r2 的 AGC 子字段写 4 个 Ga64（合计 4736），是旧版，不采用。
  - `edmg.trn_field`：基本子字段 [Ga_N, −Gb_N, Ga_N, Gb_N, Ga_N, −Gb_N]，N = TRN_BL × N_CB，TRN_BL 128 / 256 / 64；TRN_BASIC_LENGTH = 6 × TRN_BL × N_TRN（发射链 1–2 / 3–4 / 5–8 取 1 / 2 / 4）；TRN 单元 = P（0、1、2、4）+ M（1–16）个子字段；EDMG_TRN_LEN 0–255；T_TRN 公式。例：`ref("edmg.trn_field#trn_bl@trn_seq_length=normal")` → 128。
- 新测试 3 个：用 `dmg.golay_sequences` 拼出 DMG TRN，合计 4992 码片、等于 `dmg.sc_ppdu_chips` 的值，CE 段逐码片等于 SC 包的 CEF，各序列的符号与原句一致（改一个符号即报错）；EDMG 基本子字段 768 码片、Sync 子字段 2304 码片、符号与原句一致；SA 投票对调间隔字节数后总长不变、单位是 µs，宽信道是 2.16 GHz 的整数倍。
- 共享表 174 → 181 条（spec 157 → 164）；测试 195 个（193 通过，2 跳过）。

### #54（jcas60）第一部分：登记 jcas60、P.676 的 60.48 GHz 点、§15.255 对"通信设备顺带感知"的答复
- **新的消费方 jcas60**（60 GHz 通感一体）：里程碑 0（jcas60#1，`8cb40e0`）按 `f9ce3f2` 整份 vendor `reader.py` 与 5 张表（`ieee80211`、`regulatory`、`frontend60`、`radar_targets`、`atmosphere`），按键读，不按条登记。本库复核：6 个文件去掉出处头后与 `f9ce3f2` 逐字节相同；本地跑它的 `vendor_check --strict`，spec_sources 的文件全是 verbatim（另报的 6 个 stale pin 是它从 fmcw_radar / mmw60_trx 拷的代码文件，对的是本库本地那两个仓库的旧检出，与本库无关）；它 vendor 的表 89 条，未核实 0 条。`consumers.yaml` 的 `vendored:` 加一条：at `8cb40e0`、pin `f9ce3f2`、issue jcas60#1。
- **`itu_p676.gamma_o_dry_sea_level` 加 60.48 GHz**（802.11ad / ay 信道 2 的中心，jcas60 请求）：14.993 dB/km，同一方法逐线求和（14.9925），itur 0.4.0 的 gamma0_exact 也给 14.9925。原有 7 点不变；RECOMPUTE 照旧逐点复算。
- **第二组（法规）不建条目，只答复**：读 FCC 23-35（ET Docket No. 21-264，Report and Order，2023-05-19 发布；Federal Register 88 FR 47384，2023-07-24）原件、eCFR 的 §15.3(l)、§2.1。要点：(c)(1) / (c)(2) 按器件类别写（"Devices other than field disturbance sensors" / "Field disturbance sensors/radars"），条文与 R&O 都没有说一台器件既通信又感知时按哪一款，也没有提 WLAN 感知或 802.11bf；关断时间只写"transmitter off-times"，不分发射的用途；(c)(2)(iv) 的换档只说 (c)(2) 的各档（"the modes in the above sub-sections"）；双站时只发不收的一方算不算 FDS，原文没有。R&O 第 18 段说规则要覆盖"regardless of the particular radar topologies employed"，第 43–45 段说关断时间是给通信设备留的安静时段，第 49–50 段说不再考虑让带 LBT 的雷达用通信限值。FCC 的 KDB 检索页对本库返回 503，没能检索。
- 共享表条数不变（174）。

### 验收：#50（fmcw_radar 重新 pin 到 `18241cd`、接入合规检查）
- 重新 pin 单独一个提交：fmcw_radar#26 的 `036bb9b`（父提交 `8bd37e4`）。7 个登记的 vendor 文件去掉出处头后与 `18241cd` 逐字节相同（它的 `vendor/spec_sources/__init__.py` 是它自己的，不在登记里）；本库本地跑它的 `vendor_check --strict`：spec_sources 的 7 个都是 verbatim（另 26 个因本地缺别的 sibling 跳过；它报 `--fail-on-skip` 下 37 verbatim、1 adapted、无漂移）。指纹（两边都用 `8bd37e4` 的 `fingerprint.py`）：2153 个值逐位相同。它 vendor 的表 23 → 37 条，未核实 0 条。
- 接入合规检查：fmcw_radar#27 的 `5ffbafd`。本库对 `036bb9b` 与 `5ffbafd` 各录一次：原有 2153 个值逐位相同，新增 247 个，全是 `compliance.*`。
- 它的 `upstream:` 读 44 个数，每个都与本库的值（连同类型）相同，都是 spec。没读的：`fcc15255.radar_mode_switch`、`radar_61_61p5` 的 `outside_*`、`radar_uav_60_64` 的 `max_height_agl_m`、`fcc15255.eirp_avg_dbm` / `eirp_peak_dbm`。
- 它报的结果：默认配置（58–62 GHz、22 dBm）能用、又不依赖使用场景的档只有默认档与 `radar_57_64`，按后者上限 14 dBm，超 8.0 dB；6.4 ms 连续发射的帧要满足 25.5 ms 关断，帧周期至少 31.90 ms。这次它没有改任何现有数字。
- 本库答复里"原文没有"的几处，它在自己的报表里写明了它的读法（使用场景由配置声明、占用带宽取指令扫频范围、窗口截断的关断按整段 ≥ 2 ms 计、TDM 按单通道、配置功率当峰值）。其中关断被 33 ms 窗口截断时怎么计，它请本库以后若读到 FCC 的测量规程或 KDB 的说法就告诉它（ROADMAP）。
- `consumers.yaml`：fmcw_radar 的 vendored 一条 pin `a9af261` → `18241cd`、at `036bb9b`、issue fmcw_radar#26，文件加 `data/regulatory.yaml`；按条登记 44 个引用（at `5ffbafd`），fmcw_radar 的登记 14 → 58 条。`tests/fixtures/` 里它的表换成 `5ffbafd` 的（`4495310` 的在 git 历史里）。按条登记的引用：
  - `fcc15255.band_low_hz` = 57000000000.0
  - `fcc15255.band_high_hz` = 71000000000.0
  - `fcc15255.radar_default#band_high_hz` = 71000000000.0、`fcc15255.radar_default#band_low_hz` = 57000000000.0、`fcc15255.radar_default#peak_conducted_dbm` = -10.0、`fcc15255.radar_default#peak_eirp_dbm` = 10.0
  - `fcc15255.radar_57_59p4_indoor#band_high_hz` = 59400000000.0、`fcc15255.radar_57_59p4_indoor#band_low_hz` = 57000000000.0、`fcc15255.radar_57_59p4_indoor#peak_eirp_dbm` = 20.0
  - `fcc15255.radar_57_59p4_outdoor#band_high_hz` = 59400000000.0、`fcc15255.radar_57_59p4_outdoor#band_low_hz` = 57000000000.0、`fcc15255.radar_57_59p4_outdoor#peak_eirp_dbm` = 30.0
  - `fcc15255.radar_57_61p56#band_high_hz` = 61560000000.0、`fcc15255.radar_57_61p56#band_low_hz` = 57000000000.0、`fcc15255.radar_57_61p56#peak_eirp_dbm` = 3.0
  - `fcc15255.radar_57_61p56_off_time#band_high_hz` = 61560000000.0、`fcc15255.radar_57_61p56_off_time#band_low_hz` = 57000000000.0、`fcc15255.radar_57_61p56_off_time#off_time_min_run_s` = 0.002、`fcc15255.radar_57_61p56_off_time#off_time_sum_min_s` = 0.0165、`fcc15255.radar_57_61p56_off_time#off_time_window_s` = 0.033、`fcc15255.radar_57_61p56_off_time#peak_eirp_dbm` = 20.0
  - `fcc15255.radar_57_64#band_high_hz` = 64000000000.0、`fcc15255.radar_57_64#band_low_hz` = 57000000000.0、`fcc15255.radar_57_64#off_time_min_run_s` = 0.002、`fcc15255.radar_57_64#off_time_sum_min_s` = 0.0255、`fcc15255.radar_57_64#off_time_window_s` = 0.033、`fcc15255.radar_57_64#peak_eirp_dbm` = 14.0
  - `fcc15255.radar_57_64_outdoor#band_high_hz` = 64000000000.0、`fcc15255.radar_57_64_outdoor#band_low_hz` = 57000000000.0、`fcc15255.radar_57_64_outdoor#off_time_min_run_s` = 0.002、`fcc15255.radar_57_64_outdoor#off_time_sum_min_s` = 0.0165、`fcc15255.radar_57_64_outdoor#off_time_window_s` = 0.033、`fcc15255.radar_57_64_outdoor#peak_eirp_dbm` = 20.0
  - `fcc15255.radar_61_61p5#avg_eirp_dbm` = 40.0、`fcc15255.radar_61_61p5#band_high_hz` = 61500000000.0、`fcc15255.radar_61_61p5#band_low_hz` = 61000000000.0、`fcc15255.radar_61_61p5#max_bandwidth_hz` = 500000000.0、`fcc15255.radar_61_61p5#peak_eirp_dbm` = 43.0
  - `fcc15255.radar_uav_60_64#band_high_hz` = 64000000000.0、`fcc15255.radar_uav_60_64#band_low_hz` = 60000000000.0、`fcc15255.radar_uav_60_64#off_time_min_run_s` = 0.002、`fcc15255.radar_uav_60_64#off_time_sum_min_s` = 0.0165、`fcc15255.radar_uav_60_64#off_time_window_s` = 0.033、`fcc15255.radar_uav_60_64#peak_eirp_dbm` = 20.0

### #50（fmcw_radar 请求）：47 CFR §15.255(c)(2) 的雷达限值
- 2026-11-18 读 eCFR 的现行条文（2026-11-16 版；该节最近修订仍是 2023-08-23，与 2026-11-16 读的 2026-11-12 版逐字节相同），另读 §15.3 的定义。每段 quote 都逐字出现在原文里（本库用脚本对过）。
- 新增 10 条 spec（`data/regulatory.yaml`，键名里的 p 是小数点）：
  - `fcc15255.radar_default`：57–71 GHz，峰值 EIRP 10 dBm、峰值传导 −10 dBm；
  - `fcc15255.radar_57_59p4_indoor` / `_outdoor`：57.0–59.4 GHz，峰值 EIRP 20 / 30 dBm；
  - `fcc15255.radar_57_61p56`：57.0–61.56 GHz，3 dBm；`fcc15255.radar_57_61p56_off_time`：满足关断时间时 20 dBm；
  - `fcc15255.radar_57_64`：57.0–64.0 GHz，14 dBm，**必须**满足关断合计 ≥ 25.5 ms；`fcc15255.radar_57_64_outdoor`：室外固定或车载（车厢内除外）20 dBm、关断 ≥ 16.5 ms；
  - `fcc15255.radar_61_61p5`：占用 ≤ 500 MHz 且整个在 61.0–61.5 GHz 内，平均 40 / 峰值 43 dBm，档外（57–71 GHz 内）平均 10 / 峰值 13 dBm；
  - `fcc15255.radar_uav_60_64`：(b)(3) 无人机，60–64 GHz，20 dBm，关断 ≥ 16.5 ms，离地 ≤ 121.92 m（(c)(2) 首句把它列为一档）；
  - `fcc15255.radar_mode_switch`：(c)(2)(iv)，同一时刻只在一档，换档前至少停 33 ms。
  - 关断时间的字段：`off_time_sum_min_s`（0.0165 / 0.0255）、`off_time_window_s`（0.033，任意连续窗口）、`off_time_min_run_s`（0.002，每段至少连续 2 ms 才计入）。
- 与 ROADMAP 原来的转述相比，原文多了：每段关断须连续 ≥ 2 ms；57.0–64.0 GHz 的 14 dBm 档没有"不满足关断时可降功率"的分支；室外那一档同时要求"室外"且"固定或车载作业"，车厢内除外；61.0–61.5 GHz 档的占用带宽 ≤ 500 MHz 条件与档外 10 / 13 dBm；(b)(3) 无人机档；(c)(2)(iv) 换档规则。数值与转述一致。
- `fcc15255.eirp_avg_dbm` 的 note 原来写"见 ROADMAP"，改为指向 `fcc15255.radar_*`，值不变。
- 新测试 1 个：9 档的频段都在 57–71 GHz 内，频段边界与每个 dBm 限值都出现在自己的 quote 里（把 14 改成 15 测试即报错），关断时间的三个字段与原文的句子相符，只有默认档带传导功率字段。
- 共享表 164 → 174 条（spec 147 → 157）；测试 103 个（101 通过，2 跳过）。

### 验收：#48（mmw60_trx 重新 pin 到 `65ff5e4`）
- mmw60_trx 在 mmw60_trx#76 合并 `147ef1d`（压缩合并，父提交 `f547d8d`）。这次重新 pin 与它 OFDM 接收机的改动在同一个提交里，所以本库把重新 pin 单独拆出来核：在 `f547d8d` 上只换进 `147ef1d` 的 vendor 文件、`vendor/__init__.py` 与 `vendor_manifest.json`，两边都用 `f547d8d` 的 `fingerprint.py` 录（`MMW60_NO_JIT=1`），69 个值逐位相同（numba 一项两边都抛错）。
- 9 个 vendor 文件去掉出处头后与 `65ff5e4` 逐字节相同；本库本地跑它的 `vendor_check --strict`：9 个 verbatim（另 108 个因本地缺 wifitrx、array_tx 跳过；它报 117 个全 verbatim）。合并表 208 → 214 条，未核实仍是 4 条。
- 它用了 `edmg.ofdm_ppdu_ncb1`、`edmg.ofdm_cef_ncb1`、`edmg.ofdm_stf_ncb1`：OFDM 的训练场换成规范的 EDMG-STF / EDMG-CEF（它的 `ay/training.py`），数据信道在 EDMG-CEF 上估。按读法读（`spec.value` / `spec.ref`），不抄数，不按条登记。`dmg.ofdm_preamble_hfilt`、`dmg.cef_golay_layout`、`dmg.golay_sequences` 这一轮没用（它要求 SC 的数逐位不变，SC 的训练序列仍是它自己的构造，记在它的 ROADMAP）。
- 它报的效果：OFDM 实测门限比 SC 同调制同码率高出的量 0.42–1.69 dB（平均 0.84）→ 0.07–0.34 dB（平均 0.19）；单看换训练场，理想链 13 dB 上 EVM 比 SNR 多丢的 0.79 → 0.65 dB，其余来自跨符号公共相位与按估计加权的解映射。
- `consumers.yaml`：mmw60_trx pin `25b2c5e` → `65ff5e4`、at `147ef1d`、issue mmw60_trx#76。

### #48（mmw60_trx 请求）：EDMG OFDM 包的训练场、DMG CEF 的拼法、OFDM 前导的重采样滤波器、Golay 序列
- 标准本身不能读，全部取自 mentor.ieee.org 的公开文件：TGay 的 17/1806r3（TXTIME，30.12.3.4）、17/0596r0（EDMG-CEF，动议 #219）、17/0546r0（EDMG-STF，动议 #209）；TGad 的 11-10/0433r2（21.3.6、21.9）。17/1404r2（动议 #313）对这两个场没有改动。用户 2026-11-18 对照 IEEE 802.11-2024 逐行核对（N1–N6），一致。
- mmw60 先要确认的事：**EDMG OFDM 包的数据信道用 EDMG-CEF 估**。17/1806r3 的 TXTIME 公式显示单流的 EDMG OFDM 包也有 EDMG-STF 与 EDMG-CEF（SC 单流包没有）；"用 EDMG-CEF 估"与"EDMG OFDM 包的 L-CEF 用 OFDM 排法"两件公开文件里没有原句，是用户对照标准确认的，写在条目 note 里。
- 新增 6 条 spec：
  - `edmg.ofdm_ppdu_ncb1`：L-STF 2176、L-CEF 1152、L-Header 1024、EDMG-Header-A 1088 码片（1.76 GHz），EDMG-STF 3840 个样点、EDMG-CEF 每符号 704 个样点（2.64 GHz）；`n_edmg_cef_symbols` 按 `n_sts` 1–8 为 2, 2, 3, 4, 6, 6, 8, 8；单用户无 EDMG-Header-B；数据每符号 512 + N_GI，N_GI = 48 / 96 / 192。例：`ref("edmg.ofdm_ppdu_ncb1#n_edmg_cef_symbols@n_sts=1")` → 2。
  - `edmg.ofdm_cef_ncb1`：第 1 个空时流的 Seq1_left / Seq1_right（各 176 个 ±1 / ±j，文本），k = −177 … 177 排成 [左, 0, 0, 0, 右]；单流 P = [+1, −1]、2 个符号、长 GI；归一化 1/√(N_STS · 352)。
  - `edmg.ofdm_stf_ncb1`：EDMGS1_left / EDMGS1_right（各 176 个，只有 4 的倍数号音非零，共 88 个）；周期 48.48 ns × 30 = 1.455 µs，不加 GI。
  - `dmg.cef_golay_layout`：Gu512 = [−Gb128, −Ga128, +Gb128, −Ga128]、Gv512 = [−Gb128, +Ga128, −Gb128, −Ga128]；SC 包 [Gu512, Gv512, Gv128]、OFDM 包 [Gv512, Gu512, Gu128]；乘 exp(jπn/2)。
  - `dmg.ofdm_preamble_hfilt`：73 个整数抽头（h36 = 256，对称），缩放到范数 √3；插零 ×3、滤波、取第 2n − 36 个样点。
  - `dmg.golay_sequences`：Ga128 / Gb128 / Ga64 / Gb64 / Ga32 / Gb32 六张表与递推的 D_k、W_k。
- 新测试 4 个：两个训练场的音数（352 与 88，STF 只占 4 的倍数号音）、STF 周期 × 30 = 3840、CEF 符号 = 512 + 长 GI、前导码片数与 `dmg.sc_ppdu_chips` 一致；Golay 递推结果倒过来逐位等于六张表、三对非周期互补；用表拼出的 Gu512 / Gv512 填满 1152 码片的 CEF、两者周期互补（非周期并不互补）；hFilt 对称、中心在延迟 36、3/2 = 2.64 / 1.76。
- 公开材料里没有、这次没收的：DMG SC 前导 STF 2176 码片的组成（0433r2 写的 14 × Ga128 + −Ga128 = 1920 码片是旧的）；第 2–8 个空时流的序列与多流 P 矩阵（文件里有，单流用不上）；N_SYMS（30.6.6.2）。
- 共享表 158 → 164 条（spec 141 → 147）；测试 102 个（100 通过，2 跳过）。

### 验收：ρ = 2 更正的重新 pin（mmw60_trx#70）
- mmw60_trx 在 mmw60_trx#70 合并 `d27046b`（压缩合并，父提交 `4d1a06b`）。9 个 vendor 文件去掉出处头后与 `25b2c5e` 逐字节相同；本库本地跑它的 `vendor_check --strict`：9 个 verbatim（另 241 个因本地缺它的其它 sibling 跳过）。指纹 `4d1a06b` 对 `d27046b`（`MMW60_NO_JIT=1`）69 个值逐位相同。合并表仍 208 条、未核实 4。
- 它按 `sc_rho2_codeword` / `sc_rho2_pn` 建了 SC MCS 1 的重复码（`ay.coding.RepetitionCode`）：码字 (b, b ⊕ PN, 校验 336)，PN 取数据扰码器全 1 种子的前 168 位（前 16 位 `0000111011110010`），接收端合并两份 LLR。实测门限 −1.23 dB（95 % 区间 [−1.31, −1.12]），比原来借 DMG MCS 1 灵敏度推的 −1.48 dB 悲观 0.25 dB，比 SC MCS 2 低 1.35 dB（只有数据位重复）。4096 字节 196 个码字（⌈32768 / 168⌉，本地复算一致）。它说按旧 note 的读法测试会变红。
- `consumers.yaml`：mmw60_trx pin `563cff4` → `25b2c5e`、at `d27046b`、issue mmw60_trx#70。

### 更正：`dmg.data_encoding` 的 ρ = 2（mmw60_trx 在 #43 里追问）
- SC MCS 1（ρ = 2）的码字：0433r2 21.6.3.2.2 的原文是数据 L_Z = 168 位后补 168 个零，按 1/2 码编码得 (数据, 零, 校验 336)，再把第 L_Z + 1 到 336 位（补的零）换成数据 ⊕ PN；PN 用数据扰码的 LFSR（x⁷ + x⁴ + 1），初值全 1，每个码字重新置位。码字为 (数据, 数据 ⊕ PN, 校验 336)。
- #33 时 note 写成"把校验后半段换成数据 ⊕ PN"，是读错了原文。用户 2026-11-17 对照 IEEE 802.11-2024 核对 ρ = 2 一段，一致。
- 新增两个字段 `sc_rho2_codeword`、`sc_rho2_pn`（文字），原有字段的值不变。
- 新测试：用 `dmg.ldpc_matrices` 的 1/2 基矩阵展开 336 × 672 的 H，2 L_Z = 336 正是信息位数，后 336 列满秩，(数据, 零, 校验) 唯一；随机数据编一个码字核对 H·cᵀ = 0。测试 98 个（96 通过，2 跳过）。

### 验收：#43（mmw60_trx 重新 pin 到 `563cff4`）
- mmw60_trx 在 mmw60_trx#67 合并 `636208a`（重新 pin 的提交 `6781b81`）。9 个 vendor 文件去掉出处头后与 `563cff4` 逐字节相同（`6781b81` 与它现在的 main `52449b6` 都是）；本库本地跑它的 `vendor_check --strict`：9 个 verbatim（另 241 个因本地缺它的其它 sibling 跳过），它带齐 sibling 报 250 verbatim。
- 指纹：本库在本地对 `24f0d35`（父提交）与 `6781b81` 各录一次（`MMW60_NO_JIT=1`），69 个值逐位相同（numba 一项两边都抛错；它报 68 个，数法不同）。合并表 203 → 208 条，未核实仍是 4 条。
- 它把 `arraylink.ssw_frame_s()` 改成按 `dmg.control_phy_encoding` 逐码字切分算：SSW 帧 12.582 → 14.909 µs，一轮发端 + 收端扫描 N = 4 / 16 / 64 从 108.7 / 434.6 / 1738.5 µs 变成 127.3 / 509.1 / 2036.4 µs。它只读控制 PHY 的前导，数据前导与 `edmg.short_ssw` 的位宽不读。
- 用上了 `edmg.ofdm_modulation_mapping` 的静态配对（mmw60_trx#68）：OFDM MCS 1–10 有了编码载荷与实测门限。按读法读，不抄数，不按条登记。
- 它追问 SC MCS 1（ρ = 2）的码字结构：本库 `dmg.data_encoding` 的 note 写成"把校验后半段换成数据 ⊕ PN"，是 #33 时读错了；0433r2 原文换的是补的零（第 L_Z + 1 到 336 位）。改正等用户对照标准核对后另开 PR。
- `consumers.yaml`：mmw60_trx pin `a9af261` → `563cff4`、at `636208a`、issue mmw60_trx#67。

### #43（mmw60_trx 请求）：控制 PHY 的码字切分、EDMG PPDU 的前导、EDMG OFDM 的 DCM 与调制映射
- 标准本身不能读，全部取自 mentor.ieee.org 的公开文件，用户对照 IEEE 802.11-2024 核对：TGad 的 11-10/0433r2；TGay 的 17/1806r3（TXTIME 计算）、17/0277r0（EDMG 控制模式数据域）、17/1040r0、17/1170r2（OFDM 调制映射，动议 #275）、17/0870r3、17/1568r0（动议 #328）、17/0018r0、17/1586r1（Short SSW 例子，动议 #339）、18/0331r2（DCM 改名）、18/0332r4、19/0043r3（对 D2.2 的意见处理）；动议号读自 17/0186r37。公式是嵌入图片，渲染出来读。
- **更正三条（#33 时取自较早的提案，用户这次核对确认新值）**：
  - `dmg.control_phy` 的 `stf_chips` = 6400（原 5120，0433r2 的"38 个 Gb128 + −Gb128 + −Ga128"）；
  - `dmg.phy_timing` 的 `data_preamble_s` = 1.891e-06、`control_preamble_s` = 4.291e-06（原 1745 / 3564 ns，0433r2 Table 90），即 (2176 + 1152)、(6400 + 1152) 码片 ÷ 1.76 GHz；其余各值不变；
  - `edmg.short_ssw`：Packet Type 1 位、RF Chain ID 3 位（原 2、2）；I-TXSS 单播的 11 位是 Short Scrambled BSSID 10 + Unassociated 1（原记作保留 11），新增 I-TXSS 群播一种格式（SISO Feedback Duration 10 + 保留 1）。按新位宽、低位在前能把 17/1586r1 的 48 位例子逐字段拆回（新测试）。
  - #33 时这几条的 note 写了"用户核对一致"，那次核对没有覆盖到这几处；note 已改写并注明更正。
- 新增 5 条 spec：
  - `dmg.control_phy_encoding`：控制 PHY 的码字切分（第一个码字 88 位 = 头部 5 + 数据 6 字节，其后每个码字最多 168 位、平均分配）、编码后位数 (Length + 5) × 8 + 168 × N_CW、TXTIME 公式、TRN 每个 TRN_LEN 单位 4992 码片；
  - `dmg.sc_ppdu_chips`：DMG SC PPDU 的 STF 2176、CEF 1152、头部 1024 码片，数据 N_BLKS × 512 + 64；
  - `edmg.sc_siso_preamble`：单信道单流 EDMG SC 的 L-STF、L-CEF、L-Header、EDMG-Header-A（1024 码片），**没有 EDMG-STF / EDMG-CEF**；
  - `edmg.control_mode_encoding`：EDMG 控制模式（第一个码字 L-Header 5 + EDMG-Header-A1 6 字节，A2 的 3 字节在第二个码字）；
  - `edmg.ofdm_modulation_mapping`：DCM BPSK / DCM QPSK 的映射矩阵、静态与动态子载波配对、16-QAM / 64-QAM 星座、数据子载波的排法。
- 新测试：两个前导长度等于各自码片数 ÷ 1.76 GHz、各条目的码片数一致；控制模式码字切分复现 0433r2 的例子、对 14–1023 每个 Length 都等于闭式；Short SSW 的位宽拆回 17/1586r1 的例子。
- **没有找到的**：Short SSW 用哪种 PPDU、哪个 MCS 发（公开文件只写"在 EDMG PPDU 的数据域里"，控制模式长度下限 14 字节装不下 6 字节）；EDMG OFDM 16 / 64-QAM 的交织置换（17/1568r0 只说在一个 OFDM 符号内交织）；EDMG OFDM 的填充规则。
- 共享表 158 条：spec 141、survey 1、derived 16。账本新增 5 个键，记 `added=unreleased`。

### 验收：0.6.0 的重新 pin（mmw60_trx#63、fmcw_radar#21）
- **mmw60_trx**：在 mmw60_trx#64 合并 `bd0b125`（重新 pin 的提交 `1a70205`）。9 个 vendor 文件去掉出处头后与 `a9af261` 逐字节相同（`1a70205` 与 `bd0b125` 都是）；本库本地跑它的 `vendor_check --strict`：9 个 verbatim（另 241 个因本地缺它的其它 sibling 跳过），它带齐 sibling 报 250 verbatim、0 skipped。指纹 `64bea53` 对 `1a70205`（`MMW60_NO_JIT=1`）69 个值逐位相同。它的合并表 193 → 202 条：vendor 进来 +7（`deepscale.energy_by_node` 与 6 条 `pa60.*`），另 +2 是它为 #63 里两件事在本地加的 assumed（3 dB 的双边带 → 单边带换算、剔掉 Asada [5] 的 PAE），与 pin 在同一个提交里；都不从本库抄数，不按条登记。未核实 9 → 4，只剩它自己的 4 条 `survey.*`。示例 04 的 7 nm 系数改成 0.1746（倍率两位小数下不变），示例 08 两个标签改成 spec，示例 09 的峰值 PAE 中位数 8.5 → 8.8 %（14 行的原值并列打印）。
- **fmcw_radar**：在 fmcw_radar#22 合并 `49c1e76`。6 个 vendor 文件去掉出处头后与 `a9af261` 逐字节相同；本库本地跑它的 `vendor_check --strict`：这 6 个都在 verbatim 名单里（那 1 个 adapted 是 array_tx 的 `arraytx/coupling.py`，与本库无关）。指纹 `4495310` 对 `49c1e76` 2035 个值逐位相同。它不读那两条改了标签的条目；Okada 的 6 dBi 是通信收发机的封装天线，它没拿来替换 MIMO 阵元的 10 dBi 占位。
- `consumers.yaml`：mmw60_trx pin `76ee72a` → `a9af261`、at `bd0b125`、issue mmw60_trx#63；fmcw_radar pin `f87cc9b` → `a9af261`、at `49c1e76`、issue fmcw_radar#21。d2d_link 不变（`bbc0ccb`）。

## 0.6.0 —— 里程碑 2 核实轮收尾：第 7 批、DMG / EDMG 的码与扇区扫描、DeepScaleTool、IEEE Xplore 原文 10 篇（2026-11-17）

版本号随 `__init__.py` 变；`reader.py` 没动。共享表 153 条（0.5.0 是 133 条）：spec 136、survey 1、derived 16。

- **`mmw60_trx` 需重新 pin**：它 vendor 的 `__init__.py`（版本号）、`data/energy.yaml`、`data/frontend60.yaml`、`data/pa60.yaml` 在 `76ee72a`（#33 时 pin、已验收）之后变了。值变了的只有 `deepscale.node_scale_45_to_7nm` 0.175 → 0.1746（它只在同台表按 7 nm 重算的灵敏度节读，数字功耗在那里动 −0.23 %）；其余是 survey 改 spec（值不变）、新增条目与 note。
- **`fmcw_radar` 需重新 pin**：`data/frontend60.yaml` 在 `f87cc9b` 之后变了，只是 `rx60.comm_iscas2015`、`antenna60.okada2013_dbi` 两条 survey 改 spec，值不变；它读的 `rx60.radar_iwr6843*`、`isolation.*` 没动。
- d2d_link（`bbc0ccb`）vendor 的文件没动，不用为 0.6.0 重新 pin。
- 账本新增 20 个键（adc_survey 1、deepscale 1、dmg 8、edmg 4、pa60 6），记 `added=0.6.0`。
- 共享表只剩 1 条 survey：`ucie.standard.lane_repair` 的"降到 x8"。规范本身不能读，联盟白皮书、Hot Chips 2023 教程与 Das Sharma 2022 都没写。
- 许可：IEEE Xplore 的条款限制把内容交给 AI 工具。默认不发 Xplore 原文；用户确认其许可允许后才读，读完删本地副本（`cairn/Reference/README.md` 末两节）。

### IEEE Xplore 原文 10 篇（用户下载并确认其许可允许交给本库读）
- 用户 2026-11-17 发来 10 篇 IEEE Xplore 原文，确认其许可允许；本库读完删掉了本地副本（上传原件与抽出的文字、渲染图）。
- 改成 spec，值不变（`VERIFIED`）：
  - `horowitz2014.mult32_pj` 3.1 pJ、`horowitz2014.add32_pj` 0.1 pJ：Horowitz ISSCC 2014 Figure 1.1.9（45 nm、0.9 V，编码字体，渲染出来读）；
  - `rx60.comm_iscas2015`：Luo 等（清华）ISCAS 2015 摘要与 Table I。NF 7.1 dB 是三个信道上的最小双边带 NF，note 注明单边带约再高 3 dB；
  - `antenna60.okada2013_dbi` 6.0 dBi：Okada 等 JSSC 2013，系统要求与测量两段。
- 新增 6 条 spec：Asada Table I 其余 6 行的原文，`pa60.suzuki_isscc2008`、`pa60.kurita_rfic2009`、`pa60.bohsali_rfic2009`、`pa60.dawn_ims2009`、`pa60.pinel_isscc2008`、`pa60.chowdhury_isscc2008`。13 行至此都读过原文：P1dB、Psat 全对；[5] 的 PAE 5.0 % 与电压 1.0 V 原文里没有（Suzuki 没给效率，电压 1.2 V）；[8] 的增益 4.4 是正文 S21（汇总表 4.2）；[14] 的 5.5 是图上标注（正文 S21 5.6）。`pa60.eumc2011_table1` 的值不变，note 改写（`CHANGED` 里的替换句同步）。
- `ucie.standard.lane_repair` 仍是 survey：Das Sharma、Pasdast，IEEE Trans. CPMT 2022 只写标准封装靠降宽修复，没写降到 x8。`ucie.yaml` 没改。
- 共享表 153 条：spec 136、survey 1、derived 16。账本新增 6 个键，记 `added=unreleased`。

### DeepScaleTool：读工具原文件（不经 IEEE Xplore）
- 论文读作者的 arXiv 预印本 2102.10195v1（CC BY 4.0），工具读 SourceForge 上的 `DeepScaleTool.xlsm`（GPLv3，2021-03-03）。论文正文没有直接给 45 → 7 nm 的能量比；工具的能量倍数在 VBA 宏 `Sub Energy()` 里，是各节点相对能量（65 nm = 1）两格之比。宏源码用 olevba 当文本读出，没有执行。
- 新增 `deepscale.energy_by_node`（spec）：130 … 7 nm 共 11 个节点的相对能量，45 nm 0.63、7 nm 0.11。互证：论文 Fig. 2 截图 130 → 45 nm 的能量倍数 4 = 2.52 / 0.63；工具存档的单元格 90 → 32 nm 3.432 = 1.51 / 0.44。
- `deepscale.node_scale_45_to_7nm` 改成由它复算的 derived：0.11 / 0.63 = 0.1746（迁入时 0.175，Halo_Serdes 取的 3 位；`CORRECTED`）。
- 共享表 147 条：spec 126、survey 5、derived 16。账本新增 1 个键，记 `added=unreleased`。

### 验收：#33（mmw60_trx 重新 pin 到 `76ee72a`）
- mmw60_trx 在 mmw60_trx#60 合并 `53a9a16`（重新 pin 的提交 `3ea11be`：只换 vendor 文件，另改两处写死旧数的测试）。9 个 vendor 文件去掉出处头后与 `76ee72a` 逐字节相同，`3ea11be` 与它现在的 main `50f30df` 都是；本库本地跑它的 `vendor_check --strict`：9 个 verbatim（另 241 个因本地缺它的其它 sibling 跳过）；它带齐 sibling 是 250 verbatim。
- 指纹：本库在本地对 `23d0130`（父提交）与 `3ea11be` 各录一次（`MMW60_NO_JIT=1`），69 个值逐位相同；它的指纹不覆盖功耗列。合并表 180 → 193 条（#33 的 12 条与 `adc_survey.ti_sar_ge40gs_4to7nm`），未核实 20 → 9。
- 动的数只在功耗列：转换器功耗 × 70.815 / 70 = ×1.0116，它报示例 02 / 04 / 06 / 09 / 10 / 11 的 pJ/bit 涨 0.1–1 %（同台表最好一行 592 → 596，ay SC 188 → 189）；MCS 上限与 EVM 底板不动。
- 接线在 mmw60_trx#61（`50f30df`）：扩展 SC 档并进它借门限的对应关系，两张 LDPC 表进 SC 编码 PER（它自己实测的门限表），控制 PHY、时间常数与 SSW 帧算扇区扫描时长。都按键读，本地表里没有抄数，不按条登记。
- 更正：#33 的回复说它 vendor 的文件里 survey "从 14 条减到 3 条"，漏数了 `frontend60.yaml` 的 2 条，应为 16 → 5（少 11 条不变）。

### #33（mmw60_trx 请求）：DMG / EDMG 的 LDPC 与编码、扩展 SC MCS、控制 PHY 与扇区扫描
- 标准本身不能读，全部取自公开文件，用户对照 IEEE 802.11-2024 逐行核对一致（K1–K11）：TGad 采纳的规范文本 11-10/0433r2；REVmc 的 11-16/0233r0（扩展 SC MCS）；TGay 的 SFD 11-15/1358r9、11-16/1495r1，已采纳的 17/1061r1（动议 #264）、17/0214r1（动议 #178）。表格从 docx 逐格取，公式是嵌入图片、渲染出来读。
- 新增 12 条（11 spec、1 derived）：
  - `dmg.ldpc_matrices`：码长 672、Z = 42，码率 1/2、5/8、3/4、13/16 的基矩阵（-1 为零块）；
  - `dmg.data_encoding`：扰码 x⁷ + x⁴ + 1（周期 127，初值 7 位在头部），SC 与 OFDM 的码字数与填充公式；
  - `dmg.sc_mcs_extended`：MCS 9.1、12.1–12.6 的调制、码率、速率（2695 … 8085 Mb/s）；`dmg.ldpc_r7_8_punctured`：这几档的 7/8 是 13/16 码打掉前 48 个校验位（624 / 546）；
  - `dmg.control_phy`（STF 5120 码片、CEF 1152、头部 40 位、DBPSK、Ga32、等效 1/2）与 derived `dmg.control_phy_rate_bps` = 27.5 Mb/s；
  - `dmg.phy_timing`：SIFS 3 µs、SBIFS 1 µs、BRPIFS 20 µs、slot 3 µs、控制 PHY 前导 3564 ns 等；`dmg.ssw_frame`：SSW 帧 26 字节、SSW 字段 1 / 9 / 6 / 2 / 6 位；
  - `edmg.ldpc_672_r7_8`（588 信息位的新 7/8 码）、`edmg.ldpc_1344_lifting`（1344 码长的提升矩阵，7/8 作用于 3/4 并两两合行）、`edmg.sc_encoding`（码率表、N_CBPB、N_BLKS）、`edmg.short_ssw`（48 位）。
- 新测试 `test_the_ldpc_tables_agree_with_each_other`：EDMG 提升矩阵的 -1 与 DMG 基矩阵的零块逐格相同；672 位 7/8 矩阵等于 3/4 矩阵第 1+3、2+4 行之和。两份文件相隔六年，互相印证。
- 没有做的：EDMG 的最低灵敏度在公开材料里没有（TGay CID 1620 的解决方案只补了 EVM）；EDMG OFDM 的填充规则没找到；BRP / TRN 单元长度（mmw60 写的"如顺手"）这次没做。
- 修正（PR #35 合并之后）：`dmg.phy_timing` 的 `rifs_s`、`sifs_s`、`sbifs_s`、`brpifs_s`、`slot_s` 原写成 `1e-06` 这样没有小数点的指数式，PyYAML 按 YAML 1.1 读成字符串；改写成 `1.0e-06` 等，值不变。新测试 `test_no_number_in_exponent_form_was_read_as_text` 扫全表守着。
- 共享表 146 条：spec 125、survey 6、derived 15。账本新增 12 个键，记 `added=unreleased`。

### 第 7 批：能用公开材料核的 survey
- 放行 www.ecfr.gov（环境 "rf design"，用户批准）。
- **`fcc15255.*` 4 条** → spec（值不变）：读 eCFR 上 47 CFR §15.255 的现行条文（2026-11-12 版）。频段 57–71 GHz 在节标题与 (c) 首句；平均 40 dBm、峰值 43 dBm 在 (c)(1)(i)。迁入时 cite 写的 "(a)" 在现行条文里讲的是卫星，出处已改正。同一节 (c)(2) 有雷达类器件的限值，记进 ROADMAP。
- **`liu2025.per_target`** → spec（值不变）：arXiv v1 第 V 节原句 "the SNR required to achieve the specified PER (10−2 )"。顺带更正 `liu2025.k_threshold` 的 note：#26 时写"arXiv 版只写 the 1250 KHz"是错的，v1 也写了 "4 × 312.5 KHz"。
- **802.11 的 4 条** → spec（值不变），读 mentor 上的公开文件，用户对照标准核对一致（标准本身因许可不能读）：
  - `ieee80211ac.n_sd`：TGac 框架 11-09/0992r21（20 / 40 MHz 与 11n 相同；80 MHz 3 DC、11 个边带空、8 导频；160 = 2 × 80）、TGn 联合提案 11-05/1102r4（52、108）、TGax 11-15/0330r5（"11ac 80 MHz … payload 234 data, 8 pilots"）；
  - `ieee80211be.n_sd`：TGbe 框架 11-19/1262r23 的 Nsd_total 表（2×996 1960、4×996 3920、484+996 1448）与 11-15/0330r5 的 234；
  - `ieee80211be.ldpc_tone_mapping_distance`：TGax 框架 11-15/0132r17 Table 6（242 / 484 / 996 = 9 / 12 / 20）与 996 段的 D_TM = 20，TGbe 框架 "Existing RUs: identical to 802.11ax"；
  - `ieee80211.ldpc_ppdu_encoding_thresholds`：TGn 11-05/1102r4 Table 13（912 / 1464 / 2916）与步骤 (d) 的判据（0.1 / 1.2 / 0.3，公式图渲染出来读）。
- **ADC survey**：新增 `adc_survey.ti_sar_ge40gs_4to7nm`（spec）：Murmann ADC survey 2026-08-01 版里 ≥ 40 GS/s、4–7 nm 的 6 行时间交织 SAR（FOMW_hf 67.00 / 74.63 / 38.36 / 74.85 / 120.19 / 42.98 fJ）。两条统计改成由它复算的 derived（`CORRECTED`，测试允许改成 derived）：
  - `adc_survey.walden_fom_fj` = 70.815（迁入时 70：Halo_Serdes 把中位数 70.8 取了整）；
  - `adc_survey.walden_fom_range_fj` = [38.36, 120.19]（迁入时取到 0.1）。
- 还剩要用户下载的：Horowitz ISSCC 2014、ISCAS 2015 的 60 GHz 接收机、Okada JSSC 2013（实验室网站只有题录）、DeepScaleTool（ISCAS 2021）。
- 共享表 134 条：spec 114、survey 6、derived 14。账本新增 1 个键，记 `added=unreleased`。

## 0.5.0 —— 里程碑 2 续：车辆与角反射器、窗函数、Liu 2025 刊出版、802.15.3c 模型与 802.11ad / ay 的 PHY 数（2026-11-16）

版本号随 `__init__.py` 变；`reader.py` 没动。共享表 133 条（0.4.0 是 102 条）：spec 104、survey 17、derived 12。

- **`mmw60_trx` 需重新 pin**：它 vendor 的文件里只有 `__init__.py`（版本号）变了；它的数据文件在 #29 里已 pin 到 `3123b65`，之后没动。
- fmcw_radar（`f87cc9b`，#19）、d2d_link（`bbc0ccb`，#2）vendor 的文件在各自 pin 之后都没动，也都不 vendor `__init__.py`，不用为 0.5.0 重新 pin。三个库的数据都已在各自的 issue 里验收。
- 新数据文件：`data/windows.yaml`（`harris1978.*`）、`data/ieee802153c.yaml`（`tg3c.*`）。账本新增 31 个键（车辆与角反射器 4、窗函数 5、Liu 2025 刊出版 4、tg3c 4、dmg 5、edmg 9），记 `added=0.5.0`。
- 测试机制：`tests/test_extraction.py` 新增 `CORRECTED`（迁入条目按原文改值）；`RECOMPUTE` 支持表格逐列比。
- 许可：IEEE 802.11-2024（及 GET 计划里同类的 IEEE 标准）禁止输入 AI，与 UCIe 规范一样不读；802.11 的数改从 mentor.ieee.org 的公开提案取，用户对照标准核对。

### 验收：#29（mmw60_trx 重新 pin 到 `3123b65`）
- mmw60_trx 在 mmw60_trx#49 合并 `29eb6fe`（重新 pin 的提交 `2400c5b`，只做 pin、没接线）。9 个 vendor 文件去掉出处头后与 `3123b65` 逐字节相同，本库本地跑它的 `vendor_check --strict` 这 9 个都是 verbatim；它带齐 sibling 是 250 verbatim、0 skipped。
- 指纹：本库在本地对 `e662238`（父提交）与 `2400c5b` 各录一次（`MMW60_NO_JIT=1`），69 个值逐位相同。它的合并表 157 → 171 条（多出 14 条 `dmg.*` / `edmg.*`），未核实 22 → 20。它报 pytest、ruff 绿。
- 它手算核过 Δf、355 = 336 + 16 + 3、GI 样本数、OFDM MCS 1 与 SC MCS 21 的速率、信道间 DC 偏移每档 0.46875 MHz；可见变化只有示例 08 里 `dmg.sensitivity_assumptions` 的标签从 survey 变成 spec。EDMG 灵敏度它第一轮不用，要按距离换算时在本地写 assumed。`ay_ofdm` / `ay_sc` 接新键另开 PR。

### #29（mmw60_trx 请求）：802.11ad（DMG）/ 802.11ay（EDMG）单信道 PHY 的数
- **IEEE 802.11-2024 不能用**：用户经 IEEE GET 计划下载后，许可条款禁止把它输入 AI 系统（与 UCIe 规范同类）。本库不读标准，只读公开文件，再请用户对照标准核对（用户只回报哪几行对不上，没把标准内容发给本库）；2026-11-16 核对全部一致。
- 读的公开文件（PDF 只放本地）：TGad 采纳的完整提案规范文本 IEEE 802.11-10/0433r2；R&S 白皮书 1MA220_3e（2017，Table 4-1 转引 IEEE 802.11-2016 第 20 章；为取它在环境里放行了 scdn.rohde-schwarz.com，用户批准）；TGay 的 11-17/0597r1、11-17/0628r1、11-17/0909r0、11-15/1358r9（SFD）、11-18/0713r3、11-18/1152r0。采纳它们的动议号读自 TGay 动议汇编 11-17/0186r37（2020-12，最终版）。
- 新增 14 条（12 spec、2 derived）：
  - DMG：`dmg.phy_params`（2.64 GHz / 1.76 GHz、336 + 16 + 3、GI 48.4 ns、导频 ±10…±150、SC 块 64 + 448）、`dmg.sc_mcs`（MCS 1–12）、`dmg.ofdm_mcs`（13–24）、`dmg.tx_evm_db`（MCS 0–24 与扩展 9.1、12.1–12.6）、`dmg.rx_sensitivity_dbm`（MCS 0–31，判据 PER 1% / 4096 字节）；
  - EDMG（NCB = 1）：`edmg.ofdm_params`（GI 18.18 / 36.36 / 72.72 ns）、`edmg.ofdm_pilot_tones_ncb1`（导频位置随信道变，含信道 1–8 的中心频率与 DC 偏移）、`edmg.ofdm_pilot_values_ncb1`、`edmg.ofdm_mcs`（MCS 1–20 与 EVM）、`edmg.sc_params`（1.76 GHz、512 码片块、GI 32 / 64 / 128）、`edmg.sc_mcs`（MCS 1–21 与 EVM）、`edmg.sc_mcs_variants`（π/2-8PSK、π/2-64NUC）；
  - derived：`edmg.ofdm_rate_mbps`、`edmg.sc_rate_mbps`（单流速率，短 / 普通 / 长 GI），在 `RECOMPUTE` 里由上面的条目复算；`test_rule2` 的比较改成表格逐列比。
- 迁入的两条 survey 改成 spec（`VERIFIED`，值不变）：`ieee80211ay.channel_centres_ghz`（11-17/0597r1 Table 2）、`dmg.sensitivity_assumptions`（11-10/0433r2 21.3.3.8 原句"assumes 5 dB implementation loss and 10 dB noise factor"，迁入时是二手转引）。
- **发现**：
  - 2010 年的 TGad 提案文本与 2016 年标准（经 R&S）的 EVM 不同：SC MCS 1–12 几乎每档都改了，OFDM MCS 22、24 两档也改了；灵敏度只差 MCS 2（−67 → −66）。本库取 R&S 的值，note 记旧值。
  - EDMG 的 MCS 表在 TGay 里改过两次：OFDM 从 19 档（SQPSK / QPSK）到 20 档（DCM BPSK / DCM QPSK，加 64-QAM 1/2），SC 从 20 档到 21 档（加 π/2-BPSK 7/8 与 64-QAM 1/2）。本库按最后被采纳的 2018 年文本。
  - EDMG 的接收灵敏度在公开材料里没找到：TGay 有评论（CID 1620）要求补上灵敏度与 EVM，被采纳的解决方案 18/0713r3 只补了 EVM。没有建条目。
- 共享表 133 条：spec 104、survey 17、derived 12。账本新增 14 个键，记 `added=unreleased`。

### 验收：#26（mmw60_trx 重新 pin 到 `7aae876`）
- mmw60_trx 在 mmw60_trx#37 合并 `121b612`（重新 pin 的提交 `4d018e5`），vendor 9 个文件，比原来多了 `data/ieee802153c.yaml`。9 个文件去掉出处头后与 `7aae876` 逐字节相同，本库本地跑它的 `vendor_check --strict`：这 9 个都是 verbatim（另 241 个因本地缺它的其它 sibling 跳过）；它自己带上三个 sibling 跑：250 verbatim、0 skipped。
- 指纹：本库在本地对 `5e474e7`（父提交）与 `4d018e5` 各录一次（`MMW60_NO_JIT=1`），69 个值逐位相同；两边同有一项因没装 numba 报错。它的合并表 147 → 155 条（多出 4 条 `liu2025.*`、4 条 `tg3c.*`），未核实 43 → 22。它报 pytest、ruff 绿。
- 它有两条本地 note 点名 `tg3c.*`（`assumed.pn_apply_sides` → `tg3c.pn_model`、`tg3c.pn_psd0_examples_dbchz`；`assumed.pa_obo_reference` → `tg3c.pa_modified_rapp_shape`），由它的守卫核对键名，所以 vendor 了新文件。
- 它撤回了"0396 的拟合与 TGad 那颗是同一颗 PA"的判断，在它的 `cairn/spec-sources.md`、`cairn/external-validation.md`、ROADMAP C4 与示例 12 的说明里追加更正；0396 印刷的公式缺指数也记进了它的 `cairn/spec-sources.md`。

### #26（mmw60_trx 请求）：Liu 2025 刊出版，及它引的两份 IEEE 802.15 文件
- 用户从 IEEE Xplore 下载了刊出版（IEEE Commun. Mag. 63(3), pp. 69–75, 2025-03, doi 10.1109/MCOM.002.2400059），两份 802.15 文件取自 mentor.ieee.org（公开）。PDF 只放本地。
- `liu2025.*`：21 条对上刊出版，survey → spec。
  - 18 条值不变（`VERIFIED`）：TABLE 2 各行（MCS、PPDU、信道、1T1R、73.44 GHz、4096 bytes、40 ppm、相噪 1 MHz / 100 MHz / −93 dBc/Hz、OBO 8 dB）与 Simulation Configuration / Results 的 ±625 / ±156.25 kHz、±2.94 MHz、5.88 MHz、4.7，Introduction 的 14 GHz。
  - **3 条按刊出版改了值**（新的 `CORRECTED` 类，`tests/test_extraction.py`）：
    - `liu2025.table1_scs_hz` 16× 一列 1.25 MHz → **5 MHz**（刊出版三列都以 802.11ac 为基准，arXiv 版那一列是 802.11be）；
    - `liu2025.table1_bandwidth_hz` 16× 一列去掉 5120 MHz，最高 2560 MHz；
    - `liu2025.receiver_cfo_statement`："…for CFO and PN" → "…for CFO and used phase tracking only on the receiving end"（相噪在接收端做了相位跟踪）。
  - `liu2025.per_target` 仍是 survey：刊出版没有"specified PER (10^-2)"这句，note 写明。
  - 新增 4 条 spec：`liu2025.table1_idft_period_s`（800 / 400 / 200 ns）、`liu2025.table1_idft_size`（64/128/256/512）、`liu2025.cfo_algorithm_statement`（Discussion："CFO 估计补偿是算法问题"）、`liu2025.mlo_bf_training_statement`（60 GHz 扇区扫描可由 sub-7 GHz 触发、反馈）。
- 新数据文件 `data/ieee802153c.yaml`，前缀 `tg3c.*`，4 条 spec：
  - `tg3c.pn_model`：802.15-06-0477 slide 9 提出的 1 极点 1 零点模型，PSD(0) **−87** dBc/Hz、fp 1 MHz、fz 100 MHz；
  - `tg3c.pn_psd0_examples_dbchz`：slide 10 的四档示例 −96 / −93 / −90 / −87。Liu 的 −93 是其中一档，不是 0477 提出的值；
  - `tg3c.pa_modified_rapp_shape`：slide 5 的修正 Rapp 公式。**原文没给参数**（slide 13 自己也这么说），所以 Liu 的"modified Rapp model [15]"在 [15] 里查不到参数；
  - `tg3c.pa_ghorbani_nec_gaas`：802.15-06-0396 slide 10 的 NEC GaAs pHEMT 60 GHz PA Ghorbani 拟合（x1–x4 = 10 / 0.71 / 4.66 / 0，y1–y4 = −5.4×10⁴ / 4 / 2980 / 0.11），slide 8 的输入 P1dB −11 dBm。
- **发现**：
  - 0396 slide 10 印的 Ghorbani 公式分子少了指数。按印的式子，u = 0.3 V 处 AM-PM 是 −644°；分子写成 x1·u^x2、y1·u^y2 才与图上的拟合曲线相符（1.43 V、−17.4°）。
  - mmw60_trx 猜 TGad 的修正 Rapp 参数（g 4.65、α 2560、β 0.114）与这组 Ghorbani 参数是同一颗 PA 的拟合。复算不支持：几个相近的数在两个模型里是不同位置的参数；TGad 的 CMOS PA 在 0.58 V 饱和、AM-PM 为正（u = 0.3 V 时 +13.9°），NEC 的 GaAs PA 约 1.5 V、−17.4°。
- 共享表 119 条：spec 90、survey 19、derived 10。账本新增 8 个键，记 `added=unreleased`。

### 里程碑 2 第 4 批（续）：乘用车 RCS 与三面角反射器
- 放行 rosap.ntl.bts.gov 与 www.osti.gov（环境 "rf design"，用户批准），取到两份公开的政府报告。
- **乘用车**：NHTSA DOT HS 813 648（2025-01）。报告用两颗 76–77 GHz 车载雷达，按 ISO 19206-3:2021 的方法测了一个乘用车替身和轿车、两厢、MPV、SUV、轻卡；它转引了 ISO 的 RCS 边界，乘用车都落在边界内。新增：
  - `target_rcs.iso19206_3_car_rear`（spec）：车尾直线接近，40 m 以外平均 20 dBsm、上下各 10 dB，更近按 0.013 dB/m² ·(D − 40 m)² 下降；
  - `target_rcs.iso19206_3_car_30m`（spec）：30 m 一周各视角的上下界（车尾 2–25、车头 1–19、侧面 13–30 dBsm）；
  - `target_rcs.iso19206_3_car_rear_far_lower_dbsm`（derived）= 20 − 10 = 10 dBsm，在 `RECOMPUTE` 里复算。

  fmcw_radar 原记的乘用车 10 dBsm 正好是这条带子的下界，中心是 20 dBsm。ISO 19206-3 本身要购买，没读，读的是 NHTSA 报告里转引的表。
- **三面角反射器**：Sandia SAND2008-0396（A. W. Doerry，2008）。`target_rcs.trihedral_peak`（spec）：三角形 4πa⁴/(3λ²)、方形 12πa⁴/λ²、四分之一圆 15.6a⁴/λ²，a 是内棱长，峰值方向与每块板成 35.26°。用原文 Table 1 复核到 0.1 dB 以内。
  - **发现**：fmcw_radar 原记"10 cm 边、60 GHz、约 20 dBsm"，按三角形的式 1 实为 12.2 dBsm；接近 20 dBsm 的是方形（21.8 dBsm）。反射器尺寸与形状是用的人自己定的，本表只登记公式。
- 共享表 106 条：spec 56、survey 40、derived 10。账本新增 4 个键，记 `added=unreleased`。

### 验收：fmcw_radar#19（乘用车 RCS、角反射器、4 条窗函数）
- fmcw_radar 合并 `4495310`（0.2.13），pin `f87cc9b`，多 vendor `data/windows.yaml`。6 个文件去掉出处头后与 pin 逐字节相同，`vendor_check --strict` 里都是 verbatim。它报测试 203 个，CI 3.10–3.13 绿。
- 登记 5 条引用（它表里这 5 条原是 survey）：
  - `target_rcs.iso19206_3_car_rear_far_lower_dbsm` = 10.0（它标 derived；它的场景都在 15 m 以内，ISO 中心在那里只有 4–12 dBsm，所以取下界不取中心 20）
  - `harris1978.rect#bw_3db_bins` = 0.89
  - `harris1978.hann#bw_3db_bins` = 1.44
  - `harris1978.hamming#bw_3db_bins` = 1.3
  - `harris1978.blackman#bw_3db_bins` = 1.68（它 cite 里的 "exact" 已改掉）
- 角反射器它保持 20 dBsm，改记成自己的 assumed：15.6 cm 三角形三面角（60 GHz；77 GHz 档相当于 13.8 cm），cite 指向 Doerry 式 (1) 与 `target_rcs.trihedral_peak`。不是引用，不登记；原 cite 的"10 cm、~10² m²"已更正。
- 指纹：`0d32179` 对 `4495310` 2035 个值逐位相同，本库在本地重跑复核过。它的表现在 assumed 25、spec 11、derived 3，**survey 0**：迁移时它自己表里的 14 条 spec / survey 全部了结（13 条经登记的引用读本库，角反射器归它自己）。
- 它记下的后续（它的 ROADMAP P1 #5）：目标 RCS 是常数，不随距离、视角、频段变（示例 05 的车在 5.3 m，按 ISO 中心约 4.3 dBsm，比它低约 5.7 dB；同一个三面角 77 GHz 比 60 GHz 多 2.17 dB）。要按"种类 + 尺寸 / 视角"算时它再来对接。

### 里程碑 2 第 4 批（完）：窗函数（Harris 1978 表 I）
- 用户从 IEEE Xplore 下载 F. J. Harris, Proc. IEEE 66(1), 1978。新数据文件 `data/windows.yaml`，前缀 `harris1978.*`，一个窗一条（spec），value 是表 I 的一整行 10 列（最高旁瓣、衰减速率、相干增益、等效噪声带宽、3-dB 宽、扇贝损失、最坏处理损失、6-dB 宽、75 % / 50 % 重叠相关）：
  - `harris1978.rect`、`harris1978.hann`（表里的 cos^α α = 2）、`harris1978.hamming`、`harris1978.blackman`：3-dB 宽 0.89 / 1.44 / 1.30 / 1.68 bins，等于 fmcw_radar 本地表里的 4 个数；
  - `harris1978.exact_blackman`：3-dB 宽 1.52。
- 按原文的窗定义（DFT-even，即 scipy 的 `sym=False`）逐列数值复算：矩形、Hann 全部相符，Hamming 只有扇贝损失差 0.03 dB（表 1.78，复算 1.75；表自己的最坏处理损失 3.10 按 1.75 算才对得上）。
  - **Blackman** 只有两列宽度不符：3-dB 宽复算 1.644（表 1.68），6-dB 宽 2.299（表 2.35）；其余 7 列相符。
  - **Exact Blackman** 一行与原文自己的系数（式 (31a)）几乎每列都不符：旁瓣 −68.2 dB（表与正文 −51）、相干增益 0.427（原文说这类窗的相干增益就是 a0 = 0.4266，表 0.46）、3-dB 宽 1.609（表 1.52）。照原文登记，note 写明不要当这个窗的性质用。
  - **发现**：fmcw_radar 的 `window.blackman_3db_bins` 在 cite 里写成 exact Blackman，它的值 1.68 与它的代码（scipy blackman，0.42 / 0.5 / 0.08）都是 Blackman 一行。
- 共享表 111 条：spec 61、survey 40、derived 10。账本新增 5 个键，记 `added=unreleased`。

### 验收：mmw60_trx#27（0.4.0）
- mmw60_trx 合并 `5de5b3a`，pin `8e5f2e2`（0.4.0）。8 个 vendor 文件去掉出处头后与 pin 逐字节相同，`vendor_check --strict` 无 stale。
- 指纹（b16b6a0 对 5de5b3a，69 个值）逐位相同。`all_entries()` 130 → 137，多出的正是 7 条 `pa60.*`；未核实仍是 42。它的 spec 相关测试 15 过 2 跳过。
- 它改了两处文档的文字：`cairn/comparison-table.md` 注明 7 行已读原文、[1] 的 9.0 dB 原作者归因于偏置、正常偏置里最软约 5.6–6.0 dB、[11] 是 48 / 52 GHz；`cairn/spec-sources.md` 追加更正。它另把"示例 09 的 3.3 dB 中位数包括了 [1] 与 [11]"记进自己的 ROADMAP C10。

### 答复：#22（d2d_link 请求原始 BER 的速率区间条目）
- 不加。公开材料里的 BER 表只列离散速率（4 / 8 / 12 / 16 / 24 / 32 Gb/s），UCIe 的速率本身就是这 6 档，28 GT/s 不是它的工作速率；1.1、2.0、4.0 白皮书与教程概览篇也没有按区间给 BER。眼罩能有 `@24-32` 区间条目，是因为原文眼罩表的表头就写着 "24-32Gb/s"。把空档填成 1e-15 是推断，共享表不收（铁律 2）；d2d_link 若要按邻档判，应作为它自己本地表里的 assumed。

## 0.4.0 —— 里程碑 2：PA、TDC、UCIe、大气与行人 RCS 对上原文（2026-11-14）

版本号随 `__init__.py` 变；`reader.py` 没动。共享表 102 条（0.3.0 是 84 条）：spec 53、survey 40、derived 9。

- **`mmw60_trx` 需重新 pin**：它 vendor 的文件里变了 `__init__.py`（版本号）与 `data/pa60.yaml`（第 1 批新增 7 条、`pa60.eumc2011_table1` 的 note）。读到的已有的数一个不变，它的 `all_entries()` 会多 7 条。
- fmcw_radar 已在 [#17](https://github.com/alexyudragonsword-collab/fmcw_radar/issues/17) 里 pin 到 `e49979f`，d2d_link 已在 [#2](https://github.com/alexyudragonsword-collab/d2d_link/issues/2) 里 pin 到 `bbc0ccb`（都已验收）。它们 vendor 的文件之后都没动，也都不 vendor `__init__.py`，不用为 0.4.0 重新 pin。
- 新数据文件：`data/atmosphere.yaml`、`data/radar_targets.yaml`、`data/adpll60.yaml`、`data/tdc.yaml`。账本新增 18 个键（大气 5、行人 RCS 1、PA 7、ADPLL 1、TDC 2、UCIe 2），记 `added=0.4.0`。

### 验收：d2d_link#2（UCIe 第 3 批）
- d2d_link 从 `0cbd4e9` 快进到 `d5d34a6`（0.17.0），5 个提交：重新 pin `bd1e087`，再按 issue 的 4 点各一个提交。3 个 vendor 文件去掉出处头后与 `bbc0ccb` 逐字节相同，`vendor_check --strict` 里它们都是 verbatim。它的测试 267 个通过、4 个跳过。
- 指纹逐个提交复核（3597 个值）：重新 pin、眼罩标注（第 1 点）、TX 摆幅文档（第 3 点）、QDR 显示（第 4 点）都逐位不变；只有 BER 一个提交（第 2 点，`f868f3c`）动了 974 个值，全在统计引擎的眼、BER、采样相位和随之变化的游标、时域样本上。那个提交在 `src/` 下只改了垫片里用 `ref` 展开 `ucie.raw_ber_by_rate` 的 23 行。
- 解析出的 BER 目标：表里 12 格（2 种封装 × 6 个速率）逐格与 `ucie.raw_ber_by_rate` 相同；5 个内置配置（都是 32 GT/s）从 1e-27 变成 1e-15。表外速率退回 1e-27。
- 它的处理：眼罩保留"含抖动的眼对眼罩"的比法，在报表里写明比规范更严；BER 按表取（32 GT/s 的余量 x1 +0.091 → +0.205，x5 耦合 −0.121 → −0.010 仍不过）；TX 0.4 V 保留为最坏情况的默认值；QDR 有了出处，并修了把 QDR 印成"16 GHz DDR"的显示错误。它也把规范的许可约束写进了自己的 AGENTS 与 CONTRIBUTING。

### 验收：fmcw_radar#17（TDC 分辨率）
- fmcw_radar 合并 `0d32179`，pin `e49979f`，多 vendor `data/adpll60.yaml`。5 个文件去掉出处头后与 pin 逐字节相同，`vendor_check --strict` 没有 stale。它的测试 200 个通过、2 个跳过。
- 登记 1 条引用：`adpll60.wu_jssc2014_tdc#tdc_res_s` = 1.22e-11（60 GHz 档；77 GHz 档仍是它自己的 5 ps 占位，不读本库）。
- 指纹：相对 `ffc703e` 动了 720 / 2035 个值（值的总数随检出的鬼目标变多）。在 `ffc703e` 上只改这一个数、用它的工具重新导出时钟剖面：剖面与它提交的逐字节相同，2035 个值与 `0d32179` 逐位相同，变化全部来自这一个数。
- **它报回的后果**：步长 5 → 12.2 ps 后，1 ps 的 TDC 抖动只有 0.08 LSB，打不散周期性量化误差。默认 60 GHz 配置下每帧检出 2.75 个鬼目标（原来 0），ISLR −28.6 → −22.6 dB。扫抖动 1 / 1.8 / 2.44 / 3 ps 得每帧 2.75 / 2.08 / 0.92 / 0.16 个。TDC 自身抖动的出处因此直接决定它的鬼目标结论，见 ROADMAP 第 2 项。

### 验收：mmw60_trx#25、fmcw_radar#15
- mmw60_trx 重新 pin 到 0.3.0：合并 `b16b6a0`。
  - 8 个文件去掉出处头后与 `9a443ba` 逐字节相同。
  - 指纹在 97353e0 与 b16b6a0 之间 69 个值逐位相同。
  - `all_entries()` 130 条，未核实 42 条。
- fmcw_radar 改成引用 3 条（选了只算氧气）：合并 `ffc703e`，pin `dfaa36b`。
  - 4 个文件逐字节相同。
  - 指纹对 79d040a 动了 319 / 1979 个值。在 79d040a 上只把两个氧气数换成新值，1979 个值就与 ffc703e 逐位相同，所以全部变化都只由这两个数引起。
  - 登记 3 条引用：
    - `itu_p676.gamma_o_dry_sea_level#db_per_km@f_ghz=60` = 14.651
    - `itu_p676.gamma_o_dry_sea_level#db_per_km@f_ghz=77.5` = 0.091
    - `target_rcs.deep2019_pedestrian_77g#co_pol_min_dbsm` = -10.0
  - fmcw 自己加了第四个标签 derived（必须带 upstream，note 写公式）。氧气两条标 derived，人体 RCS 标 spec。

### 里程碑 2 第 3 批：UCIe 对上联盟公开的教程与白皮书
- **UCIe 规范本身不能读**：规范下载页的最终用户许可协议禁止把规范（全部或部分）输入任何 AI 系统，包括用它分析、解读或提取。本库因此不读规范，读联盟公开的两份材料：Hot Chips 2023 的 UCIe 教程 "Electrical, Form-Factor, and Compliance"（slides 52–81）与 2022 年 2 月的 UCIe 1.0 白皮书 "Building an open chiplet ecosystem"（为此在环境 "rf design" 里放行了 www.uciexpress.org、uciexpress.org、hc2023.hotchips.org、www.hc2023.hotchips.org，用户批准）。
- `data/ucie.yaml` 16 条里 15 条值与原文相同，由 survey 改为 spec（`VERIFIED`），值和单位一个不变：速率、前向时钟、两条 BER、三条眼罩、TX 摆幅、两种封装的凸点间距 / reach / 宽度、先进封装的修复方式。`ucie.standard.lane_repair` 仍是 survey：原文只写降宽，没写降到 x8；它的 note 写明读到了什么（`CHANGED` 一次替换）。
- 新增 2 条 spec：`ucie.raw_ber_by_rate`（分速率、分封装的原始 BER 表）、`ucie.advanced.spare_lanes_per_32` = 2。
- **发现**（写进各条 note）：
  - 三条眼罩（40 mV；0.75 UI @ 4–16 Gb/s；0.65 UI @ 24–32 Gb/s 开均衡）是**信道合规的眼罩**：用无噪声、无抖动的行为级 TX / RX 模型仿真信道，不是收端含抖动的眼图规格。d2d_link 的判定落在 0.65 UI 上，若把它当成含抖动的收端判据，就比原文更严。
  - **原始 BER 分速率**：1e-27 只到先进封装 12 Gb/s、标准封装 8 Gb/s，更高速率是 1e-15，靠 CRC 与重传。迁入时 cite 说 2022 白皮书有"BER < 1e-27"，那份白皮书里没有这句。
  - TX 摆幅 0.4 V 是**最小值**，不是标称值；另建议最高 < 0.85 V。
  - 前向时钟：每个速率都有时钟 = 速率 / 2 一档，24 / 32 GT/s 另有速率 / 4 一档。
  - 先进封装每 32 条数据通道 2 条备用，x64 模块即 4 条。
- 共享表 102 条：spec 53、survey 40、derived 9。账本新增 2 个键。

### 里程碑 2 第 2 批：60 GHz ADPLL 的 TDC
- `data/adpll60.yaml`（新，前缀 `adpll60`，没有库 vendor 它）：`adpll60.wu_jssc2014_tdc`（spec，Wu、Staszewski、Long，JSSC 2014）。TDC 平均时间分辨率 12.2 ps（1.2 V；字段 `tdc_res_s` 按秒记为 1.22e-11，fmcw_radar 按秒读，引用不做换算），100 MHz 参考；按原文公式 ℒ = (2π)²/12 · (Δtres/TV)² / fR，60 GHz 下理论带内相噪 −78 dBc/Hz（复算 −77.54），实测 −77 dBc/Hz（环路带宽约 1.5 MHz），由 TDC 量化主导。
- **原文没有给 TDC 自身的输入参考抖动**：fmcw_radar 的两个占位里，`tdc_res_s`（5 ps）有原文数 12.2 ps 可引，`tdc_jitter_s`（1 ps）没有。摘要的 590.2 fs 是合成器输出的积分抖动，不是 TDC 的。
- 更正：原文清单说这篇在 TU Delft 机构库有免费全文，实际那条记录只有元数据。
- 又读了 Wu 文引的 TDC 原文 [23]（Staszewski et al., TCAS-II 2006，90 nm GSM 用）：分辨率 17–21 ps、INL < 0.7 LSB，也没有 TDC 自身的抖动。没有库读这些数，不建条目，只记在 `cairn/Reference/README.md`。
- `data/tdc.yaml`（新，前缀 `tdc`，没有库 vendor 它）：读了 Wu 文 [35] Henzler et al., ISSCC 2008（90 nm 局部无源插值 TDC）。`tdc.henzler_isscc2008`（spec）：分辨率 4.7 ps（1.2 V），单次精度 0.7 LSB（反复测同一间隔时输出码字的标准差），INL ±1.2、DNL ±0.6 LSB。`tdc.henzler_isscc2008_single_shot_s`（derived）= 0.7 × 4.7 ps = 3.29e-12 s，在 `RECOMPUTE` 里复算。它是能找到的唯一一个 TDC 自身随机误差的量级，但结构不同、含离散化与测试脉冲的抖动，note 写明是上界量级。

### 里程碑 2 第 1 批（部分）：Asada Table I 的 7 行对上原文
- 用户从 IEEE Xplore 下了 4 篇 ISSCC 文摘，是 Table I 里 Psat − P1dB 的两端（[1]、[13]）与 Psat 的两端（[6]、[2]）。`data/pa60.yaml` 新增 4 条 spec：
  - `pa60.chan_isscc2009`（[1]）：P1dB 2.5、Psat 11.5 dBm，差 9.0 dB；
  - `pa60.lai_isscc2010`（[2]）：0.9 / 1.0 V 两档；
  - `pa60.law_isscc2010`（[6]）：P1dB 18.2、Psat 19.9 dBm，差 1.7 dB；
  - `pa60.tanomura_isscc2008`（[13]）：0.7 / 1.0 V 两档，带汇总表的 ± 范围；
  - `pa60.martineau_isscc2010`（[15]，第五篇，2026-11-14）：1.2 / 1.8 V 两档，P1dB 11.0 / 11.5、Psat 16.6 / 18.1 dBm，差 5.6 / 6.6 dB；
  - `pa60.kuo_mwcl2009`（[9]，2026-11-14）：1.8 / 2.4 / 3 V 三档，差 3.5 / 4.5 / 6.0 dB，漏压越高压缩越平缓；
  - `pa60.jin_esscirc2007`（[11]，2026-11-14）：Psat 8、P1dB 5 dBm，差 3.0 dB，**但在 48 GHz 测**；增益峰值 25 dB 在 52 GHz，60 GHz 时只有 11 dB。
- **7 行里 P1dB、Psat、峰值 PAE 都与原文相同**，`pa60.eumc2011_table1` 的值不动。不同之处：
  - 增益有两格不同：[1] 原文表是 15.8（Asada 写 16.0）；[13] 的 15.2 是 0.7 V 的线性增益，同一行另外三格是 1.0 V 的（1.0 V 是 14.3）。
  - [11] 四格都在原文里，但不是 60 GHz 的数：Asada 把 52 GHz 的峰值增益与 48 GHz 的功率扫描放进了 60 GHz 的对比表。原文 Fig. 9 只有 6 个点、间隔 5 dB，增益从最低一点就在下降，正文的 P1dB 5 dBm 在图上读不出来。
  - [13] 那格 15.2 的来路：Kuo（[9]）的对比表把 Tanomura 写成 15.2 / 10 / 11 / 8.2 / 150 mW / 1 V，与 Asada 一行完全相同，看来是从这里转抄的。
  - [2] 原文前后不一：正文与题名是 Psat 17.9 / OP1dB 15.4 dBm、PAE 11.7 %，它自己的汇总表是 17.7 / 15.1、11.1 %。Asada 抄的是汇总表，条目两套都记。
- **发现**：Table I 里唯一接近 TGad Rapp 9.5 dB 的 [1]（9.0 dB），原作者自己说 P1dB 偏低可能是各级偏置不当造成的提前压缩。去掉这一行，13 行里最大是 [15] 的 5.6 dB。[15] 的原文读了：这 5.6 dB 是正常的 A 类 cascode 平缓压缩，而且它的 Psat 是功率扫描终点（Pin = 10 dBm）的输出、曲线仍在上升，真实的差只会更大；同一颗 PA 在 1.8 V 时是 6.6 dB。`pa60.eumc2011_table1` 的 note 写明了这几点，并把"本库"改成库名（`CHANGED` 登记）。
- 顺带核了 Asada 参考文献表的两处笔误：[8] 的页码，Lai 与 Law 都写 Bohsali RFIC 2009 pp. 31–34，Asada 写 39–42；[15] 的题名，原文是 "18dBm Power Amplifier"（1.8 V 时的 Psat），Asada 写成 "18 dB"。
- 共享表 97 条：spec 34、survey 55、derived 8。账本新增 7 个键，记 `added=unreleased`。（加上第 2 批：100 条，spec 36、derived 9；账本再加 3 个键。第 3 批后见上面。）

### 里程碑 2 第 4 批（部分）：大气衰减与行人 RCS
- `data/atmosphere.yaml`（新，前缀 `itu_p676`）：ITU-R P.676-13 的逐线法，只录氧气 / 干空气这一支。
  - spec 3 条：Table 1 的 44 条谱线（`itu_p676.oxygen_lines`）、式 (1)–(9)（`itu_p676.method`）、图 1 的条件（`itu_p676.figure1_conditions`）。
  - derived 2 条：
    - 海平面干大气的氧气比衰减 `itu_p676.gamma_o_dry_sea_level`：57 / 60 / 64 / 76 / 77 / 77.5 / 81 GHz 依次为 10.079 / 14.651 / 6.836 / 0.108 / 0.096 / 0.091 / 0.065 dB/km；
    - 峰值 `itu_p676.gamma_o_dry_sea_level_peak`：15.06 dB/km @ 60.81 GHz。

    两条都在 `RECOMPUTE` 里用共享条目复算；与独立实现 itur（P.676-12）一致，到 4 位小数。
  - **发现**：fmcw_radar 记的 77 GHz 氧气衰减 0.4 dB/km 实为总气体衰减（标准大气下氧气 0.098 加水汽 0.251，合计 0.348）。氧气本身在 77–77.5 GHz 只有 0.09–0.10 dB/km。
    - **更正**（fmcw_radar#15 指出）：0.348 是把 1013.25 hPa 当干空气压算的（itur 的 `p` 参数是干空气压，总压 1023.2）。若当总压读，是 0.096 + 0.249 = 0.344。条目只登记干大气，数值不受影响；`itu_p676.gamma_o_dry_sea_level` 的 note 里那句"合计 0.348"等这个文件下次改时注明读法（ROADMAP）。
- `data/radar_targets.yaml`（新，前缀 `target_rcs`）：`target_rcs.deep2019_pedestrian_77g`（spec，arXiv:1910.13706），77 GHz 行人同极化 RCS −10 到 +5 dBsm，交叉极化约低 10 dB。**是射线追踪仿真，不是实测**，note 写明。
- 当时共享表 90 条：spec 27、survey 55、derived 8。账本新增 6 个键，记 `added=unreleased`（发版时换成版本号）。

## 0.3.0 —— 里程碑 2 第一批：TGad 评估方法学对上原文；退役 0.2.0 的别名（2026-11-13）

**下游重新 pin**（铁律 4）：
- `mmw60_trx` 需重新 pin：它 vendor 的 `data/ieee80211.yaml` 里 9 条 `tgad_em.*` 由 survey 改为 spec，并新增 4 条；5 个数据文件删掉了 `aliases:`；`__init__.py` 的版本号变了。**数值一个不变**，指纹应逐位不变。示例 09 期望输出第 15 行打印的 `tgad_em.pa_rapp_p [survey, unverified]` 会变成 spec 标签。它已经不读旧名（#23），别名退役不影响它。
- `fmcw_radar` 需重新 pin：它 vendor 的 `data/frontend60.yaml` 只删了两行别名（它不读那两个旧名），读到的 5 个数不变。可以择机。
- `d2d_link` 需重新 pin：自 0.2.0 起只差 `reader.py` 里删掉的版本号那一行（本版没碰 `reader.py`、`ucie.yaml`）。可以择机。

### TGad 评估方法学对上原文（IEEE 802.11-09/0296r16）
- **为什么**：mmw60_trx 预设 PA 的 AM/PM 至今用的是 TGad EM 的参数，这 9 条原来只读到搜索摘录。放行 mentor.ieee.org 后读了 r16（2010-01-20），并取 r09 对照；公式是 .doc 里嵌入的公式对象，转成 PDF 后渲染第 4–5 页读的。
- 9 条由 survey 改为 spec：`tgad_em.pa_rapp_g` / `pa_rapp_asat` / `pa_rapp_p` / `pa_ampm_alpha` / `pa_ampm_beta` / `pa_ampm_q1` / `pa_ampm_q2` / `pa_model_shape` / `pn_model_shape`，带 quote 与 section。**值、单位都没变**，原来的数和原文逐个相同（g 4.65、Asat 0.58、s 0.81，α 2560、β 0.114、q1 2.4、q2 2.3，两个公式的形状也相同）。`tests/test_extraction.py::VERIFIED` 记着它们。
- 新增 4 条 spec，都是原文写明、而消费方一直标着"原文没说"的：
  - `tgad_em.pn_params`：PSD0 −90 dBc/Hz、fp 1 MHz、fz 100 MHz、PSD(∞) −130 dBc/Hz；
  - `tgad_em.pn_sides`：相噪"modeled at both transmitter and receiver"；
  - `tgad_em.pa_backoff_definition`：回退 = 10·log10(Average TX Power / Psat)；
  - `tgad_em.pa_backoff_recommended_db`：OFDM 8 dB、单载波 0.5 dB。
- 共享表 84 条：spec 23、survey 55、derived 6、assumed 0。

### 退役 0.2.0 的 17 个别名
- 前提：mmw60_trx 已不读旧名（它把 `DeprecatedKeyWarning` 设成了测试错误，#23），fmcw_radar、d2d_link 不读这 17 个键。各数据文件的 `aliases:` 删掉，`keys.lock` 补 `retired=0.3.0`，旧名再读是 KeyError。

### 其他
- mmw60_trx 已重新 pin 到 0.2.0（`e573d4d`；[#23](https://github.com/alexyudragonsword-collab/mmw60_trx/issues/23)，它的合并提交 `97353e0`），读旧键名的调用全部改掉。
- `cairn/Reference/README.md`：原文清单。
  - 已读：TGad EM r16 / r09、Asada EuMC 2011。
  - 待取：按里程碑 2 分批，Asada Table I 转引的 13 篇题名已从它的参考文献表里读出来；ROADMAP 里原来那份"脚本能取"的说法在本环境里有一半不成立，已改。
  - `.gitignore` 加了 `*.doc` / `*.docx`。

- mmw60_trx 已重新 pin 到 0.2.0（`e573d4d`；[#23](https://github.com/alexyudragonsword-collab/mmw60_trx/issues/23)，它的合并提交 `97353e0`），读旧键名的调用全部改掉，`consumers.yaml` 里它的 pin 已更新。fmcw_radar、d2d_link 仍在 `d7b4d1e`，择机重新 pin（见 0.2.0 一节）。

## 0.2.0 —— 17 个旧前缀键改名（2026-11-13）

**下游重新 pin**（铁律 4；`consumers.yaml` 的 `vendored:` 核对）：
- `mmw60_trx` 需重新 pin：它 vendor 的 5 个数据文件里有 17 个键改了名，`__init__.py` 里多了版本号，`reader.py` 少了版本号。旧键名在 0.2.x 仍能读，但会发 `DeprecatedKeyWarning`，读出来的条目 `.key` 是新名，所以示例 08 / 09 打印的键名会变（更正：原写 04 / 08 / 09，04 打印的是 mmw60 本地的键，不在改名之列）；数值不变，指纹应逐位不变。0.3.0 之前要把调用改成新名。见 mmw60_trx 的 issue。
- `fmcw_radar` 需重新 pin：它 vendor 的 `data/frontend60.yaml` 里改名的两条（`rx60.comm_iscas2015`、`antenna60.okada2013_dbi`）它不读，`reader.py` 只少了一行版本号。读到的 5 个数不变，可以择机重新 pin。
- `d2d_link` 需重新 pin：`reader.py` 只少了一行版本号，`data/ucie.yaml` 与 `legacy_keys/d2d_link.yaml` 都没变。可以择机重新 pin。

### 改名（铁律 3，走弃用期）
- **为什么**：这些键的前缀是标签，不是领域；里程碑 2 把 survey 核实成 spec 之后，键名就和标签矛盾了。按 mmw60 迁完、核实轮动这些条目之前的时机做。
- 17 个键：旧名写进各数据文件的 `aliases:`（`since: "0.2.0"`），读取时发 `DeprecatedKeyWarning`；`keys.lock` 里记 `aliased=0.2.0`，至少留到 0.3.0。

| 旧键 | 新键 |
|---|---|
| `survey.horowitz_mult32_pj` / `survey.horowitz_add32_pj` | `horowitz2014.mult32_pj` / `horowitz2014.add32_pj` |
| `survey.walden_fom_fj` / `survey.walden_fom_range_fj` | `adc_survey.walden_fom_fj` / `adc_survey.walden_fom_range_fj` |
| `survey.node_scale_45_to_7nm` | `deepscale.node_scale_45_to_7nm` |
| `survey.n_sd_11ac` / `survey.n_sd_11be` | `ieee80211ac.n_sd` / `ieee80211be.n_sd` |
| `survey.eht_tone_mapper_dtm` | `ieee80211be.ldpc_tone_mapping_distance` |
| `survey.ldpc_ppdu_encoding_thresholds` | `ieee80211.ldpc_ppdu_encoding_thresholds` |
| `survey.rx60_comm_iscas2015` | `rx60.comm_iscas2015` |
| `survey.dmg_sensitivity_assumptions` | `dmg.sensitivity_assumptions` |
| `survey.antenna60_okada2013_dbi` | `antenna60.okada2013_dbi` |
| `derived.cfo_liu2025_hz` | `liu2025.cfo_from_ppm_hz` |
| `derived.k_threshold_stf` / `derived.k_threshold_ltf_only` | `liu2025.k_threshold_stf` / `liu2025.k_threshold_ltf_only` |
| `derived.rapp_p1db_below_psat_db` | `tgad_em.rapp_p1db_below_psat_db` |
| `derived.pa60_rapp_p_asada_eumc2011` | `pa60.asada_eumc2011_rapp_p` |

- 条目里指向旧名的 3 处交叉引用跟着改，登记在 `tests/test_extraction.py::CHANGED`：`adc_survey.walden_fom_fj` 的 note，以及 `liu2025.k_threshold_stf`、`liu2025.k_threshold_ltf_only` 的 cite。值、单位、标签都不变。
- 新前缀 `horowitz2014`、`adc_survey`、`deepscale`、`ieee80211`、`ieee80211ac`、`ieee80211be`、`antenna60`。标签不能再当前缀（`LEGACY_PREFIX_KEYS` 删掉，改成一律禁止）。
- 版本号从 `reader.py` 挪到 `__init__.py`：以后单纯升版本，不会再让只 vendor `reader.py` 的消费方变成"需重新 pin"。

### 三个消费方的迁移验收（2026-11-13）
- mmw60_trx（[#21](https://github.com/alexyudragonsword-collab/mmw60_trx/issues/21)，合并 `b8fc55b`）、fmcw_radar（[#13](https://github.com/alexyudragonsword-collab/fmcw_radar/issues/13)，`79d040a`）、d2d_link（[#1](https://github.com/alexyudragonsword-collab/d2d_link/issues/1)，`0cbd4e9`）都已按 spec_sources@`d7b4d1e` 迁完。本库在各自 main 上独立复核：
  - vendored 文件与 PIN 逐字节相同：8 / 2 / 3 个；
  - 指纹重录逐位相同：68、1979、3597 个值（d2d 补装 scikit-rf 后录全）；
  - mmw60 经垫片读出的 125 条旧条目 `repr` 逐条相同。
- 三份迁移说明删除；fmcw 那 14 条的清单移到 ROADMAP 里程碑 2。
- `consumers.yaml` 加 `vendored:` 一节（铁律 4 的第二种登记）：整份 vendor 的消费方按文件登记（库、pin、文件）。这些文件在某个消费方的 pin 之后改了，CHANGELOG 必须写一行 `` `<库>` 需重新 pin ``（`tests/test_consumers.py` 用 git 历史核对，CI 改成完整检出）。按条连值登记仍只用于在自己表里抄了数的引用（fmcw 的 5 条）。

## 0.1.0 —— 开库：三张表合成一处（2026-11-13）

**为什么**：同一类外部数字散在三个库里各一张表（mmw60_trx 125 条、fmcw_radar 39 条、d2d_link 16 条），表放在某个消费方里，改一次键名就打断别人，核实一条原文也只惠及一个库。

- **读取器** `src/spec_sources/reader.py`：公开名字是 mmw60_trx `mmw60.spec` 的超集（`SpecNumber` 字段、顺序、默认值与校验信息都相同），外加 `ref()`、`aliases()`、`legacy_keys()`、`merge_tables()`、`audit_tags()`。加载器拒绝同一映射里的重复键（`yaml.safe_load` 会静默保留后一个）、未知字段与跨表重复键。
- **数据**按出处的领域分 7 个文件（`AGENTS.md` 有表），共 80 条：spec 10、survey 64、derived 6、assumed 0。
  - 从 mmw60_trx@13024e0b012923071d827cc557b0da5eb9a9b2aa 迁入 63 条：spec 10、survey 48、derived 5，每个字段与源表相等。
  - 留在 mmw60_trx 的 62 条：assumed 56；derived 3（两条用到它的 assumed，一条是它自己示例 03 的读数）；survey 3（`survey.clock_profile_wu19`、`survey.clock_profile_wu19_x10` 指向它仓库里的文件、后者还用了它的 assumed 底噪；`survey.dsp_ip_dpd_poly_p4` 是姊妹库的综合估计）——铁律 2。
  - 从 d2d_link@6789810ccb6328324673222b2f64cc21f748451e 迁入 16 条（全是 survey），键名加 `ucie.` 前缀；旧的裸键名在 `legacy_keys/d2d_link.yaml`，给它的垫片用。
  - 新增 1 条 derived：`isolation.tx_rx_tue2018_no_ebg_min_db` = 40 − 20 = 20 dB，接住 fmcw_radar 在引用里做的减法（铁律 6）。
- **迁入时改的两处写法**（铁律 5）：mmw60_trx 表第 636 行的注释写着"改成 source: spec"，让 `grep -c "source: spec"` 得 11、实际 10（它的守卫只数 survey / assumed，没发现）；节注释改写后放进 `data/frontend60.yaml` 的文件头。d2d_link 的 `ucie.rx_eye_width_ui@24-32` 的 note 写着"改 source: spec 或删去"，改成"改成 spec 标签或删去"（它的表头注释还有一处，表头已重写）；这是迁入条目唯一改动的字段，登记在 `tests/test_extraction.py::CHANGED`。
- **登记**（`consumers.yaml`，fmcw_radar@2e5cbb61cef62819804fad89a197b0412b2eb84d 的 5 条引用）：
  - `rx60.radar_iwr6843#tx_power_dbm` = 12.0（fmcw_radar `60g_sensing.tx_power_dbm`）
  - `rx60.radar_iwr6843#nf_db` = 12.0（`60g_sensing.nf_db`）
  - `rx60.radar_iwr6843#p1db_in_oob_dbm` = -12.0（`60g_sensing.p1db_oob_dbm`）
  - `rx60.radar_iwr6843_fig7_2#p1db_inband_dbm@gain_db=40` = -34.0（`60g_sensing.p1db_inband_dbm`）
  - `isolation.tx_rx_tue2018_no_ebg_min_db` = 20.0（`60g_sensing.tx_rx_isolation_db`；原引用 `#with_ebg_db-improvement_max_db`）
- **守卫**：六条铁律各有测试（`AGENTS.md` 写明哪条对哪个测试）；迁入条目逐字段对 `tests/fixtures/` 的源表副本（文件头写库名与完整 SHA，有姊妹库检出时再对 `git show` 逐字节）；`src/spec_sources/` 拷到临时目录、换个包名 import 并运行。`keys.lock` 是发布过的键的账本。
- **迁移说明**：`cairn/migration-mmw60_trx.md`、`cairn/migration-fmcw_radar.md`、`cairn/migration-d2d_link.md`；三个库本轮不改，要它们做的在 ROADMAP"报回上游"。每份都在那个库 pin 提交的临时 worktree 上演练过：指纹 d2d 3345 / fmcw 1979 / mmw60 68 个值逐位相同，mmw60 经垫片读出的 125 条旧条目逐字段相同；演练查出的问题写进了说明。
- `audit_tags`（给消费方本地表用的守卫）只报铁律 5 禁止的：非标签行里的 `source: <标签>`、注释与 cite / note / quote / section / unit 里的 `source:`。值映射里的 `source` 键是数据（mmw60 的 `assumed.pa60_surveyed_pick`），不报；共享表另有更严的测试（`grep -c "source:"` 等于条目数）。
- CI：ruff + pytest（Python 3.10 / 3.12）。依赖只有 PyYAML。LICENSE 与 mmw60_trx 相同（MIT）。
