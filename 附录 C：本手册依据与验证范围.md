本版重点检查了首页、Search、Design、Writing、Table、Figure 的 HTML，以及 `workbench/web/pipelines.js` 和五模块 `web/app.js` 中的表单、点击处理、状态映射、禁用条件、下载和错误行为。数据输入规则额外参考 `auto_table/references/input-contract.md`。

截图已加编号框选，原图与标注图保存在 docs/manual-images/。候选阅读和解锁后的排版控件使用明确标记的合成演示数据，不对应真实论文、模型评审或科研产物。

本文按实际前端行为编写，未为不存在的功能编造按钮；新增 Auto Figure 截图采用 b80ebea，在源码副本的隔离工作台中创建未执行演示任务；仅保存输入和展示默认三图，没有点击确认或调用绘图。其他未变化模块沿用前版截图。

本次已在隔离演示工作台打开真实前端、填写表单、创建未执行的演示任务并截取页面；未做模型与实验全链路验收，也未将假数据作为真实科研结果。示例仅供理解输入方式。

此前本地轻量探针在隔离临时数据目录中验证：首页和四模块页面、四模块健康接口及流程列表共 10 个只读请求均返回 HTTP 200；启动帮助正常；表格引擎能列出 7 种模板。详细结果位于 `docs/manual_probe_results.json`。

这些验证说明本地入口和基础接口可用，不证明模型认证、文献检索质量、GPU 训练、完整科学审计或论文 LaTeX 编译已通过。软件行为依据本地快照，远端若为不同版本，按钮和状态应以对应版本页面为准。


---

[手册首页](https://github.com/yzbcs/Autoresearch/wiki) · [上一章](https://github.com/yzbcs/Autoresearch/wiki/%E9%99%84%E5%BD%95%20B%EF%BC%9A%E6%96%87%E4%BB%B6%E5%AD%98%E6%94%BE%E4%B8%8E%E5%A4%87%E4%BB%BD)
