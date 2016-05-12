1.torch的docker镜像
https://github.com/vifino/docker-torch-alpine
```

[wanghs@db2 docker-umaru]$ cat Dockerfile

####################
# Torch Dockerfile #
#   Alpine-based   #
####################
FROM alpine

MAINTAINER wanghaisheng

RUN \
        echo http://dl-cdn.alpinelinux.org/alpine/edge/testing >> /etc/apk/repositories && \
        sed -i 's/dl-cdn.alpinelinux.org/mirrors.ustc.edu.cn/' /etc/apk/repositories && \
        apk update && \
        apk upgrade && \
        apk add \
                alpine-sdk openblas-dev cmake curl readline-dev ncurses ncurses-dev wget \
                git gnuplot unzip libjpeg-turbo-dev libpng-dev gfortran perl openssl-dev \
                imagemagick-dev graphicsmagick-dev fftw-dev zeromq-dev bash jemalloc-dev \
        && \
        git clone https://github.com/torch/distro.git /usr/src/torch --recursive && \
        git clone --depth=1 --branch=v2.1 https://github.com/luajit/luajit /usr/src/luajit && \
        cd /usr/src/torch && \
                sed -i 's/PREFIX=\$.*/PREFIX=\/torch/g' install.sh && \
                sed -i "s/\-DHAVE_MALLOC_USABLE_SIZE=1/\-DHAVE_MALLOC_USABLE_SIZE=0/" /usr/src/torch/pkg/torch/lib/TH/CMakeLists.txt && \
                mkdir /torch && \
                ./install.sh && \
                ln -sf /torch/bin/torch-activate /etc/profile.d/torch.sh && \
        cd /usr/src/luajit && \
                make PREFIX=/torch LDFLAGS="-ljemalloc" && \
                make PREFIX=/torch LDFLAGS="-ljemalloc" install && \
                ln -sf luajit-2.1.0-beta1 /torch/bin/luajit && \
                rm /torch/lib/libluajit.so && ln -sf /torch/lib/libluajit-5.1.so /torch/lib/libluajit.so && \
                cp /torch/lib/pkgconfig/luajit.pc /usr/lib/pkgconfig/luajit.pc && \
                ln -sf /torch/bin/* /usr/bin/ && \
                ln -sf /torch/lib/pkgconfig/* /usr/lib/pkgconfig/* && \
                ln -sf /torch/include/* /usr/include && \
        cd / && \
        rm -rf /usr/src && \
        apk del --purge cmake perl && \
        rm -rf /var/cache/apk/*

# Lua Path and more.
env LUA_PATH '/root/.luarocks/share/lua/5.1/?.lua;/root/.luarocks/share/lua/5.1/?/init.lua;/torch/share/lua/5.1/?.lua;/torch/share/lua/5.1/?/init.lua;./?.lua;/torch/share/luajit-2.1.0-beta1/?.lua;/usr/local/share/lua/5.1/?.lua;/usr/local/share/lua/5.1/?/init.lua'
env LUA_CPATH '/root/.luarocks/lib/lua/5.1/?.so;/torch/lib/?.so;/torch/lib/lua/5.1/?.so;./?.so;/usr/local/lib/lua/5.1/?.so;/usr/local/lib/lua/5.1/loadall.so'

CMD ["/torch/bin/luajit", "-ltorch"]

```

```

[wanghs@db2 docker-umaru]$ cat torch.pc
# Package information for Torch7 to be used by pkg-config.
majver=2
minver=1
relver=0
version=${majver}.${minver}.${relver}
abiver=5.1

prefix=/torch
multilib=lib
exec_prefix=${prefix}
libdir=${exec_prefix}/lib
libname=luajit
includedir=${prefix}/include

INSTALL_LMOD=${prefix}/share/lua/${abiver}
INSTALL_CMOD=${prefix}/lib/lua/${abiver}

Name: LuaJIT
Description: Just-in-time compiler for Lua
URL: http://luajit.org
Version: ${version}
Requires:
Libs: -L${libdir} -l${libname}
Libs.private: -Wl,-E -lm -ldl

```
2. umaru的docker镜像
torch (and following packages)
image
nn/cunn
optim
rnn
json
utf8
torchRBM

```
luarocks install image
luarocks install nn
luarocks install cunn
luarocks install optim
luarocks install rnn
luarocks install json
luarocks install utf8
luarocks install torchRBM
```

