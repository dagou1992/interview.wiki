什么是原型链？
由于__proto__是任何对象都有的属性，而js里万物皆对象，所以会形成一条__proto__连起来的链条，递归访问__proto__必须最终到头，并且值是null
当js引擎查找对象的属性时，先查找对象本身是否存在该属性，如果不存在，会在原型链上查找，但不会查找自身的prototype

大多数情况下，__proto__可以理解为构造器的原型，
__proto__ === constructor.prototype

for in 语句 会枚举一个对象的所有属性名，需要检测object.hasOwnProperty来确定这个属性是该对象的成员，还是来自于原型链

for (let i in obj) {
   if(obj.hasOwnProperty(i)) {
       ...
   }
}

声明提前规则： function声明会比var声明优先级更高一点

在一个函数上下文中，this由调用者提供，由调用函数的方式来决定。如果调用者函数，被某一个对象所拥有，那么该函数在调用时，内部的this指向该对象。如果函数独立调用，那么该函数内部的this，则指向undefined。但是在非严格模式中，当this指向undefined时，它会被自动指向全局对象。

箭头函数中没有this，如果在箭头函数中使用this，那this指向最外层，
除此之外，箭头函数中无法访问arguments对象

用原生js封装一个添加监听事件的兼容写法

function addEvent(obj,event,fn){
 //现代：addEventLister 不用加on
 //ie：touchEvent 需要加on
 if (window.addEventListener){
 obj.addEventListener(event,fn);
 }else{
 obj.attachEvent("on"+event, fn);
 }
}


offsetWidth/offsetHeight返回值包含content + padding + border，效果与e.getBoundingClientRect()相同
clientWidth/clientHeight返回值只包含content + padding，如果有滚动条，也不包含滚动条
scrollWidth/scrollHeight返回值包含content + padding + 溢出内容的尺寸


Redux 三大原则

1、单一真相来源：整个应用中的state，会存储在单一个store之中的一个对象树状结构里；
2、状态是唯读的：唯一能更改状态的是发送一个action，action是一个描述发生事件的对象；
3、更改只能由纯函数来进行：指示状态树要如何根据action来做改变，需要撰写纯粹的归纳函数（reducers）；
纯函数：没有副作用的函数。

Redux强调的是函数式编程，对于函数式编程来说有一个很明显的特点就是易于缓存。
immutable强调不可变数据，一个immutable data的创建就是一个不可变的，需要变化时不是利用深拷贝，而是仅仅改变这个变化节点和其父节点。

react技术栈：

react（View）
redux（状态管理）
react-router（路由）
ES6
fetch（axios）
webpack（构建工具）
jest（测试）
mock（模拟接口）
redux-thunk、redux-saga（异步数据处理）

XSS攻击：

1、基于反射的XSS攻击：主要依靠站点服务端返回脚本，在客户端触发执行从而发起Web攻击；
2、基于存储的XSS攻击：基于存储的XSS攻击，是通过发表带有恶意跨域脚本的帖子或者文章，从而把恶意脚本存储在服务器，每个访问者都会触发执行；
3、基于DOM或本地的XSS攻击：提供免费Wifi，访问页面的时候，插入恶意脚本或直接返回钓鱼网站；

Http缓存

根据是否需要重新向服务器发起请求分为两类：强制缓存和对比缓存
强制缓存如果生效，不需要再和服务器发生交互，而对比缓存不管是否生效，都需要与服务端发生交互。
强制缓存：cache-control
对比缓存：返回304 在服务器第一次返回给浏览器的响应http头中，有一个名为Etag字段，这个字段代表这个请求的token（你可以理解为这次请求返回的id）。token的生成并没有一个统一的规则，是由你的服务器返回逻辑决定，可以是md5值也可以是版本号，总之是用于辨别这个请求返回的唯一性。

当资源过期之后，浏览器再次请求该资源时，会添加一个名为If-None-Match的http头信息，值即是这个过期资源的Etag，用于告诉服务器当前浏览器拥有的资源版本。服务器也就是通过对比Etag版本信息，来判断资源是否进行了更新。

而头信息If-None-Match被称为Conditional headers，包含这样信息的请求则称为Conditional Request。

"no-cache", "no-store", "must-revalidate"
Expires VS. max-age ： 控制缓存的生命周期
Etag VS. Last-Modified：对资源进行验证

