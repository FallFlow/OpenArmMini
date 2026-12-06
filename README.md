# Open Arms Mini 主臂装配体

[SolidWorks 总装](SolidWorks/OpenArmMini.SLDASM) · [STEP 总装](STEP/OpenArmMini.STEP) · [Apache 2.0 许可证](LICENSE)

![Open Arms Mini 左右主臂装配图](Image/Image.png)

基于 [pkooij/open-arms-mini](https://github.com/pkooij/open-arms-mini) 仓库在 SolidWorks 中重新装配了主臂，STS3215 舵机模型来自 [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100/blob/main/STEP/SO100/STS3215_03a.step)，舵机控制板安装板进行了修改以便于螺栓固定。

为避免因观察方向不同而混淆左右，零件以左臂为基准，右臂需要单独打印的镜像件统一使用 `Mirror` 前缀。例如，左臂打印 `J2`，右臂打印 `MirrorJ2`。如果某个零件没有对应的 `Mirror` 文件，左右臂就使用同一个模型。

## Open Arms Mini Leader Arm Assembly

[SolidWorks assembly](SolidWorks/OpenArmMini.SLDASM) · [STEP assembly](STEP/OpenArmMini.STEP) · [Apache 2.0 license](LICENSE)

I reassembled the leader arm in SolidWorks using parts from [pkooij/open-arms-mini](https://github.com/pkooij/open-arms-mini). The STS3215 servo model comes from [SO-ARM100](https://github.com/TheRobotStudio/SO-ARM100/blob/main/STEP/SO100/STS3215_03a.step). I modified the mounting plate for the servo controller board so it can be bolted in place.

To avoid confusion when viewing the assembly from different angles, the file names use the left arm as the reference. Mirrored parts that need to be printed separately for the right arm use the `Mirror` prefix. For example, print `J2` for the left arm and `MirrorJ2` for the right. If a part has no matching `Mirror` file, use the same model for both arms.
