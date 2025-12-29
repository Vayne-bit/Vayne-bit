# Dart语言基础

## 基础内容

### 入口 main方法

```dart
// 可以有返回值
main() {
  print('hello world');
}

// 没有返回值
void main2() {
  print('hello world2');
}
```

### 变量

- **dart可以不预设定义类型，自动会类型推断**
- **也就是说可以使用 `var`关键字来定义，也可以通过直接声明类型来定义**
- **命名规则与其他语言类似**

```dart
var a = 1;
String str = '123';
int i = 3;
```

### 常量

- **`final`和`const`修饰符**
- **`final`可以开始不赋值，只能赋值一次，重要的是他是运行时常量，并且是惰性初始化，即在运行时第一次使用前才会初始化**
- **`const`值不变，一开始就要赋值**

```dart
main() {
  // const 
  const PI = 3.14;
  print(PI);
  
  const NOW_TIME = new DateTime.now(); // 会报错
  print(NOW_TIME);

  // final 
  final PI = 3.14;
  print(PI);
  
  final NOW_TIME = new DateTime.now(); // 不会报错 因为惰性初始化
  print(NOW_TIME);
}
```

### 数据类型

#### String

```dart
// String
// '' 和 "" 作用是一样的
var str = '123';
String str2 = "456";
print(str2);
print(str);

// 但是 ''' ''' 或者  """ """ 包裹的内容可以进行换行

String str3 = '''123
  2134352
  ''';
print(str3);


// 字符串的拼接
String str4 = 'hello';
String str5 = 'world';

print('$str4 $str5');
print(str4 + ' ' + str5);
```

#### Number

```dart
// Number
// int 整型
int a = 123;
print(a);

// double 浮点型
double b = 24.4;
print(b);

// 运算符
// 与其他语言一样  + - * /
int a = 13;
int b = 5;
print(a % b); // 3 取余
print(a ~/ b); // 2 取整

// 运算符  ??=  没有初始值 才会赋值 不然不会赋值
var a = 10;
a ??= 20;
print(a);// 10

var b;
b ??= 20;
print(b); // 20

// ??  ??前面的值如果有 就赋值，如果没有 就赋值??后面的值
var a;
var b = a ?? 20;
print(b); // 20

var c = 30;
var d = c ?? 40;
print(d); // 30 
```

#### Bool

```dart
// bool
bool b1 = true;
bool b2 = false;
print(b1);
print(b2);

// if else
var n1 = 123;
var n2 = '123';

// 结果为false 因为dart里不会转换类型
if (n1 == n2) {
	print(true);
} else {
	print(false);
}
```

#### List（数组）

```dart
// List(数组)

// 第一种创建方式 可以存放任意的数组类型 可以增加内容
var arr1 = ['123', 444];
print(arr1);
print(arr1.length); // 2
arr1.add(true);
print(arr1[2]); // true
print(arr1.length); // 3

// 第二种创建方式，只能存放指定类型的数据 可以增加内容 
var arr2 = <String>['aaa', 'bbb', 'ccc'];
print(arr2); // [aaa, bbb, ccc]
arr2.add('sdji');
print(arr2[3]); // sdji

// 第三种创建方式, 指定长度 不可以增加内容，可以指定类型，但是也有类型推导
// filled(这个数组的指定长度， 这个数组的内容填充值)
// var arr4 = List.filled(3, ''); 如果不指定类型，会根据填充值进行类型推导
var arr4 = List<int>.filled(3, 0);
print(arr4); // [0, 0, 0]
arr4[1] = 3;
print(arr4); // [0, 3, 0]
// arr4.add(44); //会报错 不能修改长度
```

#### Map（对象）

```dart
// Map(对象)

// 第一种创建方式
// key 要被 '' 或者 "" 包裹，不然会报错
var m1 = {
  "name": 'zSan',
  "age": 20,
  'hobby': ['11', 22, true]
};
print(m1); // {name: zSan, age: 20, hobby: [11, 22, true]}

// 打印或者赋值的时候 不能用 . 只能用 ['key']
print(m1['name']); // zSan
m1['age'] = 123;
print(m1['age']); // 123

// 第二种创建方式

var m2 = new Map();
m2['name'] = 'asd';
m2['age'] = 555;

print(m2); // {name: asd, age: 555}
```

#### is（判断数据类型）

```dart
// is 判断数据类型
var a = 123;
var str = '123';

print(a is int); // true
print(str is int); // false
```

#### 类型转换

