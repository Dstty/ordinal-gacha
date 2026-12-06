# 序数观测站

从 100 张卡中每天等概率抽一张。抽到后可读描述和记号对照，并在图鉴中解锁对应卡片；重复抽到只增加该卡的获得次数。

## 本地打开

用浏览器打开 `index.html` 即可预览，不需要安装依赖。日期取浏览器的本地时区，过了当地午夜即可再抽。进度保存在当前浏览器的 `localStorage`，不上传、不跨设备同步；清理站点数据会丢失进度。部分浏览器会禁止本地文件使用存储，此时可使用发布后的 HTTPS 页面。本地预览的存档不会自动迁移到线上。

## 发布到 GitHub Pages

1. 将 `index.html` 和 `cards.js` 一起上传到 GitHub 仓库的 `main` 分支根目录，两者必须放在同一目录。
2. 打开仓库的 **Settings → Pages**，在 **Build and deployment → Source** 选择 **Deploy from a branch**。
3. 分支选 `main`，目录选 `/(root)`，点击 **Save**。部署完成后，从同一设置页点击 **Visit site**。

[GitHub Pages 官方发布说明](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 扩充卡池

网页直接加载 `cards.js`。修改卡片时只需编辑这个文件并刷新，不用构建。每张卡的 `symbol` 是显示名称，`tier` 是等级，`def` 是描述，`details` 是记号、别称和来源等字段。已有卡片的 `id` 不要修改，以免旧存档无法识别。等级只决定外观与揭晓效果，不影响抽取权重。

TXT 是历史原稿，不会随网页更新。只有明确需要从历史原稿覆盖卡池时，才运行 `node build-cards.cjs --from-txt`。

DNAO 的完整 BMS 矩阵来自 Googology Wiki《序数表》DNAO 小节，卡片内保留出处。

## 数学参考

- [William A. R. Weiss, *An Introduction to Set Theory*](https://www.math.toronto.edu/~weiss/Set_Theory.pdf)：良序、序数及序数运算。
- [Stanford Encyclopedia of Philosophy：Set Theory](https://plato.stanford.edu/entries/set-theory/)：序数与基数、可数序数与第一个不可数序数。

## 验证

在项目目录运行 `node smoke.test.cjs`。测试不依赖第三方包。
