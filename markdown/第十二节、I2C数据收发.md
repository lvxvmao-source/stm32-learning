# 第十二节、I2C数据收发

在这一节我们会使用一个I2C的oled显示屏来显示数据。

和之前一样，创建新的项目工程，在左侧的connectivity当中选择对应的I2C，这里一共有两个。

我们在这里使用的是I2C1的配置。

点击后，在右侧可以设置对应的I2C模式。

<img src="第十二节、I2C数据收发.assets/image-20261223204428831.png" alt="image-20261223204428831" style="zoom:67%;" />

此时在下方可以看到对应的参数，上面是主机参数，下面是从机参数。

当stm32作主机的时候设置上面，作从机的时候，我们设置下面。

<img src="第十二节、I2C数据收发.assets/image-20261223204814213.png" alt="image-20261223204814213" style="zoom:67%;" />

第一个选项是输出的模式，我们之前介绍过模式的选择，该单片机一共有两种分别是：标准和快速。

我们使用快速模式，这时下面会展示出时钟的频率和对应的占空比。

<img src="第十二节、I2C数据收发.assets/image-20261223205005198.png" alt="image-20261223205005198" style="zoom:67%;" />

这时我们可以看到右边的引脚设置，对应的I2C引脚已经被标出。

<img src="第十二节、I2C数据收发.assets/image-20261223205234879.png" alt="image-20261223205234879" style="zoom:67%;" />

这时再打开左侧的GPIO页面可以看到对应的I2C引脚的具体的设置。

然后生成代码。

不同的oled显示屏会有不同的驱动芯片，这些芯片当中会告诉你所谓的从机地址。

我使用的时CH1116,常见的还有，SSD1306等，这个需要自己尝试。

在这一章，我们要学习两个编程接口，分别是

`HAL_StatusTypeDef HAL_I2C_Master_Transmit(I2C_HandleTypeDef *hi2c, uint16_t DevAddress, uint8_t *pData, uint16_t Size, uint32_t Timeout)`

`HAL_StatusTypeDef HAL_I2C_Master_Receive(I2C_HandleTypeDef *hi2c, uint16_t DevAddress, uint8_t *pData, uint16_t Size, uint32_t Timeout)`

这两个函数分别可以从从机来进行写和读，他们的传入参数分别是所使用的I2C的地址，从机的地址，要传输的数据，数据的长度，等待时间。

他们的返回值都是执行之后的状态，表示执行成功，或者是失败等。

而要驱动屏幕全亮，我们还需要一些初始化代码，我们在这里让屏幕全亮，并且从显示屏读取状态信息，然后让单片机上面的指示灯点亮。

这里传入显示屏的字符是`0x00,0x8d,0x14,0xaf,0xa5`

在循环上面的用户代码当中添加一下代码：

```c++
  uint8_t message[] = {0x00,0x8d,0x14,0xaf,0xa5};
  uint8_t received[1] = {0};

  HAL_I2C_Master_Transmit(&hi2c1, 0x7A, message, 5, HAL_MAX_DELAY);
  HAL_I2C_Master_Receive(&hi2c1, 0x7A, received, 1, HAL_MAX_DELAY);
  if((0xfd | received[0]) == 0xfd) 
  {
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_6, GPIO_PIN_SET);
  } 
  else 
  {
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_6, GPIO_PIN_RESET);
  }
```

如果屏幕点亮后，我们可以从屏幕的状态字节当中的第七位当中读到0，没电亮读到1。所以这里使用了一点逻辑运算。
