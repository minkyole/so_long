<div align="center">

# 🕹️ so_long

**모두 모으고, 탈출하라!**

![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=white)
![MiniLibX](https://img.shields.io/badge/MiniLibX-4B4B4B?style=for-the-badge)
![macOS](https://img.shields.io/badge/macOS-000000?style=for-the-badge&logo=apple&logoColor=white)
![42 Seoul](https://img.shields.io/badge/42_Seoul-000000?style=for-the-badge&logo=42&logoColor=white)

*MiniLibX로 만든 2D 탑다운 게임*

</div>

---

## 📖 소개

플레이어가 맵의 **수집품을 모두 모은 뒤 출구로 나가면** 클리어하는 2D 게임입니다.

## 🗺️ 맵 (`.ber`)

```
1111111111111
10010000000C1
1000011111001
1P0011E000001
1111111111111
```

| 문⁠자 | 의⁠미 |
|:---:|---|
| `0` | 바⁠닥 |
| `1` | 벽 🧱 |
| `C` | 수⁠집⁠품 💎 |
| `E` | 출⁠구 🚪 |
| `P` | 플⁠레⁠이⁠어 🧑 |

## ✨ 주요 기능

<table>
<tr>
<th width="50%">🧩 Mandatory</th>
<th width="50%">🎁 Bonus</th>
</tr>
<tr>
<td valign="top">

- 📄 **맵 파⁠싱**: `.ber` 파⁠일 읽⁠기
- 🧱 **맵 검⁠증**: 직⁠사⁠각⁠형, 테⁠두⁠리 벽, 필⁠수 요⁠소 개⁠수
- 🔍 **경⁠로 검⁠증**: DFS로 모⁠든 수⁠집⁠품⁠과 출⁠구⁠에 도⁠달⁠할 수 있⁠는⁠지 확⁠인
- 🎮 **게⁠임 루⁠프**: 방⁠향⁠키 이⁠동, 이⁠동 횟⁠수 출⁠력
- ❌ `ESC`와 창 닫⁠기⁠로 종⁠료

</td>
<td valign="top">

- 👾 **적**: 적 배⁠치⁠와 이⁠동
- ⚔️ **공⁠격**: `X` 키⁠로 공⁠격
- 🎞️ **스⁠프⁠라⁠이⁠트 애⁠니⁠메⁠이⁠션**
- 🔢 **이⁠동 횟⁠수 화⁠면 표⁠시**: 숫⁠자 스⁠프⁠라⁠이⁠트⁠로 그⁠리⁠기

</td>
</tr>
</table>

## 🔁 게임 흐름

```mermaid
%%{init: {"flowchart": {"htmlLabels": false}} }%%
flowchart TD
    A[.ber 맵] --> B[파싱 · 검증]
    B --> C[DFS 경로 검사]
    C --> D{게임 루프}
    D --> E[방향키 입력]
    E --> F[이동 · 수집]
    F --> G{수집품을 다<br/>모으고<br/>출구 도착?}
    G -- 아니오 --> D
    G -- 예 --> H[🎉 클리어]
```

## 🚀 빌드 및 실행

```bash
make          # so_long
make bonus    # so_long_bonus
./so_long map.ber
./so_long_bonus map2.ber
```

> 🗺️ `map.ber` ~ `map7.ber`에 테스트 맵이 있습니다. macOS용 MiniLibX 기준입니다.

## 🗂️ 구조

| 파⁠일 | 역⁠할 |
|---|---|
| `so_long.c` | 진⁠입⁠점, 초⁠기⁠화 |
| `so_long_util*.c` | 맵 파⁠싱 · 검⁠증, DFS 경⁠로 검⁠사, 렌⁠더⁠링, 입⁠력 처⁠리 |
| `so_long_*_bonus.c` | Bonus: 적, 공⁠격, 애⁠니⁠메⁠이⁠션, 화⁠면 이⁠동 횟⁠수 |
