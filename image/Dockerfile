# yunshu 容器镜像（busybox:glibc 基座，多阶段构建）
#
# 旧的 debian:bookworm-slim 版本备份在 image/Dockerfile.bookworm-slim。
#
# 为什么用多阶段：
#   busybox:glibc 只有 busybox + glibc（单层 1.8 MiB），没有 dpkg/apt。
#   运行时需要的证书链、nft、libgcc_s、libz 在 builder 里用 apt 装好，
#   只把需要的文件 COPY 进最终镜像，不带 dpkg 数据库和包管理器。
#
# 镜像与基座都按 digest 固定，保证可复现。镜像固定 linux/arm64：
#   docker build --platform linux/arm64 -f image/Dockerfile .

# ---------- builder：只提供运行时文件，不进入最终镜像 ----------
FROM --platform=linux/arm64 debian:trixie-slim@sha256:65d15c0ac2dd6639a130a05ffaf36b9d60697ef8d07125d79aecaaa9871bc97b AS builder

RUN apt-get update \
 && apt-get install -y --no-install-recommends \
      ca-certificates \
      openssl \
      nftables \
      libgcc-s1 \
      zlib1g \
 && rm -rf /var/lib/apt/lists/*

# ---------- 最终镜像 ----------
FROM --platform=linux/arm64 busybox:glibc@sha256:5516c7597abcdb5e2e266dc8a8a7347621cd98a74be46e9006b9f3626f8cf83b

ARG PAYLOAD=dist/yunshu-headless-arm64
ARG YUNSHU_CORP_CODE=cpe
ARG YUNSHU_SP_ADDR=https://sp.eagleyun.cn/

# CA 证书：Go 二进制只认 /etc/ssl/certs/ca-certificates.crt；
# yunshu-daemon 会向 /usr/local/share/ca-certificates 写企业根证书后调用
# update-ca-certificates 重建 bundle，所以 openssl（rehash）和证书源也要带上。
# /usr/lib/ssl 下的符号链接在 COPY 后会指向宿主路径，在下面的 RUN 里重建。
COPY --from=builder /etc/ssl/certs /etc/ssl/certs
COPY --from=builder /etc/ssl/openssl.cnf /etc/ssl/openssl.cnf
COPY --from=builder /etc/ssl/private /etc/ssl/private
COPY --from=builder /etc/ca-certificates.conf /etc/ca-certificates.conf
COPY --from=builder /usr/share/ca-certificates /usr/share/ca-certificates
COPY --from=builder /usr/local/share/ca-certificates /usr/local/share/ca-certificates
COPY --from=builder /usr/sbin/update-ca-certificates /usr/sbin/update-ca-certificates
COPY --from=builder /usr/bin/openssl /usr/bin/openssl

# nft：daemon/libtunnel 配置网络；busybox 没有 nft applet
COPY --from=builder /usr/sbin/nft /usr/sbin/nft

# bash：entrypoint/login/connect 脚本 shebang 是 #!/bin/bash，
# busybox 基座没有 bash；它只额外依赖 libtinfo（下面已拷）和基座 libc。
COPY --from=builder /usr/bin/bash /usr/bin/bash
RUN ln -sfn /usr/bin/bash /bin/bash

# 共享库：payload 的 NEEDED（libgcc_s/libz/libdl）
# + openssl（libssl/libcrypto，update-ca-certificates 用）
# + nft 依赖链（libnftables/libnftnl/libmnl/libgmp/libjansson/libxtables/libedit/libbsd/libtinfo/libmd）
# 拷到 /lib/aarch64-linux-gnu：busybox 基座的 ld.so 默认搜索路径是
# /lib/aarch64-linux-gnu、/usr/lib/aarch64-linux-gnu、/lib、/usr/lib，
# 拷进 /usr/lib 下的子目录需要 ldconfig 才认，拷 /lib/aarch64-linux-gnu 直接生效。
# libzstd1 是 libssl3 的 NEEDED。
COPY --from=builder \
    /usr/lib/aarch64-linux-gnu/libgcc_s.so.1 \
    /usr/lib/aarch64-linux-gnu/libz.so.1 \
    /usr/lib/aarch64-linux-gnu/libdl.so.2 \
    /usr/lib/aarch64-linux-gnu/libzstd.so.1 \
    /usr/lib/aarch64-linux-gnu/libssl.so.3 \
    /usr/lib/aarch64-linux-gnu/libcrypto.so.3 \
    /usr/lib/aarch64-linux-gnu/libnftables.so.1 \
    /usr/lib/aarch64-linux-gnu/libnftnl.so.11 \
    /usr/lib/aarch64-linux-gnu/libmnl.so.0 \
    /usr/lib/aarch64-linux-gnu/libgmp.so.10 \
    /usr/lib/aarch64-linux-gnu/libjansson.so.4 \
    /usr/lib/aarch64-linux-gnu/libxtables.so.12 \
    /usr/lib/aarch64-linux-gnu/libedit.so.2 \
    /usr/lib/aarch64-linux-gnu/libbsd.so.0 \
    /usr/lib/aarch64-linux-gnu/libtinfo.so.6 \
    /usr/lib/aarch64-linux-gnu/libmd.so.0 \
    /lib/aarch64-linux-gnu/

# openssl 证书目录：生成 ca-certificates.crt，并补齐 /usr/lib/ssl 链接
# （与 Debian openssl 包一致，链接用绝对路径，容器内解析）。
RUN set -eu; \
    /usr/sbin/update-ca-certificates; \
    mkdir -p /usr/lib/ssl; \
    ln -sfn /etc/ssl/certs /usr/lib/ssl/certs; \
    ln -sfn /etc/ssl/openssl.cnf /usr/lib/ssl/openssl.cnf; \
    ln -sfn /etc/ssl/private /usr/lib/ssl/private; \
    ln -sfn /etc/ssl/certs/ca-certificates.crt /usr/lib/ssl/cert.pem; \
    test -s /etc/ssl/certs/ca-certificates.crt

COPY ${PAYLOAD}/opt/apps/yunshu/files/bin/ /opt/apps/yunshu/files/bin/
COPY ${PAYLOAD}/opt/apps/yunshu/files/config/version.ini /usr/local/share/yunshu/version.ini

# 架构校验（镜像固定 arm64）：e_machine 在 ELF 头偏移 18，arm64 为 b7 00。
# busybox 的 od 不支持 -j，用 tail 定位。
RUN set -eu; \
    _m="$(tail -c +19 /opt/apps/yunshu/files/bin/yunshu-daemon | od -An -tx1 -N2 | tr -d ' ')"; \
    if [ "${_m}" != "b700" ]; then \
      echo "payload 架构与镜像架构不符: 镜像=arm64 期望 e_machine=b700 实际=${_m}" >&2; \
      echo "arm64 镜像需 PAYLOAD=dist/yunshu-headless-arm64" >&2; \
      exit 1; \
    fi; \
    echo "架构校验通过: e_machine=${_m} payload=${PAYLOAD}"

RUN mkdir -p /var/lib/yunshu /var/log \
 && for d in config socket tmp bak logs; do ln -sfn "/var/lib/yunshu/$d" "/opt/apps/yunshu/files/$d"; done \
 && chmod 1777 /tmp

COPY image/entrypoint.sh /usr/local/bin/entrypoint.sh
COPY image/login.sh      /usr/local/bin/yunshu-login.sh
COPY image/connect.sh    /usr/local/bin/yunshu-connect.sh
RUN chmod 0755 /usr/local/bin/entrypoint.sh \
               /usr/local/bin/yunshu-login.sh \
               /usr/local/bin/yunshu-connect.sh

ENV YUNSHU_CORP_CODE=${YUNSHU_CORP_CODE} \
    YUNSHU_SP_ADDR=${YUNSHU_SP_ADDR} \
    YUNSHU_STATE_DIR=/var/lib/yunshu \
    YUNSHU_BIN=/opt/apps/yunshu/files/bin/yunshu \
    YUNSHU_LOGIN_HTTP_ADDR=0.0.0.0 \
    YUNSHU_LOGIN_HTTP_PORT=8080

VOLUME ["/var/lib/yunshu"]
EXPOSE 8080
ENTRYPOINT ["/usr/local/bin/entrypoint.sh"]
