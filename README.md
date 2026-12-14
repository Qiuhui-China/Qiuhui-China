# 李秋惠 · Qiuhui Li

I build small tools and hands-on lessons for robotics developers.

我在上海新东方教过编程，后来负责少儿编程与机器人业务。现在我把自己搭机械臂、检查训练数据时遇到的问题，做成别人也能动手验证的小实验。

## 选一个问题试试

点击问题查看代码。练习包解压后打开 `index.html`，无需安装开发环境。

**[总帧数对得上，为什么动作却配错了画面？](https://github.com/Qiuhui-China/robot-data-inspector)**<br>
用四帧画面复现串帧，再用 Python 工具核对每段视频的帧数与动作行数。 [Robot Data Inspector · 下载练习包](https://github.com/Qiuhui-China/robot-data-inspector/archive/refs/heads/main.zip)

**[训练步数更多，Loss 更低，就该换模型吗？](https://github.com/Qiuhui-China/so101-act-lab)**<br>
在同一组 SO-101 示范上比较两个 ACT 模型。验证损失下降，夹爪预测越界率却从 11.30% 升到 16.46%。 [SO-101 ACT Lab · 下载练习包](https://github.com/Qiuhui-China/so101-act-lab/archive/refs/heads/main.zip)

**[手册写的是 .10，报错为什么提到 .100？](https://github.com/Qiuhui-China/rdk-studio-guide)**<br>
从 RDK Studio 连接 X5 时的地址冲突开始，选择你看到的现象，生成一份排查记录。 [RDK Studio Guide · 下载练习包](https://github.com/Qiuhui-China/rdk-studio-guide/archive/refs/heads/main.zip)

## 我给地瓜机器人提交的改进

- [robot-learning-platform #129](https://github.com/D-Robotics/robot-learning-platform/pull/129) · 给按示范编号存放的视频增加逐段帧数校验，同时保留合法的共享分片。附最小复现和回归测试。
- [rdk-device-skills #3](https://github.com/D-Robotics/rdk-device-skills/pull/3) · 对照不同分支的示例，补充从臂 ID 和标定文件的核对步骤。

## 社区与教学

我在 BuilderX 负责重庆[雾客松](https://wakeathon.builderx.club/)的技术命题，也在北京大学上海校友会 AI 协会组织技术交流、主讲亲子创造营。如果你试过上面的项目，欢迎在对应仓库提 Issue，告诉我哪一步最难跟上。

[个人网站](https://qiuhui.org/)  ·  [联系我](mailto:qiuhui@pku.org.cn)
