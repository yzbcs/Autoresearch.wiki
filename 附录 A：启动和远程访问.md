本附录供需要自己启动服务的用户或维护人员使用。日常网页操作不需要反复安装依赖。

在项目根目录、Python 3.11+ 环境下首次安装：

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m workbench --port 8760
```

打开 `http://127.0.0.1:8760/`。模型步骤需要已认证的 Codex CLI；编译 PDF 需要兼容 LaTeX 编译器。实验还需要相应数据和计算环境。

远端项目可在服务器运行：

```bash
cd /root/autodl-tmp/yzb/autoresearch
python3 -m workbench --host 127.0.0.1 --port 8760
```

自己电脑另开终端连接并转发：

```bash
ssh -p 45017 -L 8760:127.0.0.1:8760 root@connect.westd.seetacloud.com
```

保持连接，本机访问同一 HTTP 地址。密码通过终端交互输入。以上服务器路径和连接方式来自任务上下文，本次没有连接远端验证。



---

[手册首页](https://github.com/yzbcs/Autoresearch/wiki) · [上一章](https://github.com/yzbcs/Autoresearch/wiki/12.%20%E4%BA%A4%E4%BB%98%E5%89%8D%E6%9C%80%E5%90%8E%E4%B8%80%E6%AC%A1%E4%BA%BA%E5%B7%A5%E6%A3%80%E6%9F%A5) · [下一章](https://github.com/yzbcs/Autoresearch/wiki/%E9%99%84%E5%BD%95%20B%EF%BC%9A%E6%96%87%E4%BB%B6%E5%AD%98%E6%94%BE%E4%B8%8E%E5%A4%87%E4%BB%BD)
