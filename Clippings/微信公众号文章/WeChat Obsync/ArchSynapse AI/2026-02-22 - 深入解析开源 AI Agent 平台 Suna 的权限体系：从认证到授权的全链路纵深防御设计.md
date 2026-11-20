---
source_url: "https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038700&idx=1&sn=986ee39f64d0aabef2dd3807a9b07abc&chksm=81201779b6579e6f51a9b246479d75380721e34cb1445e96ed9da7b7e8719bf53923e9adf0fd"
title: "深入解析开源 AI Agent 平台 Suna 的权限体系：从认证到授权的全链路纵深防御设计"
account: "ArchSynapse AI"
published_at: "2026-02-22 22:00:00"
saved_at: "2026-11-15 12:22:01"
sync_id: "art_1014a7393c4841b393a1bc04e9d30efc"
parse_status: "ok"
---

# 深入解析开源 AI Agent 平台 Suna 的权限体系：从认证到授权的全链路纵深防御设计

![图片 1](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_1.gif)

![图片 2](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_2.gif)

![图片 3](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_3.svg)

![图片 4](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_4.gif)

![图片 5](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_5.svg)

![图片 6](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_6.svg)

![图片 7](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_7.svg)

![图片 8](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_8.svg)

![图片 9](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_9.svg)

![图片 10](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_10.svg)

![图片 11](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_11.svg)

![图片 12](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_12.gif)

![图片 13](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_13.svg)

![图片 14](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_14.svg)

![图片 15](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_15.svg)

![图片 16](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_16.svg)

![图片 17](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_17.svg)

![图片 18](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_18.svg)

![图片 19](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_19.svg)

![图片 20](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_20.svg)

![图片 21](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_21.svg)

![图片 22](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_22.svg)

![图片 23](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_23.svg)

![图片 24](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_24.svg)

![图片 25](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_25.svg)

![图片 26](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_26.gif)

![图片 27](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_27.svg)

![图片 28](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_28.svg)

![图片 29](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_29.svg)

![图片 30](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_30.svg)

![图片 31](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_31.svg)

![图片 32](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_32.gif)

![图片 33](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_33.svg)

![图片 34](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_34.svg)

![图片 35](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_35.svg)

![图片 36](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_36.svg)

![图片 37](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_37.svg)

![图片 38](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_38.svg)

![图片 39](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_39.gif)

![图片 40](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_40.svg)

![图片 41](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_41.svg)

![图片 42](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_42.svg)

![图片 43](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_43.svg)

![图片 44](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_44.gif)

![图片 45](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_45.gif)

![图片 46](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_46.svg)

![图片 47](附件资源/深入解析开源%20AI%20Agent%20平台%20Suna%20的权限体系：从认证到授权的全链路纵深防御设计/img_47.gif)

# 山际见来烟，竹中窥落日

## 引言

在 AI Agent 平台的安全架构中，权限系统是最核心也最复杂的基础设施之一。Suna 作为一个开源的 AI Agent 平台，其权限体系采用了**五层纵深防御**（Defense in Depth）的设计理念，从前端路由守卫到数据库行级安全策略，构建了一套完整的认证授权体系。

本文将从架构设计、认证机制、授权模型、数据库安全策略、前端保护等多个维度，结合源码实现，完整剖析 Suna 的权限系统设计。

## 一、整体架构概览

Suna 的权限体系采用五层防御架构，每一层都有明确的职责边界：

```
┌─────────────────────────────────────────────────────────┐
│  第 1 层：前端路由守卫（Next.js Middleware）                 │
│  职责：路由级别的访问控制 + 订阅状态检查                       │
├─────────────────────────────────────────────────────────┤
│  第 2 层：前端 Auth Context（React AuthProvider）           │
│  职责：会话管理 + Token 自动注入 + 角色感知 UI               │
├─────────────────────────────────────────────────────────┤
│  第 3 层：后端认证层（JWT / API Key 验证）                   │
│  职责：身份验证 + 多种认证方式支持                            │
├─────────────────────────────────────────────────────────┤
│  第 4 层：后端授权层（RBAC + 资源级授权）                     │
│  职责：角色权限检查 + 资源所有权验证                          │
├─────────────────────────────────────────────────────────┤
│  第 5 层：数据库 RLS 策略（Supabase Row Level Security）    │
│  职责：数据库级别的行级访问控制（最后防线）                     │
└─────────────────────────────────────────────────────────┘
```

这五层结构遵循了"永远不要信任上一层"的安全原则——即使前端路由被绕过、即使 API 认证被突破，数据库层的 RLS 策略依然会阻止未授权的数据访问。

## 二、认证机制：多方式身份验证

Suna 支持三种认证方式，适应不同的使用场景。

### 2.1 JWT Token 认证（主要方式）

