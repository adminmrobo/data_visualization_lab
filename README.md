**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 데이터 시각화 연구실

## 언어

이 시리즈는 한국어 원본과 외국어판 6개로 볼 수 있다.

- 고르는 방법: 화면 최상단 메뉴의 🌐 언어 선택 상자나 오른쪽 아래 🌐 배너에서 고른다. 고른 언어는 브라우저에 기억된다.
- 자동 전환: 한국어 페이지에 처음 들어오면, 브라우저 언어가 지원 언어일 때 그 언어판으로 옮겨 간다. 번역판 주소로 들어오면 그대로 연다.
- 주소 끝에 `?lang=en`처럼 붙이면 그 언어로 바로 연다.
- 언어판 파일은 `이름.언어코드.html` 꼴이다.

<!-- i18n:langtable -->
| 언어 | 파일 이름 | 바로 보기 |
|---|---|---|
| 한국어 | `index.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [바로 보기](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1편 · 시각화 차트 도감

데이터 분석에서 자주 만나는 차트 32장을 6교시로 나눠 배우는 연구실 수업입니다. 그림 모양을 외우기보다, 그림마다 **어떤 질문에 답하는지**와 **어떻게 잘못 읽기 쉬운지**를 먼저 봅니다.

- 페이지: `index.html` (한 파일로 열립니다. 3D 지도만 three.js r128을 CDN에서 불러옵니다)
- 자매편: [확률분포 딕셔너리](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 교시 | 답하는 질문 | 차트 |
|---|---|---|
| 1 분포 보기 | 값들이 어떻게 퍼져 있나? | 히스토그램·밀도곡선, 상자그림·바이올린, 누적분포(ECDF), QQ 플롯, KS 플롯 |
| 2 관계 보기 | 두 변수가 함께 움직이나? | 산점도, 산점도 행렬, 상관 히트맵, 교차분석표·모자이크, 잔차 플롯 |
| 3 모델 평가 | 모델이 맞혔나, 어떻게 틀렸나? | 혼동행렬, 1종·2종 오류 그림, ROC, 정밀도-재현율, 보정 곡선, 리프트·이득 |
| 4 진단과 해석 | 잘 배웠나, 왜 그렇게 판단했나? | 편향-분산, 학습 곡선, 손실 곡선, 지니·엔트로피, 특성 중요도, SHAP, PDP·ICE |
| 5 줄이기·묶기 | 차원을 줄일 수 있나, 무리로 묶을 수 있나? | 스크리·누적 설명분산, PCA 바이플롯, t-SNE·UMAP, 엘보, 실루엣, 덴드로그램 |
| 6 시계열 | 시간에 따라 어떻게 변하나? | 선 그래프·이동평균, 시계열 분해, ACF·PACF |

### 페이지 구성
**첫 화면: 차트 32장 한눈에 보기** — 교시별로 32장을 먼저 그림으로 펼치고(질문 · 읽는 법 · 흔한 오독 · 회사에서 · 꼬리표), 이어서 「한눈에 고르기」 표(하고 싶은 일 → 먼저 볼 차트)

그다음 연구실 수업: 표지 → 오늘의 교실 → **3D 관계 지도**(가로 분석 단계 · 높이 데이터 종류 · 앞뒤 교시, 선 = 함께 보는 짝 32쌍) → 큰 그림 → 1~6교시 → 대결(정확도 99% 사기 탐지 모델) · AI 판단 코너 → 쪽지시험 → 참고 문헌 → 수업을 마치며 → 지식 색인(#kg) · 꾸러미(#export)

교시마다: 박사의 현장 질문 → 「왜 이 그림들을 쓰나」 + 「하루가 대신 묻는 수식」(숫자로 한 번 해 보기) → 일상·회사 → 단계 대화 → 실험 패널 → 한계 → 접은 파이썬 코드 → 차트 카드(질문 · 읽는 법 · 흔한 오독 · 짝 · 파이썬 · 생성 AI 프롬프트) → 확인 퀴즈 → 하루의 세 줄 정리

### 등장인물 (이번 특집의 역할)
- 선생님: 박사
- 조교: 주판봇(계산·코드, 성급한 확신), 초파리(눈·감각, 짝 그림 안내, 의심)
- 수강생: 하루(수식 질문·세 줄 정리), 시아, 모아, X1·X2·X3(흔한 오독 담당)

## 다시 만들기

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`(카드·대사·교시 내용) + `app.js`(차트 그리기·실험·3D 지도) + `page.src.html` + `sprites.js`(캐릭터 팩 30장)로 `index.html` 조립
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` 생성 (노드 90 · 관계 206 · 문헌 7)
3. `build/tools/retrofit.py`로 지식 색인·꾸러미를 붙이고 `check.py`로 점검 → `kg/check_report.md` (오류 0, 경고 1: 라이선스 공란)
4. 숫자 예시 검산: `python3 build/check_numbers.py`

모든 실험 데이터는 정해진 난수(시드 고정)로 만든 교육용 예시입니다.

## 그림

Genspark로 만든 16비트 RPG 픽셀아트 14장(요청문: `docs/genspark/`)을 반영했습니다.

- `images/cover_main.webp` — 표지 (대체 표지 `cover_alt_book`·`cover_alt_map`은 보관만)
- `images/scene_*.webp` — 오늘의 교실, 3D 지도, 1~6교시, 대결, 쪽지시험, 마무리 (11장, 모두 지연 로딩)
- `thumbs/cover.webp`(1200×678, 공유 미리보기) · `thumbs/cover_480.webp`(목차 썸네일)

생성 그림에 일정한 픽셀 격자가 없어(1~8배 격자 모두 오차가 큼) 정수배 확대 대신 원래 크기 그대로 WebP(품질 88)로 저장하고, 화면에서는 부드럽게 표시합니다.

## 저작권

차트 종류는 데이터 과학의 공용 지식이며, 이 페이지의 구성·설명·그림·코드는 저자의 독자 저작입니다. 캐릭터 이름·설정·그림은 저작권자 안상선의 허락 없이 사용할 수 없습니다.

글 · 안상선 ((주)M-Robo 대표) · [저자 소개](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

**[한국어](#ko) · [English](#en) · [中文](#zh) · [日本語](#ja) · [Oʻzbekcha](#uz) · [Русский](#ru) · [Tiếng Việt](#vi)**

---

<a id="ko"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="en"></a>

# Data Visualization Lab

## Language

This series is available in the Korean original and 6 translated editions.

- How to choose: pick from the 🌐 language selector in the top menu or the 🌐 banner at the bottom right. Your choice is remembered by the browser.
- Auto switch: on your first visit to the Korean page, if your browser language is a supported one, it switches to that language edition. If you enter through a translated URL, it opens as is.
- Append `?lang=en` (or similar) to the URL to open directly in that language.
- Language edition files follow the pattern `name.languagecode.html`.

<!-- i18n:langtable -->
| Language | File name | Open |
|---|---|---|
| 한국어 | `index.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Open](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Part 1 · Visualization Chart Guide

This lab course teaches the 32 charts you meet most often in data analysis across six sessions. Rather than memorizing chart shapes, it first looks at **what question each chart answers** and **how it is easily misread**.

- Page: `index.html` (opens as a single file. Only the 3D map loads three.js r128 from a CDN)
- Companion volume: [Probability Distribution Dictionary](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Session | Question answered | Charts |
|---|---|---|
| 1 Viewing distributions | How are the values spread out? | Histogram·density curve, box plot·violin plot, cumulative distribution (ECDF), QQ plot, KS plot |
| 2 Viewing relationships | Do two variables move together? | Scatter plot, scatter matrix, correlation heatmap, cross-tab·mosaic plot, residual plot |
| 3 Evaluating models | Did the model get it right, and how did it go wrong? | Confusion matrix, Type I/II error diagram, ROC, precision-recall, calibration curve, lift·gain |
| 4 Diagnosis and interpretation | Did it learn well, and why did it decide that way? | Bias-variance, learning curve, loss curve, Gini·entropy, feature importance, SHAP, PDP·ICE |
| 5 Reducing and grouping | Can the dimensions be reduced, and can the data be grouped into clusters? | Scree·cumulative explained variance, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Time series | How does it change over time? | Line graph·moving average, time series decomposition, ACF·PACF |

### Page layout
**First screen: 32 charts at a glance** — first the 32 charts are laid out by session (question · how to read · common misreading · at work · tag), followed by the "choose at a glance" table (what you want to do → which chart to look at first)

Then the lab course: cover → today's classroom → **3D relationship map** (horizontal axis = analysis stage · height = data type · front and back = session, lines = 32 pairs that are viewed together) → big picture → sessions 1–6 → showdown (99%-accuracy fraud detection model) · AI judgment corner → pop quiz → references → closing remarks → knowledge index (#kg) · bundle (#export)

Each session: Doctor's field question → "why these charts are used" + "the formula Haru asks about" (try it once with numbers) → everyday life·work → step-by-step dialogue → experiment panel → limits → collapsed Python code → chart card (question · how to read · common misreading · pair · Python · generative AI prompt) → check quiz → Haru's three-line summary

### Cast (roles in this special)
- Teacher: the Doctor
- Teaching assistants: AbaBot (calculation and code, overconfident), Fruit Fly (eyes and intuition, guides paired charts, skeptical)
- Students: Haru (formula questions, three-line summary), Sia, Moa, X1·X2·X3 (in charge of common misreadings)

## Rebuilding

```sh
sh build/build.sh
```

1. `build/gen.js` — assembles `index.html` from `content.js` (cards·dialogue·session content) + `app.js` (chart drawing·experiments·3D map) + `page.src.html` + `sprites.js` (30-sprite character pack)
2. `build/kg_build.py` — generates `kg/kg.json`·`refs.json`·`meta.json` (90 nodes · 206 relations · 7 references)
3. Attach the knowledge index and bundle with `build/tools/retrofit.py`, then check with `check.py` → `kg/check_report.md` (0 errors, 1 warning: license left blank)
4. Numeric example check: `python3 build/check_numbers.py`

All experiment data is educational sample data generated from fixed random seeds (seed fixed).

## Figure

Reflects 14 16-bit RPG pixel-art images made with Genspark (request text: `docs/genspark/`).

- `images/cover_main.webp` — cover (alternate covers `cover_alt_book`·`cover_alt_map` are kept in reserve only)
- `images/scene_*.webp` — today's classroom, 3D map, sessions 1–6, showdown, pop quiz, closing (11 images, all lazy-loaded)
- `thumbs/cover.webp` (1200×678, share preview) · `thumbs/cover_480.webp` (table-of-contents thumbnail)

The generated images have no consistent pixel grid (the error is large for every 1–8× grid), so instead of integer scaling they are saved at their original size as WebP (quality 88) and displayed smoothly on screen.

## Copyright

The chart types are common knowledge in data science, but the structure, explanations, illustrations, and code of this page are the author's original work. The character names, settings, and illustrations may not be used without permission from the copyright holder, Ahn Sangsun.

Written by Ahn Sangsun (CEO, M-Robo Inc.) · [About the author](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="zh"></a>

# 数据可视化实验室

## 语言

本系列可以用韩语原版和 6 种外语版阅读。

- 选择方法：在页面最上方菜单的 🌐 语言选择框或右下角 🌐 横幅中选择。所选语言会记存在浏览器中。
- 自动切换：首次进入韩语页面时，若浏览器语言是受支持的语言，就会切换到该语言版本。通过译文版地址进入时则保持原样打开。
- 在网址末尾加上 `?lang=en` 这样的参数，即可直接以该语言打开。
- 语言版文件名为 `名称.语言代码.html`。

<!-- i18n:langtable -->
| 语言 | 文件名 | 直接查看 |
|---|---|---|
| 한국어 | `index.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [直接查看](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第 1 篇 · 可视化图表图鉴

这是研究室的一门课，分 6 节学习数据分析中常见的 32 张图表。与其背图形的样子，不如先看每张图**回答什么问题**，以及**怎样容易读错**。

- 页面：`index.html`（单文件打开。仅 3D 地图会从 CDN 加载 three.js r128）
- 姊妹篇：[概率分布词典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 节次 | 回答的问题 | 图表 |
|---|---|---|
| 1 看分布 | 数值是如何分散的？ | 直方图·密度曲线、箱线图·小提琴图、累积分布（ECDF）、QQ 图、KS 图 |
| 2 看关系 | 两个变量是否一起变动？ | 散点图、散点图矩阵、相关热力图、交叉表·马赛克图、残差图 |
| 3 评估模型 | 模型猜对了吗，错在哪里？ | 混淆矩阵、第一类·第二类错误示意图、ROC、精确率-召回率、校准曲线、提升·增益图 |
| 4 诊断与解释 | 学得怎么样？为什么做出这样的判断？ | 偏差-方差、学习曲线、损失曲线、基尼·熵、特征重要性、SHAP、PDP·ICE |
| 5 降维·聚类 | 能否降维，能否聚成群？ | 碎石图·累计解释方差、PCA 双标图、t-SNE·UMAP、肘部法、轮廓系数、树状图 |
| 6 时间序列 | 随时间如何变化？ | 折线图·移动平均、时间序列分解、ACF·PACF |

### 页面构成
**首屏：一眼看完 32 张图表** — 按节次先以图的形式展开 32 张（问题 · 读法 · 常见误读 · 在公司里 · 标签），然后是「一眼选图」表（想做的事 → 先看哪张图）

接着是研究室课程：封面 → 今日教室 → **3D 关系地图**（横轴分析步骤 · 高度数据种类 · 前后节次，线 = 一起看的 32 对配对）→ 大图景 → 第 1~6 节 → 对决（准确率 99% 的欺诈检测模型）· AI 判断角 → 小测验 → 参考文献 → 课程结束语 → 知识索引(#kg) · 资料包(#export)

每一节：博士的现场提问 → 「为什么要看这些图」+「Haru 替你问的公式」（用数字算一遍）→ 日常·公司 → 分步对话 → 实验面板 → 局限 → 折叠的 Python 代码 → 图表卡片（问题 · 读法 · 常见误读 · 配对 · Python · 生成式 AI 提示词）→ 确认测验 → Haru 的三行总结

### 登场人物（本期特辑中的角色）
- 老师：博士
- 助教：算盘宝（计算·代码，急于下结论）、果蝇（眼睛·感觉，配对图讲解，爱质疑）
- 学员：Haru（公式提问·三行总结）、西娅、茉雅、X1·X2·X3（负责常见误读）

## 重新生成

```sh
sh build/build.sh
```

1. `build/gen.js` — 由 `content.js`（卡片·台词·节次内容）+ `app.js`（图表绘制·实验·3D 地图）+ `page.src.html` + `sprites.js`（角色素材包 30 张）组装成 `index.html`
2. `build/kg_build.py` — 生成 `kg/kg.json`·`refs.json`·`meta.json`（节点 90 · 关系 206 · 文献 7）
3. 用 `build/tools/retrofit.py` 附加知识索引与资料包，再用 `check.py` 检查 → `kg/check_report.md`（错误 0，警告 1：许可证留空）
4. 数字示例验算：`python3 build/check_numbers.py`

所有实验数据都是用固定随机数（固定种子）生成的教学示例。

## 图

已采用用 Genspark 制作的 16 位 RPG 像素画 14 张（请求文：`docs/genspark/`）。

- `images/cover_main.webp` — 封面（备用封面 `cover_alt_book`·`cover_alt_map` 仅作保存）
- `images/scene_*.webp` — 今日教室、3D 地图、第 1~6 节、对决、小测验、结束语（共 11 张，均为延迟加载）
- `thumbs/cover.webp`（1200×678，分享预览）· `thumbs/cover_480.webp`（目录缩略图）

生成的图像没有统一的像素网格（1~8 倍网格误差都很大），因此不做整数倍放大，而是保持原尺寸以 WebP（质量 88）保存，屏幕上平滑显示。

## 版权

图表种类属于数据科学的公共知识；本页的结构、说明、图片与代码为作者的原创。角色名称、设定与图片未经版权所有者安上选的许可不得使用。

撰文 · 安上选（M-Robo 公司 CEO）· [作者简介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ja"></a>

# データ可視化研究室

## 言語

このシリーズは韓国語の原本と外国語版6つで読めます。

- 選び方: 画面最上部のメニューにある🌐言語選択ボックス、または右下の🌐バナーから選びます。選んだ言語はブラウザに記憶されます。
- 自動切り替え: 韓国語ページに初めて入ると、ブラウザの言語が対応言語であればその言語版へ移ります。翻訳版のアドレスで入った場合はそのまま開きます。
- アドレスの末尾に `?lang=en` のように付けると、その言語で直接開きます。
- 言語版ファイルは `名前.言語コード.html` の形式です。

<!-- i18n:langtable -->
| 言語 | ファイル名 | 開く |
|---|---|---|
| 한국어 | `index.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [開く](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 第1編 · 可視化チャート図鑑

データ分析でよく出会う32種類のチャートを、6つの時限に分けて学ぶ研究室の授業です。図の形を暗記するより、図ごとに **どんな問いに答えるのか** と **どう誤読しやすいのか** をまず見ていきます。

- ページ: `index.html`（1つのファイルで開きます。3D マップだけは three.js r128 を CDN から読み込みます）
- 姉妹編: [確率分布辞典](https://adminmrobo.github.io/probability_distribution_dictionary/)

| 時限 | 答える問い | チャート |
|---|---|---|
| 1 分布を見る | 値はどのように散らばっているか？ | ヒストグラム・密度曲線、箱ひげ図・バイオリン、累積分布（ECDF）、QQプロット、KSプロット |
| 2 関係を見る | 二つの変数は一緒に動くか？ | 散布図、散布図行列、相関ヒートマップ、クロス集計表・モザイク、残差プロット |
| 3 モデルの評価 | モデルは当てたか、どう外したか？ | 混同行列、第1種・第2種の誤りの図、ROC、適合率-再現率、校正曲線、リフト・ゲイン |
| 4 診断と解釈 | ちゃんと学べたか、なぜその判断をしたのか？ | バイアス-バリアンス、学習曲線、損失曲線、ジニ・エントロピー、特徴量の重要度、SHAP、PDP・ICE |
| 5 減らす・まとめる | 次元を減らせるか、群れにまとめられるか？ | スクリープロット・累積寄与率、PCAバイプロット、t-SNE・UMAP、エルボー、シルエット、デンドログラム |
| 6 時系列 | 時間とともにどう変わるか？ | 折れ線グラフ・移動平均、時系列分解、ACF・PACF |

### ページの構成
**最初の画面: チャート32点を一目で見る** — 時限ごとに32点をまず図で広げ（問い · 読み方 · よくある誤読 · 職場で · タグ）、続けて「ひと目で選ぶ」表（やりたいこと → 最初に見るチャート）

その後の研究室の授業: 表紙 → 今日の教室 → **3D 関係マップ**（横 = 分析の段階、高さ = データの種類、前後 = 時限。線 = 一緒に見る相手の組み合わせ32対）→ 大きな全体像 → 1〜6時限 → 対決（正解率99%の不正検知モデル）· AI判断コーナー → 小テスト → 参考文献 → 授業を終えて → 知識索引（#kg）· 束（#export）

時限ごと: 博士の現場の質問 → 「なぜこの図を使うのか」 +「ハルが代わりに聞く数式」（数字で一度やってみる）→ 日常・職場 → 段階の対話 → 実験パネル → 限界 → 折りたたみの Python コード → チャートカード（問い · 読み方 · よくある誤読 · ペア · Python · 生成AIのプロンプト）→ 確認クイズ → ハルの三行まとめ

### 登場人物（今回の特集での役割）
- 先生: 博士
- 助手: アバボット（計算・コード、せっかちな確信）、ショウジョウバエ（目・感覚、ペアの図の案内、疑い）
- 受講生: ハル（数式の質問・三行まとめ）、シア、モア、X1・X2・X3（よくある誤読の担当）

## 作り直し方

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js`（カード・台詞・時限の内容）+ `app.js`（チャートの描画・実験・3D マップ）+ `page.src.html` + `sprites.js`（キャラクターパック30枚）から `index.html` を組み立てる
2. `build/kg_build.py` — `kg/kg.json`・`refs.json`・`meta.json` を生成（ノード 90 · 関係 206 · 文献 7）
3. `build/tools/retrofit.py` で知識索引・束を付け、`check.py` で点検 → `kg/check_report.md`（エラー0、警告1: ライセンス空欄）
4. 数字の例の検算: `python3 build/check_numbers.py`

すべての実験データは決まった乱数（シード固定）で作った教育用の例です。

## 図

Genspark で作った16ビットRPG風ピクセルアート14枚（依頼文: `docs/genspark/`）を反映しています。

- `images/cover_main.webp` — 表紙（代替表紙 `cover_alt_book`・`cover_alt_map` は保管のみ）
- `images/scene_*.webp` — 今日の教室、3Dマップ、1〜6時限、対決、小テスト、締めくくり（11枚、すべて遅延読み込み）
- `thumbs/cover.webp`（1200×678、共有時のプレビュー）· `thumbs/cover_480.webp`（目次のサムネイル）

生成画像には一定のピクセル格子がないため（1〜8倍のどの格子も誤差が大きい）、整数倍の拡大はせず元のサイズのまま WebP（品質88）で保存し、画面では滑らかに表示しています。

## 著作権

チャートの種類はデータサイエンスの共有知識ですが、このページの構成・説明・図・コードは作者の独自の著作物です。キャラクターの名前・設定・絵は著作権者の安上善（アン・サンソン）の許可なく使用できません。

文 · 安上善（(株)M-Robo 代表） · [著者紹介](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="uz"></a>

# Ma'lumotlarni vizualizatsiya qilish laboratoriyasi

## Til

Bu seriya koreys asl nusxasi va 6 ta chet el tilidagi nashrda koʻrish mumkin.

- Tanlash: sahifaning yuqori menyusidagi 🌐 til tanlovchi yoki oʻng pastdagi 🌐 bannerdan tanlang. Tanlangan til brauzerda eslab qolinadi.
- Avtomatik oʻtish: koreyscha sahifaga birinchi marta kirganda, brauzer tili qoʻllab-quvvatlanadigan boʻlsa, oʻsha tildagi nashrga oʻtiladi. Tarjima manzili bilan kirilsa, shu holicha ochiladi.
- Manzil oxiriga `?lang=en` kabi qoʻshsangiz, oʻsha tilda darhol ochiladi.
- Tildagi fayl nomi `nom.tilkodi.html` shaklida.

<!-- i18n:langtable -->
| Til | Fayl nomi | Ochish |
|---|---|---|
| 한국어 | `index.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Ochish](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## 1-qism · Vizualizatsiya diagrammalari albomi

Ma'lumot tahlilida tez-tez uchraydigan 32 ta diagrammani 6 darsga boʻlib oʻrgatadigan laboratoriya darsi. Rasm shaklini yodlashdan oldin, har bir rasm **qaysi savolga javob berishini** va **qanday notoʻgʻri oʻqilishi osonligini** koʻramiz.

- Sahifa: `index.html` (bitta fayl sifatida ochiladi. Faqat 3D xarita three.js r128 ni CDN dan yuklaydi)
- Hamkor qism: [Ehtimollik taqsimoti lugʻati](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Dars | Javob beradigan savol | Diagrammalar |
|---|---|---|
| 1 Taqsimotni koʻrish | Qiymatlar qanday tarqalgan? | Gistogramma·zichlik egri chizigʻi, qutili diagramma·skripka, toʻplangan taqsimot (ECDF), QQ grafigi, KS grafigi |
| 2 Munosabatni koʻrish | Ikki oʻzgaruvchi birga oʻzgaradimi? | Sochilish diagrammasi, sochilish matritsasi, korrelyatsiya issiqlik xaritasi, kesishma jadvali·mozaika, qoldiqlar grafigi |
| 3 Model bahosi | Model toʻgʻri topdimi, qanday xato qildi? | Chalkashlik matritsasi, 1- va 2-tur xatolar rasmi, ROC, aniqlik-qamrov, kalibrlash egri chizigʻi, lift·kumulyativ foyda |
| 4 Tashxis va izoh | Yaxshi oʻrgandimi, nima uchun shunday hukm qildi? | Siljish-dispersiya, oʻrganish egri chizigʻi, yoʻqotish egri chizigʻi, Gini·entropiya, xususiyat ahamiyati, SHAP, PDP·ICE |
| 5 Qisqartirish·guruhlash | Oʻlchamni kamaytirish mumkinmi, guruhlarga ajratish mumkinmi? | Skri·kumulyativ tushuntirilgan dispersiya, PCA bioplot, t-SNE·UMAP, tirsak, siluet, dendrogramma |
| 6 Vaqt qatorlari | Vaqt oʻtishi bilan qanday oʻzgaradi? | Chiziqli grafik·harakatlanuvchi oʻrtacha, vaqt qatori dekompozitsiyasi, ACF·PACF |

### Sahifa tuzilishi
**Birinchi ekran: 32 ta diagramma bir qarashda** — darslar boʻyicha 32 ta rasm avval rasm koʻrinishida ochiladi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · kompaniyada · yorliq), soʻng «Tez tanlash» jadvali (qilmoqchi boʻlgan ish → avval koʻriladigan diagramma)

Keyin laboratoriya darsi: muqova → bugungi sinf → **3D munosabatlar xaritasi** (gorizontal tahlil bosqichi · balandlik ma'lumot turi · oldingi-orqa dars; chiziq = birga koʻriladigan juftlik, 32 juftlik) → katta rasm → 1–6 dars → bellashuv (aniqligi 99% boʻlgan firibgarlikni aniqlash modeli) · AI hukm burchagi → tezkor test → adabiyotlar → darsni yakunlash → bilimlar indeksi (#kg) · toʻplam (#export)

Har bir darsda: doktorning dala savoli → «Nega aynan bu rasmlar kerak» + «Haru soʻraydigan formula» (raqamlarda bir marta hisoblab koʻring) → kundalik hayot·kompaniya → bosqichma-bosqich suhbat → tajriba paneli → chegaralar → yigʻiladigan Python kodi → diagramma kartasi (savol · qanday oʻqiladi · notoʻgʻri oʻqish · juft · Python · generativ AI so'rovi) → tekshiruv testi → Haruning uch qatorli xulosasi

### Qahramonlar (bu maxsus sonadagi rollar)
- Oʻqituvchi: Doktor
- Yordamchilar: AbaBot (hisob-kitob·kod, shoshqaloq ishonch), Meva pashshasi (koʻz·sezgi, juft rasmlar boʻyicha yoʻl koʻrsatish, shubha)
- Tinglovchilar: Haru (formula savollari·uch qatorli xulosa), Sia, Moa, X1·X2·X3 (notoʻgʻri oʻqish boʻyicha mas'ullar)

## Qayta qurish

```sh
sh build/build.sh
```

1. `build/gen.js` — `content.js` (kartalar·replikalar·dars matni) + `app.js` (diagramma chizish·tajribalar·3D xarita) + `page.src.html` + `sprites.js` (qahramon toʻplami 30 ta rasm) asosida `index.html` yigʻiladi
2. `build/kg_build.py` — `kg/kg.json`·`refs.json`·`meta.json` yaratadi (tugun 90 · bogʻlanish 206 · adabiyot 7)
3. `build/tools/retrofit.py` bilan bilimlar indeksi va toʻplam qoʻshiladi, `check.py` bilan tekshiriladi → `kg/check_report.md` (xato 0, ogohlantirish 1: litsenziya boʻsh)
4. Raqamli misollarni qayta hisoblash: `python3 build/check_numbers.py`

Barcha tajriba ma'lumotlari belgilangan tasodifiy sonlar (urugʻ qotirilgan) bilan yaratilgan oʻquv misollaridir.

## Rasm

Genspark yordamida yaratilgan 16-bit RPG piksel-art 14 ta rasm (soʻrov matni: `docs/genspark/`) aks ettirildi.

- `images/cover_main.webp` — muqova (zaxira muqovalar `cover_alt_book`·`cover_alt_map` faqat saqlangan)
- `images/scene_*.webp` — bugungi sinf, 3D xarita, 1–6 dars, bellashuv, tezkor test, yakun (11 rasm, hammasi kech yuklanadi)
- `thumbs/cover.webp` (1200×678, ulashish oldindan koʻrinishi) · `thumbs/cover_480.webp` (mundarija miniatyurasi)

Yaratilgan rasmlarda doimiy piksel panjara yoʻq (1–8 karrali panjaralarning hammasida xato katta), shuning uchun butun karrali kattalashtirish oʻrniga asl oʻlchamda WebP (sifat 88) sifatida saqlanadi va ekranda silliq koʻrsatiladi.

## Mualliflik huquqi

Diagramma turlari ma'lumotlar fanining umumiy bilimlaridir, bu sahifaning tuzilishi·tavsiflari·rasmlari·kodi esa muallifning mustaqil asaridir. Qahramon nomlari·sozlamalari·rasmlari huquq egasi Ahn Sangsunning ruxsatisiz ishlatilishi mumkin emas.

Muallif · Ahn Sangsun (M-Robo kompaniyasi rahbari) · [Muallif haqida](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="ru"></a>

# Лаборатория визуализации данных

## Язык

Этот курс доступен на корейском оригинале и 6 иностранных языках.

- Как выбрать: в верхнем меню выберите язык в поле 🌐 или в баннере 🌐 в правом нижнем углу. Выбранный язык запоминается в браузере.
- Автоматический переход: при первом открытии корейской страницы, если язык браузера поддерживается, вы будете перенаправлены на версию на этом языке. Если вы открыли адрес переводной версии, она откроется как есть.
- Добавьте `?lang=en` в конец адреса, чтобы сразу открыть нужный язык.
- Файлы языковых версий имеют вид `имя.код_языка.html`.

<!-- i18n:langtable -->
| Язык | Имя файла | Открыть |
|---|---|---|
| 한국어 | `index.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Открыть](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Часть 1 · Атлас графиков для визуализации

Это лабораторный курс из 6 занятий, в котором изучаются 32 графика, часто встречающиеся в анализе данных. Вместо того чтобы просто запоминать внешний вид графиков, сначала смотрим, **на какой вопрос отвечает каждый график** и **как его легко прочитать неправильно**.

- Страница: `index.html` (открывается одним файлом. Только 3D-карта загружает three.js r128 из CDN)
- Парная часть: [Словарь распределений вероятностей](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Занятие | Отвечает на вопрос | Графики |
|---|---|---|
| 1 Смотрим на распределение | Как распределены значения? | Гистограмма·кривая плотности, ящик с усами·скрипичная диаграмма, накопленное распределение (ECDF), QQ-график, график KS |
| 2 Смотрим на связи | Меняются ли две переменные вместе? | Диаграмма рассеяния, матрица диаграмм рассеяния, тепловая карта корреляций, таблица сопряжённости·мозаичный график, график остатков |
| 3 Оцениваем модель | Угадала ли модель, и как она ошиблась? | Матрица ошибок, рисунок ошибок I и II рода, ROC, точность-полнота, калибровочная кривая, подъём·выигрыш |
| 4 Диагностика и интерпретация | Хорошо ли модель обучилась и почему она так решила? | Смещение-дисперсия, кривая обучения, кривая функции потерь, Джини·энтропия, важность признаков, SHAP, PDP·ICE |
| 5 Сжатие и группировка | Можно ли сократить размерность или объединить в группы? | Осыпь·накопленная объяснённая дисперсия, биплот PCA, t-SNE·UMAP, локоть, силуэт, дендрограмма |
| 6 Временные ряды | Как всё меняется со временем? | Линейный график·скользящее среднее, декомпозиция временного ряда, ACF·PACF |

### Структура страницы
**Первый экран: 32 графика одним взглядом** — сначала все 32 графика раскрываются по занятиям (вопрос · как читать · частые ошибки · на работе · ярлык), затем таблица «Как выбрать» (что хочу сделать → какой график смотреть первым)

Далее — лабораторные занятия: обложка → сегодняшняя аудитория → **3D-карта связей** (горизонталь — этапы анализа · высота — тип данных · передняя и задняя стороны — занятия; линии = 32 пары, которые смотрят вместе) → общая картина → занятия 1–6 → поединок (модель обнаружения мошенничества с точностью 99%) · угол суждения ИИ → мини-тест → список литературы → в завершение → указатель знаний (#kg) · пакет (#export)

В каждом занятии: полевой вопрос доктора → «Зачем нужны эти графики» + «Формула, которую Хару спрашивает» (попробуйте один раз на числах) → повседневность·работа → диалог по шагам → экспериментальная панель → ограничения → свёрнутый код Python → карточки графиков (вопрос · как читать · частые ошибки · пара · Python · промпт для генеративного ИИ) → контрольный квиз → три строки Хару в итоге

### Персонажи (роли в этом спецвыпуске)
- Преподаватель: доктор
- Ассистенты: АбаБот (вычисления·код, поспешная уверенность), Дрозофила (глаза·ощущения, направляет по парным графикам, сомневается)
- Студенты: Хару (вопросы о формулах, итоговые три строки), Сия, Моа, X1·X2·X3 (отвечают за частые ошибки)

## Как пересобрать

```sh
sh build/build.sh
```

1. `build/gen.js` — сборка `index.html` из `content.js` (карточки·реплики·содержание занятий) + `app.js` (отрисовка графиков·эксперименты·3D-карта) + `page.src.html` + `sprites.js` (набор персонажей из 30 изображений)
2. `build/kg_build.py` — генерация `kg/kg.json`·`refs.json`·`meta.json` (узлов 90 · связей 206 · литературы 7)
3. `build/tools/retrofit.py` добавляет указатель знаний и пакет, `check.py` выполняет проверку → `kg/check_report.md` (ошибок 0, предупреждение 1: лицензия не указана)
4. Проверка числовых примеров: `python3 build/check_numbers.py`

Все экспериментальные данные — учебные примеры, созданные с фиксированным генератором случайных чисел (фиксированный seed).

## Рисунок

Учтены 14 пиксель-артов в стиле 16-битной RPG, созданных в Genspark (запросы: `docs/genspark/`).

- `images/cover_main.webp` — обложка (запасные обложки `cover_alt_book`·`cover_alt_map` только сохранены)
- `images/scene_*.webp` — сегодняшняя аудитория, 3D-карта, занятия 1–6, поединок, мини-тест, завершение (11 изображений, все с ленивой загрузкой)
- `thumbs/cover.webp` (1200×678, превью для шаринга) · `thumbs/cover_480.webp` (миниатюра в оглавлении)

В сгенерированных изображениях нет ровной пиксельной сетки (ошибка велика для любого кратного увеличения 1–8×), поэтому изображения сохранены в исходном размере в WebP (качество 88) и отображаются на экране с плавным сглаживанием.

## Авторские права

Типы графиков — общее знание в области data science, а структура, пояснения, рисунки и код этой страницы — авторская работа автора. Имена, сеттинг и изображения персонажей не могут использоваться без разрешения правообладателя Ан Сансуна.

Текст · Ан Сансун (генеральный директор M-Robo) · [О авторе](https://adminmrobo.github.io/who_am_i/who_am_i.html)

---

<a id="vi"></a>

# Phòng thí nghiệm trực quan hóa dữ liệu

## Ngôn ngữ

Loạt bài này có thể xem bằng bản gốc tiếng Hàn và 6 bản dịch tiếng nước ngoài.

- Cách chọn: chọn ở hộp 🌐 Ngôn ngữ trên thanh menu đầu trang hoặc ở biểu ngữ 🌐 góc dưới bên phải. Ngôn ngữ đã chọn được ghi nhớ trên trình duyệt.
- Tự động chuyển: khi lần đầu vào trang tiếng Hàn, nếu ngôn ngữ trình duyệt là ngôn ngữ được hỗ trợ, trang sẽ chuyển sang bản ngôn ngữ đó. Nếu vào bằng địa chỉ bản dịch thì mở đúng như vậy.
- Thêm `?lang=en` vào cuối địa chỉ để mở ngay bằng ngôn ngữ đó.
- Tệp bản ngôn ngữ có dạng `tên.mãngônngữ.html`.

<!-- i18n:langtable -->
| Ngôn ngữ | Tên tệp | Xem ngay |
|---|---|---|
| 한국어 | `index.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.html) |
| English | `index.en.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.en.html) |
| 中文 | `index.zh.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.zh.html) |
| 日本語 | `index.ja.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ja.html) |
| Oʻzbekcha | `index.uz.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.uz.html) |
| Русский | `index.ru.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.ru.html) |
| Tiếng Việt | `index.vi.html` | [Xem ngay](https://adminmrobo.github.io/data_visualization_lab/index.vi.html) |
<!-- /i18n:langtable -->

## Phần 1 · Sổ tay biểu đồ trực quan hóa

Đây là bài học của phòng thí nghiệm, chia 32 biểu đồ thường gặp trong phân tích dữ liệu thành 6 buổi. Thay vì học thuộc hình dạng, trước hết hãy xem **biểu đồ đó trả lời câu hỏi gì** và **dễ đọc sai ở đâu**.

- Trang: `index.html` (mở bằng một tệp duy nhất. Chỉ bản đồ 3D tải three.js r128 từ CDN)
- Phần đi kèm: [Từ điển phân phối xác suất](https://adminmrobo.github.io/probability_distribution_dictionary/)

| Buổi | Câu hỏi được trả lời | Biểu đồ |
|---|---|---|
| 1 Xem phân bố | Các giá trị phân tán thế nào? | Histogram·đường mật độ, boxplot·violin, phân phối tích lũy (ECDF), QQ plot, KS plot |
| 2 Xem quan hệ | Hai biến có cùng biến động không? | Scatter plot, ma trận scatter, heatmap tương quan, bảng chéo·mosaic, residual plot |
| 3 Đánh giá mô hình | Mô hình đoán đúng hay sai ở đâu? | Ma trận nhầm lẫn, hình sai số loại 1·2, ROC, precision-recall, đường hiệu chuẩn, lift·gain |
| 4 Chẩn đoán và giải thích | Bạn đã học tốt chưa, và vì sao lại đánh giá như vậy? | Bias-variance, learning curve, đường mất mát, Gini·entropy, độ quan trọng đặc trưng, SHAP, PDP·ICE |
| 5 Giảm chiều·gom nhóm | Có thể rút gọn số chiều hay gom thành các cụm không? | Scree·phương sai tích lũy, PCA biplot, t-SNE·UMAP, elbow, silhouette, dendrogram |
| 6 Chuỗi thời gian | Nó thay đổi thế nào theo thời gian? | Đường thời gian·trung bình trượt, phân rã chuỗi thời gian, ACF·PACF |

### Cấu trúc trang
**Màn hình đầu: xem 32 biểu đồ một lượt** — trải 32 biểu đồ theo từng buổi dưới dạng hình ảnh (câu hỏi · cách đọc · đọc sai thường gặp · ở công ty · nhãn), rồi đến bảng「Chọn nhanh」(việc muốn làm → biểu đồ xem trước)

Tiếp theo là bài học của phòng thí nghiệm: bìa → lớp học hôm nay → **bản đồ quan hệ 3D** (trục ngang = giai đoạn phân tích · chiều cao = loại dữ liệu · trước/sau = buổi học; đường = cặp thường được xem cùng nhau, 32 cặp) → bức tranh lớn → buổi 1~6 → đối đầu (mô hình phát hiện gian lận độ chính xác 99%) · góc phán đoán AI → bài kiểm tra nhanh → tài liệu tham khảo → kết thúc buổi học → chỉ mục tri thức (#kg) · gói (#export)

Mỗi buổi: câu hỏi hiện trường của Tiến sĩ → 「Vì sao dùng những biểu đồ này」 + 「Công thức Haru hỏi」(thử tính một lần bằng số) → đời sống·công ty → hội thoại từng bước → bảng thí nghiệm → giới hạn → mã Python thu gọn → thẻ biểu đồ (câu hỏi · cách đọc · đọc sai · cặp · Python · prompt AI tạo sinh) → quiz xác nhận → tóm tắt ba dòng của Haru

### Nhân vật (vai trò trong số đặc biệt này)
- Giáo viên: Tiến sĩ
- Trợ giảng: AbaBot (tính toán·mã, vội kết luận), Ruồi giấm (mắt·cảm giác, hướng dẫn hình cặp, hoài nghi)
- Học viên: Haru (câu hỏi công thức·tóm tắt ba dòng), Sia, Moa, X1·X2·X3 (phụ trách đọc sai thường gặp)

## Dựng lại

```sh
sh build/build.sh
```

1. `build/gen.js` — lắp `index.html` từ `content.js` (nội dung thẻ·lời thoại·buổi học) + `app.js` (vẽ biểu đồ·thí nghiệm·bản đồ 3D) + `page.src.html` + `sprites.js` (bộ nhân vật 30 ảnh)
2. `build/kg_build.py` — tạo `kg/kg.json`·`refs.json`·`meta.json` (nút 90 · quan hệ 206 · tài liệu 7)
3. Gắn chỉ mục tri thức·gói bằng `build/tools/retrofit.py` rồi kiểm tra bằng `check.py` → `kg/check_report.md` (lỗi 0, cảnh báo 1: giấy phép để trống)
4. Kiểm tra lại ví dụ số: `python3 build/check_numbers.py`

Mọi dữ liệu thí nghiệm là ví dụ dùng cho giảng dạy, được tạo bằng số ngẫu nhiên cố định (có seed).

## Hình

Đã áp dụng 14 pixel art RPG 16-bit do Genspark tạo (yêu cầu: `docs/genspark/`).

- `images/cover_main.webp` — bìa (bìa thay thế `cover_alt_book`·`cover_alt_map` chỉ lưu trữ)
- `images/scene_*.webp` — lớp học hôm nay, bản đồ 3D, buổi 1~6, đối đầu, bài kiểm tra nhanh, kết thúc (11 ảnh, đều tải lười)
- `thumbs/cover.webp`(1200×678, xem trước khi chia sẻ) · `thumbs/cover_480.webp`(ảnh thu nhỏ mục lục)

Ảnh được tạo không có lưới pixel đều (lệch lớn ở mọi lưới 1~8 lần), nên thay vì phóng to đúng bội số, ảnh được lưu WebP (chất lượng 88) ở kích thước gốc và hiển thị mượt trên màn hình.

## Bản quyền

Các loại biểu đồ là tri thức chung của khoa học dữ liệu; cấu trúc, mô tả, hình minh họa và mã của trang này là tác phẩm độc lập của tác giả. Tên, thiết lập và hình vẽ nhân vật không được sử dụng khi chưa có sự cho phép của tác giả An Sangsun.

Biên soạn · Ahn Sangsun (Giám đốc điều hành M-Robo) · [Giới thiệu tác giả](https://adminmrobo.github.io/who_am_i/who_am_i.html)
