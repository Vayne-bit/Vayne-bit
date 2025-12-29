# Flutter教程

## 基础内容

### 几个常用命令

```js
// 查看当前Flutter的环境
flutter doctor

// 查看当前可运行的设备 可在任意目录查看
flutter devices

flutter run // 默认运行设备列表的第一位
flutter run -d all // 运行设备列表的全部
flutter run -d 设备名 // 运行到某个指定设备 
  
// 创建项目
flutter  create 项目名
// 正式项目推荐使用Android Studio 创建，因为可以指定应用包名
```

### 基础模块

```dart
import 'package:flutter/material.dart';

// flutter里面 所有的页面 都需要用 MaterialApp 和 Scaffold 包裹

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const Center(  // 内容组件
        child: Text('Hello World',
          textDirection: TextDirection.ltr,
          style: TextStyle(
            color: Color.fromRGBO(255, 0, 0, 1),
            fontSize: 40
          )),
      ),
    )
  ));
}
```

#### 把组件单独抽离出来

- **在`Flutter`中自定义组件就是一个类，这个类需要继承`StatelessWidget/StatefulWidget`**
- **`StatelessWidget`是无状态组件，状态不可变的`widget`**
- **`StatefulWidget`是有状态组件，持有的状态可能在`widget`生命周期改变**

```dart
import 'package:flutter/material.dart';

// flutter里面 所有的页面 都需要用 MaterialApp 和 Scaffold 包裹

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const MyApp()
    )
  ));
}


// 把Center组件抽离出来一个组件
// 代码块 statelessW
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    // 这个抽象类的返回值就是抽离出来的组件
    return const Center(  // 内容组件
      child: Text('Hello World',
        textDirection: TextDirection.ltr,
        style: TextStyle(
          color: Color.fromRGBO(255, 0, 255, 1),
          // color: Colors.red,
          fontSize: 40
        )),
    );
  }
}
```

### Container和 Text组件

```dart
import 'package:flutter/material.dart';

// flutter里面 所有的页面 都需要用 MaterialApp 和 Scaffold 包裹

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const Column(
        children: [
          MyApp(),
          MyBtn()
        ],
      )
    )
  ));
}


// 把Center组件抽离出来一个组件
// 代码块 statelessW
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    // 这个抽象类的返回值就是抽离出来的组件
    return Center(
      child: Container(  // 相当于 div
        width: 200,
        height: 200,
        alignment: Alignment.center, // 对齐方式
        decoration: BoxDecoration(
          color: Colors.red, // 背景颜色
          border: Border.all( // 边框
            color: Colors.blue,
            width: 2
          ),
          borderRadius: BorderRadius.circular(20), // 圆角
          boxShadow: const [ // 阴影
            BoxShadow(
              color: Colors.red,
              blurRadius: 20
            )
          ],

        ),
        child: const Text('Hello World!', style: TextStyle(
          color: Colors.white,
          fontSize: 20
        ),), // 子组件
      )
    );
  }
}

// 按钮实例
class MyBtn extends StatelessWidget {
  const MyBtn({super.key});

  @override
  Widget build(BuildContext context) {
    return Center(
      child: Container(
        width: 200,
        height: 50,
        margin: const EdgeInsets.all(20),
        alignment: Alignment.center,
        decoration: BoxDecoration(
          color: Colors.blue,
          borderRadius: BorderRadius.circular(20)
        ),
        child: const Text('按钮', style: TextStyle(
          color: Colors.white,
          fontSize: 20
        )
      ),
    ));
  }
}
```

### 图片组件

**本地图片需要先在`pubspec.yaml`配置图片路径，再在项目中使用**

