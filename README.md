# 虚拟机 VirtualBox 安装 Omarchy 的注意事项

> 项目名：虚拟机 VirtualBox 安装 Omarchy 的注意事项
> 仓库：OMG_Notes
> 适用：在 Oracle VirtualBox 里用官方 ISO 安装 Omarchy（DHH 的 Arch 桌面），以及装完后「开机黑屏 / 卡在 logo / 进不去桌面」的排查与修复。

本文是本机实操记录（VirtualBox + 老 AMD 显卡），命令都在 Windows PowerShell + 虚拟机内 bash 下跑通，步骤可照着复现。

---

## 一、现象

装完重启，会碰到两种「黑屏」：

1. 开机先看到一个 **Omarchy 大 logo + 锁图标 + 密码框**（图 01）。很多人以为是黑屏/卡死，其实这是 **磁盘 LUKS 加密口令提示**，在等你输入。
2. 输入口令回车后，出现加载条（图 03），随后 **整屏纯黑**（图 02），鼠标键盘没反应，进不去桌面。

修复后即可正常进桌面（图 04）。

---

## 二、测试环境

- 宿主：Windows + Oracle VirtualBox 7.2.x
- 宿主显卡：AMD Radeon R5 240（老卡，3D 支持差）
- 客户机：Omarchy 4.6.0 官方 ISO（纯 UEFI 引导）
- 虚拟机：EFI / VMSVGA / 4 vCPU / 6144 MB / VRAM 256 MB

---

## 三、安装要点（简述）

1. 新建 VM：类型 Linux / Arch Linux 64-bit，**固件选 EFI**，SATA 挂 ISO。
2. 启动进安装器（中文 TUI）：键盘布局 `Chinese (Simplified, Pinyin)` → 时区 `Asia/Shanghai` → 整盘安装 → 等待完成。
3. **重启前先弹出 ISO**：VirtualBox 运行中不能热弹光盘，直接点「立即重启」会又从 ISO 引导。正确做法是先关机，再执行：

   ```powershell
   VBoxManage storageattach "Omarchy" --storagectl SATA --port 1 --device 0 --type dvddrive --medium none
   VBoxManage modifyvm "Omarchy" --boot1 disk --boot2 dvd
   VBoxManage startvm "Omarchy" --type gui
   ```

---

## 四、黑屏根因与解决（核心）

### 4.1 第一层：那不是黑屏，是 LUKS 磁盘口令框

安装 Omarchy 时若启用了磁盘加密（默认会加密 root），每次开机在 initramfs 阶段会弹 **plymouth 主题的密码框**（Omarchy logo + 锁 + 眼睛图标，图 01）。这就是很多人说的「打开就黑屏/卡住」。

- 解决：输入你安装时设置的 **磁盘加密口令**，回车。
- 本文这台机器口令恰好是「一个空格」，即输入一个空格后回车。
- 口令忘了就没法解密，只能重装。
- 判断技巧：输入正确后会出现加载条（图 03）继续启动；输入错误会重新弹框或提示错误。

### 4.2 第二层：Hyprland 拿不到 GPU 时渲染失败（真正黑屏）

加载条走完后纯黑（图 02），根因是 **Hyprland 合成器拿不到可用的 GL 上下文**：

- VirtualBox 的 VMSVGA + 3D 加速在部分老显卡（如 AMD R5 240）上「初始化成功但画面全黑」；
- 关闭 3D 加速后，Hyprland 又会因 EGL/GBM 初始化失败直接崩溃（core dump）。

两种都是黑屏。**解决：强制 Hyprland 走软件渲染（llvmpipe）**，绕开 GPU。

把环境变量写进会话环境：

```bash
# 1) 全局环境（SDDM / PAM 会读）
echo 'LIBGL_ALWAYS_SOFTWARE=1' | sudo tee -a /etc/environment

# 2) uwsm 会话环境（Omarchy 用 uwsm 启动 Hyprland，这条最直接）
mkdir -p ~/.config/uwsm/env.d
echo 'export LIBGL_ALWAYS_SOFTWARE=1' > ~/.config/uwsm/env.d/10-software-render.sh
```

> 注意：只写 `/etc/environment` 有时不够，因为 uwsm 会重建会话环境；务必同时写 `~/.config/uwsm/env.d/`。

写完后重启：过 LUKS 口令 → 加载条 → 桌面正常出现（图 04）。

验证：桌面能出来即成功；也可在终端执行 `glxinfo | grep -i renderer`，看到 `llvmpipe` 即为软件渲染。

### 4.3 VirtualBox 3D 加速怎么设

- 先试 `--accelerate3d on --vram 256`；若黑屏，用上面的软件渲染变量兜底。
- 若仍不行可 `--accelerate3d off`，但**必须**配合 `LIBGL_ALWAYS_SOFTWARE=1`，否则 Hyprland 直接崩。
- 结论：**软件渲染变量才是通解**，3D 开关只是辅助。

---

## 五、进不去桌面时，怎么拿到 shell 改配置

如果已经黑屏、桌面进不去，按下面顺序试。

### 方法 A：登录/密码阶段切 TTY

- 在 SDDM 登录界面按 `Ctrl+Alt+F2`（或 F3/F4）切到文本控制台，用用户名密码登录，再执行 4.2 的两条命令。
- 注意：Hyprland 一旦起来并独占键盘（EVIOCGRAB），TTY 里可能打不进字；要在「还没登录桌面」的阶段切。

