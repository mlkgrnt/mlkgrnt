<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
    <img alt="Clementina Lam Choi" src="assets/hero-light.svg" width="100%">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ingredients-dark.svg">
    <img src="assets/ingredients-light.svg" width="100%" alt="可能包含如下成分：拉美文学，准备高强度读马尔克斯；法语音乐剧，Le Rouge et Le Noir & Mozart l'Opéra Rock；语言学，汉藏语系汉语族 / 印欧语系罗曼语族；Vibe Coding，ScheduleX 和 Junimo-MCP 都很好玩；西语学习中，但是进度慢得要死；金酒 / 麦当劳 / Gelato，品鉴仙人；擅长找合法的冷门资料，扣 1 无偿帮你找">
  </picture>
</p>

---

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/langs-dark.svg">
    <img src="assets/langs-light.svg" width="100%" alt="按仓库字节数统计的语言构成">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/snake-dark.svg">
    <img src="assets/snake-light.svg" width="100%" alt="过去一年的 GitHub 贡献日历，一条蛇扫过时格子会亮起">
  </picture>
</p>

<p align="center"><em>Comiendo sólo por hambre, amando sin mentir.</em></p>

<p align="center">
  <img src="assets/jelly-palette.svg" width="48%" alt="八套果冻配色">
</p>

<!--
内容都在 content/ingredients.json，改完跑一行：
  python scripts/build_ingredients.py
SVG 自动重新生成，README 不用动。
如果是在 GitHub 网页上直接改的 json，改完去 Actions → "Rebuild ingredient cards" → Run workflow
（或者 gh workflow run build-ingredients.yml），它会重建卡片并自己提交。

banner 是 SVG 内联动画：三颗果冻在八套配色之间循环漂移（18 秒一轮），
同时各自挤压回弹，相位错开。深色模式自动换成 -dark 版本。

其他要改的话：
- 名字 / deep diving / 顶部那行小字 → assets/hero-*.svg 里的 <text>
- 变色速度 → 渐变里三个 stop 上的 dur="18s"
- Q 弹幅度 → <style> 里 @keyframes sq 的 scale 数值

贪吃蛇（scripts/build_snake.py，算法照搬 platane/snk，只换了美术）：
- 想单独看某一帧：python scripts/build_snake.py --frame 40 [--dark]
- 想改快慢：环境变量 SNAKE_STEP_MS=75（每格毫秒数）
- 进场长度 / 长度上限 / 长得多快：脚本里的 START_LEN、MAX_LEN、GROW_EVERY
- 换色：脚本里的 SNAKE_CYCLE，四个颜色循环一轮
-->
