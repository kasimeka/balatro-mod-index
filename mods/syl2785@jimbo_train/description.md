# 小丑训练场 (Jimbo Training Ground)

给 Balatro 加一个不写档的训练模式：开始游戏界面多一个「训练」标签页，点一下直接开一局训练局；局内右侧常驻「训练」按钮，想发什么卡、造什么扑克、改什么数值、跳到哪一步都行。

作者：syl2785 · 许可：MIT · 需要 **Lovely + Steamodded (SMODS)**（Balatro 1.0.1o、Steamodded 26.x 下测试）

## 安装

下载 [Releases](https://github.com/chrislemon85/jimbo_train/releases/latest) 里的 `jimbo_train.zip`，把里面的 `jimbo_train` 文件夹解压到 Mods 目录：

- Windows：`%APPDATA%\Balatro\Mods\`
- 或克隆本仓库后，把整个仓库文件夹放到 `Mods\jimbo_train\`

启动游戏，日志出现 `[jimbo_train] loaded` 即成功。

## 内容

- 入口：主菜单「开始游戏」顶部标签栏多一个「训练」，点一下直接开一局不写档的训练局（沿用当前牌组与赌注），不动正式存档
- 局内右侧常驻「训练」按钮，面板 5 页：
  - **小丑**：任意小丑直接发一张（含已装模组新增），可选版本（闪箔 / 全息 / 多彩 / 负片）与贴纸（永恒 / 易腐 / 租赁），可按全部 / 模组 / 原版筛选
  - **消耗牌**：塔罗 / 星球 / 幻灵，按全部 / 塔罗 / 星球 / 幻灵 / 模组筛选
  - **扑克**：任意点数、花色 + 增强 / 蜡封 / 版本，生成到手牌；也可在下方手牌列表点选一张，直接把点数 / 花色 / 增强 / 蜡封 / 版本改到它身上（「应用到选中牌」）。右上角可暂停自动补牌：暂停后开局发牌、出牌、弃牌后都不再自动抽牌（「数值 → 立刻补满手牌」仍可手动补）
  - **数值**：+$10 / $50 / $100 / $500、出牌 +1、弃牌 +1、手牌上限 +1、补满手牌、小丑槽 +1、消耗牌槽 +1、全部牌型 +1 级、金币归零
  - **流程**：直接过关、重开本盲注、重开一局、返回主菜单

## 同系列模组

本模组是独立的测试工具，不依赖其他模组；装了同系列模组后，可以在训练面板里直接发到它们的新小丑和消耗牌。

| 模组 | 内容 |
|---|---|
| [jimbo_raid](https://github.com/chrislemon85/jimbo_raid) | 搜打撤：小丑镇行动 |
| [jimbo_jokers](https://github.com/chrislemon85/jimbo_jokers) | 小丑镇 · 新小丑合集（29 张） |
| [jimbo_btc](https://github.com/chrislemon85/jimbo_btc) | 小丑比特币矿场 |
| [jimbo_stocks](https://github.com/chrislemon85/jimbo_stocks) | 金宝证券交易所 |

## 已知说明

- 训练局不写档、不触发搜打撤结算；搜打撤专属效果（存根 / 保单 / 遗嘱封 / 保险合同等）在训练局里不会触发
- 适配 Balatro 1.0.1o + Steamodded 26.x

## 声明

代码、界面与文案由 AI 助手（Doubao）生成，人类负责玩法设计、反馈与测试验收。免费分享，禁止倒卖。转载请注明作者 syl2785。

MIT License，详见 [LICENSE](LICENSE)。