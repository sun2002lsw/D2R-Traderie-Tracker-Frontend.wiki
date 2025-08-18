1. **S3**: `d2r-traderie-tracker-frontend`  
   - 정적 파일 저장 (빌드 결과물 `dist/`)
2. **CloudFront**: `E1F2FW0MOB3Z1R`  
   - Origin: S3 + API Gateway
3. **API Gateway**: `D2R-Traderie-Tracker-API-Gateway`  
   - CloudFront와 Lambda를 연결