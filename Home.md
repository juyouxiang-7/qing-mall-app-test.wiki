# 青商城 App 测试资产 · Wiki

被测对象：[CoolMallKotlin](https://github.com/joker-xiaoyu/CoolMallKotlin)（开源 Android 电商 App），包名 `com.joker.coolmall.debug`，v1.1.2（versionCode 2026040701，minSdk 23 / targetSdk 36）。

本 Wiki 对应的仓库**不是被测系统源码**，而是一套可复查的测试过程资产：232 个测试点 → 457 条用例 → 53 条缺陷 → 91 条接口自动化执行记录，编号全程唯一、可双向反查。

## 一句话结论

**官方包 No-Go。** 不是因为功能跑不起来，而是 138 条阻塞集中在交易链路与权限前置（支付/退款/注销/绑定 4 个红线端点按约定不测），且 S1×1 未修复。

## 五分钟路线

| 你想知道 | 看这里 |
|---|---|
| 结论、通过率、缺陷分布、上线建议 | [09 测试报告](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/docs/09-test-report.md) §3 / §6 / §7 |
| 测试怎么设计的（范围、门禁、红线） | [02 测试计划](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/docs/02-test-plan.md) |
| 232 个测试点怎么拆的 | [03 测试点体系](https://github.com/juyouxiang-7/qing-mall-app-test/tree/main/docs/03-test-points) |
| 用例怎么写、怎么执行 | [06 执行方法](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/docs/06-execution-method.md) |
| 138 条阻塞为什么阻塞 | [11 阻塞与未测](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/docs/11-blocked-and-untested.md) |
| 需要导入禅道/表格的数据 | [用例表](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/cases/test-cases-full.xlsx)、[缺陷清单](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/defects/defect-list.xlsx)、[CSV 目录](https://github.com/juyouxiang-7/qing-mall-app-test/tree/main/cases/csv) |

## 关键数字与口径

| 维度 | 数字 | 口径 |
|---|---|---|
| 用例 | 457 条 | 功能 170 / 非功能 104 / 接口 82 / 兼容 46 / 性能 41 / 冒烟 14 |
| 执行 | 261 通过 / 58 失败 / 138 阻塞，0 未执行 | 执行率分母 457，**阻塞计为已执行** |
| 通过率 | 81.8% | 261 ÷ 319（261 通过 + 58 失败）；全量口径 57.1% = 261 ÷ 457 |
| 测试点 | 232 个 | L1 主链路 / L2 分模块 / L3 异常 / L4 附属 / L5 非功能 |
| 接口覆盖 | 51/61 = 83.6% | 剔除 4 个红线端点后 51/57 = 89.5% |
| 缺陷 | 53 条 | S1×1 / S2×11 / S3×17 / S4×22 / S5×2 |
| 自建修复 | 19 项 | 18 项回归通过 + 1 项部分通过 |
| 性能基线 | 冷启 P50 544ms / 热启 100ms | debug 包，n=5，仅作版本间对比，不代表 release |

**两个必须知道的口径**：①"通过率 81.8%"和"57.1%"不是笔误，是分母不同，任何对外引用请连分母一起写；②`evidence/**/*.png` 被 `.gitignore` 排除，文档里的截图路径是**本地索引，仓库中不存在**，复现按缺陷描述走。

## 这个项目真正的难点（不在覆盖率上）

1. **阻塞不是"没做"，是做了归因。** 138 条按原因拆成十类，最大两类分别 28 条（无对应测试账号权限）和 23 条（依赖真实支付/资金流），其余为设备权限被 ROM 收回、接口缺造数通道等。可审计口径见 §11。
2. **缺陷分"未实现"与"实现错误"。** 读 Kotlin 源码定性，避免把"功能本就缺失"当成缺陷报上去，也避免把真 bug 判成需求外。
3. **敢下 No-Go，并把责任边界切开。** 自建版只闭环客户端可修部分，服务端问题（越权、状态机缺失、错误码不一致）单列，不做"修完就算上线"的假结论。

## 已知边界（测不出来就写测不出来）

- 支付 / 退款 / 注销 / 绑定 4 个红线端点：按约定不执行。
- 120Hz：`mRefreshRateChangeable=false`，框架层禁用切换，非设置问题。
- 720p / 2K 分辨率：`wm size` 被 ColorOS 以 `WRITE_SECURE_SETTINGS` 拒绝，维持阻塞。
- 弱网限速二/三档与 RTT/丢包：PC 代理被 ColorOS 拦截、无 root，`tc netem` 不可用。
- monkey 的 `Network stats` 字段在 Android 13 恒为 not connected，网络态属**未记录**而非"断网执行"。

## 维护约定

- 资产主键（QS/TP/TC/BUG/EV）不改号，交付别名见 [编号映射](https://github.com/juyouxiang-7/qing-mall-app-test/blob/main/docs/appendix-numbering-map.md)。
- 任何数字变动须同步 `automation/tests/test_assets_consistency.py` 的断言，CI 跑 `pytest -m offline`。
- 新增缺陷按 `APP-BUG-0NN` 递增，版本迭代不改项目编号，只升版本号。

