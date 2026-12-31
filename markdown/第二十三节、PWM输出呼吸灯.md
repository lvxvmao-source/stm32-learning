# PWM输出呼吸灯

这节当中我们来写呼吸灯的代码，他的核心就是让pwm的占空比随时间进行正弦变化，这样使得小灯的亮度发生变化。

建立新的文件，首先设置定时器TIM1，打开时钟树的设置

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231151742173.png" alt="image-20261231151742173" style="zoom:67%;" />

我们可以看到右下角的APB2中的timer clocks经过计算可以到到8Mhz，计算的方法我们之前的介绍当中有讲。

之后转到tim1的设置

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231151916071.png" alt="image-20261231151916071" style="zoom:67%;" />

除了之前的时钟来源设置，我们要在这里添加通道一的模式设置。

我们介绍过定时器的通道设置一共有8种不同的模式如下：

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231152048503.png" alt="image-20261231152048503" style="zoom:67%;" />

而在下拉的选项菜单当中，我们可以看到：

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231152141886.png" alt="image-20261231152141886" style="zoom:80%;" />

这么多的选项该如何选择呢？

首先最上面的3个选项带有Input Capture这个是指输入捕获，这个之后再讲。最下面带有Forced Output，这个是指强制输出，在往上的4个是指PWM的模式，剩下的4个是指8种输出模式的前四种。

之后来看他们的结尾，No Output是指两种输出禁止，带CH1是指正常输出引脚，带CH1N是指互补输出。

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231155335367.png" alt="image-20261231155335367" style="zoom:67%;" />

在极性选择相同的情况下，这两种的输出是相反的。

在这里我们选择PWM的两个通道全部打开，这样可以实现两组LED交替闪烁。

这时我们再看下面的设置。

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231155602980.png" alt="image-20261231155602980" style="zoom:67%;" />

第一行是我们之前的时基单元设置，最后一行是我们的PWM设置。其余的我们暂时用不到。

这里先进行第一行的设置，将它展开之后，我们可以看到。

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231155739781.png" alt="image-20261231155739781" style="zoom:67%;" />

含义我们之前已经介绍过，这里不再介绍，通过时基单元设置周期这里我们将输入的8Mhz，修改为1000hz，即1ms的周期。

接下来设置PWM。

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231155951929.png" alt="image-20261231155951929" style="zoom:67%;" />

首先是PWM的模式设置，在8种模式当中，一共有PWM1和PWM2两种模式选择。

第二行是CCR的初始值预设，我们选择0。

第3行是是否使能CCR预加载，和PSC预分频，ARR自动重装，和RCR重复计数器一样，他也有预加载功能

​	CH/CHN Polarity这个是指是极性选择是正极性（high）还是负极性（low）

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231155335367.png" alt="image-20261231155335367" style="zoom:67%;" />

设置好之后，我们直接生成代码。

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231201413156.png" alt="image-20261231201413156" style="zoom:80%;" />

我们可以看到此时右边的引脚设置当中已经有两个引脚被设置成定时器模式，之后我们输出PWM的波形就从这两个引脚输出。

接下来，我们来介绍新的函数使用，首先是使能函数。

我们可以使用这两个函数实现PWM的正常输出和互补输出的使能。

- `HAL_StatusTypeDef HAL_TIM_PWM_Start(TIM_HandleTypeDef *htim, uint32_t Channel)`

- ` HAL_TIMEx_PWMN_Start(&htim1, TIM_CHANNEL_1);`

我们在循环代码的前面添加

```c++
  HAL_TIM_PWM_Start(&htim1, TIM_CHANNEL_1);
  HAL_TIMEx_PWMN_Start(&htim1, TIM_CHANNEL_1);
```



之后是有关于读取和修改定时器的具体硬件信息的编程接口。

<img src="第二十节、定时器基础.assets/image-20261229201228197.png" alt="image-20261229201228197" style="zoom: 50%;" />

```c++
__HAL_TIM_SET_PRESCALER(__HANDLE__, __PRESC__);
__HAL_TIM_GET_PRESCALER(__HANDLE__);

__HAL_SET_COUNTER(__HANDLE__, __PRESC__);
__HAL_TIM_GET_COUNTER(__HANDLE__);

__HAL_SET_AUTORELOAD(__HANDLE__, __PRESC__);
__HAL_GET_AUTORELOAD(__HANDLE__);
  
__HAL_TIM_SET_COMPARE(__HANDLE__, __CHANNEL__, __COMPARE__);
__HAL_TIM_GET_COMPARE(__HANDLE__, __CHANNEL__)
```

这写函数从上到下分别是PSC，CNT，ARR，CCR的值设置和值获取。

我们之前介绍过，设置PWM实际上就是比较CNT当中不断累加的值和CCR当中设定值的大小来设定的电压，使用的是PWM1模式，CCR大于等于CNT的时候是高电压。

那么此时的占空比是`CCR/(ARR+1)`,我们要让这个占空比成正弦变化，即等于0.5sin(2Pit)+0.5

<img src="第二十三节、PWM输出呼吸灯.assets/image-20261231202035208.png" alt="image-20261231202035208" style="zoom:67%;" />

正弦曲线可以看成无数个小长方体组成的。

当时间t的时候，曲线在这里可以看成宽为（t+x）的矩形，这时的占空比可以计算出来，再由公式我们可以得到该占空比时的CCR。

通过不断地改变CCR当中的值，我们可以拟合出近似的曲线并输出到之前TIM1的引脚。

之后我们在循环代码当中添加

```c++
    float t = HAL_GetTick() * 0.001;
    float duty_cycle = 0.5 + 0.5 * sin(2 * 3.14 * t);
    uint16_t arr = __HAL_TIM_GET_AUTORELOAD(&htim1);
    uint16_t ccr = duty_cycle * (arr + 1);
    __HAL_TIM_SET_COMPARE(&htim1, TIM_CHANNEL_1, ccr);
```

因为这里我们使用了sin所以我们在代码的开头添加`#including “math.h”`

之后运行代码，我们可以看到两个小灯交替的闪烁。
