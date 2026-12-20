# 第12章　CTA策略
CTA全称是Commodity Trading Advisor，即“商品交易顾问”​，是由NFA（美国全国期货协会）认定的，在CFTC（商品期货交易委员会）注册，并接受监管的投资顾问。CTA一般是指通过为客户提供期权、期货方面的交易建议，或者直接通过受管理的期货账户参与实际交易，来获得收益的机构或个人。
以上的定义只是原始的意思，随着市场的发展，市场对CTA策略的理解普遍发生了改变，它已不再只是商品期货了。实际上，目前国内的CTA策略大都是基于量价的趋势跟踪策略。无论是商品期货、金融期货，还是股票、外汇，只要是有历史公开量价的二级市场，都可以成为CTA策略运作的市场。国内市场中，期货是T+0，股票是T+1，且期货可以做多做空，所以期货的研究空间要大很多。国内成熟的第三方自动化交易软件，基本上都是从期货入手的。所以本章就以期货作为研究对象，介绍基本的CTA策略研究思路和方法。
## 12.1　趋势跟踪策略理论基础
但凡接触过投资的，大概都听过“趋势跟踪”的概念。著名经济学家大卫·李嘉图曾将“趋势跟踪”策略表述为“截断亏损，让利润奔跑”​。
“趋势跟踪”策略，通俗地讲，就是涨了的股票，会涨得更高；跌了的股票，会跌得更低。只要我们顺着大势做，就能赚钱。
很多人将“趋势跟踪”奉为圭臬，坚定不移。也有人将其当作“金融巫术”​，认为该策略不值一提。
那么“趋势跟踪”是否真的有效？很多信徒内心也不免打鼓。这种怀疑，就像肉中刺，平时隐隐作痛，令人不得安稳。假若不幸，连续亏损，则是“发炎肿胀”​，让人难受得开始怀疑人生。
“趋势跟踪”不是魔法，不可能让你天天赚钱，甚至都不一定能年年赚钱。但既然该策略能广为流传，那一定是有其道理的。
为了“讲清道理”​，各种机构的学者没少花时间和精力来研究该策略。2012年，Tobias J.Moskowitz等人发表的文章《Time series momentum》​，使用了最基本的“趋势跟踪”策略—买入最近上涨的资产，卖空最近下跌的资产。此策略自1985年以来，在几乎所有的股票指数期货、债券期货、商品期货以及远期货币上，平均来看，都是盈利的[^1]。
当然，30年的数据不算太长，为了能有更强的说服力，美国著名的对冲基金AQR，发表了报告《A Century of Evidence on Trend-Following Investing》​（​《趋势投资策略：一个世纪的证据》​）​，报告中列举了100年的数据，证明了“趋势跟踪”策略是有效的，不仅长期来看取得了正收益，而且与各传统大类资产相关性很低，是一种非常好的分散风险的投资方法。
既然上文已从实证的角度说明了“趋势跟踪”策略的有效性，那么此类策略的现实逻辑基础究竟是什么呢？为了回答这个问题，我们可以反过来思考：​“趋势跟踪”策略无效的理论基础是什么？就是赫赫有名的“弱有效市场假说”​。此假说指出，证券的历史价格已经反映了全部的市场信息。历史价格是公开的，所有投资者都可以基于此做出理性的判断，从而形成当前的有效价格。换句话说，当前资产是被完美定价的。
此假说明显不符合事实，投资界的“非理性狂热”和“羊群效应”是明显存在的。也正是这种“非理性”的部分，常常使得证券价格偏离了“实际价值”​，也就是被错误定价。由于“非理性”的长期存在，​“趋势跟踪”策略也能长期有效。
著名的《黑天鹅》作者，纳西姆·塔勒布其实也是类似策略的践行者。不过他实现的方式不一样，他的交易策略是买入那些远离实际价格的期权，平时亏小钱，希望在大波动来临的时候，一把挣足。实际情况就是，他开办的公司在最初几年，表现平平，略有亏损，结果在“911事件”的时候，大发横财。这也符合了他的理念，​“极端行情比我们想象的要多而且极端”​。正是这一认知误差，使得市场长期低估了“大趋势”出现的可能性。这也是“趋势跟踪”策略长期有效的根本原因。


