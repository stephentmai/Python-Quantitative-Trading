<<<<<<< HEAD
# 第17章　Python与Excel交互
Microsoft Excel无论是在国内还是在国外，都是非常流行的数据处理工具。在国内，几乎所有的金融机构都会使用Excel来进行数据分析。Excel最大的优点是相对比较简单易用，没有任何编程知识的人也能使用Excel进行简单的数据处理。不过Excel也有其缺点，主要是不适合用于存储大量的数据或者具有复杂关系的数据。另外，虽然Excel有VBA编程系统的支持，但VBA毕竟不是流行的语言，这就限制了其潜力。
本章将讨论如何使用Python与Excel进行交互并加以操作。Python主要具有如下作用。
- 数据处理器：Python可以向Excel提供数据，或者从Excel中读取数据。
- 分析引擎：Python基于自身强大的数据分析能力，完全可以替代VBA。
## 17.1 Excel相关库简介
=======
![[Pasted image 20261015235728.png]]Microsoft Excel无论是在国内还是在国外，都是非常流行的数据处理工具。在国内，几乎所有的金融机构都会使用Excel来进行数据分析。Excel最大的优点是相对比较简单易用，没有任何编程知识的人也能使用Excel进行简单的数据处理。不过Excel也有其缺点，主要是不适合用于存储大量的数据或者具有复杂关系的数据。另外，虽然Excel有VBA编程系统的支持，但VBA毕竟不是流行的语言，这就限制了其潜力。
本章将讨论如何使用Python与Excel进行交互并加以操作。Python主要具有如下作用。
- 数据处理器：Python可以向Excel提供数据，或者从Excel中读取数据。
- 分析引擎：Python基于自身强大的数据分析能力，完全可以替代VBA。
# 17.1 Excel相关库简介
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
Python中用于处理Excel的库共有五个，具体如下。
- OpenPyxl推荐使用的库，可以处理Excel2010版本以上的文件。
- xlsxwrite另一个库，可以处理Excel2010版本以上的文件。
- xlrd读取旧版本的Excel（2003版及之前的版本）​。
- xlwt写较旧版本的Excel（2003版及之前版本）​。
- xlutils基于xlrd和xlwt的库，集成了部分相关函数。
为了统一标准，笔者建议，尽量使用OpenPyxl和Excel 2010以上的版本来进行数据处理的工作。...
<<<<<<< HEAD
## 17.2　OpenPyxl基础
### 17.2.1　OpenPyxl入门操作
=======
# 17.2　OpenPyxl基础
## 17.2.1　OpenPyxl入门操作
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
在量化投资中，对于Excel，大多数的使用场景是生成和制作报表。制作报表就需要生成Excel文件，并写入数据。这里首先介绍如何在Excel中写入数据。下面是一个简单的示例：
```python
#导入Workbook类 
from openpyxl import Workbook 
# 创建一个工作簿对象 
wb = Workbook() 
# 获取活跃工作表 
ws = wb.active 
# 对单元格直接赋值 
ws['A1'] = 1 
# 添加一行新的数据 
ws.append([2, 3, 4]) 
# 字符串格式 
ws['A4'] = 'hello' 
# 日期格式 
import datetime 
ws['A3'] = datetime.datetime.now() 
# 保存文件 
wb.save("sample.xlsx")
```
首先导入Workbook类，创建一个Workbook对象wb。这个对象对应了Excel工作簿的概念，相当于整个Excel文件。然后获取工作簿的活跃工作表对象ws，ws对应了打开Excel时默认显示的工作表（Excel可以同时有多个工作表）​，然后就可以使用ws修改表的数据了。修改数据既可以直接指定单元格的位置，也可以使用append方法直接添加一行，具体请参考上面的示例代码。代码运行之后，生成一个sample.xlsx文件，文件显示如图17-1所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-36-15.png)
=======
![[Pasted image 20261015231253.png]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-1
下面再详细介绍一下OpenPyxl的各个功能。
创建新的工作表，代码如下：
```python
#导入Workbook类 
from openpyxl import Workbook 
# 创建一个工作簿对象 
wb = Workbook() 
# 创建名称为Mysheet1的工作表，默认放在最后 
ws1 = wb.create_sheet("Mysheet1") 
# 创建名称为Mysheet2的工作表，默认放在最前面 
ws2 = wb.create_sheet("Mysheet2", 0) 
# 保存文件 
wb.save("new_sheet.xlsx")
```
上述代码的运行效果如图17-2所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-36-32.png)
=======
![[Pasted image 20261015231403.png]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-2
可以看到，除了默认产生的Sheet表之外，还新添加了两个工作表。如果没有指定名称，那么表的名称默认为Sheet1、Sheet2……这一点与在Excel里面添加新表是一致的。同时，也可以随时更改表的名称，代码如下：
```python
ws.title = "New Title"
```
我们可以通过工作表的名称来获取这个工作表对象，从而对其进行操作，代码如下：
```python
ws3 = wb["New Title"]
```
查看工作簿所有工作表的名称，代码如下：
```python
# 第一种方法，直接打印所有工作表名称 
print(wb.sheetnames) 
#第二种方法，对工作表进行循环读取 
for sheet in wb: print(sheet.title)
```
当我们有了一个工作表对象ws的时候，就可以对其中的单元格对象进行操作了。需要注意的是，当生成一个新的工作表的时候，内存里面默认是没有单元格对象的。只有当你访问某个单元格对象的时候，才会在内存中生成。
这行代码会在内存中生成一个100×100的单元格对象，即使是没有对其进行赋值操作：
```python
for i in range(1,101): 
    for j in range(1,101): 
        ws.cell(row=i, column=j)
```
这行代码会在内存中生成一个A4的单元格对象：
```python
c = ws['A4']
```
在获取了一个cell对象之后，就可以对其进行赋值操作了，代码如下：
```python
c.value = 'hello, world'
```
单元格对象都有相应的数据格式，比如为变量赋值日期格式，格式就是'yyyy-mm-dd h:mm:ss'：
```python
import datetime 
ws['A1'] = datetime.datetime(2010, 7, 21) 
ws['A1'].number_format
```
输出结果如下：
```python
'yyyy-mm-dd h:mm:ss'
```
有时候需要显示百分比，而不是绝对数值，代码如下：
```python
ws['C1'] = 0.1 
ws['C2'] = 0.1 
ws['C2'].number_format='0%' 
wb.save('format.xlsx')
```
显示结果如图17-3所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-36-48.png)
=======
![[Pasted image 20261015232433.png]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-3
我们也可以为单元格赋值公式，功能与Excel里面的公式一样，代码如下：
```stylus
from openpyxl import Workbook 
wb = Workbook() 
ws["A1"]=1 
ws["B1"]=1 
ws["C1"] = "=SUM(A1, B1)" 
wb.save("formula.xlsx")
```
生成的Excel如图17-4所示。
有时候为了排版，需要对单元格进行合并，代码如下：
```python
from openpyxl.workbook import Workbook 
wb = Workbook() 
ws = wb.active 
ws['A1']='merged cells' 
ws.merge_cells('A1:C1') 
wb.save('merge.xlsx')
```
这段代码合并了A1:C1，效果如图17-5所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-37-00.png)
图　17-4
![](./image/2026-12-20-22-37-12.png)
图　17-5
### 17.2.2　Pandas与Excel
=======
![[Pasted image 20261015233705.png]]
图　17-4
![[Pasted image 20261015233722.png]]
图　17-5
## 17.2.2　Pandas与Excel
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
创建两个DataFrame，并将其写在不同的工作表上，代码如下：
```python
import pandas as pd 
writer = pd.ExcelWriter('pandas_excel.xlsx') 
data={'A':['x','y','z'],'B':[1000,2000,3000],'C':[10,20,30]} df1=pd.DataFrame(data,index=['a','b','c']) dates=pd.date_range('20160101',periods=8) df2=pd.DataFrame(np.random.randn(8,4),index=dates,columns=list('ABCD')) df1.to_excel(writer,'Sheet1') df2.to_excel(writer,'Sheet2') 
writer.save()
```
Excel的结果分别如图17-6和图17-7所示。第一张工作表为图17-6；第二张工作表为图17-7。
<<<<<<< HEAD
![](./image/2026-12-20-22-37-29.png)
图　17-6
![](./image/2026-12-20-22-37-40.png)
=======
![[Pasted image 20261015233918.png]]
图　17-6
![[Pasted image 20261015234001.png|538]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-7
当然，我们也可以将df1和df2写在同一个工作表中，代码如下：
```python
df1.to_excel(writer, sheet_name='Sheet3') # 默认的起始位置是A1 
df2.to_excel(writer, sheet_name='Sheet3', startrow=2, startcol=5) # 定义起始行为2， 起始列为5 
writer.save()
```
df1与df2写在同一个工作表中的结果如图17-8所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-42-25.png)
图　17-8
### 17.2.3　在Excel中绘图
=======
![[Pasted image 20261015234059.png]]
图　17-8
## 17.2.3　在Excel中绘图
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
虽然Python有matplotlib库能够绘图，但在制作报表的时候，往往需要使用Excel自身的绘图引擎，这样既可以保持一致性，也方便在Excel中直接进行修改。下面通过几个示例来简单介绍一下，如何使用Excel自身的引擎来绘图。
先看一个简单的例子，代码具体如下：
```python
from openpyxl import Workbook 
wb = Workbook() 
ws = wb.active 
# 生成数据点 
for i in range(10): 
    ws.append([i]) 
from openpyxl.chart import BarChart, Reference, Series 
# 定义图表引用的数据范围 
values = Reference(ws, min_col=1, min_row=1, max_col=1, max_row=10) 
# 生成一个图表，这里使用的是BarChart函数 
chart = BarChart() 
# 将数据添加到图表中 
chart.add_data(values) 
# 将图表添加到工作表中，位置是B2，这里的位置指的是图表的左上角 
ws.add_chart(chart, "C2") 
# 保存图表 
wb.save("SampleChart.xlsx")
```
生成的Excel如图17-9所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-42-44.png)
=======
![[Pasted image 20261015234234.png]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-9
从这段代码中，我们可以看到，一张图是由一列或者多列数据点组成的。这些数据点是通过单元格的引用（Reference）来表示的。图的位置是C2，意思就是图的左上角与C2单元格的左上角重合。图的默认大小是15×7.5cm。当然，图实际显示的大小会根据显示屏和操作系统的区别而有差别。
下面我们再来看一个折线图的例子，代码如下：
```python
from datetime import date 
from openpyxl import Workbook 
# 导入绘图相关的模块 
from openpyxl.chart import ( LineChart, Reference, ) 
# 导入DateAxis, 用于生成日期坐标 
from openpyxl.chart.axis import DateAxis 
# 生成工作薄 
wb = Workbook() 
# 选定活跃工作表 
ws = wb.active 
# 生成数据 
rows = [ ['Date', 'Data1', 'Data2', 'Data3'], [date(2017,9, 1), 10, 30, 25], [date(2017,9, 2), 30, 20, 35], [date(2017,9, 3), 50, 35, 45], [date(2017,9, 4), 35, 25, 35], [date(2017,9, 5), 25, 35, 30], [date(2017,9, 6), 20, 45, 35], ] 
# 将数据写入工作表 
for row in rows: ws.append(row)
# 生成第一张表 
c1 = LineChart() 
# 设定表的名称为"折线图（一）" 
c1.title = u"折线图（一）" 
#c1.style = 1 
# 设置x,y轴标题 
c1.y_axis.title = u'价格' 
c1.x_axis.title = u'类别' 
# 设置数据 
data = Reference(ws, min_col=2, min_row=1, max_col=4, max_row=7) 
# 向图中添加数据 
c1.add_data(data, titles_from_data=True) 
# 改变折线的样式, s1代表第一列数据 
s1 = c1.series[0] 
# 将s1的形状改为三角形 
s1.marker.symbol = "triangle" 
# 将s1数据点的填充色改为红色 
s1.marker.graphicalProperties.solidFill = "FF0000" # Marker filling 
# 将s1数据点的边框颜色改为红色 
s1.marker.graphicalProperties.line.solidFill = "FF0000" # Marker outline 
# 点与点之间不用折线连接（默认是使用折线连接） 
s1.graphicalProperties.line.noFill = True 
# 改变第二列数据s2的样式 
s2 = c1.series[1] 
# 颜色填充为浅绿色 
s2.graphicalProperties.line.solidFill = "00AAAA" 
# 线型为点线 
s2.graphicalProperties.line.dashStyle = "sysDot" 
# 更改折线的宽度（由于这里是点线，所以实际更改的是点的直径） 
s2.graphicalProperties.line.width = 100000 
# 更改第三列数据的样式 
s3 = c1.series[2] 
# 平滑折线 
s3.smooth = True # Make the line smooth 
# 生成图形c1 
ws.add_chart(c1, "A10") 
# 生成图形c2, 此图形以日期为横坐标 
c2 = LineChart() 
# 更改图的标题 
c2.title = u"折线图（二）" 
# 为y轴命名 
c2.y_axis.title = "价格" 
#c2.y_axis.crossAx = 500 
#c2.x_axis = DateAxis(crossAx=100) 
# 为x轴命名 
c2.x_axis.title = "日期" 
# 设定x轴的显示格式 
c2.x_axis.number_format = 'yy-mm-dd' 
# 设定主时间间隔 
c2.x_axis.majorTimeUnit = "days" 
# 添加数据 
c2.add_data(data, titles_from_data=True) 
# 获取日期数据 
dates = Reference(ws, min_col=1, min_row=2, max_row=7) 
# 设定x轴类别（日期形式） 
c2.set_categories(dates) 
# 在A26中绘制图形 
ws.add_chart(c2, "A26") 
# 保存文件 
wb.save("LineChart.xlsx")
```
在Excel中生成的数据如图17-10所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-43-06.png)
图　17-10
生成的第一张图如图17-11所示。对于第一张图，我们改变了三列数据的线型和颜色。
![](./image/2026-12-20-22-43-21.png)
图　17-11
生成的第二张图如图17-12所示。在这张图中，我们没有对线型做任何改动，只是更改了横坐标为日期格式，引用了第一列的日期数据。
![](./image/2026-12-20-22-43-37.png)
=======
![[Pasted image 20261015235630.png]]
图　17-10
生成的第一张图如图17-11所示。对于第一张图，我们改变了三列数据的线型和颜色。
![[Pasted image 20261015235656.png]]
图　17-11
生成的第二张图如图17-12所示。在这张图中，我们没有对线型做任何改动，只是更改了横坐标为日期格式，引用了第一列的日期数据。
![[Pasted image 20261015235728.png]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-12
我们再来举例说明如何绘制各种柱状图。柱状图也是一种非常常见的图形，代码如下。
```python
from openpyxl import Workbook 
from openpyxl.chart import BarChart, Series, Reference 
wb = Workbook(write_only=True) 
ws = wb.create_sheet() 
# 生成数据 
rows = [ 
        ('类别', '数据1', '数据2'), 
        ('A', 10, 30), 
        ('B', 40, 60), 
        ('C', 50, 70), 
        ('D', 20, 10), 
        ('E', 10, 40) ] 
# 向文件中写入数据 
for row in rows: ws.append(row) 
# 第一个柱状图 
# 创建一个BarChart对象 
chart1 = BarChart() 
# 垂直的柱状图 
chart1.type = "col" 
# 样式 
chart1.style = 10 
# 标题 
chart1.title = u"垂直柱状图" 
# y轴标题 
chart1.y_axis.title = u'数量' 
# x轴标题 
chart1.x_axis.title = u'类别' 
# 数据 
data = Reference(ws, min_col=2, min_row=1, max_row=7, max_col=3) 
# 类别 
cats = Reference(ws, min_col=1, min_row=2, max_row=7) chart1.add_data(data, titles_from_data=True) 
#设置类别 
chart1.set_categories(cats) 
# 生成图形 
ws.add_chart(chart1, "A10") 
from copy import deepcopy 
# 复制chart1为chart2 
chart2 = deepcopy(chart1) 
#更改样式 
chart2.style = 11 
# 更改为水平柱状图 
chart2.type = "bar" 
chart2.title = u"水平柱状图" 
ws.add_chart(chart2, "I10") 
# 复制chart1为chart3 
chart3 = deepcopy(chart1) 
chart3.type = "col" 
chart3.style = 12 
# 设置为层叠形式 
chart3.grouping = "stacked" 
# 设置层叠的x位置完全重合 
chart3.overlap = 100 
chart3.title = u'层叠柱状图' 
ws.add_chart(chart3, "A27") 
# 复制chart1到chart4 
chart4 = deepcopy(chart1) 
# 设置为水平柱状图 
chart4.type = "bar" 
chart4.style = 13 
# 设置为百分比层叠 
chart4.grouping = "percentStacked" 
# 设置层叠的x位置完全重合 
chart4.overlap = 100 
chart4.title = u'百分比层叠柱状图' 
ws.add_chart(chart4, "I27") 
wb.save("BarChart.xlsx")
```
上面的代码中，我们使用生成的数据，绘制了四个柱状图。
生成柱状图对象的时候，默认是垂直柱状图，当然，我们也可以使用chart1.type="col"显示地进行定义。chart1的效果如图17-13所示。
<<<<<<< HEAD
![](./image/2026-12-20-22-43-55.png)
图　17-13
我们也可以使用chart2.type="bar"将柱状图转换为水平形式，chart2的效果图如图17-14所示。
![](./image/2026-12-20-22-44-06.png)
图　17-14
也可以改成层叠形式，chart3的效果图如图17-15所示。
![](./image/2026-12-20-22-44-20.png)
图　17-15
chart4也是水平柱状图，层叠形式的，不过是百分比层叠，具体效果如图17-16所示。
![](./image/2026-12-20-22-45-06.png)
=======
![[Pasted image 20261016000219.png]]
图　17-13
我们也可以使用chart2.type="bar"将柱状图转换为水平形式，chart2的效果图如图17-14所示。
![[Pasted image 20261016000243.png]]
图　17-14
也可以改成层叠形式，chart3的效果图如图17-15所示。
![[Pasted image 20261016000304.png]]
图　17-15
chart4也是水平柱状图，层叠形式的，不过是百分比层叠，具体效果如图17-16所示。
![[Pasted image 20261016000323.png]]
>>>>>>> 2eac6aacf97c62d1854f0fac86144d6c63fc1a74
图　17-16