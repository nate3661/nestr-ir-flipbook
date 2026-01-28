# NESTR IR Deck 웹북 운영 가이드

## 📁 폴더 구조

```
/ir-book/
├── index.html        # 메인 뷰어 파일
├── config.json       # 설정 파일
├── README.md         # 본 문서
└── pages/
    ├── page_1.jpg ~ page_12.jpg   # 페이지 이미지 (고해상도)
    └── thumbs/
        └── thumb_1.jpg ~ thumb_12.jpg  # 썸네일 이미지
```

## 🚀 배포 방법

### 1. 정적 호스팅 (권장)

#### Nginx 설정 예시
```nginx
server {
    listen 443 ssl;
    server_name yourdomain.com;
    
    location /ir/ {
        alias /var/www/ir-book/;
        index index.html;
        
        # 캐시 설정
        location ~* \.(jpg|jpeg|png|gif|ico)$ {
            expires 30d;
            add_header Cache-Control "public, immutable";
        }
        
        location ~* \.(html|json)$ {
            expires 0;
            add_header Cache-Control "no-cache, must-revalidate";
        }
        
        # Gzip 압축
        gzip on;
        gzip_types text/html application/json image/jpeg;
    }
}
```

#### Vercel/Netlify
1. ir-book 폴더를 Git 저장소에 푸시
2. Vercel/Netlify에서 저장소 연결
3. 빌드 설정 없이 정적 배포

#### AWS S3 + CloudFront
```bash
# S3 버킷에 업로드
aws s3 sync ./ir-book s3://your-bucket/ir/ --delete

# CloudFront 캐시 무효화 (index.html만)
aws cloudfront create-invalidation --distribution-id YOUR_DIST_ID --paths "/ir/index.html" "/ir/config.json"
```

## 🔄 PDF 교체 시 재빌드 절차

### 자동화 스크립트 (rebuild.sh)
```bash
#!/bin/bash

# 1. 새 PDF 파일 경로
NEW_PDF="$1"

# 2. 이미지 변환
python3 << EOF
from pdf2image import convert_from_path
import os

pdf_path = "$NEW_PDF"
output_dir = "./pages"

# 기존 이미지 삭제
for f in os.listdir(output_dir):
    if f.endswith('.jpg'):
        os.remove(os.path.join(output_dir, f))

# PDF → 이미지 변환
images = convert_from_path(pdf_path, dpi=200, fmt='jpeg')

for i, image in enumerate(images):
    image.save(f"{output_dir}/page_{i+1}.jpg", 'JPEG', quality=90)
    thumb = image.copy()
    thumb.thumbnail((150, 150))
    thumb.save(f"{output_dir}/thumbs/thumb_{i+1}.jpg", 'JPEG', quality=80)

print(f"✅ {len(images)} pages converted")
EOF

# 3. config.json 페이지 수 업데이트
# (수동으로 totalPages 값 수정 필요)

echo "📦 재빌드 완료! 서버에 업로드하세요."
```

### 수동 재빌드 절차
1. 새 PDF 파일 준비
2. Python으로 이미지 변환 (위 스크립트 참고)
3. `config.json`에서 `totalPages` 값 수정
4. 서버에 파일 업로드
5. 캐시 무효화 (필요시)

**예상 소요시간: 5~10분**

## ⚙️ 옵션 변경 방법

### 1. 다운로드 버튼 표시/숨김
`index.html`에서 다운로드 버튼 추가:
```html
<!-- controls div 안에 추가 -->
<a class="nav-btn" href="pages/page_1.jpg" download style="display: none;">
    <!-- 다운로드 아이콘 -->
</a>
```

### 2. 워터마크 추가
이미지 변환 시 워터마크 삽입:
```python
from PIL import Image, ImageDraw, ImageFont

def add_watermark(image, text="CONFIDENTIAL"):
    draw = ImageDraw.Draw(image)
    font = ImageFont.truetype("arial.ttf", 40)
    draw.text((50, 50), text, fill=(255, 255, 255, 128), font=font)
    return image
```

### 3. 비밀번호 보호 (Basic Auth)

#### Nginx
```nginx
location /ir/ {
    auth_basic "IR Deck Access";
    auth_basic_user_file /etc/nginx/.htpasswd;
    # ... 기존 설정
}
```

#### 비밀번호 파일 생성
```bash
htpasswd -c /etc/nginx/.htpasswd username
```

### 4. 자동 재생 설정
`index.html` 스크립트에서:
```javascript
// 자동 재생 활성화
let autoPlay = true;
let autoPlayInterval = 5000; // 5초

if (autoPlay) {
    setInterval(() => {
        if (currentPage < CONFIG.totalPages) {
            flipbook.turn('next');
        }
    }, autoPlayInterval);
}
```

## 📊 Analytics 연동

### Google Analytics 4
```html
<!-- index.html <head>에 추가 -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

### 이벤트 트래킹
```javascript
// trackEvent 함수를 실제 GA4로 연결
function trackEvent(eventName, params = {}) {
    gtag('event', eventName, params);
}
```

## 🔧 트러블슈팅

### 이미지가 로드되지 않는 경우
- 이미지 파일 경로 확인 (`pages/page_N.jpg`)
- 파일 권한 확인 (`chmod 644`)
- CORS 설정 확인 (동일 도메인이면 불필요)

### 모바일에서 넘김이 부자연스러운 경우
- Touch 이벤트가 제대로 동작하는지 확인
- CSS transform 성능 이슈 → `will-change: transform` 추가

### 로딩이 느린 경우
- 이미지 압축 강화 (quality=80)
- CDN 적용
- Lazy loading 확인

## 📋 QA 체크리스트

- [ ] Chrome 최신 버전에서 정상 동작
- [ ] Safari (macOS/iOS)에서 정상 동작
- [ ] Edge에서 정상 동작
- [ ] 모바일에서 스와이프 동작
- [ ] 페이지 이동 (입력/버튼/키보드)
- [ ] 확대/축소 동작
- [ ] 썸네일 패널 동작
- [ ] 3초 내 초기 로딩 완료
- [ ] 우클릭 방지 동작

---

**Last Updated:** 2026-01-28  
**Contact:** 기술 문의는 개발팀으로 연락주세요.
