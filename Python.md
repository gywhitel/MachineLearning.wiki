# Fundamentals
1. #后为注释
2. Python3的print要加括号`print()`
3. 字符串要用单引号或双引号框起来`'string'`or`''string''`
4. 运行方式
* 命令行。小黑框，代码完回车直接输出
* IDE集成开发环境
* 在线编辑器
6. 逻辑运算符
	>：大于
	<：小于
	>=：大于等于
	<=：小于等于
	==：等于。比较两个值是否相等。之所以用两个等号，是为了和变量赋值区分开来。
	!=：不等与
	not：逻辑“非”。如果x为True，则not x为False
	and：逻辑“与”。如果x为True，且y为True，则x and y为True
	or：逻辑“或”。如果x、y中至少有一个为True，则x or y为True
7. In Python2.7   
Input() can receive number directly, while does not work in Python3
	 
8. if 条件:
	       选择执行的语句
	
* 特别说明：条件后面的冒号不能少，同样必须是英文字符。
* 特别特别说明：if内部的语句需要有一个统一的缩进，一般用4个空格。python用这种方法替代了其他很多编程语言中的{}。你也可以选择1/2/3...个空格或者按一下tab键，但必须整个文件中都统一起来。千万不可以tab和空格混用，不然就会出现各种莫名其妙的错误。所以建议都直接用4个空格。
9. while 条件:
* 循环执行的语句
* 用缩进来表示从属关系
* 缩进相同表示同一个程序块
	
10. 使用随机生成函数前要加上
	`from random import randint`
	引入模块的方法：
	  `from 模块名 import 方法名`
	使用randint时要randint(min,max)分别为上下限
11. 变量名不是你想起就能起的：
*  第一个字符必须是字母或者下划线“_”
*  剩下的部分可以是字母、下划线“_”或数字（0-9）
* 变量名称是对大小写敏感的，myname和myName不是同一个变量。
Correct Variables:
```
		   i
		   __my_name
		   name_23
		   a1b2_c3
```		
Wrong variables:
```
		   2things
		   this is spaced out
		   my-name
```		
12. for循环(Do NOT forget `:`)    `for…in… :`
```
	for i in range(1,101):
	#101 is not included
	i do not need previous declaration
```
13. 字符串
	可用‘string'或“string”来表示字符串，当句子中有’时用“”
	• 用转义符\来表示引号
	`'I\'m' == "I'm"`
	• 转义符可表示同一行
```
	print('this is a\
	single line')
	GOT this is a single line
```
14. 可以进行字符串之间的叠加
	EX:
```
	Str1='good'
	Str2='bye'
	Print(str1+str2)
	```
	Print('very'+str1)
	# strings + numbers
	'my age is'+str(18)
	```OR
	Num=18
	'my age is'+str(num)
	#对字符串进行格式化  ··· %
	Num=18
	Print('my age is %d' %num)
	%d  for integers
	%f for float point numbers
	%s for strings
```
15. 循环嵌套
```
	for i in range(1,6):   #
	    for j in range(0,i):
	        print'*',  #逗号使得每次循环的输出在同一行
	    print'\n'
```
	最终输出一个三角形
16. 缩进是python中表明框架的唯一手段
	四个空格/tab为一个缩进
17. Python3里用input接收数字必须声明类型
EX:
```
	Number=int(input())
			Float(input())
		=eval(input())
```
18. Print in the same line
```
	print('*',end='')
	#print in the same line by adding , in python 2
	#while using end=''(2 single quotes) in py3
```
19. If elif else 条件后必须加冒号
```
	if ans>num: print('too big')
	    elif ans<num: print('too small')
	    else : print('You got the right answer, %d' %num)
```
## 数据类型
### 整数int  
### 浮点数float(不精确存储)  

### 字符串str
* 用'' or ""括起来的文本 '''...'''可以表示多行字符串  
* **转义字符** 
'=',\n=换行,\t=tab r''表示''内内容不转义
* 以unicode编码<字符编码]1 >>>ord('A') 65 返回字符对应的整数(unicode) >>>chr(66) 'B'将编码转换为字符
* 当code中包含中文时要以UTF-8编码保存，在文件开头加
```
#!/usr/bin/env python3
#-*- coding:utf-8- -*-
```
* len()计算str包含的字符数
* split() 按照（）内字符分割字符串，（为空格）
* find()
* 格式化输出 ---- 占位符：%d-int,%f-float,%s-string,%x十六进制整数
```
for j in range(0,3):
    for i in range(0,6):
        print('The Info Gain of A%d of MONK-%d is' % ((i+1), (j+1)),)
        print(dtree.averageGain(data[j], monkdata.attributes[i]))
```
Only one '`%`  
- 操作字符串
    -字符串的分割
	`split()`
 按空白字符(空格、\n,\t)对字符串进行分割
