# Adam

Overview
------

**Adam** 是集合了项目生成, 运行, 发布为一体的工具集. 是做分离发版的基础. 与之前的generator工具不同, Adam里除了多了运行和发布的功能外, 生成的文件结构也有所变化, 主要由以下几点

1. 不在包含 *webpack config* 的相关信息
2. 不在用 *custom.env.config.js* 来做项目配置
3. 新加了 *config.json* 来统一做配置 
4. 编译后的文件结构发生变化

其一, 由于工具提供了运行打包环境, 所以不需要在项目里继续存在相关信息

其二, 由于会涉及到 **P端(xadmin)** 和 **B端(sop)** 两个项目, 所以都走统一的配置文件来做项目区分, 和各自所需要的配置

其三, 在老项目中运行时, 工具会引导创建配置文件, 以做兼容. 

其四, 编译后文件格式的变化主要是适配独立发版的格式, 仅仅是结构上的变化, 内容并无二致

Getting Started
-------

安装Adam
```
npm install -g bp-adam
```

接下来使用下列API来执行相关操作

```
bp init
bp start
bp deploy "我要发布项目拉!"
```


API
------

把指令缩减为 *bp* 能少打几个字 ( ╮(╯▽╰)╭) , 也相对好记忆.

**bp init**  
创建项目

**bp start** 
运行项目, 会根据配置文件来决定到底是P端环境还是B端

**bp deploy**  
发布项目, 此指令需要一个**必选参数**, commit information. 此操作会把编译后的结果放到 **build** 目录, 并在 **build** 目录提交到本项目的 *deploy* 分支, 以供发版


Config.json
------

先来看默认初始化模板里的配置文件代码, 以P端的为例

```json
{
  "name": "<%= name%>",
  "type": "<%= type%>",
  "proxy": {
    "/domain": {
      "target": "http://admin.sit.ffan.com/",
      "changeOrigin": false,
      "headers": {
        "Cookie": "PHPSESSID=sm9vejn7ffh0lqc0hfjklmd312"
      }
    }
  }
}
```

- name    项目名称
- type    项目类型
- proxy   代理设置