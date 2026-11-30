# seesee-decoders

SEESEE(西西图)外挂解码器发行仓。主程序 1.6.25 起把 AVIF / JPEG XL 解码器做成可选外挂,放在 `SEESEE.exe` 同目录的 `Decoder\` 下即生效。

## 下载

| 解码器 | 支持格式 | 文件 | 解码库 |
|---|---|---|---|
| AVIF | `.avif` | [`ssdec_avif-1.0.0.zip`](../../releases/download/v1/ssdec_avif-1.0.0.zip) | libavif 1.4.2 + dav1d 1.5.5 |
| JPEG XL | `.jxl` | [`ssdec_jxl-1.0.0.zip`](../../releases/download/v1/ssdec_jxl-1.0.0.zip) | libjxl 0.14.0 |

## 安装

1. 下载 zip,解压得到 `ssdec_avif.dll`(或 `ssdec_jxl.dll`)
2. 放到 SEESEE 目录下:
   ```
   SEESEE\
   ├─ SEESEE.exe
   └─ Decoder\
      ├─ avif\ssdec_avif.dll
      └─ jxl\ssdec_jxl.dll
   ```
3. 不用重启,在 SEESEE 的 **工具 → 解码器管理** 里点"刷新",或下次打开图片时自动识别

SEESEE 1.6.26+ 可在"解码器管理"里直接在线下载安装。

## 校验(SHA-256)

```
ssdec_avif-1.0.0.zip  36e4791b1e3c32695d9a82f5fe448a1e0342ea0b527ae931321cb90442080bb4
ssdec_jxl-1.0.0.zip   99b8d1f3a47b38ac946fb44fe8cefe2bf6f4afd8422d8c712891edd75f8d3ac0
```

Windows 下验证:`certutil -hashfile <文件名> SHA256`

## 说明

- 每个 DLL 自包含(只依赖系统 KERNEL32.dll),不需要安装任何运行库
- 解码器源码工程在 SEESEE 主仓库 `win32/decoder/`,接口约定见 `win32/src/decoder.h`
