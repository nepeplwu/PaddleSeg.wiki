# 新特性

* CVPR 2021 AutoNUE语义分割赛道 **冠军方案** 开源！
* 全新开源的超轻量级人像分割模型PPSeg，基于百度自采的大规模半身人像数据训练，适用于 **视频会议** 等半身像场景
* 新增交互式分割应用场景，基于**seed based SOTA模型RITM** 提供了基于 **人像** 和 **COCO+LVIS** 训练的权重
* 全新发布的交互式分割工具EISeg，可用于快速标注数据
* 新增人像分割领域的经典模型 **PortraitNet**，新增Transformer系列 SOTA模型 **SwinTransformer**
* 优化模型预测的后处理逻辑，提升模型预测精度

# 问题修复

* [#1123](https://github.com/PaddlePaddle/PaddleSeg/pull/1123) 修复模型剪枝时内存不足的问题
* [#1100](https://github.com/PaddlePaddle/PaddleSeg/pull/1100) 修复CrossEntropyLoss 使用 weight权重时训练无法收敛的问题
* [#1082](https://github.com/PaddlePaddle/PaddleSeg/pull/1082) 修复模型剪枝脚本运行失败的问题
* [#1081](https://github.com/PaddlePaddle/PaddleSeg/pull/1081) 修复了Windows系统下预测脚本输出保存路径不正确的问题
* [#1078](https://github.com/PaddlePaddle/PaddleSeg/pull/1078) 修复多卡训练模型时DataLoader未设置work_init_fn导致多进程中所使用同样的random seed的问题
* [#34c1bbf](https://github.com/PaddlePaddle/PaddleSeg/commit/34c1bbf545cb730678659753864da85b2ffcb4ee)、[#30860e](https://github.com/PaddlePaddle/PaddleSeg/commit/30860e67ddfa67c02078631a8a7cd54da0f44494) 修复DecoupledSegNet和SFNet导出失败的问题

# 致谢

<p>
    <a href="https://github.com/parap1uie-s"><img src="https://avatars.githubusercontent.com/u/23453851?v=4" width=75 height=75></a>
    <a href="https://github.com/txyugood"><img src="https://avatars.githubusercontent.com/u/7403063?v=4" width=75 height=75></a>
    <a href="https://github.com/AlwaysGemini"><img src="https://avatars.githubusercontent.com/u/34996622?v=4" width=75 height=75></a>
    <a href="https://github.com/yazheng0307"><img src="https://avatars.githubusercontent.com/u/50820616?v=4" width=75 height=75></a>
    <a href="https://github.com/geoyee"><img src="https://avatars.githubusercontent.com/u/71769312?v=4" width=75 height=75></a>
    <a href="https://github.com/linhandev"><img src="https://avatars.githubusercontent.com/u/29757093?v=4" width=75 height=75></a>
</p>

* 非常感谢 [parap1uie-s](https://github.com/parap1uie-s) 提交了修复代码 [#1078](https://github.com/PaddlePaddle/PaddleSeg/pull/1078) 
* 非常感谢 [txyugood](https://github.com/txyugood) 贡献了PortraitNet模型
* 非常感谢 [AlwaysGemini](https://github.com/AlwaysGemini) 提交了修复代码 [#1081](https://github.com/PaddlePaddle/PaddleSeg/pull/1081)、[#1082](https://github.com/PaddlePaddle/PaddleSeg/pull/1082)
* 非常感谢 [yazheng0307](https://github.com/yazheng0307) 进行了文档的整理工作 [#1075](https://github.com/PaddlePaddle/PaddleSeg/pull/1075)
* 非常感谢 [geoyee](https://github.com/geoyee)、[linhandev](https://github.com/linhandev)贡献了交互式分割工具[EISeg](./contribute/EISeg)

**注**：*排名不分先后*

------

# New Features
* CVPR 2021 AutoNUE Semantic Segmentation Track Championship Technical Report is open sourced!
* A ultra-lightweight portrait segmentation model named PPSeg is open sourced, which is training based on large-scale portrait data collected by Baidu and suitable for scenes such as **video conference**
* We provide interactive segmentation application scenarios, based on the **seed based SOTA model RITM** and provides weights training on **portrait** and **COCO+LVIS**.
* A newly released interactive segmentation tool **EISeg** can be used to quickly label data
* Added the classic model **PortraitNet** in the field of portrait segmentation, and added the Transformer series SOTA model **SwinTransformer**
* We optimize the post-processing logic of model prediction to improve model prediction accuracy

# Bug Fix
* [#1123](https://github.com/PaddlePaddle/PaddleSeg/pull/1123) Fix the problem of insufficient memory during model pruning
* [#1100](https://github.com/PaddlePaddle/PaddleSeg/pull/1100) Fix the problem that the weighted CrossEntropyLoss cannot converge during training 
* [#1082](https://github.com/PaddlePaddle/PaddleSeg/pull/1082) Fix the problem that the model pruning script fails to run
* [#1081](https://github.com/PaddlePaddle/PaddleSeg/pull/1081) Fix the problem that the save path of the prediction script under Windows system is incorrect
* [#1078](https://github.com/PaddlePaddle/PaddleSeg/pull/1078) Fix an issue where the DataLoader did not set work_init_fn when training the model in multi-card, which caused the same random seed to be used in multiple processes
* [#34c1bbf](https://github.com/PaddlePaddle/PaddleSeg/commit/34c1bbf545cb730678659753864da85b2ffcb4ee)/[#30860e](https://github.com/PaddlePaddle/PaddleSeg/commit/30860e67ddfa67c02078631a8a7cd54da0f44494) Fix the problem that DecoupledSegNet and SFNet cannot be successfully exported

# Thanks


<p>
    <a href="https://github.com/parap1uie-s"><img src="https://avatars.githubusercontent.com/u/23453851?v=4" width=75 height=75></a>
    <a href="https://github.com/txyugood"><img src="https://avatars.githubusercontent.com/u/7403063?v=4" width=75 height=75></a>
    <a href="https://github.com/AlwaysGemini"><img src="https://avatars.githubusercontent.com/u/34996622?v=4" width=75 height=75></a>
    <a href="https://github.com/yazheng0307"><img src="https://avatars.githubusercontent.com/u/50820616?v=4" width=75 height=75></a>
    <a href="https://github.com/geoyee"><img src="https://avatars.githubusercontent.com/u/71769312?v=4" width=75 height=75></a>
    <a href="https://github.com/linhandev"><img src="https://avatars.githubusercontent.com/u/29757093?v=4" width=75 height=75></a>
</p>

* Thank you very much [parap1uie-s](https://github.com/parap1uie-s) for submitting the repair code [#1078](https://github.com/PaddlePaddle/PaddleSeg/pull/1078) 
* Thank you very much [txyugood](https://github.com/txyugood) for contributing the PortraitNet model
* Thank you very much [AlwaysGemini](https://github.com/AlwaysGemini) for submitting the repair code [#1081](https://github.com/PaddlePaddle/PaddleSeg/pull/1081)、[#1082](https://github.com/PaddlePaddle/PaddleSeg/pull/1082)
* Thank you very much [yazheng0307](https://github.com/yazheng0307) for organizing the documents [#1075](https://github.com/PaddlePaddle/PaddleSeg/pull/1075)
* Thank you very much [geoyee](https://github.com/geoyee)/[linhandev](https://github.com/linhandev) for contributing the interactive segmentation tool [EISeg](./contribute/EISeg)

**Note**：*In no particular order*