JWT 认证是面向 Web/Mobile 前端用户的主要认证方式。Suna 同时支持 HS256（传统模式）和 ES256（新版 Supabase JWT Signing Keys）两种签名算法。

核心验证流程在  `backend/core/utils/auth_utils.py`  中实现：

```
async def _decode_jwt_with_verification_async(token: str) -> dict:
    """
    Decode and verify JWT token using Supabase JWT secret or JWKS.
    Supports both HS256 (legacy) and ES256 (new JWT Signing Keys).
    """
    # 1. 先解码 Header，获取算法类型
    unverified_header = jwt.get_unverified_header(token)
    algorithm = unverified_header.get('alg')
    kid = unverified_header.get('kid')

    # 2. ES256：通过 JWKS 端点获取公钥验证
    if algorithm == 'ES256'and kid:
        jwks = await _fetch_jwks()
        public_key = _get_public_key_from_jwks(jwks, kid)
        return jwt.decode(token, public_key, algorithms=["ES256"],
                         options={"verify_signature": True, "verify_exp": True})

    # 3. HS256：使用 JWT Secret 直接验证
    if algorithm == 'HS256':
        jwt_secret = config.SUPABASE_JWT_SECRET
        return jwt.decode(token, jwt_secret, algorithms=["HS256"],
                         options={"verify_signature": True, "verify_exp": True})
```

关键设计点：

- JWKS 缓存 ：ES256 公钥从 Supabase JWKS 端点获取后缓存 1 小时，避免频繁的网络请求。缓存失效时如果获取新密钥失败，会降级使用过期缓存，保障可用性。
- 签名强验证 ：  `verify_signature: True`  确保 Token 不可伪造，检测到无效签名时会记录安全日志 "possible token forgery attempt"。
- 过期检查 ：  `verify_exp: True`  自动检查 Token 过期时间。

### 2.2 API Key 认证（程序化访问）

API Key 认证面向开发者的编程接入场景，采用公钥/私钥对（ `pk_xxx:sk_xxx` ）的形式：

```
async def verify_and_get_user_id_from_jwt(request: Request) -> str:
    # 优先检查 API Key
    x_api_key = request.headers.get('x-api-key')

    if x_api_key:
        if':'notin x_api_key:
            raise HTTPException(status_code=401,
                detail="Invalid API key format. Expected format: pk_xxx:sk_xxx")

        public_key, secret_key = x_api_key.split(':', 1)

        api_key_service = APIKeyService(db)
        validation_result = await api_key_service.validate_api_key(public_key, secret_key)

        if validation_result.is_valid:
            # 通过 account_id 反查 user_id
            user_id = await _get_user_id_from_account_cached(
                str(validation_result.account_id))
            return user_id

    # 回退到 JWT Bearer Token 认证
    auth_header = request.headers.get('Authorization')
    token = auth_header.split(' ')[1]
    payload = await _decode_jwt_with_verification_async(token)
    return payload.get('sub')
```

API Key 服务（ `APIKeyService` ）的安全设计体现在多个方面：

**密钥存储安全 —— HMAC-SHA256 哈希**

```
def _hash_secret_key(self, secret_key: str) -> str:
    """HMAC-SHA256 比 bcrypt 快 100 倍，同时保持安全性"""
    secret = self._get_secret_key().encode("utf-8")
    return hmac.new(secret, secret_key.encode("utf-8"), hashlib.sha256).hexdigest()

def _verify_secret_key(self, secret_key: str, hashed_key: str) -> bool:
    """常量时间比较，防止时序攻击"""
    expected_hash = self._hash_secret_key(secret_key)
    return hmac.compare_digest(expected_hash, hashed_key)
```

Secret Key 使用 HMAC-SHA256 算法哈希后存储，验证时采用  `hmac.compare_digest`  进行常量时间比较（Constant-time Comparison），有效防止时序攻击（Timing Attack）。

**Redis 多级缓存优化**

```
async def validate_api_key(self, public_key: str, secret_key: str):
    # 1. Redis 缓存命中（2 分钟 TTL）
    cache_key = f"api_key:{public_key}:{self._hash_secret_key(secret_key)[:8]}"
    cached_result = await redis.get(cache_key)
    if cached_result:
        return cached_data  # 缓存命中，直接返回

    # 2. 数据库查询
    result = await client.table("api_keys").select(...).eq("public_key", public_key).execute()

    # 3. 按结果类型设置不同的缓存 TTL
    #    - 成功验证：缓存 2 分钟
    #    - 无效密钥：缓存 5 分钟
    #    - 已过期/已撤销：缓存 1 小时
```

缓存键中包含了 Secret Key 哈希的前 8 位，确保即使同一个 Public Key 被用不同的 Secret Key 尝试，也不会返回错误的缓存结果。

**使用频率追踪节流**

