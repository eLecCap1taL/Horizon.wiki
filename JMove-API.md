## 简介

CSRM 实现了一套可自由切换的抽象化移动接口 (**JMove**)

只要不过于破坏式地使用它，你可以简单地兼容急停CFG、加速静步等基于 **JMove** 的模块。

如果 **JMove** 与其他模块共同使用，**JMove** 会有一些额外的接口可供使用。他们会被额外标注。

## JMove.cfg (无必须前置依赖) (与 IMStop 耦合)

介绍 JMove 的外部接口

#### 1. 移动接口

* +/-jforward
* +/-jback
* +/-jleft
* +/-jright

这四个接口的使用方法与 CS2 自带的移动方法使用方式基本无异。

它们是强制式的。

> 这意味着如果当你同时使用`+jleft`和`+jright`时会停下，哪怕是 Jmove 处于手柄模式时也是如此
>
> 这是什么意思？
>
> 例如: 先使用`rightleft -1 0 0`再使用`rightleft 1 0 0`，会向右行走而不是停下，与键盘移动的行为不一致。而这正是 JMove 想要解决的问题之一
>
> "强制式" 意味着它们的状态并不会叠加。这意味着使用`+jleft` `+jleft` `-jleft` 时会停下而不是继续向左走。这是与原版不同的。



* If_Moving (移动触发)
* If_Stop (停止触发)

这两个接口会在移动状态发生改变时触发，调用对应的内容。其具体内容注册在 RegEdit.cfg 中。

> 受CFG功能限制，实际上其监听的是”理论移动状态“，而不是"实际移动状态"
>
> 例如：当急停关闭时，按 A 后再按 D，速度会**缓慢**降低至0。降速过程中的"实际移动状态"是移动中，但"理论移动状态"是已停止。
>
> 常见的使用场景是仅跑打开枪准心跟随，可以利用这个接口简单实现。(例如 CrossHairWork.cfg)



* NDBMovement (未斜走) (**IMStop** Only)
* DBMovement (斜走) (**IMStop** Only)

这两个接口会在行走状态发生改变时触发，调用对应的内容。其具体内容注册在 RegEdit.cfg 中。

他们有和上一条类似的注意事项，即"理论移动状态"的相关限制。



* +/-SetSprint

使用此接口进行静步以兼容状态接口。

它是强制式的。它的效果类似于 `forwardback`，这也是为什么它叫做 **Set**Sprint

#### 2. 状态接口

* SetMovementCT (手柄)
* SetMovementKB (键盘)

这两个接口会改变 JMove 的移动实现方式

> 使用基于手柄的移动会导致开启轮盘/控制器时无法移动
>
> 之后仅基于手柄移动可用的接口会用 (CT Only) 标注



* SetJMovementFull (CT Only)

将 JMove 的移动速度设置为全速

> 它有什么用 ?
>
> 使用这个格式对 RMove (JMove 的更内层实现) (CT Only) 进行覆写可以方便地改变 JMove 的移动速度。
>
> 具体参见 JMove.cfg 的具体内容。



* NowWSStatus (CT Only)
* NowADStatus (CT Only)
* NowSprintStatus 
* NowMovementStatus (CT Only) (前三者的总和)

使用这四个接口可以对当前的移动状态进行刷新。

注意到 `NowSprintStatus` 并不是 CT Only 的。这是合理的。

> 它有什么用？
>
> 例如，当你通过自定义的 SetJMovementSpeed 对 Jmove 的移动速度进行修改后，显然人物的移动速度不会改变，只有当再次触发方向键的时候才会生效，这不是我们想要的。通过调用 NowMovementStatus 可以立即刷新人物的速度。
>
> 它可以一定程度上监测“实际移动状态”。这是为什么？
>
> 因为以正确的方式调用另一些接口，它可以兼容 CT 模式下的急停 (**IMStop**)，不会在急停中途(速度未到零，但理论移动状态已为停止)刷新掉玩家身上的微小速度。



* JMoveRevOn (CT Only) (Dev Only)
* JMoveRevOff (CT Only) (Dev Only)

翻转\复原玩家的速度，同时 Swap RMove 使得玩家移动操作反向。

不会立即刷新速度。如果需要立即刷新请调用 `NowMovementStatus`



* SetIMStopW/S/WS 
* SetIMStopA/D/AD

使用这两个接口来替代急停CFG中常见的 `forwardback 0.0001 0 0` 等类似量，可以做到上文提到的使急停CFG与 `NowMovementStatus`兼容。

当 `If_IMStop_Enable` 不绑定于 `If_IMStop_Enable_Content` 时 (**IMStop**，用于强制开关急停)，此接口无效，同时不会更新 `NowMovementStatus`。



* ClearMV
* ClearFB

调用这两个接口可以分别使 KB 和 CT 的移动状态清空，并还原至初始状态。