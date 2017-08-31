Welcome to the python-learning wiki!
# 学习Python体会

## 关于“电脑”与“计算机”的本质
  1. 计算机的本质是计算；
  2. “计算机”computer的翻译好于“电脑”；
  3. 电脑接近于人工智能；

## 关于编程语言与计算
  1. 编程语言的主要目的是让计算机完成计算工作；
  2. 所有编程语言描述计算时，都尽可能采用直接的算术或变量或公示，如算术计算，变量命名与赋值：
### 算术
    'print ("Hens", 25+30/6)
     print ("Roosters", 100-25*3%4)
     print (3 + 2 + 1 - 5 + 4 % 2 - 1.00 / 4.00 + 6)'
***
### 变量命名与赋值
    'cars = 100
    space_in_a_car = 4.0
    drivers = 30
    passengers = 90
    cars_not_driven = cars - drivers
    cars_driven = drivers
    carpool_capacity = cars_driven * space_in_a_car
    average_passengers_per_car = passengers / cars_driven'
***
### 导入参数，即从Python模块库(特征库)中输入参数、变量、公式等到当前脚本中，如
    'from sys import argv
    script, first, second, third = argv
    print ("The script is called:", script)
    print ("Your first variable is:", first)
    print ("Your second varialbe is:", second)
    print ("Your third variable is:", third)‘
指的是，从Python特征库中输入4个参数，不管具体是什么，当运行Python脚本时，这4个参数会参与运行，分别成为“script, first, second third“四个变量的值。
参数的值在运行Python脚本时直接赋予。比如：
> $ python ex13.py apple orange grape

3. 只有当需要文本语言指示时，会使用“print”函数；
4. 其他更多的函数操作是为了让计算机执行重复操作，这包含：
> what if 函数

> for 函数

> ...