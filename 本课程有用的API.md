1. path <br>
`path.basename(__filename)` // 获取路径的文件名 <br>
`path.dirname(__filename)` // 路径名（不包含最后的文件名）<br>
`path.extname(__filename)` // 路径文件的扩展名<br>
`path.parse(__filename)` // 创建路径对象，包括路径所有的信息<br>
`path.join(__dirname, 'test','hello.html')`// 路径拼接，第一个数据是当前路径，后面是要拼接的内容<br>

***

2. url<br>
const myUrl = new URL('http://mywebsite.com:8080/hello.html?id=100&status=active')<br>
myUrl.href // 显示完整URL名字<br>
myUrl.href.toString() // 同上<br>
myUrl.host // 根域名，包括端口，mywebsite.com:8080<br>
myUrl.hostname // 根域名,不包括端口，mywebsite.com<br>
myUrl.pathname // url中最后那个文件名，/hello.html<br>
myUrl.search // ?后面的拼接queryParameter，?id=100&status=active<br>
myUrl.searchParams // 把后面的参数格式化，URLSearchParams { 'id' => '100', 'status' => 'active' }<br>
myUrl.searchParams.append('abc','123') // 在原有url上继续拼接query参数，'http://mywebsite.com:8080/hello.html?id=100&status=active&abc=123'<br>
myUrl.searchParams.forEach((value, name) => console.log(`${name}:${value}`)) // 把后面的query参数循环解析出来<br>

***
3. os<br>
os.platform() // 所处的操作系统平台<br>
os.arch() // cpu位数<br>
os.cpus() // 各个CPU的状况<br>
os.freemen() // 剩余存储空间<br>
os.totalmen() // 存储总空间<br>
os.homedir() // 家目录<br>
os.uptime()<br>

***
4. fs<br>
// 当前路径创建空文件夹test222: <br>
`fs.mkdir(path.join(__dirname, '/test222'), error => {
    if (error) throw error;
    console.log('Folder created...');
})`<br>
// 当前路径添加test文件夹，并创建文件hello.txt，并写入内容<br>
`fs.writeFile(
    path.join(__dirname, '/test','hello.txt'),
    'hello world\n',
    error => { 
        if (error) throw error;
        console.log('File written to...');
})`<br>
// 继续上面的内容，append and write 在原文件添加内容<br>
`fs.appendFile(
    path.join(__dirname, '/test', 'hello.txt'),
    'xxxxxxxxxxxx',
    error => {
        if (error) throw error;
        console.log('File append to...');
})`<br>
// 读取文件：<br>
`fs.readFile(path.join(__dirname, '/test', 'hello.txt'), 'utf8',(error, data) => {
    if (error) throw error;
    console.log(data);
})`<br>
// 重命名文件，第一个参数是原来的文件名，第二个是新的文件名<br>
`fs.rename(
    path.join(__dirname, '/test', 'hello.txt'), 
    path.join(__dirname, '/test', 'helloworld.txt'), 
    (error)=>{
        if (error) throw error;
        console.log('File renamed ...');
})`<br>

***

5. event
// 初始化：<br>
`const EventEmitter = require('events')`<br>
`class MyEmitter extends EventEmitter {}` <br>
`const myEmitter = new MyEmitter();`<br>
`myEmitter.on('event', () => console.log('event fired!'))`<br>

// 一个文件logger.js中：
`class Logger extends EventEmitter {
    log(msg) {
        this.emit('message', { 
            id: uuid.v4(), 
            msg: msg
        })
    }
}
`



***
