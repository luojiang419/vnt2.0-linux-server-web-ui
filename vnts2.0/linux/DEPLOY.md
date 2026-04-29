# VNTS 2.0 Linux 快速部署

这个目录是可直接复用的 `VNTS 2.0` Linux 部署包。

包含文件：

- `vnts2`
- `config.toml`
- `vnts2.service`
- `install.sh`

## 适用环境

- Linux 服务器
- 需要 `root` 权限
- 建议系统已启用 `systemd`

## 默认部署路径

```bash
/root/vnts2
```

## 一键部署

```bash
chmod +x ./install.sh ./vnts2
./install.sh
```

如果你想部署到其他目录：

```bash
./install.sh /your/custom/path
```

## 部署前建议先改的配置

编辑：

```bash
config.toml
```

最常改的字段：

- `tcp_bind`
- `quic_bind`
- `ws_bind`
- `network`
- `white_list`
- `server_quic_bind`

## 部署后验证

```bash
systemctl status vnts2.service
ss -lntup | grep 2222
journalctl -u vnts2.service -n 50 --no-pager
```

## 如果你还要部署 Web UI

这个目录只负责 `VNTS` 核心服务。

如果你还想部署服务端控制面板，请回到仓库根目录，使用：

- `server.py`
- `deploy/vnt-panel.service.example`

## 升级方式

后续升级时，通常只需要：

1. 替换 `vnts2`
2. 按需更新 `config.toml`
3. 重启服务

```bash
systemctl restart vnts2.service
```
