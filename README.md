<div align="center">

# 余烬 · 死寂防线

**EMBER: DEAD DEFENSE**

五名幸存者穿越丧尸围困的废弃街区 —— 求生之路式黑暗写实末日，**纯浏览器 3D 第一人称生存射击**，四章战役、五类特殊感染者、可指挥的 AI 队友。

[![在线试玩](https://img.shields.io/badge/%E2%96%B6%20%E5%9C%A8%E7%BA%BF%E7%8E%A9-l4d--survival-3DDC84?style=for-the-badge)](https://slildisn.github.io/l4d-survival/)
[![续作](https://img.shields.io/badge/%E2%96%B6%20%E7%BB%AD%E4%BD%9C-%E6%AE%8B%E5%93%8D%E5%8D%81%E5%B9%B4-d9a94f?style=for-the-badge)](https://slildisn.github.io/ember-arena/)
[![旧版像素](https://img.shields.io/badge/%E2%97%B7%20%E6%97%A7%E7%89%88-l4d--survival--pixel-4a5568?style=for-the-badge)](https://slildisn.github.io/l4d-survival/l4d-survival-pixel.html)

![Three.js](https://img.shields.io/badge/Three.js-0.160.0-000000?logo=three.js&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-%E5%8D%95%E6%96%87%E4%BB%B6-E34F26?logo=html5&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-%E6%A8%AA%E5%B1%8F%E5%85%A8%E5%B1%8F-5a0fc8)
![Mobile](https://img.shields.io/badge/%E6%89%8B%E6%9C%BA-%E6%A8%AA%E5%B1%8F%E8%A7%A6%E6%8E%A7-d9a94f)
![Studio](https://img.shields.io/badge/CYRENE%20STUDIO-Official-2d3748)

<img src="docs/shots/l4d-battle.jpg" alt="战役实机：五人生存小队与尸群" width="100%">

</div>

---

## 一句话

疫情爆发第七天，秦野带队从死寂街区往外走：过尸潮、拉机关、顶住最后一波，四章一路推到**跨海大桥与天台**，赶最后一班接应。

---

## 实机截图

| 主菜单 · 横屏两栏 | 选角 · 五人任选一人出战 |
| :--: | :--: |
| <img src="docs/shots/l4d-menu.jpg" width="100%"> | <img src="docs/shots/l4d-roles.jpg" width="100%"> |

| 战役实机 · 第一人称 + 五人血条 + 2×2 操作区 | 暂停 · 章节进度与设置 |
| :--: | :--: |
| <img src="docs/shots/l4d-battle.jpg" width="100%"> | <img src="docs/shots/l4d-pause.jpg" width="100%"> |

> 截图为 844×390 手机横屏实机渲染（Chromium 移动视口 @2x），浏览器内与 PWA 添加主屏后同布局。

---

## 玩法

- **选谁出战，谁就是第一人称**：其余四人立刻变成 AI 队友，各有血量与定位。
- **队友指令**：① 紧急集合 —— 绕开障碍贴到你身边；② 全队进攻 —— 先归队集合、就位后队友前冲、你殿后跟随。
- **救援与复活**：队友倒地不再作战，靠近可协助救起；阿琳会优先拉人、消耗医疗包复活阵亡队友。
- **五类特殊感染者**：喷吐者（远程压制）、拖拽者（贴脸拽人）、扑跃者（废墟埋伏扑击）、静默者（专挑落单）、重装巨怪（肉盾冲撞）。
- **章节推进**：清尸潮 → 拉机关 → 顶住最后一波 → 进安全屋过关，进度自动存档。

## 五名幸存者

| 角色 | 定位 | 生命 | 特点 |
| :-- | :-- | :--: | :-- |
| 秦野 | 突击队长 · 输出 | 200 | 均衡突击，标准移速，正面火力输出 |
| 阿琳 | 战地护士 · 医疗 | 200 | 每秒自愈，5m 内残血队友回血，救援/复活优先 |
| 老陈 | 重装老兵 · 肉盾 | 320 | 自带减伤，移速慢，顶前面吸引火力 |
| 小凯 | 极客黑客 · 辅助 | 180 | 清完一波自动黑入安全门，全队射击/装填加速 |
| 苏晴 | 冷面狙击手 · 狙击 | 180 | 后排远程高单体，优先点特感，也能救队友 |

## 操作

**手机横屏**：左下虚拟摇杆移动 · 左上「射击」 · 右下 2×2（指令 / 手电、装填 / 跳跃） · 右上暂停与音量 · 拖屏转视角。

**桌面端**：`WASD` 移动，鼠标转向，左键射击，`R` 装填，`F` 手电，空格跳跃，`Esc` 暂停。

---

## 技术说明

| 项 | 说明 |
| :-- | :-- |
| 渲染 | Three.js 0.160.0（jsdelivr CDN）+ WebGL，第一人称相机与枪械模型 |
| 单文件 | `l4d-survival.html` —— 内联全部 CSS / JS / 音频合成，仅 three.js 走 CDN |
| 战役配置 | `battle_campaign.json`（改文案/数值只动它；HTML 内联副本需同步） |
| 全屏 | `viewport-fit=cover` + `100dvh` 固定布局；进入战场时 `requestFullscreen({navigationUI:'hide'})` + `screen.orientation.lock('landscape')`，竖屏提示「请横屏」 |
| PWA | `manifest-l4d.webmanifest`（fullscreen、landscape、黑色主题、192/512 图标），可添加到主屏幕无地址栏启动 |
| 适配 | 按 `safe-area-inset` 避开刘海与底部系统条；844×390 / 812×375 / 740×360 / 640×320 四档实测无重叠、无溢出、无白边 |
| 音频 | Web Audio 实时合成（枪声 / 脚步 / 丧尸 / UI），受暂停面板静音与音量滑块控制 |

---

## 仓库结构

| 文件 | 说明 |
| :-- | :-- |
| `l4d-survival.html` | 当前正式版（3D 第一人称，全屏 + PWA + 横屏布局） |
| `l4d-survival-pixel.html` | 旧版像素风（保留，可单独打开） |
| `battle_campaign.json` | 四章战役配置 |
| `manifest-l4d.webmanifest`、`icon-192.png`、`icon-512.png` | PWA 资源 |
| `docs/shots/` | README 用实机截图 |
| `.github/workflows/l4d-sync.yml` | 构建产物同步（拉包 → 断言 → 提交） |

---

## 相关

- 续作《余烬2 · 残响十年》：<https://slildisn.github.io/ember-arena/> —— 十年后，同一批人的下一步。
- 主站：<https://slildisn.github.io/>

---

<div align="center">

**CYRENE Studio** · 设计 / 导演 / 测试：未花 · AI 辅助编码

非商业同人原型，不含《求生之路》（Left 4 Dead）的任何素材或商标，仅致敬其玩法结构。

</div>
