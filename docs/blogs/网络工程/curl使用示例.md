---
date: 2026-11-17 10:07:23
pageClass: blue-archive
tags:
  - 未分类
categories:
  - 网络工程
---

# curl 使用示例
## Windows
``` powershell
curl.exe --location --request POST "http://100.64.18.193:8084/synRest/exc/commonTempFileDownload?data=902ef761be080fa39a92dd84ab4b0cbdf3916da37fb1263692e8c324c4e23f9c" `
--header "access_token: 7e3a19de-bbdd-4b7f-aa02-94434e276122" `
--output ".\714921.zip"
```

## Linux
```bash
curl --location --request POST 'http://100.64.18.193:8084/synRest/exc/commonTempFileDownload?data=902ef761be080fa39a92dd84ab4b0cbda1c517c1650795f5a002c0b015c6b79a' \
--header 'access_token: 7e3a19de-bbdd-4b7f-aa02-94434e276122'
```