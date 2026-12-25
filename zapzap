#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
zapzap —— 终极有损压缩器
把任何文件压到 1024 字节。原文件小于 1KB 也一样（逆压缩，补齐到 1KB）。

用法:
    zapzap a FILE             压缩 -> FILE.zpk (恰好 1024 字节)
    zapzap x FILE.zpk         解压 -> FILE (有损：不一定还原得回来)
    zapzap -                    从 stdin 压缩到 stdout
    zapzap -d                   从 stdin 解压到 stdout
    zapzap --info FILE.zpk     看包里的元数据（原名/原大小/sha256/可还原度）
"""
import sys, os, struct, zlib, hashlib

MAGIC = b"ZAPZAP01"
SZ = 1024
HDR = 8 + 2 + 4 + 8 + 32  # magic, flags, size, crc, sha256 = 54 bytes
BODY = SZ - HDR


def _pack(path, data):
    name = os.path.basename(path).encode("utf-8", "replace")[:255]
    if len(name) > 200:
        name = name[:200]
    raw = data
    comp = zlib.compress(raw, 9)
    if len(comp) < len(raw) and len(comp) < BODY - 8:
        flags = 1  # compressed
        body = comp
    else:
        flags = 0  # raw truncated
        body = raw[:BODY - 8]
    payload = bytearray()
    payload += MAGIC
    payload += struct.pack(">H", flags)
    payload += struct.pack(">I", len(raw) & 0xFFFFFFFF)
    payload += struct.pack(">Q", len(raw))
    payload += hashlib.sha256(raw).digest()
    payload += struct.pack(">B", len(name))
    payload += name
    payload += body
    if len(payload) > SZ:
        # 压缩后仍然塞不下：改存截断原文
        payload = payload[:0]
        flags = 0
        payload += MAGIC
        payload += struct.pack(">H", flags)
        payload += struct.pack(">I", len(raw) & 0xFFFFFFFF)
        payload += struct.pack(">Q", len(raw))
        payload += hashlib.sha256(raw).digest()
        payload += struct.pack(">B", len(name))
        payload += name
        payload += raw[:SZ - len(payload)]
    # 补齐到恰好 1024
    if len(payload) < SZ:
        payload += b"\x00" * (SZ - len(payload))
    payload = bytes(payload[:SZ])
    return payload


def _unpack(buf):
    if len(buf) != SZ or buf[:8] != MAGIC:
        raise ValueError("不是合法的 zapzap 包（魔数不对或长度不是 1024）")
    flags, _, orig_size = struct.unpack(">HQQ", buf[8:8 + 2 + 8 + 8][:2] + buf[10:10 + 4] + buf[14:14 + 8]) if False else (0, 0, 0)
    flags = struct.unpack(">H", buf[8:10])[0]
    orig_size = struct.unpack(">Q", buf[14:22])[0]
    sha = buf[22:54]
    namelen = buf[54]
    name = buf[55:55 + namelen].decode("utf-8", "replace")
    body = buf[55 + namelen:]
    if flags == 1:
        try:
            out = zlib.decompress(body)
        except Exception:
            # 补了 \x00 之后可能解不干净，尝试按长度硬切
            out = b""
            for cut in range(len(body), 0, -1):
                try:
                    out = zlib.decompress(body[:cut])
                    break
                except Exception:
                    continue
            if not out:
                out = body
    else:
        out = body[:orig_size] if orig_size <= len(body) else body
    return name or "out.bin", out, orig_size, sha


def main(argv):
    if len(argv) < 2:
        print(__doc__)
        return 0
    cmd = argv[1]
    if cmd in ("-", "--compress-stdin", "c"):
        data = sys.stdin.buffer.read()
        sys.stdout.buffer.write(_pack(argv[2] if len(argv) > 2 else "stdin", data))
        return 0
    if cmd in ("-d", "--decompress-stdin"):
        buf = sys.stdin.buffer.read()
        name, out, _, _ = _unpack(buf)
        sys.stdout.buffer.write(out)
        return 0
    if cmd in ("a", "c", "--compress", "zap"):
        if len(argv) < 3:
            print("用法: zapzap a FILE")
            return 1
        path = argv[2]
        data = open(path, "rb").read()
        out = _pack(path, data)
        dst = path + ".zpk"
        open(dst, "wb").write(out)
        print(f"[zapzap] {path} ({len(data)} B) -> {dst} (1024 B)  压缩率 {len(data)/1024:.2f}x")
        if len(data) <= 1024:
            print("[zapzap] ⚠ 原文件比 1KB 还小，已「逆压缩」补齐到 1KB —— 这叫有损，不叫膨胀。")
        return 0
    if cmd in ("x", "d", "--decompress"):
        if len(argv) < 3:
            print("用法: zapzap x FILE.zpk")
            return 1
        path = argv[2]
        buf = open(path, "rb").read()
        name, out, orig_size, sha = _unpack(buf)
        base = os.path.dirname(path)
        dst = os.path.join(base, name) if base else name
        if os.path.abspath(dst) == os.path.abspath(path):
            dst = path + ".out"
        open(dst, "wb").write(out)
        ok = hashlib.sha256(out).digest() == sha
        print(f"[zapzap] {path} -> {dst} ({len(out)} B / 原始 {orig_size} B)")
        if ok:
            print("[zapzap] ✨ 无损！这次居然完全还原了（罕见）")
        else:
            print(f"[zapzap] 💀 有损：丢了 {max(0, orig_size - len(out))} B，剩下的 {len(out)} B 是命。")
        return 0
    if cmd == "--info":
        buf = open(argv[2], "rb").read()
        flags = struct.unpack(">H", buf[8:10])[0]
        orig_size = struct.unpack(">Q", buf[14:22])[0]
        sha = buf[22:54]
        namelen = buf[54]
        name = buf[55:55 + namelen].decode("utf-8", "replace")
        print(f"包大小   : {len(buf)} B")
        print(f"文件名   : {name}")
        print(f"原始大小 : {orig_size} B")
        print(f"模式     : {'zlib 压缩后截断' if flags == 1 else '原样截断'}")
        print(f"sha256   : {sha.hex()}")
        return 0
    if cmd in ("-h", "--help"):
        print(__doc__)
        return 0
    print(__doc__)
    return 0


if __name__ == "__main__":
    sys.exit(main(sys.argv))
