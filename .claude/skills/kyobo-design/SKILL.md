---
name: "kyobo-design"
description: "사용자가 /kyobo-design 을 직접 입력했을 때만 쓴다. \"PPT 만들어줘\" 같은 일반 요청에는 스스로 불러오지 않는다."
---

# kyobo-design — 표준 디자인으로 보고용 PPT 만들기

> **직접 부를 때만 쓴다.** 사용자가 `/kyobo-design`을 입력한 경우에만 이 문서를 따른다. 일반 PPT 요청에서 이 스킬을 스스로 고르지 않는다.

메모·문서·기존 PPT 내용을 **편집 가능한 16:9 PPTX**로 만든다. 색·글자·간격·부품·아이콘은 이 문서에 적힌 값만 쓴다.
python-pptx로 만들고, 결과는 .pptx 파일로 준다. (pptx 스킬이 있으면 파일 읽기·미리보기에 함께 쓴다.)

## 작업 순서

1. **내용 파악** — 입력에서 핵심 메시지와 **사실 항목**(숫자·연도·고유명사·설비/시스템명)을 뽑아 목록으로 둔다. 보고 대상·장수가 없으면 한 번 묻고, 답이 없으면 본문 5~9장.
2. **구성안 → 사용자 확인** — 장마다 결론 한 문장(헤드라인)과 부품 하나를 정해 표로 보여 준다(쪽 · 섹션 라벨 · 헤드라인 · 부품 · 근거). 첫 장 C01, 끝 장 C10, 본문 5장 이상이면 둘째 장 C02. **승인을 받은 뒤** 그린다.
3. **그리기** — 아래 `kyobo.py`를 작업 폴더에 그대로 저장하고 `import kyobo as K`로 쓴다. 본문 장은 `K.frame()`으로 머리글·바닥글을 그리고, 본문 구역 안만 부품 치수대로 그린다. 부품 하나는 `K.group()` 하나로 묶는다.
4. **검사** — 끝내기 전 점검표를 모두 확인한다. 원본 사실 항목이 PPT 글자에 모두 들어 있는지 코드로 확인한다(공백 무시 비교).
5. **미리보기** — PNG로 바꿔 직접 보고, 글자 겹침·잘림·구역 이탈을 고친다. LibreOffice로 그릴 때는 Pretendard가 없으면 대체 글꼴로 보이고, 한글·숫자 사이가 벌어져 보일 수 있다(실제 PowerPoint에서는 정상).
6. **전달** — Pretendard 본과, `K.FONT = "맑은 고딕"`으로 바꿔 만든 대체본 두 파일을 준다.

## 꼭 지킬 것
- 원본의 숫자·연도·고유명사는 그대로. 없는 사실을 더하지 않는다. 오타로 보여도 고치기 전에 묻는다.
- 색은 아래 10개만, 글자 크기는 60·48·36·24·18·13.5pt만. 그라데이션·그림자·둥근 모서리 없음.
- 글자를 그림으로 굽지 않는다. 아이콘은 `K.icon()`(고칠 수 있는 도형)으로만. 그림 파일·이모지·번호 대체 금지.
- **남색 채움은 한 장에 한 곳**(현재 단계, 목표, 마지막 STEP, 핵심 공정 중 하나). 2cm 미만 아이콘 원은 세지 않는다.
- **초록은 "지금·핵심" 표시에만**: 섹션 라벨, 강조 연도, '현재' 배지, 강조 행 막대, 번호. 초록 본문 글자 금지.
- **시간은 색으로**: 과거 = `surface_strong` 면, 현재 = `primary` 채움, 미래 = 흰 바탕 + 1.5pt 점선 `secondary`.
- 헤드라인은 결론형 "~합니다" 한 줄(36pt, 24자 이내). 부제는 근거 한 줄(34자 이내). 본문은 개조식 명사형("~ 구축").

## 색 (토큰 이름 → HEX)
| 토큰 | HEX | 쓰는 곳 |
|---|---|---|
| `primary` | #0B1F4B | 헤드라인, 강조 패널, 아이콘 원, 표지 오른쪽 패널 |
| `accent` | #1F8A3E | 섹션 라벨, 액센트 막대, 강조 연도·번호, '현재' 배지 |
| `secondary` | #6C86B8 | 흐름 화살표, 타임라인 눈금, 미래 단계 점선 |
| `text` | #1A2233 | 본문 |
| `text_muted` | #5B6577 | 부제, 보조 설명 |
| `text_faint` | #8A93A3 | 바닥글만 |
| `white` | #FFFFFF | 바탕, 남색 위 글자 |
| `surface` | #F2F5FA | 카드, 강조 행 배경 |
| `surface_strong` | #DCE4F2 | 과거 단계, 타임라인 축, 남색 위 보조 글자 |
| `divider` | #D9DEE7 | 행 구분선 |

