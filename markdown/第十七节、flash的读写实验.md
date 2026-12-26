# 第十七节、flash的读写实验

我们这节课来使用按钮来切换小灯的亮灭，之前我们也写过类似的代码，但那时我们让引脚读取到低电平来实现控制，这里我们让芯片读取引脚电平的变化来实现，比如读取到上升沿或者时下降沿。

虽然单片机的中断有利用上升沿和下降沿来实现，但是我们之后再来讲中断。

所以这里使用代码来实现。

和之前一样，我们先来创建一个工程文件。

设置好小灯的引脚之后，在按键的引脚设置的时候，我们选择默认上拉，这样我们按下按键产生一个下降沿，再抬起按键，产生一个上升沿。

将这段代码添加到循环当中：

```c++
    cur = HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_12);
    if (cur == GPIO_PIN_SET && per == GPIO_PIN_RESET)
    {
      HAL_Delay(50);
      cur = HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_12);
      if(cur == GPIO_PIN_SET && per == GPIO_PIN_RESET)
      {
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_6);
      }
    }     
    per = cur;
```

我们添加定义：

```c++
  uint8_t per = GPIO_PIN_SET;
  uint8_t cur = GPIO_PIN_SET;
```

这样写的话我们无法记录小灯的状态，我们再进行修改。

```c++
  /* USER CODE BEGIN 2 */
  uint8_t per = GPIO_PIN_SET;
  uint8_t cur = GPIO_PIN_SET;
  uint8_t led_state = 0;

  /* USER CODE END 2 */

  /* Infinite loop */
  /* USER CODE BEGIN WHILE */
  while (1)
  {
    cur = HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_12);
    if (cur == GPIO_PIN_SET && per == GPIO_PIN_RESET)
    {
      HAL_Delay(50);
      cur = HAL_GPIO_ReadPin(GPIOB, GPIO_PIN_12);
      if(cur == GPIO_PIN_SET && per == GPIO_PIN_RESET)
      {
        led_state = !led_state;
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_6, led_state);
      }
    }     
    per = cur;
  }
```

以上便可以实现按键上升沿控制小灯状态反转。之后来写flash的读写，因为我也没有flash的模块，手头也没有其他的SPI模块，所以写的对不对也不知道。

再次打开之前的项目，点击左侧的通信SPI选项，这里可以设置spi的模式。

![image-20261226133822011](第十七节、flash的读写实验.assets/image-20261226133822011.png)

单片机有两个spi的选项，我们在这里随便选择一个即可。

在这里的8种模式当中，我们选择全双工作为主机，这样单片机可以作为主机发送和接收。

下面的NSS设置我们 选择disable.

刚刚发现，keysking的小灯引脚和SPI1的引脚好像冲突，还是只记录下大概流程吧。

将片选功能的引脚设置为推挽输出，默认是高电平，这样将电平拉低来进行选择从机。

在SPI的设置下方，我们可以看见。

<img src="第十七节、flash的读写实验.assets/image-20261226134716978.png" alt="image-20261226134716978" style="zoom:67%;" />

这三组是基本参数，时钟参数，高级参数。

基本参数：

- 数据帧的格式：这里只有一个默认的。
- 数据长度：之前介绍的8位或者是16位。
- 传输顺序：从低位开始或者从高位开始传输。

以上的三个选择参考从机的硬件设定。

时钟参数：

- 分频系数：由之前的时钟树，我们可以知道，SPI1挂载在APB2上，SPI2在APB1上。它实际的频率在这个基础之上还要进行一个分频。

    <img src="第十七节、flash的读写实验.assets/image-20261226135445567.png" alt="image-20261226135445567" style="zoom:67%;" />

- 波特率：由分频系数来计算得到，APB总线上的频率除以分频系数的到实际的波特率。

- 时钟的极性：默认情况下时钟的高低电平。

- 时钟的相位：沿第一边沿采集和第二边沿采集。

相位和极性的选择由从机数据手册可以得到。它支持的模式0到模式3可以由这个表得到。

![image-20261226135933672](第十七节、flash的读写实验.assets/image-20261226135933672.png)

高级设置：

- CRC校验：
- NSS类型：

这两个用不到，暂时不需要设置。

到这里为止我们的SPI初始化的内容就进行完毕。

在具体的实验当中，我们会使用到三个具体的编程接口，分别是：

- `HAL_StatusTypeDef HAL_SPI_Transmit(SPI_HandleTypeDef *hspi, const uint8_t *pData, uint16_t Size, uint32_t Timeout)`

- `HAL_StatusTypeDef HAL_SPI_Receive(SPI_HandleTypeDef *hspi, uint8_t *pData, uint16_t Size, uint32_t Timeout)`

- `HAL_StatusTypeDef HAL_SPI_TransmitReceive(SPI_HandleTypeDef *hspi, const uint8_t *pTxData, uint8_t *pRxData, uint16_t Size, uint32_t Timeout)`

以上的3个函数分别表示发送数据，接收数据，在发送的时候同时接收数据。

针对他们的参数，分别是：

- SPI的句柄指针：一般是`&hspi1`或者是`&hspi2`。
- 发送/接受的数组：
- 发送/接受的数组长度：单位是字节
- 延迟时间：

注意：在发送的同时进行接收，我们要求发送的字节数目和接受的字节数目是相同的。