```dart
import 'package:flutter/material.dart';

// flutter里面 所有的页面 都需要用 MaterialApp 和 Scaffold 包裹

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const Column(
        children: [
          MyApp(),
          SizedBox(height: 20),
          Circular(),
          SizedBox(height: 20),
          Circular2(),
          SizedBox(height: 20),
          MyApp2()
        ],
      )
    )
  ));
}


// 代码块 statelessW
// 实现一个图片，但是没有变成圆形
class MyApp extends StatelessWidget {
  const MyApp({super.key});

  @override
  Widget build(BuildContext context) {
    // 这个抽象类的返回值就是抽离出来的组件
    return Center(
      child: Container(  // 相当于 div
        width: 100,
        height: 100,
        margin: const EdgeInsets.fromLTRB(0, 20, 0, 0),
        decoration: BoxDecoration(
          color: Colors.red, // 背景颜色
          borderRadius: BorderRadius.circular(100), // 圆角
        ),
        child: Image.network(
          'https://pica.zhimg.com/v2-e76e7a8ace507c7a2588fe259ff5bfcf_r.jpg?source=1940ef5c',
          fit: BoxFit.cover,
        ) // 子组件
      )
    );
  }
}

// 圆形图片
class Circular extends StatelessWidget {
  const Circular({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
        width: 100,
        height: 100,
        decoration: BoxDecoration(
          image:const DecorationImage(
            image: NetworkImage(
              'https://pica.zhimg.com/v2-e76e7a8ace507c7a2588fe259ff5bfcf_r.jpg?source=1940ef5c'
            ),
            fit: BoxFit.cover
          ),
          borderRadius: BorderRadius.circular(100)
        ),
      );
  }
}

// 使用ClipOval作圆形图片

class Circular2 extends StatelessWidget {
  const Circular2({super.key});

  @override
  Widget build(BuildContext context) {
    return ClipOval(
      child: Image.network('https://pica.zhimg.com/v2-e76e7a8ace507c7a2588fe259ff5bfcf_r.jpg?source=1940ef5c',
      width: 100,
      height: 100,
      fit: BoxFit.cover,)
    );
  }
}

// 本地图片
class MyApp2 extends StatelessWidget {
  const MyApp2({super.key});

  @override
  Widget build(BuildContext context) {
    // 这个抽象类的返回值就是抽离出来的组件
    return ClipOval(
      child: Image.asset('images/01.png',
      width: 100,
      height: 100,
      fit: BoxFit.cover,),
    );
  }
}

```

### 图标（ICON）组件

```dart
import 'package:flutter/material.dart';
import './iconFont.dart';

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('flutter icon')),
      body: const Column(
        children: [
          Icon(  // 使用 flutter 自带的Icon
            Icons.ac_unit_outlined,
            color: Colors.blue,
          ),
          // 使用阿里巴巴引入
          SizedBox(height: 20,),
          Icon(myFontIcon.guaishou, size: 20,),
          SizedBox(height: 20,),
          Icon(myFontIcon.shuidi, size: 30,),
          SizedBox(height: 20,),
          Icon(myFontIcon.chaoren, size: 20,color: Colors.red,),
        ],
      )
    )
  ));
}
```

**外部引入图标库，如阿里巴巴**

```dart
// pubspec.yaml
fonts:
    - family: myFont
      fonts:
        - asset: iconFont/iconfont.ttf





// iconFont.dart
import 'package:flutter/material.dart';

class myFontIcon {
  static const IconData shuidi = IconData(
    0xe607,
    fontFamily: 'myFont', // 这里的fontFamily 是.yaml里面定义的名字
    matchTextDirection: true
  );

  static const IconData guaishou = IconData(
    0xe605,
    fontFamily: 'myFont',
    matchTextDirection: true
  );
  static const IconData chaoren = IconData(
    0xe617,
    fontFamily: 'myFont',
    matchTextDirection: true
  );
}
```

### 列表组件

|      名称      |        类型        |                      说明                      |
| :------------: | :----------------: | :--------------------------------------------: |
| scollDirection |        Axis        | Axis.horizontal水平列表，Axis.vertical垂直列表 |
|    padding     | EdgeInsetsGeometry |                     内边距                     |
|    resolve     |        bool        |                  组件反向排序                  |
|    children    |        List        |                    列表元素                    |

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const myHomePage2()
         // const myHomePage()
    )
  ));
}