[^1]: 此处参考《Moskowitz, Ooi, and Pedersen》​，2012。
## 12.2　技术指标
国内的量化CTA大部分使用的都是技术指标构建策略。所谓技术指标，就是价格、成交量、持仓量的数学组合。大体上，技术指标可分为三种类型，具体说明如下。
（1）趋势型
顾名思义，趋势型指标可用于描述并捕捉趋势行情，适合趋势跟踪策略，比如，MACD、SAR等。（2）超买超卖型（也可以称作“反转型”​）
股市价格的涨跌中，也会有反复和振荡，比如，KDJ、RSI等。超买超卖型与趋势型刚好相反，此类指标可用于描述并捕捉趋势行情的终结，即反转状态，目标是为了识别震荡和短期的头部底部。（3）能量型
能量型的指标是指从成交量的角度考察价格变动的力量，常用于辅助判断信号的强度，比如VOL、OBV等。
## 12.3　主力合约的换月问题
期货合约是会到期的。若要进行较长历史的回测，使用的数据则是由多个合约拼接而成的，也就是所谓的主力连续合约。使用这种主力连续合约，往往会存在一个问题，就是换月时会产生“假跳空”的问题。由于不同合约经常会存在一个较大的价差，因此表现在连续合约上，就会产生一个大的跳空，这个跳空就是“假跳空”​。这种“假跳空”​，最大的影响就是技术指标的计算会失真。比如，实际行情明明没有突破，但由于存在“假跳空”的问题，从而出现了突破。举个例子，比如某期货品种，假设换月前两天的收盘价依次为1020、1000，换月后的价格为1200、1220。那么由于跳空的问题，就好像价格突然上涨了200一样，从而就出现了“假突破”问题，如果不进行复权处理，那么很可能会产生多头信号，然则这个信号其实是错误的。
在进行回测的时候，我们需要处理“假跳空”的问题。为了避免“假跳空”问题带来的误差，一般会采用如下三种方法。
- 使用期货的合成指数来进行回测。
- 对跳空进行复权处理。
- 不使用主力合约，而是使用单独月份的合约来进行分析。
这三种方法的实现成本依次递增，准确性也依次增强。在实际应用中，需要针对自己的具体需求来选择。下面针对这三种方法做一个详细介绍。
**1.使用合成指数进行回测**
合成指数，是指对某个品种各个月份的价格，分配权重，计算出一个综合性指数，用于代表该品种的整体走势。计算指数的时候，算法一般都会保证其连续性，不会出现“假跳空”的问题。市面上很多第三方平台都会提供期货的合成指数。这样就可以直接使用指数进行回测，回测结果也就不会受到“假跳空”问题的影响。但这种方法也存在缺点：一是指数不是真实的价格数据，多少会存在一些误差；二是指数的计算公式往往不是透明的，而且各个平台很可能又是不一样的。使用“黑盒”的指数，总是感觉会有些不踏实，这种方法比较适合进行初步的测试。初步回测通过之后，就可以考虑使用更精确的方法来回测了。
**2.对主力连续合约进行复权处理，抹平跳空**
复权算法共有好几种，一般包含两个维度。首先，复权可以分为加减复权和乘除复权；其次，可以分为前复权和后复权。这样两两组合，其实就有四种算法了。
为了更清楚地解释复权的概念，这里使用本节开始的例子来进行说明。假设有四天的数据，换月前两天的收盘价依次为1020、1000，换月后的价格为1200、1250，这样在换月时候就会有200的“假跳空”价差了。
先解释加减复权和乘除复权。所谓加减复权是指对跳空产生的价差进行加减平移。比如说，我们将换月后两天的数据，也就是1200和1250，都减去200，得到1000和1050。处理后的数据序列就是：1020、1000，1000、1050。加减复权的好处是，直观易理解，价格序列比较“整洁”​，不会出现小数点。缺点是收益率会出现偏差，比如处理之前的1200到1250，涨幅是（1250-1200）/1200=0.042，处理之后涨幅是（1050-1000）/1000=0.05。为了保证收益率不出现偏差，就需要使用乘除复权了。顾名思义，乘除复权是指在价格的基础上乘上一个因子。比如这里，换月前后，1000跳空到1200，相当于是白白乘了1.2倍。为了复权，就需要将换月后的数据除以1.2。这样得到的数据序列就是1020和1000，1200/1.2=1000，1250/1.2=1041.66。这样就保证了每天收益率不会因为复权而产生偏差，缺点是复权之后的数据就没有那么“整洁”了，出现了小数点。在各大股票软件中，一般使用乘除复权。但其实这两种方法都有自己的用武之地。比如，在高频策略的研究中，由于价差变化非常小，因此加减复权带来的收益率偏差也很小，可以忽略不计，这个时候就可以使用加减复权，来保证数据的整洁性。
**3.不使用主力连续合约，使用单独的实际合约进行回测**
这种方法的缺点是，由于大部分指标都需要针对一段时间内的历史数据进行计算，因此这段时间内，是不会有交易信号的，相当于损失了这段时间内的历史数据，所以这种方法比较适合于小周期策略的回测（比如15分钟策略）​，因为小周期策略损失的数据会很少，一般就是两三天，影响并不大。
## 12.4　用Python实现复权
12.3节中介绍了处理合约换月的几种方法，本节就来介绍如何编写程序完成复权操作。复权方法共有两种：加减复权和乘除复权。下面将讲解这两种复权方法的实现。
### 12.4.1　加减复权
假设每次换月的时候，换月前的收盘价和换月后的开盘价就是换月导致的“伪跳空”价差。这个假设并不完全准确，但是这样假设比较简便，容易处理。这样我们就可以得到相应的算法了，具体步骤如下。
    1）初始化复权因子为0。
    2）每次换月后，将“伪跳空”累加到复权因子上，算出所有的复权因子。
    3）统一将所有的价格都减去复权因子。
