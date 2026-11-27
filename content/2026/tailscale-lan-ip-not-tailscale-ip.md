---
title: Tailscale 使用小技巧合集
date: 2026-10-10T22:53:00+08:00
tags:
  - Tailscale
  - 网络
  - Mac
summary: Tailscale 使用技巧合集。
---

## 小技巧 1：别用 Tailscale 给的 IP

很多 App 需要填写家里设备的地址，比如 Paseo 连接 Mac。

如果直接填写 Mac 的 Tailscale IP（`100.x.x.x`），出门时可以正常连接，但回家关闭 Tailscale 后，即使手机和 Mac 在同一个 Wi-Fi 下，也无法访问。

原因是：`100.x.x.x` 属于 Tailscale 虚拟网络，关闭 Tailscale 后这个地址就不可用了。

### 解法

**给家里的 Mac 配置 Tailscale 子网路由**，完整操作参考 [Tailscale 官方教程（macOS）](https://tailscale.com/docs/features/subnet-routers/how-to/setup?tab=macos)。

关键步骤：

1. 在家里的 Mac 上通过命令行通告家庭局域网网段，例如 `sudo tailscale set --advertise-routes=192.168.31.0/24`，实际网段按自己的网络修改。
2. 进入 Tailscale 管理后台 **Machines → Edit route settings**，批准对应子网路由。
3. 需要使用该路由的 Mac 在 Tailscale 设置中开启 **Use Tailscale Subnets**。

最后，App（比如 Paseo）填写 Mac 的家庭局域网 IP，例如 `192.168.31.161`。

### 效果

配置完成后，无论在家还是外出，App 都可以使用同一个地址连接家里的设备：在家通过局域网直连，外出通过 Tailscale 子网路由访问。

## 小技巧 2：固定设备开启 Expiry disabled

家里的 Mac、NAS 等固定设备，进入 **Accounts → Admin Console → Machines**，开启 **Expiry disabled**，避免密钥过期导致重新登录。

## 小技巧 3：远程工具开启开机启动

家里的 Mac、NAS 作为远程环境时，像 Codex、[网易 UU](/Tipath/tips/2026/netease-uu-remote-ai-essential/)、Tailscale 这类远程工具都建议开启开机启动，避免断电重启后工具未运行导致无法连接。
