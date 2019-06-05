1. path
`path.basename(__filename)` // 获取路径的文件名
`path.dirname(__filename)` // 路径名（不包含最后的文件名）
`path.extname(__filename)` // 路径文件的扩展名
`path.parse(__filename)` // 创建路径对象，包括路径所有的信息
`path.join(__dirname, 'test','hello.html')`// 路径拼接，第一个数据是当前路径，后面是要拼接的内容

2. url
const myUrl = new URL('http://mywebsite.com:8080/hello.html?id=100&status=active')
myUrl.href // 显示完整URL名字
myUrl.href.toString() // 同上
myUrl.host // 根域名，包括端口，mywebsite.com:8080
myUrl.hostname // 根域名,不包括端口，mywebsite.com