```
async def _update_last_used_throttled(self, key_id: str):
    """每 15 分钟最多更新一次 last_used_at，减少数据库写入"""
    throttle_key = f"last_used_throttle:{key_id}"
    # 使用 SET NX 原子操作（1 次 Redis 调用代替 2 次）
    was_set = await redis.set(throttle_key, "1", ex=throttle_interval, nx=True)
    if not was_set:
        return  # 节流期内，跳过更新
```

### 2.3 Admin API Key（管理端认证）

用于内部管理接口的简化认证，采用常量时间比较验证：

```
async def verify_admin_api_key(x_admin_api_key: Optional[str] = Header(None)):
    if not _constant_time_compare(x_admin_api_key, config.KORTIX_ADMIN_API_KEY):
        raise HTTPException(status_code=403, detail="Invalid admin API key")
    return True
```

### 2.4 认证流程总览

```
请求到达
   │
   ├── 检查 X-API-Key 头部?
   │   ├── 是 → 验证 API Key 对 → 映射 account_id → 查找 user_id
   │   └── 否 → 检查 Authorization: Bearer <token>
   │              └── 解析 JWT Header → 判断算法(ES256/HS256)
   │                  ├── ES256 → 从 JWKS 获取公钥验证
   │                  └── HS256 → 使用 JWT Secret 验证
   │                      └── 提取 sub claim 作为 user_id
   │
   └── 返回 user_id 或 401 错误
```

## 三、授权模型：RBAC + 资源级细粒度控制

Suna 的授权体系结合了两种经典模型：基于角色的访问控制（RBAC）和基于资源的访问控制（Resource-based Access Control）。

### 3.1 角色层级体系

Suna 定义了三级角色层级，存储在  `user_roles`  表中：

```
CREATE TYPE user_role AS ENUM ('user', 'admin', 'super_admin');

CREATETABLEIFNOTEXISTS user_roles (
    user_id UUID PRIMARY KEYREFERENCES auth.users(id) ONDELETECASCADE,
    role user_role NOTNULLDEFAULT'user',
    granted_by UUIDREFERENCES auth.users(id),
    granted_at TIMESTAMPTZ DEFAULTNOW(),
    metadata JSONB DEFAULT'{}'
);
```

角色层级关系：

```
super_admin (权限值: 2)
    │
    ├── 拥有所有权限
    ├── 可以授予任何角色
    └── 可以访问所有资源

admin (权限值: 1)
    │
    ├── 可以访问所有用户资源
    ├── 可以管理 user 和 admin 角色
    └── 不能创建 super_admin

user (权限值: 0)
    │
    └── 只能访问自己的资源
```

**后端角色验证** 通过 FastAPI 的  `Depends`  依赖注入实现：

```
def verify_role(required_role: str):
    asyncdef role_checker(user: dict = Depends(get_current_user)) -> dict:
        db = DBConnection()
        client = await db.client
        result = await client.table('user_roles') \
            .select('role').eq('user_id', user['user_id']).execute()

        ifnot result.data or len(result.data) == 0:
            raise HTTPException(status_code=403, detail="No role assigned")

        user_role = result.data[0]['role']
        role_hierarchy = {'user': 0, 'admin': 1, 'super_admin': 2}

        # 数值比较实现层级继承
        if role_hierarchy.get(user_role, -1) < role_hierarchy.get(required_role, 999):
            raise HTTPException(status_code=403, detail=f"Requires {required_role} role")

        user['role'] = user_role
        return user
    return role_checker

# 预定义的角色依赖
require_admin = verify_role('admin')
require_super_admin = verify_role('super_admin')
```

使用时只需一行代码：

```
@router.get("/admin/users")
async def list_all_users(admin: dict = Depends(require_admin)):
    # 只有 admin 或 super_admin 能访问
    pass

@router.post("/admin/grant-role")
async def grant_role(admin: dict = Depends(require_super_admin)):
    # 只有 super_admin 能授予角色
    pass
```

**数据库级角色函数** 为 RLS 策略提供服务：

```
CREATE ORREPLACEFUNCTION public.check_user_role(required_role user_role)
RETURNSBOOLEANAS $$
BEGIN
    RETURNEXISTS (
        SELECT1FROM user_roles
        WHERE user_id = auth.uid()
        AND (
            (required_role = 'user'ANDroleIN ('user', 'admin', 'super_admin')) OR
            (required_role = 'admin'ANDroleIN ('admin', 'super_admin')) OR
            (required_role = 'super_admin'ANDrole = 'super_admin')
        )
    );
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

**角色授予的权限控制** —— 防止越权提权：

```
CREATE ORREPLACEFUNCTION public.grant_user_role(
    target_user_id UUID,
    new_role user_role
) RETURNSBOOLEANAS $$
DECLARE
    granter_role user_role;
