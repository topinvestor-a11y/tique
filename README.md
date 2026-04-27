# 🌿 식물 추천 AI 챗봇

카카오 채널 + Cloudflare Workers + Claude API로 만든 식물 추천 챗봇입니다.

---

## 구조

```
고객 (카카오톡)
      ↓
카카오 i 오픈빌더
      ↓
Cloudflare Workers  ← 이 프로젝트
      ↓
Claude API (식물 추천)
      ↓
카카오톡 답변
```

---

## 시작하기

### 1. 의존성 설치

```bash
npm install
```

### 2. Cloudflare 로그인

```bash
wrangler login
```

### 3. Claude API 키 등록

```bash
wrangler secret put CLAUDE_API_KEY
# 입력창이 뜨면 Anthropic API 키 붙여넣기
# 발급: https://console.anthropic.com
```

### 4. 로컬 테스트

```bash
npm run dev

# 별도 터미널에서
npm run test
```

### 5. 배포

```bash
npm run deploy
# 완료 후 출력되는 URL을 카카오 오픈빌더에 입력
```

---

## 카카오 오픈빌더 연동

1. [i.kakao.com](https://i.kakao.com) 접속
2. 새 챗봇 만들기
3. **스킬** 탭 → 스킬 추가 → Workers URL 입력
4. **시나리오** → 폴백 블록 → 봇 응답 → 스킬데이터 사용 → 저장
5. 배포하기 → 카카오 채널 연결

---

## 프롬프트 수정

`src/index.js` 상단의 `SYSTEM_PROMPT`를 수정해서
판매하는 식물 종류나 쇼핑몰 특성에 맞게 커스터마이징 하세요.

---

## 빠른 답장 버튼

코드에 기본 버튼 4개가 포함되어 있습니다:
- 🌿 음지 식물 추천
- 🐾 반려동물 안전
- 🌱 초보자 식물
- ☀️ 햇빛 잘 드는 곳

`src/index.js`의 `quickReplies` 배열을 수정해서 변경할 수 있어요.
