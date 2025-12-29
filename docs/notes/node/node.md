# Node.js基础

## 基础内容

### fs模块

- fs模块主要用于文件的创建，删除，移动，重命名，写入文件，读取文件

  #### 写入文件

```javascript
const fs = require('fs')

// 1.写入文件
// (异步) fs.writeFile(文件名，要写入的内容，[可选配置]，回调函数)
fs.writeFile('./1.txt', '123123', () => {
  console.log(1)
})

// (同步) fs.writeFileSync(文件名，要写入的内容，[可选配置])
fs.writeFileSync('./1.txt', '123123')

// 2.追加写入文件
// (异步) fs.appendFile(文件名，要写入的内容，[可选配置]，回调函数)
fs.appendFile('./1.txt','\r\n789789', (err) => {
  console.log(err)
})

// (同步) fs.appendFileSync(文件名，要写入的内容，[可选配置])
fs.appendFileSync('./1.txt', '123123')

// 3.流式写入（适合于大文件写入，或者一个文件多次写入的场景）
// 创建流通道
let ws = fs.createWriteStream('./2.txt')

// 写入
ws.write('123\r\n')
ws.write('456\r\n')
ws.write('789\r\n')

// 关闭流通道
ws.close()
```

#### 读取文件

```javascript
// 读取文件
// （异步读取）fs.readFile(文件路径[,可选配置], 回调函数)
fs.readFile('./2.txt', (err, data) => {
  console.log(data.toString())
})

// （同步读取）fs.readFileSync(文件路径[,可选配置])
let data = fs.readFileSync('./2.txt')
console.log(data.toString())

// 流式读取
// 创建对象
let crs = fs.createReadStream('./2.txt')

// 绑定 data 事件，即每次请求一块内容就返回一次
crs.on('data', chunk => {
  console.log(chunk)
})

// 绑定 end 事件，请求完成后会调用
crs.on('end', () => {
  console.log('end')
})
```

#### 复制文件

- **推荐使用流式复制的方法，因为更节省内存空间**

```javascript
// 复制文件
// 其实就是 先读取 再复制

// 1.普通复制
let data = fs.readFileSync('./2.txt')

fs.writeFileSync('./2-1.txt', data)

// 2.流式复制

let cws = fs.createWriteStream('./2-2.txt')

let crs = fs.createReadStream('./2.txt')

crs.on('data', chunk => {
  cws.write(chunk)
})

crs.on('end', () => {
  console.log('复制成功！')
})
```

#### 文件重命名&移动

```javascript
// 文件的重名名和移动

// 本质上重命名也是一种移动，所以是一样的方法
// （异步）fs.rename(旧路径，新路径，回调函数)
fs.rename('./2.txt', './1.txt', err => {
  if (err) {
    console.log('操作失败！')
    return
  }
  console.log('操作成功！')
})

// （同步）fs.renameSync(旧路径，新路径)
fs.renameSync('./2.txt', '../2.txt')
```

#### 文件删除

```javascript
// 文件删除

// fs.unlink(文件路径, 回调函数)， 同步版本 fs.unlinkSync(文件路径)
fs.unlink('./2 copy.txt', err => {
  console.log(err)
})

// fs.rm(文件路径, 回调函数)， 同步版本 fs.rmSync(文件路径) 
// node-version >= 14.4
fs.rm('./2 copy.txt', err => {
  console.log(err)
})
```

#### 文件夹的操作

```javascript
// 创建文件夹 fs.mkdir(路径[,可选配置], 回调函数) 同步版本 fs.mkdirSync(路径[,可选配置])
fs.mkdir('./html', err => {
  console.log(err)
})
// 递归创建
fs.mkdir('./a/b/c', {recursive: true}, err => {
  console.log(err)
})


// 读取文件夹 fs.readdir(路径，回调函数) 同步版本fs.readdirSync(路径[,配置])
fs.readdir('../01', (err, data) => {
  console.log(data) // 读取到的是这个文件夹下的文件名称
})

// 删除文件夹 fs.rm(文件路径[,配置], 回调函数)， 同步版本 fs.rmSync(文件路径[,配置]) 
// fs.rmdir&fs.rmdirSync(即将被弃用) 递归删除建议使用 fs.rm & fs.rmSync
// 单个删除好像只能使用fs.rmdir 使用fs.rm删除单个文件目录会报错
fs.rmdir('./111',  err => {
  console.log(err)
})

fs.rm('./a', {recursive: true }, err => {
  console.log(err)
})
```

#### 查看文件状态

```javascript
// 查看文件状态 fs.stat(路径[,可选配置], 回调函数) 同步版本 fs.statSync(路径[,可选配置])
fs.stat('./2.txt', (err, data) => {
  console.log(data) // 里面是该文件或目录的详细信息
  console.log(data.isFile()) // 判断这个资源是不是文件
  console.log(data.isDirectory()) // 判断这个资源是不是目录
})
```

#### 路径问题