## 글자 (Pretendard, 대체: 맑은 고딕)
| 스타일 | 크기 | 굵기·색 | 한도 |
|---|---|---|---|
| `cover_title` | 60pt | 굵게 primary (마지막 줄 accent) | 줄당 9자 |
| `cover_year` | 48pt | 굵게 white | 4자 |
| `headline` | 36pt | 굵게 primary | 24자 |
| `subtitle` / `item_title` / `row_body` | 24pt | 보통 text_muted / 굵게 primary / 보통 text | 34자 |
| `body` / `body_muted` / `label` | 18pt | 보통 text / 보통 text_muted / 굵게 accent | 부품별 |
| `footer` | 13.5pt | 보통 text_faint | 40자 |

글자 수 세기: 한글 1자 = 1, 공백·가운뎃점·숫자·영문 = 0.5. 18pt 1자 ≈ 0.64cm, 24pt ≈ 0.85cm, 36pt ≈ 1.27cm.

## 화면 (33.87 × 19.05cm, 1cm = 360000 EMU)
- 머리글: 초록 막대(1.91, 1.38cm · 1.27×0.16cm) → 섹션 라벨 `NN · 구역명`(y 2.0) → 헤드라인(y 3.05) → 부제(y 4.73). `K.frame()`이 그린다.
- 본문 구역: x 1.91~31.97cm(폭 30.06), y 6.61~16.93cm → `K.X0, K.W, K.TOP, K.BOTTOM`. 계단·카드 바닥은 16.93에 맞춘다.
- 바닥글: y 18.12cm, 왼쪽 "출처: 문서명 (날짜)", 오른쪽 "04 / 11".
- 간격: 부품 사이 0.64cm, 사이에 화살표가 들어가면 1.93cm. 줄 간격 150%(18pt 0.95cm, 24pt 1.08cm).
- 선: 구분선 1.5pt `divider` / 강조 윗선 2.25pt `primary` / 타임라인 축 6pt `surface_strong`.

## 부품 고르기
| 내용 성격 | 항목 수 | 부품 |
|---|---|---|
| 첫 장 | – | C01 표지 |
| 요약, 시점별 정리 | 3~5행 | C02 요약 행 목록 |
| 연도별 이력 | 4~10 | C03 상하 교차 연혁 |
| 단계별 계획, 현재 위치 | 2~4 | C04 계단식 로드맵 |
| 여러 개를 하나로 통합 + 효과 | 출발 2, 효과 3~4 | C05 합치기 흐름 + 번호 열 |
| 목표 1개 + 하위 과제 | 3~5 | C06 목표 패널 + 아이콘 목록 |
| 무게가 비슷한 항목 | 정확히 4 | C07 아이콘 4분할 |
| 일의 흐름 + 단계별 조치 | 3~5 | C08 공정 흐름 + 단계 설명 |
| 차례대로 하는 일 → 목표 | 2~4 | C09 단계 카드 |
| 어디에도 안 맞음 | 1~2열 | C11 2단 개조식 |
| 마지막 장 | – | C10 마무리 |
같은 부품을 3장 넘게 연달아 쓰지 않는다. 항목 수가 범위 밖이면 장을 나누거나 C11.

## 부품 치수 (cm)
- **C01 표지** (프레임 없음): 오른쪽 `primary` 패널 x 22.23~끝, 전체 높이. 패널 안 초록 막대(23.28, 14.82 · 1.69×0.21) + 연도 48pt 흰색(23.23, 15.49). 왼쪽 초록 막대(1.91, 3.97 · 1.69×0.21) + 제목 60pt 2~3줄(x 1.85, y 4.82부터 줄 간격 2.38, 마지막 줄 `accent`) + 요지 24pt `text`(y 12.72) + "날짜 · 조직" 18pt `text_muted`(y 16.39).
- **C02 요약 행**: 전체 폭 행 3~5개, 행 높이 2.54. 행 사이 1.5pt 구분선. 라벨 열 24pt 굵게(6자) + 내용 열 x 7.94부터 24pt(28자). 강조 행 1개 = `surface` 배경 + 왼쪽 `accent` 세로 막대(폭 0.21) + 굵게, 라벨 `accent`.
- **C03 연혁**: 가운데 축 6pt `surface_strong` y 11.64. 점 0.53cm 네모 `primary`(강조 `accent`), 본문 폭 ÷ 개수 간격의 가운데. 홀수 번째 위·짝수 번째 아래로 연도 24pt 굵게 + 설명 2줄 18pt `text_muted` 가운데 정렬(글상자 폭 = 간격×2, 양 끝은 본문 구역 안으로). 눈금 1.5pt `secondary` 길이 1.43.
- **C04 로드맵**: 같은 폭 9.53 박스 2~4개, 오른쪽으로 높아지는 계단(높이 예 3.8 / 6.1 / 8.5), 바닥 16.93. 과거 `surface_strong`, 현재 `primary` + 위 0.3cm에 '현재' 배지(3.18×0.95, `accent`, 18pt 흰 굵게), 미래 흰 바탕 + 점선. 안: 단계 라벨 18pt → 제목 24pt 굵게 2줄(줄당 9자) → 설명 18pt(14자).
- **C05 합치기**: 위 왼쪽 `surface` 박스 2개(9.0×2.7, 제목 24pt 굵게 12자 + 설명 18pt 회색) → `accent` 블록 화살표(2.96×2.33, `MSO_SHAPE.RIGHT_ARROW`) → 오른쪽 `primary` 박스(글자 24pt 흰 굵게 2줄, 아래 초록 짧은 막대). 아래 효과 열 3~4개: 2.25pt `primary` 윗선 + 번호 `01` 18pt 굵게 `accent` + 설명 2줄 18pt(줄당 10자).
- **C06 목표 패널**: 왼쪽 `primary` 패널 8.47×10.27(초록 막대 + 라벨 18pt `surface_strong` + 목표 24pt 흰 굵게 2~3줄, 줄당 6자). 오른쪽 구분선 사이 행 3~5개: 아이콘 + 제목 24pt 굵게(20자) + 설명 18pt `text_muted`(28자).
- **C07 4분할**: 2열×2행, 열 폭 14.71, 행 높이 5.0. 칸마다 2.25pt `primary` 윗선 + 아이콘 + 제목 24pt 굵게(10자) + 설명 1~2줄 18pt(첫 줄 `text`, 둘째 줄 `text_muted`, 19자).
- **C08 공정 흐름**: 단계 헤더 카드 높이 2.54(`surface`, 아이콘 + 단계명 24pt 굵게 4자), 간격 1.93에 `secondary` 작은 화살표(0.64×0.74). 핵심 단계 1개만 `primary` + 흰 글자 + 반전 아이콘. 카드 아래 0.5cm에 `accent` 밑줄(높이 0.11) + 설명 최대 5줄 18pt(줄당 7자).
- **C09 단계 카드**: 폭 8.73 카드 2~4개, 높이 = 본문 구역 전체, 간격 1.93에 화살표(0.95×1.16). 앞 카드 `surface`, 마지막 카드 `primary`(글자 흰색, 설명 `surface_strong`, 아이콘 반전). 카드 안 (0.7, 0.7)에 아이콘, 오른쪽에 라벨 `STEP 1`/`GOAL` 18pt 굵게 → 제목 24pt 굵게 y+2.8(9자) → 설명 최대 5줄 y+4.2(줄당 8자).
- **C10 마무리** (프레임 없음): C01과 같은 오른쪽 패널·연도. 왼쪽 초록 막대(y 6.88) + "감사합니다" 60pt + 문서 제목 24pt + 날짜·조직.
- **C11 2단 개조식**: C07 윗선 스타일 1~2열. 소제목 24pt 굵게(14자) + 개조식 최대 6줄 18pt, 줄 앞 `·`(줄당 21자).

