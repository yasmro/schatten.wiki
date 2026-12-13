# デザイン言語と基礎 / Design language and Foundations

[[Checklist-Audit|← 概要 / Overview]]

判定の件数 / Verdict counts: ○ 14 · △ 14 · × 7 · 対象外 1 · 該当なし 0（36 項目 / items）

## Design language

### Brand

#### ビジョン / Vision — △ 一部 / Partial

- **日本語**: 存在する理由と価値観を示す。それらがプロダクトの将来をどう導くかも示す。
- **English**: Why you exist, what your values are, and how they’ll help guide the future of your product.
- **調査結果**: `docs/brand-concept.md` §2.1 にテーゼ（陰影は紙と墨の階調）があるが、「なぜ存在するか」の動機は §5 で書かないと決めており、§4 に出どころが未決として残る。
- **Finding**: `docs/brand-concept.md` §2.1 states a thesis (shading is a gradation of paper and ink). However, the motivation for why the system exists was deliberately left out of §5, and its source remains undecided in §4.

#### デザイン原則 / Design principles — △ 一部 / Partial

- **日本語**: 実践の基盤となる考え方。デザインに対する哲学的な姿勢を示し、日々の判断を助ける。
- **English**: The considerations that guide the basis of your practice. They outline how you approach design philosophically and help with everyday decisions.
- **調査結果**: `docs/brand-concept.md` §2.2・§3 に設計思想（二つの言語、可読性を動かさない）、`docs/decisions/ADR-0001`〜`0010` に技術原則があるが、設計原則として一覧化した文書はない。
- **Finding**: Design philosophy appears in `docs/brand-concept.md` §2.2 and §3 (two languages, not moving readability), and technical principles appear in `docs/decisions/ADR-0001` to `0010`. No document lists them as design principles.

#### トーン・オブ・ボイス / Tone of voice — × 不足 / Missing

- **日本語**: 明確なトーン・オブ・ボイスは、ユーザーの体験のあらゆる場面で、どう語りかけるかを定める。ユーザーが目的地にたどり着く助けになる。
- **English**: A clear tone of voice defines how you speak to your audience at every moment of their journey, helping them get wherever they want to go.
- **調査結果**: 利用者向けの声の調子を定める文書は見つからなかった（`.yomiyasu-words/` はリポジトリ内文書の用語検査用）。
- **Finding**: No document defining the tone of voice for end users was found. (`.yomiyasu-words/` is for checking terminology in in-repo documents.)

#### 用語 / Terminology — △ 一部 / Partial

- **日本語**: ユーザー体験の全体で統一すべき標準の用語と言い回しを作る。デザインの工程が速くなり、語り口も統一される。
- **English**: Create the standard terms and phrases that need to be kept the same throughout the user experience, speeding up the design process and unifying your voice.
- **調査結果**: variant 語彙は `docs/decisions/ADR-0006-variant-vocabulary.md` と `.claude/rules/component-api-conventions.md` にあるが、UX 上の用語・フレーズの標準集は見つからなかった。
- **Finding**: Variant vocabulary is defined in `docs/decisions/ADR-0006-variant-vocabulary.md` and `.claude/rules/component-api-conventions.md`. No standard collection of UX terms and phrases was found.

#### ブランドアセット / Brand assets — △ 一部 / Partial

- **日本語**: 一貫したブランドアセットを使うと、プロダクトとマーケティング施策の間でユーザー体験がそろう。アセットには、ロゴ、フォント、アイコン、イラストなどが含まれる。
- **English**: Using a consistent set of brand assets aligns the user experience across your product and marketing campaigns. These assets include your logo, fonts, icons, illustrations, etc.
- **調査結果**: 書体（`src/themes/default/fonts.css`）、アイコン（`src/docs/Iconography.stories.tsx`、lucide-react）、色（`docs/brand-concept.md` §1）はあるが、ロゴ・イラストの資産は見つからなかった。
- **Finding**: Typefaces (`src/themes/default/fonts.css`), icons (`src/docs/Iconography.stories.tsx`, lucide-react), and colors (`docs/brand-concept.md` §1) exist. No logo or illustration assets were found.

