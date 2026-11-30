# 面向对象程序设计 · 第3章 类和对象 实验

山东师范大学 计算机与人工智能学院　课程：面向对象程序设计（教师：张庆科）

- 班级：计工本2504
- 学号：202511160406
- 姓名：赵飞

## 实验任务

第 3 章共 4 个相互独立的子任务，由易到难：

| 子任务 | 类 | 考察重点 |
|:---:|---|---|
| 任务一 | `Date` 日期类 | 类的定义与封装、构造函数初始化列表、日期合法性校验、基姆拉尔森公式求星期 |
| 任务二 | `Triangle` 三角形类 | 成员函数设计、海伦公式、最长边定类型、浮点近似比较 |
| 任务三 | `MyArray` 动态数组类 | 构造/析构、拷贝构造与深拷贝、`new[]`/`delete[]`、多文件工程 |
| 任务四 | `Point` 空间点类 | 友元函数的声明与类外定义、欧氏/曼哈顿/切比雪夫距离、中点 |

## 目录结构

```
.
├─ 任务1_Date/date.cpp            日期类 Date 与测试主函数
├─ 任务2_Triangle/triangle.cpp    三角形类 Triangle 与测试主函数
├─ 任务3_MyArray/                 多文件工程
│   ├─ MyArray.h                  类声明（#ifndef 保护）
│   ├─ MyArray.cpp                成员函数实现
│   └─ main.cpp                   测试主函数
├─ 任务4_Point/point.cpp          空间点类 Point、友元函数与测试主函数
└─ 运行截图/                      四个程序的运行结果截图
```

## 编译与运行

开发环境：Windows 11 64 位，Dev-C++ 5.11（TDM-GCC 4.9.2，MinGW64），C++11。

```bash
# 任务一 / 二 / 四：单文件
g++ -std=c++11 -Wall -finput-charset=UTF-8 -fexec-charset=GBK -o date.exe 任务1_Date/date.cpp
g++ -std=c++11 -Wall -finput-charset=UTF-8 -fexec-charset=GBK -o triangle.exe 任务2_Triangle/triangle.cpp
g++ -std=c++11 -Wall -finput-charset=UTF-8 -fexec-charset=GBK -o point.exe 任务4_Point/point.cpp

# 任务三：多文件，三个文件必须一起编译链接
g++ -std=c++11 -Wall -finput-charset=UTF-8 -fexec-charset=GBK -o myarray.exe 任务3_MyArray/MyArray.cpp 任务3_MyArray/main.cpp
```

`-fexec-charset=GBK` 用于让中文在 Windows 控制台正常显示，不加以 UTF-8 输出会乱码。