BEGIN
    SELECTroleINTO granter_role FROM user_roles WHERE user_id = auth.uid();

    -- 权限检查：admin 不能创建 super_admin
    IF granter_role IS NULL OR
       (new_role = 'super_admin' AND granter_role != 'super_admin') OR
       (granter_role = 'admin' AND new_role NOT IN ('user', 'admin')) THEN
        RETURN FALSE;
    ENDIF;

    -- UPSERT 操作：如果用户已有角色则更新
    INSERTINTO user_roles (user_id, role, granted_by)
    VALUES (target_user_id, new_role, auth.uid())
    ON CONFLICT (user_id) DOUPDATE
    SETrole = new_role, granted_by = auth.uid(), granted_at = NOW();

    RETURN TRUE;
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

### 3.2 账户团队体系（Basejump）

Suna 使用 Basejump 库实现多租户账户体系，支持团队协作场景：

```
basejump.accounts          - 账户表
basejump.account_user      - 账户成员关系表
basejump.account_role      - 账户角色枚举 (owner, member)
```

核心权限函数：

```
-- 检查当前用户是否拥有某账户的指定角色
basejump.has_role_on_account(account_id uuid, account_role basejump.account_role)

-- 获取当前用户所属的所有账户 ID
basejump.get_accounts_with_role(passed_in_role basejump.account_role)
```

账户角色说明：

- owner ：账户所有者，可以管理所有资源、删除成员
- member ：团队成员，可以查看和使用共享资源

### 3.3 资源级授权（Thread / Agent / Sandbox）

Suna 对不同资源类型实现了细粒度的访问控制，以 Thread（对话线程）授权为例：

```
async def verify_and_authorize_thread_access(client, thread_id, user_id,
                                              require_write_access=False):
    """多因子授权检查：按优先级依次判断"""
    # 联合查询：一次获取所有授权相关信息
    sql = """
    SELECT
        t.thread_id,
        t.account_id,
        p.is_public as project_is_public,
        COALESCE(ur.role::text, '') as user_role,
        CASE WHEN au.user_id IS NOT NULL THEN true ELSE false END as is_team_member
    FROM threads t
    LEFT JOIN projects p ON t.project_id = p.project_id
    LEFT JOIN user_roles ur ON ur.user_id = :user_id
    LEFT JOIN basejump.account_user au
        ON au.account_id = t.account_id AND au.user_id = :user_id
    WHERE t.thread_id = :thread_id
    """
    result = await execute_one(sql, {"thread_id": thread_id, "user_id": user_id})

    # 1. 公开项目 → 允许匿名读取（写入仍需鉴权）
    if result.get('project_is_public'):
        ifnot require_write_access:
            returnTrue

    # 2. 管理员 → 全部允许
    if result.get('user_role') in ('admin', 'super_admin'):
        returnTrue

    # 3. 资源所有者 → 全部允许
    if result.get('account_id') == user_id:
        returnTrue

    # 4. 团队成员 → 全部允许
    if result.get('is_team_member'):
        returnTrue

    # 5. 以上都不满足 → 拒绝访问
    raise HTTPException(status_code=403, detail="Not authorized")
```

授权决策链清晰地体现了"最小权限原则"和"职责分离"：

```
           请求访问 Thread
               │
    ┌──────────┴──────────┐
    │ 项目是否公开?         │
    │ (is_public = true)   │
    └──────────┬──────────┘
         是    │    否
    ┌─────┘    └──────┐
    │                  │
  读请求?           已认证?
  ├─是→ 允许        ├─否→ 拒绝(401)
  └─否→ 继续       └─是→ 继续
                       │
               ┌───────┴────────┐
               │ 是否 admin/     │
               │ super_admin?    │
               └───────┬────────┘
                  是    │    否
               允许     │    继续
                       │
               ┌───────┴────────┐
               │ 是否资源拥有者?   │
               └───────┬────────┘
                  是    │    否
               允许     │    继续
                       │
               ┌───────┴────────┐
               │ 是否团队成员?     │
               └───────┬────────┘
                  是    │    否
               允许     │  拒绝(403)
```

**FastAPI 依赖注入封装** —— 将认证和授权组合为可复用的依赖：

```
class AuthorizedThreadAccess:
    """封装认证+授权结果的依赖类"""
    def __init__(self, user_id: str):
        self.user_id = user_id

asyncdef require_thread_access(thread_id: str, request: Request) -> AuthorizedThreadAccess:
    """只读访问依赖"""
    user_id = await get_authorized_user_for_thread(thread_id, request, require_write_access=False)
    return AuthorizedThreadAccess(user_id)

asyncdef require_thread_write_access(thread_id: str, request: Request) -> AuthorizedThreadAccess:
    """写入访问依赖"""
    user_id = await get_authorized_user_for_thread(thread_id, request, require_write_access=True)
    return AuthorizedThreadAccess(user_id)
```

路由中使用：

