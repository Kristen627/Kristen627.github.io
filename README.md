# Kristen627.github.io

个人网站源码（纯静态页面，无需构建）。

## 目录

- `index.html` 首页
- `projects/` 项目详情页（fsac / jump / stirling / balance / others）
- `style.css` 全站样式
- `assets/resume.pdf` 简历
- `assets/photo.jpg` 照片
- `assets/材料/` 各项目的图片、视频与代码（按项目分子文件夹）

## 材料对应关系

- `assets/材料/FSAC/`：AMI.mp4、RES.mp4、RES程序截图.png → `projects/fsac.html`
- `assets/材料/无腿跳跃机器人/`：实测视频.mp4 → `projects/jump.html`
- `assets/材料/斯特林发动机/`：建模图1~3.png、测试1/2.mp4 → `projects/stirling.html`
- `assets/材料/QEA船/`、`简易电子琴/`、`嵌入式小项目/` → `projects/others.html`

新增材料时把文件放进对应文件夹，并在相应 html 里加 `<video>` / `<img>` 标签即可。

## 发布

仓库 Settings → Pages → Source 选 `Deploy from a branch`，Branch 选 `main` + `/ (root)`，保存后 1–2 分钟生效：

<https://kristen627.github.io>
