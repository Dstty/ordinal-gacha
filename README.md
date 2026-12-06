# 序数观测站

从 100 张卡中每天等概率抽一张。抽到后可读描述和记号对照，并在图鉴中解锁对应卡片；重复抽到只增加该卡的获得次数。

## 本地打开

用浏览器打开 `index.html` 即可预览，不需要安装依赖。日期取浏览器的本地时区，过了当地午夜即可再抽。进度保存在当前浏览器的 `localStorage`，不上传、不跨设备同步；清理站点数据会丢失进度。部分浏览器会禁止本地文件使用存储，此时可使用发布后的 HTTPS 页面。本地预览的存档不会自动迁移到线上。

## 发布到 GitHub Pages

1. 在 GitHub 新建一个公开仓库，例如 `ordinal-gacha`，将 `index.html` 上传到 `main` 分支的根目录。只需要这个文件。
2. 打开仓库的 **Settings → Pages**，在 **Build and deployment → Source** 选择 **Deploy from a branch**。
3. 分支选 `main`，目录选 `/(root)`，点击 **Save**。部署完成后，从同一设置页点击 **Visit site**。

[GitHub Pages 官方发布说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 扩充卡池

等级只决定外观与揭晓效果，不影响抽取权重。修改 `序数卡池初稿.txt` 后，在本目录运行 `node build-cards.cjs`，将卡池重新嵌入单文件网页；用 `node build-cards.cjs --check` 检查两者是否同步。已发布的条目不要随意改其「序数」字段，它用于生成存档 ID（旧试玩版十张卡的 ID 已保留）。

DNAO 的完整 BMS 矩阵来自 Googology Wiki《序数表》DNAO 小节，卡片内保留出处。

## 数学参考

- [William A. R. Weiss, *An Introduction to Set Theory*](https://www.math.toronto.edu/~weiss/Set_Theory.pdf)：良序、序数及序数运算。
- [Stanford Encyclopedia of Philosophy：Set Theory](https://plato.stanford.edu/entries/set-theory/)：序数与基数、可数序数与第一个不可数序数。

## 验证

在项目目录运行 `node smoke.test.cjs`。测试不依赖第三方包。
