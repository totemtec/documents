# CentoS 7.8 编译 Device Tree Compiler

Device Tree Compiler and libfdt

> https://github.com/dgibson/dtc

Date: 2026-12-07

### 安装依赖包

可以用 **CentOS 7.9 x86_64 自带的 GCC 4.8.5** 编译 **dtc 1.8.1 和 C 版 libfdt**。下面从安装依赖开始，最终把程序、库和头文件装到 `/opt/dtc-1.8.1`。只有第 1 步安装系统依赖需要 `sudo`。

我用 CentOS 7.9 软件包中的 GCC 4.8.5、Flex 2.5.37、Bison 3.0.4 和 glibc 2.17 开发文件编译了这份源码，8 组上游测试全部通过，也验证了 `fdtget` 和 C 程序能在 glibc 2.17 下运行。验证使用了独立的工具链环境，完整的 CentOS 7 系统安装流程没有实机复现。

**请打开一个 Bash 终端，按顺序执行。每一步成功后再继续。**

### 1. 确认系统并安装依赖

```bash
cat /etc/centos-release
uname -m
```

下面的命令按 `CentOS Linux release 7.9.2009` 和 `x86_64` 编写。

```bash
sudo yum install -y \
    gcc glibc-devel binutils flex bison \
    python3 python3-pip pkgconfig \
    git curl tar gzip diffutils which
```

**如果安装成功，直接去第 2 步。** 如果报 `Cannot find a valid baseurl` 或无法访问 `mirrorlist.centos.org`，且机器使用 CentOS 默认的 `base`、`updates` 仓库，可以用下面的命令从 7.9 归档安装。这里的仓库设置只对这一次 `yum` 命令生效。

```bash
sudo yum --disablerepo='*' --enablerepo=base,updates \
    --setopt=base.mirrorlist= \
    --setopt=base.baseurl=https://archive.kernel.org/centos-vault/7.9.2009/os/x86_64/ \
    --setopt=updates.mirrorlist= \
    --setopt=updates.baseurl=https://archive.kernel.org/centos-vault/7.9.2009/updates/x86_64/ \
    install -y \
    gcc glibc-devel binutils flex bison \
    python3 python3-pip pkgconfig \
    git curl tar gzip diffutils which
```

### 2. 安装适合 Python 3.6 的 Meson 和 Ninja

