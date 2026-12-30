# CONVENTIONS.md — 보관함 규칙

사람과 AI가 같이 따르는 규칙이다. 쓰면서 내 일에 맞게 고친다.

## 폴더

| 폴더 | 무엇 | 기준 |
|---|---|---|
| `00_Inbox/` | 일단 여기 (원본) | 받은 그대로 둔다. AI는 읽기만 하고 고치지 않는다. |
| `10_Projects/` | 끝이 있는 일 | 프로젝트마다 폴더 하나, 그 안에 허브 노트 한 장. |
| `20_Areas/` | 끝이 없는 일 | 학업, 커리어처럼 오래 맡는 영역. `학업/` 과 `커리어/` 는 미리 만들어 두었다. |
| `30_Resources/` | 정리한 노트와 자료 | 한 노트에 한 가지 생각. 제목은 무슨 내용인지 알 수 있게. |
| `40_Archive/` | 끝난 것 | 끝났거나 멈춘 것을 옮긴다. |
| `Daily/` | 날짜별 기록 | YYYY-MM-DD.md. 그날 한 일과 AI와 나눈 대화 기록. |
| `MOC/` | 목차 노트 | index.md (전체 목차), me.md (나). |
| `Operating/` | 일하는 방식 | AI와 일하면서 배운 것, 틀, 부탁할 때 쓰는 글. |

번호가 붙은 `10`~`40` 이 PARA(Projects, Areas, Resources, Archives)다. 하위 폴더는 필요해질 때 만든다.

## 원본과 정리한 것

- `00_Inbox/` = 원본. 다른 AI에서 꺼낸 대화 기록, 캡처, 받은 파일. 고치지 않는다.
- 나머지 폴더 = 정리한 것. AI가 원본을 읽고 새 노트로 쓴다. 어느 원본에서 왔는지 노트에 적는다.
- 원본에 개인 정보가 많으면 정리가 끝난 뒤 사람이 지운다. AI는 지우지 않는다.

## 노트 맨 위 속성

```
---
title: 노트 제목
type: project | area | note | daily | moc | course | activity | portfolio | application | experience
status: active | paused | done
tags: []
created: YYYY-MM-DD
---
```

필요 없는 줄은 빼도 된다. 틀로 새 노트를 만들 때 `{{title}}` 은 제목으로, `{{date}}` 는 오늘 날짜로 바꾼다.

## 쓰는 법

- 한 노트에 한 가지. 길어지면 나눈다.
- 다른 노트는 `[[노트 이름]]` 으로 잇는다.
- 확인되지 않은 것은 `TODO:` 로 남긴다.
- 프로젝트는 폴더 하나에 허브 노트 한 장. 이름은 폴더와 같게 한다(`10_Projects/졸업작품/졸업작품.md`). 틀은 `Operating/templates/project.md`.
- 과목, 활동, 포트폴리오, 지원서, 경험카드도 `Operating/templates/` 의 틀로 만든다. 규칙은 `학업.md` 와 `커리어.md` 에 있다.
