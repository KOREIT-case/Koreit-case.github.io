# WordPress.com 테마 후보 (koreit-case 사례집)

WordPress.com 공개 테마 API로 전체 330종을 조회해, 현재 `index.html`의 팔레트·타이포·
페이지 구조 기준으로 7종을 추린 기록. 순위는 이전 시 **덜 뜯어고쳐도 되는 순서**.

## 선별 기준

1. 크림/페이퍼 계열 바탕 + 잉크색 헤딩 (`--cream #F4EFE6` / `--ink #0E1620`)
2. 사례 목록 → 개별 사례로 이어지는 구조
3. 사진 없이 표·타임라인·큰 숫자로 끌고 갈 수 있는 본문
4. 섹션마다 배경 톤을 바꿀 수 있는 블록 구조

## 결론

| 가는 방향 | 테마 | 이유 |
| --- | --- | --- |
| 한 테마로 전부 통일 | **Portia** | 크림+네이비 세리프, CASE STUDIES 구조 내장, 섹션 색 밴드 기본 제공 |
| 허브 / 사례 분리 | **Yuga** + **NotesLab** | 허브는 건축 스튜디오형 프로젝트 그리드, 사례는 지표 블록 + 긴 분석 본문 |
| 섹션 색 구분 최대 | Stijl | 케이스 스터디 발행용 테마. 원색 팔레트 교체가 전제 |
| 결제 없이 시작 | Twenty Twenty-Five | 유일한 무료 후보. 자유도 최고, 대신 전부 직접 설계 |

## 후보 7종

| # | 테마 | 등급 | 쓸 자리 | 손봐야 할 것 |
| --- | --- | --- | --- | --- |
| 01 | [Portia](https://portiademo.wordpress.com/) | Premium | 메인 허브 + 전 사례 통일 | 브라운 보조색 → 사례 악센트로 교체 |
| 02 | [Yuga](https://yugademo.wordpress.com/) | Premium | 메인 허브 (프로젝트 그리드) | 사진 비중 큼. 수치 패널로 대체 필요 |
| 03 | [NotesLab](https://noteslabdemo.wordpress.com/) | Personal | 용운·장미 상세 페이지 | 히어로 추상 텍스처 교체 |
| 04 | [Stijl](https://stijldemo.wordpress.com/) | Personal | 섹션 색 구분 강화 시 | 데스틸 원색 → KOREIT 팔레트 |
| 05 | [Kamala](https://kamalademo.wordpress.com/) | Premium | 세리프 이탤릭 히어로 유지 시 | 웰니스 톤 이미지·버튼 조정 |
| 06 | [Launchit](https://launchitdemo.wordpress.com/) | Premium | 다크 방향 전환 시 | 단일 랜딩 구조. 목록 템플릿 별도 |
| 07 | [Twenty Twenty-Five](https://twentytwentyfivedemo.wordpress.com/) | Free | 무료 기준선 | 색·폰트·간격 전부 직접 |

## 섹션 색 밴드 설계

테마와 무관하게 적용 가능한 사례 페이지 공통 스킴. 스크롤 시
**막힘 → 개입 → 성과**가 색으로 읽히도록 배치하고, 개입 구간에서 한 번만 반전한다.

| 섹션 | 배경 | 글자 | 의도 |
| --- | --- | --- | --- |
| 히어로 | `#F4EFE6` | `#0E1620` | 기준 톤 |
| 문제 정의 | `#EAE3D6` | `#0E1620` | 반 톤 어둡게 |
| KOREIT 개입 | `#0E1620` | `#F4EFE6` | 반전 — 최대 전환점 |
| 성과·수치 | `#FBF8F2` | `#0E1620` | 최고 명도, 표 가독성 |
| 타임라인 | `#EDF1FB` | `#12308A` | 사례 악센트의 연한 버전 |
| 푸터 | `#0E1620` | `#8A939E` | 잉크로 닫기 |

사례별 악센트는 현행 유지 — 장미 `#1B4FD8`, 용운 `#0D7A5F`.
타임라인 밴드 배경만 사례 악센트를 따라가면 두 페이지가 같은 틀 안에서 구분된다.
