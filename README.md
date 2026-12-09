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

| 문자 | 의미 |
|:---:|---|
| `0` | 바닥 |
| `1` | 벽 🧱 |
| `C` | 수집품 💎 |
| `E` | 출구 🚪 |
| `P` | 플레이어 🧑 |

## ✨ 주요 기능

<table>
<tr>
<th width="50%">🧩 Mandatory</th>
<th width="50%">🎁 Bonus</th>
</tr>
<tr>
<td valign="top">

- 📄 **맵 파싱**: `.ber` 파일 읽기
- 🧱 **맵 검증**: 직사각형, 테두리 벽, 필수 요소 개수
- 🔍 **경로 검증**: DFS로 모든 수집품과 출구에 도달할 수 있는지 확인
- 🎮 **게임 루프**: 방향키 이동, 이동 횟수 출력
- ❌ `ESC`와 창 닫기로 종료

</td>
<td valign="top">

- 👾 **적**: 적 배치와 이동
- ⚔️ **공격**: `X` 키로 공격
- 🎞️ **스프라이트 애니메이션**
- 🔢 **이동 횟수 화면 표시**: 숫자 스프라이트로 그리기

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

| 파일 | 역할 |
|---|---|
| `so_long.c` | 진입점, 초기화 |
| `so_long_util*.c` | 맵 파싱 · 검증, DFS 경로 검사, 렌더링, 입력 처리 |
| `so_long_*_bonus.c` | Bonus: 적, 공격, 애니메이션, 화면 이동 횟수 |