在Pandas里面，我们可以很方便地用向量化还有对应的函数来实现这个功能，甚至不需要编写循环语句就可以完成。以下是完成加减复权的函数，具体代码如下：
```Python
def adjust_price_sum(df): 
    """加减复权 
参数: 
        df: 原始的OHLC数据，列名依次为：date, trade_hiscode, open, high, low, close。 其中，trade_hiscode代表了合约的代码，因为存在换月的问题，因此这个代码是会变动的 

返回值: 
        df：进行复权处理后的数据,OHLC所有的价格数据都要进行复权，并返回对应的复权因子adj_factor 
    """ 
    # 生成前一天的收盘价，以便于向量化计算复权价格 
    df['close_pre']=df.close.shift(1) 
    # 判断是否换月 
    df['roll_over']=(df.trade_hiscode!=df.trade_hiscode.shift(1)) & (~df.trade_ hiscode.shift(1).isnull()) 
    # 初始化复权因子 
    df['adj_factor']=0 
    # 计算因换月问题导致的复权因子变化 
    df.loc[df.roll_over,'adj_factor']=df.loc[df.roll_over,'close_pre']-df.loc[df. roll_over,'open'] 
    # 累积所有复权因子的变化，得到最终的复权因子 
    df['adj_factor_cum']=df.adj_factor.cumsum() 
    # 对OHLC的四个数据都进行复权 
    df['open']=df.open + df.adj_factor_cum 
    df['high']=df.high + df.adj_factor_cum 
    df['low']=df.low + df.adj_factor_cum 
    df['close']=df.close + df.adj_factor_cum 
    # 删除中间数据 
    del df['close_pre'] 
    del df['roll_over'] 
    del df['adj_factor'] 
    del df['adj_factor_cum'] 
    df=df.dropna() 
    return df
```
在以上函数中，我们使用了Pandas的shift函数完成了今日和昨日的比较和运算，使用cumsum()函数完成了复权因子的累加。
### 12.4.2　乘除复权
乘除复权和加减复权在总体逻辑上是一致的，但是在算法的具体细节上却有所不同。乘除复权的具体算法步骤如下。
     1）初始化复权因子为1。
     2）每次换月后，将“伪跳空”累乘到复权因子上，算出所有的复权因子。
     3）统一将所有的价格都乘以复权因子。
     乘除复权对应的函数代码具体如下：
```python
def adjust_price_prod(df): 
    """乘除复权 
参数: 
        df:原始的OHLC数据，列名依次为：date, trade_hiscode, open, high, low, close。 其中，trade_hiscode代表了合约的代码，因为存在换月问题，因此这个代码是会变动的 
返回值: 
        df：进行复权处理后的数据, OHLC所有的价格数据都要进行复权 
    """ 
    # 生成前一天的收盘价，以便于向量化计算复权价格 
    df['close_pre']=df.close.shift(1) 
    # 判断是否换月 
    df['roll_over']=(df.trade_hiscode!=df.trade_hiscode.shift(1)) & (~df.trade_ hiscode.shift(1).isnull()) 
    # 初始化复权因子 
    df['adj_factor']=1 
    # 计算因换月问题导致的复权因子变化 
    df.loc[df.roll_over,'adj_factor']=df.loc[df.roll_over,'close_pre']/df.loc [df.roll_over,'open'] 
    # 累积所有复权因子的变化，得到最终的复权因子 
    df['adj_factor_cum']=df.adj_factor.cumprod() 
    # 对OHLC的四个数据都进行复权 
    df['open']=round(df.open*df.adj_factor_cum,2) 
    df['high']=round(df.high*df.adj_factor_cum,2) 
    df['low']=round(df.low*df.adj_factor_cum,2) 
    df['close']=round(df.close*df.adj_factor_cum,2) 
    # 删除中间数据 
    del df['close_pre'] 
    del df['roll_over'] 
    del df['adj_factor'] 
    del df['adj_factor_cum'] 
    df=df.dropna() 
    return df
```
处理好合约数据之后，我们就可以开始着手构建交易策略了。在“趋势跟踪”系统中，技术指标是必不可少的。好消息是，技术指标的计算不需要重新造轮子，因为已经有很成熟的库可供我们使用了，比如ta-lib。ta-lib本身是基于C语言的技术指标库，现在也提供开源的经Python包装后的库，那也是比较好用的。
技术指标是技术分析流派的核心组成部件，所以花费较大的篇幅来介绍ta-lib将是很值得的。
## 12.5　安装ta-lib
Anaconda预装是没有ta-lib的，我们需要手动进行安装。这里使用conda来安装，ta-lib无法直接安装，需要借助quantopian来实现。
在文件夹Anaconda\Scripts\下面有一个conda.exe文件。我们在这个文件夹下面打开命令行界面，打开方式是在文件夹中按ctrl+shift+鼠标右键，选择“打开命令行窗口”​。
运行以下命令：
```bash
.\conda install -c quantopian ta-lib=0.4.9
```
运行之后，显示结果如图12-1所示。然后输入y，并回车。
![](./image/2026-12-20-20-58-42.png)
图　12-1
安装完成之后，运行以下测试代码：
```python
import talib 
import numpy 
close = numpy.random.random(100) 
output = talib.SMA(close)
```
运行没有问题，说明安装成功了。
## 12.6　ta-lib的指标和函数介绍
本节将会详细介绍ta-lib的用法和指标函数。
ta-lib本身是由C语言完成的，但ta-lib自己的官网文档却很少，反倒是Python封装项目文档比较详细，这也是我们主要的参考资料。不过，该文档是英文的，下面的指标名称主要以英文为主，同时也带有中文翻译。
ta-lib的函数主要分为10组，具体如下。
- Overlap Studies（可叠加指标）
- Momentum Indicators（动量指标）
- Volume Indicators（成交量指标）
- Volatility Indicators（波动率指标）
- Price Transform（价格变换）
- Cycle Indicators（周期指标）
- Pattern Recognition（模式识别）
- Statistic Functions（统计函数）
- Math Transform（数学变换）
- Math Operators（数学运算符）
Python版中ta-lib的使用语法是比较简单的，有两种方式来计算指标值。函数式API（Function API）和抽象API（Abastract API）​。函数式API提供了一种轻量级的调用方式。
函数式API主要输入的是四个同样长度的ndarray，分别是open、high、low和close。比如，我们首先可以通过如下命令生成一个close：
```Python
import numpy 
import talib 
close = numpy.random.random(100)
```
然后，调用talib.SMA计算简单的移动平均，代码如下：
```Python
output = talib.SMA(close)
```
有时候也可以指定不同的均线计算方式，比如计算布林线，命令如下：
```Python
from talib import MA_Type 
upper, middle, lower = talib.BBANDS(close, matype=MA_Type.T3)
```
下面使用参数matype来指定使用三重指数平滑均线计算布林线。