```dart
var a = '123';
//  String => number  parse方法 
// 最好使用 double 不然浮点型容易报错
print(double.parse(a) is double); // true

// Number => String toString方法
int b = 213;
print(b.toString() is String); // true

// isEmpty 判断是否String类型的值为空
var c = '';
print(c.isEmpty); // true

// isNaN 判断这个数字是不是NaN
var d = 0/0;
print(d.isNaN); // true
```

### List常用属性和方法

```dart
// 常用的属性和方法
  List arr = ['123', '456'];

// 属性
  // length 查看数组的长度
  print(arr.length); // 2

  // isEmpty 查看数组是否为空
  print(arr.isEmpty); // false

  // isNotEmpty 查看数组是否不为空
  print(arr.isNotEmpty); // true

  // reversed 数组翻转
  print(arr.reversed); // (456, 123)
  // 翻转之后需要再转化为数组
  // toList() 方法 转化为数组类型
  print(arr.reversed.toList()); // [456, 123]


// 方法
  List arr2 = ['a'];

  // add() 添加一个元素
  arr2.add('b');

  // addAll() 拼接数组
  arr2.addAll(['c','d']);

  // indexOf() 查找 找不到返回 -1
  print(arr2.indexOf(6)); // -1

  // // remove() 删除 具体值
  arr2.remove('b');

  // // removeAt() 删除 索引值
  arr2.removeAt(1);

  // fillRange(修改起始位置，修改值的结束位置，替换的值) 如果不给替换值，那么就是null
  arr2.fillRange(1, 3, 'ccc');
  print(arr2); // [a, ccc, ccc, d]

  // insert(index, value) 指定位置之前插入一个值
  arr2.insert(1, 'sad');

  // insert(index, list) 指定位置之前插入多个值
  arr2.insertAll(1, ['aa', 'bb']);

  // toList() 其他类型转化为List

  // join() List转化为字符串

  // split() 字符串转化为 List
```

### Map常用的属性和方法

```dart
  var obj = {
    "name": '123',
    "age": 456
  };

// 常用属性

  // keys 获取所有的key值
  print(obj.keys); // (name, age)

  // value 获取所有的value值
  print(obj.values); // (123, 456)

  // isEmpty 查看map是否为空

  // isNotEmpty 查看map是否不为空

// 常用方法

   var obj2 = {
    "name": '123',
    "age": 456
  };

  // addAll({}) 拼接对象
  obj2.addAll({
    "sex": 'man',
    "weight": 44
  });

  // remove(key) 删除指定key的数据
  obj2.remove('sex');

  // containsKey 根据指定key判断 对象内有没有对应的key
  print(obj2.containsKey('name')); // true

  // containsValue 根据指定Value判断 对象内有没有对应的Value
  print(obj2.containsValue('123')); // true
```

### Map List 常用循环方法

```dart
// 常用方法可以适用于 List Set Map
  // 只是在方法的回调函数中,Map会有两个参数 key&value List和Set只有value

  var arr = [1,2,3,4,5];
  var obj = {
    "name": '123',
    "age": 444
  };
  // forEach() 
  arr.forEach((value) {
    print(value);
  });

  obj.forEach((key, value) {
    print('$key -- $value');
  });
  

  // map() 循环处理，返回一个新数组
  var newArr = arr.map((e) {
    return e * 2;
  });

  // where() 循环处理，筛选出符合条件的数据 返回一个新数组

  var newArr2 = arr.where((e) {
    return e > 2;
  });
  print(newArr2.toList());


  // any() 循环处理，只要数组有一个满足条件就返回true

  // where() 循环处理，数组内全部满足条件才会返回true
```

## 函数、类

### 函数

- **定义可选参数和命名参数的时候，如果没有提供一个默认值也没有使用`required`标记的话，那么那么它一定可空的类型，因为他们的默认值会是 `null`**
- **在可选参数中，声明的参数如果没有默认值的话 要 `int?` 或者 `double?` 来声明**
- **不然会报错，因为声明可选参数的默认值是`null` `int?`代表可空的整型，可以是`null` 也可以是个整型**

```dart
  // 自定义方法的格式
  /*
      返回类型 方法名 (参数1，参数2， 。。。) {
        方法体
        return 返回值;
      }
   */
  int getNum() {
    return 1;
  }


  // 定义参数的数据类型

  int sumNum(int n) {
    int total = 0;
    for (var i = 0; i <= n; i++) {
      total += i;
    }
    return total;
  }
  print(sumNum(100));


  // 默认参数与可选参数
  // 可选参数使用[]包裹即可
  // 在可选参数中，声明的参数如果没有默认值的话 要 int? 或者 double? 来声明
  // 不然会报错，因为声明可选参数的默认值是null int?代表可空的整型，可以是null 也可以是个整型
  void getInfo(String name, [String sex = '男', int? age]) {
    print('$name-$sex-$age');
  }
  getInfo('zs','' , 12);

  // 命名参数，使用{} 定义
  // 在调用时，传入的参数 需要传入 key: value 形式 而且key要与形参相同
  void getInfo2(String name, {String sex = '男', int? age}) {
    print('$name-$sex-$age');
  }
  getInfo2('zs', sex: '213', age: 12);
```

