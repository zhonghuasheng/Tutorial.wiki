1. 下载MinGW安装程序
   https://sourceforge.net/projects/mingw/
2. 点击安装，安装后出现这个图说明Manager安装好了
  ![image](https://github.com/zhonghuasheng/Tutorial/assets/16185320/7fd68db6-1a18-4ce6-8cb3-7f85cfbc09ed)
3. 配置环境变量
![image](https://github.com/zhonghuasheng/Tutorial/assets/16185320/36e8e57c-e675-4613-8e2f-9ccaeb25d5da)
4. 验证 MinGW是否安装成功，win+r 输入 cmd, 输入mingw-get，弹出 MinGW Installation Manager管理窗口，然后`关闭这个窗口，一定要关闭`
5. 安装gcc， win+r 输入 cmd， 输入 mingw-get install gcc
6. 验证gcc 是否安装成功，输入 gcc -v 查看版本
