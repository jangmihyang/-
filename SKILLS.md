# 쇼핑몰 작업용 스킬 설치 목록

설치일: 2026-12-02 · 모두 GitHub 공개 저장소에서 받았고, 설치 전에 SKILL.md와 포함 스크립트를 열어 외부 전송·API 키 요구 사항을 확인했습니다.

## 어디에 설치됐나

| 위치 | 쓰는 곳 | 방법 |
|---|---|---|
| `.claude/skills/` | Claude Code (이 저장소에서 연 세션) | 자동 인식. 별도 작업 없음 |
| `claude-ai-upload/*.zip` | claude.ai 앱 (채팅·Cowork) | 설정 → Customize → Skills 에서 ZIP 하나씩 업로드 |

## 설치한 스킬

### 글쓰기 (블로그·상세페이지)
| 스킬 | 하는 일 | 출처 (커밋) | 라이선스 | 필요한 키 |
|---|---|---|---|---|
| `korean-humanizer` | 한국어 글의 AI 티·번역체 제거 | dotoricode/korean-humanizer (25070ec) | MIT | 없음 |
| `copywriting` | 상세페이지·랜딩 문구 작성, 헤드라인 선택 | coreyhaines31/marketingskills (68882ca) | MIT | 없음 |
| `copy-editing` | 기존 문구 다듬기·교정 | 〃 | MIT | 없음 |
| `cro` | 페이지 구매 전환 개선 진단 | 〃 | MIT | 없음 |
| `marketing-psychology` | 앵커링·사회적 증거 등 구매 심리 적용 | 〃 | MIT | 없음 |
| `offers` | 구성·혜택·보증 등 오퍼 설계 | 〃 | MIT | 없음 |
| `product-marketing` | 제품·고객·포지셔닝 기본 문서 작성 (다른 마케팅 스킬의 바탕) | 〃 | MIT | 없음 |
| `competitor-profiling` | 경쟁사 조사·프로필 | 〃 | MIT | 없음 |

### 광고·SNS
| 스킬 | 하는 일 | 출처 | 라이선스 | 필요한 키 |
|---|---|---|---|---|
| `ad-creative` | 메타·구글·틱톡 광고 헤드라인·문구·변형안 | coreyhaines31/marketingskills | MIT | 없음 |
| `social` | SNS 게시물·캐러셀·숏폼 대본·캘린더 | 〃 | MIT | 없음 |
| `ig-caption-writer` | 인스타 캡션 (첫 125자 후킹) | sergebulaev/instagram-skills (8311cf8) | MIT | 게시까지 하려면 Publora 키 (선택) |
| `ig-carousel-planner` | 캐러셀 슬라이드 기획 | 〃 | MIT | 없음 |
| `ig-content-planner` | 주간 인스타 콘텐츠 계획 | 〃 | MIT | 없음 |
| `ig-hashtag-strategist` | 해시태그 3~5개 조합 | 〃 | MIT | 없음 |
| `ig-hook-extractor` | 잘된 릴스·캐러셀의 후킹 구조 분석 | 〃 | MIT | 없음 |
| `ig-humanizer` | 인스타 캡션 AI 티 제거·점검 | 〃 | MIT | 없음 |
| `ig-profile-optimizer` | 프로필·바이오·하이라이트 개선 | 〃 | MIT | 없음 |
| `ig-repurposer` | 블로그·유튜브 대본을 인스타용으로 재구성 | 〃 | MIT | 없음 |

### 유튜브·숏폼 영상
| 스킬 | 하는 일 | 출처 | 라이선스 | 필요한 키 |
|---|---|---|---|---|
| `youtube` | 쇼츠·롱폼 대본, 후킹, 제목·설명 SEO, 썸네일, 채널 분석 | agricidaniel/claude-youtube (84c3fa6) | MIT | 채널 데이터 분석 시 YouTube API (선택) |
| `hyperframes` | HTML로 영상 제작 (세로 클립, 자막, 타이틀) | heygen-com/hyperframes (0940201, HeyGen 공식) | Apache-2.0 | 로컬 렌더링은 불필요. 클라우드 렌더·HeyGen 음성은 HeyGen 계정 |
| `hyperframes-cli` | HyperFrames 명령어 사용법 | 〃 | Apache-2.0 | 〃 |
| `media-use` | 영상용 음악·효과음·나레이션·자막 준비 | 〃 | Apache-2.0 | 무료 로컬 도구 기본, ElevenLabs·Gemini 키는 선택 |

### 프롬프트
| 스킬 | 하는 일 | 출처 | 라이선스 | 필요한 키 |
|---|---|---|---|---|
| `prompt-master` | 힉스필드·이미지·영상 AI에 넣을 프롬프트 작성 | nidhinjs/prompt-master (49b3a72) | MIT | 없음 |

## 설치하지 않은 것과 이유

| 후보 | 이유 |
|---|---|
| shopport (onlymytho) | Sppurt 서버 계정·토큰과 별도 CLI가 필요하고, 스마트스토어·쿠팡 판매자 API 정보가 외부 서버로 연결됨. 미향님 판단이 먼저 필요 |
| ig-audience-insights | Apify 토큰으로 인스타 데이터를 수집하는 기능만 있음 |
| UI UX Pro Max, ponytail | 웹·앱 개발용이라 쇼핑몰 콘텐츠 작업과 무관 |
| blader/humanizer | 영어 기준. 한국어는 korean-humanizer와 기존 howzero-voice로 충분 |
| Remotion | HyperFrames와 역할이 겹침 |
| marketingskills 나머지 | SaaS·B2B용(가입·이탈·영업 등)이라 제외 |

## 알아둘 점

- 인스타 스킬의 '내 말투 기억' 기능은 원 저장소의 파이썬 보조 스크립트(`scripts/memory.py`, `lib/`)가 필요합니다. 이 폴더에는 넣지 않았고, 캡션·캐러셀 작성 기능은 그대로 쓸 수 있습니다. claude.ai용 `instagram-skills.zip`에는 원 저장소 구성이 그대로 들어 있습니다.
- marketingskills·instagram-skills·youtube는 영어로 쓰인 스킬입니다. 결과물은 한국어로 요청하면 되지만, 예시와 기준이 미국 시장 기준이라 네이버·쿠팡 상황에 맞게 걸러 써야 합니다.
- 업데이트는 각 출처 저장소에서 다시 받아 덮어쓰면 됩니다.