### 类

- **面向对象变成的三个特性：封装、继承、多态**
  - 封装：**把客观事实封装成抽象的类**
  - 继承：**例如a继承了b，a就能直接使用b已将存在的方法和属性**
  - 多态：**允许将子类类型的指针赋值给父类类型的指针，同一个函数调用会有不同的效果**
- **Dart里所有的东西都是对象，所有对象都继承自Object类**
- **Dart是一门使用类和单继承的面向对象语言，所有对象都是类的实例，都是Object的子类**

#### **构造函数**

- #### 构造函数不被继承

  - 子类不会继承父类的构造函数，如果子类没有声明构造函数，那么只会有一个默认无参数的构造函数。

- #### 默认构造函数

  - 如果你没有声明构造函数，那么 Dart 会自动生成一个无参数的构造函数并且该构造函数会调用其父类的无参数构造方法。

```dart
// 创建类
class Person {
  // 类的属性
  String? name;
  int? age;

  // 构造函数 默认构造函数
  Person(String? name, int? age) {
    // 被实例化的时候可以触发
    this.name = name;
    this.age = age;
  }
  // 构造函数的语法糖
  // 构造中初始化的参数可以用于初始化非空或 final 修饰的变量，它们都必须被初始化或提供一个默认值。
  // Person(this.name, this.age);


  // 命名构造函数
  Person.now() {
    print('now');
  }


  // 类的方法
  void say() {
    print('$name-$age');
    // 或者
    print('${this.name}-${this.age}');
  }
}

main() {
  // 实例化
  Person p1 = new Person.now();
  p1.say();
}
```

**可以把类单独抽离成一个文件 然后在需要使用的文件内用 `import '路径'`引入类就可以使用**

#### 私有属性或者方法

**定义私有方法或者属性 是在方法名或属性名前面添加 `_` 关键字**

**定义私有方法或者属性的类，必须把类单独抽离出一个文件，否则无效。**

```dart
// 单独的类文件
class Person {
  String _name = '私有属性';
  int age = 0;

  void say() {
    print('$_name'); // 虽然不能直接访问，但是可以根据公有方法访问到
  }
}


// 主入口的文件
// 引入类
import 'dart/12.dart';

main() {
  // 实例化
  Person p1 = new Person();
  p1.say(); // 可以打印出 ‘私有属性’ 通过公有方法 访问到了 私有属性
  // print(p1._name); // 报错 访问不了私有属性
}
```

### 静态属性、方法

- **使用 `static`关键字来声明静态方法或者属性**
- **静态方法不能访问非静态成员，非静态方法可以访问静态成员**

```dart
class Person{
  static String name = 'zs';
  static void say() {
    print('$name');
  }
}

main() {
  // 静态方法和属性不能通过实例化的方式来访问
  // Person p1 = new Person();
  // p1.say();

  // 直接调用即可
  print(Person.name);
  Person.say();
}
```

### 操作符

```dart
// is  类型判断 判断变量是否属于这个类
p is Person;

// ..级联操作
Person p1 = new Person('zs', 10);
// 原代码
p1.name = 'ls';
p1.age = 20;
p1.say(); // ls-20

// ..链式调用语法糖代码
p1..name = 'ww'
  ..age = 30
  ..say();// ww-30
```

### 继承

```dart
class Person{
  String name = '';
  int age = 0;

  Person(this.name, this.age);

  void say() {
    print('$name-$age');
  }
}

// 通过extend关键字实现继承
class ZS extends Person{
  String sex = '男';

  // super关键字代表的是父级的属性
  ZS(super.name, super.age, this.sex); // 自己的属性
  // 另外一种写法   :super 代表把父级的属性给子级
  // ZS(String name, int age, String sex) : super(name, age);

  void sonSay() {
    // 调用父级的方法
    super.say();
    // 调用自己的方法
    say();
  }
  // 重写父类的方法
  @override
  void say() {
    print('$name-$age-$sex');
  }
}


main() {
  Person p1 = new Person('dd',  66);
  p1.say(); // dd-66

  ZS z1 = new ZS('dsad', 777, '女');
  z1.say(); // dsad-777-女
  z1.sonSay(); // dsad-777     dsad-777-女
}
```