同时，也可以使用参数timeperiods=5来指定计算周期，示例代码如下：
```Python
output = talib.MOM(close, timeperiod=5)
```
在调用形态识别函数的时候，需要输入open、high、low、close四组数据，示例代码如下：
```Python
output=CDL2CROWS(open, high, low, close)
```
还有一种是抽象式API，笔者也尝试过，但感觉不太习惯，就放弃使用了，笔者一直坚持使用函数式API，因为该方式更清晰易懂。
ta-lib总共包含了7组指标。下面将对比较重要的指标做一个简单的介绍。当然，限于篇幅，无法全部解释，读者可以自行查阅。
## 12.7　可叠加指标
可叠加指标的名称比较奇怪，笔者估计其所表达的意思是，指标计算出来之后，是可以叠加在K线图上观察的，因此称为overlap，这里将其翻译为“可叠加指标”​（Overlap Studies）​，比较能反映原意。Overlap指标包含如下指标，其中有很多指标是大家耳熟能详的，比如，Bollinger Bands（布林线）​、EMA（指数移动均线）等。
- BBANDS　Bollinger Bands（布林线）
- DEMA　Double Exponential Moving Average（双指数移动均线）
- EMA　Exponential Moving Average（指数移动均线）
- HT_TRENDLINE　Hilbert Transform-Instantaneous Trendline（希尔伯特变换瞬时趋势）
- KAMA　Kaufman Adaptive Moving Average（考夫曼自适应移动均线）
- MA　Moving average（均线）
- MAMA　MESA Adaptive Moving Average（自适应移动平均线）
- MAVP　Moving average with variable period（变周期移动平均线）
- MIDPOINT　MidPoint over period（周期中点）
- MIDPRICE　Midpoint Price over period（价格周期中点）
- SAR　Parabolic SAR（抛物线转向指标）
- SAREXT　Parabolic SAR-Extended（抛物线转向指标—衍生）
- SMA　Simple Moving Average（简单移动平均线）
- T3　Triple Exponential Moving Average（T3）​（三重指数均线）
- TEMA　Triple Exponential Moving Average（三重指数均线）
- TRIMA　Triangular Moving Average（三角移动平均线）
- WMA　Weighted Moving Average（移动加权均线）
### 12.7.1　MA、EMA
Moving Average称为均线，是最常见的指标，没有之一。均线的计算原理很简单，就是计算从当日到前N天的平均值，是一种有效的平滑手段。
假设我们有某只股票最近100天的收盘价，现在要计算这只股票20天的移动平均线。MA这条移动平均线上共有81个点，因为从第20天开始才能计算20天均值。我们能获得的，是包括今天在内的总共81天的20天均值。
在ta-lib中，这种均线称为simple moving average（SMA）​，即简单移动平均线。意思就是计算最简单的平均值。
除了SMA之外，还有EMA，即指数移动平均线。在之前的中心趋势度量中，我们已经介绍了EMA的计算公式，这里再做一次简单介绍。
EMA是利用加权平均的思想，给较近的收盘价以较高的权重，EMA的计算是一个递归的公式：
$EMA_{today}=a*CLOSE_{today}+(1-a)EMA_{yesterday}$
其中，a为平滑指数，一般取作2/(N+1)。
将这个公式展开之后，我们可以发现，过去的收盘价会随着时间的推移，其权重呈指数级减少。越靠近现在，其权重越大，这样就可以凸显近期收盘价的重要性。
利用EMA，我们可以计算MACD指标。
MACD全称为Moving Average Convergence Divergence，即指数平滑异动均线。MACD是《系统与预测》​（System and Forecasts）的出版人杰拉尔德·阿佩尔发明的。
MACD由三根线组成，分别是DIFF线、DEA线和MACD线。其包含三个参数SHORT、LONG、M，分别代表不同天数的EMA，具体计算方法分为如下四步（假设使用标准的12天、26天和9天）​。
1）计算两根EMA线，分别是EMA（12）和EMA（26）​。
2）计算离差值，算式如下：
$DIF=EMA(12)-EMA(26)$
3）计算DIF的9日EMA，即DEA，算式如下：
$DEA=EMA(DIF,9)$
4）计算MACD柱状图，算式如下：
$MACD=(DIF-DEA)\times 2$
MACD的应用因人而异，没有一定之规。不过，一般来说有几个常见的应用，具体如下。
- MACD>0，即柱状图为红的时候，代表涨势；MACD<0，即柱状图为绿的时候，代表跌势。
- DIF上穿DEA，代表向上突破，是买入信号；DIF下穿DEA，代表向下突破，是卖出信号。
- 当MACD过高的时候，也就是柱状图是红色且很长的时候，代表可能涨太多了，也就是超买，这个时候可能需要卖出。当MAC过低的时候，也就是柱状图是绿色且很长的时候，代表可能跌太多了，也就是超卖，这个时候可能需要买入。
- 股价的高点比前一次的高点高，而MACD的高点却比前一次的高点低时，称为牛背离；牛背离时，暗示股份很快就会反转下跌。股价的低点比前一次的低点低，而MACD指标的低点比前一次的低点高时，称为熊背离；熊背离，暗示股价很快就会上涨。
可以看到，MACD的计算还是略有些复杂的，如果直接引用ta-lib进行计算则会容易很多。
除了MA、EMA、MACD这些常见的指标之外，还会有其他比较奇怪的指标，比如Double Exponential Moving Average（DEMA）​，其计算公式如下：
$DEMA=2\times EMA(close)-EMA(EMA(close))$
在EMA的基础上又加了一层EMA计算。个人认为，这种过于复杂的公式其意义已经不大了。因为此类指标抓住的特征是一样的，都是价格平滑，发现趋势。过多的数学变换，未必真的会带来很好的效果。很多人做交易的时间久了，直接用均线即可做出判断。
有一点需要注意的是，talib的EMA算法与国内的股票软件的算法是不一样的。大家使用talib计算出来的值与国内炒股软件是会有一些区别的。笔者曾研究过两种算法的区别，主要在于初始值不一样。举个例子，国内炒股软件是以第一个数据点为初始值，然后开始递归计算。talib则以第一个时间窗口计算出来的平均值作为初始值，开始递归计算。所以talib计算出来的EMA，前面会有一段空值。下面举个例子进行说明，示例代码如下：
```Python
import numpy 
import talib 
import pandas as pd 
close = numpy.random.random(100) 
ema = talib.EMA(close,5)
```
生成的数据如图12-2所示。
![](./image/2026-12-20-20-59-18.png)
图　12-2
可以看到，前面四个值都是空值，第5个值，也就是0.38是前面5个值的平均值。
### 12.7.2　Bollinger Bands
Bollinger Bands，中文译为布林线，是由约翰·布林格先生发明的。其利用统计原理，求出股价的标准差及其信赖区间，从而确定股价的波动范围，其上下限范围不固定，随股价波动率的变化而变化，因此，布林线是自我调整的，波动率大的时候通道就宽，反之则窄。
布林线有三条线，分别是中轨线、上轨线、下轨线。计算公式为：
- 中轨线=N日的移动平均线
- 上轨线=中轨线+K倍的标准差
- 下轨线=中轨线-K倍的标准差
其中，N和K为参数，可根据股票的特性来做相应的调整，默认为N=20，K=2。下面是对布林线的一些说明。
- 价格倾向于待在“通道”的上下限内波动。
- 变动减缓、价格通道收紧（变窄）后，可能会发生激烈的价格变动。
- 如果价格突破了价格通道，则意味着可能会形成一波趋势。
- 刚开始时，顶和底在价格通道内，随后，顶和底移动出了价格通道，意味着趋势要反转。
## 12.8　动量指标
### 12.8.1　动量指标简介
动量指标（Momentum Indicators）与“趋势跟踪”的意义是比较接近，都代表涨了之后还会涨，跌了之后还会跌的意思。我们知道，动量指标无论在学术上，还是在业界中，其实都是得到了认可的，所以应用非常广泛。从ta-lib中也可以看得出来，动量指标是最多的。
- ADX　Average Directional Movement Index（平均趋向指数）
- ADXR　Average Directional Movement Index Rating（平均趋向指数的趋向指数）
- APO　Absolute Price Oscillator（绝对价格振荡器）
- AROON　Aroon（阿隆指标）
- AROONOSC　Aroon Oscillator（阿隆振荡）
- BOP　Balance Of Power（均势指标）
- CCI　Commodity Channel Index（顺势指标）
- CMO　Chande Momentum Oscillator（钱德动量摆动指标）
- DX　Directional Movement Index（动向指标）
- MACD　Moving Average Convergence/Divergence（指数平滑异动均线）
- MACDEXT　MACD with controllable MA type（具有可控MA类型的MACD）
- MACDFIX　Moving Average Convergence/Divergence Fix 12/26（移动平均收敛/发散修正）
- MFI　Money Flow Index（资金流量指标）
- MINUS_DI　Minus Directional Indicator（降低动向指标）
- MINUS_DM　Minus Directional Movement（降低动向值）
- MOM　Momentum（动量）
- PLUS_DI　Plus Directional Indicator（上升动向指标）
- PLUS_DM　Plus Directional Movement（上升动向值）
- PPO　Percentage Price Oscillator（价格震荡百分比指数）
- ROC　Rate of change:（​（price/prevPrice）-1）*100（变动率指标）
- ROCP　Rate of change Percentage:（price-prevPrice）/prevPrice（变化率百分比）
- ROCR　Rate of change ratio:（price/prevPrice）​（变化率比率）
- ROCR100　Rate of change ratio 100 scale:（price/prevPrice）*100（变化率100比例）
- RSI　Relative Strength Index（相对强弱指标）
- STOCH　Stochastic（随机指标）·STOCHF　Stochastic Fast（随机快速指标）
- STOCHRSI　Stochastic Relative Strength Index（随机相对强弱指标）
- TRIX　1-day Rate-Of-Change（ROC）of a Triple Smooth EMA（三次平滑EMA的1天变化率）
- ULTOSC　Ultimate Oscillator（终极震荡指标）
- WILLR　Williams' %R（威廉指标）
我们可以看到，12.7.1节提到的MACD指标被划入了动量指标这一板块，是因为计算出来的MACD值与价格数据不方便在同一个图上显示，也就是不能overlap，所以被划分到了动量指标这一板块。由于在12.7.1节中已经介绍了MACD指标，所以这里不再介绍，下面选取其他的指标进行介绍。
### 12.8.2　相对强弱指标
相对强弱指标（RSI）是一个流行的摆动指标。它首次由威尔士·怀尔德（WellesWilder）在《期货》杂志上介绍。怀尔德所著的《技术交易系统的新概念》对RSI的 计算按步骤作了详细介绍与解释。
“相对强弱指标”并不是用于衡量多个证券相对的走势强弱的，而是衡量单个证券自身走势历史上的相对强弱。
RSI的计算逻辑很简单，在一段时间内，上涨幅度代表多方力量，下跌幅度代表空方力量，RSI就是N天内上涨幅度占总涨跌幅度的百分比。计算公式如下：
$$RSI=\frac{N日内上涨幅度累计}{N日内上涨及下跌幅度累计}\times100$$
RSI的波动范围在0～100之间，从RSI值的变动范围来看，其具有如下应用。
- 当0<RSI<20时，极弱，超卖，买入。
- 当20<RSI<50时，弱势，卖出，持空头。
- 当50<RSI<80时，强势，买入，持多头。
- 当80<RSI<100时，极强，超买，卖出。
- 股价一波比一波低，而RSI却一波比一波高，股价很容易反转上涨。
- 股价一波比一波高，而RSI却一波比一波低，股价很容易反转下跌。还有一种应用方式是计算两条不同时间窗口的RSI线，快速RSI和慢速RSI。两种RSI线的应用规则具体如下。
- 快速RSI在20以下的水平由下往上交叉慢速RSI，是买入信号。
- 快速RSI在80以上的水平由上往下交叉慢速RSI，是卖出信号。
需要注意的是，这些规则都是一般性规则，实际应用中，不要生搬硬套，而是要根据实际情况具体选择或改进。
## 12.9　成交量指标
成交量指标具体如下。
- AD　Chaikin A/D Line（累积/派发线）
- ADOSC　Chaikin A/D Oscillator（累积/派发线震荡指标）
- OBV　On Balance Volume（能量潮指标）
其中，OBV一般译作能量潮指标。OBV是将成交量与价格变化联系起来的动量指标。该指标是由乔·格兰维尔（Joe Granville）发明的。
OBV认为上涨的成交量和下跌的成交量应该区分对待。
OBV的计算方法具体如下。
- 当周期收盘价比前一周期的收盘价高时，其成交量记为正数。
- 当周期收盘价较前一周期的收盘价低时，其成交量记为负数。
- 累计每周期的正或负成交量，即可得OBV值。
OBV分析的基本假设是，OBV变化领先于价格变化。其理论是通过上升的OBV可以看到“聪明钱”流进了证券。一些常见的应用规则具体如下。
- OBV线下降，股价上升，表示买盘无力，是卖出信号。
- OBV线上升，股价下降，表示逢低买盘强，是买进信号。
- 投资者使用OBV时，注意力应集中在OBV的形态上，其具体数值意义不大。
## 12.10　波动率指标
波动率指标具体如下。
- ATR　Average True Range（平均真实波幅）
- NATR　Normalized Average True Range（归一化平均真实波幅）
- TRANGE　True Range（真实波幅）
波动率（Volatility Indicators）是价格另一个维度的信息，值得我们重视。在计算布林线的时候，是使用标准差来计算波动率的。但在技术分析中，最常用的波动率指标不是标准差，而是ATR，也就是平均真实波幅。
ATR指标是由威尔士·怀尔德在他的《技术交易系统的新概念》一书中提出的，从此，它就成为许多指标和交易系统的组成成分。
一般来说，一段时期内的价格波动可以定义为这段时期内的最高价与最低价之间的差值，但该定义忽略了一个事实：一个时间段到下一个时间段之间价格可能会出现跳跃，从而使得一个时间段内的最低（高）价在前一个时间段的收盘价之上（下）​。为了解决这个问题，ATR定义波动为以下三个值的最大者：最高价减最低价、最高价减前收盘价、最低价减前收盘价。一般取14天的数据进行数据平滑操作。
ATR的计算步骤具体如下。
   1）先计算每天的真实波幅TRANGE，TRANGE为以下三个值的最大值。
