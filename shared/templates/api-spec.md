# API Spec — {接口名}

## 基本信息
- **方法**：GET / POST / PUT / DELETE / PATCH
- **路径**：`/api/v1/resource/{id}`
- **鉴权**：Bearer Token / Cookie / 公开
- **限流**：xx req/min

## 请求

### Headers
```
Authorization: Bearer <token>
Content-Type: application/json
```

### Path / Query Params
| 参数 | 类型 | 必填 | 说明 |
|---|---|---|---|
| id | string | ✓ | 资源 ID |
| page | int | ✗ | 页码，默认 1 |

### Body (JSON)
```json
{
  "field1": "string",
  "field2": 0,
  "field3": ["..."]
}
```

字段说明：
- `field1`: 描述、约束（长度、格式）
- `field2`: 描述、范围

## 响应

### 成功（200）
```json
{
  "code": 0,
  "data": {
    "id": "xxx",
    "createdAt": "2026-04-07T10:00:00Z"
  }
}
```

### 错误
| HTTP | code | message | 场景 |
|---|---|---|---|
| 400 | 1001 | 参数错误 | 校验失败 |
| 401 | 1002 | 未授权 | token 缺失/过期 |
| 403 | 1003 | 无权限 | 用户无权访问 |
| 404 | 1004 | 资源不存在 | id 找不到 |
| 500 | 5000 | 服务器错误 | 兜底 |

## 示例

### curl
```bash
curl -X POST https://api.example.com/v1/resource \
  -H "Authorization: Bearer xxx" \
  -H "Content-Type: application/json" \
  -d '{"field1":"value"}'
```

## 备注
- 幂等性：是否幂等
- 副作用：是否会产生事件 / 通知
- 关联接口