// 新闻列表模式，上下滑动
class myHomePage extends StatelessWidget {
  const myHomePage({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      children: [
        ListTile( // 代表一行
          title: const Text('美媒称中国不再是美国第一大进口国，中方数据与美方有所差别，如何解读相关数据？原因有哪些？'),
          subtitle: const Text('导读：中国与美国试图打造的新贸易秩序制造业中心——墨西哥的贸易额在 2023 年一直保持增长趋势，虽然同比增长幅度比 2022 年低，这种增长可能一定程度上解释了中美贸易额统计数据的差距。', 
            overflow: TextOverflow.ellipsis,
          ),
          leading: Image.network('https://pic1.zhimg.com/v2-7b27efe9ae8f46c8880186909e94b7de_r.jpg?source=1940ef5c') // 文字前面的组件
        ),
        const Divider(), // 分割线
        const ListTile( // 代表一行
          title: Text('美媒称中国不再是美国第一大进口国，中方数据与美方有所差别，如何解读相关数据？原因有哪些？'),
          subtitle: Text('导读：中国与美国试图打造的新贸易秩序制造业中心——墨西哥的贸易额在 2023 年一直保持增长趋势，虽然同比增长幅度比 2022 年低，这种增长可能一定程度上解释了中美贸易额统计数据的差距。', 
            overflow: TextOverflow.ellipsis,
          ),
          leading: Icon(Icons.ac_unit, color: Colors.blue,)
        ),
        const Divider(), // 分割线
        ListTile( // 代表一行
          title: const Text('美媒称中国不再是美国第一大进口国，中方数据与美方有所差别，如何解读相关数据？原因有哪些？'),
          subtitle: const Text('导读：中国与美国试图打造的新贸易秩序制造业中心——墨西哥的贸易额在 2023 年一直保持增长趋势，虽然同比增长幅度比 2022 年低，这种增长可能一定程度上解释了中美贸易额统计数据的差距。', 
            overflow: TextOverflow.ellipsis,
          ),
          trailing: Image.network('https://pic1.zhimg.com/v2-7b27efe9ae8f46c8880186909e94b7de_r.jpg?source=1940ef5c') // 文字后面的组件
        ),
        const Divider(), // 分割线
      ],
    );
  }
}

// 商品模式，左右滑动
class myHomePage2 extends StatelessWidget {
  const myHomePage2({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      scrollDirection: Axis.horizontal,
      children: [
        Container(
          width: 120,
          padding: const EdgeInsets.all(10),
          child: Column(
            children: [
              Image.network('https://pic1.zhimg.com/v2-7b27efe9ae8f46c8880186909e94b7de_r.jpg?source=1940ef5c'),
              const Text('标题1')
            ],
          ),
        ),
        Container(
          width: 120,
          padding: const EdgeInsets.all(10),
          child: Column(
            children: [
              Image.network('https://pic1.zhimg.com/v2-7b27efe9ae8f46c8880186909e94b7de_r.jpg?source=1940ef5c'),
              const Text('标题1')
            ],
          ),
        ),
        Container(
          width: 120,
          padding: const EdgeInsets.all(10),
          child: Column(
            children: [
              Image.network('https://pic1.zhimg.com/v2-7b27efe9ae8f46c8880186909e94b7de_r.jpg?source=1940ef5c'),
              const Text('标题1')
            ],
          ),
        ),
        SizedBox(
          width: 120,
          child: Column(
            children: [
              Image.network('https://pic1.zhimg.com/v2-7b27efe9ae8f46c8880186909e94b7de_r.jpg?source=1940ef5c'),
              const Text('标题1')
            ],
          ),
        ),
      ],
    );
  }
}
```

### 循环处理列表数据

```dart
import 'package:flutter/material.dart';
import './data/newsData.dart';
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const myNewsList2()
    )
  ));
}

// 使用 for 或者 map 循环处理数据
class myNewsList extends StatelessWidget {

  const myNewsList({super.key});

  List<Widget> _initData() {
    var newList = baseDataList.map((e){
      return ListTile(
        title: Text(e['robotName']),
        subtitle: Text(e['createTime']),
        leading: Image.network(e['headImg'])
      );
    });
    return newList.toList();
  }

  @override
  Widget build(BuildContext context) {
    return ListView(children: _initData());
  }
}

// 使用 自带的方法处理数据