3.使用torch7官方推荐的安装方法
会提示alpine linux不支持此种方式安装
```

[wanghs@db2 ~]$ cat ocr/docker-umaru/Dockerfile

####################
# Torch Dockerfile #
#   Alpine-based   #
####################
FROM alpine

MAINTAINER wanghaisheng

RUN \
        echo http://dl-cdn.alpinelinux.org/alpine/edge/testing >> /etc/apk/repositories && \
        sed -i 's/dl-cdn.alpinelinux.org/mirrors.ustc.edu.cn/' /etc/apk/repositories && \
        apk update && \
        apk upgrade && \
        apk add \
                alpine-sdk openblas-dev cmake curl readline-dev ncurses ncurses-dev wget \
                git gnuplot unzip libjpeg-turbo-dev libpng-dev gfortran perl openssl-dev \
                imagemagick-dev graphicsmagick-dev fftw-dev zeromq-dev bash jemalloc-dev \
        && \
        git clone https://github.com/torch/distro.git /usr/src/torch --recursive && \
        git clone --depth=1 --branch=v2.1 https://github.com/luajit/luajit /usr/src/luajit && \
        cd /usr/src/torch && \
                sed -i 's/PREFIX=\$.*/PREFIX=\/torch/g' install.sh && \
                sed -i "s/\-DHAVE_MALLOC_USABLE_SIZE=1/\-DHAVE_MALLOC_USABLE_SIZE=0/" /usr/src/torch/pkg/torch/lib/TH/CMakeLists.txt && \
                mkdir /torch && \
                ./install.sh && \
                ln -sf /torch/bin/torch-activate /etc/profile.d/torch.sh && \
        cd /usr/src/luajit && \
                make PREFIX=/torch LDFLAGS="-ljemalloc" && \
                make PREFIX=/torch LDFLAGS="-ljemalloc" install && \
                ln -sf luajit-2.1.0-beta1 /torch/bin/luajit && \
                rm /torch/lib/libluajit.so && ln -sf /torch/lib/libluajit-5.1.so /torch/lib/libluajit.so && \
                cp /torch/lib/pkgconfig/luajit.pc /usr/lib/pkgconfig/luajit.pc && \
                ln -sf /torch/bin/* /usr/bin/ && \
                ln -sf /torch/lib/pkgconfig/* /usr/lib/pkgconfig/* && \
                ln -sf /torch/include/* /usr/include && \
        cd / && \
        rm -rf /usr/src && \
        apk del --purge cmake perl && \
        rm -rf /var/cache/apk/*

# Lua Path and more.
env LUA_PATH '/root/.luarocks/share/lua/5.1/?.lua;/root/.luarocks/share/lua/5.1/?/init.lua;/torch/share/lua/5.1/?.lua;/torch/share/lua/5.1/?/init.lua;./?.lua;/torch/share/luajit-2.1.0-beta1/?.lua;/usr/local/share/lua/5.1/?.lua;/usr/local/share/lua/5.1/?/init.lua'
env LUA_CPATH '/root/.luarocks/lib/lua/5.1/?.so;/torch/lib/?.so;/torch/lib/lua/5.1/?.so;./?.so;/usr/local/lib/lua/5.1/?.so;/usr/local/lib/lua/5.1/loadall.so'

CMD ["/torch/bin/luajit", "-ltorch"]
[wanghs@db2 ~]$ cat ocr/docker-umaru/Dockerfile.failed.notsupport.alpine
From datacenter/torch7

env LUA_PATH '/root/.luarocks/share/lua/5.1/?.lua;/root/.luarocks/share/lua/5.1/?/init.lua;/torch/share/lua/5.1/?.lua;/torch/share/lua/5.1/?/init.lua;./?.lua;/torch/share/luajit-2.1.0-beta1/?.lua;/usr/local/share/lua/5.1/?.lua;/usr/local/share/lua/5.1/?/init.lua'
env LUA_CPATH '/root/.luarocks/lib/lua/5.1/?.so;/torch/lib/?.so;/torch/lib/lua/5.1/?.so;./?.so;/usr/local/lib/lua/5.1/?.so;/usr/local/lib/lua/5.1/loadall.so'


# Build Luarocks.

RUN  wget http://luarocks.org/releases/luarocks-2.3.0.tar.gz && \
     tar zxpf luarocks-2.3.0.tar.gz && \
     cd luarocks-2.3.0 && \
     ./configure;  make bootstrap




RUN     luarocks install image && \
        luarocks install nn  && \
        luarocks install cunn && \
        luarocks install optim && \
        luarocks install rnn && \
        luarocks install json && \
        luarocks install utf8 && \
        luarocks install torchRBM

RUN git clone https://github.com/edward-zhu/umaru.git && \
    cd umaru && mkdir work && \
    ./build.sh

WORKDIR /umaru/work
VOLUME /umaru/work

```