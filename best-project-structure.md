## 编译发布的存储库

我们建议以需要编译为`dll`发布程序库的存储库使用下面文件结构：

```tree
.dist/
-- netstandard2.0/
---- project.dll
-- bucket.json
-- LICENSE
-- README.md
-- CHANGELOG.md
src/
-- project-name/
-- project-test/
.gitattributes
bucket.json
LICENSE
CHANGELOG.md
README.md
project.sln
build.ps1
```

- `.dist/{编译框架}`文件夹中存放项目编译的内容
- `.dist/`文件夹下的`README.md`之类的文件为根目录对应文件的复制品(一般由ci程序自动完成)

然后通过设定`.gitattributes`忽略除`.dist`文件夹以外的文件：

```txt
.github/            export-ignore
src/                export-ignore
*.sln               export-ignore
*.ps1               export-ignore
.gitignore          export-ignore
.gitattributes      export-ignore
/bucket.json        export-ignore
/README.md          export-ignore
/CHANGELOG.md       export-ignore
/LICENSE            export-ignore
```

**实际部署时的文件结构**

```tree
netstandard2.0/
-- project.dll
bucket.json
LICENSE
README.md
CHANGELOG.md
```

bucket 会自动展开最顶层的文件夹。

**源码部署时的文件结构**

```tree
.dist/
src/
.gitattributes
bucket.json
LICENSE
CHANGELOG.md
README.md
project.sln
build.ps1
```

`.dist`文件夹以`.`开头这可以保证在unity下以源码部署时可以确保unity会自动忽略该文件夹中的内容。

## 以代码形式发布的存储库

以代码形式发布的存储库没有特殊的要求和限制，它依旧受益于`gitattributes`属性描述的`export-ignore`选项，下面使我们给出的例子：

```tree
src/
-- project-name/
-- project-test/
.gitattributes
bucket.json
LICENSE
CHANGELOG.md
README.md
project.sln
build.ps1
```