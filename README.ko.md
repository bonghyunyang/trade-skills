<div align="center">

# trade-skills

### 수출, 어느 나라부터 가야 할까?

품목 이름만 말하면 됩니다. HS코드도, API 키도, 회원가입도 필요 없습니다.

[![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-6f42c1)](https://claude.com/claude-code)
[![Tests](https://github.com/bonghyunyang/trade-skills/actions/workflows/tests.yml/badge.svg)](https://github.com/bonghyunyang/trade-skills/actions/workflows/tests.yml)
[![License](https://img.shields.io/badge/license-MIT-black)](LICENSE)

[English](README.md) · **한국어**

</div>

---

해외영업 담당자가 다음에 공략할 나라를 숫자로 고르도록 돕는 Claude 스킬입니다.
품목을 말하면 UN Comtrade 무역통계를 조회해서 나라별 순위와 근거를 한국어로 정리해 줍니다.

> [!WARNING]
> **쓰기 전에 세 가지만 확인해 주세요.** 모르고 쓰면 숫자는 맞는데 결론이 거꾸로 나옵니다.
>
> - **"점유율"은 수입품 중 비중입니다.** 현지에서 만들어 파는 물량은 통계에 없어서 시장 점유율과는 다릅니다.
> - **바이어 회사 이름은 나오지 않습니다.** 한국의 수출입 신고 정보는 법에 따라 공개되지 않습니다.
> - **수출 절차와 관세는 이 도구가 검증하지 않습니다.** 관세율은 꼭 따로 확인하세요.

## 설치

Claude Code에서 아래 두 줄을 차례로 입력하세요.

```
/plugin marketplace add bonghyunyang/trade-skills
/plugin install trade-stats@trade-skills
```

인터넷 연결과 `python3` 3.11 이상이 필요합니다. 따로 설치할 패키지는 없습니다.

claude.ai나 Cowork에서 쓰려면 [Releases](https://github.com/bonghyunyang/trade-skills/releases)에서
`trade-stats-lookup.zip`을 받아 스킬로 올리면 됩니다. 다만 이 두 곳에서 잘 동작하는지는 아직 확인하지 못했습니다.

## 이렇게 물어보세요

> "화장품 미국 시장 어때?"

> "화장품 어디 새로 뚫을 데 없나?"

> "이차전지 어느 나라부터 뚫어야 해?"

> "싱가포르에 뭘 팔면 좋을까?"

| 이럴 때 | 조회 범위 | 걸리는 시간 |
|---|---|---|
| 아는 나라끼리 비교할 때 | 지정한 나라, 또는 한국 교역 상위 10개국 | 3~5분 |
| 안 가본 나라를 찾을 때 | UN Comtrade에 통계를 내는 전 세계 나라 | 1~2분 |

한 번 조회한 결과는 7일 동안 저장되므로 같은 질문에는 바로 답이 나옵니다.

## 결과 읽는 법

**여유 시장**부터 보세요. 그 나라 총수입에서 한국산을 뺀 금액으로, 아직 우리 몫이 아닌 돈입니다.
매력도 점수는 여유 시장과 시장 성장률을 절반씩 반영합니다.

시장 성장률과 한국 수출 성장률은 나란히 놓고 보세요.

| 시장 | 한국 수출 | 이런 뜻입니다 |
|---|---|---|
| 커진다 | 줄어든다 | 자리를 뺏기는 중입니다 |
| 줄어든다 | 커진다 | 다른 나라로 다시 나가는 중계무역일 수 있습니다 |
| 커진다 | 더 빨리 커진다 | 점유율을 늘리는 중입니다. 지금 밀어볼 만합니다 |

- **여유 시장이 크다고 빈 시장은 아닙니다.** 한 나라가 수입의 60% 이상을 쥐고 있으면 ⚠️로 표시합니다.
- **순위에서 빠진 나라는 이유를 보세요.** `측정불가`는 데이터가 없어 비교하지 못한 나라, `규모 미달`은 실제로 시장이 작은 나라입니다.
- **나라마다 기준 연도가 다를 수 있습니다.** 표를 보고서에 옮길 때는 기준 연도도 함께 적어 주세요.

더 자세한 내용은 [데이터 출처와 한계](plugins/trade-stats/skills/trade-stats-lookup/references/data-notes.md)에 있습니다.

## 어디까지 확인했나

한국 수출 총액과 화장품(HS 3304) 수출액은 관세청 공표치와 매주 자동으로 대조합니다.
다만 아직 만든 사람만 써 봤고 확인한 환경도 Claude Code뿐입니다.

숫자가 이상하면 [여기에 알려 주세요](https://github.com/bonghyunyang/trade-skills/issues/new?template=wrong-number.yml).
HS코드와 나라 이름을 적어 주시면 확인하기 쉽습니다.

## 라이선스

코드는 [MIT](LICENSE)입니다. **함께 들어 있는 참조 데이터는 MIT가 아닙니다.** 특히 `hs.json`의 품목 설명은
세계관세기구(WCO)가 저작권을 주장하므로 포크하거나 상업적으로 쓰기 전에 [NOTICE](NOTICE)를 확인하세요.

무역통계 출처는 [UN Comtrade](https://comtrade.un.org)이며, 유엔은 이 프로젝트를 보증하지 않습니다.

명령어 사용법과 개발 안내는 [영문 README](README.md)에 있습니다.
