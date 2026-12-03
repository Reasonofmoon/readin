<a id="readme-top"></a>

<div align="center">

# 리드인 신중점 샘플 웹사이트

**독서논술학원의 좌우명 "밑 빠진 독에 물 붓기"를 콩나물시루 비유로 풀어낸 한 페이지짜리 샘플 웹사이트입니다. 물은 독 밑으로 새지만, 그 물줄기가 흘러가며 콩나물을 키웁니다.**

[![Live](https://img.shields.io/badge/demo-live-brightgreen)](https://readin-opal.vercel.app)
![Static](https://img.shields.io/badge/stack-HTML%20%2F%20CSS%20%2F%20JS-blue)

[English](./README.md) · **한국어**

[사이트 보기](https://readin-opal.vercel.app)

</div>

---

## 📄 구성

| 섹션 | 내용 |
|---|---|
| 히어로 | 제목, 사전 쪽지, 물이 새는 독 애니메이션 (canvas + SVG) |
| 철학 | 왜 밑 빠진 독인가: 새는 것과 남는 것 |
| 수업 90분 | 수업 흐름과 원고지 첨삭 예시 |
| 반 안내 | 학년별 네 반 |
| 이달의 책 | 골라 볼 수 있는 책장 |
| 묻고 답하기 | `<details>`로 접은 질문과 답 |
| 마무리 | 자라는 콩나물과 상담 신청 폼 |

> [!NOTE]
> 샘플 사이트입니다. 상담 신청 폼은 입력값을 확인하고 안내 문구만 띄우며, 실제로 어디에도 전송하지 않습니다. 히어로의 물 부은 횟수는 `localStorage`에 저장됩니다.

## 🚀 로컬 실행

```bash
git clone https://github.com/Reasonofmoon/readin.git
cd readin
python -m http.server 4173   # → http://localhost:4173
```

빌드 단계가 없습니다. 사이트 전체가 `index.html`, `main.js`, `styles.css` 세 파일입니다.

## 🎨 디자인

디자인 브리프, 색 토큰, 서체(Bagel Fat One, Gowun Batang, Nanum Pen Script), 레이아웃 계획은 [tasks/website-plan.md](./tasks/website-plan.md)에 있습니다.

<div align="center">

<a href="#readme-top">⬆ 맨 위로</a>

</div>
