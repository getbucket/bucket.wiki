#### 使用require来安装依赖包，而不是install

这是由于install是安装已经定义在package.json和package.lock中的包，而require是安装一个全新的依赖包，为了明确区分2者的概念，所以我们使用了2个指令。