## 아이콘 28종 (Lucide, ISC 라이선스)
`K.icon(shapes, 이름, x, y, on_dark=False)` — 지름 1.48cm 원 + 2pt 선 그림. 밝은 바탕은 기본, 남색 카드 안은 `on_dark=True`.
| 이름 | 뜻 | 이름 | 뜻 | 이름 | 뜻 | 이름 | 뜻 |
|---|---|---|---|---|---|---|---|
| `settings` | 운영 | `building-2` | 건물·인프라 | `warehouse` | 물류센터 | `chart-line` | 지표 |
| `shield-check` | 안전·리스크 | `truck` | 운송·입출하 | `package` | 상품·보관 | `boxes` | 재고 |
| `split` | 분류 | `combine` | 통합 | `route` | 프로세스 | `file-text` | 문서·매뉴얼 |
| `gavel` | 정책·법규 | `clipboard-check` | 점검·수립 | `database` | 데이터 | `cpu` | AI·시스템 |
| `target` | 목표 | `flame` | 화재·소방 | `users` | 사람·조직 | `handshake` | 협력 |
| `wallet` | 비용 | `calendar` | 일정 | `refresh-cw` | 개선·전환 | `layers` | 단계 |
| `scan-barcode` | 바코드 | `search` | 조사·분석 | `arrow-down-to-line` | 입고 | `arrow-up-from-line` | 출고 |

## 끝내기 전 점검표
- [ ] 색은 10개뿐, 글자 크기는 6단계뿐, 서체는 Pretendard(대체본은 맑은 고딕)
- [ ] 글자가 칸·본문 구역을 넘치거나 겹치지 않는다 (미리보기로 확인)
- [ ] 남색 채움 장당 1곳 이하, 초록은 핵심 표시에만
- [ ] 헤드라인 "~합니다" 한 줄 24자 이내
- [ ] 첫 장 C01, 끝 장 C10 (본문 5장 이상이면 C02 요약)
- [ ] 원본 사실 항목 누락·변형 0건
- [ ] 아이콘은 모두 `K.icon()` 도형, 그림 파일 없음