class myNewsList2 extends StatelessWidget {
  const myNewsList2({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView.builder(
      itemCount: baseDataList.length,
      itemBuilder: (BuildContext context, int index) {
        return ListTile(
          title: Text(baseDataList[index]['robotName']),
          subtitle: Text(baseDataList[index]['createTime']),
          leading: Image.network(baseDataList[index]['headImg'])
        );
      },
    );
  }
}
```

### GridView 网格布局

|        名称        |                             类型                             |                 说明                  |
| :----------------: | :----------------------------------------------------------: | :-----------------------------------: |
|  scrollDirection   |                             Axis                             |               滚动方法                |
|      padding       |                      EdgeInsetsGeometry                      |                内边距                 |
|      resolve       |                             bool                             |             组件反向排序              |
|  crossAxisSpacing  |                            double                            |         水平子Widget之间间距          |
|  mainAxisSpacing   |                            double                            |         垂直子Widget之间间距          |
|   crossAxisCount   |                    int 用在GridView.count                    |           一行的Widget数量            |
| maxCrossAxisExtent |                  double 用在GridView.extent                  |         横轴子元素的最大长度          |
|  childAspectRatio  |                            double                            |           子Widget宽高比例            |
|      children      |                                                              |                  []                   |
|    gridDelegate    | SliverGridDelegateWithFixedCrossAxisCount   SliverGridDelegateWithMaxCrossAxisExtent | 控制布局 主要用在GridView.builder里面 |

```dart
import 'package:flutter/material.dart';
import './data/newsData.dart';
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const myList2()
    )
  ));
}

class myList extends StatelessWidget {
  const myList({super.key});

  List<Widget> _initData () {
    List<Widget> newList = [];
    for (var i = 0; i < 20; i++) {
      newList.add(Container(
          alignment: Alignment.center,
          decoration: const BoxDecoration(
            color: Colors.blue,
          ),
          child: Text(
            '第$i个元素',
            style: const TextStyle(
              color: Colors.white
            ),
          ),
      ));
    }
    return newList;
  }

  @override
  Widget build(BuildContext context) {
    // return GridView.count(
    //   padding: const EdgeInsets.all(10),
    //   crossAxisSpacing: 10,
    //   mainAxisSpacing: 10,
    //   crossAxisCount: 3, // 一行多少个
    //   children: _initData(),
    // );
    return GridView.extent(
      padding: const EdgeInsets.all(10),
      crossAxisSpacing: 10,
      mainAxisSpacing: 10,
      maxCrossAxisExtent: 100, // 元素最大宽度
      children: _initData(),
    );
  }
}

// 循环处理数据

class myList2 extends StatelessWidget {
  const myList2({super.key});

  List<Widget> _initData () {
    var newArr = baseDataList.map((e) {
      return Container(
        decoration: BoxDecoration(
          border: Border.all(
            color: Colors.black38
          )
        ), 
        child: Column(
          children: [
            Image.network(e['headImg']),
            const SizedBox(height: 20,),
            Text(e['robotName'])
          ],
        ),  
      );
    });

    return newArr.toList();
  }

  @override
  Widget build(BuildContext context) {
    return GridView.count(
      crossAxisCount:  2,
      crossAxisSpacing: 10,
      mainAxisSpacing: 10,
      childAspectRatio: 0.8, // 宽高比
      padding: const EdgeInsets.all(10),
      children: _initData()
    );
  }
}

// 循环处理数据2

class myList3 extends StatelessWidget {
  const myList3({super.key});

  @override
  Widget build(BuildContext context) {
    return GridView.builder(
      padding: const EdgeInsets.all(10),
      gridDelegate: const SliverGridDelegateWithFixedCrossAxisCount(
        crossAxisCount:  2,
        crossAxisSpacing: 10,
        mainAxisSpacing: 10,
        childAspectRatio: 0.8, // 宽高比
      ),
      itemCount: 2,
      itemBuilder: (BuildContext context, int index) {
        return Container(
          decoration: BoxDecoration(
            border: Border.all(
              color: Colors.black38
            )
          ), 
          child: Column(
            children: [
              Image.network(baseDataList[index]['headImg']),
              const SizedBox(height: 20,),
              Text(baseDataList[index]['robotName'])
            ],
          ),  
        );
      },
    );
  }
}

