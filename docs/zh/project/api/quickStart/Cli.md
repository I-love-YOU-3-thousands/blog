---
sort: 3
sideName: Cli配置使用
---
# Cli配置使用

## 安装CLI

1. 在windows或MacOS终端输入以下命令，安装好我们目前所需的终端

``` bash
npm i -g @openai/codex@latest
```
![](/api/api-06.png)

## 测试安装成功


这一步很重要，请你务必运行命令进行测试，因为这一步运行命令后，你的用户目录下才会生成各CLI的配置目录，方便后续操作！


在windows或MacOS终端输入以下命令，若出现选项让你选择，则Codex安装成功

``` bash
codex
```
![](/api/api-07.png)

## Codex配置

:::: tabs
::: tab Windows
1. 键盘按下 `Win + R`。输入以下内容后回车，打开你的 Codex 配置目录。

```bash
explorer %USERPROFILE%\.codex
```
:::

::: tab Mac
1. 打开“终端”应用。执行以下命令，打开你的 Codex 配置目录。

```bash
open ~/.codex
```
::::

当前目录中，常用的配置文件主要是这两个：

- `config.toml`：Codex 的核心配置文件，中转服务与 MCP 等都在这里配置。
- `auth.json`：用来保存你在中转站获取的 API Key。

直接在API密钥里点击使用密钥,按照界面将内容编辑到对应文件即可(最好复制粘贴替换原文件内容)

![](/api/api-08.png)

- 验证配置
在windows终端输入以下命令，选择continue选项或者直接出现出现图示内容，进行对话测试，如果有回复，则配置成功，开始你的Codex使用之旅~
``` bash
codex
```
![](/api/api-09.png)
