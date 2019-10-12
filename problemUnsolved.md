# 疑难未解

## 2019.10.11

### *定时器5的通道3、4无法输入捕获*

已解决，[点击这里查看](problemSolved#定时器5的通道3、4输入捕获)

问题是这样的：我设置TIM5的四个通道为输入捕获模式，分别用来捕获遥控器接收器发出的四道PWM波。我的TIM初始化函数设置如下：

```c
//寄存器版本
void PWM_IN_Init(void)
{
    uint32_t arr = 0xffff;
    uint16_t psc = 84 - 1; //以1Mhz的频率计数，每0xffffus发生一次计数器更新中断

    RCC->APB1ENR |= 1 << 3; //TIM5 时钟使能
    RCC->AHB1ENR |= 1 << 0; //使能 PORTA 时钟

    //TIM5->CH1   PA0
    GPIO_Set(GPIOA, GPIO_Pin_0, GPIO_Mode_AF, GPIO_OType_PP, GPIO_Fast_Speed, GPIO_PuPd_UP);
    GPIO_AF_Set(GPIOA, 0, 2); //PA0,AF2
    //TIM5->CH2   PA1
    GPIO_Set(GPIOA, GPIO_Pin_1, GPIO_Mode_AF, GPIO_OType_PP, GPIO_Fast_Speed, GPIO_PuPd_UP);
    GPIO_AF_Set(GPIOA, 1, 2); //PA1,AF2
    //TIM5->CH3   PA2
    GPIO_Set(GPIOA, GPIO_Pin_2, GPIO_Mode_AF, GPIO_OType_PP, GPIO_Fast_Speed, GPIO_PuPd_UP);
    GPIO_AF_Set(GPIOA, 2, 2); //PA2,AF2
    //TIM5->CH4   PA3
    GPIO_Set(GPIOA, GPIO_Pin_3, GPIO_Mode_AF, GPIO_OType_PP, GPIO_Fast_Speed, GPIO_PuPd_UP);
    GPIO_AF_Set(GPIOA, 3, 2); //PA3,AF2

    TIM5->ARR = arr; //设定计数器自动重装值
    TIM5->PSC = psc; //预分频器

    //TIM5->CH1   PA0
    TIM5->CCMR1 |= 1 << 0; //CC1S=01 选择输入端 IC1 映射到 TI1 上
    TIM5->CCMR1 |= 0 << 4; //IC1F=0000 配置输入滤波器 不滤波
    TIM5->CCMR1 |= 0 << 2; //IC1PSC=00 配置输入分频,不分频
    TIM5->CCER |= 0 << 1; //CC1P=0 上升沿捕获
    TIM5->CCER |= 1 << 0; //CC1E=1 允许捕获计数器的值到捕获寄存器中
    //TIM5->CH2   PA1
    TIM5->CCMR1 |= 1 << 8; //CC2S=01 选择输入端 IC2 映射到 TI2 上
    TIM5->CCMR1 |= 0 << 12; //IC2F=0000 配置输入滤波器 不滤波
    TIM5->CCMR1 |= 0 << 10; //IC2PSC=00 配置输入分频,不分频
    TIM5->CCER |= 0 << 5; //CC2P=0 上升沿捕获
    TIM5->CCER |= 1 << 4; //CC2E=1 允许捕获计数器的值到捕获寄存器中
    //TIM5->CH3   PA2
    TIM5->CCMR2 |= 1 << 0; //CC3S=01 选择输入端 IC3 映射到 TI3 上
    TIM5->CCMR2 |= 0 << 4; //IC3F=0000 配置输入滤波器 不滤波
    TIM5->CCMR2 |= 0 << 2; //IC3PSC=00 配置输入分频,不分频
    TIM5->CCER |= 0 << 9; //CC3P=0 上升沿捕获
    TIM5->CCER |= 1 << 8; //CC3E=1 允许捕获计数器的值到捕获寄存器中
    //TIM5->CH4   PA3
    TIM5->CCMR2 |= 1 << 8; //CC4S=01 选择输入端 IC4 映射到 TI4 上
    TIM5->CCMR2 |= 0 << 12; //IC4F=0000 配置输入滤波器 不滤波
    TIM5->CCMR2 |= 0 << 10; //IC4PSC=00 配置输入分频,不分频
    TIM5->CCER |= 0 << 13; //CC4P=0 上升沿捕获
    TIM5->CCER |= 1 << 12; //CC4E=1 允许捕获计数器的值到捕获寄存器中

    TIM5->EGR = 1 << 0; //软件控制产生更新事件,使写入 PSC 的值立即生效,
    //否则将会要等到定时器溢出才会生效!

    TIM5->DIER |= 0x0F << 1; //允许捕获 1、2、3、4 中断

    TIM5->CR1 |= 0x01; //使能定时器 5
    MY_NVIC_Init(3, 3, TIM5_IRQn, 2); //组2,抢占优先级3，响应优先级0
}
```

```c
//库函数版本
void PWM_IN_Init(void)
{
    GPIO_InitTypeDef GPIO_InitStructure;
    NVIC_InitTypeDef NVIC_InitStructure;
    TIM_ICInitTypeDef TIM_ICInitStructure;
    TIM_TimeBaseInitTypeDef TIM_TimeBaseStructure;

    // Enable GPIOA and TIM5 clock
    RCC_AHB1PeriphClockCmd(RCC_AHB1Periph_GPIOA, ENABLE);
    RCC_APB1PeriphClockCmd(RCC_APB1Periph_TIM5, ENABLE);

    // GPIO configuration. Push-pull alternate function
    GPIO_InitStructure.GPIO_Pin = GPIO_Pin_0 | GPIO_Pin_1 | GPIO_Pin_2 | GPIO_Pin_3;
    GPIO_InitStructure.GPIO_Mode = GPIO_Mode_AF;
    GPIO_InitStructure.GPIO_Speed = GPIO_Speed_50MHz;
    GPIO_InitStructure.GPIO_OType = GPIO_OType_PP;
    GPIO_InitStructure.GPIO_PuPd = GPIO_PuPd_UP;
    GPIO_Init(GPIOA, &GPIO_InitStructure);

    // GPIO alternate function configuration
    GPIO_PinAFConfig(GPIOA, GPIO_PinSource0, GPIO_AF_TIM5);
    GPIO_PinAFConfig(GPIOA, GPIO_PinSource1, GPIO_AF_TIM5);
    GPIO_PinAFConfig(GPIOA, GPIO_PinSource2, GPIO_AF_TIM5);
    GPIO_PinAFConfig(GPIOA, GPIO_PinSource3, GPIO_AF_TIM5);

    // Close TIM5
    TIM_DeInit(TIM5);
    // TIM5 configuration. Prescaler is 84, period is 0xFFFF, and counter mode is up
    TIM_TimeBaseStructure.TIM_Period = 0xFFFF;
    TIM_TimeBaseStructure.TIM_Prescaler = 84 - 1;
    TIM_TimeBaseStructure.TIM_ClockDivision = TIM_CKD_DIV1;
    TIM_TimeBaseStructure.TIM_CounterMode = TIM_CounterMode_Up;
    TIM_TimeBaseStructure.TIM_RepetitionCounter = 0;
    TIM_TimeBaseInit(TIM5, &TIM_TimeBaseStructure);

    // TIM5 input configuration. Capture on rising edge and filter value is 0x0B
    TIM_ICInitStructure.TIM_Channel = TIM_Channel_1;
    TIM_ICInitStructure.TIM_ICPolarity = TIM_ICPolarity_Rising;
    TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;
    TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;
    TIM_ICInitStructure.TIM_ICFilter = 0x0B;
    TIM_ICInit(TIM5, &TIM_ICInitStructure);

    TIM_ICInitStructure.TIM_Channel = TIM_Channel_2;
    TIM_ICInitStructure.TIM_ICPolarity = TIM_ICPolarity_Rising;
    TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;
    TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;
    TIM_ICInitStructure.TIM_ICFilter = 0x0B;
    TIM_ICInit(TIM5, &TIM_ICInitStructure);

    TIM_ICInitStructure.TIM_Channel = TIM_Channel_3;
    TIM_ICInitStructure.TIM_ICPolarity = TIM_ICPolarity_Rising;
    TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;
    TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;
    TIM_ICInitStructure.TIM_ICFilter = 0x0B;
    TIM_ICInit(TIM5, &TIM_ICInitStructure);

    TIM_ICInitStructure.TIM_Channel = TIM_Channel_4;
    TIM_ICInitStructure.TIM_ICPolarity = TIM_ICPolarity_Rising;
    TIM_ICInitStructure.TIM_ICSelection = TIM_ICSelection_DirectTI;
    TIM_ICInitStructure.TIM_ICPrescaler = TIM_ICPSC_DIV1;
    TIM_ICInitStructure.TIM_ICFilter = 0x0B;
    TIM_ICInit(TIM5, &TIM_ICInitStructure);

    // NVIC initialization
    NVIC_InitStructure.NVIC_IRQChannel = TIM5_IRQn;
    NVIC_InitStructure.NVIC_IRQChannelPreemptionPriority = 3;
    NVIC_InitStructure.NVIC_IRQChannelSubPriority = 3;
    NVIC_InitStructure.NVIC_IRQChannelCmd = ENABLE;
    NVIC_Init(&NVIC_InitStructure);

    // TIM5 interrupt configuration
    TIM_ITConfig(TIM5, TIM_IT_CC1, ENABLE);
    TIM_ITConfig(TIM5, TIM_IT_CC2, ENABLE);
    TIM_ITConfig(TIM5, TIM_IT_CC3, ENABLE);
    TIM_ITConfig(TIM5, TIM_IT_CC4, ENABLE);

    // Enable TIM5
    TIM_Cmd(TIM5, ENABLE);
}
```

两个版本效果是一样的。但是，当我实际测试时却出了问题。通道1、2能够很好的捕获输入的pwm波，但是通道3、4却没有任何反应。我一开始怀疑是我代码中对通道3、4初始化问题，可能和通道1、2设置有差别。但是实际上仔细查看后没有任何问题。于是我开始怀疑是我引脚连接出错了，TIM5的通道1、2、3、4分别对应PA0、1、2、3，通过示波器，确认确确实实PA2、3是由PWM波输入的，并且两个引脚也复用为TIM5的通道3、4了，那按道理的话就应该会不断进入TIM5的中断函数啊。然后我通过控制变量，先将通道1、2、4输入捕获关闭，只打开通道3输入捕获，并且一旦进入TIM5中断就通过串口打印“ok”，但是却一直都没有打印出任何内容，我通过KEIL的调试功能也发现TIM5->SR(状态寄存器)中的通道3捕获中断位始终为0。换通道4也是一样的没有打印任何东西。但是通道1、2却可以。明明是一样的初始化设置啊！！！！所以现在的问题就是通道3、4对应的因脚上明明由PWM波输入，但是却无法进入捕获中断。很迷，我在网上找了很久也没找到答案，似乎没人遇到这个问题。然后我就怀疑是不是我的板子坏了？？抱着这个疑惑，我换了一块新的板子试了试，发现结果一样，都是通道1、2有用，通道3、4无任何反应。所以不是板子坏了。接着我又怀疑是不是因为PA2、3在引脚复用上和其他功能冲突了。查阅手册后发现，PA2可复用为“USART2_TX, TIM2_CH3,TIM5_CH3, TIM9_CH1,EVENTOUT”，PA3可复用为“USART2_RX, TIM2_CH4,TIM5_CH4, TIM9_CH2,EVENTOUT”。然而我并没有用到USART2和TIM2、TIM9啊，串口我用的是USART6，不冲突。所以我现在实在是没办法了，只能断定是硬件固有bug。
