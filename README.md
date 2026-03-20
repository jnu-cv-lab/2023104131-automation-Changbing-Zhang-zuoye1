# 实验一：Python 视觉开发环境搭建与图像基本读写

## 实验目的
1. 熟悉 Python 视觉开发环境的搭建（OpenCV、NumPy、Matplotlib 等）。
2. 掌握使用 OpenCV 进行图像的读取、显示、转换和保存。
3. 学习利用 NumPy 进行简单的图像像素操作与裁剪。
4. 体验通过 GUI 文件对话框选择图片的交互方式。

## 实验环境
- 操作系统：Windows / Linux / macOS
- Python 3.7+
- 主要库：
  - `opencv-python` (cv2)
  - `numpy`
  - `matplotlib`
  - `tkinter`（Python 标准库，Linux 下可能需要单独安装）

## 任务说明
本次实验完成以下六个任务，所有功能集成在一个 Python 脚本中：

| 任务 | 描述 |
|------|------|
| 1 | 使用文件对话框选择一张测试图片，并用 OpenCV 读取 |
| 2 | 在终端打印图像的基本信息（尺寸、通道数、数据类型） |
| 3 | 使用 Matplotlib 显示原图（BGR 转 RGB） |
| 4 | 将彩色图像转换为灰度图，并显示 |
| 5 | 将灰度图保存为新文件 |
| 6 | 用 NumPy 实现简单操作：<br> - 输出指定像素点的 RGB/BGR 值<br> - 裁剪图像左上角 100×100 区域并保存<br> - 提取红色通道并显示<br> - 输出图像统计信息（最小值、最大值、平均值） |

所有处理结果（灰度图、裁剪区域、组合结果图）自动保存在脚本所在目录的 `output` 文件夹中。

## 文件结构
实验一/
├── exp1.py # 主程序源代码
├── README.md # 本文件
├── output/ # 运行后自动生成，存放所有处理结果
│ ├── gray_image.jpg
│ ├── cropped_region.jpg
│ └── processed_results.png
└── （可选）其他测试图片

## 使用方法

1. 安装依赖
在终端中执行以下命令安装所需 Python 包：
```bash
pip install opencv-python numpy matplotlib
Linux 用户注意：tkinter 是 Python 标准库，但部分 Linux 发行版需要单独安装：

bash
sudo apt update
sudo apt install python3-tk   # Debian/Ubuntu
其他发行版请使用相应的包管理器安装 python3-tkinter。

2. 运行程序
将 exp1.py 放在任意目录下，在终端中执行：

bash
python exp1.py
程序会弹出文件选择对话框，选择一张图片后自动运行所有任务。

3. 查看结果
终端窗口会打印图像信息和处理进度。

弹出一个 Matplotlib 窗口，显示原图、灰度图、裁剪区域和红色通道。

所有输出图片保存在 output 文件夹中，供后续查阅或提交。

程序亮点
无需手动指定图片路径：通过 GUI 文件对话框选择，操作友好。

自动处理路径问题：输出目录创建在脚本所在目录，避免权限错误。

鲁棒性：对图片尺寸过小、非彩色图等情况进行了判断和提示。

包含额外 NumPy 操作：如像素值打印、图像统计信息等，丰富了实验内容。

注意事项
如果选择的图片小于 100×100 像素，裁剪操作会被跳过并显示提示。

如果图片本身就是灰度图，红色通道部分会显示提示信息。

所有保存的文件采用 JPEG 格式（裁剪区域和结果图为 PNG），可根据需要修改格式。
