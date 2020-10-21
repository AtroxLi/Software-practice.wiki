Welcome to the Software-practice wiki!
This is the requirement analysis of course manager.
1:function
以课程负责人身份登陆,在该页面中，下方表格初始显示为已创建的课程;上方有输入框，在输入框中输入课程名再点击查询，可以在新页面中返回目标课程;点击创建课程进入创建课程页面,点击修改进入修改课程页面,点击删除可以将该课程删除;
创建课程页面：输入课程信息，点击提交，显示成功页面，点击返回按钮返回主页
修改课程页面同创建课程页面类似，课程信息可修改，提交后显示修改成功页面；
修改或创建操作进行时都会检查约束，不满足则无法输入。成功后则会进入成功页面（有按钮返回主页面）
点击课程后的描述按钮进入课程描述界面，显示课程信息，即与修改课程页面类似，但不可进行修改等操作。
2:original version of requirement details
轻量级培养方案管理系统需求分析

业务流程图
略

功能分析
课程负责人用户界面实现：
通过jsp来实现课程负责人用户界面，课程负责人用户界面主要有以下几部分组成：
1、	课程记录陈列表（以首个字的首字母为序，排列该课程负责人所创建过的课程，展示课程的前几条基础信息，其余用“。。。”代替）
其最右侧有：修改、删除、查看 三个选项，点击则进入相应界面。
2、	查找课程搜索框，对课程按照关键字进行查找，将结果返回在课程记录陈列表中。
3、	创建课程按钮，点击后进入创建课程界面，进行创建课程操作。
4、	导出课程大纲，在课程记录最右侧，有导出按钮，可以将课程信息以pdf的格式进行输出处理。
创建课程功能实现：
通过登陆界面以课程负责人身份登录，在课程负责人用户界面中，通过点击创建课程按钮，打开创建课程页面。通过填写并提交jsp表单，来对课程数据库进行增添记录的操作。
提交完成jsp表单前，首先通过输入课程负责人密码再次验证课程负责人身份，如增加成功，显示创建成功界面，等待3s或者点击返回，自动跳转到课程负责人用户界面。
Jsp表单具体内容包括：
1、	课程基本信息：课程编号，课程性质，课程名称（中英文），课程学分，课程总学时，理论教学课时，实验教学课时，适用专业
2、	课程内容：课程描述，课程目标，课程内容（课程描述用文本的形式对课程的性质、面向对象、教学目标、教学要求等做概要性描述。课程内容需要逐项增加，课程内容与课程目标之间需要建立关联。课程内容包括理论部分和实验部分）
3、	课程教学安排：包括各项课程内容的前后序关系，每项课程内容建议所需的课时数，每周学时等。
4、	课程先修和后继：一门课程可以有多个前修课程，也可以有多个建议的后续课程。
5、	课程教学方法与手段：用文本的形式说明本课程采用哪些教学方法与手段
6、	考核方式及成绩评定：用文本的形式说明课程的考核方式、成绩比例及平时的纪律要求等
7、	教材及主要参考书：列出该课程相关的推荐教材和参考文献（包括书目和网络资源），格式为：作者，《书名》（版别），出版社，出版时间。
查找、修改和删除课程界面实现：
在课程负责人用户界面，可以通过关键字索引查找目标课程。查找完毕后，将相关课程以一条条记录的格式列在界面上，在其最右侧显示修改和删除的操作。
点击删除操作，会弹出小框，要求再次输入课程负责人密码来核实身份，密码输入正确后，将该课程从数据库中删除。
点击修改操作，以表单的格式显示该课程所有的信息，点击某一信息条目即可对其进行修改，待需要修改的全部信息修改完毕后，点击提交按钮，再次输入课程负责人密码来核实身份，验证成功后，对数据库中该条记录的内容进行更新操作。提示修改成功界面，等待3s后或手动点击返回原界面按钮再次跳转回课程负责人用户界面。



数据库管理：

课程负责人表：课程负责人id，课程负责人用户名，课程负责人密码
表名：manager

属性	字段类型	是否主键	含义	备注
name	varchar	/	课程负责人用户名	/
password	varchar	/	课程负责人密码	/
id	int	是	课程负责人id	自增型

课程基础信息表：课程负责人id，课程id，课程性质，课程名，课程学分，课程学时，课程理论学时，课程实验学时，课程对应专业，课程描述，课程目标，课程教学方法，课程考核方法
表名：course_info1

属性	字段类型	是否主键	含义	备注
id	int	/	课程负责人id	/
courseid	varchar	是	课程编号	/
attribute	enum	/	课程性质	/
name	varchar	/	课程名称	/
point	enum	/	课程学分	/
period	int	/	课程学时	/
theory	int	/	理论学时	/
practice	int	/	实验学时  	/
major	varchar	/	对应专业	/
description	varchar	/	课程描述	/
goal	varchar	/	课程目标	/
method	varchar	/	教学方式	/
testmethod	varchar	/	考核方式	/


课程要求表：课程id，一级课程要求内容，一级课程要求编号，编号
表名：course_info2_requirement

属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
requirement	varchar	/	要求描述	/
requirementid	varchar	/	要求编号	/
thisid	varchar	是	编号	/


课程要求二级表：课程id，一级课程要求编号，二级课程要求，教学目标，编号
表名：course_info3_detail
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
requirementid	varchar	/	一级要求编号	/
point	varchar	/	二级要求描述	/
goal	varchar	/	目标	/
thisid	varchar	是	编号	/


课程教学内容索引表：课程id，目录章节序号，编号
表名：course_content
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
contentid	varchar	/	目录章节	/
thisid	varchar	是	编号	/

课程教学内容二级表：课程id，目录章节序号，编号，内容，课程目标
表名：course_content2
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
contenid	varchar	/	目录章节	/
thisid	varchar	是	编号	/
content	varchar	/	内容介绍	/
refer	varchar	/	课程目标	/

修课顺序表：课程id，先修课，后修课，编号
表名：before_after
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
thisid	varchar	是	编号	/
before	int	/	先修课	/
after	int	/	后修课	/

参考书表：课程id，作者，书名，版本，出版社，出版时间，编号
表名：refers
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
thisid	varchar	是	编号	/
author	varchar	/	作者	/
bookname	varchar	/	书名	/
version	varchar	/	版本	/
press	varchar	/	出版社	/
presstime	varchar	/	出版时间	/


教学安排表：课程id，单元，学时数，适用年级，编号
表名：schedule
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
thisid	varchar	是	编号	/
module	varchar	/	单元	/
coursetime	int	/	学时	/
applicablelevel	varchar	/	适用年级	/


课程支撑度表：课程id，指标id，指标名字，指标简介，id，支撑程度
表名：course_content
属性	字段类型	是否主键	含义	备注
courseid	varchar	/	课程编号	/
secid	varchar	/	二级指标编号	外键
thisid	varchar	是	编号	/
secname	varchar	/	二级指标名称	/
secdes	varchar	/	二级指标描述	/
supportextent	enum	/	支撑程度	L\M\H


