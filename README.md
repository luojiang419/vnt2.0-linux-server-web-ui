# VNTS 2.0 Linux Server Web UI

`VNTS 2.0` 服务端控制台与 Linux 部署包。

## 包含内容

- `server.py`
  服务端 Web UI 入口
- `static/`
  服务端控制台前端
- `vnt_panel/`
  服务端控制台后端逻辑
- `deploy/vnt-panel.service.example`
  面板 systemd 模板
- `vnts2.0/linux/`
  当前可直接复用的 VNTS Linux 部署包

## 默认端口

- `VNTS 服务`: `2222`
- `VNTS 面板`: `2223`

## 默认账号

- 用户名：`luojiang`
- 密码：`luojiang`

登录后可在 Web UI 的“设置”页面修改账号和密码。

## 运行

```bash
python3 server.py
```

## 校验

```bash
python3 -m unittest discover -s tests -p "test_*.py"
python3 -m py_compile server.py vnt_panel/*.py
```
