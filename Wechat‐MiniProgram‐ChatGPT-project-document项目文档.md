## 项目概述Project overview
Wechat-MiniProgram-ChatGPT 是一个微信小程序项目，旨在实现与 ChatGPT 的交互功能，支持文本输入、画图功能、语音识别等多种交互方式。
WeChat Mini Program ChatGPT is a WeChat mini program project aimed at achieving interactive functions with ChatGPT, supporting multiple interaction methods such as text input, drawing, and speech recognition.

## 项目结构Project Structure
### 主要文件和目录Main files and directories
- `pages/`：包含小程序的各个页面Various pages containing mini programs
  - `index/`：首页相关文件Related documents on the homepage
    - `index.js`：首页逻辑代码Homepage Logic Code
    - `index.wxml`：首页结构代码Homepage Structure Code
    - `index.wxss`：首页样式代码Homepage Style Code
    - `ble/`：蓝牙相关页面文件Bluetooth related page files
      - `ble.js`：蓝牙页面逻辑代码Bluetooth page logic code
      - `ble.wxml`：蓝牙页面结构代码Bluetooth page structure code
  - `logs/`：日志页面相关文件Log page related files
    - `logs.js`：日志页面逻辑代码Log page logic code
    - `logs.json`：日志页面配置文件Log page configuration file
    - `logs.wxml`：日志页面结构代码 Code for log page structure
  - `contact/`：聊天交互页面相关文件chat interaction page related files
    - `contact.js`：聊天页面逻辑代码Chat page logic code
    - `contact.wxml`：聊天页面结构代码Chat page structure code
    - `contact.wxss`：聊天页面样式代码Chat page style code
- `.eslintrc.js`：ESLint 配置文件ESLint configuration file
- `app.js`：小程序全局逻辑代码Mini program global logic code
- `app.json`：小程序全局配置文件Mini Program Global Configuration File
- `project.private.config.json`：项目私有配置文件Project private configuration file
- `sitemap.json`：小程序页面索引配置文件Mini Program Page Index Configuration File

## 环境配置Environment configuration
### ESLint 配置ESLint configuration
项目使用 ESLint 进行代码检查，配置文件为 `.eslintrc.js`。配置内容如下：
The project uses ESLint for code checking, and the configuration file is `. eslintrc. js `. The configuration content is as follows:

```javascript
/*
 * Eslint config file
 * Documentation: https://eslint.org/docs/user-guide/configuring/
 * Install the Eslint extension before using this feature.
 */
module.exports = {
  env: {
    es6: true,
    browser: true,
    node: true,
  },
  ecmaFeatures: {
    modules: true,
  },
  parserOptions: {
    ecmaVersion: 2018,
    sourceType: 'module',
  },
  globals: {
    wx: true,
    App: true,
    Page: true,
    getCurrentPages: true,
    getApp: true,
    Component: true,
    requirePlugin: true,
    requireMiniProgram: true,
  },
  // extends: 'eslint:recommended',
  rules: {},
}
```

### 项目私有配置Private configuration of the project
项目私有配置文件为 `project.private.config.json`，配置内容如下：
The private configuration file for the project is ` project. private. config. json `, with the following configuration contents:

```json
{
    "description": "项目私有配置文件。此文件中的内容将覆盖 project.config.json 中的相同字段。项目的改动优先同步到此文件中。详见文档：https://developers.weixin.qq.com/miniprogram/dev/devtools/projectconfig.html",
    "projectname": "WeChatMPChatGPT",
    "setting": {
        "compileHotReLoad": true,
        "urlCheck": false
    },
    "libVersion": "2.19.4"
}
```

## 页面生命周期page life cycle
### 首页（`index.js`）
- `onLoad`：页面加载时判断是否支持 `wx.getUserProfile` 方法，并设置 `canIUseGetUserProfile` 数据。
```javascript
onLoad() {
  if (wx.getUserProfile) {
    this.setData({
      canIUseGetUserProfile: true
    })
  }
}
```

### 蓝牙页面（`ble.js`）
- `onLoad`：页面加载时的逻辑（当前为空）
- `onShow`：页面显示时的逻辑（当前为空）
- `onReady`：页面初次渲染完成时的逻辑（当前为空）
- `onHide`：页面隐藏时的逻辑（当前为空）
- `onUnload`：页面卸载时的逻辑（当前为空）
- `onPullDownRefresh`：用户下拉动作时的逻辑（当前为空）
- `onReachBottom`：页面上拉触底时的逻辑（当前为空）
- `onShareAppMessage`：用户点击右上角分享时的逻辑（当前为空）

### 聊天页面（`contact.js`）
- `onLoad`：页面加载时初始化数据，并设置 `bottomHeight`。
```javascript
onLoad: function(options) {
  initData(this);
  this.setData({
    bottomHeight : app.globalData.bottomHeight 
  })
}
```
- `onShow`：页面显示时的逻辑（当前为空）
- `onPullDownRefresh`：用户下拉动作时的逻辑（当前为空）
- `onReachBottom`：页面上拉触底时的逻辑（当前为空）

## 功能说明
### 聊天交互
- **文本输入**：用户在输入框输入问题，点击发送按钮，将问题发送给服务器，并显示加载状态。服务器返回结果后，更新消息列表。
- **画图功能**：当用户输入包含 `draw`、`generate an image`、`画`、`张图` 等关键词的问题时，调用画图接口获取图片结果。
- **语音识别**：用户长按录音按钮开始录音，松开按钮停止录音。录音时长大于 1 秒时，将录音文件上传到语音识别接口，获取识别结果。

### 注意事项precautions
在运行小程序之前，请替换以下通信地址：
Before running the mini program, please replace the following communication address:

- `const wssurl = "wss://ai.demo.com";`
- `const drawImgUrl = 'https://ai.demo.com/api/T2I_api';`
- `const sttUrl = 'https://ai.demo.com/ASR_api';`

## 样式说明Style Description
### 首页样式（`index.wxss`）
定义了首页的布局和样式，包括头像、昵称、工具列表等元素的样式。
Defined the layout and style of the homepage, including the styles of elements such as avatars, nicknames, and tool lists.

### 聊天页面样式Chat page style（`contact.wxss`）
定义了聊天页面的输入框、消息显示、录音提示等元素的样式。
Defined the styles of input boxes, message displays, recording prompts, and other elements for chat pages.

## 更多信息More information
关于本项目的更多信息，请参考相关代码文件和注释。如有疑问，请联系项目开发者。
For more information about this project, please refer to the relevant code files and comments. If you have any questions, please contact the project developer.