```
@router.get("/threads/{thread_id}/messages")
async def get_messages(
    thread_id: str,
    auth: AuthorizedThreadAccess = Depends(require_thread_access)
):
    # auth.user_id 已经过认证和授权
    pass

@router.post("/threads/{thread_id}/messages")
async def send_message(
    thread_id: str,
    auth: AuthorizedThreadAccess = Depends(require_thread_write_access)
):
    # 需要写入权限，公开项目的匿名用户无法访问
    pass
```

同样的模式也应用于 Agent 和 Sandbox 资源。Sandbox 的授权逻辑更为复杂，需要同时检查 resource 所属关系和 project 所属关系：

```
async def verify_sandbox_access(client, sandbox_id: str, user_id: str):
    """通过 resource → project 的链式关系验证沙箱访问权限"""
    sql = """
    SELECT
        r.id as resource_id,
        r.account_id as resource_account_id,
        p.project_id,
        p.is_public,
        COALESCE(ur.role::text, '') as user_role,
        CASE WHEN au_resource.user_id IS NOT NULL THEN true
             ELSE false END as is_resource_team_member,
        CASE WHEN au_project.user_id IS NOT NULL THEN true
             ELSE false END as is_project_team_member
    FROM resources r
    LEFT JOIN projects p ON p.sandbox_resource_id = r.id
    LEFT JOIN user_roles ur ON ur.user_id = :user_id
    LEFT JOIN basejump.account_user au_resource
        ON au_resource.account_id = r.account_id AND au_resource.user_id = :user_id
    LEFT JOIN basejump.account_user au_project
        ON au_project.account_id = p.account_id AND au_project.user_id = :user_id
    WHERE r.external_id = :sandbox_id AND r.type = 'sandbox'
    """
    # 授权链：公开项目 → admin → 项目团队成员 → resource 团队成员
```

## 四、数据库行级安全策略（RLS）

数据库 RLS 是 Suna 权限体系的最后一道防线。即使后端代码存在授权绕过漏洞，RLS 策略也能在数据库层面阻止未授权的数据访问。

### 4.1 RLS 策略设计模式

Suna 的 RLS 策略遵循统一的设计模式，以三类条件组合实现访问控制：

```
-- 标准 RLS 策略模式
CREATEPOLICY"policy_name"ON table_name
    FOR [SELECT|INSERT|UPDATE|DELETE] TO [authenticated|anon]
    USING (
        -- 条件 1：资源公开（适用于 SELECT）
        is_public = true

        -- 条件 2：账户成员身份
        OREXISTS (
            SELECT1FROM basejump.account_user au
            WHERE au.account_id = table_name.account_id
              AND au.user_id = auth.uid()
        )

        -- 条件 3：管理员绕过
        OREXISTS (
            SELECT1FROM public.user_roles ur
            WHERE ur.user_id = auth.uid()
              AND ur.role IN ('admin', 'super_admin')
        )
    );
```

### 4.2 核心表的 RLS 策略

**Agents 表 —— 最完整的策略示例**

```
-- SELECT：公开 + 团队成员 + 管理员
CREATEPOLICY"agents_select_policy"ON public.agents
    FORSELECTTOauthenticated, anon
    USING (
        is_public = true
        OREXISTS (
            SELECT1FROM basejump.account_user au
            WHERE au.account_id = agents.account_id
              AND au.user_id = auth.uid()
        )
        OREXISTS (
            SELECT1FROM public.user_roles ur
            WHERE ur.user_id = auth.uid()
              AND ur.role IN ('admin', 'super_admin')
        )
    );

-- INSERT：仅账户 owner + 管理员（member 不能创建）
CREATEPOLICY"agents_insert_own"ON public.agents
    FORINSERTTOauthenticated
    WITHCHECK (
        EXISTS (
            SELECT1FROM basejump.account_user au
            WHERE au.account_id = agents.account_id
              AND au.user_id = auth.uid()
              AND au.account_role = 'owner'     -- 注意：仅 owner
        )
        OREXISTS (
            SELECT1FROM public.user_roles ur
            WHERE ur.user_id = auth.uid()
              AND ur.role IN ('admin', 'super_admin')
        )
    );

-- UPDATE/DELETE：同 INSERT，仅 owner + 管理员
```

**Threads 表 —— 跨表关联查询策略**

Thread 的 SELECT 策略需要同时考虑自身公开状态、所属项目的公开状态、以及账户成员关系：

```
CREATE POLICY"thread_select_policy"ON public.threads
    FORSELECTTOauthenticated, anon
    USING (
        -- 1. Thread 自身公开
        is_public ISTRUE
        -- 2. 用户是 Thread 所属账户的成员
        OREXISTS (
            SELECT1FROM basejump.account_user au
            WHERE au.account_id = threads.account_id
              AND au.user_id = auth.uid()
        )
        -- 3. Thread 所属项目是公开的或者用户是项目成员
        OREXISTS (
            SELECT1FROM projects p
            JOIN basejump.account_user au ON au.account_id = p.account_id
            WHERE p.project_id = threads.project_id
              AND (p.is_public ISTRUEOR au.user_id = auth.uid())
        )
        -- 4. 管理员绕过
        OREXISTS (
            SELECT1FROM public.user_roles ur
            WHERE ur.user_id = auth.uid()
              AND ur.role IN ('admin', 'super_admin')
        )
    );
```

