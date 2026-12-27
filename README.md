# SellerShield MCP

SellerShield(셀러쉴드)는 구매대행·위탁판매 셀러가 상품을 등록하기 전에 지재권(상표·캐릭터 IP), KC 인증, 수입식품, 통관 금지 위험을 1차로 확인하도록 돕는 사전 스크리닝 도구입니다. 이 저장소는 SellerShield의 원격 MCP(Model Context Protocol) 서버 소개 및 연결 안내만 담고 있으며, 앱 코드는 포함하지 않습니다.

## 연결 정보

| 항목 | 내용 |
|---|---|
| MCP 주소 | `https://sellershield-kr.vercel.app/mcp` |
| 전송 방식 | Streamable HTTP (`POST`만, 무상태, JSON 응답) |
| 인증 | `Authorization: Bearer <ssk_...>` (또는 `X-API-Key: <ssk_...>`) |
| 서버 이름 / 버전 | `sellershield` / `0.1.0` |
| 공식 MCP Registry 이름 | `io.github.shindongsu68-bot/sellershield` |
| 안내 페이지 | https://sellershield-kr.vercel.app/mcp-connect |

키 없이 호출하면 `401`과 함께 `missing_api_key` 오류를 돌려줍니다.

## 도구

| 도구 | 하는 일 | 입력 | 비고 |
|---|---|---|---|
| `sellershield_check_product` | 상품 1건 검수 | `title` (필수, 2~300자), `body` (선택, 3,000자까지), `strict` (선택, 주의를 차단으로 올림) | 1건 차감 |
| `sellershield_check_batch` | 상품 최대 50건 일괄 검수 | `items` (1~50개, 각 항목은 `title`·`body`), `strict` (선택) | 항목 수만큼 차감 |
| `sellershield_rule_info` | 판정 기준·검사 영역·입력 한도 안내 | 없음 | 차감 없음 |

`check_product` 결과에는 `verdict`(PASS·WARN·BLOCK·UNKNOWN), `score`, `summary`, 영역별 결과(`IP`, `KC`, `FOOD`, `CUSTOMS`, `OTHER`), 근거 목록(`findings`), 안전한 상품명 제안(`safeTitle`), 확인 체크리스트, 면책 문구가 들어 있습니다. 모든 도구는 읽기 전용(read-only)입니다.

## 주의할 한계

- MCP 경로에서는 규칙 엔진만 실행합니다. AI 사진 판독과 특허청 실시간 상표 조회는 MCP에서 하지 않으며 셀러쉴드 웹사이트에서 이용합니다.
- 규칙에서 위험 신호를 찾지 못한 경우에도 최종 판정은 `UNKNOWN`(아직 확인되지 않음)이며 "안전"을 뜻하지 않습니다.
- 결과 문구는 한국어로 제공됩니다.
- 결과는 등록 전 참고용 사전 스크리닝이며 법률 자문이 아닙니다.

## API 키 받기

API 키는 셀러쉴드 프로 이용권 구매자에게 개별 발급됩니다. MCP만 따로 판매하는 이용권은 없습니다. 발급 방법과 이용 조건은 https://sellershield-kr.vercel.app/mcp-connect 를 확인해 주세요. 문의: yeodeolpalja@gmail.com

## 설정 예시

사용하는 MCP 클라이언트의 형식에 맞춰 아래 값을 넣습니다. (클라이언트마다 설정 형식이 다를 수 있습니다.)

```json
{
  "mcpServers": {
    "sellershield": {
      "type": "http",
      "url": "https://sellershield-kr.vercel.app/mcp",
      "headers": {
        "Authorization": "Bearer ${SELLERSHIELD_API_KEY}"
      }
    }
  }
}
```

## 링크

- 웹사이트: https://sellershield-kr.vercel.app
- MCP 연결 안내: https://sellershield-kr.vercel.app/mcp-connect
- 개인정보처리방침: https://sellershield-kr.vercel.app/privacy
- 이용약관: https://sellershield-kr.vercel.app/terms

## 라이선스

MIT License — [LICENSE](./LICENSE) 참고.