```
	>>> sentence='I am a man'
	>>> sentence.split()
	['I', 'am', 'a', 'man']
```
`Split('.')` 按照`.`进行分割(即使.后没有字符,也会形成一个空字符)
    - 字符串的连接
	 `Join`  返回字符串  前面为连接符，可以为空
```
','.join(['I','miss','you'])
		'I,miss,you'
		---------------------------
		s = ';'
		li = ['apple', 'pear', 'orange']
		fruit = s.join(li)
		print fruit
		'apple;pear;orange'
```
    - 遍历 `for…in…`
```
s='a string'  
	for c in s
	• 字符串不能通过访问修改值
	Ex:  s[0]=b    ERROR
	• 切片
	>>> aword
	'I miss you'
	>>> aword[0:5]
	'I mis'
	>>> aword[:-1]
	'I miss yo'
	>>> aword[:]
	'I miss you'
```

### 布尔值True,False
用来表示逻辑“是”“非”的一种类型，它只有两个值，True和False。（注意这里没有引号，有了引号就变成字符串了）
可用and,or,not 运算
### 空值None
None!=0  

### 变量
组成uppercase/lowercase,number,_ 不能以数字开头
### 常量
大写的变量名表示常量(习惯上，实际可变)
### list 列表
Index starts from 0.
Way to create a list:
```
entropy = [dtree.entropy(monkdata.monk1),
         dtree.entropy(monkdata.monk2),
        dtree.entropy(monkdata.monk3)]
```
list内元素可以不同
```
letters=['A','B','C']
letters[0]='A'
letters[-1]='C'
#负的表示从后向前
#------------list操作**
list.append(x)
#将一个元素添加到列表结尾
list.extend(list)
#将一个列表中所有元素添加到另一个list中
list.insert(i,x)
#将x插入到list中第i个位置
```
### tuple元组
和list类似，但是初始化后不能修改
### Dictionary
`dictionary={key1:value1,key2:value2} `
key可以是数字、字符串、bool；必须唯一
```
score={'John':90,
'Jack':92
'Rose':95
}
```
* 有点类似C里的结构体。只能通过访问key来访问value `score['John']=90`
* 可以通过赋值改变某一项；
* 在dictionary中增加一项,为一个新的key赋值 `score['David']=93`
* 判断key是否在dictionary中
`in 'key' in dictionary` 返回boolean
	`get score.get('')`返回None（无结果）
删除key `pop(key)` `dict.pop(key)`

### Set
**无序无重复**元素的集合

create a set
`s=set{1,2,3,1}`

Actually,the set s is 
`s={1,2,3}`
> 可以用add()向set中添加元素，用remove() 删除元素


## 文件
* 打开文件
`f=open('path','w')`
> f为标识文件的变量，path为文件路径，open的第二个参数为打开方式（可省略，默认以只读方式打开）：
> r-只读
> w-只写（覆盖原文件内容）
> a-追加写入... 
`f=open('file',)`
默认以只读方式打开

* 读取文件内容 read(size) size为可选数值，指定字符串长度；若不指定或为负，则读取整个文件

读取文件中数据到data
```
data=f.read()
print(data)
f.close()
```
用完文件记得关闭
**Ex**
```
ex chart.txt
A 1 2 3
B 4 5
C 6 7 8


f.open('chart.txt')
lines=f.readlines()
#readline只读取第一行

>>>print(lines)
['A 1 2 3\n','B 4 5\n','C 6 7 8']
for line in lines
        data=line.split()
        #line为lines的每一行，data为line分割后的list
        
        sum=0
        for score in data[1:]:
        #从data[1]开始循环
        
        sum+=int(score)
        result='%s\t:%d\n'%(data[0],sum)

写入文件
write('content') 在当前打开文件中写入信息(content)
f=open('file','a')
#以追加写入方式打开
f.write('content')
f.close()
读取网页信息
from urllib import request
city_code=request.urlopen(' http://m.weather.com.cn/data5/city.xml')
#save the info of the website as a file city_code
print(city_code.read())

try...except
try:
    code1
except:
    code2
当try中的code1出错时会跳try，执行except内的code2，这样就保证程序出错时仍能继续进行
```

