# 第7章　Pandas进阶与实战
3.3节已简单介绍了Pandas的入门用法。实际上，Pandas的功能非常强大，仅用一节的篇幅是介绍不完的。Pandas的很多功能在金融数据分析中非常方便快捷，如果熟练掌握，则可以大大节省编程量。本章就来介绍Pandas中非常有用的进阶功能，并辅以实际的例子进行讲解。
## 7.1　多重索引
多重索引（MultiIndex）又可以称为“分层索引”​，是Pandas中的一个核心功能。在实际工作中，如果合理应用多重索引，则可以大大简化某些复杂的数据操作，特别是高维数据的操作。
本节就来讲解“多重”和“分层”的真实含义，以及多重索引是如何在复杂的数据分析中发挥作用的。
多重索引在Pandas中也是一种对象，即MultiIndex对象，其与标准的Index对象非常相似，只不过有了“多重”的概念。我们可以将多重索引对象看成是一个由元组（tuple）元素组成的数组，其中，每一个元组对象都是唯一的。MultiIndex既可以由嵌套数组创建（使用MultiIndex.from_arrays）​，也可以由元组组成的数组创建（使用MultiIndex.from_tuples）​，或者指定每个维度的索引值，自动循环生成索引（使用MultiIndex.from_product）​。
下面就来列举一个例子说明生成MultiIndex对象的方法。假设我们想生成一个由股票代码和不同年份组成的索引，股票代码分别是000001、000002、000003，年份分别是2016、2017。
最快的方式是使用from_product方法，示例代码如下：
```Python
import pandas as pd 
numbers = ['000001', '600000', '688001'] 
colors = [2016, 2017] 
mindex=pd.MultiIndex.from_product([numbers, colors],names=['code', 'year'])
```
其中，mindex的值如下所示：
```stylus
MultiIndex(levels=[['000001', '600000', '688001'], [2016, 2017]], 
           codes=[[0, 0, 1, 1, 2, 2], [0, 1, 0, 1, 0, 1]], 
           names=['code', 'year'])
```
MultiIndex最大的好处是其提供了各种便捷的方法，可以方便快速地进行各种数据变换。一个经典的例子是从Wind中导出数据，并将它变换成我们需要的数据格式。
比如，我们有时会碰到类似表7-1的数据。在表7-1中，A和B都包含了2006年、2007年的数据。

表7-1　数据表1

| ID\年份 | 2006 | 2007 |
| :---: | :--: | :--: |
|   A   | 0.1  | 0.2  |
|   B   | 0.3  | 0.4  |

表7-1所示的格式有时候处理起来不是很方便，我们希望将其转换为一种更为统一的格式，如表7-2所示。

表7-2　数据表2

| ID  |  年份  |  值  |
| :-: | :--: | :-: |
|  A  | 2006 | 0.1 |
|  A  | 2007 | 0.2 |
|  B  | 2006 | 0.3 |
|  B  | 2007 | 0.4 |

使用Pandas可以很容易实现这种转换。我们可以为dataframe建立列索引，然后使用stack()方法来实现这个功能。
下面引用一个实例来说明。使用Wind终端下载所有股票对应的机构持股数量，下载的季度数据是按列排列的，如图7-1所示（图7-1的右边还有数据到2016年，但限于篇幅，并没全部显示）​。为了便于处理，需要将图7-1中的数据变换为表7-2所示的格式，并保存为csv文件，以供后续使用。
先导入数据，将第一列作为索引，再更改索引和名称。为了方便处理，我们将年份和季度分开，这里使用双重列索引，分别代表年份和季度。示例代码如下：
```Python
import pandas as pd 
import numpy as np 

year=np.arange(2006,2017,1) 
quarter=np.arange(1,5,1) 

col_index=pd.MultiIndex.from_product([year, quarter], names=['year', 'quarter']) 

df=pd.read_csv('unstack.csv',index_col=[0],header=0) 
df.head() 
df.columns=col_index 
df.index.name='code' 
df.head()
```
![](./image/2026-12-19-21-53-37.png)
图　7-1

