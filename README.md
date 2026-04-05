# Popick

## 프로젝트 개요

최근 MZ세대 사이에서는 키링과 피규어를 통해 자신의 취향과 개성을 표현하는 문화가 확산되고 있습니다.
하지만 수많은 캐릭터 중에서 자신에게 잘 어울리는 캐릭터를 찾는 것은 쉽지 않습니다.

Popick은 이러한 문제를 해결하기 위해,
사용자의 성향을 분석하고 그 결과를 기반으로 가장 적합한 캐릭터를 추천합니다.

유행에 민감하면서도 자신만의 특별함을 추구하는 사용자들에게
개인화된 캐릭터 경험을 제공하는 것을 목표로 합니다.

---

## 기술 스택

* Framework: NestJS (Node.js)
* Language: TypeScript
* Authentication: JWT, Google OAuth2 (Passport)
* Integration: YouTube API

---

## 실행 방법

### 1. 저장소 클론

```bash
git clone <repository-url>
cd <project-folder>
```

---

### 2. 의존성 설치

```bash
npm install
```

---

### 3. 환경 변수 설정

프로젝트 루트에 `.env` 파일을 생성하고 아래와 같이 작성합니다.

```bash
JWT_SECRET=your_jwt_secret
GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret
```

---

### 4. 실행

개발 모드

```bash
npm run start:dev
```

프로덕션 모드

```bash
npm run build
npm run start
```

---

## 주요 기능

### 성격 테스트

* 10개의 질문 기반 성격 테스트
* 사용자 응답에 따른 캐릭터 적합도 계산
* 가중치 기반 스코어링 시스템 적용
* 최종 캐릭터 매칭 결과 제공

---

### 캐릭터 관리

* 캐릭터 정보 관리 (이름, 설명, 특징, 이미지)

지원 캐릭터:

* Dimu
* Kubo
* Rabubu
* Molly
* Crybaby
* Pinojelly
* Skullpanda
* Hachi
* Jigger
* Pooky

---

### 인증 및 사용자 관리

* Google OAuth2 기반 로그인
* JWT 기반 인증 시스템
* 사용자 프로필 관리

---

### YouTube 연동

* 캐릭터 관련 영상 검색 기능
* yt-search 및 YouTube API 활용

---

## 프로젝트 구조

```bash
src/
  auth/                # 인증 로직 (JWT, Google Strategy)
  character/           # 캐릭터 데이터 및 서비스
  personality-test/    # 테스트 및 결과 계산 로직
  user/                # 사용자 관리
  youtube/             # 유튜브 연동 기능

public/
  # 캐릭터 이미지 리소스
```

---

## 주요 특징

* 가중치 기반 성격 분석 알고리즘
* 확장 가능한 NestJS 모듈 구조
* OAuth + JWT 결합 인증 시스템
* 외부 API 연동 기반 기능 확장성

---

프론트엔드
- [깃허브 바로가기](https://github.com/MAS-MIRIM/Popick_Frontend)