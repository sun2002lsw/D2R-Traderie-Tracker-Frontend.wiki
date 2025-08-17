```
1. AWS IAM의 `ID 제공업체`에 github 등록함
2. AWS IAM의 `역할`에 `github-action` 생성함
3. workflow에서 `github-action` arn 가져다 씀
```

- **OIDC (OpenID Connect)**  
  GitHub Actions ↔ AWS 인증 연결.  
  `token.actions.githubusercontent.com` 에서 JWT 발급.

- **IAM Identity Provider**  
  AWS에 `token.actions.githubusercontent.com` 등록 → GitHub OIDC 토큰 신뢰.

- **IAM Role (`github-action`이라는 이름으로 생성함)**  
  - 신뢰 정책(Trust Policy)에 레포/브랜치 제한 조건  
    (`token.actions.githubusercontent.com:sub`)  
  - `sts:AssumeRoleWithWebIdentity` 로 교환.

- **STS (Security Token Service)**  
  OIDC 토큰 → **임시 자격 증명** 발급.  
  (AccessKey/Secret/SessionToken)

- **GitHub Actions 워크플로**  
  - `permissions.id-token: write` → OIDC 토큰 요청 가능  
  - `aws-actions/configure-aws-credentials` 액션으로 Role Assume