### 抽象类

- **抽象类通过`abstract` 关键字定义**
- **Dart中的抽象方法不能用 `abstract` 声明，Dart中没有方法体的方法被称之为抽象方法。**
- **如果子类要继承抽象类那么必须要实现抽象类里面的抽象方法**
- **如果把抽象类当做接口实现的话，必须得实现抽象嘞里面定义的所有属性和方法。**
- **抽象类不能被实例化，只有继承他的子类可以**

```dart
abstract class Person{
  say(); // 抽象方法
  say2() {
    // 具体方法
    print(123);
  }
}

class Son extends Person{
  @override
  void say() {
    print('son');
    // 重写了say 方法
  }

}

main() {
  // var p1 = new Person(); // 不能实例化
  var s1 = new Son();
  s1.say();
  s1.say2();
}
```

### 多态

**允许将子类类型的指针赋值给父类类型的指针，同一个函数调用会有不同的效果**

**子类的实例赋值给父类的引用**

**多态就是父类定义一个方法不去实现，让继承他的子类去实现，每个子类都有不同的表现。**

```dart
abstract class Animal{
  eat();
}

class Dog extends Animal {
  @override
  eat() {
    print('dog eat');
  }

  run() {
    print('run');
  }
}

class Cat extends Animal {
  @override
  eat() {
    // TODO: implement eat
    print('cat eat');
  }

  run() {
    print('run');
  }
}

main() {
  Animal d1 = new Dog();
  d1.eat();
  // d1.run(); 调用不了run方法，因为是 子类的实例赋值给父类的引用
  Animal c1 = new Cat();
  c1.eat();
}
```

### 接口

- **dart的接口没有`interface`关键字定义接口，而是普通类或者抽象类都可以作为接口被实现**
- **需要使用`implements`关键字实现**
- **如果实现的类是普通类，会将普通类和抽象类中的属性和方法需要覆写一遍**
- **因为抽象类可以定义抽象方法，普通类不可以，所以要实现像 Java接口那样的方式，一般会使用抽象类，建议使用抽象类定义接口**

- **`extends` 抽象类 和 `implements`的区别**
  - **如果要复用抽象类里面的方法，并且要用抽象方法约束子类的话就用 `extends`继承抽象类**
  - **如果只是把抽象类当做标准的话就用 `implements`实现抽象类**

```dart
abstract class Animal{
  String name = '';
  eat();
  run();
}

class Dog implements Animal {
  // 需要覆写所有的属性和方法
  @override
  String name = '';
  
  Dog(this.name);

  @override
  eat() {
    print('$name-dog eat');
  }

  run() {
    print('run');
  }
}

class Cat extends Animal {
  // 需要覆写所有的属性和方法
  @override
  String name = '';

  @override
  eat() {
    print('cat eat');
  }

  run() {
    print('run');
  }
}

main() {
  Dog d1 = new Dog('dd');
  d1.eat();
  d1.name = '22';
  d1.eat();
}
```

### Mixins

- **可以使用`Mixins`来实现多继承的功能**
- **作为`Mixins`的类 不能使用`class`关键字来声明，要使用`Mixins`关键字声明**
- **作为`Mixins`的类只能继承自Object，不能继承其他类**
- **作为`Mixins`的类不能有构造函数**
- **一个类可以`Mixins`多个`Mixins`类，关键字是`with`**
- **`Mixins`不是继承，也不是接口，而是一种全新的特性**

```dart
class Person {
  void run () {
    print('run Person');
  }
}

mixin A {
  String name = '';

  void prA() {
    print('AAAAAA $name');
  }
  void run () {
    print('run a');
  }
}

mixin B {

  void prB() {
    print('BBBBB');
  }
  void run () {
    print('run b');
  }
}
// 这样写 既继承了 Person的属性和方法，还mixin了A，B的属性和方法
class C extends Person with A,B {

}

main() {
  C c1 = new C();
  c1.name = '222';
  c1.prA(); // AAAAAA 222
  c1.prB(); // BBBBB
  c1.run(); // run b 三个都有方法，谁在最后 打印谁
}
```

### 泛型

**泛型就是解决类、接口、方法的复用性，以及对不特定数据类型的支持（类型校验）**

