# 安全 Checklist

## 鉴权与授权
- [ ] 所有非公开接口都有鉴权
- [ ] 权限检查在服务端执行（不依赖前端隐藏）
- [ ] 敏感操作需要二次验证（密码 / 验证码）
- [ ] Token 有合理过期时间和刷新机制
- [ ] Session / Cookie 设了 Secure / HttpOnly / SameSite

## 输入校验
- [ ] 所有用户输入都做了校验（类型、长度、格式、范围）
- [ ] 文件上传限制了类型和大小
- [ ] URL / 路径参数防穿越（`../`）

## 注入防护
- [ ] SQL：用参数化查询 / ORM，不拼字符串
- [ ] 命令注入：不用 user input 拼 shell
- [ ] XSS：输出前转义、用 React/Vue 默认转义机制
- [ ] SSRF：限制服务端发起的请求目标

## 敏感数据
- [ ] 密码用 bcrypt / argon2 哈希存储
- [ ] PII（身份证、手机号、银行卡）加密存储
- [ ] 日志不打印敏感信息（密码、token、身份证）
- [ ] 不在前端存敏感信息

## 传输
- [ ] 强制 HTTPS
- [ ] HSTS 已开启
- [ ] 内部服务通信加密（mTLS / VPC）

## 依赖
- [ ] 定期跑依赖漏洞扫描（npm audit / pip-audit / dependabot）
- [ ] 关注 CVE 通告
- [ ] 锁定依赖版本（lockfile 提交）

## 配置
- [ ] secrets 不在代码 / 镜像里
- [ ] 用密钥管理服务（Vault / AWS Secrets Manager）
- [ ] 默认密码、调试接口、示例账号都关掉

## 安全 Header
- [ ] Content-Security-Policy
- [ ] X-Frame-Options
- [ ] X-Content-Type-Options
- [ ] Referrer-Policy
- [ ] Permissions-Policy

## 限流与防爬
- [ ] 关键接口加限流
- [ ] 登录接口防暴力破解
- [ ] 验证码 / 人机验证

## 审计
- [ ] 关键操作有日志（谁、何时、做了什么）
- [ ] 日志不可篡改（独立存储）
