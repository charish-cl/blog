:::info
games101配置环境踩的坑

vcpkg不算很好用吧，最后还是下载别人编译好的OpenCV库，Edigen数学库用的vcpkg下载的

成功让games101的作业跑了起来

花了大概一天半时间，配环境真的折磨

:::

[article/details/116591459](https://blog.csdn.net/LOER_C/article/details/116591459)

[Vcpkg——C++包管理工具](https://zhuanlan.zhihu.com/p/87391067)

## 解决

[账号]

2606791763

[密码]

LH20220303

## Cmake

[CMake 良心教程，教你从入门到入魂](https://zhuanlan.zhihu.com/p/500002865)

[【CMake】cmake的install指令_Yngz_Miao的博客-CSDN博客_cmake install](https://blog.csdn.net/qq_38410730/article/details/102837401)

## vcpkg下载太慢

[vcpkg国内镜像使用方法](https://zhuanlan.zhihu.com/p/383683670)

## vcpkg配置

[vcpkg配置攻略（镜像加速与集成使用）](https://zhuanlan.zhihu.com/p/447391308)

-DCMAKE_TOOLCHAIN_FILE=E:/C++/Tools/vcpkg/scripts/buildsystems/vcpkg.cmake

## 安装opencv

vcpkg install opencv:x64-mingw-static eigen3:x64-mingw-static

## 直接下载编译好的

[Clion配置OpenCV最新最最最最简单方法 免编译](https://www.johngo689.com/68817/)

## vcpkg下载的opencv有问题

改了自己下的编译好的版本解决了

:::danger
cmake_minimum_required(`<font style="color:#98c379;">`VERSION 3.17`</font>`)
project(`<font style="color:#98c379;">`vcpkg_mingw_demo`</font>`)
set(`<font style="color:#98c379;">`CMAKE_CXX_STANDARD 17`</font>`)

set( `<font style="color:#98c379;">`TARGET_TRIPLET `</font>`"`<font style="color:#98c379;">`x64-windows-static`</font>`")
set( `<font style="color:#98c379;">`OpenCV_DIR  E:/C++/Lib/OpenCV-MinGW-Build`</font>`)
set( `<font style="color:#98c379;">`Eigen3_DIR  E:/C++/Tools/vcpkg/installed/`</font><font style="color:#56b6c2;">`${`</font><font style="color:#98c379;">`TARGET_TRIPLET`</font><font style="color:#56b6c2;">`}`</font><font style="color:#98c379;">`/share/eigen3`</font>`)

find_package(`<font style="color:#98c379;">`OpenCV  REQUIRED`</font>`)
include_directories(`<font style="color:#56b6c2;">`${`</font><font style="color:#98c379;">`OpenCV_INCLUDE_DIRS`</font><font style="color:#56b6c2;">`}`</font>`)

add_executable(`<font style="color:#98c379;">`vcpkg_mingw_demo main.cpp`</font>`)
_`<font style="color:#5c6370;"></font>`_target_link_libraries(`<font style="color:#98c379;">`vcpkg_mingw_demo PRIVATE `</font><font style="color:#56b6c2;">`${`</font><font style="color:#98c379;">`OpenCV_LIBS`</font><font style="color:#56b6c2;">`}`</font>`)

:::

测试成功运行

:::warning
_`<font style="color:#c678dd;">`#include `</font>`_`<font style="color:#98c379;">`"iostream"
`</font>`_`<font style="color:#c678dd;">`#include`</font>`_`<font style="color:#98c379;">`<opencv2/opencv.hpp>
`</font>`_`<font style="color:#c678dd;">`using namespace `</font>`_`<font style="color:#e5c07b;">`std`</font>`;
_`<font style="color:#c678dd;">`using namespace `</font>`_`<font style="color:#e5c07b;">`cv`</font>`;

_`<font style="color:#c678dd;">`int `</font>`_`<font style="color:#61afef;">`main`</font>`() {

    `<font style="color:#e5c07b;">`Mat `</font>`img = `<font style="color:#61afef;">`imread`</font>`(`<font style="color:#98c379;">`"E:/84333405_p0.jpg"`</font>`);
    _`<font style="color:#c678dd;">`if `</font>`_(img.`<font style="color:#61afef;">`empty`</font>`()) {
    `<font style="color:#e06c75;">`cout `</font>`<< `<font style="color:#98c379;">`"Error" `</font>`<< `<font style="color:#61afef;">`endl`</font>`;
    _`<font style="color:#c678dd;">`return `</font>`_-`<font style="color:#d19a66;">`1`</font>`;
    }
    `<font style="color:#61afef;">`imshow`</font>`(`<font style="color:#98c379;">`"Lena"`</font>`, img);
    `<font style="color:#61afef;">`waitKey`</font>`();
    _`<font style="color:#c678dd;">`return `</font>`_`<font style="color:#d19a66;">`0`</font>`;
}

:::

![](https://cdn.nlark.com/yuque/0/2022/png/21550360/1663299908584-6091b235-3f07-4fa9-aab7-dcd625591131.png)

## Ubuntun配Games101作业环境

:::warning
踩坑：让wsl有图形页面显示，后面发现运行太慢，还是windows上开发舒服

:::

[Ubuntu 22.04换国内源 清华源 阿里源 中科大源 163源_nudt_qxx的博客-CSDN博客_ubuntu国内源哪个好](https://blog.csdn.net/xiangxianghehe/article/details/122856771)

[ubuntu 安装openGL_imperfect00的博客-CSDN博客_ubuntu安装opengl](https://blog.csdn.net/u011961856/article/details/76889625)

[Ubuntu安装OpenGL_Raywit的博客-CSDN博客_ubuntu安装opengl](https://blog.csdn.net/qq_40520596/article/details/111663646)

[WSL2中使用VcXsrv实现xfce4图形界面+声音传输](https://zhuanlan.zhihu.com/p/150555651)

`<font style="color:rgb(68, 68, 68);">`export DISPLAY="`grep nameserver /etc/resolv.conf | sed 's/nameserver //'`:0"`</font><font style="color:rgb(153, 153, 153);">`
`</font><font style="color:rgb(56, 58, 66);background-color:rgb(250, 250, 250);">`startxfce4`</font>`

`<font style="color:rgb(56, 58, 66);background-color:rgb(250, 250, 250);"></font>`

glxinfo | grep "OpenGL version" 作者：你是一个一个一硌 [https://www.bilibili.com/read/cv8285780](https://www.bilibili.com/read/cv8285780) 出处：bilibili

:::color2
sudo apt install x11-apps mesa-utils

glxgears

:::

[在WSL上配置OpenGL3.3开发环境](https://www.bilibili.com/read/cv8285780)

 cd cmake-build-debug

 ./Rasterizer #启动

git clone [https://github.com/glfw/glfw.git](https://github.com/glfw/glfw.git)

cd glfw

mkdir build && cd build

cmake ..

make -j4

sudo make install