```dart
// 泛型方法
// T代表任意类型，是在使用的时候可以指定类型
getString<T> (T value) {
  print(value);
}
// 指定为String类型，在使用的时候只能传入String类型的数据
getString2<String> (String value) {
  print(value);
}

// 泛型类
// 在实例化的时候指定类型，然后里面的方法的参数 T 也是使用在实例化时候指定的类型
class PrintTxt<T> {
  void p2(T value) {
    print(value);
  }
}

// 泛型接口

abstract class Person<T> {
  getName(T key);
}

class Alan<T> implements Person<T> {
  @override
  getName(T key) {
    print(key);
  }
}


main() {
  // 如果在调用的时候不指定类型，那么就是任意类型都可以作为参数
  getString<int>(2);
  getString2('213');

  // 泛型类
  PrintTxt p1 = new PrintTxt<int>();
  p1.p2(123); // 123
  // p1.print('123'); // 报错

  // 泛型接口
  Alan a1 = new Alan<String>();
  a1.getName('123'); // 123
  // a1.getName(123); // 报错

}
```

### 远程库

- **自定义的库 直接使用 import关键字 和路径引入即可使用**

- **系统内置的库**
  - `import 'dart:math'`
  - `import 'dart:io'`
- **Pub包管理中的库**
  - https://pub.dev/packages
    - 需要创建一个pubspec.yaml
    - 配置项目名称（name）、项目描述（description）
    - dart pub get命令装包

```dart
import 'dart:convert' as convert;

// as 代表重命名，包冲突的时候也可以用as
import 'package:http/http.dart' as http;

void main(List<String> arguments) async {
  // This example uses the Google Books API to search for books about http.
  // https://developers.google.cn/books/docs/overview
  var url =
      Uri.https('www.googleapis.com', '/books/v1/volumes', {'q': '{http}'});

  // Await the http get response, then decode the json-formatted response.
  var response = await http.get(url);
  if (response.statusCode == 200) {
    var jsonResponse =
        convert.jsonDecode(response.body) as Map<String, dynamic>;
    var itemCount = jsonResponse['totalItems'];
    print('Number of books about http: $itemCount.');
  } else {
    print('Request failed with status: ${response.statusCode}.');
  }
}
```

**部分导入、延迟加载**

```dart
// 只导入需要的部分 show 关键字
import 'dart:math' as Math show min;
main() {
  print(Math.min(12, 2));
  // Math.max(); 报错
}



// 隐藏不需要的部分 hide 关键字
import 'dart:math' as Math hide min;
main() {
  print(Math.max(12, 2));
  // Math.min(); 报错
}

// 延迟加载
// 懒加载,用的时候才会加载
// 使用deferred as 关键字指定
import 'package:deferred/hello.dart' deferred as hello;

// 使用的时候 需要用loadLibrary() 方法加载
greet() async{
  await hello.loadLibrary();
  hello.printName();
}
```

### 特性：空安全

```dart
// ? 可空类型
// 如果在类中定义属性没有初始化，或者初始化之后赋值为null 均会报错
// 也可以在方法中定义 方法名? 这样方法就可以返回null  参数也是一样的
int? age; // 类中这样就不会报错
int? age = 2;
age = null; // 需要在声明的时候添加 int? 才不会报错


// !类型断言
String? str = '123';
str = null;
print(str.length); // 正常情况下编译不通过
print(str!.length); // 可以通过，表示 str 有值的话算长度，是null的话会抛出错误，可以被try catch捕获

// late 关键词
// 代表延迟初始化，用于在类中定义属性时候
late String name;


// required 关键字 代表必填， 在方法的具名参数中，参数需要初始化，或者使用required 定义
// required定义的话 这个参数就是必填参数
String prName({required int age,String name= 'zs'}){}
```

### 常量构造函数

- **常量构造函数需要以`const`关键字修饰**
- **`const`构造函数必须用于成员变量都是`final`的类**
- **如果实例化时不加`const`修饰符，即便调用的是常量构造函数，实例化对象也不是常量实例化对象**
- **实例化常量构造函数的时候，多个地方创建这个对象，如果传入的值相同，只会保留一个对象的内存地址。**
- **`Flutter`中`const`修饰不仅仅是节省组件构建时候的开销，在需要重新创建组件的时候不会重新构建`const`组件**

```dart

class Container{
  final int width;
  final int height;
  const Container({required this.width, required this.height});
}
main() {
  // identical方法用于查看两个对象使用的是不是同一块内存地址
  var c1 = new Container(width: 100, height: 120);
  var c2 = new Container(width: 100, height: 120);
  print(identical(c1, c2)); // false

  var c3 = const Container(width: 100, height: 120);
  var c4 = const Container(width: 100, height: 120);
  print(identical(c3, c4)); // true

  var c5 = const Container(width: 100, height: 120);
  var c6 = const Container(width: 120, height: 120);
  print(identical(c5, c6)); // false
}
```

