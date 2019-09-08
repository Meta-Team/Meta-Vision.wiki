# QC的踩坑实录
## 在Mac上打开代码
前置条件 安装homebrew

打开Terminal，输入
```
brew install cmake
```
安装cmake
完成后，输入
```
brew install opencv
```
安装opencv
然后，输入
```
brew install boost
```
安装boost库。

Finally, 打开CLion打开代码开心地玩耍！

## Jetson Nano（大概的？）流程？
### 安装Cmake 3.1*
在官网上下载Cmake3.1* 的Linux版本，tar.gz的那个
解压到简单的目录中
然后在terminal 中！
```
cd (解压的目录)
```
输入
```
./bootstrap
```
完成后，输入
```
make -j 8
```
完成后，输入
```
sudo make install
```
### 安装boost库
```
sudo apt-get install libboost-all-dev
sudo apt-get install aptitude
aptitude search boost
```
Finally！
Git代码
cd 代码目录
git submodle update
mkdir build
cd build
cmake ..
make

看上去比较正常了。。。然而还是有错(*/ω＼*)。。。
溜了溜了。。。戳个签（Sept 8, 2019）