state应该包含： 可以使UI组件更新的数据
state不应该包含： 计算得出的数据， React组件， 从props复制来的数据

单行文本溢出显示。。。

overflow: hidden;
text-overflow:ellipsis;
white-space: nowrap;

多行文本溢出显示。。。

display: -webkit-box;
-webkit-box-orient: vertical;
-webkit-line-clamp: 3;
overflow: hidden;

null和undefined的区别

undefined是访问一个未初始化的变量时返回的值，而null是访问一个尚未存在的对象时所返回的值。因此，可以把undefined看作是空的变量，而null看作是空的对象。

在render（）中不应该做：
1、改变state；
2、访问原生的DOM元素

CSS盒模型、弹性Flex布局

react生命周期调用顺序：
getDefaultProps()，调用1次
getInitialState()，调用1次
componentWillMount()，调用1次
render()，调用>=1次
componentDidMount()：仅客户端，调用1次
componentWillReceiveProps(object nextProps)，调用>=0次
ShouldComponentUpdate(object nextProps, object nextState)，调用>=0次
componentWillUpdate(object nextProps, object nextState)，调用>=0次
render()，调用>=1次
componentDidUpdate(object prevProps, object prevState)，调用>=0次
componentWillUnmount()，调用1次


如何深拷贝一个对象？

浅拷贝： objest.assign，扩展运算符
深拷贝： 
1、JSON.parse(JSON.stringify(x));
2、递归

H5meta标签:

<meta name="viewport" content="width=device-width, initial-scale=1.0,maximum-scale=1.0,minimum=1.0,user-scalable=no">

viewport 设置显示方式，一般适配移动设备用来避免缩放和影响体验的滚动条 
width=device-width：宽度为设备宽度 
initial-scale: 初始的缩放比例 （范围从>0到 10 ） 
minimum-scale: 允许用户缩放到的最小比例 
maximum-scale: 允许用户缩放到的最大比例 
user-scalable: 用户是否可以手动缩放

居中div

水平居中：
 div{
 	width:200px;
 	margin:0 auto;
  }

绝对定位div居中
div {
 	position: absolute;
 	width: 300px;
 	height: 300px;
 	margin: auto;
 	top: 0;
 	left: 0;
 	bottom: 0;
 	right: 0;
 	background-color: pink;	/* 方便看效果 */
 }

水平垂直居中

已知宽高：
 div {
 	position: relative;		/* 相对定位或绝对定位均可 */
 	width:500px;
 	height:300px;
 	top: 50%;
 	left: 50%;
 	margin: -150px 0 0 -250px;     	/* 外边距为自身宽高的一半 */
 	background-color: pink;	 	/* 方便看效果 */

  }

 利用 flex 布局
 实际使用时应考虑兼容性

 .container {
 	display: flex;
 	align-items: center; 		/* 垂直居中 */
 	justify-content: center;	/* 水平居中 */

 }
 .container div {
 	width: 100px;
 	height: 100px;
 	background-color: pink;		/* 方便看效果 */
 }
未知宽高：
div {
 	position: absolute;		/* 相对定位或绝对定位均可 */
 	width:500px;
 	height:300px;
 	top: 50%;
 	left: 50%;
 	transform: translate(-50%, -50%);
 	background-color: pink;	 	/* 方便看效果 */

 }


用纯CSS创建一个三角形的原理是什么？

把上、左、右三条边隐藏掉（颜色设为 transparent）
  #demo {
    width: 0;
    height: 0;
    border-width: 20px;
    border-style: solid;
    border-color: transparent transparent red transparent;
  }


对象继承：
1、apply或call（构造函数继承）
2、prototype 将父对象的实例直接复制给子对象的原型对象（原型链继承）

DOM操作——怎样添加、移除、移动、复制、创建和查找节点?

（1）创建新节点
    createDocumentFragment()    //创建一个DOM片段
    createElement()   //创建一个具体的元素
    createTextNode()   //创建一个文本节点
  （2）添加、移除、替换、插入
    appendChild()
    removeChild()
    replaceChild()
    insertBefore() //在已有的子节点前插入一个新的子节点
  （3）查找
    getElementsByTagName()    //通过标签名称
    getElementsByName()    //通过元素的Name属性的值(IE容错能力较强，会得到一个数组，其中包括id等于name值的)
    getElementById()    //通过元素Id，唯一性


