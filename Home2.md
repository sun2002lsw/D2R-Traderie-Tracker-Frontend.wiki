## 아키텍처
1. **S3**: `d2r-traderie-tracker-frontend`  
   - 정적 파일 저장 (빌드 결과물 `dist/`)
2. **CloudFront**: `E1F2FW0MOB3Z1R`  
   - Origin: S3 + API Gateway
3. **API Gateway**: `D2R-Traderie-Tracker-API-Gateway`  
   - CloudFront와 Lambda를 연결

---

## CI/CD 구성
1. **IAM OIDC 공급자 등록**  
   - `token.actions.githubusercontent.com` 추가
2. **IAM Role 생성**  
   - 이름: `github-action`  
   - `AssumeRoleWithWebIdentity` 권한 부여
   - sun2002lsw 저장소에만 권한 허용
3. **GitHub Actions**  
   - `npm run build` → 정적 파일 생성
   - `dist/` → S3 업로드
   - CloudFront 캐시 무효화 (Invalidate) → 새 빌드 즉시 반영

---

## 기억할 점 (Lessons Learned)
- CloudFront **기본 루트 객체 = index.html** 필수
- CloudFront **경로 기반 Behavior**로 `/api/*`를 API Gateway에 연결해야 와일드카드 경로로 연결 가능
- GitHub OIDC + IAM Role로 **액세스 키 없이 안전하게 배포 자동화** 가능
