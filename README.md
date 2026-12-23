# 공문 통역사

**공문서를 법정 서식 규칙과 국립국어원 '다듬은 말'로 검수하고, 어려운 안내문은 쉬운 말로 풀어 주는 MCP 서버입니다.**

[▶ 브라우저에서 바로 체험하기](https://kanghyun-park.github.io/gongmun-mcp/) · [시연 영상](https://kanghyun-park.github.io/gongmun-mcp/demo.html)

![공문 통역사 체험 화면](docs/demo.jpg)

## 왜 만들었나

공문서는 날짜, 금액, 항목 기호를 쓰는 방법이 법령으로 정해져 있어 작성할 때 실수하기 쉽고, 받는 사람에게는 말이 어렵습니다.
LLM에게 검수를 맡기면 물을 때마다 답이 달라지거나 없는 조문을 지어낼 수 있습니다.
그래서 **판단은 규칙 엔진이 하고, LLM은 결과를 전달하는 구조**로 만들었습니다.

- 같은 문서에는 항상 같은 결과가 나옵니다.
- 지적마다 근거 조문이나 사전 번호가 붙습니다.
- 외부 API를 호출하지 않으며, 입력한 문서를 저장하지 않습니다.

## 검수 예시

| 원문 | 고칠 말 | 근거 |
|---|---|---|
| 2026년 12월 15일 | 2026. 12. 15. | 행정업무규정 제7조⑤ |
| 오후 2시 | 14:00 | 행정업무규정 제7조⑤ |
| 금1,250,000원(금일백이십만원) | 금1,250,000원(금일백이십오만원) | 행정업무규정 시행규칙 제2조② |
| MOU | 업무 협약(MOU) | 국어기본법 제14조① |

[예시 기안문](tests/data/S1_기안문.txt)을 검사한 결과의 일부입니다.

## 제공하는 도구

| 도구 | 하는 일 |
|---|---|
| `check_official_document` | 공문·보도자료를 검사해 고칠 말과 근거를 표로 정리 |
| `fix_official_document` | 확실한 서식 위반만 자동으로 고치고, 나머지는 확인 목록으로 안내 |
| `explain_received_notice` | 받은 안내문을 쉬운 말 풀이와 할 일 카드(기한·금액·서류·문의처)로 정리 |
| `find_plain_word` | 어려운 말을 '다듬은 말'에서 찾기 |
| `format_amount` | 금액을 공문서 표기로 변환 |
| `explain_rule` | 규칙의 근거 조문 보기 |

## 실행 방법

Python 3.11 기준입니다.

```bash
git clone https://github.com/kanghyun-park/gongmun-mcp.git
cd gongmun-mcp
pip install -r requirements.txt
python server.py
```

서버 주소는 `http://localhost:8000/mcp`(Streamable HTTP)이고, 포트는 환경 변수 `PORT`로 바꿀 수 있습니다.
Claude Code에는 이렇게 연결합니다.

```bash
claude mcp add --transport http gongmun http://localhost:8000/mcp
```

테스트는 이렇게 실행합니다.

```bash
pip install pytest
python -m pytest -q tests
```

## 폴더 구조

```text
gongmun-mcp/
├── server.py            # MCP 서버(도구 6개)
├── gongmun/
│   ├── engine.py        # 검사·수정 실행
│   ├── format_rules.py  # 날짜·금액·항목 기호 등 서식 규칙
│   ├── words.py         # 쉬운 말 찾기
│   ├── notice.py        # 받은 안내문 풀이
│   ├── rules_registry.py # 규칙 16개와 근거 조문
│   └── data/            # 다듬은 말 13,519건, 표제어 목록
├── tests/
└── Dockerfile
```

## 한계

- 서식과 쉬운 말만 검사합니다. 맞춤법과 문서 내용은 확인하지 않습니다.
- 서식 점수와 쉬운 말 점수는 이 도구의 자체 지표이며, 공식 평가 점수가 아닙니다.
- 개인정보가 들어 있거나 공개하면 안 되는 문서는 넣지 마세요.

## 자료 출처

- 국립국어원 [다듬은 말](https://www.korean.go.kr/front/imprv/refineList.do?mn_id=158) (2026-12-01 수집)
- 국립국어원 표준국어대사전 표제어 여부 (2026-12-01~02 조회)

## AI 활용

이 저장소의 코드와 문서를 작성할 때 Claude Code를 사용했습니다.
문서 검수 결과는 LLM이 아니라 저장소에 있는 규칙 엔진이 만듭니다.

2026 비 마이 에이전트(Be My Agent) 공모전 출품작입니다.