```

### Column、Row、Flex、Expanded

| 属性               | 说明           |
| ------------------ | -------------- |
| mainAxisAlignment  | 主轴的排列顺序 |
| crossAxisAlignment | 次轴的排列顺序 |
| children           | 组件子元素     |

- **`Column`和`Row`代表的是行与列 上面是他们的属性值**
- **他们继承自`Flex`**
- **`Expanded`只能写在他们三个的子元素中，他有一个属性`flex` 可以指定这个元素占总宽(高)度的几份**
- **`double.infinity` 和 `double.maxFinite`可以让当前元素的width 或者height 达到父元素的尺寸**

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const MyList()
         // const myHomePage()
    )
  ));
}

class MyList extends StatelessWidget {
  const MyList({super.key});

  @override
  Widget build(BuildContext context) {
    return ListView(
      padding: const EdgeInsets.all(10),
      children: [
        Container(
          width: double.infinity,
          height: 200,
          margin: const EdgeInsets.fromLTRB(0, 0, 0, 20),
          decoration: const BoxDecoration(
            color: Colors.black
          ),
        ),
        Row(
          children: [
            Expanded(
              flex: 2,
              child: SizedBox(
                height: 210,
                child: Image.network(
                  'https://lctgame2-1313068348.cos.ap-guangzhou.myqcloud.com/fund-game/user/25621425337466884.jpg',
                  fit: BoxFit.cover,
                )
              )
            ),
            Expanded(
              flex: 1,
              child: Column(
                children: [
                  Container(
                    margin: const EdgeInsets.fromLTRB(10, 0, 0, 0),
                    height: 100,
                    width: double.infinity,
                    child: Image.network(
                      'https://lctgame2-1313068348.cos.ap-guangzhou.myqcloud.com/fund-game/user/25621424704126976.jpg',
                      fit: BoxFit.cover,
                    ),
                  ),
                  Container(
                    margin: const EdgeInsets.fromLTRB(10, 10, 0, 0),
                    height: 100,
                    width: double.infinity,
                    child: Image.network(
                      'https://lctgame2-1313068348.cos.ap-guangzhou.myqcloud.com/fund-game/user/25621419775819777.jpg',
                      fit: BoxFit.cover,
                    ),
                  ),
                ],
              )
            )
          ],
        )
      ],
    );
  }
}

```

### Stack、Align、positioned

- **`Stack`就是堆叠的意思，可以通过结合`Align`和`Positioned`来实现页面的定位布局**
- **`Align`组件可以调整子组件的位置，`Stack`组件中结合`Align`组件也可以控制每个子元素的显示位置**
- **`Positioned`组件可以控制每个子元素的显示位置，`weight`和`height`组件的高度和宽度必须是固定值，不能使用`double.Infitify`**
- **`Positioned`在定位的时候，如果父级的`Stack`上面没有父级的话，那会相当于整个页面定位，如果有父级，如`Container`或者`SizeBox`就会相对于他们进行定位。**
- 使用`final size = MediaQuery.of(*context*).size;`获取屏幕的长度和宽度

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MaterialApp(
      home:
          Scaffold(appBar: AppBar(title: const Text('标题栏')),
              body: //myHomePage()
                    const myHomePage2()
              )));
}

class myHomePage extends StatelessWidget {
  myHomePage({super.key});

  List<Widget> _listData = [];
  List<Widget> _addArr() {
    for (var i = 0; i < 20; i++) {
      _listData.add(ListTile(
        title: Text('这是第$i个组件'),
      ));
    }
    return _listData;
  }

  @override
  Widget build(BuildContext context) {
    // 获取屏幕的宽度 和高度
    final size = MediaQuery.of(context).size;

    return Stack(
      children: [
        ListView(
          padding: const EdgeInsets.only(top: 50),
          children: _addArr(),
        ),
        Container(
            color: Colors.black,
            width: size.width,
            height: 50,
            child: const Stack(
              children: [
                Positioned(
                    child: Center(
                  child: Text('定位', style: TextStyle(color: Colors.white)),
                ))
              ],
            )),
      ],
    );
  }
}

class myHomePage2 extends StatelessWidget {
  const myHomePage2({super.key});

  @override
  Widget build(BuildContext context) {
    return Container(
      color: Colors.red,
      child: const Align(
        // alignment: Alignment.center,
        alignment: Alignment(0,0), // 也可以直接传值
        child: Text('123', style: TextStyle(
          color: Colors.yellow
        ),),
      ),
    );
  }
}


```

### Card、AspectRatio

- **`AspectRatio`的作用是根据设置调整子元素child的宽高比**
- **`AspectRatio`首先会在布局限制条件允许的范围内尽可能的扩展，`Widget`的高度是由宽度和比例决定的**
- **Card是卡片组件块，Card具有圆角和阴影**

| 属性         | 说明                                          |
| ------------ | --------------------------------------------- |
| elevation    | 阴影值的深度                                  |
| color        | 背景颜色                                      |
| margin       | 外边距                                        |
| shadowColor  | 阴影颜色                                      |
| clipBehavior | 内容溢出的剪切方式                            |
| Shape        | Card的阴影效果 实现类是RoundedRectangleBorder |

```dart
import 'package:flutter/material.dart';
import './data/newsData.dart';
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const myHomePage()
    )
  ));
}