### 方法 B：headless 启动 + 命令行发按键

VirtualBox 的 `controlvm keyboardputscancode` 可在无界面模式下把按键送进客户机：

```powershell
VBoxManage startvm "Omarchy" --type headless
# 等到出现密码框后：
VBoxManage controlvm "Omarchy" keyboardputscancode 39 b9 1c 9c   # 空格 + 回车
VBoxManage controlvm "Omarchy" screenshotpng D:\shot.png           # 抓屏确认
```

常用 scancode：空格 `39 b9`、回车 `1c 9c`、退格 `0e 8e`、Ctrl+Alt+F2 `1d 38 3c bc b8 bd`。

### 方法 C：离线改盘（最可靠，桌面黑屏也能救）

把虚拟磁盘转成 raw，解密 LUKS，挂 btrfs 子卷，直接改文件，再转回 VDI：

```bash
# 1) VDI -> raw（qemu-img，VirtualBox 自带目录或 qemu 自带的都行）
qemu-img convert -f vdi -O raw -S 1M Omarchy.vdi disk.raw

# 2) 挂 loop + 解 LUKS（口令用 key-file 传，注意不要带换行）
losetup -fP --show disk.raw              # 得到 /dev/loop0
printf ' ' > /tmp/k                       # 示例是一个空格口令，换成你的
cryptsetup luksOpen --key-file /tmp/k /dev/loop0p2 cr

# 3) 挂 btrfs 子卷（Omarchy 的根在 @，家目录在 @home）
mount -t btrfs -o subvol=@     /dev/mapper/cr /mnt/root
mount -t btrfs -o subvol=@home /dev/mapper/cr /mnt/root/home

# 4) 写配置
echo 'LIBGL_ALWAYS_SOFTWARE=1' >> /mnt/root/etc/environment
mkdir -p /mnt/root/home/admin/.config/uwsm/env.d
echo 'export LIBGL_ALWAYS_SOFTWARE=1' > /mnt/root/home/admin/.config/uwsm/env.d/10-software-render.sh
chown -R 1000:1000 /mnt/root/home/admin/.config/uwsm   # 换成你的 uid:gid

# 5) 卸载 + 转回 VDI
umount /mnt/root/home; umount /mnt/root
cryptsetup luksClose cr; losetup -d /dev/loop0
qemu-img convert -f raw -O vdi -S 1M disk.raw Omarchy-new.vdi
```

把 VM 的硬盘换成新 VDI：

```powershell
VBoxManage storageattach "Omarchy" --storagectl SATA --port 0 --device 0 --type hdd --medium none
VBoxManage storageattach "Omarchy" --storagectl SATA --port 0 --device 0 --type hdd --medium "Omarchy-new.vdi" --mtype normal
```

> 提示：在 WSL 里操作时，所有命令要在**同一次 `wsl` 会话**里一次做完（挂载、loop 设备会随会话空闲丢失）。

---

## 六、VirtualBox 关键配置清单

| 项 | 建议值 | 说明 |
|---|---|---|
| 固件 | EFI | Omarchy ISO 是纯 UEFI，用 BIOS 会 `No bootable medium` |
| 显卡控制器 | VMSVGA | |
| 显存 | 256 MB | 太小易花屏 |
| 3D 加速 | on 优先，配合软件渲染变量 | 老卡可能黑屏 |
| 内存 | ≥ 6144 MB | 8G 时宿主可能不够分配 |
| CPU | ≥ 4 | |
| 磁盘 | SATA，≥ 60 GB | 系统体积不小 |

---

## 七、其他踩过的坑

1. **搜狗输入法会把 VirtualBox 虚拟机强杀**：`VBox.log` 出现 `SogouInput\...\HWSignature.dll` 后 VM 直接 `POWERING_OFF`。处理：退出搜狗 / 停其服务，或换干净账户再开 VM。
2. **网络面板「互联网访问受限」是误报**：VirtualBox NAT（客户机 `10.0.2.15` / 网关 `10.0.2.2`）不支持 ICMP，NetworkManager 连通性检测超时误判。实际 HTTP 正常，用 `curl -I https://www.baidu.com` 验证即可。
3. **命令行发按键受 CapsLock 影响**：`keyboardputscancode` 逐字符注入时，客户机 CapsLock 若为 ON 会大小写反转；`keyboardputstring` 同样受影响。可靠做法是「大写字母发裸键、小写字母发 shift+键」反转逻辑，或先确认 CapsLock 状态。
4. **运行中不能热弹 ISO**：`storageattach --medium none` 在运行时报 `does not support hot-plugging`，必须先关机。

---

## 八、验证结果

按第四节写完后重启：LUKS 空格解锁 → 加载条 → **Omarchy 桌面正常显示**（壁纸、顶栏、dock、通知都在，图 04），Hyprland 为软件渲染，稳定可用。

---

## 九、截图

| 图 | 说明 | 文件 |
|---|---|---|
| 01 | 开机 LUKS 磁盘口令框（不是黑屏） | `assets/01-unlock.png` |
| 02 | 输入口令后纯黑（Hyprland 渲染失败） | `assets/02-black.png` |
| 03 | 口令正确后的加载条 | `assets/03-loading.png` |
| 04 | 修复后正常桌面 | `assets/04-desktop.png` |

![开机 LUKS 口令框](assets/01-unlock.png)

![输口令后黑屏](assets/02-black.png)

![加载条](assets/03-loading.png)

![修复后桌面](assets/04-desktop.png)