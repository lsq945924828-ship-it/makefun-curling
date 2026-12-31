# 双人冰壶对战 Curling Duel

make.fun「Make the best curling game」参赛作品（本地备料完成，未提交；目标 2027-01-01 17:25 轮次）。

## 玩法
- 红蓝双人对战，每队 5 壶，一人一投轮流
- 点击赛道设定目标点，按住蓄力（满格约 5 秒），蓄力中移动调整方向，松手投出
- 投出后在壶前方快速擦拭冰面减阻（sweeping），滑得更远、更直
- 所有冰壶带碰撞体积，可撞开对方壶改变比分
- 得分区 2 / 4 / 7 / 10 分，10 分在圆心
- 左下/右下小冰壶 UI 显示两队剩余壶数
- 结束时大金色喜庆字显示获胜队，两边礼花

## 运行
桌面 Chrome 打开 `game/index.html` 即可，静态单文件、离线、无网络请求，键盘+鼠标/触摸可用。

## 结构
- `game/index.html` 游戏本体（约 18KB）
- `screenshots/` 参赛截图（4 张真实渲染图，说明见根目录 SCREENSHOTS.md；目录内只放图片）
- `vendor/makefun-game.ts` 已从赛事 kit 原样复制（sha256 与 kit 一致，不得改动）
- `main.ts` 已按 kit starter 补全 buildDossier，2026-12-31 本地两次运行 /output 逐字节一致（dossier.json sha256 26735ed0…）
- `LICENSE` MIT