**Messages 表 —— 深层嵌套关联策略**

消息的访问权限需要通过 Thread → Project 的链式关系来判断：

```
CREATE POLICY"message_select_policy"ON public.messages
    FORSELECTTOauthenticated, anon
    USING (
        EXISTS (
            SELECT1FROM public.threads t
            WHERE t.thread_id = messages.thread_id
              AND (
                  -- Thread 公开
                  t.is_public ISTRUE
                  -- Thread 所属账户成员
                  OREXISTS (
                      SELECT1FROM basejump.account_user au
                      WHERE au.account_id = t.account_id
                        AND au.user_id = auth.uid()
                  )
                  -- Thread 所属项目公开或为项目账户成员
                  OREXISTS (
                      SELECT1FROM projects p
                      WHERE p.project_id = t.project_id
                        AND (
                            p.is_public ISTRUE
                            OREXISTS (
                                SELECT1FROM basejump.account_user au
                                WHERE au.account_id = p.account_id
                                  AND au.user_id = auth.uid()
                            )
                        )
                  )
              )
        )
        OREXISTS (
            SELECT1FROM public.user_roles ur
            WHERE ur.user_id = auth.uid()
              AND ur.role IN ('admin', 'super_admin')
        )
    );
```

### 4.3 完整的 RLS 覆盖范围

Suna 为所有包含用户数据的表都启用了 RLS：

| 表名 | 访问模式 | 策略要点 |
| --- | --- | --- |
|  `agents`  | 公开/账户成员/管理员 | 创建需 owner 权限 |
|  `projects`  | 公开/账户成员/管理员 | 标准模式 |
|  `threads`  | 公开/账户成员/项目成员/管理员 | 跨表关联 |
|  `messages`  | 通过 thread 继承权限 | 深层嵌套查询 |
|  `agent_runs`  | 通过 thread 继承权限 | 深层嵌套查询 |
|  `resources`  | 账户成员 | 标准账户模式 |
|  `credit_accounts`  | 账户成员/owner 管理 | owner 独占管理权 |
|  `credit_ledger`  | 账户成员 | 只读查看 |
|  `file_uploads`  | 账户成员 | 完整 CRUD |
|  `agent_templates`  | 公开/创建者 | creator_id 关联 |
|  `feedback`  | 账户成员 | 完整 CRUD |
|  `user_roles`  | 用户自身/service_role | 严格限制 |
|  `user_memories`  | 账户成员 | 账户级别 |
|  `knowledge_base_entries`  | 账户成员 | 账户级别 |
|  `api_keys`  | 账户成员 | 账户级别 |
|  `conversation_analytics`  | super_admin only | 最高权限 |
|  `staged_files`  | 用户自身 | 用户级别 |

### 4.4 RLS 性能优化

Suna 针对 RLS 策略做了专门的性能优化，避免常见的性能陷阱：

```
-- 优化前：auth.uid() 每行重新计算
USING (auth.uid() = user_id)

-- 优化后：使用 subquery 确保只计算一次
USING ((SELECT auth.uid()) = user_id)
```

这个优化来自  `20251128073157_supabase_linter_fix.sql`  迁移文件，将  `auth.uid()`  和  `auth.role()`  包装在  `(SELECT ...)`  子查询中，避免 PostgreSQL 对每一行数据都重新执行  `auth.uid()`  的 initplan。

## 五、前端路由保护

### 5.1 Next.js Middleware 路由守卫

前端通过 Next.js Middleware 在服务端实现路由级别的访问控制，这是用户感知到的第一道防线：

```
// 路由分类
const PUBLIC_ROUTES = [
  '/', '/auth', '/auth/callback', '/legal', '/share', '/templates',
  '/support', '/suna', '/help', '/pricing', '/tutorials', ...
];

const BILLING_ROUTES = ['/activate-trial', '/subscription', '/setting-up'];

const PROTECTED_ROUTES = ['/dashboard', '/agents', '/projects', '/settings'];
```

Middleware 的核心逻辑：

