# CentoS 7.8 编译 Spike

Date: 2026-12-07

### 安装依赖包

```sh
# 安装 Device Tree Compiler
sudo yum install dtc

# 这句不要运行了，默认的 boost 版本太低
# sudo yum install boost-devel

sudo yum install centos-release-scl-rh
sudo yum install devtoolset-11-gcc devtoolset-11-gcc-c++

# 确认使用 g++ 版本是 11.2 以上
scl enable devtoolset-11 bash
g++ --version
```

### 自己编译一套 boost 1.82 版本

boost_instll.sh

```sh
BOOST_PREFIX="/opt/boost-1.82.0"

(
  set -e
  mkdir -p "boost"
  cd "boost"
  curl -fLO https://archives.boost.io/release/1.82.0/source/boost_1_82_0.tar.gz
  tar -xzf boost_1_82_0.tar.gz
  cd boost_1_82_0
  ./bootstrap.sh --prefix="$BOOST_PREFIX" --with-libraries=regex,system
  ./b2 -j"$(nproc)" toolset=gcc cxxstd=20 link=shared install
)
```

#### 安装 boost 1.82

```sh
chmod a+x boost_instll.sh
./boost_instll.sh
```

### 克隆 Spike 仓库

```sh
git clone https://github.com/riscv-software-src/riscv-isa-sim.git
git submodule update --init --recursive
```

### 构建 Spike

```sh
cd riscv-isa-sim
mkdir -p build-gcc11-boost182
cd build-gcc11-boost182
export BOOST_PREFIX="/opt/boost-1.82.0"
echo $BOOST_PREFIX


# 配置编译参数，下面是同一条命令
CC=gcc CXX=g++ \
CXXFLAGS="-Wno-error=maybe-uninitialized" \
LDFLAGS="-Wl,-rpath,$BOOST_PREFIX/lib" \
../configure --prefix="/opt/spike"  --with-boost="$BOOST_PREFIX" \    --with-boost-libdir="$BOOST_PREFIX/lib"


# 编译
make -j"$(nproc)"

sudo make install
```

### 验证

```sh
/opt/spike/bin/spike
```


### boost lib 改为相对路径

```sh
ldd ./spike
patchelf --set-rpath '$ORIGIN/../boost-1.82.0/lib' ./spike
ldd ./spike
```