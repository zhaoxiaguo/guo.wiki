Appium 是一个开源、跨平台的自动化测试工具，用于测试原生和轻量移动应用，支持iOS, Android 和 FirefoxOS 平台。Appium 驱动苹果的 UIAutomation 库和 Android 的 UiAutomator 框架，使用 Selenium 的 WebDriver JSON 协议。下图是Appium在Android端的原理架构图

![](https://github.com/zhaoxiaguo/guo/blob/master/appium%E4%BA%A4%E4%BA%92%E6%A1%86%E6%9E%B6.jpg)

从图中可以看出，Appium Client是对webdriver原生api的一些扩展和封装，它配合原生的webdriver来使用，二者缺一不可。Appium Server有两个主要功能：首先它作为一个http服务器端，接收从Appium Client发送过来的命令（可以认为是case中的具体操作）。其次，它作为bootstrap客户端，在接收Client的命令后，通过socket方式，把这些命令发给目标android机器的bootstrap来驱动Uiautomator执行自动化操作。