```
export asyncfunction middleware(request: NextRequest) {
const { pathname } = request.nextUrl;

// 1. 公开路由直接放行
if (PUBLIC_ROUTES.some(route => pathname === route || pathname.startsWith(route + '/'))) {
    return NextResponse.next();
  }

// 2. 获取用户认证状态
const { data: { user }, error } = await supabase.auth.getUser();

// 3. 未认证 → 重定向到登录页
if (error || !user) {
    const url = request.nextUrl.clone();
    url.pathname = '/auth';
    url.searchParams.set('redirect', pathname);  // 保留原始路径用于登录后跳转
    return NextResponse.redirect(url);
  }

// 4. 计费路由只需认证，不需检查订阅
if (BILLING_ROUTES.some(route => pathname.startsWith(route))) {
    return supabaseResponse;
  }

// 5. 受保护路由需要检查订阅状态
if (PROTECTED_ROUTES.some(route => pathname.startsWith(route))) {
    // 查询用户的 Basejump 账户
    const { data: accounts } = await supabase
      .schema('basejump')
      .from('accounts')
      .select('id')
      .eq('personal_account', true)
      .eq('primary_owner_user_id', user.id)
      .single();

    if (!accounts) {
      return NextResponse.redirect(new URL('/activate-trial', request.url));
    }

    // 查询积分账户和试用状态
    const { data: creditAccount } = await supabase
      .from('credit_accounts')
      .select('tier, trial_status, trial_ends_at')
      .eq('account_id', accounts.id)
      .single();

    // 订阅状态检查
    const hasPaidTier = creditAccount?.tier &&
                        creditAccount.tier !== 'none' &&
                        creditAccount.tier !== 'free';
    const hasActiveTrial = creditAccount?.trial_status === 'active';

    if (!hasPaidTier && !hasActiveTrial) {
      return NextResponse.redirect(new URL('/subscription', request.url));
    }
  }

return supabaseResponse;
}
```

### 5.2 AuthProvider 会话管理

前端使用 React Context 提供全局认证状态：

```
export const AuthProvider = ({ children }: { children: ReactNode }) => {
const supabase = createClient();
const [session, setSession] = useState<Session | null>(null);
const [user, setUser] = useState<User | null>(null);
const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    // 获取初始 Session
    const getInitialSession = async () => {
      const { data: { session } } = await supabase.auth.getSession();
      setSession(session);
      setUser(session?.user ?? null);
      setIsLoading(false);
    };
    getInitialSession();

    // 监听认证状态变化
    const { data: authListener } = supabase.auth.onAuthStateChange(
      async (event, newSession) => {
        setSession(newSession);
        setUser(newSession?.user ?? null);

        if (event === 'SIGNED_OUT') {
          clearUserLocalStorage();
        }
      },
    );

    return() => authListener?.subscription.unsubscribe();
  }, [supabase]);

return <AuthContext.Provider value={{ supabase, session, user, isLoading, signOut }}>
    {children}
  </AuthContext.Provider>;
};

// 使用 Hook
export const useAuth = () => {
  const context = useContext(AuthContext);
  if (!context) throw new Error('useAuth must be used within an AuthProvider');
  return context;
};
```

### 5.3 API Client 自动 Token 注入

前端 API 客户端自动从 Supabase Session 中提取 Access Token 并注入请求头：

```
async function makeRequest<T>(url: string, options: RequestInit = {}) {
const supabase = createClient();
const { data: { session } } = await supabase.auth.getSession();

const headers: Record<string, string> = {};

// 自动注入 Bearer Token
if (session?.access_token) {
    headers['Authorization'] = `Bearer ${session.access_token}`;
  }

const response = await fetch(url, { ...options, headers });
// ...
}
```

### 5.4 前端管理员角色感知

前端通过 React Query 实现管理员角色的查询和缓存：

```
export const useAdminRole = () => {
const { user } = useAuth();

return useQuery<AdminRoleResponse>({
    queryKey: ['admin-role', user?.id],
    queryFn: async () => {
      const response = await backendApi.get<AdminRoleResponse>('/user-roles');
      return response.data || { isAdmin: false, role: null };
    },
    enabled: !!user,
    staleTime: 5 * 60 * 1000,      // 5 分钟内使用缓存
    gcTime: 10 * 60 * 1000,         // 10 分钟后清理
    refetchOnWindowFocus: false,
  });
};
```

Sidebar 中基于角色动态渲染管理菜单：

```
const { data: adminRoleData } = useAdminRole();
const isAdmin = adminRoleData?.isAdmin ?? false;

// 条件渲染管理菜单项
{isAdmin && <AdminMenuItems />}
```

## 六、认证方式支持

Suna 支持多种登录方式，全部基于 Supabase Auth：

### 6.1 Magic Link（无密码登录）

```
// Server Action
exportasyncfunction signIn(prevState: any, formData: FormData) {
const supabase = await createClient();
const { error } = await supabase.auth.signInWithOtp({
    email: normalizedEmail,
    options: {
      emailRedirectTo: `${origin}/auth/callback?returnUrl=...`,
      shouldCreateUser: true,  // 不存在则自动创建账户
    },
  });
}
```

### 6.2 OAuth（Google / GitHub）

```
// Google OAuth
const { data, error } = await supabase.auth.signInWithOAuth({
  provider: 'google',
  options: {
    redirectTo: `${origin}/auth/callback`,
  },
});
```

