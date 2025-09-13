# npm 入门教程

## 什么是 npm？

npm（Node Package Manager）是 JavaScript 的包管理工具，也是世界上最大的软件注册表。它让你能够轻松地安装、共享和使用代码库。

## 安装 npm

npm 随 Node.js 一起安装，所以你只需要安装 Node.js 即可：

1. 访问 [Node.js 官网](https://nodejs.org/)
2. 下载并安装适合你操作系统的版本
3. 安装完成后，打开终端/命令行验证安装：
   ```bash
   node -v
   npm -v
   ```

## 基本命令

### 初始化项目

创建一个新的项目目录并初始化 npm：
```bash
mkdir my-project
cd my-project
npm init
```
按照提示填写项目信息，或使用 `npm init -y` 快速使用默认配置。

### 安装包

安装包有三种方式：

1. **本地安装**（项目依赖）：
   ```bash
   npm install <package-name>
   # 或简写
   npm i <package-name>
   ```

2. **全局安装**（命令行工具）：
   ```bash
   npm install -g <package-name>
   ```

3. **安装为开发依赖**：
   ```bash
   npm install --save-dev <package-name>
   # 或简写
   npm i -D <package-name>
   ```

### 卸载包

```bash
npm uninstall <package-name>
```

### 更新包

```bash
npm update <package-name>
```

### 查看已安装的包

```bash
npm list
# 查看全局安装的包
npm list -g --depth=0
```

## package.json 文件

当你运行 `npm init` 后会生成这个文件。  
package.json 是一个以 JSON 格式编写的纯文本文件，是每个 Node.js 项目的“项目清单”（manifest），用于描述项目的基本信息、依赖包、脚本命令等。  
它不仅让 npm 能够正确安装和管理依赖，也方便其他开发者了解和使用你的项目。

重要字段：
- `dependencies`: 生产环境依赖
- `devDependencies`: 开发环境依赖
- `scripts`: 可运行的命令脚本

## 使用脚本

在 package.json 的 scripts 部分定义自定义命令：

```json
{
  "scripts": {
    "start": "node app.js",
    "dev": "nodemon app.js",
    "test": "jest"
  }
}
```

运行脚本：
```bash
npm run dev
npm test
# start 和 test 可以省略 run
npm start
```

## 常用命令总结

| 命令 | 描述 |
|------|------|
| `npm init` | 初始化项目 |
| `npm install` | 安装所有依赖 |
| `npm install <package>` | 安装特定包 |
| `npm uninstall <package>` | 卸载包 |
| `npm update` | 更新所有包 |
| `npm run <script>` | 运行自定义脚本 |

## 下一步学习

- 了解 `package-lock.json` 文件的作用
- 学习如何发布自己的包到 npm
- 探索 npm 的作用域包（scoped packages）
- 了解 npx 工具的使用

现在你已经掌握了 npm 的基本用法，可以开始你的 JavaScript 项目开发了！