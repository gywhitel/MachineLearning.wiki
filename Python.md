
# Fundamentals
---
# Object-Oriented Programming
假设我们要处理学生的成绩表，为了表示一个学生的成绩，面向过程的程序可以用一个dict表示：
```	
std1 = { 'name': 'Michael', 'score': 98 }
std2 = { 'name': 'Bob', 'score': 81 }
```
而处理学生成绩可以通过函数实现，比如打印学生的成绩：
```
def print_score(std):
    print('%s: %s' % (std['name'], std['score']))
```
如果采用面向对象的程序设计思想，我们首选思考的不是程序的执行流程，而是Student这种数据类型应该被视为一个对象，这个对象拥有name和score这两个属性（Property）。如果要打印一个学生的成绩，首先必须创建出这个学生对应的对象，然后，给对象发一个print_score消息，让对象自己把自己的数据打印出来。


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
面向对象的设计思想是从自然界中来的，因为在自然界中，类（Class）和实例（Instance）的概念是很自然的。Class是一种抽象概念，比如我们定义的Class——Student，是指学生这个概念，而实例（Instance）则是一个个具体的Student，比如，Bart Simpson和Lisa Simpson是两个具体的Student。
	
```
	1 ﻿class student():
	2         def __init__(self,name,score):
	3                 self.name = name
	4                 self.score = score
	5 
	6         def print_score(self):
	7                 print('The score of %s is %s'%(self.name,self.score))
	8 
	9 bart = student('Bart',80)
	
	1 ﻿>>> bart.print_score() 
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
## title 2
### title 3

