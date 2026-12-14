# ABK 构建工作区模板

点击 **Use this template → Create a new repository**，保留默认分支 main。在新仓库启用 Actions，然后在 ABK 的工作区弹窗点「添加工作区」，填写新仓库地址并选择 main。

把配置名称改成 phone，打开调试模式并提交。在 GitHub Actions 的 ABK workspace demo 运行记录下载 workspace-receipt，查看 inputs.json 中的 profile 和 debug。回执是普通 JSON，不能刷写。请勿输入密钥。

接入自己的构建时，替换 demo.yml 的任务。控件、dispatch.inputs 和 workflow_dispatch.inputs 必须一起维护。完整内核构建请直接 Fork ABK，模板不包含它的编译脚本。

[ABK](https://github.com/xingguangcuican6666/ABK) · [开发指南](https://github.com/xingguangcuican6666/ABK/blob/codex/abk-ui-build-flow/docs/templates.md)
