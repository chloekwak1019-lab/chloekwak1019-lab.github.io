# 🎯 토익 900+ 단어장 (민주님)

2026-12-27 토익 시험(목표 900점 이상) 대비 **매일 단어 5개 + Part 5 실전 4문제**를 쌓는 모바일 웹페이지입니다.

- 배포 주소: <https://chloekwak1019-lab.github.io/> (→ `toeic.html`로 자동 이동)
- 직접 주소: <https://chloekwak1019-lab.github.io/toeic.html>

## 배포 환경

- 저장소: `chloekwak1019-lab/chloekwak1019-lab.github.io` (public, 브랜치 `main`)
- GitHub Pages: **main 브랜치 루트**를 그대로 배포(별도 빌드 없음). 저장소 이름이 `<아이디>.github.io`여야 루트 주소로 열립니다. **이름을 바꾸면 주소가 깨지니 그대로 두세요.**
- 반영 지연: push 후 보통 30~60초. CDN 캐시가 최대 10분 남을 수 있어 바로 확인이 안 되면 `?v=2` 같은 쿼리를 붙여 보세요.

## 파일 구성

| 파일 | 역할 |
| --- | --- |
| `toeic.html` | 단어장 본체. UI·스타일·스크립트·**Day 데이터(`window.SETS`)** 가 모두 이 파일 하나에 있습니다. |
| `index.html` | 루트 접속 시 `toeic.html`로 넘겨 주는 리다이렉트 페이지. |
| `README.md` | 이 문서(유지보수 안내). |

## 매일 새 Day 추가하는 방법 (오전 10시 업데이트용)

`toeic.html` 안에서 아래 주석 블록을 찾습니다.

```
<!-- ▼▼▼  DAY DATA — 매일 새 Day는 이 배열의 맨 위(첫 요소)에 추가  ▼▼▼ -->
```

그 아래 `<script>` 안의 `window.SETS = [` 바로 다음, **첫 번째 `{` 앞**에 새 Day 객체를 하나 넣으면 됩니다.
화면은 `date` 기준 내림차순으로 자동 정렬되므로, 맨 위에 넣으면 최신 Day가 맨 위에 표시됩니다.

```js
{
  day: 2,
  date: "2026-12-02",
  topic: "Part 5 고난도 문법·어휘",
  subtopic: "분사구문 · 관계대명사 what",
  points: [
    { t: "① 제목", b: "설명 (<b>강조</b> 가능)" },
    { t: "② 제목", b: "설명" }
  ],
  words: [
    {
      word: "comply",
      ipa: "/kəmˈplaɪ/",
      pos: "자동사",
      mean: "준수하다, 따르다",
      ex: { en: "All staff must comply with the new safety rules.", ko: "모든 직원은 새 안전 규칙을 준수해야 한다." },
      colls: [{ en: "comply with ~", ko: "~을 준수하다" }],
      note: "자동사라 전치사 with가 필요. comply to는 틀린 표현."
    }
  ],
  quiz: [
    {
      q: "All employees must ------- with the revised safety regulations.",
      opts: ["comply", "obey", "adhere", "consent"],
      ans: 0,
      exp: "빈칸 뒤에 전치사 with가 있으므로 자동사 comply가 정답. obey는 타동사라 with를 쓰지 않습니다."
    }
  ]
}
```

### 규칙

- `words`는 5개, `quiz`는 4개가 기본입니다(개수는 달라도 화면은 정상).
- `ans`는 **0부터** 시작합니다. (0=A, 1=B, 2=C, 3=D)
- `points`·`exp`·`note` 안의 HTML(`<b>`, `<span class="en">`)은 그대로 렌더됩니다. 바깥 텍스트는 자동 이스케이프됩니다.
- `ipa`는 미국식/영국식 중 하나로 통일해 적습니다(발음 버튼은 en-US·en-GB 두 음성을 모두 제공).
- 빠진 필드는 화면에서 조용히 생략됩니다(오류 없음).

### 배포

```bash
git add -A
git commit -m "Day 2: 분사구문·관계대명사"
git push origin main
```

푸시 후 GitHub Pages가 1~2분 안에 자동 반영합니다. 확인:

```bash
curl -sI https://chloekwak1019-lab.github.io/toeic.html
```

## 저장(localStorage) 키

| 키 | 내용 |
| --- | --- |
| `toeic-memo-v1` | `{"1::notwithstanding": 1, ...}` — 암기 체크 |
| `toeic-quiz-v1` | `{"1-1": 1, ...}` — 문제별 선택한 보기 index |

값은 **방문한 브라우저에만** 저장되며 기기 간 동기화는 없습니다. 페이지 하단 `기록 초기화`로 지울 수 있습니다.

## 그 밖에

- D-day는 `EXAM_DAY = "2026-12-27"` 상수와 오늘 날짜(Asia/Seoul)로 자동 계산합니다. 시험이 끝나면 이 상수만 바꾸면 됩니다.
- 검색 노출 방지를 위해 `noindex,nofollow` 메타 태그를 넣어 두었습니다(링크를 아는 사람만 접속).
