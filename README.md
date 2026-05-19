# 小番茄图片混淆

基于空间填充曲线（Gilbert 广义 Hilbert 曲线）的图片混淆/解混淆桌面工具。

算法与 [在线网页版](https://singularpoint.cn/hideImg1.html) 完全一致，混淆后图片可互相解混淆。

## 功能特性

- **混淆 / 解混淆** — 基于 Gilbert 曲线像素重映射 + 黄金比例偏移
- **拖拽加载** — 直接拖入图片文件即可操作
- **自动解混淆** — 可勾选「拖入自动解混淆」，一键还原
- **预览交互** — 滚轮缩放、鼠标拖动、双击用系统看图软件打开
- **剪贴板** — 支持从剪贴板读取图片、拷贝图片到剪贴板
- **保存** — 默认文件名带时间戳（精确到秒），支持 PNG / JPEG

## 截图

> 界面预览：深色主题，按钮栏 + 预览区

## 快速开始

### 安装依赖

```bash
pip install -r requirements.txt
```

> `tkinterdnd2` 为可选依赖，安装后支持拖拽功能；不安装也能正常使用（点击选择文件）。

### 启动

**Windows：** 双击 `启动小番茄图片混淆.bat`

**或命令行启动：**

```bash
python 小番茄图片混淆.py
```

## 依赖

| 依赖 | 版本 | 说明 |
|------|------|------|
| Python | >= 3.10 | |
| Pillow | >= 10.0.0 | 图片处理 |
| numpy | >= 1.24.0 | 数组运算 |
| tkinterdnd2 | >= 0.3.0 | 拖拽支持（可选） |

## 使用方法

1. **选择图片** — 点击按钮或拖拽文件到预览区
2. **混淆** — 将图片像素按 Hilbert 曲线重排，输出 JPEG
3. **解混淆** — 将混淆图还原为原图
4. **还原** — 恢复到最初载入的原始图片
5. **保存** — 导出当前图片，文件名自动附加时间戳
6. **剪贴板** — 读取截图或复制图片到剪贴板

## 算法说明

```
偏移量 = round((√5 - 1) / 2 × 宽 × 高)   // 黄金比例

混淆：dst[new_pos] ← src[old_pos]
解混淆：dst[old_pos] ← src[new_pos]

其中坐标由 Gilbert 广义 Hilbert 曲线生成，
old_pos = curve[i]，new_pos = curve[(i + offset) % total]
```

## 致谢

- 算法来源：[singularpoint.cn/hideImg1.html](https://singularpoint.cn/hideImg1.html)
- Gilbert 曲线算法参考：[jakubcerveny/gilbert](https://github.com/jakubcerveny/gilbert)

## License

MIT