## kyobo.py (작업 폴더에 그대로 저장해서 쓴다)
```python
"""kyobo-design 도우미: 토큰, 도형·글상자, 공통 틀(프레임), 아이콘(SVG → 고칠 수 있는 도형)."""
import math
import re

from lxml import etree
from pptx import Presentation
from pptx.dml.color import RGBColor
from pptx.enum.shapes import MSO_SHAPE
from pptx.enum.text import MSO_ANCHOR, MSO_AUTO_SIZE, PP_ALIGN
from pptx.oxml.ns import qn
from pptx.util import Emu, Pt

CM = 360000
C = {"primary": "0B1F4B", "accent": "1F8A3E", "secondary": "6C86B8", "text": "1A2233",
     "text_muted": "5B6577", "text_faint": "8A93A3", "white": "FFFFFF", "surface": "F2F5FA",
     "surface_strong": "DCE4F2", "divider": "D9DEE7"}
STYLE = {  # 크기pt, 굵게, 색
    "cover_title": (60, True, "primary"), "cover_year": (48, True, "white"), "headline": (36, True, "primary"),
    "subtitle": (24, False, "text_muted"), "item_title": (24, True, "primary"), "row_body": (24, False, "text"),
    "body": (18, False, "text"), "body_muted": (18, False, "text_muted"), "label": (18, True, "accent"),
    "footer": (13.5, False, "text_faint")}
SLIDE_W, SLIDE_H = 12192000, 6858000
X0, W, TOP, BOTTOM = 685800, 10820400, 2381250, 6096000   # 본문 구역
FONT = "Pretendard"   # 대체본은 "맑은 고딕"


def rgb(name):
    return RGBColor.from_string(C.get(name, name))


def new_deck():
    prs = Presentation()
    prs.slide_width, prs.slide_height = Emu(SLIDE_W), Emu(SLIDE_H)
    return prs


def blank(prs):
    return prs.slides.add_slide(prs.slide_layouts[6])


def _clean(sh):
    st = sh._element.find(qn("p:style"))
    if st is not None:
        sh._element.remove(st)


def rect(shapes, x, y, w, h, fill=None, line=None, line_pt=1.5, dash=False, kind=MSO_SHAPE.RECTANGLE, rot=0):
    s = shapes.add_shape(kind, Emu(int(x)), Emu(int(y)), Emu(int(w)), Emu(int(h)))
    if fill:
        s.fill.solid(); s.fill.fore_color.rgb = rgb(fill)
    else:
        s.fill.background()
    if line:
        s.line.color.rgb = rgb(line); s.line.width = Pt(line_pt)
        if dash:
            ln = s.line._get_or_add_ln()
            cd = etree.SubElement(ln, qn("a:custDash")); ds = etree.SubElement(cd, qn("a:ds"))
            ds.set("d", "500000"); ds.set("sp", "400000")
    else:
        s.line.fill.background()
    if rot:
        s.rotation = rot
    _clean(s)
    return s


def hline(shapes, x, y, w, color="divider", pt=1.5):
    c = shapes.add_connector(1, Emu(int(x)), Emu(int(y)), Emu(int(x + w)), Emu(int(y)))
    c.line.color.rgb = rgb(color); c.line.width = Pt(pt)
    _clean(c)
    return c


def arrow(shapes, cx, cy, w, h, fill="secondary"):
    """가운데 (cx, cy), 오른쪽을 향한 삼각 화살표."""
    return rect(shapes, cx - h / 2, cy - w / 2, h, w, fill=fill, kind=MSO_SHAPE.ISOSCELES_TRIANGLE, rot=90)


def text(shapes, x, y, lines, style="body", color=None, align="left", w=None, pitch=None, line_colors=None):
    """x, y = 글자 시작점. lines = 문자열 또는 줄 목록. 줄 간격 150%."""
    size, bold, col = STYLE[style]
    color = color or col
    lines = [lines] if isinstance(lines, str) else lines
    pitch = pitch or int(size * 12700 * 1.5)
    off = int(size * 508)                        # 글자 왼쪽 여백 보정
    w = w or min(W, SLIDE_W - (x - off))
    h = int(size * 19558) + pitch * (len(lines) - 1)
    tb = shapes.add_textbox(Emu(int(x - off)), Emu(int(y)), Emu(int(w)), Emu(int(h)))
    tf = tb.text_frame
    tf.margin_left = tf.margin_right = tf.margin_top = tf.margin_bottom = 0
    tf.word_wrap = False; tf.auto_size = MSO_AUTO_SIZE.NONE; tf.vertical_anchor = MSO_ANCHOR.TOP
    for i, ln in enumerate(lines):
        p = tf.paragraphs[0] if i == 0 else tf.add_paragraph()
        p.alignment = {"left": PP_ALIGN.LEFT, "center": PP_ALIGN.CENTER, "right": PP_ALIGN.RIGHT}[align]
        if len(lines) > 1:
            p.line_spacing = Pt(pitch / 12700)
        r = p.add_run(); r.text = ln
        r.font.size = Pt(size); r.font.bold = bold
        r.font.color.rgb = rgb((line_colors[i] if line_colors and i < len(line_colors) and line_colors[i] else color))
        rpr = r._r.get_or_add_rPr(); rpr.set("lang", "ko-KR")
        for tag in ("a:latin", "a:ea", "a:cs"):
            etree.SubElement(rpr, qn(tag)).set("typeface", FONT)
    return tb


def group(shapes, name):
    g = shapes.add_group_shape(); g.name = name
    return g


def frame(slide, section, headline, subtitle, source, page, total):
    """본문 장 공통 머리글·바닥글."""
    s = group(slide.shapes, "Frame").shapes
    rect(s, X0, 495300, 457200, 57150, fill="accent")
    text(s, X0, 720090, section, "label")
    text(s, X0, 1097280, headline, "headline")
    if subtitle:
        text(s, X0, 1703070, subtitle, "subtitle")
    if source:
        text(s, X0, 6521768, source, "footer")
    text(s, 11506200 - 1828800, 6521768, f"{page:02d} / {total:02d}", "footer", align="right", w=1828800)


# ── 아이콘: SVG(24×24) → custGeom ─────────────────────────────────
def _arc_to_cubic(x1, y1, rx, ry, phi, fa, fs, x2, y2):
    if rx == 0 or ry == 0:
        return [(x1, y1, x2, y2, x2, y2)]
    cp, sp = math.cos(math.radians(phi)), math.sin(math.radians(phi))
    dx, dy = (x1 - x2) / 2, (y1 - y2) / 2
    x1p, y1p = cp * dx + sp * dy, -sp * dx + cp * dy
    rx, ry = abs(rx), abs(ry)
    lam = x1p ** 2 / rx ** 2 + y1p ** 2 / ry ** 2
    if lam > 1:
        rx, ry = rx * math.sqrt(lam), ry * math.sqrt(lam)
    num = rx ** 2 * ry ** 2 - rx ** 2 * y1p ** 2 - ry ** 2 * x1p ** 2
    co = math.sqrt(max(0, num / (rx ** 2 * y1p ** 2 + ry ** 2 * x1p ** 2)))
    if fa == fs:
        co = -co
    cxp, cyp = co * rx * y1p / ry, -co * ry * x1p / rx
    cx, cy = cp * cxp - sp * cyp + (x1 + x2) / 2, sp * cxp + cp * cyp + (y1 + y2) / 2
    ang = lambda ux, uy, vx, vy: math.atan2(ux * vy - uy * vx, ux * vx + uy * vy)
    t1 = ang(1, 0, (x1p - cxp) / rx, (y1p - cyp) / ry)
    dt = ang((x1p - cxp) / rx, (y1p - cyp) / ry, (-x1p - cxp) / rx, (-y1p - cyp) / ry)
    if not fs and dt > 0:
        dt -= 2 * math.pi
    elif fs and dt < 0:
        dt += 2 * math.pi
    n = max(1, math.ceil(abs(dt) / (math.pi / 2)))
    d = dt / n
    k = 4 / 3 * math.tan(d / 4)
    pt = lambda t: (cx + rx * math.cos(t) * cp - ry * math.sin(t) * sp, cy + rx * math.cos(t) * sp + ry * math.sin(t) * cp)
    dv = lambda t: (-rx * math.sin(t) * cp - ry * math.cos(t) * sp, -rx * math.sin(t) * sp + ry * math.cos(t) * cp)
    out = []
    for i in range(n):
        a, b = t1 + i * d, t1 + (i + 1) * d
        (ax, ay), (bx, by), (dax, day), (dbx, dby) = pt(a), pt(b), dv(a), dv(b)
        out.append((ax + k * dax, ay + k * day, bx - k * dbx, by - k * dby, bx, by))
    return out


def _path_cmds(d):
    toks = re.findall(r"[MmLlHhVvCcAaZz]|-?(?:\d+\.?\d*|\.\d+)(?:e-?\d+)?", d)
    i, cmd, x, y, sx, sy, out = 0, None, 0.0, 0.0, 0.0, 0.0, []
    num = lambda: float(toks[i])
    while i < len(toks):
        if re.match(r"[A-Za-z]", toks[i]):
            cmd = toks[i]; i += 1
            if cmd in "Zz":
                out.append(("Z",)); x, y = sx, sy
                continue
        rel = cmd.islower(); c = cmd.upper()
        if c == "M":
            nx, ny = float(toks[i]), float(toks[i + 1]); i += 2
            x, y = (x + nx, y + ny) if rel else (nx, ny); sx, sy = x, y
            out.append(("M", x, y)); cmd = "l" if rel else "L"
        elif c == "L":
            nx, ny = float(toks[i]), float(toks[i + 1]); i += 2
            x, y = (x + nx, y + ny) if rel else (nx, ny); out.append(("L", x, y))
        elif c == "H":
            v = float(toks[i]); i += 1; x = x + v if rel else v; out.append(("L", x, y))
        elif c == "V":
            v = float(toks[i]); i += 1; y = y + v if rel else v; out.append(("L", x, y))
        elif c == "C":
            v = [float(t) for t in toks[i:i + 6]]; i += 6
            if rel:
                v = [v[j] + (x if j % 2 == 0 else y) for j in range(6)]
            out.append(("C", *v)); x, y = v[4], v[5]
        elif c == "A":
            rx, ry, phi, fa, fs, nx, ny = [float(t) for t in toks[i:i + 7]]; i += 7
            if rel:
                nx, ny = x + nx, y + ny
            for seg in _arc_to_cubic(x, y, rx, ry, phi, int(fa), int(fs), nx, ny):
                out.append(("C", *seg))
            x, y = nx, ny
    return out


def _ellipse(cx, cy, rx, ry):
    return _path_cmds(f"M{cx - rx} {cy}A{rx} {ry} 0 1 0 {cx + rx} {cy}A{rx} {ry} 0 1 0 {cx - rx} {cy}Z")


def _svg_cmds(svg):
    out = []
    for tag, attrs in re.findall(r"<(\w+)([^>]*)/>", svg):
        a = {k: float(v) if re.fullmatch(r"-?[\d.]+", v) else v for k, v in re.findall(r'([\w-]+)="([^"]*)"', attrs)}
        if tag == "path":
            out += _path_cmds(a["d"])
        elif tag == "circle":
            out += _ellipse(a["cx"], a["cy"], a["r"], a["r"])
        elif tag == "ellipse":
            out += _ellipse(a["cx"], a["cy"], a["rx"], a["ry"])
        elif tag == "line":
            out += [("M", a["x1"], a["y1"]), ("L", a["x2"], a["y2"])]
        elif tag in ("polyline", "polygon"):
            p = [float(v) for v in re.findall(r"-?[\d.]+", a["points"])]
            out += [("M", p[0], p[1])] + [("L", p[j], p[j + 1]) for j in range(2, len(p), 2)] + ([("Z",)] if tag == "polygon" else [])
        elif tag == "rect":
            x, y, w, h = a.get("x", 0), a.get("y", 0), a["width"], a["height"]
            r = min(a.get("rx", a.get("ry", 0)), w / 2, h / 2)
            out += _path_cmds(f"M{x + r} {y}H{x + w - r}A{r} {r} 0 0 1 {x + w} {y + r}V{y + h - r}A{r} {r} 0 0 1 {x + w - r} {y + h}"
                              f"H{x + r}A{r} {r} 0 0 1 {x} {y + h - r}V{y + r}A{r} {r} 0 0 1 {x + r} {y}Z")
    return out


def icon(shapes, name, x, y, on_dark=False):
    """지름 1.48cm 원 + 선 그림(2pt). 밝은 바탕: 남색 원/흰 선, on_dark=True: 흰 원/남색 선."""
    d, size = 533400, 289560
    circle, stroke = ("white", "primary") if on_dark else ("primary", "white")
    g = group(shapes, f"Icon {name}")
    rect(g.shapes, x, y, d, d, fill=circle, kind=MSO_SHAPE.OVAL)
    s = g.shapes.add_shape(MSO_SHAPE.RECTANGLE, Emu(int(x + (d - size) / 2)), Emu(int(y + (d - size) / 2)), Emu(size), Emu(size))
    cg = etree.Element(qn("a:custGeom"))
    for t in ("a:avLst", "a:gdLst", "a:ahLst", "a:cxnLst"):
        etree.SubElement(cg, qn(t))
    r = etree.SubElement(cg, qn("a:rect")); [r.set(k, v) for k, v in (("l", "0"), ("t", "0"), ("r", "r"), ("b", "b"))]
    path = etree.SubElement(etree.SubElement(cg, qn("a:pathLst")), qn("a:path"))
    path.set("w", "2400"); path.set("h", "2400"); path.set("fill", "none")

    def pt(parent, px, py):
        e = etree.SubElement(parent, qn("a:pt")); e.set("x", str(round(px * 100))); e.set("y", str(round(py * 100)))
    for c in _svg_cmds(ICONS[name]):
        if c[0] == "M":
            pt(etree.SubElement(path, qn("a:moveTo")), c[1], c[2])
        elif c[0] == "L":
            pt(etree.SubElement(path, qn("a:lnTo")), c[1], c[2])
        elif c[0] == "C":
            e = etree.SubElement(path, qn("a:cubicBezTo")); pt(e, c[1], c[2]); pt(e, c[3], c[4]); pt(e, c[5], c[6])
        else:
            etree.SubElement(path, qn("a:close"))
    prst = s._element.spPr.find(qn("a:prstGeom")); prst.addprevious(cg); s._element.spPr.remove(prst)
    s.fill.background(); s.line.color.rgb = rgb(stroke); s.line.width = Pt(2)
    ln = s.line._get_or_add_ln(); ln.set("cap", "rnd"); etree.SubElement(ln, qn("a:round"))
    _clean(s)
    return g
# 아이콘: Lucide 0.460.0 (https://lucide.dev) — ISC License
# Copyright (c) for portions of Lucide are held by Cole Bemis 2013-2022 as part of Feather (MIT).
# All other copyright (c) for Lucide are held by Lucide Contributors 2022.
# Permission to use, copy, modify, and/or distribute this software for any purpose with or without fee
# is hereby granted, provided that the above copyright notice and this permission notice appear in all copies.
# THE SOFTWARE IS PROVIDED "AS IS" AND THE AUTHOR DISCLAIMS ALL WARRANTIES.
ICONS = {
    "arrow-down-to-line": '<path d="M12 17V3"/> <path d="m6 11 6 6 6-6"/> <path d="M19 21H5"/>',
    "arrow-up-from-line": '<path d="m18 9-6-6-6 6"/> <path d="M12 3v14"/> <path d="M5 21h14"/>',
    "boxes": '<path d="M2.97 12.92A2 2 0 0 0 2 14.63v3.24a2 2 0 0 0 .97 1.71l3 1.8a2 2 0 0 0 2.06 0L12 19v-5.5l-5-3-4.03 2.42Z"/> <path d="m7 16.5-4.74-2.85"/> <path d="m7 16.5 5-3"/> <path d="M7 16.5v5.17"/> <path d="M12 13.5V19l3.97 2.38a2 2 0 0 0 2.06 0l3-1.8a2 2 0 0 0 .97-1.71v-3.24a2 2 0 0 0-.97-1.71L17 10.5l-5 3Z"/> <path d="m17 16.5-5-3"/> <path d="m17 16.5 4.74-2.85"/> <path d="M17 16.5v5.17"/> <path d="M7.97 4.42A2 2 0 0 0 7 6.13v4.37l5 3 5-3V6.13a2 2 0 0 0-.97-1.71l-3-1.8a2 2 0 0 0-2.06 0l-3 1.8Z"/> <path d="M12 8 7.26 5.15"/> <path d="m12 8 4.74-2.85"/> <path d="M12 13.5V8"/>',
    "building-2": '<path d="M6 22V4a2 2 0 0 1 2-2h8a2 2 0 0 1 2 2v18Z"/> <path d="M6 12H4a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2"/> <path d="M18 9h2a2 2 0 0 1 2 2v9a2 2 0 0 1-2 2h-2"/> <path d="M10 6h4"/> <path d="M10 10h4"/> <path d="M10 14h4"/> <path d="M10 18h4"/>',
    "calendar": '<path d="M8 2v4"/> <path d="M16 2v4"/> <rect width="18" height="18" x="3" y="4" rx="2"/> <path d="M3 10h18"/>',
    "chart-line": '<path d="M3 3v16a2 2 0 0 0 2 2h16"/> <path d="m19 9-5 5-4-4-3 3"/>',
    "clipboard-check": '<rect width="8" height="4" x="8" y="2" rx="1" ry="1"/> <path d="M16 4h2a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h2"/> <path d="m9 14 2 2 4-4"/>',
    "combine": '<path d="M10 18H5a3 3 0 0 1-3-3v-1"/> <path d="M14 2a2 2 0 0 1 2 2v4a2 2 0 0 1-2 2"/> <path d="M20 2a2 2 0 0 1 2 2v4a2 2 0 0 1-2 2"/> <path d="m7 21 3-3-3-3"/> <rect x="14" y="14" width="8" height="8" rx="2"/> <rect x="2" y="2" width="8" height="8" rx="2"/>',
    "cpu": '<rect width="16" height="16" x="4" y="4" rx="2"/> <rect width="6" height="6" x="9" y="9" rx="1"/> <path d="M15 2v2"/> <path d="M15 20v2"/> <path d="M2 15h2"/> <path d="M2 9h2"/> <path d="M20 15h2"/> <path d="M20 9h2"/> <path d="M9 2v2"/> <path d="M9 20v2"/>',
    "database": '<ellipse cx="12" cy="5" rx="9" ry="3"/> <path d="M3 5V19A9 3 0 0 0 21 19V5"/> <path d="M3 12A9 3 0 0 0 21 12"/>',
    "file-text": '<path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"/> <path d="M14 2v4a2 2 0 0 0 2 2h4"/> <path d="M10 9H8"/> <path d="M16 13H8"/> <path d="M16 17H8"/>',
    "flame": '<path d="M8.5 14.5A2.5 2.5 0 0 0 11 12c0-1.38-.5-2-1-3-1.072-2.143-.224-4.054 2-6 .5 2.5 2 4.9 4 6.5 2 1.6 3 3.5 3 5.5a7 7 0 1 1-14 0c0-1.153.433-2.294 1-3a2.5 2.5 0 0 0 2.5 2.5z"/>',
    "gavel": '<path d="m14.5 12.5-8 8a2.119 2.119 0 1 1-3-3l8-8"/> <path d="m16 16 6-6"/> <path d="m8 8 6-6"/> <path d="m9 7 8 8"/> <path d="m21 11-8-8"/>',
    "handshake": '<path d="m11 17 2 2a1 1 0 1 0 3-3"/> <path d="m14 14 2.5 2.5a1 1 0 1 0 3-3l-3.88-3.88a3 3 0 0 0-4.24 0l-.88.88a1 1 0 1 1-3-3l2.81-2.81a5.79 5.79 0 0 1 7.06-.87l.47.28a2 2 0 0 0 1.42.25L21 4"/> <path d="m21 3 1 11h-2"/> <path d="M3 3 2 14l6.5 6.5a1 1 0 1 0 3-3"/> <path d="M3 4h8"/>',
    "layers": '<path d="m12.83 2.18a2 2 0 0 0-1.66 0L2.6 6.08a1 1 0 0 0 0 1.83l8.58 3.91a2 2 0 0 0 1.66 0l8.58-3.9a1 1 0 0 0 0-1.83Z"/> <path d="m22 17.65-9.17 4.16a2 2 0 0 1-1.66 0L2 17.65"/> <path d="m22 12.65-9.17 4.16a2 2 0 0 1-1.66 0L2 12.65"/>',
    "package": '<path d="M11 21.73a2 2 0 0 0 2 0l7-4A2 2 0 0 0 21 16V8a2 2 0 0 0-1-1.73l-7-4a2 2 0 0 0-2 0l-7 4A2 2 0 0 0 3 8v8a2 2 0 0 0 1 1.73z"/> <path d="M12 22V12"/> <path d="m3.3 7 7.703 4.734a2 2 0 0 0 1.994 0L20.7 7"/> <path d="m7.5 4.27 9 5.15"/>',
    "refresh-cw": '<path d="M3 12a9 9 0 0 1 9-9 9.75 9.75 0 0 1 6.74 2.74L21 8"/> <path d="M21 3v5h-5"/> <path d="M21 12a9 9 0 0 1-9 9 9.75 9.75 0 0 1-6.74-2.74L3 16"/> <path d="M8 16H3v5"/>',
    "route": '<circle cx="6" cy="19" r="3"/> <path d="M9 19h8.5a3.5 3.5 0 0 0 0-7h-11a3.5 3.5 0 0 1 0-7H15"/> <circle cx="18" cy="5" r="3"/>',
    "scan-barcode": '<path d="M3 7V5a2 2 0 0 1 2-2h2"/> <path d="M17 3h2a2 2 0 0 1 2 2v2"/> <path d="M21 17v2a2 2 0 0 1-2 2h-2"/> <path d="M7 21H5a2 2 0 0 1-2-2v-2"/> <path d="M8 7v10"/> <path d="M12 7v10"/> <path d="M17 7v10"/>',
    "search": '<circle cx="11" cy="11" r="8"/> <path d="m21 21-4.3-4.3"/>',
    "settings": '<path d="M12.22 2h-.44a2 2 0 0 0-2 2v.18a2 2 0 0 1-1 1.73l-.43.25a2 2 0 0 1-2 0l-.15-.08a2 2 0 0 0-2.73.73l-.22.38a2 2 0 0 0 .73 2.73l.15.1a2 2 0 0 1 1 1.72v.51a2 2 0 0 1-1 1.74l-.15.09a2 2 0 0 0-.73 2.73l.22.38a2 2 0 0 0 2.73.73l.15-.08a2 2 0 0 1 2 0l.43.25a2 2 0 0 1 1 1.73V20a2 2 0 0 0 2 2h.44a2 2 0 0 0 2-2v-.18a2 2 0 0 1 1-1.73l.43-.25a2 2 0 0 1 2 0l.15.08a2 2 0 0 0 2.73-.73l.22-.39a2 2 0 0 0-.73-2.73l-.15-.08a2 2 0 0 1-1-1.74v-.5a2 2 0 0 1 1-1.74l.15-.09a2 2 0 0 0 .73-2.73l-.22-.38a2 2 0 0 0-2.73-.73l-.15.08a2 2 0 0 1-2 0l-.43-.25a2 2 0 0 1-1-1.73V4a2 2 0 0 0-2-2z"/> <circle cx="12" cy="12" r="3"/>',
    "shield-check": '<path d="M20 13c0 5-3.5 7.5-7.66 8.95a1 1 0 0 1-.67-.01C7.5 20.5 4 18 4 13V6a1 1 0 0 1 1-1c2 0 4.5-1.2 6.24-2.72a1.17 1.17 0 0 1 1.52 0C14.51 3.81 17 5 19 5a1 1 0 0 1 1 1z"/> <path d="m9 12 2 2 4-4"/>',
    "split": '<path d="M16 3h5v5"/> <path d="M8 3H3v5"/> <path d="M12 22v-8.3a4 4 0 0 0-1.172-2.872L3 3"/> <path d="m15 9 6-6"/>',
    "target": '<circle cx="12" cy="12" r="10"/> <circle cx="12" cy="12" r="6"/> <circle cx="12" cy="12" r="2"/>',
    "truck": '<path d="M14 18V6a2 2 0 0 0-2-2H4a2 2 0 0 0-2 2v11a1 1 0 0 0 1 1h2"/> <path d="M15 18H9"/> <path d="M19 18h2a1 1 0 0 0 1-1v-3.65a1 1 0 0 0-.22-.624l-3.48-4.35A1 1 0 0 0 17.52 8H14"/> <circle cx="17" cy="18" r="2"/> <circle cx="7" cy="18" r="2"/>',
    "users": '<path d="M16 21v-2a4 4 0 0 0-4-4H6a4 4 0 0 0-4 4v2"/> <circle cx="9" cy="7" r="4"/> <path d="M22 21v-2a4 4 0 0 0-3-3.87"/> <path d="M16 3.13a4 4 0 0 1 0 7.75"/>',
    "wallet": '<path d="M19 7V4a1 1 0 0 0-1-1H5a2 2 0 0 0 0 4h15a1 1 0 0 1 1 1v4h-3a2 2 0 0 0 0 4h3a1 1 0 0 0 1-1v-2a1 1 0 0 0-1-1"/> <path d="M3 5v14a2 2 0 0 0 2 2h15a1 1 0 0 0 1-1v-4"/>',
    "warehouse": '<path d="M22 8.35V20a2 2 0 0 1-2 2H4a2 2 0 0 1-2-2V8.35A2 2 0 0 1 3.26 6.5l8-3.2a2 2 0 0 1 1.48 0l8 3.2A2 2 0 0 1 22 8.35Z"/> <path d="M6 18h12"/> <path d="M6 14h12"/> <rect width="12" height="12" x="6" y="10"/>',
}
```