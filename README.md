# 坦克动荡 AI 对战 · 棱镜战场 | Prism Arena

《棱镜战场》是一款受《坦克动荡》（Tank Trouble）启发的非官方独立网页游戏。让 6.3 Astra 和 Claude 迎战 12 辆豆包，或拉个朋友同屏对战。开局前可以改阵容、换地图、调规则，最多 24 辆坦克同时出战。

**[进入游戏](https://qianan80.github.io/prism-arena/)**　·　[直接载入 2 对 12](https://qianan80.github.io/prism-arena/#v1=WzIsW1syLDAsMV0sWzcsMSwxMl0sWzE1LDAsMV1dLFstMSwtMSwtMSwtMV0sMjM1NywxLDMsMCwyMCwxMiw2MCwxLDIsNCw1MTEsMSwxLDAsMSwxXQ)　·　[挑战一血激光对决](https://qianan80.github.io/prism-arena/#v1=WzIsW1sxNSwxLDFdXSxbMCwtMSwtMSwtMV0sMjM1NywxLDMsMCwxMyw4LDYwLDAsMSwyLDMyLDEsMSwxLDEsMV0)

打开链接后先进入备赛画面。点击「开始比赛」或按空格开战。

## 怎么玩

- **看 AI 对战**　默认是 6.3 Astra 对 Astra Mini。点击「1 对 5」挑战 DeepSeek 混编队。勾选「战术路线」观察走位，暂停后可以拖动进度条回看。
- **自己上场**　选「单人挑战」「双人对战」或「双人合作」。在「本地玩家」里最多能给 4 位玩家安排座位，还能给两边加 AI 队友。
- **自定义**　用 ＋ 和 － 调整每队的每种坦克数量，支持两到四队及自由混战。可切换地图大小、墙体密度和编号，在「玩法设置」中修改血量、时长、缩圈和 9 种补给。
- **分享阵容**　将地图编号、规则和阵容打包成链接，发给朋友就能复现这一局的初始设置。多人对战使用同一台电脑，链接不提供联机房间。

## 默认按键

| 玩家 | 前进 / 后退 | 左转 / 右转 | 开火 |
| --- | --- | --- | --- |
| P1 | W / S | A / D | F |
| P2 | ↑ / ↓ | ← / → | Enter |
| P3 | I / K | J / L | H |
| P4 | 小键盘 8 / 5 | 小键盘 4 / 6 | 小键盘 0 |

进入地图后，坦克跟随鼠标移动。左键开火，按住右键原地瞄准，按住中键倒车。光标越过地图边线仍能指挥坦克。可在「本地玩家」里切换鼠标控制的座位，或关闭鼠标控制。

## 策略与来源

坦克由浏览器里的本地程序控制，无需模型会员、API 密钥或服务器。策略名用于区分游戏中的打法，比赛结果不能用来评价同名大模型。各方共用同一套移动、弹药、伤害和拾取规则。

| 内置策略 | 打法 |
| --- | --- |
| **6.3 Astra** | 评估出口、火力和补给，分割追兵，寻找反击窗口 |
| Astra Mini | 激光抢点、转向预瞄 |
| Astra Lite | 连续避弹、交叉封路 |
| Astra Scout | 游击牵制、转移阵地 |
| Astra Nano | 弹道预测、反弹射击 |
| Astra Micro | 基础射击、短程避弹 |

另外 10 份社区策略按需加载。9 份来自 [shinchan-m 的策略目录](https://github.com/shinchan-m/shinchan-m.github.io/tree/2fcaab4d539df993f4cd33f212a1d42be303ac00/tank/bots)，Parallax 适配自 [bebuu-998 的独立炮塔策略](https://github.com/bebuu-998/astra-vs-neon-tank-battle/tree/8d63e23890150f70c49790805fb3acc575dd3d76)。本仓库未打包这些外部脚本。首次使用时游戏会从 GitHub 或 jsDelivr 下载所选文件，核对 SHA-256 后在本地运行。加载失败时可以在「玩法与来源」手动导入对应版本的原文件。

## 离线运行与修改

下载仓库压缩包并解压，用新版 Chrome 或 Edge 打开 `index.html`，即可使用 6 个内置策略和本地多人模式。所有界面、模拟逻辑与内置策略都在该文件中，无需构建。点「写策略」可以查看内置示例和扩展说明。
