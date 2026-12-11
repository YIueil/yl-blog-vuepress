---
date: 2026-12-11 17:28:00
pageClass: blue-archive
tags:
  - 实战
categories:
  - Nginx
---
# Nginx 配置 QPS 和最大并发连接数

## 1 配置 Zone 字典（http 块）
```
    # IP 并发连接数
    limit_conn_zone $binary_remote_addr zone=ytgzrest_perip:10m;
    # 全局并发连接数
    limit_conn_zone $server_name        zone=ytgzrest_global:10m;
    
    # IP QPS
    limit_req_zone  $binary_remote_addr zone=ytgzrest_qps_perip:10m rate=10r/s;
    # 全局QPS
    limit_req_zone  $server_name        zone=ytgzrest_qps_global:10m rate=50r/s;
```

## 2 配置 location（server 块）
```
	location /DapREST/ {
			proxy_read_timeout 600;
			proxy_send_timeout 600;
			proxy_connect_timeout 600;
			
			# 新增: 并发数 限制*
			limit_conn ytgzrest_perip  30;
			limit_conn ytgzrest_global 100;   # 全局最多N个并发
			limit_conn_status 503;

			# 新增: QPS 限制*
			limit_req zone=ytgzrest_qps_perip  burst=80  nodelay;
			limit_req zone=ytgzrest_qps_global burst=200 nodelay;
			limit_req_status 503;

			# 分流日志
			access_log /var/log/nginx/access_DapREST.log main;
			
			# 统一设置header信息，以便应用能够获得实际的访问地址而不是nginx的地址
			proxy_set_header Host $http_host;
			proxy_set_header X-Real-IP $remote_addr;
			proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
			# proxy_set_header X-Forwarded-Port $server_port;
			proxy_set_header X-Forwarded-Proto $scheme;
			proxy_pass http://ytgzrest/DapREST/;
	}
```

## 3 测试和验证
测试配置是否正确：`sudo nginx -t`
查看限流日志：`tail -f /var/log/nginx/error.log | grep -E "limiting"`
- 出现 `limiting requests, excess: x.xxx by zone "ytgzrest_qps_perip"`：说明该客户端请求太快，**触发了 QPS 限流**。
- 出现 `limiting connections by zone "ytgzrest_perip"`：说明该客户端保持了大量长连接未释放，**触发了并发数限制**。
- 出现 `limiting connections by zone "ytgzrest_global"`：说明所有客户端的连接总和过大，**触发了全局并发限制**，后端可能处于堵塞状态，可能需要调整参数或者优化应用。
## 4 扩展 max_conns
前三节内容，控制的是nginx上层的应用请求，也就是对通过nginx的请求进行限流。另外可以通过max_conns对nginx下游的应用进行流量控制实现对下游应用保护。