一个页面从输入 URL 到页面加载显示完成，这个过程中都发生了什么？

	1、浏览器会开启一个线程来处理这个请求，对 URL 分析判断如果是 http 协议就按照 Web 方式来处理;
  	2、调用浏览器内核中的对应方法，比如 WebView 中的 loadUrl 方法;
      3、通过DNS解析获取网址的IP地址，设置 UA 等信息发出第二个GET请求;
  	4、进行HTTP协议会话，客户端发送报头(请求报头);
      5、进入到web服务器上的 Web Server，如 Apache、Tomcat、Node.JS 等服务器;
      6、进入部署好的后端应用，如 PHP、Java、JavaScript、Python 等，找到对应的请求处理;
  	7、处理结束回馈报头，此处如果浏览器访问过，缓存上有对应资源，会与服务器最后修改时间对比，一致则返回304;
      8、浏览器开始下载html文档(响应报头，状态码200)，同时使用缓存;
      9、文档树建立，根据标记请求所需指定MIME类型的文件（比如css、js）,同时设置了cookie;
      10、页面开始渲染DOM，JS根据DOM API操作DOM,执行事件绑定等，页面显示完成。


react性能优化：

优化原理：react本身的虚拟dom和diff算法已经极大的优化了性能，但还是会存在一些情况，如，父组件当中的其中一个组件发生状态更新，那其余子组件都要更新
优化点就在react生命周期函数SCU，这个函数返回false的时候，react就不会重新搭建虚拟dom，这样就可以提高性能。SCU有两个参数，分别代表下一个state和props。
react中有一个继承类：purecomonent（浅比较），此类直接封装了SCU。那生命周期的组件SCU都会默认返回true，所以只要状态改变，都会发生重新渲染

优化方法： 
1、自行修改SCU方法，自行进行比较（浅比较和深比较）；
2、给列表中的组件添加key（Diff算法原理）


深比较：
1、lodash库的clonedeep（递归算法，极其耗性能）；
2、深拷贝（JSON对象和JSON字符串转换）；
3、immutable


immutable几种数据类型：
List（Array）
Map（Object）
orderedMap：有序的Map
Set：没有重复值的集合
orderedSet：有序的Set
Stack：有序集合，支持unshift和shift
Record：用于生成Record实例的类

fromJS（）：将js数据转为immutable类型的数据
toJS（）
is（）：将两个对象进行比较


redux优化

在Redux内，每执行一次dispatch，所有的reducer都会执行。

预分配reducer、精简reducer

精简action数据或使用immutable.js

使用middleware处理特殊需求(reducer中不方便处理的需求)

reselect：缓存状态，只有状态发生改变才会计算，其他组件的状态发生改变，此组件的状态不变化，不计算；


<!DOCTYPE>声明叫做文件类型定义（DTD），声明的作用为了告诉浏览器该文件的类型。让浏览器解析器知道应该用哪个规范来解析文档。<!DOCTYPE>声明必须在 HTML 文档的第一行，这并不是一个 HTML 标签。

严格模式：又称标准模式，是指浏览器按照 W3C 标准解析代码。

混杂模式：又称怪异模式或兼容模式，是指浏览器用自己的方式解析代码。

HTML与XHTML —— 后者语法更苛刻，一旦出现错误，网页就会停止解析

请指出 document load 和 document ready 两个事件的区别。
load 页面文档加载完毕
ready 包括图片在内的所有文件都加载完成


Array.prototype.slice.call(arguments); 将伪数组转为标准数组

threejs程序结构：
三个主体： 场景、相机、渲染器
场景： 网格模型（几何体 + 材质）、光照（颜色 + 分类）
相机：位置、视线方向、投影方式
渲染器

延迟加载：
传统的实现方法是，监听到scroll事件后，调用目标元素（绿色方块）的getBoundingClientRect()方法，得到它对应于视口左上角的坐标，再判断是否在视口之内。这种方法的缺点是，由于scroll事件密集发生，计算量很大，容易造成性能问题。
目前有一个新的 IntersectionObserver API，可以自动"观察"元素是否可见，Chrome 51+ 已经支持。由于可见（visible）的本质是，目标元素与视口产生一个交叉区，所以这个 API 叫做"交叉观察器"。