- 今天最高价与今天最低价的差值。
- 昨天收盘价与今天最高价的差值。
- 昨天收盘价与今天最低价的差值。
2）将TRANGE求移动平均，得到ATR的值。
ta-lib中同时提供了TRANGE和ATR的计算函数。
## 12.11　价格变换
我们知道，一般的股票数据都有开盘价、最高价、最低价和收盘价（open、high、low和close）​，但有时候，我们希望精简价格的信息。比如计算每天的收益率，这样每天就只需要一个价格数据即可，最简单的方法是选取收盘价作为代表，但这样做会丢失不少信息。另外一种方法就是将四种价格进行组合，形成一个新的价格。这就是ta-lib里面的价格变换（Price Transform）​。
- AVGPRICE　Average Price（均价）
```stylus
real = AVGPRICE(open, high, low, close)
```
这个函数用于对四个价格求平均值。
- MEDPRICE　Median Price（中位数价格）
```stylus
real = MEDPRICE(high, low)
```
这个函数用于对最高价、最低价求平均值。
- TYPPRICE　Typical Price（代表性价格）
```stylus
real = TYPPRICE(high, low, close)
```
这个函数用于对最高价、最低价和收盘价求均值。
- WCLPRICE　Weighted Close Price（加权收盘价）
```stylus
real = WCLPRICE(high, low, close)
```
这个函数用于对收盘价给予更高的权重。公式如下：
$$ real=\frac{(close)\times 2+high+low}{4}$$
可以看到，这些计算都比较简单，甚至不需要用ta-lib提供的函数，自己简单计算就可以得出结果。不过重点是要了解价格变换的思想。有时候，我们不一定非要使用收盘价来研究策略，也可以考虑使用开盘价或者变换后的价格，策略表现上有可能会取得更好的效果。
## 12.12　Pattern Recognition
形态识别，这一模板的函数功能主要是识别各种技术形态。由于官方文档太少，因此我们无法确切地知道形态的精确定义。
笔者在investopedia（https://www.investopedia.com）上面查到了大部分形态的定义，但仍有少部分是查不到的。而且investopedia上的定义与ta-lib上的具体实现可能又不太一样。
![](./image/2026-12-20-21-00-15.png)
比如3outside这个形态（如图12-3所示）​，investopedia的定义如下。
- 市场处于下降的趋势中。
- 第一根是大阴线。
- 第二根是大阳线，而且实体部分将第一根K线完全包裹。
- 第三根K线是阳线，而且收盘价高于第二根K线的收盘价。
我们看第三点，实体部分将第一根K线完全包裹，意思是第一根K线的最高价和最低价都处于第二根K线的收盘价和开盘价内。但在ta-lib中，经观察可以发现实际情况并不是这样的，第二根K线只是包裹了第一根K线的实体部分，上下影线是不管的。
所以关于ta-lib的定义，我们还需要自己观察确认，需要根据绘制K线图和识别出来的形态来帮助确认。观察K线图和对应的形态标注，再参考网上搜索的定义，我们就能知道形态的确切含义了。
ta-lib总共提供了61种价格形态，但这些形态不一定好用，有的价格形态出现得过于频繁，比如spinningtop，出现频率非常高，以至于很难算作有效信号。有的价格形态出现的频率又太少，比如3blackcrows，笔者测试过30个期货品种的历史信号，总共只出现过两次，这种形态基本上也就没有什么意义了。
另外，需要注意的是，不能单纯地使用价格形态标注来作为交易信号，因为不同的价格形态含义不一样。比如spinningtop，按照investopedia的解释，该形态标注并没有多空倾向，只是代表了当前价格振荡概率较高。而且有的信号是需要结合具体情况来分析的，比如有的反转信号，前提条件是前面必须是下跌或者上升趋势，ta-lib在标注形态的时候是不需要考虑之前的趋势情况的。
所以如果简单地拿价格形态来进行回测研究，那么一般是不会取得太好的结果的。我们需要更为细致的研究和观察。
ta-lib提供的所有的形态标注如下列表所示。
- CDL2CROWS　Two Crows（两只乌鸦）
- CDL3BLACKCROWS　Three Black Crows Two Crows（三只乌鸦）
- CDL3INSIDE　Three Inside Up/Down（三内部上涨/下跌）
- CDL3LINESTRIKE　Three-Line Strike（三线打击）
- CDL3OUTSIDE　Three Outside Up/Down（三外部上涨/下跌）
- CDL3STARSINSOUTH　Three Stars In The South（南方三星）
- CDL3WHITESOLDIERS　Three Advancing White Soldiers（三白兵）
- CDLABANDONEDBABY　Abandoned Baby（弃婴）
- CDLADVANCEBLOCK　Advance Block（大敌当前）
- CDLBELTHOLD　Belt-hold（捉腰带线）
- CDLBREAKAWAY　Breakaway（脱离）
- CDLCLOSINGMARUBOZU　Closing Marubozu（收盘缺影线）
- CDLCONCEALBABYSWALL　Concealing Baby Swallow（藏婴吞没）
- CDLCOUNTERATTACK　Counterattack（反击线）
- CDLDARKCLOUDCOVER　Dark Cloud Cover（乌云压顶）
- CDLDOJI　Doji（十字）
- CDLDOJISTAR　Doji Star（十字星）
- CDLDRAGONFLYDOJI　Dragonfly Doji（蜻蜓十字）
- CDLENGULFING　Engulfing Pattern（吞噬模式）
- CDLEVENINGDOJISTAR　Evening Doji Star（十字暮星）
- CDLEVENINGSTAR　Evening Star（暮星）
- CDLGAPSIDESIDEWHITE　Up/Down-gap side-by-side white lines（向上/下跳空并列阳线）
- CDLGRAVESTONEDOJI　Gravestone Doji（墓碑十字）
- CDLHAMMER　Hammer（锤头）
- CDLHANGINGMAN　Hanging Man（上吊线）
- CDLHARAMI　Harami Pattern（母子线模式）
- CDLHARAMICROSS　Harami Cross Pattern（十字孕线模式）
- CDLHIGHWAVE　High-Wave Candle（风高浪大线）
- CDLHIKKAKE　Hikkake Pattern（陷阱模式）
- CDLHIKKAKEMOD　Modified Hikkake Pattern（修正陷阱模式）
- CDLHOMINGPIGEON　Homing Pigeon（家鸽）
- CDLIDENTICAL3CROWS　Identical Three Crows（三胞胎乌鸦）
- CDLINNECK　In-Neck Pattern（颈内线模式）
- CDLINVERTEDHAMMER　Inverted Hammer（倒锤头）
- CDLKICKING　Kicking（反冲形态）
- CDLKICKINGBYLENGTH　Kicking-bull/bear determined by the longermarubozu（由较长缺影线决定的反冲形态）
- CDLLADDERBOTTOM　Ladder Bottom（梯底）
- CDLLONGLEGGEDDOJI　Long Legged Doji（长脚十字）
- CDLLONGLINE　Long Line Candle（长蜡烛）
- CDLMARUBOZU　Marubozu（光头光脚）
- CDLMATCHINGLOW　Matching Low（相同低价）
- CDLMATHOLD　Mat Hold（铺势） 
- CDLMORNINGDOJISTAR　Morning Doji Star（十字晨星）
- CDLMORNINGSTAR　Morning Star（晨星）
- CDLONNECK　On-Neck Pattern（颈上线模式）
- CDLPIERCING　Piercing Pattern（刺透形态模式）
- CDLRICKSHAWMAN　Rickshaw Man（黄包车夫）
- CDLRISEFALL3METHODS　Rising/Falling Three Methods（上升/下降三法）
- CDLSEPARATINGLINES　Separating Lines（分离线）
- CDLSHOOTINGSTAR　Shooting Star（射击之星）
- CDLSHORTLINE　Short Line Candle（短蜡烛）
- CDLSPINNINGTOP　Spinning Top（纺锤）
- CDLSTALLEDPATTERN　Stalled Pattern（停顿形态）
- CDLSTICKSANDWICH　Stick Sandwich（条形三明治）
- CDLTAKURI　Takuri（Dragonfly Doji with very long lower shadow）​（探水竿）
- CDLTASUKIGAP　Tasuki Gap（跳空并列阴阳线）
- CDLTHRUSTING　Thrusting Pattern（插入模式）
- CDLTRISTAR　Tristar Pattern（三星模式）
- CDLUNIQUE3RIVER　Unique 3 River（奇特三河床）
- CDLUPSIDEGAP2CROWS　Upside Gap Two Crows（向上跳空的两只乌鸦）
- CDLXSIDEGAP3METHODS　Upside/Downside Gap Three Methods（上升/下降跳空三法）

