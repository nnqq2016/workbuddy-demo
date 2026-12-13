# WorkBuddy 写入演示

这个文件由 WorkBuddy 通过 GitHub MCP 连接器写入。

## 本次演示流程

1. 建立初始提交（README.md）
2. 创建分支 `demo/write-flow`
3. 一次性推送两个文件
4. 创建 Pull Request
5. 合并 PR 回 main

## 验证点

- 身份认证：`get_me` 返回 nnqq2016
- 仓库权限：协作者列表返回 admin 角色
- 写权限：`create_or_update_file` 与 `push_files` 均成功
