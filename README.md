# P.proj

P.proj 是一个单文件、离线可用的地图投影转换工具。

## 文件说明

- `index.html`：完整工具。双击即可在浏览器中打开，无需安装，也无需联网。
- 内置示例图、投影公式、陆地数据与经纬线数据。
- 桌面端使用双栏工作台布局；手机端保持单列原版布局。
- 支持完整图导出与仅经纬线透明蒙版导出；支持采样精度与插值模式选择。

## 在 GitHub Pages 上发布

1. 新建 GitHub 仓库，仓库名填 `p-proj`，选择 Public。
2. 进入仓库，点击 **Add file → Upload files**。
3. 上传本目录里的 `index.html` 和 `README.md`（不要上传压缩包本身）。
4. 点击 **Commit changes**。
5. 打开仓库的 **Settings → Pages**，Source 选择 **Deploy from a branch**，分支选 `main`，目录选 `/(root)`，点击 **Save**。
6. 等待约 1 分钟，访问 `https://<你的GitHub用户名>.github.io/p-proj/`。

## 使用

打开 `index.html`，选择底图，选择投影或逆变换，调整参数后点击渲染或导出即可。