另外，ta-lib还提供了Statistic Functions、Math Transform、Math Operators等常用的统计函数，可以计算相关性、回归分析等，但不推荐使用。因为这些函数的功能直接使用成熟的StatsModels代替会更稳妥。
## 12.13　一个简单策略模式
本节将介绍一个简单的策略模式，实际应用中我们可以根据自己的偏好和习惯进行选择和组合。一个合理的CTA策略，一般是以“趋势跟踪”为主，以反转指标和能量指标为辅。
为了说明技术指标组合，下面分别选取趋势指标T、反转指标R、能量指标E进行说明。
我们假设趋势指标为T，T+代表趋势指标出现多头信号，比如5日均线（MA（5）​）上穿20日均线（MA（20）​）​；T-代表空头信号，比如MA（5）下穿MA（20）​。趋势指标是最重要的，一个策略可以没有反转指标、能量指标，但不能没有趋势指标。定义趋势可以有很多种方法，但各种方法其实都大同小异。以下两种方法最为常用。
1）突破。当前价格大于先前N期的价格，就视为突破。举个例子，将N定义为10，如果当前价格大于前10天的最高价，则认为是向上突破。反之，当前价格小于前10天的最低价，则认为是向下突破。
2）移动平均线的穿越。移动平均线简称均线，是一种平滑价格的方法。计算前N期（包含当期）收盘价的平均值，就得到了当期的均线值MA（N）​。比如MA（10）​，就是今天与过去9天收盘价的平均值。均线可以筛除一些短期波动，突显较长期的趋势，但也因此会让均线的转折点落后于价格本身的转折点。当短期均线上穿长期均线，比如MA（5）上穿MA（10）时，可以视为一种突破。假设反转指标为R，R+代表反转指标出现多头信号，R-代表反转指标出现空头信号。反转指标R通常与趋势跟踪指标相反，价格越涨，我们越要害怕，怕涨太高会回调；或者跌太狠，会反抽。一个典型的反转指标是RSI。比如，我们假设RSI达到70以上，说明出现了超买情况，属于空头信号。RSI达到30以下，说明出现了超卖情况，属于多头信号。
假设能量指标为E，能量指标通常与成交量结合计算，比如能量潮指标OBV。OBV指标的计算方法比较简单，主要是计算累积成交量。
下面以日为计算周期举例说明，其计算公式为：
当日OBV=本日值+前一日的OBV值
如果本日收盘价或指数高于前一日收盘价或指数，则本日值为正值；如果本日的收盘价或指数低于前一日的收盘价，则本日值为负值；如果本日值与前一日的收盘价或指数持平，则本日值不参与计算，然后计算累积成交量。E大于某阈值m时，可以作为筛选条件。
综合趋势指标T、反转指标R、能量指标E，我们就有了一个简单的策略套路，具体说明如下。
- 空仓时，若出现T+，则开多仓；若出现T-，则开空仓。
- 当前是多头时，若出现T-，则平多反手开空；若出现R-，则平多不开新仓。
- 当前是空头时，若出现T+，则平空反手开多；若出现R+，则平空不开新仓。
- 所有的信号均可以用能量E超过某阈值m来辅助，只有当E有效时，信号才有效。
这样就可以构建一个简单的策略。当然，在这个策略中，所有的参数，比如均线的周期数、RSI的信号范围、E的阈值m，都可以作为可变的参数。我们也可以对这些参数进行优化，以达到最佳历史效果。
当然，这里只是列举了一个简单的例子，实际中，各种各样的组合非常多。都需要自己去尝试。这里只是提供一个思路和实现框架，供读者参考。
当我们处理好输入的合约数据，并且确定了策略逻辑，就需要对策略进行回测了，第13章将会讨论策略回测中的相关问题。