```javascript
// 路径问题
// 相对路径的参照物是 当前命令行的目录 而不是这个文件
// 这段代码的意思就是 在当前命令行的目录下创建一个index.html
fs.writeFileSync('./index.html', '123') 

// 解决办法，使用 __dirname + 绝对路径
// __dirname 保存的是 所在文件的所在目录的绝对路径
// 这段代码就是 在当前文件的目录下 创建一个 index.html
fs.writeFileSync(__dirname + '/index.html', '123')
```



### http模块

- 主要用于处理网络请求

  ```javascript
  const http = require('http')
  
  // 创建服务对象
  let server = http.createServer((request, response) => {
    // 设置请求响应体
    response.end('123')
  })
  
  // 监听端口，启动服务
  server.listen(9000, () => {
    console.log('已经启动服务')
  })
  ```


| http.createServer参数的request获取的请求头 |             含义              |
| :----------------------------------------: | :---------------------------: |
|              `request.method`              |        获取请求的方法         |
|               `request.url`                | 只包含url的路径和查询的字符串 |
|           `request.httpVersion`            |       获取http的版本号        |
|             `request.headers`              |        获取http请求头         |



#### 几个注意点

- 响应内容如果是中文乱码解决 

  ```javascript
  response.setHeader('content-type', 'text/html;charset=utf-8')
  ```

- HTTP协议默认端口是80，HTTPS协议默认端口是443， 如果启动的端口是默认端口号的话，在地址输入的时候就不用输入端口号就可以访问。

### Url模块

- 查询请求路径和参数

  ```javascript
  // 旧版 使用url模块查询
  const http = require('http')
  const url = require('url')
  let server = http.createServer((request, response) => {
    // 1.格式化请求体 使用 url.parse
    // 如果第二个参数为true 那么格式化后的 参数parse就是对象，否则就是字符串
    let res = url.parse(request.url, true)
    console.log(res)
    // Url {
    //   protocol: null,
    //   slashes: null,
    //   auth: null,
    //   host: null,
    //   port: null,
    //   hostname: null,
    //   hash: null,
    //   search: '?str=123',
    //   query: [Object: null prototype] { str: '123' },
    //   pathname: '/search',
    //   path: '/search?str=123',
    //   href: '/search?str=123'
    // }
    response.end('123')
  })
  
  // 监听端口，启动服务
  server.listen(9000, () => {
    console.log('已经启动服务')
  })
  
  ```

  ```javascript
  // 新版 使用实例化 URL对象查询
  const http = require('http')
  
  let server = http.createServer((request, response) => {
    // 实例化 URL对象 来获取请求路径和字符串
    let url = new URL(request.url, 'http://localhost')
    console.log(url)
    // URL {
    //   href: 'http://localhost/search?str=123',
    //   origin: 'http://localhost',
    //   protocol: 'http:',
    //   username: '',
    //   password: '',
    //   host: 'localhost',
    //   hostname: 'localhost',
    //   port: '',
    //   pathname: '/search',
    //   search: '?str=123',
    //   searchParams: URLSearchParams { 'str' => '123' },
    //   hash: ''
    // }
    // 获取参数
    console.log(url.searchParams.get('str')) // 123
    response.end('123')
  })
  
  // 监听端口，启动服务
  server.listen(9000, () => {
    console.log('已经启动服务')
  })
  
  ```

- #### **访问静态资源文件**

```JavaScript
const http = require('http')
const fs = require('fs')
let server = http.createServer((request, response) => {
  let { pathname } = new URL(request.url, 'http://localhost')
  // 假如请求的是index.html 那么 pathname就是 /index.html
  // 拼接上当前目录路径 __dirname
  // 这样拼接起来就是文件的路径
  let filePath = __dirname + pathname
  // 异步读取
  fs.readFile(filePath, (err, data) => {
    if (err) {
      response.statusCode = 404
      return
    }

    response.end(data)
  })
})

// 监听端口，启动服务
server.listen(9000, () => {
  console.log('已经启动服务')
})

```

### 网页中的路径URL

- #### 绝对路径

|          形式           |                            特点                            |
| :---------------------: | :--------------------------------------------------------: |
| http://baidu.com/search |        直接向目标资源发送请求，网站外链会用到此形式        |
|   //baidu.com/search    |         与页面URL的协议拼接形成完整的URL再发送请求         |
|         /search         | 与页面URL的协议名、主机名、端口拼接形成完整的URL再发送请求 |

- #### 相对路径

相对路径在发送请求时候需要和当前页面URL进行计算，得到完整的URL再发送请求

例如当前网页的url为`http://www.baidu.com/course/index.html`

|        形式        |               最终URL                |
| :----------------: | :----------------------------------: |
|   ./css/base.css   | http://baidu.com/course/css/base.css |
|     js/app.js      |  http://baidu.com/course/js/app.js   |
|  ../img/logo.png   | http://baidu.com/course/img/logo.png |
| ../../mp4/show.mp4 | http://baidu.com/course/mp4/show.mp4 |