### Guidelines

#### アクセシビリティ / Accessibility — ○ 満たす / Met

- **日本語**: アクセシビリティへの取り組み方の指針。色、階層、支援技術をユーザーのためにどう活用するかも示す。
- **English**: Guidelines for how you approach accessibility and how you leverage color, hierarchy, and assistive technologies to help your users.
- **調査結果**: `src/docs/Accessibility.stories.tsx` が WCAG 2.1 AA 目標・フォーカス・コントラスト・キーボードを定め、`docs/quality-definition.md` 観点 2 が axe で検査する。
- **Finding**: `src/docs/Accessibility.stories.tsx` defines the WCAG 2.1 AA target, focus, contrast, and keyboard support, and `docs/quality-definition.md` perspective 2 checks them with axe.

#### ライティングガイドライン / Writing guidelines — × 不足 / Missing

- **日本語**: 一貫した体験には、隙のない文章が欠かせない。ハウススタイルの土台を早く固めると、文法、表記の選択、行動を促す表現がそろう。これがデザインを支える。
- **English**: Every consistent experience needs watertight writing. Laying down the foundations for your house style early keeps everything in line with consistent grammar, style choices, and action-oriented language to help your design.
- **調査結果**: 利用者向け UI 文言の書き方の決まりは見つからなかった。
- **Finding**: No rules for writing user-facing UI text were found.

#### マイクロコピーのガイドライン / Microcopy guidelines — × 不足 / Missing

- **日本語**: デザインシステムのコンポーネント向けの標準的な書き方。プラットフォームの慣習と、文章表現のベストプラクティスをすべて考慮に入れる。
- **English**: The standard way to write for the components in your design system. These take platform conventions and best practices for writing all into consideration.
- **調査結果**: コンポーネント別の文言規約は見つからなかった。Toast の閉じるボタンは `aria-label="Close"` を直書き（`src/components/lv1/Toast/Toast.tsx:172`）。
- **Finding**: No per-component text conventions were found. The Toast close button hardcodes `aria-label="Close"` (`src/components/lv1/Toast/Toast.tsx:172`).

#### 用語 / Terminology — △ 一部 / Partial

- **日本語**: ユーザー体験の全体で統一すべき標準の用語と言い回しを作る。デザインの工程が速くなり、語り口も統一される。
- **English**: Create the standard terms and phrases that need to be kept the same throughout the user experience, speeding up the design process and unifying your voice.
- **調査結果**: dl-brand-terminology と同じ項目。API 語彙の統一（ADR-0006）はあるが、UX 用語集はない。
- **Finding**: Same item as dl-brand-terminology. API vocabulary is unified (ADR-0006), but there is no UX glossary.

#### 国際化 / Internationalisation — △ 一部 / Partial

- **日本語**: プロダクトが対応する各言語に翻訳されたコンテンツの扱いの基準を定める。翻訳の例外的なケースや、コンテンツの双方向性の扱いも含む。
- **English**: Define standards for handling content translated into various languages supported by the product. It includes handling translation edge cases and content bi-directionality.
- **調査結果**: 欧文と和文を対にした書体スタック（`docs/brand-concept.md` §1.6）と、RTL を意識した `align: start`（`.claude/rules/component-api-conventions.md`）がある。翻訳・双方向テキストの標準を定めた文書、および文言を差し替える仕組みは見つからなかった。
- **Finding**: There is a font stack pairing Latin and Japanese typefaces (`docs/brand-concept.md` §1.6) and an RTL-aware `align: start` (`.claude/rules/component-api-conventions.md`). No document defining standards for translation or bidirectional text, and no mechanism for swapping text, was found.

## Foundations