## Module
模块是一个包含了函数和变量的py文件。
比如之前import random, random 就是一个module，通过import 可以使用其中的函数 使用其中函数时要在函数前加上module名
```
import random
random.randint()
dir(module)来了解module中有哪些函数
from math import pi as math_pi可以对引用的函数改名
```
## 函数
### 定义函数
function(parameters)
**ex**
```
def abs(x):
    if x>=0:
        return(x)
    else: return(-x)
```
使用def 定义函数，写出函数名 （函数的参数）：
### 函数的参数
可以为参数设置默认值(default argument values)
### 位置参数
`def power(x,n=2):`
x here is position argument
* 默认参数必须指向不变对象
L为返回值，重复调用就进行了迭代
```
def add_end(L=[]):
    L.append('END')
    return L
#L should be immutable
def add_end(L=None):
    if L is None:
        L = []
    L.append('END')
    return L
```
### 可变参数
* 在参数前加 * ，函数内部参数接收一个tuple，因此可以输入任意个参数。
* 若要输入一个list或tuple，在list/tuple前加 * ，做参数即可。 *list表示将list中所有元素作为参数传递给函数。
#### 关键字参数(keyword arguments)
```
>>> def person(name,age):
	print('name:',name,'age:',age)
#we defined a function"person" using keyword arguments(name,age)
>>> person('jack',31)
name: jack age: 31 other: {}
>>> person(age=31,name='jack')
name: jack age: 31 other: {}
#pass arguments according to each argument's name
```
#### 包裹传递(VarArgs parameters)
包裹位置传递
将传递的参数组成一个tuple
```
def func(*pack):
	print (type(pack))
	print(pack)
//We defined a function that can take any number of parameters
//Variable number of Arguments
func(1)
<class 'tuple'>
(1,)
func(1,2,3)
<class 'tuple'>
(1, 2, 3)
func('str1','str2')
<class 'tuple'>
('str1', 'str2')
```
#### 包裹关键字传递
传递变量必须以key=value的形式 将传递的变量组成一个dictionary
```
def func(**info):
	print(type(info))
	print(info)
func(jack=20,jason=23)
<class 'dict'>
//the arguments we gave form a dictionary
{'jack': 20, 'jason': 23}
```
---


# Object-Oriented Programming

假设我们要处理学生的成绩表，为了表示一个学生的成绩，**面向过程**的程序可以用一个dict表示：
```	
std1 = { 'name': 'Michael', 'score': 98 }
std2 = { 'name': 'Bob', 'score': 81 }
```
而处理学生成绩可以通过函数实现，比如打印学生的成绩：
```
def print_score(std):
    print('%s: %s' % (std['name'], std['score']))
```
如果采用面向对象的程序设计思想，我们首选思考的不是程序的执行流程，而是Student这种数据类型应该被视为一个**对象**，这个对象拥有name和score这两个属性（Property/attribute）。如果要打印一个学生的成绩，首先必须创建出这个学生对应的对象，然后，给对象发一个print_score消息，让对象自己把自己的数据打印出来。


```
	class Student(object):
	def __init__(self, name, score):
        self.name = name
        self.score = score
	def print_score(self):
        print('%s: %s' % (self.name, self.score))
```
给对象发消息实际上就是调用对象对应的关联函数，我们称之为对象的方法（Method）。面向对象的程序写出来就像这样：

```
bart = Student('Bart Simpson', 59)
lisa = Student('Lisa Simpson', 87)
bart.print_score()
lisa.print_score()
```

面向对象的设计思想是从自然界中来的，因为在自然界中，**类（Class）**和**实例（Instance）**的概念是很自然的。Class是一种抽象概念，比如我们定义的Class——Student，是指学生这个概念，而实例（Instance）则是一个个具体的Student，比如，Bart Simpson和Lisa Simpson是两个具体的Student(instance)。
	
```
	1  class student():
	2         def __init__(self,name,score):
	3                 self.name = name
	4                 self.score = score
	5 
	6         def print_score(self):
	7                 print('The score of %s is %s'%(self.name,self.score))
	8 
	9 bart = student('Bart',80)
	
	1 >>> bart.print_score() 
	Use method print_score(empty argument)
	2 The score of Bart is 80
	
	3 >>> bart.name
	4 'Bart'
	Call attribute name

	10 >>> bart.surname = 'Jane'
	11 >>> bart.surname
	12 'Jane'
	Give a instance bart a new attribute surname
	16 >>> student.surname
	The attribute surname is own by bart only, not sharing it with the whole object
	13 >>> student.gender = 'M'
	14 >>> bart.gender
	15 'M'
	Give the class a new attribute. Its instances can share the attribute
```
We can also define a subclass of a class
```
class StudentPython(Student):
    language = 'Python'
    IDE = 'VS Code'
    def program(self):
        return ...

class subclassName(className):
```
We defined a subclass StudentPython of class Student. The subclass inherit the methods and attributes of its parent class.

# Problems
## Breakpoint cannot be hit while debugging in VSCode

```
//Launch.json Configuration
"name": "Python",
           "type": "python",
           "request": "launch",
           "stopOnEntry": true,
           "pythonPath": "${config:python.pythonPath}",
            "program": "${file}",
            "cwd": "${workspaceFolder}",
            "env": {"name":"value"},`
            "envFile": "${workspaceFolder}/.env",
            "debugOptions": [
                "DebugStdLib",
                "RedirectOutput"
```

After add arguments to env and debugOption, it works!
- At first, `env` has no arguments. I guess, this is why the variables displays nothing.
- `RedirectOutput` is the only argument of `debugOptions`, which would directly output everything. Maybe this is why the program never stop. 