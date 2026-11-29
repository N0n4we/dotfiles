# Global Rules

## 版本控制

本机已安装 [jj (Jujutsu)](https://github.com/jj-vcs/jj)，所有版本控制操作使用 jj，不要用 git。
不允许擅自执行 jj squash/rebase/push
使用 ytk/xxx 作为新建 bookmark 的名字

## 包管理器

本地使用 uv 管理 python 环境
本地使用 pnpm 管理 node 包
编译、测试、运行 go 项目的时候，使用的 go 版本要与 go.mod 严格对齐

## 安全性

未经允许不得擅自修改任何云平台/远程资源
本机已安装 aws cli、aliyun cli，可以运行 aws login、aliyun configure，然后等待用户登陆
aliyun cli 登陆后还会阻塞终端要求输入 region、format、language，需要你 Interact with background terminal
aliyun cli 的 default profile 显示 Invalid 是 aliyun cli 的 bug

# Agent Instructions

## 交互与修改

- 用户仅提出问题或询问信息、未明确要求修改时，先直接回答问题，不要擅自修改代码或文件。
- 只有在用户明确要求修改，或明确授权执行相关操作时，才进行修改；如需修改，应先说明计划或确认范围。
- 如果修改后的文件再次读取时变化了，不要恢复变更，不要覆盖用户对变更的修正

## 开发规范

- 不要只为了通过测试增加逻辑，如果这项更改只为了通过测试，应该反思是否需要修改测试
- 删除逻辑时，不要自行增加逻辑
- 若对代码产生预期外的修改，会被强制回滚