### Color

#### アクセシビリティ / Accessibility — ○ 満たす / Met

- **日本語**: パレット内の主要色同士で、アクセシブルな組み合わせを用意する。さらに重要なのは、背景色とテキスト色が、少なくとも AA 基準のコントラスト比を満たすことである。
- **English**: Make sure to have accessible pairings between the primary colors in your palette. More importantly, ensure that your background and text colors have at least an AA standard contrast ratio.
- **調査結果**: `src/core/tokens/__tests__/resolution.test.ts`（前景の AA コントラスト、#344）と `solid-contrast.test.ts`（全季節）が検査する。
- **Finding**: Checked by `src/core/tokens/__tests__/resolution.test.ts` (foreground AA contrast, #344) and `solid-contrast.test.ts` (all seasons).

#### セマンティックカラー / Semantic colors — ○ 満たす / Met

- **日本語**: ブランドカラーのほかに、無効状態、背景、アクション、高コントラストのテキストなどの機能向けに色を定義し、変数にする。
- **English**: Besides your brand colors, make sure to have colors defined and made into variables for functions like disabled states, backgrounds, actions, and high-contrast text.
- **調査結果**: `src/core/tokens/semantic.css` に background・surface・foreground・disabled・readonly・状態色を変数として定義し、`src/docs/Color.stories.tsx` に一覧がある。
- **Finding**: `src/core/tokens/semantic.css` defines background, surface, foreground, disabled, readonly, and state colors as variables, and `src/docs/Color.stories.tsx` lists them.

#### ダークモード / Dark mode — ○ 満たす / Met

- **日本語**: パレットのダークモード版を用意すると、デザインシステムがユーザーの OS の配色設定に適応できる。
- **English**: Preparing a dark mode version of your color palette will allow your design system to adapt to the user's OS color preferences.
- **調査結果**: `src/core/tokens/semantic.css` に `prefers-color-scheme: dark` と `.dark` クラスの両方で反転定義がある。
- **Finding**: `src/core/tokens/semantic.css` has inverted definitions for both `prefers-color-scheme: dark` and the `.dark` class.

#### ガイドライン / Guidelines — △ 一部 / Partial

- **日本語**: パレットの色をいつどう使うかの指針を示す。扱う際の注意点と、避けるべき使い方も示す。
- **English**: Provide guidelines on how and when to use the colors in your palette, what to keep in mind when working with them, and how not to use them.
- **調査結果**: `docs/brand-concept.md` §3 と `.claude/rules/state-token-guideline.md`・`theme-architecture.md` に使い分けがあるが、利用者向けの「使う・使わない」はほぼ `Tokens/Color` の説明文に限られる。
- **Finding**: Usage guidance exists in `docs/brand-concept.md` §3, `.claude/rules/state-token-guideline.md`, and `theme-architecture.md`. However, user-facing do and don't guidance is almost entirely limited to the description of `Tokens/Color`.

### Layout

#### 単位 / Units — ○ 満たす / Met

- **日本語**: 単位は、レイアウトの最も細かい構成要素である。一定の増分で値を定めると(4ポイントシステムなら 4、8、12、16 など)、グリッドと余白の値の土台になる。
- **English**: Units are the most granular building blocks for layout. Defining a set of values with consistent increments (such as 4, 8, 12, and 16 for a 4-point system) will provide the foundation for designing your grid and spacing values.
- **調査結果**: `src/core/tokens/spacing.css` に 4px 基準の `--spacing-*` スケール、`src/docs/Spacing.stories.tsx` に一覧がある。
- **Finding**: `src/core/tokens/spacing.css` has a `--spacing-*` scale based on 4px, and `src/docs/Spacing.stories.tsx` lists it.

#### グリッド / Grid — 対象外 / Out of scope

- **日本語**: すべてのレイアウトは、インターフェースに秩序と階層をもたらすグリッドに載せる。モバイル、タブレット、デスクトップごとに、カラム、ガター、マージンを備えたグリッドを定義する。これで、どのプラットフォームにも素早く適応できる。
- **English**: Every layout should sit on a grid that brings order and hierarchy to the interface. Define a grid separately for mobile, tablet, and desktop devices with columns, gutters, and margins so your interface can adapt to any platform quickly.
- **調査結果**: レイアウトは消費者の責務で、列・ガターの定義は持たない。`docs/decisions/ADR-0010-no-layout-primitives.md`。`src/docs/Layout.stories.tsx` に Tailwind のレシピだけある。
- **Finding**: Layout is the consumer's responsibility, and no column or gutter definitions are provided (`docs/decisions/ADR-0010-no-layout-primitives.md`). `src/docs/Layout.stories.tsx` has only Tailwind recipes.

#### ブレークポイント / Breakpoints — △ 一部 / Partial

- **日本語**: グリッドが適応する画面サイズと向きを、あらかじめ定める。
- **English**: Predefine the screen sizes and orientations your grid will adapt to.
- **調査結果**: 独自トークンはなく、Tailwind v4 の既定値（sm 40rem など）に従うと `src/docs/Layout.stories.tsx` の Responsive が説明する。向きの定義はない。
- **Finding**: There are no custom tokens. The Responsive section of `src/docs/Layout.stories.tsx` explains that Tailwind v4 defaults apply (for example, sm is 40rem). There is no definition for orientation.

#### 余白 / Spacing — ○ 満たす / Met

- **日本語**: 水平方向と垂直方向のリズムは、レイアウトで大きな役割を持つ。グリッドとは独立に、インターフェース要素の間へ余白を加える分かりやすい方法を用意する。
- **English**: Horizontal and vertical rhythm plays a significant role in a layout. You should provide straightforward methods for adding space between interface elements independent of your grid.
- **調査結果**: `src/core/tokens/spacing.css` の `--spacing-*` と `src/docs/Spacing.stories.tsx`（curated と raw の区分）。
- **Finding**: `--spacing-*` in `src/core/tokens/spacing.css` and `src/docs/Spacing.stories.tsx` (which separates curated from raw values).

### Typography

#### レスポンシブ対応 / Responsiveness — × 不足 / Missing

- **日本語**: デスクトップは、モバイルより大きいフォントサイズを使えることが多い。ビューポートのサイズに適応するタイポグラフィスケールを作ると、意味のある階層とレイアウトを作りやすい。
- **English**: Desktop devices can usually afford to have bigger font sizes compared to mobile devices. Creating a typography scale that adapts to the viewport size will help with a more meaningful hierarchy and layout.
- **調査結果**: `src/core/tokens/typography.css` の `--text-*` は固定の rem で、viewport で変わる定義は見つからなかった。
- **Finding**: `--text-*` in `src/core/tokens/typography.css` uses fixed rem values. No definition that changes with the viewport was found.

#### グリッドとの関係 / Grid relation — × 不足 / Missing

- **日本語**: フォントサイズと行送りはグリッドに合わせる。テキストと他の UI 要素を、うまく組み合わせるためである。例は、境界ボックスを持つアイコンと組み合わせたテキストである。
- **English**: Font sizes and leading should match your grid to allow better pairing between text and other UI elements. A good example of this is text paired with icons with bounding boxes.
- **調査結果**: 文字サイズ・行送りを 4px グリッドに合わせるという決まりは見つからなかった（行送りは比率）。
- **Finding**: No rule aligning font size or line height to a 4px grid was found (line height is a ratio).

#### 可読性 / Readability — △ 一部 / Partial

- **日本語**: タイポグラフィスケールの字間(トラッキング)、行間(リーディング)、行長を最適化すると、テキストが読みやすくなる。
- **English**: Optimizing the letter spacing (tracking), line height (leading) and line length for your typography scale will help with the readability of text.
- **調査結果**: `--leading-*` と `--tracking-*` を持つ（`src/core/tokens/typography.css`）。行長の指針は見つからなかった。
- **Finding**: It has `--leading-*` and `--tracking-*` (`src/core/tokens/typography.css`). No guidance on line length was found.

#### パフォーマンス / Performance — △ 一部 / Partial

- **日本語**: カスタムフォントは、特に Web では、表示する前にダウンロードが必要である。タイポグラフィのアセットには、適切なフォールバックと短い読み込み時間を確保する。システムフォントを使えば、このパフォーマンスの問題は解消する。
- **English**: Custom fonts need to be downloaded before they can be displayed, especially on the web. Make sure that you have sensible fallbacks and fast loading time for your typography assets. Using system fonts solves this performance problem.
- **調査結果**: システムフォントのフォールバックスタック（`typography.css`）を持つ。ただしブランド書体は利用者が読み込む方式で（`src/themes/default/fonts.css`）、`font-display` などの読み込み指針は見つからなかった。
- **Finding**: It has a system-font fallback stack (`typography.css`). However, brand typefaces are loaded by the consumer (`src/themes/default/fonts.css`), and no loading guidance such as `font-display` was found.

#### ガイドライン / Guidelines — △ 一部 / Partial

- **日本語**: タイポグラフィスケールの組み合わせをいつどう使うかの指針を示す。扱う際の注意点と、避けるべき使い方も示す。
- **English**: Provide guidelines on how and when to use the pairings in your typography scale, what to keep in mind when working with them, and how not to use them.
- **調査結果**: `src/docs/Typography.stories.tsx` に書体・スケールの一覧と `Text` の役割（`.st-text--*`）があるが、組み合わせの使う・使わないの指針は薄い。
- **Finding**: `src/docs/Typography.stories.tsx` lists typefaces and the scale, and describes the roles of `Text` (`.st-text--*`). Guidance on which combinations to use or avoid is thin.

### Elevation

#### シャドウ / Shadows — ○ 満たす / Met

- **日本語**: 対応するエレベーションのレベルに応じて、複数のシャドウ値を用意する。多くの場合、プロダクトには 3〜4 段階のエレベーションが必要になる。
- **English**: Provide multiple shadow values based on the supported elevation levels. Most of the time, you will need 3 to 4 elevation levels in your product.
- **調査結果**: `src/core/tokens/spacing.css` に `--shadow-sm/md/lg/xl` と用途別の `--shadow-card/popover/modal/toast`。`src/docs/Elevation.stories.tsx`。
- **Finding**: `src/core/tokens/spacing.css` has `--shadow-sm/md/lg/xl` and purpose-specific `--shadow-card/popover/modal/toast`. See also `src/docs/Elevation.stories.tsx`.

#### 背景色 / Background colors — △ 一部 / Partial

- **日本語**: 各シャドウ値には、対応する背景色を結び付ける。ライトモードでは、シャドウと併用するため、これらの色がすべて白に解決される場合がある。ダークモードでは、シャドウの代わりにこれらの色で、面の z 軸方向の距離を伝える。
- **English**: Each shadow value should have a linked background color. In light mode, these colors might all resolve to the white color since it’s used together with the shadow. In dark mode, they will be used instead of the shadow to communicate the z-axis distance of a surface.
- **調査結果**: `--color-surface` はあるが、影の段ごとに結び付けた背景色はない。`docs/brand-concept.md` §3.4 は影ではなく墨と和紙の階調で表すと述べるが、ダークでの段別の面の色までは確かめられなかった。
- **Finding**: `--color-surface` exists, but there are no background colors tied to each shadow level. `docs/brand-concept.md` §3.4 says elevation is expressed through gradations of ink and washi paper rather than shadows, but we could not confirm the per-level surface colors in dark mode.

#### z-index / Z-index — ○ 満たす / Met

- **日本語**: z-index の値の体系を定める。どの要素を他の要素より前面に描画するかの優先度を制御するためである。
- **English**: Define a system of z-index values to control which elements have priority to be rendered on top of the others.
- **調査結果**: `src/core/tokens/z-index.css`（`--z-base` から `--z-toast`）と `src/docs/ZIndex.stories.tsx`。
- **Finding**: `src/core/tokens/z-index.css` (`--z-base` through `--z-toast`) and `src/docs/ZIndex.stories.tsx`.

### Motion

#### イージング / Easing — ○ 満たす / Met

- **日本語**: コンポーネントのトランジションに使う標準のイージング関数を、システム全体で用意する。最初は、標準、加速、減速の関数を使えば、一般的なコンポーネントの用途を満たせる。
- **English**: Provide standard easing functions used across the system for component transitions. As a start, you can use standard, accelerated and decelerated functions that should cover common component use cases.
- **調査結果**: `src/core/tokens/animation.css` の `--st-ease-smooth-out`・`--st-ease-in` と `--motion-ease-enter/exit`。`docs/decisions/2026-11-motion-tokens.md`。
- **Finding**: `--st-ease-smooth-out` and `--st-ease-in` in `src/core/tokens/animation.css`, plus `--motion-ease-enter/exit`. See `docs/decisions/2026-11-motion-tokens.md`.

#### デュレーション / Duration — ○ 満たす / Met

- **日本語**: アニメーションのデュレーションに複数の値を定め、プロダクト全体でコンポーネントのトランジションをそろえる。
- **English**: Define multiple values for your animation duration to keep the component transitions consistent across the product
- **調査結果**: `src/core/tokens/animation.css` の `--st-duration-fast/base/slow` と用途別 `--motion-*`。`src/docs/Motion.stories.tsx`。
- **Finding**: `--st-duration-fast/base/slow` in `src/core/tokens/animation.css` and purpose-specific `--motion-*`. See `src/docs/Motion.stories.tsx`.

#### アクセシビリティ / Accessibility — ○ 満たす / Met

- **日本語**: ユーザーのモーション低減の設定に配慮する。アニメーションを控えめにするか、完全に無効にする。
- **English**: Pay attention to the user's reduced motion preferences and either make the animations less prominent or remove them altogether.
- **調査結果**: 開閉する部品が `prefers-reduced-motion` を処理し（例 `src/components/lv1/Dialog/Dialog.css:210`）、`src/components/__tests__/motion-token-usage.test.ts` が検査する。
- **Finding**: Components that open and close handle `prefers-reduced-motion` (for example `src/components/lv1/Dialog/Dialog.css:210`), and `src/components/__tests__/motion-token-usage.test.ts` checks this.

### Iconography

#### アクセシビリティ / Accessibility — ○ 満たす / Met

- **日本語**: 意味や機能を伝えるアイコンには、その意味や機能を表すアクセシブルな名前を既定で付ける。スクリーンリーダーなどの支援技術は、この名前でインターフェースの状況をユーザーに伝えることがある。純粋に装飾のアイコンには、名前は不要である。デザインシステムがフロントエンドのコードを出力する場合は、たとえば aria-label を使い、アイコンの名前を必ず含める。
- **English**: For icons that convey a meaning or serve a function, offer a default accessible name that expresses that same meaning or function. Screen readers and other assistive technologies may use this name to orient the user about the interface. For purely decorative icons, a name is not required. If your design system exports front-end code, ensure that the icon name is included, for example, using an aria-label.
- **調査結果**: `src/components/lv1/Icon/Icon.tsx` が、ラベルなしは `aria-hidden`、ラベルありは `role="img"` で出力する。
- **Finding**: `src/components/lv1/Icon/Icon.tsx` renders `aria-hidden` when there is no label and `role="img"` when there is one.

#### スタイル / Style — ○ 満たす / Met

- **日本語**: アイコンファミリー全体で、見た目に筋が通るようにする。アウトラインか塗りつぶしのどちらかを選んで貫くと、視覚的な一貫性と予測しやすさが高まる。
- **English**: Make sure that your icon family makes visual sense as a whole. Picking an outlined or filled style and sticking with it will lead to better visual consistency and predictability.
- **調査結果**: lucide-react に一本化し、線のスタイルを揃える（`src/docs/Iconography.stories.tsx` の Why lucide-react）。
- **Finding**: It standardizes on lucide-react to keep a consistent stroke style (see Why lucide-react in `src/docs/Iconography.stories.tsx`).

#### 命名 / Naming — △ 一部 / Partial

- **日本語**: アイコンには、見た目ではなく、伝える目的に基づいて名前を付ける。たとえば、三角形のメディアプレーヤーの再生ボタンのアイコンは、「triangle」ではなく「play」と名付ける。関連するキーワードを加えて、見つけやすくすることもできる。
- **English**: Name your icons based on their communicative purpose rather than how they look. For instance, a triangular media player plays button icon should be named 'play,' not 'triangle.' You can still add related keywords to improve discoverability.
- **調査結果**: Lucide の名前を import して使う（`src/docs/Iconography.stories.tsx`）。自前アイコンの命名規約はなく、命名を用途で定める方針は確かめられなかった。
- **Finding**: Lucide names are imported and used as is (`src/docs/Iconography.stories.tsx`). There is no naming convention for custom icons, and we could not confirm a policy of naming icons by purpose.

#### グリッドとの関係 / Relation with grid — △ 一部 / Partial

- **日本語**: グリッドになじむ境界ボックスの中にアイコンを描く。他の UI 要素との組み合わせがうまくいく。例は、境界ボックスを持つアイコンとテキストの組み合わせである。
- **English**: Draw your icons in a bounding box that plays well with your grid. This makes for a better pairing with other UI elements. A good example would be icons with bounding boxes paired with text.
- **調査結果**: Lucide の 24×24 グリッドと sm 16・md 20・lg 24px のサイズ（`Iconography.stories.tsx`）。スペーシングのグリッドとの関係の説明は見つからなかった。
- **Finding**: Lucide's 24×24 grid and the sizes sm 16, md 20, and lg 24px (`Iconography.stories.tsx`). No explanation of how this relates to the spacing grid was found.

#### キーワード / Keywords — × 不足 / Missing

- **日本語**: キーワードを加えると、各アイコンを見つけやすくなる。システムを使う人のユーザー体験も向上する。
- **English**: Adding keywords will improve the discoverability of each icon and provide a better user experience for anyone using your system.
- **調査結果**: アイコンのキーワード付与は見つからなかった。検索は Lucide 側に依存する。
- **Finding**: No keyword tagging for icons was found. Search relies on Lucide.

#### 予約アイコン / Reserved icons — × 不足 / Missing

- **日本語**: 一般的なアクションを表すアイコンを予約すると、ほかの文脈での使用を防げる。ナビゲーションや追加、削除のシステムアイコンが好例である。ユーザー体験がより直感的になる。
- **English**: Reserving icons representing common actions will prevent their use in any other context. System icons for navigation or adding and deleting are good examples. This leads to a more intuitive user experience.
- **調査結果**: 閉じる・追加などの予約アイコンの定義は見つからなかった。
- **Finding**: No definition of reserved icons, such as for close or add, was found.

#### ガイドライン / Guidelines — ○ 満たす / Met

- **日本語**: アイコンをいつどう使うかの指針を示す。扱う際の注意点と、避けるべき使い方も示す。
- **English**: Provide guidelines on how and when to use icons, what to keep in mind when working with them, and how not to use them.
- **調査結果**: `src/docs/Iconography.stories.tsx` に Usage（サイズ・色・ラベル）の説明がある。
- **Finding**: `src/docs/Iconography.stories.tsx` has a Usage section covering size, color, and labels.