### 6.3 OTP 验证码（Magic Link 过期后的降级方案）

```
export async function verifyOtp(prevState: any, formData: FormData) {
  const { data, error } = await supabase.auth.verifyOtp({
    email: normalizedEmail,
    token: token.trim(),   // 6 位数字验证码
    type: 'magiclink',
  });
}
```

### 6.4 密码登录（备选方案）

```
const { data, error } = await supabase.auth.signInWithPassword({
  email: email.trim().toLowerCase(),
  password,
});
```

### 6.5 MFA 多因素认证（短信验证）

Suna 还支持基于 AAL（Authenticator Assurance Level）的多因素认证：

- AAL1 ：基础认证（邮箱/密码或 Magic Link）
- AAL2 ：需要 MFA（手机短信验证码）

后台 AAL 检查组件会在受保护路由中自动检测用户是否需要完成 MFA 验证。

## 七、安全防护措施总结

Suna 的权限体系中包含了多项针对常见攻击的防护措施：

| 安全威胁 | 防护措施 | 实现位置 |
| --- | --- | --- |
| Token 伪造 | JWT 签名验证（HS256/ES256） |  `auth_utils.py`  |
| 时序攻击 |  `hmac.compare_digest`  常量时间比较 |  `auth_utils.py`  /  `api_keys.py`  |
| API Key 枚举 | 统一的错误消息，不暴露内部信息 |  `auth_utils.py`  |
| 越权访问 | 多层授权检查 + RLS 策略 | 全链路 |
| 角色提权 |  `grant_user_role`  函数中的权限验证 |  `user_roles.sql`  |
| SQL 注入 | 参数化查询 + Supabase ORM | 全链路 |
| RLS 性能 |  `(SELECT auth.uid())`  优化 |  `supabase_linter_fix.sql`  |
| CSRF | Supabase 内置 CSRF 防护 | Supabase Auth |
| Session 劫持 | HttpOnly Cookie + Token 自动刷新 | Supabase SSR |
| 缓存穿透 | 负结果缓存（5分钟TTL） |  `api_keys.py`  |
| 数据库压力 | 频率节流（last_used_at 15分钟更新一次） |  `api_keys.py`  |

## 八、架构设计亮点

### 8.1 纵深防御，层层递进

五层防御中的每一层都是独立的安全屏障。前端路由守卫提供用户体验层面的引导，后端认证/授权保障 API 安全，RLS 作为最终兜底确保即使代码出 Bug 也不会泄露数据。

### 8.2 声明式权限，低侵入性

通过 FastAPI 的  `Depends`  机制，权限检查对业务代码近乎透明：

```
# 一行代码即可保护端点
@router.get("/threads/{thread_id}/messages")
async def get_messages(auth: AuthorizedThreadAccess = Depends(require_thread_access)):
    pass
```

### 8.3 读写分离的细粒度控制

区分读权限和写权限，支持"公开可读、修改需授权"的场景：

-  `require_thread_access`  — 读权限（公开项目匿名可读）
-  `require_thread_write_access`  — 写权限（必须是认证用户且有授权）

### 8.4 性能与安全的平衡

- JWKS 缓存避免频繁网络请求
- Redis 缓存 API Key 验证结果（分级 TTL）
-  `SET NX`  原子操作实现节流
- RLS 策略中的  `(SELECT auth.uid())`  优化
- 单次联合查询获取所有授权信息（避免 N+1 查询）

### 8.5 优雅降级

- JWKS 获取失败时使用过期缓存
- Redis 不可用时回退到内存级 LRU 缓存节流
- ES256 Token 在 JWKS 未配置时回退到 HS256

## 九、总结

Suna 的权限体系是一个设计精良的多层防御系统，它将现代 Web 安全的最佳实践——JWT 认证、RBAC 角色控制、资源级授权、行级安全策略——有机地整合在一起，形成了一套"认证 → 授权 → 数据隔离"的完整安全链路。

**架构核心理念：**

- 纵深防御 ：五层安全屏障，每层独立有效
- 最小权限 ：默认拒绝，只授予必要权限
- 职责分离 ：认证与授权解耦，前端与后端各司其职
- 性能优先 ：缓存、节流、批量查询，安全不以牺牲性能为代价

这套设计为 AI Agent 平台提供了坚实的安全基础，既保障了用户数据的隐私性，又支持了公开分享、团队协作等灵活的业务场景，是一个值得深入学习和借鉴的权限系统实现。


---
原文链接：https://mp.weixin.qq.com/s?__biz=MzAwMTYwNzE2Mg%3D%3D&mid=2651038700&idx=1&sn=986ee39f64d0aabef2dd3807a9b07abc&chksm=81201779b6579e6f51a9b246479d75380721e34cb1445e96ed9da7b7e8719bf53923e9adf0fd