dtc 1.8.1 要求 Meson ≥ 0.57。这里固定使用支持 Python 3.6 的 Meson 0.61.5，并安装适用于 x86_64 的 Ninja 预编译包。两者都装在当前用户的 Python 虚拟环境里。([raw.githubusercontent.com](https://raw.githubusercontent.com/dgibson/dtc/v1.8.1/meson.build))

```bash
python3 --version
gcc --version | head -n 1

python3 -m venv "$HOME/.venvs/dtc-build"
source "$HOME/.venvs/dtc-build/bin/activate"

python -m pip install 'pip==21.3.1'
python -m pip install 'meson==0.61.5' 'ninja==1.10.2.4'

meson --version
ninja --version
```

确认 `meson --version` 输出 `0.61.5`，`ninja --version` 输出以 `1.10.2` 开头的版本号。**后续步骤继续使用这个终端。**

### 3. 下载并校验 dtc 1.8.1 源码

这里使用 kernel.org 的正式发布包。下面的 SHA-256 来自上游校验清单。([kernel.org](https://www.kernel.org/pub/software/utils/dtc/))

```bash
mkdir -p "$HOME/src"
cd "$HOME/src"

curl -fL --retry 3 \
    -o dtc-1.8.1.tar.gz \
    https://www.kernel.org/pub/software/utils/dtc/dtc-1.8.1.tar.gz

echo '454e5cce748ce957c91e7f45e66da2cff5100ddb52155d7a909c43cbeaf1bcb0  dtc-1.8.1.tar.gz' \
    | sha256sum -c -
```

看到 `dtc-1.8.1.tar.gz: OK` 后解压并进入源码目录。

```bash
tar -xzf dtc-1.8.1.tar.gz
cd dtc-1.8.1
cat VERSION.txt
```

最后一条应输出 `1.8.1`。

### 4. 配置、编译并运行测试

下面的配置生成 `dtc`、`fdtget` 等命令，以及 `libfdt.so`、`libfdt.a` 和 C 头文件。Python 绑定、YAML 输出和 Valgrind 支持关闭，因此这次构建无需安装 SWIG 或 libyaml。`-Dwerror=false` 允许 GCC 4.8.5 显示警告后继续编译。([raw.githubusercontent.com](https://raw.githubusercontent.com/dgibson/dtc/v1.8.1/meson.build))

```bash
export DTC_PREFIX="/opt/dtc-1.8.1"

CC=gcc meson setup build \
    --prefix="$DTC_PREFIX" \
    --libdir=lib \
    -Dc_std=gnu11 \
    -Dwerror=false \
    -Dpython=disabled \
    -Dyaml=disabled \
    -Dvalgrind=disabled
```

这一步可能会输出一些信息，提示 Python 版本太低，我们不用管它。

配置成功后执行编译和测试。

```bash
meson compile -C build && meson test -C build --print-errorlogs
```

我验证时的摘要是 **`Ok: 8`、`Fail: 0`**。如果你的机器出现失败，详细日志在 `build/meson-logs/testlog.txt`。测试通过后继续安装。

### 5. 安装并确认使用的是 1.8.1

```bash
meson install -C build
```

把新安装的命令、动态库和 `pkg-config` 文件加入当前终端的搜索路径。

```bash
export PATH="$DTC_PREFIX/bin:$PATH"
export LD_LIBRARY_PATH="$DTC_PREFIX/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
export PKG_CONFIG_PATH="$DTC_PREFIX/lib/pkgconfig${PKG_CONFIG_PATH:+:$PKG_CONFIG_PATH}"

command -v dtc
dtc -v
pkg-config --modversion libfdt
```

第一条应指向你家目录里的 `opt/dtc-1.8.1/bin/dtc`。后两条预期输出为：

```text
Version: DTC 1.8.1
1.8.1
```

### 6. 验证 DTS 能编译成 DTB，并能读回属性

```bash
mkdir -p "$HOME/src/dtc-1.8.1-demo"
cd "$HOME/src/dtc-1.8.1-demo"

cat > demo.dts <<'EOF'
/dts-v1/;

/ {
    compatible = "demo,board";
};
EOF

dtc -I dts -O dtb -o demo.dtb demo.dts
fdtget -t s demo.dtb / compatible
```

看到 **`demo,board`**，说明设备树源码已成功编译，生成的 DTB 也能正常读取。

### 7. 验证自己的 C 程序能链接 libfdt

在同一个目录执行。这个小程序会调用 `fdt_create_empty_tree()`，在内存中创建一棵空设备树。

```bash
cat > check_libfdt.c <<'EOF'
#include <stdio.h>
#include <libfdt.h>

int main(void)
{
    char tree[1024] __attribute__((aligned(8)));
    int err = fdt_create_empty_tree(tree, sizeof(tree));

    if (err) {
        fprintf(stderr, "%s\n", fdt_strerror(err));
        return 1;
    }

    puts("libfdt OK");
    return 0;
}
EOF

gcc check_libfdt.c -o check_libfdt $(pkg-config --cflags --libs libfdt)
ldd ./check_libfdt | grep libfdt
./check_libfdt
```

`ldd` 那一行应指向 `$HOME/opt/dtc-1.8.1/lib/libfdt.so.1`，最后应输出 **`libfdt OK`**。到这里，`dtc` 和 C 版 `libfdt` 都已安装并验证完成。

以后打开新终端，使用已安装的 `dtc` 和 `libfdt` 时，重新设置第 4 步的 `DTC_PREFIX` 和第 5 步的三个 `export` 即可。只有再次使用 Meson 编译时才需要激活 Python 虚拟环境。