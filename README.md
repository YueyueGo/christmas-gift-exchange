# 🎄 圣诞礼物交换抽奖 · Secret Santa

[简体中文](#简体中文) | [English](#english)

---

<a id="简体中文"></a>

## 简体中文

一个单文件的圣诞礼物交换（Secret Santa）抽奖网页：输入参与名单，点击「开始抽取」，随机把每个人准备的礼物送到另一位伙伴手里。

### 功能

- 名单输入支持换行、逗号、顿号、空格分隔，自动去重
- 至少 2 人即可抽取；纯随机、公平匹配
- 两种规则可在名单区右上角切换（切换规则会清空结果，但保留已填写的名单）：
  - **Rule 1**：首次点击「开始抽取」即算好全部匹配；每次只揭晓一条「A 送给 B」，之后每点一下「继续揭晓」多出现一条，直到全部揭晓完
  - **Rule 2**：每次点击按抽出顺序出现一个参与者名字（只显示人名），依次出现直到所有名字出现完
- 每条结果出现时都有彩带特效
- 保证：每人送出一份礼物、每人收到一份礼物，且**不会抽到自己**
- 修改名单后自动清空旧结果
- 奶白色背景 + 圣诞树、礼物水晶球、飘雪、彩纸等圣诞元素，适配手机端
- 支持中英文切换：页面右上角开关一键切换，所选语言会被记住
- 电脑横屏（如 16:9 全屏）时整页自适应铺满一屏：标题、水晶球、名单区与舞台随屏幕等比放大，恰好占满 16:9 屏幕，不出现滚动条

### 使用

直接用浏览器打开 `index.html` 即可，无需安装任何依赖，也不会上传任何数据（全部在本地浏览器完成）。

在线访问：https://yueyuego.github.io/christmas-gift-exchange/

---

<a id="english"></a>

## English

A single-file Secret Santa drawing page: enter the list of participants, press **Start the draw**, and each person's gift is randomly delivered to someone else.

### Features

- Names can be separated by line breaks, commas, Chinese enumeration marks (、) or spaces; duplicates are removed automatically
- At least 2 people are needed to draw; purely random and fair matching
- Two rules can be switched at the top-right of the list panel (switching clears the results but keeps the names):
  - **Rule 1**: the first click on "Start the draw" works out all matches at once; then each click reveals one "A gives to B" via "Reveal next" until every pair is shown
  - **Rule 2**: each click draws one participant's name (name only), in the order drawn, until everyone has appeared
- Confetti bursts every time a new result appears
- Guaranteed: everyone gives one gift, everyone receives one gift, and **nobody draws themselves**
- Editing the list automatically clears the previous results
- Creamy white background with a Christmas tree, a gift snow globe, falling snow, confetti and other festive touches; works on mobile
- Chinese / English switch in the top-right corner (the choice is remembered)
- On a desktop landscape screen (e.g. 16:9 full screen) the whole page scales to fill exactly one screen with no scrollbars

### Usage

Open `index.html` directly in a browser — no installation or dependencies, and no data leaves your browser (everything runs locally).

Live demo: https://yueyuego.github.io/christmas-gift-exchange/
