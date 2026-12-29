# Ion · 平板电脑分解

BB-0328　/　Blender 4.5.3 LTS　/　1920 × 1080　/　24 fps　/　30 秒

![每镜首中尾](Contact.jpg)

[中间一镜 · 10 秒](Trial_v0.1.mp4)　[完整审片 · 30 秒](Review_v0.9.mp4)　[1080p 成片](https://github.com/sansi112/ion-atelier-5482/releases/download/v1.1/Ion_Film.zip)　[源工程](Ion_Project.zip)

## 先看动作

SH02 第 240 帧可见屏幕、框体、导热膜和背壳的层次。选中 CTRL | Ion，进入姿态模式调整 Panel。SH01 第 1 帧与 SH03 第 240 帧的分件世界矩阵最大分量差为 0。

解压独立工程包即可打开 01_project 中的三个镜头。剪辑轨道依赖完整图序，请先按下一节还原再打开 05_edit/Master.blend。小包中的全量清单用于最终核对。

## 还原与复验

在仓库根目录使用 Python 3.12.16，另将 Blender 4.5.3 LTS 和 FFmpeg 9.0.2 加入 PATH。完整下载约 474.2 MB，建议留 4 GB 可用空间。脚本使用无损 JPEG XL 传输 720 帧，恢复为每镜 240 张 RGB16 PNG。中断后可原命令续传，已有文件按 SHA-256 核验。请勿编辑恢复目录后再运行还原脚本。

~~~sh
python -m pip install -r requirements.txt
python restore.py ../delivery --jobs 4
python verify.py ../delivery/Ion
blender -b --factory-startup --disable-autoexec --python-exit-code 1 -P reopen.py -- ../delivery/Ion
~~~

[分镜表](shotlist.csv)　[核对图数据](Reproduction.csv)　[编辑测试](Edit_test.jpg)　[制作与授权](rights.md)　[第三方清单](third_party.csv)　[逐文件附件](contract_files.csv)

## 免解压浏览

本分支展开了送审版本的源工程、拟音、剪辑和预览。所有展开文件均与固定版本 30eaf1017080606e3e7631773a821d8840402251 的完整还原内容一致。逐帧图使用上面的还原命令取回。

[成片](07_output/Ion_v1.0.mp4)　[独立镜头](01_project/)　[剪辑](05_edit/)　[核对图](08_preview/Checks/)
