# 自动发牌机 · final_project

先看 `docs/接线与排查.md`。这个工程基于桌面提供的 Keil 源码，采用 Lab 4 的 CCS 工程格式。新版上轮接 PE4/PE5，不能按旧接线直接运行。

1. 在 CCS 12 选择 File → Import… → Code Composer Studio → CCS Projects，选择当前 final_project 文件夹，勾选 final_project。保持 Copy projects into workspace 不勾选，点击 Finish。导入后在左侧展开 final_project 并打开 main.c。
2. 选 Debug 配置，执行 Project → Build Project。目标为 TM4C123GH6PM，编译器 TI ARM 20.2.7.LTS；启动文件、链接脚本和 CCS 版 TivaWare 库都在工程内。
3. V3.9 以手动摆好的朝向为中位。上电、按 RESET 或在 CCS 下载程序前，先把出牌口摆到[照片里的起始朝向](docs/转盘中位参考.jpg)。从 CCS 启动时，点击 Debug 下载，再点 Resume。正常开机直接进入菜单，下盘静止。
4. 单测方向时先取出牌。按住板载 SW1，按一下 RESET。看到 `TURN TEST V3.9` 后松开 SW1，等屏幕显示 `READY`。短按 SW1 时显示 `SW1 DOWN`，松开后程序向下盘发出一次 100 ms 的负向全幅点动指令，然后显示 `SW1 SENT`。SW2 同理，方向相反。测完摆回中位，松开两键，按 RESET 返回菜单。
5. 选「自定义」并开始，默认 3 人、每人 3 张。按出牌口朝向观察者的视角，每轮依次在中间、左侧（目标 +90°）、右侧（目标 −90°）各发一张，共三轮。转盘从左向右连续经过中间，到右侧才制动发牌。斗地主也按此顺序发 17 轮，再到左侧 +45° 位置连发 3 张底牌。这两种玩法正常结束后回到估计的中位。其他人数和德州扑克的工位见[接线与排查](docs/接线与排查.md)。
6. 先试一轮时，放入三张牌，选菜单第四项「3张发牌」，按 SW1 进入，再按 SW1 开始。第一张在中位发，向左转一次发第二张，再向右连续转到另一端发第三张。下盘每次只在目标处制动，经过中位时不停也不发牌。第三张结束后停在右侧。下次运行前按提示手动摆回中位，按 SW1 确认。参照[本机转向视角](docs/转向实测视角.jpg)。

7. 多轮后中位逐渐向右偏时，用「自定义」3 人各 3 张对准中线试发。正常开机后在主菜单长按 SW1 约一秒进入回中微调。默认 +2 ms，只在右端回到中位时向左多驱动 2 ms。仍偏右就按一次外接 UP，偏左就按一次 DOWN，每次调整 2 ms。短按 SW1 应用，SW2 取消。按 RESET 或重新上电会恢复编译时的默认值。

| 要改什么 | 文件 |
|---|---|
| 引脚、单张搓牌时长、转盘速度、传感器开关 | config.h |
| 下盘正反点动、上轮单独点动、启动顺序 | main.c |
| 驱动正反转、停止、刹车 | motor.c |
| 发牌顺序与每张牌动作、转盘定位 | dealer.c、carousel.c |
| 按键、系统节拍 | bsp_keys.c、bsp_sys.c |
| 菜单、显示、字库 | ui.c、st7735.c、gfx.c、font_*.c |
| CCS 启动、内存分配、下载目标 | tm4c123gh6pm_startup_ccs.c、tm4c123gh6pm.cmd、targetConfigs/ |

`driverlib/`、`inc/` 是编译依赖。若新 CCS 工作区提示找不到 20.2.7.LTS，在 Preferences → Code Composer Studio → Build → Compilers 增加 `F:\embedded system\embedded system\CCS\tools\compiler` 后重建。也可以从工程根目录运行 `& .\tools\build.ps1`，生成 `BuildCheck/CardDealer_CCS.out`。不要混用原压缩包中的 CardDealer.hex、MotorTest.hex：它们不包含此次换脚及点动入口。