class myHomePage extends StatelessWidget {
  const myHomePage({super.key});

  List<Widget> _initData () {
    var newList = baseDataList.map((e){
      return Card(
        margin: const EdgeInsets.all(10),
        shadowColor: Colors.black,
        elevation: 20,
        shape: RoundedRectangleBorder(
          borderRadius: BorderRadius.circular(20)
        ),
        child: Column(
          children: [
            AspectRatio(
              aspectRatio: 16/9,
              child: Image.network(e['headImg']),
            ),
            ListTile(
              leading: ClipOval(
                child: Image.network(
                  e['headImg'],
                  fit: BoxFit.cover,
                  width: 40,
                  height: 40,
                ),
              ),
              title: Text(e['robotName']),
              subtitle: Text(e['createTime']),
            )
          ],
        ),
      );
    });

    return newList.toList();
  }

  @override
  Widget build(BuildContext context) {
    return ListView(
      children: _initData(),
    );
  }
}
```

### 按钮组件

| 属性名称          | 值                                                           |
| ----------------- | ------------------------------------------------------------ |
| *foregroundColor* | 文本颜色                                                     |
| *backgroundColor* | 按钮的颜色                                                   |
| shadowColor       | 阴影颜色                                                     |
| elevation         | 阴影的范围，值越大，范围越大                                 |
| padding           | 内边距                                                       |
| shape             | 按钮的形状*shape*: MaterialStatePropertyAll(RoundedRectangleBorder(*borderRadius*: BorderRadius.circular(20) *//圆角*)), |
| side              | 设置边框MaterialStateProperty.all(const BorderSide(*width*: 1, *color*: Colors.red) *//边框*) |

```dart
import 'package:flutter/material.dart';
import './data/newsData.dart';
void main() {
  runApp(MaterialApp(
    home: Scaffold(
      appBar: AppBar(title: const Text('标题栏')),
      body: const MyBtn()
    )
  ));
}

class MyBtn extends StatelessWidget {
  const MyBtn({super.key});

  @override
  Widget build(BuildContext context) {
    return Column(
      children: [
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          children: [
            ElevatedButton(
              onPressed: null,
              style: ButtonStyle(
                foregroundColor: MaterialStateProperty.all(Colors.yellow),// 按钮字体颜色
                backgroundColor: MaterialStateProperty.all(Colors.red), // 按钮背景颜色
              ),
              child: const Text('普通按钮'),
            ),
            TextButton(
              onPressed: () {
                print('这里是点击事件！');
              },
              child: const Text('文字按钮'),
            ),
            OutlinedButton(
              onPressed: () {
                print('这里是点击事件！');
              },
              child: const Text('带边框的按钮'),
            ),
            // 可点击的ICON按钮，没有文字，默认没有背景
            const IconButton(onPressed: null, icon: Icon(Icons.ac_unit_sharp))
          ],
        ),
        Row(
          mainAxisAlignment: MainAxisAlignment.spaceAround,
          children: [
            // 带图标的按钮 以上按钮都有一个Icon参数，可以创建带图标的按钮
            ElevatedButton.icon(
              onPressed: null,
              icon: const Icon(Icons.send),
              label: const Text('发送')
            ),
            // 按钮的宽高，通过外面嵌套父级来指定宽高
            const SizedBox(
              width: 100,
              height: 50,
              child: ElevatedButton(
                onPressed: null,
                style: ButtonStyle(
                  foregroundColor: MaterialStatePropertyAll(Colors.white),
                  backgroundColor: MaterialStatePropertyAll(Colors.blue)
                ),
                child: Text('大按钮'),
              ),
            ),
            // 自适应按钮 通过外面嵌套 Expanded 来实现

            // 圆角按钮
            ElevatedButton(
              onPressed: null,
              style: ButtonStyle(
                shape: MaterialStatePropertyAll(
                  RoundedRectangleBorder(
                    borderRadius: BorderRadius.circular(20) //圆角
                  )
                ),
                side: MaterialStateProperty.all(
                  const BorderSide(width: 1, color: Colors.red) //边框
                )
              ),
              child: const Text('圆角按钮')
            )
          ],
        )
      ],
    );
  }
}

```