导入的df数据部分如图7-2所示。
![](./image/2026-12-19-21-53-51.png)
图　7-2

先进行一次stack()操作，示例代码如下：
```stylus
df_quarter=df.stack() 
df_quarter.head()
```
df_quarter的数据如图7-3所示，可以看到，第一次stack操作将季度由列索引转为了行索引。
![](./image/2026-12-19-21-54-09.png)
图　7-3

再进行一次stack()操作，示例代码如下：
```stylus
s_year=df_quarter.stack() 
s_year.head()
```
s_year的数据如图7-4所示。需要注意的是，此时s_year不再是dataframe类，而是变成了Series类，因为s_year没有column索引了。如果此时引用s.columns，则会报错。
![](./image/2026-12-19-21-54-23.png)
图　7-4
将s_year输出到csv文件，示例代码如下：
```stylus
s_year.to_csv('s_year.csv')
```
csv文件的数据格式如图7-5所示。
![](./image/2026-12-19-21-54-40.png)
图　7-5

我们也可以将年份和季度的位置调换，这样更符合日常使用习惯。但调换之前需要先将s_year转换成dataframe类。示例代码如下：
```stylus
df_year=s_year.to_frame() 
df_year.swaplevel(1,2,axis=0)
```
最后得到的数据如图7-6所示。
![](./image/2026-12-19-21-54-54.png)
图　7-6
## 7.2　数据周期变换
在进行数据分析的时候，我们经常需要选取不同时间周期的数据。比如，假设我们现在有1分钟周期的数据，需要合成15分钟，或者日线数据，那么这种情况可以使用Pandas自带的resample功能进行处理。
在TuShare上可以下载到5分钟数据。下面我们列举个示例，将5分钟数据转化为1小时数据。
首先是获取数据，示例代码如下：
```stylus
df=ts.get_k_data('399300',ktype='5') 
df.head()
```
得到的结果如图7-7所示。
![](./image/2026-12-19-21-55-18.png)
图　7-7
Pandas提供了resample方法，可用于变换时间序列的周期。要想使用resample方法，首先必须要有datetime类型的index。这里date是字符串，我们需要将date转化为datetime类型，而且还要将其设为index，示例代码如下：
```Bash
# 将字符串转化为datetime 
df['date']=pd.to_datetime(df['date']) 
# 设置date为index 
df=df.set_index('date')
```
现在，我们要调用resample方法了。这里是将5分钟数据转为15分钟数据，相当于每三个数据点合并为一个。需要注意的时候，不同的数据，合并的方式是不一样的。比如，对于最高价high，我们要选择三个数据中的最大值作为新的最高价high。对于成交量volume，我们要将三个值加总，作为新的成交量volume。以下是转换代码：
```bash
df_new=pd.DataFrame() 
# 将5分钟转化为15分钟数据，相当于将3个数据点合并为1个数据点 
# 3个数据点中，取最前面的作为open 
df_new['open']=df['open'].resample('15T').first() 
# 3个数据点中，取最大的作为high 
df_new['high']=df['high'].resample('15T').max() 
# 3个数据点中，取最小的作为low 
df_new['low']=df['low'].resample('15T').min() 
# 3个数据点中，取最后的作为close 
df_new['close']=df['close'].resample('15T').last() 
# 3个数据点加总 
df_new['volume']=df['volume'].resample('15T').sum()
```
在我们调用resample方法之后，会出现很多NaN值，如图7-8所示。
![](./image/2026-12-19-21-55-46.png)
图　7-8
原因是resample是对所有的时间段都进行的，包括没有交易的时间段，当然，这个时间段是没有相应的数值的。
所以我们还需要删除NaN值，操作代码如下：
```stylus
df_new=df_new.dropna()
```
这个时候，就完成了时间周期的转换。可通过如下代码得到最终结果：
```SCSS
df_new.head()
```
最终的结果如图7-9所示。
![](./image/2026-12-19-21-56-00.png)
图　7-9