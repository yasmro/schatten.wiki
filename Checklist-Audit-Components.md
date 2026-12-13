# コンポーネント / Components

[[← 概要 / Overview|Checklist-Audit]]

判定の件数 / Verdict counts: ○ 100 · △ 19 · × 18 · 対象外 0 · 該当なし 31（168 項目 / items）

## Accordion

### アクティブ状態 / Active state — 該当なし / No such component

- **日本語**: アコーディオンには、コンテンツの表示を切り替える 2 つの状態がある。トリガーにアイコンを表示する場合は、状態ごとに見た目で区別できるようにする。
- **English**: Accordion comes in two states for toggling its content visibility. If an accordion trigger displays an icon, it should be visually distinct between states.
- **調査結果**: コンポーネント自体が無い。方針を示す ADR は無い。
- **Finding**: The component itself does not exist. There is no ADR stating a policy.

### 構成 / Composition — 該当なし / No such component

- **日本語**: コンテンツ領域は、他のコンポーネントを含むさまざまな種類のコンテンツに対応できる柔軟さが必要である。
- **English**: Content area should be flexible enough to support various types of content, including other components.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### 切り替えのトランジション / Toggle transition — 該当なし / No such component

- **日本語**: 控えめなアニメーションを加える。状態を切り替えるときのコンポーネントの動作を、ユーザーが理解し、目で追えるようにするためである。
- **English**: Add a subtle animation to help users understand and follow the component behavior when switching between states.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### コンテンツとトリガーの関係 / Content and trigger relation — 該当なし / No such component

- **日本語**: 支援技術でコンテンツ領域にフォーカスしたときは、トリガー要素の補足情報を読み上げる。
- **English**: Focusing the content area with assistive technologies should announce additional context from the trigger element.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

## Alert

### 色 / Colors — ○ 満たす / Met

- **日本語**: アラートは、役割に応じて見た目を区別することが重要である。役割の区別に背景色を使う場合は、アラート内のコンテンツとの間に十分なコントラスト比を確保する。
- **English**: It's crucial to differentiate the alert's visual appearance based on its role. If you're using background colors for role differentiation, ensure there's enough contrast ratio with the content displayed inside the alert.
- **調査結果**: `lv1/Callout/Callout.tsx` に variant 5種（neutral/success/error/warning/info）と appearance（subtle/solid）があり、`lv1/Callout/Callout.css`・stories・VRT がある。コントラスト比は、`@axe-core/playwright` を使う VRT（#147）が検査している。ただし `lv1/Callout/Callout.vrt.spec.ts` は、一部のストーリーで `color-contrast` のルールを個別に外している。
- **Finding**: `lv1/Callout/Callout.tsx` has five variants (neutral/success/error/warning/info) and appearances (subtle/solid), with `lv1/Callout/Callout.css`, stories, and VRT. Contrast is checked by the `@axe-core/playwright` VRT (#147), but `lv1/Callout/Callout.vrt.spec.ts` disables the `color-contrast` rule for some stories.

### タイトルへの対応 / Title support — ○ 満たす / Met

- **日本語**: 長めのアラートメッセージでは、タイトルに対応すると、ユーザーがメッセージの文脈を早く把握できる。
- **English**: Supporting a title can help your user understand the context of the message faster for longer alert messages.
- **調査結果**: `lv1/Callout/Callout.tsx` の `title` prop と `st-callout__title`。
- **Finding**: The `title` prop and `st-callout__title` in `lv1/Callout/Callout.tsx`.

### アイコンへの対応 / Icon support — ○ 満たす / Met

- **日本語**: アイコンはアラートの役割を示す。色覚に特性のある人にとっては、役割を補うヒントにもなる。
- **English**: Icon illustrates the role of the alert and provides an additional hint about it for colorblind people.
- **調査結果**: `lv1/Callout/Callout.tsx` で variant ごとにアイコン（Info・CircleCheck・TriangleAlert・CircleAlert）を自動で出す。
- **Finding**: `lv1/Callout/Callout.tsx` automatically renders an icon per variant (Info, CircleCheck, TriangleAlert, CircleAlert).

### 補助アクション / Supplementary actions — ○ 満たす / Met

- **日本語**: アラート内のアクションは、テキストの内容に関連させる。ユーザーに伝えたメッセージに対応する手段を提供する。
- **English**: Actions in the alert should relate to their text and provide a way to react to the message sent to the user.
- **調査結果**: `lv1/Callout/Callout.tsx` の `action` スロットと、閉じるボタン（`onClose`、`aria-label="Close"`）。
- **Finding**: The `action` slot in `lv1/Callout/Callout.tsx`, and a close button (`onClose`, `aria-label="Close"`).

### レスポンシブ対応 / Responsiveness — △ 一部 / Partial

- **日本語**: アラートは、ビューポートのサイズに適応できる。モバイルでは、スペースを節約するため、全幅になることが多い。
- **English**: Alert can adapt to the viewport size, usually becoming full-width for mobile to save some space.
- **調査結果**: `lv1/Callout/Callout.css` は `width: 100%` で親幅に追従する。`@media` や `@container` による小画面向けの切り替えは無い。
- **Finding**: `lv1/Callout/Callout.css` uses `width: 100%` to follow the parent's width. There is no small-screen switch using `@media` or `@container`.

### アクセシビリティロール / Accessibility roles — △ 一部 / Partial

- **日本語**: 支援技術を使うときは、アラートがアクセシビリティロールを正しく読み上げる。
- **English**: When using assistive technologies, alerts should announce their accessibility role correctly.
- **調査結果**: `lv1/Callout/Callout.tsx` の JSDoc どおり、既定では role を付けない。`role="alert"`・`role="status"` は利用者が渡す方式で、渡せば反映される（`Callout.test.tsx` 171行付近）。自動では付かない。
- **Finding**: As the JSDoc in `lv1/Callout/Callout.tsx` says, no role is set by default. `role="alert"` and `role="status"` are passed in by the consumer and applied when given (around line 171 of `Callout.test.tsx`). They are not applied automatically.

## Avatar

### 画像 / Image — ○ 満たす / Met

- **日本語**: アバターは、画像を自身の形にマスクし、どんなサイズの画像でも扱える。画像の取得元が不明な場合があるためである。
- **English**: Avatars should mask an image into their shape and work with any image size since they may get this image from unknown data sources.
- **調査結果**: `lv1/Avatar/Avatar.tsx` は Radix Avatar で `src` を円形に切り抜く。`lv1/Avatar/Avatar.css` は cover-fit・正方形比率。
- **Finding**: `lv1/Avatar/Avatar.tsx` uses Radix Avatar to crop `src` into a circle. `lv1/Avatar/Avatar.css` uses cover-fit and a square aspect ratio.

### 画像のフォールバック / Image fallback — △ 一部 / Partial

- **日本語**: 画像が渡されない場合や、画像の読み込みに失敗した場合、アバターは別の画像、アイコン、またはイニシャルをフォールバックとして表示できる。
- **English**: When not passing an image or there is an image loading error, avatars should be able to show a fallback with a different image, icon, or text initials.
- **調査結果**: `lv1/Avatar/Avatar.tsx` の `fallback` は文字列（イニシャル）のみ。読み込み失敗時もイニシャルに切り替わる（story `WithBrokenImage`）。アイコン・別画像のフォールバックは無い（JSDoc に「後で追加できる」とある）。
- **Finding**: The `fallback` in `lv1/Avatar/Avatar.tsx` accepts only a string (initials). It also switches to initials when the image fails to load (story `WithBrokenImage`). There is no icon or alternate-image fallback (the JSDoc says it "can be added later").

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: アバターの使われ方は多く、コンポーネントに必要なサイズも異なる。一般的なプロジェクトでは、2〜3 種類以上のサイズを用意し、少なくとも小サイズを含める。
- **English**: There are many contexts to use an avatar, which require different sizes for the component. Use at least 2-3 different sizes for average projects and ensure there’s at least a small size available.
- **調査結果**: `src/variants/avatar.ts` に sm(32px)・md(40px)・lg(48px) の3サイズ（story `Sizes`）。
- **Finding**: `src/variants/avatar.ts` has three sizes: sm (32px), md (40px), and lg (48px) (story `Sizes`).

### 色 / Colors — ○ 満たす / Met

- **日本語**: 画像なしで使う場合は、アバターの形に背景色を適用する。アイコンとテキストが背景に対して、WCAG AA 基準のコントラスト比を満たすようにする。
- **English**: A background color should be applied to the avatar shape when used without an image. Make sure that icons and text have enough contrast ratio with the background according to the WCAG AA standard.
- **調査結果**: `lv1/Avatar/Avatar.css` でフォールバックに背景色を付け、文字色は WCAG AA を満たす前景色にしたとコメントにある。コントラスト比は、axe を使う VRT が検査している。
- **Finding**: A comment in `lv1/Avatar/Avatar.css` says the fallback gets a background color and the text uses a foreground color that meets WCAG AA. Contrast is checked by the axe-based VRT.

### 形状 / Shape — × 不足 / Missing

- **日本語**: アバターは、使う領域に応じて、正方形や円など複数の形状に対応する場合がある。
- **English**: Avatars might support multiple shapes, like square or circle, based on the area they are used in.
- **調査結果**: `lv1/Avatar/Avatar.css` と `.claude/rules/component-api-conventions.md` 147行目のとおり、円形に固定している。正方形は未対応。
- **Finding**: As in `lv1/Avatar/Avatar.css` and line 147 of `.claude/rules/component-api-conventions.md`, the shape is fixed to a circle. Square is not supported.

### アバターグループ / Avatar groups — × 不足 / Missing

- **日本語**: 複数のアバターを重ねて並べ、ユーザーのグループを表せる。
- **English**: Multiple avatars can be stacked together to represent a group of users.
- **調査結果**: AvatarGroup 相当のコンポーネントや重ね表示の CSS は無い。
- **Finding**: There is no AvatarGroup-equivalent component and no CSS for overlapping display.

### アクセシビリティラベル / Accessibility label — ○ 満たす / Met

- **日本語**: 装飾ではない画像に使い、内容を表すテキストがない場合は、アバターがアクセシビリティラベルを提供する。
- **English**: Avatar should provide an accessibility label when used for non-decorative images and has no text representation of its contents.
- **調査結果**: `lv1/Avatar/Avatar.tsx` が `alt` を `<img>` に渡し、`src` があり `alt` が無いと開発時に警告する。画像が無いときは `aria-label` を渡す設計（JSDoc）。
- **Finding**: `lv1/Avatar/Avatar.tsx` passes `alt` to the `<img>`, and warns in development when `src` is present but `alt` is missing. When there is no image, the design is to pass `aria-label` (JSDoc).

## Badge

### 色 / Colors — ○ 満たす / Met

- **日本語**: バッジは、プロダクト内でさまざまな役割を持つ。役割ごとに色をあらかじめ定めると、ユーザーが意味を理解しやすい。色を変えるときは、テキストが背景に対して WCAG AA 基準のコントラスト比を満たすようにする。
- **English**: Badges may play various roles in your product, and having a predefined color for each role should help users understand their meaning. When changing colors, make sure the text has enough contrast ratio with the background according to the WCAG AA standard.
- **調査結果**: `lv1/Badge/Badge.tsx` の variant 5種。`lv1/Badge/Badge.css`・stories・VRT がある。コントラスト比は、axe を使う VRT が検査している。ただし `lv1/Badge/Badge.vrt.spec.ts` は、一部のストーリーで `color-contrast` のルールを個別に外している。
- **Finding**: Five variants in `lv1/Badge/Badge.tsx`, with `lv1/Badge/Badge.css`, stories, and VRT. Contrast is checked by the axe-based VRT, but `lv1/Badge/Badge.vrt.spec.ts` disables the `color-contrast` rule for some stories.

### バリアント / Variants — ○ 満たす / Met

- **日本語**: バッジを表示する場所に応じて、複数のコンポーネントバリアントに対応する場合がある。たとえば、注意を引きすぎないよう、淡い背景を使うバッジを用意できる。
- **English**: Based on where in the product badges are rendered, you might support multiple component variants. For example, you can have some badges using a faded background to avoid drawing too much attention.
- **調査結果**: `appearance`（subtle/solid/outline）。`lv1/Badge/Badge.stories.tsx`。
- **Finding**: `appearance` (subtle/solid/outline). See `lv1/Badge/Badge.stories.tsx`.

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: バッジは、使う場所に応じて複数のサイズを用意できる。たとえば、マーケティングページでは大サイズを使える。
- **English**: Badges can come in multiple sizes depending on where a badge is used. For example, you can use the large size for marketing pages.
- **調査結果**: `lv1/Badge/Badge.tsx` の `size`（sm/md/lg を story で確認）。
- **Finding**: `size` in `lv1/Badge/Badge.tsx` (sm/md/lg confirmed in stories).

### アイコンへの対応 / Icon support — ○ 満たす / Met

- **日本語**: バッジの意味をより分かりやすくするため、テキストの横にアイコンを表示できる。小さいバッジでも、アイコンの内容が識別できるようにする。
- **English**: To better illustrate the meaning of a badge, you can display an icon next to the text. Make sure that for small badges, icon contents are still recognizable.
- **調査結果**: `icon` と `iconPosition`（start/end）。`lv1/Badge/Badge.test.tsx` 102〜148行。
- **Finding**: `icon` and `iconPosition` (start/end). `lv1/Badge/Badge.test.tsx` lines 102 to 148.

### 閉じられるアクション / Dismissible action — × 不足 / Missing

- **日本語**: バッジは、選択した値を動的に表示する手段として使える。その場合は、バッジを閉じる方法が必要である。
- **English**: Badges can be used as a dynamic way to display selected values, and there should be a way to dismiss them.
- **調査結果**: `lv1/Badge/Badge.tsx` に閉じる用の prop・ボタンが無い。
- **Finding**: `lv1/Badge/Badge.tsx` has no prop or button for dismissing.

### 空の状態 / Empty state — △ 一部 / Partial

- **日本語**: バッジは、テキストなしでも使える。その場合、正しい形を保つために、スタイルの変更が必要になることが多い。
- **English**: Badges can be used without any text content inside. That usually requires changing their styles to preserve the correct shape.
- **調査結果**: アイコンのみ（`st-badge--icon-only`）は対応する。アイコンも文字も無いドット型は無い（`isIconOnly = !children && !!icon`）。
- **Finding**: Icon-only is supported (`st-badge--icon-only`). A dot-style badge with neither icon nor text does not exist (`isIconOnly = !children && !!icon`).

### 配置 / Positioning — × 不足 / Missing

- **日本語**: 通知インジケーターのようなステータスバッジとして使うときは、対象の要素を基準に配置できるようにする。
- **English**: When used as a status badge, like a notification indicator – you should be able to position it relative to those elements.
- **調査結果**: 他の要素の角に重ねる配置用の prop・CSS は無い。
- **Finding**: There is no prop or CSS for placing it overlapping the corner of another element.

## Button

### 色 / Colors — ○ 満たす / Met

- **日本語**: ボタンは、プロダクト内でさまざまな役割を持つ。役割ごとに色をあらかじめ定めると、ユーザーが意味を理解しやすい。色を変えるときは、テキストが背景に対して WCAG AA 基準のコントラスト比を満たすようにする。
- **English**: Buttons may play various roles in your product, and having a predefined color for each role should help users understand their meaning. When changing colors, make sure the text has enough contrast ratio with the background according to the WCAG AA standard.
- **調査結果**: `lv1/Button/Button.tsx` の variant 6種。`lv1/Button/Button.css` 167行付近に WCAG AA を保つ旨のコメントと比率がある。
- **Finding**: Six variants in `lv1/Button/Button.tsx`. Around line 167 of `lv1/Button/Button.css` there is a comment stating that WCAG AA is maintained, along with contrast ratios.

### バリアント / Variants — ○ 満たす / Met

- **日本語**: 複数のボタンを使う場合は、主要なアクションと副次的なアクションを区別する方法が必要である。ボタンは、ユーザーにとって異なる役割を持ち、さまざまな面で使われる。そのため、見た目を変える必要がある。
- **English**: When using multiple buttons, there should be a way to differentiate between primary and secondary actions. Buttons may play different roles for the user or be used on various surfaces, and they have to change how they look.
- **調査結果**: primary / secondary / tertiary / inverted / destructive / link（`lv1/Button/Button.stories.tsx`、`Button.test.tsx` 22行）。
- **Finding**: primary / secondary / tertiary / inverted / destructive / link (`lv1/Button/Button.stories.tsx`, line 22 of `Button.test.tsx`).

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: ボタンは、使う場所に応じて複数のサイズを用意できる。たとえば、アプリケーションの密度の高い領域では、小サイズを使える。
- **English**: Depending on where a button will be used, it can come in multiple sizes. For example, you can use the small size for dense areas of your application.
- **調査結果**: `size` prop と `Button.test.tsx` 31行。
- **Finding**: The `size` prop and line 31 of `Button.test.tsx`.

### アイコンへの対応 / Icon support — ○ 満たす / Met

- **日本語**: アイコンをラベルの横に置くと、ボタンの目的を簡単に伝えられる。スペースが足りないときは、テキストなしでも使える。アイコンのみで使う場合は、アクセシビリティラベルを必ず提供する。
- **English**: Icons easily communicate the button's purpose when used next to its label or can be used without text when there's insufficient space. Ensure the accessibility label is provided when used with an icon only.
- **調査結果**: `icon`・`iconPosition`・アイコンのみ時の `st-btn--icon-only`（`Button.test.tsx` 53〜89行）。アイコンのみ時に `aria-label` を要求する警告は見つからなかった。
- **Finding**: `icon`, `iconPosition`, and `st-btn--icon-only` for icon-only buttons (`Button.test.tsx` lines 53 to 89). No warning requiring `aria-label` on icon-only buttons was found.

### ホバー状態 / Hover state — ○ 満たす / Met

- **日本語**: マウスカーソルを重ねたとき、ボタンが操作できることをはっきり示す。
- **English**: Clearly show that the button is interactive when hovered with a mouse cursor.
- **調査結果**: `lv1/Button/Button.css` に variant ごとの `:not(:disabled):hover`。
- **Finding**: `:not(:disabled):hover` per variant in `lv1/Button/Button.css`.

### アクティブ状態 / Active state — × 不足 / Missing

- **日本語**: ボタンが押されたとき、値の選択に使われているとき、ページ上の他の要素を切り替えているときに、視覚的な手がかりを示す。
- **English**: Provide a visual cue when a button is pressed, used for selecting a value, or toggles other elements on the page.
- **調査結果**: `lv1/Button/Button.css` に `:active`・`aria-pressed` 用のスタイルが無い（grep 0件）。選択状態・トグル状態の表示は未対応。
- **Finding**: `lv1/Button/Button.css` has no styles for `:active` or `aria-pressed` (0 grep matches). Displaying a selected or toggled state is not supported.

### 読み込み状態 / Loading state — ○ 満たす / Met

- **日本語**: ボタンを押した後、操作の結果を待つ必要があるときに、それを示す。この状態の表示にスピナーを使う場合は、ボタンの元の幅や高さが変わらないようにする。
- **English**: Indicate when users have to wait for the result of their action after pressing a button. If a spinner is used to display this state, ensure it’s not changing the original button width or height.
- **調査結果**: `isLoading` が Spinner を重ねて表示し、内容を CSS で隠すので幅・高さは変わらない。`aria-busy` を付ける（`Button.test.tsx` 145〜200行）。
- **Finding**: `isLoading` overlays a Spinner and hides the content with CSS, so width and height do not change. It sets `aria-busy` (`Button.test.tsx` lines 145 to 200).

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: ボタンが操作できないことを視覚的に示し、押せないようにする。
- **English**: Visually shows that the button is not interactive and restricts it from being pressed.
- **調査結果**: `lv1/Button/Button.css` の `:disabled` と `Button.test.tsx` 39行。
- **Finding**: `:disabled` in `lv1/Button/Button.css` and line 39 of `Button.test.tsx`.

### アクセシビリティロール / Accessibility role — △ 一部 / Partial

- **日本語**: ボタンは、ボタンまたはリンクのアクセシビリティロールを正しく読み上げる。ロールは、渡されたプロパティに基づいて自動的に決める。
- **English**: Button should correctly announce the button or link accessibility roles and automatically resolve it based on the properties passed to it.
- **調査結果**: `asChild` で `<a>` に差し替えられる（`Button.test.tsx` 129行）。ただし props からボタンとリンクを自動で判定する仕組みは無く、利用者が `asChild` を選ぶ（ADR-0009 で polymorphic `as` は不採用）。
- **Finding**: `asChild` lets you swap in an `<a>` (line 129 of `Button.test.tsx`). However, there is no mechanism to automatically decide between button and link from props, so the consumer chooses `asChild` (ADR-0009 rejected a polymorphic `as`).

### フォーカスインジケーター / Focus indicator — ○ 満たす / Met

- **日本語**: キーボードや支援技術でフォーカスしたとき、ボタンには見えるフォーカスインジケーターを表示する。
- **English**: Button should have a visible focus indicator when it’s focused using the keyboard or assistive technologies.
- **調査結果**: `lv1/Button/Button.css` 63行 `.st-btn:focus-visible`。
- **Finding**: `.st-btn:focus-visible` at line 63 of `lv1/Button/Button.css`.

## Breadcrumbs

### アイコンへの対応 / Icon support — 該当なし / No such component

- **日本語**: アイコンは、パンくずリストの各項目のリンク先ページの役割を伝える助けになる。多くの場合、一部の項目だけに使うのではなく、一貫して使うようにする。
- **English**: Icons help to communicate the roles of the pages to which breadcrumbs items link. Most of the time, you want to ensure they’re used consistently, not only for random items in the list.
- **調査結果**: コンポーネント自体が無い。方針を示す ADR は無い。
- **Finding**: The component itself does not exist. There is no ADR stating a policy.

### 無効状態 / Disabled state — 該当なし / No such component

- **日本語**: リストの各項目は個別に無効にでき、ユーザーがそのページへ移動できないようにする。
- **English**: Each item in the list can be disabled separately to prevent users from navigating to the page.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### 折りたたみ状態 / Collapsed state — 該当なし / No such component

- **日本語**: パンくずリストの項目が親コンテナに収まらない場合は、関連する項目だけを表示し続けられるように、項目を折りたたむことに対応する。
- **English**: If breadcrumbs items don’t fit into the parent container, the list should support collapsing items only to keep the relevant ones visible to the user.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### カスタム区切り文字 / Custom separator — 該当なし / No such component

- **日本語**: 使う文脈に応じて、パンくずリストの項目に異なる区切りのスタイルを使える。
- **English**: Depending on the usage context, items in the breadcrumbs list can use different separator styles.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

## Calendar

### 表示モード / Display modes — △ 一部 / Partial

- **日本語**: カレンダーは、プロダクトのさまざまな領域とビューポートで使われる。複数月の表示や縦レイアウトなど、異なる表示モードに対応する。
- **English**: Calendar might be used in various product areas and viewports. Make sure to support different display modes for rendering more than one month or a vertical layout.
- **調査結果**: `lv1/DateCalendar/DateCalendar.tsx` の `DateRangeCalendar` は `numberOfMonths` で複数月を並べられる（story `TwoMonths`）。縦並びの layout/orientation prop は無い。単月の `DateCalendar` に複数月は無い。
- **Finding**: `DateRangeCalendar` in `lv1/DateCalendar/DateCalendar.tsx` can show multiple months side by side with `numberOfMonths` (story `TwoMonths`). There is no layout or orientation prop for vertical stacking. The single-month `DateCalendar` has no multi-month option.

### 選択状態 / Selected state — ○ 満たす / Met

- **日本語**: カレンダーは、単一の日付と選択範囲に対応する。選択した日付は視覚的に強調し、選択した日付の間の範囲もユーザーに見えるようにする。
- **English**: Calendar should support a single date and a selection range. Selected dates should be visually highlighted, and the range between selected dates should be visible to the users.
- **調査結果**: `DateCalendar`（単一）と `DateRangeCalendar`（範囲）。`data-range-start/end/middle` と `DateCalendar.css` 158行で範囲内を強調する。stories `Single`・`Range`。
- **Finding**: `DateCalendar` (single) and `DateRangeCalendar` (range). `data-range-start/end/middle` and line 158 of `DateCalendar.css` highlight the range. Stories `Single` and `Range`.

### 月の選択 / Month selection — ○ 満たす / Met

- **日本語**: 長い期間をたどりやすくするため、カレンダーには、表示する月を簡単に切り替える方法を用意する。
- **English**: To help users navigate longer date ranges, the calendar should provide an easy way to switch displayed months.
- **調査結果**: 前後ボタン、`captionLayout: 'dropdown'` による月・年の select（`DateCalendar.test.tsx` 161・224行、story `Dropdown`）。
- **Finding**: Previous and next buttons, and month and year selects via `captionLayout: 'dropdown'` (`DateCalendar.test.tsx` lines 161 and 224, story `Dropdown`).

### 曜日名 / Day names — ○ 満たす / Met

- **日本語**: 日付の数字に加えて、曜日名の短いラベルを用意する。ユーザーが日付を選択しやすくなる。
- **English**: Provide short labels for the weekday names in addition to the date numbers to let users easier navigate the date selection.
- **調査結果**: `lv1/DateCalendar/CalendarView.tsx` 604〜610行の `st-date-calendar__weekday`。ロケールに応じた曜日名（`date-math.ts` の `weekdayNames`）。
- **Finding**: `st-date-calendar__weekday` at lines 604 to 610 of `lv1/DateCalendar/CalendarView.tsx`. Weekday names follow the locale (`weekdayNames` in `date-math.ts`).

### 国際化 / Internationalisation — ○ 満たす / Met

- **日本語**: カレンダーは、プロダクトが対応するすべての国と地域に合わせてローカライズする。日付の形式や、曜日の正しい並び順も含む。
- **English**: Calendars should be localized for all country regions supported by the product. That includes date formats and correct ordering of the weekdays.
- **調査結果**: `locale` と `weekStartsOn`。`Intl` 利用、ロケールの数字、RTL。stories `LocaleJa`・`Rtl`。
- **Finding**: `locale` and `weekStartsOn`. Uses `Intl`, locale-specific numerals, and RTL. Stories `LocaleJa` and `Rtl`.

### キーボード操作 / Keyboard navigation — ○ 満たす / Met

- **日本語**: カレンダーの日付には、キーボードや支援技術でフォーカスできるようにする。日付間の移動は、矢印キーかスクリーンリーダーの操作で行う。列や行の端を越えて移動したときは、月が切り替わるようにする。
- **English**: Calendar dates should be focusable with keyboard and assistive technologies. Further navigation on the dates should happen with keyboard arrows or screen reader navigation and support switching the month by navigating out of a column or a row.
- **調査結果**: `DateCalendar.test.tsx` 391〜540行で矢印キー、月またぎ、Enter/Space、タブ停止位置を検証している。
- **Finding**: `DateCalendar.test.tsx` lines 391 to 540 verify arrow keys, crossing month boundaries, Enter/Space, and the tab stop position.

### 状態の読み上げ / State announcement — ○ 満たす / Met

- **日本語**: 選択した日付は、フォーカスされたときに支援技術が読み上げる。
- **English**: Selected dates should be announced by the assistive technologies when they get focused.
- **調査結果**: `DateCalendar.test.tsx` 352行で各日にフルの日付名を付ける。範囲の状態も日付の名前で読み上げる（JSDoc）。選択状態そのものを読み上げるテストは単独では見つからなかった。
- **Finding**: Line 352 of `DateCalendar.test.tsx` gives each day a full date name. Range state is also announced through the date's name (JSDoc). No standalone test announcing the selected state itself was found.

## Card

### コンテンツの構成 / Content composition — ○ 満たす / Met

- **日本語**: コンテンツ領域は、他のコンポーネントを含むさまざまな種類のコンテンツに対応できる柔軟さが必要である。
- **English**: Content area should be flexible enough to support various types of content, including other components.
- **調査結果**: `lv1/Card/Card.tsx` の Header / Title / Description / Content / Footer の複合構成。story `Composition`。
- **Finding**: A compound structure of Header / Title / Description / Content / Footer in `lv1/Card/Card.tsx`. Story `Composition`.

### メディア領域 / Media sections — × 不足 / Missing

- **日本語**: カードは、メディアコンテンツとよく併用される。代表的なのは、コンテンツの上に全幅の領域を置く形と、カードの片側に領域を置く形である。
- **English**: Cards are frequently used with media content. The most popular options are having a full-width area on top of the content or an area at one of the card’s sides.
- **調査結果**: 画像用のスロットや側面配置は無い。`Card.css` 33行付近に、全幅画像を `.st-card__content` 内に置くための注記があるのみ。
- **Finding**: There is no slot for images and no side placement. The only trace is a note around line 33 of `Card.css` about placing a full-width image inside `.st-card__content`.

### 補助アクション / Supplementary actions — △ 一部 / Partial

- **日本語**: カードには、通常はカードの下部に置くアクションを加えられる。カード自体をタップ可能にして、アクションを表すこともできる。
- **English**: Cards can be used with actions usually placed at the bottom of the card, or the card itself can be tappable and represent an action.
- **調査結果**: `CardFooter` に操作を置ける。カード全体をタップできる用途（リンク化・`asChild`）は用意されていない。
- **Finding**: Actions can be placed in `CardFooter`. Making the whole card tappable (as a link or with `asChild`) is not provided.

### レスポンシブ対応 / Responsiveness — × 不足 / Missing

- **日本語**: モバイルのビューポートでは、コンテンツの領域を確保するため、カードは通常、全幅にする。
- **English**: On mobile viewports, cards are usually full-width to save space for the content.
- **調査結果**: `lv1/Card/Card.css` に `@media`・`@container` が無い。
- **Finding**: `lv1/Card/Card.css` has no `@media` or `@container`.

### カードグループ / Card groups — × 不足 / Missing

- **日本語**: 複数のカードを、コンテンツセクションの 1 つのリストにまとめられる。
- **English**: Multiple cards can be grouped in a single list of content sections.
- **調査結果**: カードの一覧・グリッド用のコンポーネントは無い（ADR-0010 でレイアウト部品を持たない方針）。
- **Finding**: There is no component for card lists or grids (ADR-0010 sets a policy of not providing layout components).

## Carousel

### ナビゲーションコントロール / Navigation controls — 該当なし / No such component

- **日本語**: タッチ操作ではなくマウスで使うデバイスでも、カルーセルのコンテンツを操作できるようにする。
- **English**: Carousels should be accessible for navigating its content on devices that work with the mouse instead of touch events.
- **調査結果**: コンポーネント自体が無い。方針を示す ADR は無い。
- **Finding**: The component itself does not exist. There is no ADR stating a policy.

### アイテムの構成 / Item composition — 該当なし / No such component

- **日本語**: カルーセルアイテムのコンテンツ領域は、他のコンポーネントを含むさまざまな種類のコンテンツに対応できる柔軟さが必要である。
- **English**: Content area of the carousel items should be flexible enough to support various types of content, including other components.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### アイテムのサイズ / Item sizes — 該当なし / No such component

- **日本語**: アイテムのレイアウトは、さまざまな種類のコンテンツに対応できる柔軟さが必要である。モバイルでは、ビューポートに収まらないカルーセルアイテムの一部を見せ、スクロールできる領域を示す。
- **English**: Layout of the items should be flexible to support different types of content. For mobile devices, make sure to show a part of the carousel item that doesn’t fit into the viewport to indicate the scrollable area.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### タッチ操作 / Touch navigation — 該当なし / No such component

- **日本語**: タッチ操作に対応するため、カルーセルのコンテンツは、スクロール可能な領域の内側に描画する。
- **English**: Carousel content should be rendered inside a scrollable area to support touch events.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### レスポンシブ対応 / Responsiveness — 該当なし / No such component

- **日本語**: カルーセルアイテムのレイアウトは、使える領域に応じて調整が必要になる場合がある。
- **English**: Carousel items layout might require adjustments based on the available space.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### キーボード操作 / Keyboard navigation — 該当なし / No such component

- **日本語**: キーボードや支援技術のユーザーが、ナビゲーションコントロールをクリックせずに、カルーセルのコンテンツを操作できるようにする。
- **English**: Keyboard and assistive technologies users should be able to navigate the carousel content without clicking on the navigation controls.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

## Checkbox

### ラベル / Label — ○ 満たす / Met

- **日本語**: チェックボックスのフィールドに関連付けたテキストラベルを用意する。ラベルをクリックしても、チェックボックスが選択されるようにする。ラベルがページに表示されない場合も、支援技術が読み上げるようにする。
- **English**: There should be a text label linked with the checkbox field. Clicking the label should also trigger the checkbox selection. If the label is not rendered on the page, assistive technologies should still announce it.
- **調査結果**: `lv1/Checkbox/Checkbox.tsx` の `label`、`aria-label`、Field のラベル連携。`Checkbox.test.tsx` 26・126・213行。
- **Finding**: `label` and `aria-label` in `lv1/Checkbox/Checkbox.tsx`, and label association with Field. `Checkbox.test.tsx` lines 26, 126, and 213.

### チェック状態 / Checked state — ○ 満たす / Met

- **日本語**: チェックボックスが選択され、フォームの送信に使われるときに表示する。
- **English**: Display when the checkbox gets selected and is used for the form submission.
- **調査結果**: `checked`・`defaultChecked`・`onCheckedChange`。`Checkbox.test.tsx` 80〜107行。
- **Finding**: `checked`, `defaultChecked`, and `onCheckedChange`. `Checkbox.test.tsx` lines 80 to 107.

### エラー状態 / Error state — ○ 満たす / Met

- **日本語**: エラーがチェックボックスのフィールドに関するときは、フォームバリデーションにエラー状態を使う。フィールドの色を変えるだけでなく、必ずテキストでもエラーを示す。
- **English**: Use an error state for form validation when the error is related to the checkbox field. Always use a text error along with a different field color.
- **調査結果**: `isError` で `aria-invalid` とスタイルを変える。`Field` の `error` でエラー文を出し、Checkbox が継承する（`Checkbox.test.tsx` 50・136行）。Checkbox 単体ではエラー文を出さない。
- **Finding**: `isError` changes `aria-invalid` and the styling. `Field`'s `error` shows the error message, and Checkbox inherits it (`Checkbox.test.tsx` lines 50 and 136). Checkbox alone does not show an error message.

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: チェックボックスの操作を防ぎ、その値を送信するフォームの値から除くときは、無効状態を使う。
- **English**: Use a disabled state to prevent checkbox interactions and remove its value from the submitted form values.
- **調査結果**: `Checkbox.test.tsx` 65・70行。
- **Finding**: `Checkbox.test.tsx` lines 65 and 70.

### 不確定状態 / Indeterminate state — ○ 満たす / Met

- **日本語**: チェックボックスに選択可能な子要素があり、そのうち一部だけが選択されているときに、視覚的に示す。
- **English**: Visually display when the checkbox has children selectable elements and only some are selected.
- **調査結果**: `checked="indeterminate"` と MinusIcon（`Checkbox.test.tsx` 90行、story `Indeterminate`）。親子の連動は利用者が実装する。
- **Finding**: `checked="indeterminate"` and MinusIcon (`Checkbox.test.tsx` line 90, story `Indeterminate`). Parent-child synchronization is implemented by the consumer.

### チェックボックスグループ / Checkbox group — △ 一部 / Partial

- **日本語**: チェックボックスをグループ化し、複数の値を同時に扱える。
- **English**: Checkboxes can be grouped to work with multiple values at the same time.
- **調査結果**: `lv1/FieldSet` が legend 付きでまとめ、グループ全体のエラーも出せる。値を一括管理する CheckboxGroup コンポーネントは無い。
- **Finding**: `lv1/FieldSet` groups them with a legend and can also show an error for the whole group. There is no CheckboxGroup component that manages values collectively.

### キーボード対応 / Keyboard support — ○ 満たす / Met

- **日本語**: チェックボックスの選択は、キーボードで操作できるようにする。ネイティブ要素を使えば、この操作は自動的に得られる。
- **English**: Checkbox selections should be triggered with the keyboard. Using native elements for this should provide this kind of interaction automatically.
- **調査結果**: Radix Checkbox（`<button role="checkbox">`）を使用。ラベルのクリックでの切り替えはテストあり。キーボード操作そのもののテストは見つからなかった。
- **Finding**: It uses Radix Checkbox (`<button role="checkbox">`). Toggling by clicking the label is tested. No test for keyboard operation itself was found.

## Divider

### 方向 / Direction — ○ 満たす / Met

- **日本語**: 区切り線は、水平方向と垂直方向の両方のコンテンツのリストを区切れるようにする。
- **English**: Dividers should separate both horizontal and vertical lists of content.
- **調査結果**: `lv1/Separator/Separator.tsx` の `orientation`（horizontal/vertical）。`Separator.test.tsx` 6〜16行。
- **Finding**: `orientation` (horizontal/vertical) in `lv1/Separator/Separator.tsx`. `Separator.test.tsx` lines 6 to 16.

### アクセシビリティロール / Accessibility role — ○ 満たす / Met

- **日本語**: 区切り線がレイアウト上で装飾ではない役割を持つ場合は、その役割を支援技術が読み上げる。
- **English**: If the divider is playing a non-decorative role in the layout, its role should be announced by the assistive technologies.
- **調査結果**: `decorative` の既定は true（aria-hidden）で、false にすると `role="separator"` と `aria-orientation` を出す（`Separator.test.tsx` 19〜34行）。
- **Finding**: `decorative` defaults to true (aria-hidden). Setting it to false outputs `role="separator"` and `aria-orientation` (`Separator.test.tsx` lines 19 to 34).

## Dropdown

### コンテンツの構成 / Content composition — ○ 満たす / Met

- **日本語**: ドロップダウンは、コンテキストメニューやプロダクトのナビゲーションなどに使われる。コンテンツ領域は、他のコンポーネントを含むさまざまな種類のコンテンツに対応できる柔軟さが必要である。
- **English**: Dropdowns may be used for context menus, product navigation, and other purposes. Their content area should be flexible enough to support various types of content, including other components.
- **調査結果**: `lv1/DropdownMenu/DropdownMenu.tsx` に Item・CheckboxItem・RadioItem・Label・Separator・Sub がある。任意の要素を置ける `lv1/Popover` もある。
- **Finding**: `lv1/DropdownMenu/DropdownMenu.tsx` has Item, CheckboxItem, RadioItem, Label, Separator, and Sub. There is also `lv1/Popover`, which can hold arbitrary elements.

### ホバートリガー / Hover trigger — × 不足 / Missing

- **日本語**: ドロップダウンは、ホバーイベントでコンテンツを表示できるようにする。キーボードのユーザーには、トリガーにフォーカスしたときに同じ動作をさせる。
- **English**: Dropdown should support displaying its content on hover events. The same behavior should happen for keyboard users once its trigger gets focused.
- **調査結果**: `DropdownMenu`・`Popover` とも、クリックで開く（Popover の JSDoc）。ホバー・フォーカスで開く機能は無い（サブメニューのホバーを除く）。
- **Finding**: Both `DropdownMenu` and `Popover` open on click (Popover JSDoc). There is no opening on hover or focus (except for submenu hover).

### 動的な配置 / Dynamic positioning — ○ 満たす / Met

- **日本語**: ドロップダウンのコンテンツは、画面上のトリガー要素の現在位置に基づいて表示する。また、常にユーザーに見える状態に保つ。
- **English**: Dropdown content should be displayed based on the current position of the trigger element on the screen and always stay visible to the user.
- **調査結果**: `side`・`align`・`sideOffset`・`alignOffset` を渡す。Radix の衝突回避で画面内に収める（`DropdownMenu.tsx` 130〜147行、`DropdownMenu.stories.tsx`）。
- **Finding**: You pass `side`, `align`, `sideOffset`, and `alignOffset`. Radix collision avoidance keeps it within the screen (`DropdownMenu.tsx` lines 130 to 147, `DropdownMenu.stories.tsx`).

### レスポンシブ対応 / Responsiveness — △ 一部 / Partial

- **日本語**: ドロップダウンのコンテンツが画面に収まらない場合は、デスクトップと同様にモバイルでも調整する。
- **English**: Dropdown content should be adjusted if it doesn’t fit the screen the same way on mobile devices as on desktop.
- **調査結果**: `DropdownMenu.css` 87行・`Popover.css` 68行で `max-height` を利用可能な高さに合わせる。モバイル向けの別表示（ボトムシート等）は無い。
- **Finding**: `DropdownMenu.css` line 87 and `Popover.css` line 68 fit `max-height` to the available height. There is no separate mobile presentation (such as a bottom sheet).

### フォーカストラップ / Focus trapping — △ 一部 / Partial

- **日本語**: ドロップダウンのコンテンツを開いたら、フォーカスリングをコンテンツ領域の内側に移す。閉じたときは、トリガー要素へ戻す。
- **English**: Once dropdown content is opened, the focus ring should move inside its content area and return to the trigger element when closed.
- **調査結果**: DropdownMenu は Radix の既定（modal）で、開くとフォーカスが中に移り閉じるとトリガーに戻る。Popover は非 modal が既定（`modal` で切替）。フォーカスが戻ることを確かめるテストは Popover の `onCloseAutoFocus` のみで、DropdownMenu には見つからなかった。
- **Finding**: DropdownMenu relies on Radix's default behavior (modal): focus moves inside on open and returns to the trigger on close. Popover is non-modal by default (switchable with `modal`). The only test confirming that focus returns is the Popover `onCloseAutoFocus` test. None was found for DropdownMenu.

### キーボード操作 / Keyboard navigation — △ 一部 / Partial

- **日本語**: ドロップダウンは、キーボードと支援技術で操作できるようにする。ユーザーは、専用の閉じるアクションか、Tab キーでコンテンツ領域の外へ移動したときに、ドロップダウンを閉じられる。
- **English**: Dropdown should be accessible for keyboard and assistive technologies. Users should be able to close the dropdown using a separate close action, or once they tab outside the content area.
- **調査結果**: Radix 由来の矢印キー操作と Escape で閉じる機能（Popover のテスト 143行）。DropdownMenu の `DropdownMenu.test.tsx` にキーボード操作のテストは見つからなかった（interaction VRT は未確認）。
- **Finding**: Arrow-key navigation and closing with Escape come from Radix (Popover test, line 143). No keyboard test was found in `DropdownMenu.test.tsx` (interaction VRT was not checked).

## Icon

### 色 / Colors — ○ 満たす / Met

- **日本語**: アイコンは、デザインシステムのトークンにある色の値に対応する。また、親要素から色を継承することにも対応すると望ましい。
- **English**: Icons should support color values available in design system tokens. Additionally, it’s a good practice to support color inheritance from their parent element.
- **調査結果**: `src/variants/icon.ts` に13色（既定 `inherit` で `currentColor`）。`Icon.test.tsx` 34・41行。
- **Finding**: `src/variants/icon.ts` has 13 colors (default `inherit`, using `currentColor`). `Icon.test.tsx` lines 34 and 41.

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: アイコンには、プロダクト全体で統一した体験を出すため、あらかじめ定めた複数のサイズを用意する。サイズの値にタイポグラフィの組み合わせを使うと、テキストのサイズとそろえやすい。
- **English**: Icons should have several predefined sizes to provide a holistic experience across the product. Typography pairings may be used for these size values to ensure they align with the text sizes.
- **調査結果**: sm(16)・md(20)・lg(24)（`Icon.test.tsx` 18行）。文字サイズとの対応づけは明記されていない。
- **Finding**: sm (16), md (20), and lg (24) (`Icon.test.tsx` line 18). No mapping to text size is documented.

### インタラクティブ性 / Interactivity — ○ 満たす / Met

- **日本語**: アイコンは、ほとんどの場合、装飾要素として使われる。アイコンを操作可能にする場合は、ボタン、リンク、その他のインタラクティブなコンポーネントでその機能を実現する。
- **English**: Icons are used as decorative elements most of the time. If an icon is meant to be interactive – that functionality should be included using buttons, links, or other interactive components.
- **調査結果**: `lv1/Icon/Icon.tsx` は既定で `aria-hidden`、`aria-label` があるときだけ `role="img"`（`Icon.test.tsx` 52〜99行）。操作は Button 側に任せる設計。
- **Finding**: `lv1/Icon/Icon.tsx` is `aria-hidden` by default and gets `role="img"` only when `aria-label` is present (`Icon.test.tsx` lines 52 to 99). The design leaves interaction to Button.

## Image

### サイズ / Sizes — 該当なし / No such component

- **日本語**: 画像は、対応するサイズに柔軟であること。幅と高さへの対応に加えて、アスペクト比にも対応し、親要素に応じて比率を動的に拡縮できるようにする。
- **English**: Image should be flexible in terms of supported sizes. Besides just supporting width and height – add support for aspect ratio to scale its proportions based on the parent element dynamically.
- **調査結果**: コンポーネント自体が無い（`Avatar` の `<img>` は別物）。方針を示す ADR は無い。
- **Finding**: The component itself does not exist (the `<img>` in `Avatar` is a different thing). There is no ADR stating a policy.

### 画像のフォールバック / Image fallback — 該当なし / No such component

- **日本語**: 画像の URL が誤っているか未定義のときは、フォールバックを表示する。背景付きの空のボックス、アイコン、静的なプレースホルダー画像などが使える。
- **English**: Display a fallback when the image URL is incorrect or undefined. That can be an empty box with a background, an icon, or a static placeholder image.
- **調査結果**: コンポーネント自体が無い。Avatar 内にのみ類似の挙動がある。
- **Finding**: The component itself does not exist. Similar behavior exists only inside Avatar.

### 画面密度への対応 / Screen density support — 該当なし / No such component

- **日本語**: 画面密度に応じて、サイズの異なる複数の画像アセットを読み込めるようにし、適切なものをユーザーに配信する。
- **English**: Depending on the screen density, you should support loading multiple image assets of different sizes and serve the relevant one to the user.
- **調査結果**: コンポーネント自体が無い。
- **Finding**: The component itself does not exist.

### 代替テキスト / Alt text — 該当なし / No such component

- **日本語**: 画像が装飾ではない場合は、画像の内容を説明する代替テキストを提供する。
- **English**: When the image is non-decorative, it should provide an alt text describing the picture contents.
- **調査結果**: コンポーネント自体が無い。Avatar の `alt` 警告のみ別途ある。
- **Finding**: The component itself does not exist. Only the separate `alt` warning in Avatar exists.

## Link

### アイコンへの対応 / Icon support — ○ 満たす / Met

- **日本語**: リンクの目的を伝えるため、リンクの横にアイコンを使える。テキストラベルのないリンクの内部には、アイコンを使わない。
- **English**: An icon can be used next to the link to communicate the purpose of the link. Icons shouldn’t be used inside a link without a text label.
- **調査結果**: `Button/Button.tsx` の `icon` / `iconPosition` が link variant でも動き、`Button.test.tsx` L119 が検査している。
- **Finding**: `icon` / `iconPosition` in `Button/Button.tsx` also work with the link variant, and `Button.test.tsx` L119 tests this.

### 色 / Colors — × 不足 / Missing

- **日本語**: リンクは、プロダクト内でさまざまな役割を持つ。役割ごとに色をあらかじめ定めると、ユーザーが意味を理解しやすい。リンクはテキスト要素なので、他のテキストコンテンツと同様に、親要素で定義した色を自動的に継承できるようにする。
- **English**: Links may play various roles in your product, and having a predefined color for each role should help users understand their meaning. Since the link is a text element, it should be able to automatically inherit the color defined by its parent element, the same as other text content.
- **調査結果**: `Button/Button.css` L215 で `.st-btn--link` の色が `--color-foreground` 固定で、親の色を継承せず、役割別の色も無い。
- **Finding**: At `Button/Button.css` L215, the color of `.st-btn--link` is fixed to `--color-foreground`. It does not inherit the parent's color, and there are no role-specific colors.

### 無効状態 / Disabled state — △ 一部 / Partial

- **日本語**: リンクが操作できないことを見た目で示し、押せないようにする。
- **English**: Visually shows that the link is not interactive and restricts it from being pressed.
- **調査結果**: `Button.css` L239 に `:disabled` の見た目があるが、`asChild` で `<a>` にしたときの無効化は無く、link 専用テストも無い。
- **Finding**: `Button.css` L239 has a `:disabled` style, but there is no disabling when the button is rendered as an `<a>` via `asChild`, and no link-specific test.

### フォントの継承 / Font inheritance — ○ 満たす / Met

- **日本語**: リンクをテキスト要素の一部として使うとき、周囲のタイポグラフィのスタイルを継承できるようにする。
- **English**: Links should be able to inherit the typography styles when used as a part of the text element.
- **調査結果**: `Button.css` L215 で font-size・font-weight・line-height を `inherit` にしている（専用テストは無い）。
- **Finding**: `Button.css` L215 sets font-size, font-weight, and line-height to `inherit` (no dedicated test).

### 複数行の表示 / Multiline display — × 不足 / Missing

- **日本語**: 段落のテキスト内で使うとき、リンクは複数行にわたって表示できるようにする。テキストの流れを途切れさせない。
- **English**: When used inside a text paragraph, links should support multiline display without breaking the text flow.
- **調査結果**: `Button.css` L215 が `white-space: nowrap` なので、段落内で折り返せない。
- **Finding**: `Button.css` L215 sets `white-space: nowrap`, so the link cannot wrap within a paragraph.

### アクセシビリティのロール / Accessibility role — △ 一部 / Partial

- **日本語**: リンクは、ボタンまたはリンクのアクセシビリティロールを正しく読み上げる。ロールは、渡されたプロパティに基づいて自動的に決める。
- **English**: Links should correctly announce the button or link accessibility roles automatically resolve it based on the properties passed to it.
- **調査結果**: 既定は `<button>` で、`asChild` + `<a href>` のときだけ link ロールになる（`Button.test.tsx` L129）。props から自動で判定する仕組みは無い。
- **Finding**: The default element is `<button>`; it gets the link role only with `asChild` + `<a href>` (`Button.test.tsx` L129). Nothing detects the role automatically from props.

## List

### 並び順 / Order — 該当なし / No such component

- **日本語**: リスト項目には、箇条書き、番号付きなど、さまざまなスタイルと順序の種類を使える。
- **English**: List items can use bulleted, numbered, and other styles and types of ordering.
- **調査結果**: `lv1/` `lv2/` に List が無く、持たない方針を決めた ADR やルールも `docs/decisions/` と `.claude/rules/` に見つからなかった。
- **Finding**: There is no List in `lv1/` or `lv2/`, and no ADR or rule deciding not to have one was found in `docs/decisions/` or `.claude/rules/`.

### コンテンツ構成 / Content cmposition — 該当なし / No such component

- **日本語**: リスト項目のコンテンツ領域は、ほかのコンポーネントを含むさまざまな種類のコンテンツを入れられる柔軟さを持たせる。
- **English**: List item content areas should be flexible enough to support various types of content, including other components.
- **調査結果**: 同上。
- **Finding**: Same as above.

### アクセシビリティのロール / Accessibility role — 該当なし / No such component

- **日本語**: 支援技術が、正しいロールと表示されている項目数でリストを読み上げるようにする。
- **English**: Assistive technologies should announce lists with the correct role and number of items displayed.
- **調査結果**: 同上。
- **Finding**: Same as above.

## Loading indicator

### 色 / Colors — △ 一部 / Partial

- **日本語**: ローディングインジケーターは、さまざまなロールの要素の内側で使われることがある。その場合は、要素の配色に合わせる。
- **English**: Loading indicators might be used inside the elements with various roles and follow their color scheme.
- **調査結果**: `Spinner/Spinner.tsx` の `variant` は `default` と `inverted` の2種だけ（`Spinner.test.tsx` L74）。
- **Finding**: `variant` in `Spinner/Spinner.tsx` has only two values, `default` and `inverted` (`Spinner.test.tsx` L74).

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: ローディングインジケーターは、表示する領域の大きさに応じて、複数のサイズを用意できる。
- **English**: Loading indicators might provide multiple sizes, depending on the size of the areas where the loading indicator is rendered.
- **調査結果**: `size` prop があり、`Spinner.test.tsx` L58 と `Spinner.stories.tsx` の Sizes が検査・例示している。
- **Finding**: A `size` prop exists, verified by `Spinner.test.tsx` L58 and demonstrated by the Sizes story in `Spinner.stories.tsx`.

### 読み込み時間 / Loading duration — △ 一部 / Partial

- **日本語**: 待ち時間を判断できない場合がある。その場合は、読み込みが終わるかエラーが起きるまで、ローディングインジケーターを表示する。一方、読み込み完了までの残り時間を示したほうがよい場合もある。
- **English**: In some cases, the wait time can’t be determined. The loading indicator should be shown until the loading finishes or an error happens. In other cases, it’s better to indicate the time left until the loading is finished.
- **調査結果**: 終了まで回し続ける不確定表示だけで、残り時間を示す確定表示（進捗値）は無い。
- **Finding**: It is only an indeterminate indicator that keeps spinning until done; there is no determinate display (progress value) showing remaining time.

### モーションの軽減 / Reduced motion — × 不足 / Missing

- **日本語**: ローディングインジケーターは、システムのモーション設定に合わせる。モーションを減らす設定が有効なときは、アニメーションの速度を下げる。
- **English**: The loading indicator should be synced with the system motion settings and reduce its animation speed when reduced motion settings are turned on.
- **調査結果**: `Spinner/Spinner.css` に `prefers-reduced-motion` のルールが無く、Dialog・Skeleton などと違って対策が無い。
- **Finding**: `Spinner/Spinner.css` has no `prefers-reduced-motion` rule, unlike Dialog, Skeleton, and others, so there is no handling for it.

### アクセシビリティラベル / Accessibility label — ○ 満たす / Met

- **日本語**: ローディングインジケーターを単独で使う場合は、読み込み中のコンテンツ領域を説明するアクセシビリティラベルを付ける。
- **English**: If the loading indicator is standalone – provide an accessibility label for the content area it’s loading.
- **調査結果**: `role="status"` と視覚的に隠した `label`（既定 `Loading`）を持ち、`Spinner.test.tsx` L6・L20・L27 が検査している。
- **Finding**: It has `role="status"` and a visually hidden `label` (default `Loading`), verified by `Spinner.test.tsx` L6, L20, and L27.

## Modal

### コンテンツ構成 / Content composition — ○ 満たす / Met

- **日本語**: メインのコンテンツ領域は、ほかのコンポーネントを含むさまざまな種類のコンテンツを入れられる柔軟さを持たせる。
- **English**: The main content area should be flexible enough to support various types of content, including other components.
- **調査結果**: `Dialog/Dialog.tsx` の `children` が本文領域（`.st-dialog__body`）に入り、`Dialog.test.tsx` L51 と LongContent ストーリーがある。
- **Finding**: `children` of `Dialog/Dialog.tsx` go into the body area (`.st-dialog__body`), covered by `Dialog.test.tsx` L51 and the LongContent story.

### 補助アクション / Supplementary actions — ○ 満たす / Met

- **日本語**: モーダル内のコンテンツは操作を伴うことがあるため、アクション要素の領域が必要になる。この領域は、通常はモーダルコンテナーの下部に置く。
- **English**: Since content in the modal may be actionable, it’s essential to have an area for action elements. This area is usually located at the bottom of the modal container.
- **調査結果**: `actionButton` / `cancelButton` / `subActionButton` のフッター領域があり、`Dialog.test.tsx` L99〜L150 が検査している。
- **Finding**: There is a footer area for `actionButton` / `cancelButton` / `subActionButton`, verified by `Dialog.test.tsx` L99 to L150.

### 閉じるアクション / Close action — ○ 満たす / Met

- **日本語**: モーダルは開いている間、背後のコンテンツを操作できなくする。そのため、わかりやすい閉じ方を用意する。専用の閉じるボタンでも、補助アクションの一つでもよい。
- **English**: Modals should provide a straightforward way to close, as they block content when open. This may be either a separate close button or one of the supplementary actions.
- **調査結果**: 右上の閉じるボタン（`isCloseButtonVisible`）と cancel があり、`Dialog.test.tsx` L152〜L168 が検査している。
- **Finding**: There is a close button at the top right (`isCloseButtonVisible`) and a cancel button, verified by `Dialog.test.tsx` L152 to L168.

### 配置 / Positioning — × 不足 / Missing

- **日本語**: モーダルは、画面の中央に配置するか、画面のどちらかの端からスライドするシートとして表示できる。
- **English**: Modals can be positioned in the center of the screen or displayed as sliding sheets on either side of the screen.
- **調査結果**: `Dialog.css` は画面中央配置だけで、左右のスライドシート用の prop もスタイルも無い。
- **Finding**: `Dialog.css` only centers the dialog on the screen; there is no prop or style for left or right slide sheets.

### サイズ / Sizes — × 不足 / Missing

- **日本語**: 表示するコンテンツに応じて、モーダルの高さと幅を変えられるようにする。
- **English**: Provide support for changing the modal height and width based on the content you display.
- **調査結果**: `Dialog.css` L79〜L85 が幅 `max-width: 28rem` と高さの上限を固定していて、サイズ指定の prop が無い。
- **Finding**: `Dialog.css` L79 to L85 fixes the width at `max-width: 28rem` and sets a height cap, and there is no prop for specifying size.

### フォーカストラップ / Focus trapping — ○ 満たす / Met

- **日本語**: モーダルが開いたら、ユーザーのフォーカスを最初のフォーカス可能な要素に移し、モーダルの内側に留める。モーダルが閉じたら、フォーカスを直前にアクティブだった要素に戻す。
- **English**: When the modal gets opened, the user focus should move to the first focusable element and stay trapped inside it. When the modal is closed, the focus should return to the last active element.
- **調査結果**: Radix Dialog のフォーカス閉じ込めと復帰に依存し、`Dialog.tsx` はフッターの DOM 順で最初のフォーカス先を主ボタンにしている。専用テストは無い（Radix 任せ）。
- **Finding**: It depends on Radix Dialog's focus trap and focus restoration, and `Dialog.tsx` makes the primary button the first focus target by its DOM order in the footer. There is no dedicated test (it relies on Radix's default behavior).

### キーボード操作 / Keyboard navigation — ○ 満たす / Met

- **日本語**: Esc キーを押してモーダルを閉じられるようにする。また、モーダルコンテナー内のフォーカス可能な要素すべてに、キーボード操作で到達できるようにする。
- **English**: It should be possible to close a modal by pressing the Esc key, and all the focusable elements inside the modal container should be accessible with keyboard navigation.
- **調査結果**: `Dialog.test.tsx` L217 が Esc で閉じることを、L196・L204 が読み込み中は閉じないことを検査している。
- **Finding**: `Dialog.test.tsx` L217 verifies closing with Esc, and L196 and L204 verify that it does not close while loading.

### タイトルとサブタイトルによるラベル付け / Title and subtitle labeling — ○ 満たす / Met

- **日本語**: モーダルには正しいアクセシビリティロールを使い、タイトルとサブタイトルの要素でラベル付けする。表示されるタイトルやサブタイトルがない場合は、代わりにアクセシビリティラベルを使える。
- **English**: Modals should use the correct accessibility role, and they should be labeled by the title and subtitle elements. If there is no visible title or subtitle, it may use an accessibility label instead.
- **調査結果**: 必須の `title` と任意の `description` が Radix の Title / Description になり、`Dialog.test.tsx` L384 が名前付きの dialog ロールを検査している。
- **Finding**: The required `title` and optional `description` become Radix's Title / Description, and `Dialog.test.tsx` L384 verifies a dialog role with an accessible name.

## Pagination

### 選択中のページの状態 / Selected page state — 該当なし / No such component

- **日本語**: リスト内の選択中のページを視覚的に強調し、操作できないようにする。
- **English**: Visually highlight the selected page in the list and make it non-interactive.
- **調査結果**: Pagination コンポーネント自体が無い。方針の ADR は無いが、`src/components/lv1/Table/Table.tsx` L43 と `src/docs/DataTable.stories.tsx` L180 が「ページネーションの論理は持たず、TanStack Table など利用側で組む」と書いている。
- **Finding**: There is no Pagination component itself. No ADR states the policy, but `src/components/lv1/Table/Table.tsx` L43 and `src/docs/DataTable.stories.tsx` L180 say that it has no pagination logic and that consumers build it with something like TanStack Table.

### ページの表示範囲 / Page display ranges — 該当なし / No such component

- **日本語**: 選択中のページの前後に表示するページの範囲を定める。表示するページ数を限定できる。また、1ページずつ移動するより速く移動できる。
- **English**: Define the ranges for pages rendered around the selected page. It helps render only a limited number of pages but lets the users navigate faster than moving by 1 page at a time.
- **調査結果**: 同上。
- **Finding**: Same as above.

### 1ページあたりの項目数 / Amount of items per page — 該当なし / No such component

- **日本語**: ページに表示するページ分割された項目の数を選べるようにする。
- **English**: Provide an option to select the number of paginated items displayed on the page.
- **調査結果**: 同上。
- **Finding**: Same as above.

### 総ページ数が不明な場合 / Indeterminate amount of pages — 該当なし / No such component

- **日本語**: 利用できるページの総数を事前に把握できない場合は、別の表示モードを使い、ページを1つずつ移動できるようにする。
- **English**: When you don’t know the total number of available pages beforehand, use a different display mode to navigate pages individually.
- **調査結果**: 同上。
- **Finding**: Same as above.

### ページ全体のラベルの読み上げ / Full page label announcements — 該当なし / No such component

- **日本語**: ページネーションは、番号だけを文脈なしに読み上げるのではなく、各ページに明確で動的なラベルを付けて支援技術に伝える。
- **English**: Pagination should provide clear, dynamic labels for each page for assistive technologies instead of just announcing the number without context.
- **調査結果**: 同上。
- **Finding**: Same as above.

### 状態の読み上げ / State announcement — 該当なし / No such component

- **日本語**: 選択中のページにフォーカスが移ったとき、ページネーションはそのことを読み上げる。
- **English**: Pagination should announce when a selected page is focused.
- **調査結果**: 同上。
- **Finding**: Same as above.

## Progress bar

### ラベル / Label — 該当なし / No such component

- **日本語**: プログレスバーが何の進捗を表すかを説明するラベルを、視覚的に表示できるようにする。
- **English**: Provide support for visually displaying a label explaining what a progress bar is responsible for.
- **調査結果**: Progress コンポーネントが無く、`src/` `docs/` `.claude/rules/` のどこにも進捗バーの記述や方針の ADR が無い。
- **Finding**: There is no Progress component, and nothing in `src/`, `docs/`, or `.claude/rules/` mentions a progress bar or an ADR on the policy.

### サイズ / Sizes — 該当なし / No such component

- **日本語**: ローディングインジケーターは、表示する領域の大きさに応じて、複数のサイズを用意できる。
- **English**: Loading indicators might provide multiple sizes, depending on the size of the areas where the loading indicator is rendered.
- **調査結果**: 同上。
- **Finding**: Same as above.

### 所要時間 / Duration — 該当なし / No such component

- **日本語**: 待ち時間を判断できない場合がある。その場合は、読み込みが終わるかエラーが起きるまで、ローディングインジケーターを表示する。一方、読み込み完了までの残り時間を示したほうがよい場合もある。
- **English**: In some cases, the wait time can’t be determined. The loading indicator should be shown until the loading finishes or an error happens. In other cases, it’s better to indicate the time left until the loading is complete.
- **調査結果**: 同上。
- **Finding**: Same as above.

### アクセシビリティラベル / Accessibility label — 該当なし / No such component

- **日本語**: インターフェース上にラベルを表示できない場合に備えて、アクセシビリティラベルを追加できるようにする。
- **English**: Provide support for adding an accessibility label in case you can’t display a label in the interface.
- **調査結果**: 同上。
- **Finding**: Same as above.

## Input radio

### ラベル / Label — ○ 満たす / Met

- **日本語**: ラジオのフィールドに関連付けたテキストラベルを用意する。ラベルをクリックしたときも、選択が切り替わるようにする。ラベルをページに表示しない場合も、支援技術がラベルを読み上げるようにする。
- **English**: There should be a text label linked with the radio field. Clicking the label should also trigger the checkbox selection. If the label is not rendered on the page, assistive technologies should still announce it.
- **調査結果**: `label` prop が `<label htmlFor>` で結ばれ（`Radio.test.tsx` L150）、ラベル無しでも `aria-label` を渡せる。
- **Finding**: The `label` prop is linked through `<label htmlFor>` (`Radio.test.tsx` L150), and `aria-label` can be passed when there is no label.

### 選択状態 / Checked state — ○ 満たす / Met

- **日本語**: ラジオが選択され、フォーム送信に使われることを示す。
- **English**: Display when the radio gets selected and is used for the form submission.
- **調査結果**: `Radio.test.tsx` L28・L130 が選択状態とインジケーターを検査している。
- **Finding**: `Radio.test.tsx` L28 and L130 verify the selected state and the indicator.

### エラー状態 / Error state — ○ 満たす / Met

- **日本語**: フォームの検証で、エラーがラジオのフィールドに関係するときに、エラー状態を使う。フィールドの色を変えるだけでなく、必ずテキストでもエラーを示す。
- **English**: Use an error state for form validation when the error is related to the radio field. Always use a text error along with a different field color.
- **調査結果**: `isError` が `aria-invalid` と色に反映され（`Radio.test.tsx` L69）、文言は `Field` の `error` で出せる。
- **Finding**: `isError` is reflected in `aria-invalid` and in color (`Radio.test.tsx` L69), and the message text can be shown with the `error` of `Field`.

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: 無効状態を使い、ラジオの操作を防ぐ。また、送信されるフォームの値から、その値を除く。
- **English**: Use a disabled state to prevent radio interactions and remove its value from the submitted form values.
- **調査結果**: グループと個別の `disabled` があり（`Radio.test.tsx` L57・L173）、値は Radix の隠し input 経由で送信から外れる（フォーム送信の検査は無い）。
- **Finding**: `disabled` exists on both the group and individual radios (`Radio.test.tsx` L57 and L173), and the value is excluded from submission via Radix's hidden input (form submission is not tested).

### ラジオグループ / Radio group — ○ 満たす / Met

- **日本語**: ラジオボタンは必ずグループとして使う。一つを選択したあとで、選択が固定されてしまうのを避けるためである。
- **English**: Radio buttons are always used as a group to avoid locking the selection after one of the radio buttons is checked.
- **調査結果**: `RadioGroup` が必須の入れ物で、`Radio.test.tsx` L28 が単一選択を検査している。
- **Finding**: `RadioGroup` is a required container, and `Radio.test.tsx` L28 verifies single selection.

### キーボード対応 / Keyboard support — ○ 満たす / Met

- **日本語**: ラジオの選択をキーボードで操作できるようにする。ネイティブ要素を使えば、この操作は自動的に提供される。
- **English**: Radio selection should be triggered with the keyboard. Using native elements for this should provide this kind of interaction automatically.
- **調査結果**: Radix RadioGroup の矢印キー操作に依存する。専用テストは無い（Radix 任せ）。
- **Finding**: It depends on the arrow-key behavior of Radix RadioGroup. There is no dedicated test (it relies on Radix's default behavior).

## Select

### ラベル / Label — ○ 満たす / Met

- **日本語**: セレクトのフィールドに関連付けたテキストラベルは、ユーザーに追加の文脈を示せる。ラベルをクリックしたときも、セレクトのドロップダウンが開くようにする。
- **English**: Text labels linked with the Select field can provide users with additional context. Clicking the label should also trigger the select dropdown.
- **調査結果**: `Field` の label が trigger に `htmlFor` で結ばれ、`Field.test.tsx` L418 が名前を検査している。
- **Finding**: The label of `Field` is linked to the trigger with `htmlFor`, and `Field.test.tsx` L418 verifies the name.

### エラー状態 / Error state — △ 一部 / Partial

- **日本語**: フォームの検証で、エラーがセレクトだけに関係するときに、エラー状態を使う。アクセシビリティを高めるため、エラーアイコンも追加で表示する。
- **English**: Use an error state for form validation when the error is related to the select only. Display an additional error icon for better accessibility.
- **調査結果**: `isError` が `aria-invalid` と枠線に反映される（`Select.test.tsx` L98）。しかしエラーアイコンは無く、`Field` のエラー文言にもアイコンが無い。
- **Finding**: `isError` is reflected in `aria-invalid` and the border (`Select.test.tsx` L98). However, there is no error icon, and the error message of `Field` has no icon either.

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: 無効状態を使い、セレクトの操作を防ぐ。また、送信されるフォームの値から、その値を除く。
- **English**: Use the disabled state to prevent Select interactions and remove its value from the submitted form values.
- **調査結果**: `Select.test.tsx` L114 が trigger の無効化を、L140 が項目の無効化を検査している。
- **Finding**: `Select.test.tsx` L114 verifies disabling the trigger, and L140 verifies disabling an item.

### プレースホルダー / Placeholder — △ 一部 / Partial

- **日本語**: 値が選択されていないときは、プレースホルダーの値を表示する。同じプレースホルダーの値を使って、セレクトの値を初期状態に戻せるようにもできる。
- **English**: When no value is selected – display a placeholder value. You can use the same placeholder value to let users reset the select value back to the default.
- **調査結果**: `SelectValue` の `placeholder` はある（`Select.test.tsx` L44）。選択を既定値に戻す手段は実装・テストとも見つからなかった。
- **Finding**: `SelectValue` has a `placeholder` (`Select.test.tsx` L44). No way to reset the selection to the default value was found in the implementation or the tests.

### ヘルパーテキスト / Helper text — ○ 満たす / Met

- **日本語**: セレクトの目的と、選択に関する要件について、ユーザーに追加の文脈を示す。
- **English**: Provide users with additional context about the select purpose and the requirements for the selection.
- **調査結果**: `Field` の `description` が `aria-describedby` で trigger に結ばれる（`Select.test.tsx` L185）。
- **Finding**: The `description` of `Field` is linked to the trigger with `aria-describedby` (`Select.test.tsx` L185).

### アイコン対応 / Icon support — × 不足 / Missing

- **日本語**: フィールドの先頭にアイコンを表示する領域を追加する。セレクトというコンポーネントの目的や、選択した値を伝えるために使う。
- **English**: Add an area for displaying an icon at the start of the field to communicate the purpose of the Select as a component or the selected value.
- **調査結果**: `Select/Select.tsx` に先頭アイコンの prop や領域が無い（`ChevronDown` が右端に固定）。
- **Finding**: `Select/Select.tsx` has no prop or area for a leading icon (`ChevronDown` is fixed at the right end).

### プレフィックス / Prefix — × 不足 / Missing

- **日本語**: カスタムコンテンツを表示する領域を追加し、ユーザーにとって選択の文脈をわかりやすくする。たとえば、国番号の選択で国旗を表示できる。
- **English**: Add an area for custom content to make the selection more contextual for the user. For example, you can display country flags in your country code selection.
- **調査結果**: 同上。専用の prefix 領域が無い。
- **Finding**: Same as above. There is no dedicated prefix area.

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: セレクトを使う場所に応じて、複数のサイズを用意できる。たとえば、アプリケーションの密度の高い領域では、小さいサイズを使える。
- **English**: Depending on where select is going to be used, it can come in multiple sizes. For example, you can use the small size for dense areas of your application.
- **調査結果**: `size`（sm / md / lg）があり、`Select.test.tsx` L83 と Sizes ストーリーがある。
- **Finding**: `size` (sm / md / lg) exists, with `Select.test.tsx` L83 and a Sizes story.

### アクセシビリティラベル / Accessibility label — ○ 満たす / Met

- **日本語**: セレクトに視覚的なテキストラベルを付けない場合も、コンポーネントの目的を説明するアクセシビリティラベルを必ず付ける。
- **English**: In case you don’t provide a visual text label for select, make sure to provide an accessibility label still describing the purpose of the component.
- **調査結果**: `SelectTrigger` の TSDoc が `aria-label` での命名を案内し、`aria-label` は `...props` で渡る。`aria-label` 単独のテストは無い。
- **Finding**: The TSDoc of `SelectTrigger` directs users to name it with `aria-label`, and `aria-label` passes through `...props`. There is no test for `aria-label` alone.

## Skeleton

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: スケルトンは、デザインシステムにあるさまざまなサイズのコンポーネントに合わせられるようにする。データの読み込み後に、不要なレイアウトのずれが起きるのを避けるためである。
- **English**: Skeleton should be able to match components of various sizes available in your design system to avoid unnecessary layout shifts once data is loaded.
- **調査結果**: 幅と高さを `className` で指定する設計（`Skeleton/Skeleton.tsx` の TSDoc）。`Skeleton.stories.tsx` の Text で例示している。
- **Finding**: The design specifies width and height through `className` (TSDoc in `Skeleton/Skeleton.tsx`). The Text story in `Skeleton.stories.tsx` demonstrates it.

### 形状 / Shapes — ○ 満たす / Met

- **日本語**: スケルトンは、デザインシステムにあるさまざまな形状のコンポーネントに合わせられるようにする。読み込み中の状態を、実際のコンポーネントのレイアウトとそろえるためである。
- **English**: Skeleton should be able to match components of various shapes available in your design system to keep the loading state aligned with the actual components' layout.
- **調査結果**: `rounded-*` などの `className` で形を変える設計で、`Skeleton.stories.tsx` の Shapes で例示している。
- **Finding**: The design changes the shape through a `className` such as `rounded-*`, and the Shapes story in `Skeleton.stories.tsx` demonstrates it.

### 組み合わせ / Composition — ○ 満たす / Met

- **日本語**: 単純なスケルトンを組み合わせて、より複雑なレイアウトを作れる。アプリケーションのインターフェースとスケルトンを1対1で対応させる必要はない。
- **English**: You can compose simple skeletons into more advanced layouts. You don’t have to 1:1 map your application interface with skeletons.
- **調査結果**: `Skeleton.stories.tsx` の Card が複数の Skeleton を組み合わせた例になっている。
- **Finding**: The Card story in `Skeleton.stories.tsx` is an example that combines multiple Skeletons.

### モーションの軽減 / Reduced motion — ○ 満たす / Met

- **日本語**: モーションを減らすユーザー設定に合わせて、アニメーションを抑えるか、完全に取り除く。
- **English**: Reduce or altogether remove the animation for the reduced motion user preference.
- **調査結果**: `Skeleton/Skeleton.css` L64 の `prefers-reduced-motion: reduce` でアニメーションを止める。ブラウザでの検査（VRT）は無い。
- **Finding**: `prefers-reduced-motion: reduce` at `Skeleton/Skeleton.css` L64 stops the animation. There is no browser-based verification (VRT).

## Switch

### ラベル / Label — ○ 満たす / Met

- **日本語**: スイッチに関連付けたテキストラベルを用意する。ラベルをクリックしたときも、スイッチが切り替わるようにする。ラベルをページに表示しない場合も、支援技術がラベルを読み上げるようにする。
- **English**: There should be a text label linked with the switch. Clicking the label should also trigger the switch selection. If the label is not rendered on the page, assistive technologies should still announce it.
- **調査結果**: `label` が `htmlFor` で結ばれ、`Switch.test.tsx` L26・L97 がラベルのクリックで切り替わることを検査している。
- **Finding**: `label` is linked with `htmlFor`, and `Switch.test.tsx` L26 and L97 verify that clicking the label toggles the switch.

### オン状態 / Checked state — ○ 満たす / Met

- **日本語**: スイッチが選択され、その先の機能が有効になったことを示す。スイッチは、選択した時点ですぐにデータを更新する用途によく使われる。
- **English**: Display when the switch gets selected and activates the underlying functionality. Often, a switch is used to immediately update the data after it’s selected.
- **調査結果**: `checked` / `defaultChecked` / `onCheckedChange` があり、`Switch.test.tsx` L77〜L95 が検査している。
- **Finding**: `checked` / `defaultChecked` / `onCheckedChange` exist, verified by `Switch.test.tsx` L77 to L95.

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: 無効状態を使い、スイッチの操作を防ぐ。
- **English**: Use a disabled state to prevent switch interactions.
- **調査結果**: `Switch.test.tsx` L62・L67 が無効化と、無効時にコールバックが呼ばれないことを検査している。
- **Finding**: `Switch.test.tsx` L62 and L67 verify disabling and that the callback is not called while disabled.

### キーボード操作 / Keyboard navigation — ○ 満たす / Met

- **日本語**: スイッチの切り替えをキーボードで操作できるようにする。ネイティブ要素を使えば、この操作は自動的に提供される。
- **English**: Switch selection should be triggered with the keyboard. Using native elements for this should provide this kind of interaction automatically.
- **調査結果**: Radix Switch（button ロール）のキー操作に依存する。専用テストは無い（Radix 任せ）。
- **Finding**: It depends on the keyboard behavior of Radix Switch (button role). There is no dedicated test (it relies on Radix's default behavior).

### アクセシビリティラベル / Accessibility label — ○ 満たす / Met

- **日本語**: スイッチに視覚的なテキストラベルを付けない場合も、コンポーネントの目的を説明するアクセシビリティラベルを必ず付ける。
- **English**: In case you don’t provide a visual text label for Switch, make sure to provide an accessibility label still describing the purpose of the component.
- **調査結果**: `Switch.test.tsx` L342 が明示した `aria-label` を、L323 が Field のラベルによる命名を検査している。
- **Finding**: `Switch.test.tsx` L342 verifies an explicit `aria-label`, and L323 verifies naming through the Field label.

## Tabs

### コンテンツ構成 / Content composition — ○ 満たす / Met

- **日本語**: コンテンツ領域は、ほかのコンポーネントを含むさまざまな種類のコンテンツを入れられる柔軟さを持たせる。
- **English**: Content area should be flexible enough to support various types of content, including other components.
- **調査結果**: `TabsContent` が任意の `children` を受け、`Tabs.test.tsx` L102 がパネルの切り替えを検査している。
- **Finding**: `TabsContent` accepts arbitrary `children`, and `Tabs.test.tsx` L102 verifies panel switching.

### バリアント / Variants — × 不足 / Missing

- **日本語**: タブは、表示される場面の違いに対応するため、複数のバリアントを用意できる。たとえば、ページに直接置くときはピル型にし、カードの内側に置くときは下線付きのバリアントにする。
- **English**: To support different rendering contexts, tabs might support multiple variants. For example, they might be rendered as pills when used directly on the page while using an underlined variant for tabs rendered inside cards.
- **調査結果**: `Tabs/Tabs.css` L20 に「variant 軸は無い。line 型に確定（#44）」とあり、pill など他の見た目は無い。
- **Finding**: `Tabs/Tabs.css` L20 says "There is no variant axis. Fixed to the line style (#44)", and there are no other looks such as pill.

### 選択状態 / Selected state — ○ 満たす / Met

- **日本語**: タブは常にいずれかのパネルのコンテンツを表示する。そのため、タブのトリガーのうち一つを常に選択状態にし、視覚的に強調する。
- **English**: Since tabs always display the content from one of their panels, one of the tab triggers should always be selected and highlighted visually.
- **調査結果**: `defaultValue` / `value` で常に1つ選ばれ、`Tabs.test.tsx` L35 が既定パネルの表示を検査している。
- **Finding**: One tab is always selected via `defaultValue` / `value`, and `Tabs.test.tsx` L35 verifies that the default panel is shown.

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: タブのトリガーを無効にして、特定のタブパネルへの切り替えを防げる。
- **English**: Tab triggers can be disabled to prevent users from switching to a specific tab panel.
- **調査結果**: `Tabs.test.tsx` L129 が無効なタブを操作できないことを検査し、DisabledTab ストーリーがある。
- **Finding**: `Tabs.test.tsx` L129 verifies that a disabled tab cannot be operated, and there is a DisabledTab story.

### アイコン対応 / Icon support — ○ 満たす / Met

- **日本語**: 各タブの意味をわかりやすく示すため、タブのトリガーのテキストの横にアイコンを表示できる。
- **English**: To better illustrate the meaning of each tab, you can display an icon next to the tab trigger text.
- **調査結果**: `TabsTrigger` の `icon` prop があり、`Tabs.test.tsx` L81 が検査している。
- **Finding**: `TabsTrigger` has an `icon` prop, and `Tabs.test.tsx` L81 verifies it.

### 等幅レイアウト / Equal width layout — × 不足 / Missing

- **日本語**: 親コンテナーの幅いっぱいに広げて使うときは、タブのトリガーを引き伸ばし、横方向の幅を均等にできる。
- **English**: When used to take the entire width of the parent container, tab triggers can be stretched to take equal horizontal space.
- **調査結果**: `Tabs.tsx` / `Tabs.css` に、タブを親の幅に均等に広げる prop も修飾クラスも見つからなかった。
- **Finding**: No prop or modifier class that stretches the tabs evenly across the parent's width was found in `Tabs.tsx` / `Tabs.css`.

### キーボード対応 / Keyboard support — ○ 満たす / Met

- **日本語**: キーボードでタブを操作するときは、矢印キーで前後のパネルに切り替えられるようにする。Home キーと End キーでは、それぞれ最初と最後のパネルに選択を移す。
- **English**: When interacting with tabs using the keyboard, they should support arrow navigation to switch between the previous and next panels. The Home and End buttons should also move the selection to the first and last panels, respectively.
- **調査結果**: Radix Tabs の矢印・Home・End 操作で、`Tabs.vrt.spec.ts` L77 が ArrowRight を検査している。Home と End は Radix 任せ。
- **Finding**: It uses Radix Tabs' arrow, Home, and End key handling, and `Tabs.vrt.spec.ts` L77 verifies ArrowRight. Home and End rely on Radix's default behavior.

## Text area

### ラベル / Label — ○ 満たす / Met

- **日本語**: テキストエリアに関連付けたテキストラベルは、ユーザーに追加の文脈を示せる。ラベルをクリックしたときは、フィールドにフォーカスを移す。
- **English**: Text labels linked with the text area can provide users with additional context. Clicking the label should move the focus to the field.
- **調査結果**: `Field` の label が `htmlFor` で結ばれ、`Field.test.tsx` L407 が名前を検査している。
- **Finding**: The label of `Field` is linked with `htmlFor`, and `Field.test.tsx` L407 verifies the name.

### エラー状態 / Error state — ○ 満たす / Met

- **日本語**: フォームの検証で、エラーがテキストエリアだけに関係するときに、エラー状態を使う。
- **English**: Use an error state for form validation when the error is related only to the Text area.
- **調査結果**: `isError` が `aria-invalid` に反映され（`Textarea.test.tsx` L45）、Field のエラーも引き継ぐ（L113）。
- **Finding**: `isError` is reflected in `aria-invalid` (`Textarea.test.tsx` L45), and it also inherits the Field's error (L113).

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: 無効状態を使い、テキストエリアの操作を防ぐ。また、送信されるフォームの値から、その値を除く。
- **English**: Use a disabled state to prevent text area interactions and remove its value from the submitted form values.
- **調査結果**: `Textarea.test.tsx` L57 が無効化を、L122 が Field からの継承を検査している。
- **Finding**: `Textarea.test.tsx` L57 verifies disabling, and L122 verifies inheritance from Field.

### プレースホルダー / Placeholder — ○ 満たす / Met

- **日本語**: テキストエリアの値が空のときは、プレースホルダーの値を表示する。ラベルの代わりに使わないようにする。
- **English**: When the text area value is empty – display a placeholder value. Make sure that it’s not used instead of the label.
- **調査結果**: `Textarea.test.tsx` L14 がプレースホルダーの表示を検査している。
- **Finding**: `Textarea.test.tsx` L14 verifies that the placeholder is displayed.

### ヘルパーテキスト / Helper text — ○ 満たす / Met

- **日本語**: テキストエリアの目的と、入力する値に関する要件について、ユーザーに追加の文脈を示す。
- **English**: Provide users with additional context about the Text area purpose and the requirements for the expected value.
- **調査結果**: Field の `description` が `aria-describedby` で結ばれる（`Textarea.test.tsx` L131）。
- **Finding**: The Field's `description` is linked with `aria-describedby` (`Textarea.test.tsx` L131).

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: テキストエリアを使う場所に応じて、複数のサイズを用意できる。たとえば、マーケティングページのフォームでは、大きいサイズを使える。
- **English**: Depending on where the text area will be used, it can come in multiple sizes. For example, you can use the large size for the forms on marketing pages.
- **調査結果**: `size` があり、`Textarea.test.tsx` L30 と Sizes ストーリーがある。
- **Finding**: `size` exists, with `Textarea.test.tsx` L30 and a Sizes story.

### アクセシビリティラベル / Accessibility label — ○ 満たす / Met

- **日本語**: テキストエリアに視覚的なテキストラベルを付けない場合も、コンポーネントの目的を説明するアクセシビリティラベルを必ず付ける。
- **English**: In case you don’t provide a visual text label for the text area, make sure to provide an accessibility label still describing the purpose of the component.
- **調査結果**: ネイティブの `aria-label` を渡せ、Field のラベルが無くても名前を付けられる。`aria-label` 単独のテストは無い。
- **Finding**: The native `aria-label` can be passed, so a name can be given even without a Field label. There is no test for `aria-label` alone.

## Text field

### ラベル / Label — ○ 満たす / Met

- **日本語**: テキストフィールドに関連付けたテキストラベルは、ユーザーに追加の文脈を示せる。ラベルをクリックしたときは、フィールドにフォーカスを移す。
- **English**: Text labels linked with the text field can provide users with additional context. Clicking the label should move the focus to the field.
- **調査結果**: `Field` の label が `htmlFor` で結ばれ（`Field.test.tsx` L204・L396）、クリックで入力にフォーカスが移る。
- **Finding**: The label of `Field` is linked with `htmlFor` (`Field.test.tsx` L204 and L396), and clicking it moves focus to the input.

### エラー状態 / Error state — ○ 満たす / Met

- **日本語**: フォームの検証で、エラーがテキストフィールドだけに関係するときに、エラー状態を使う。
- **English**: Use an error state for form validation when the error is related only to the text field.
- **調査結果**: `Input.test.tsx` L51 が `aria-invalid` を、L198 が Field のエラーの継承を検査している。
- **Finding**: `Input.test.tsx` L51 verifies `aria-invalid`, and L198 verifies inheritance of the Field's error.

### 無効状態 / Disabled state — ○ 満たす / Met

- **日本語**: 無効状態を使い、テキストフィールドの操作を防ぐ。また、送信されるフォームの値から、その値を除く。
- **English**: Use a disabled state to prevent text field interactions and remove its value from the submitted form values.
- **調査結果**: `Input.test.tsx` L63・L68・L207 が無効化を検査している。
- **Finding**: `Input.test.tsx` L63, L68, and L207 verify disabling.

### プレースホルダー / Placeholder — ○ 満たす / Met

- **日本語**: テキストフィールドの値が空のときは、プレースホルダーの値を表示する。ラベルの代わりに使わないようにする。
- **English**: When the text field value is empty – display a placeholder value. Make sure that it’s not used instead of the label.
- **調査結果**: `Input.test.tsx` L15 がプレースホルダーの表示を検査している。
- **Finding**: `Input.test.tsx` L15 verifies that the placeholder is displayed.

### ヘルパーテキスト / Helper text — ○ 満たす / Met

- **日本語**: テキストフィールドの目的と、入力する値に関する要件について、ユーザーに追加の文脈を示す。
- **English**: Provide users with additional context about the text field purpose and the requirements for the expected value.
- **調査結果**: Field の `description` が `aria-describedby` で結ばれる（`Input.test.tsx` L216）。
- **Finding**: The Field's `description` is linked with `aria-describedby` (`Input.test.tsx` L216).

### アイコン対応 / Icon support — ○ 満たす / Met

- **日本語**: フィールドの先頭にアイコンを表示する領域を追加する。テキストフィールドというコンポーネントの目的や、フィールドの値を伝えるために使う。
- **English**: Add an area for displaying an icon at the start of the field to communicate the purpose of the text field as a component or the field value.
- **調査結果**: `Input/Input.tsx` の `iconLeft` / `iconRight` があり、`Input.test.tsx` L146 と WithIcons ストーリーがある。
- **Finding**: `Input/Input.tsx` has `iconLeft` / `iconRight`, with `Input.test.tsx` L146 and a WithIcons story.

### プレフィックスとサフィックス / Prefix / Suffix — △ 一部 / Partial

- **日本語**: カスタムコンテンツを表示する領域を追加し、ユーザーにとって選択の文脈をわかりやすくする。たとえば、クレジットカード番号のテキストフィールドで、決済ブランドを表示できる。
- **English**: Add an area for custom content to make the selection more contextual for the user. For example, you can display payment providers in the text field for credit card numbers.
- **調査結果**: `textLeft` / `textRight` は文字列だけで（`Input.tsx` L25・L27）、決済ブランドの画像のような任意の要素を置く領域は無い。
- **Finding**: `textLeft` / `textRight` accept only strings (`Input.tsx` L25 and L27), and there is no area for placing an arbitrary element such as a payment brand image.

### サイズ / Sizes — ○ 満たす / Met

- **日本語**: テキストフィールドを使う場所に応じて、複数のサイズを用意できる。たとえば、マーケティングページのフォームでは、大きいサイズを使える。
- **English**: Depending on where the text field will be used, it can come in multiple sizes. For example, you can use the large size for the forms on marketing pages.
- **調査結果**: `size` があり、`Input.test.tsx` L36 と Sizes ストーリーがある。
- **Finding**: `size` exists, with `Input.test.tsx` L36 and a Sizes story.

### アクセシビリティラベル / Accessibility label — ○ 満たす / Met

- **日本語**: テキストフィールドに視覚的なテキストラベルを付けない場合も、コンポーネントの目的を説明するアクセシビリティラベルを必ず付ける。
- **English**: In case you don’t provide a visual text label for the text field, make sure to provide an accessibility label still describing the purpose of the component.
- **調査結果**: ネイティブの `aria-label` を渡せ、`Field` のラベルでも名前が付く。`aria-label` 単独のテストは無い。
- **Finding**: The native `aria-label` can be passed, and the `Field` label also provides a name. There is no test for `aria-label` alone.

## Toast

### コンテンツ構成 / Content composition — ○ 満たす / Met

- **日本語**: コンテンツ領域は、ほかのコンポーネントを含むさまざまな種類のコンテンツを入れられる柔軟さを持たせる。
- **English**: Content area should be flexible enough to support various types of content, including other components.
- **調査結果**: `Toast/Toast.tsx` の `title` / `description` が `ReactNode` で、`action` も付けられる。`Toast.test.tsx` L38 が検査している。
- **Finding**: `title` / `description` in `Toast/Toast.tsx` are `ReactNode`, and an `action` can also be attached. `Toast.test.tsx` L38 verifies it.

### 色 / Colors — ○ 満たす / Met

- **日本語**: トーストに表示する通知のロールに応じて、複数の色を用意できる。たとえば、エラー通知は赤にできる。
- **English**: Depending on the role of the notification displayed in the toast, it can come in multiple colors. For example, it can be colored red for error notifications.
- **調査結果**: `variant`（neutral / success / error / warning / info）と `appearance`（subtle / solid）があり、`Toast.stories.tsx` の SubtleTreatments・SolidTreatments がある。
- **Finding**: `variant` (neutral / success / error / warning / info) and `appearance` (subtle / solid) exist, with the SubtleTreatments and SolidTreatments stories in `Toast.stories.tsx`.

### アイコン対応 / Icon support — ○ 満たす / Met

- **日本語**: トーストの先頭にアイコンを表示する領域を追加し、通知の目的を伝える。
- **English**: Add an area for displaying an icon at the start of the toast to communicate the purpose of the notification.
- **調査結果**: variant ごとの先頭アイコン（読み込み中は Spinner）が付く。アイコンを差し替える prop は無い。
- **Finding**: A leading icon is shown for each variant (a Spinner while loading). There is no prop to replace the icon.

### タイムアウト / Timeout — ○ 満たす / Met

- **日本語**: トーストは通常、一定時間がたつと閉じる。ユーザーがメッセージを読める長さのタイムアウトを設定する。タイムアウトがない場合は、通知を閉じるボタンを用意する。
- **English**: Toasts are usually dismissed after a timeout. Make sure to provide a long enough timeout to let the users read the message. If there is no timeout – provide a button to close the notification.
- **調査結果**: 既定 5000ms で `duration` を指定でき、`action` が無ければ閉じるボタンが出る（`Toast.test.tsx` L45・L90）。
- **Finding**: The default is 5000ms and `duration` can be specified. A close button appears when there is no `action` (`Toast.test.tsx` L45 and L90).

### 積み重ね / Stacking — ○ 満たす / Met

- **日本語**: 複数のトーストが表示されるときは、重ねて積み、画面が散らかるのを避ける。
- **English**: When multiple toasts have been triggered, stack them on top of each other to avoid cluttering the screen.
- **調査結果**: Sonner が積み重ねを担い、`Toaster` に `expand` と `visibleToasts` がある。積み重ねの専用テストは無い。
- **Finding**: Sonner handles stacking, and `Toaster` has `expand` and `visibleToasts`. There is no dedicated stacking test.

### 補助アクション / Supplementary action — ○ 満たす / Met

- **日本語**: 通知内のアクションは、通知の目的に沿ったものにする。たとえば、コンテンツの削除を通知する場合は、操作を元に戻すアクション要素が役に立つ。
- **English**: Actions in the notifications should be contextual to the notification purpose. For example, if you notify the user about deleting content, an action element can help them undo this operation.
- **調査結果**: `action`（label・onClick）があり、`Toast.test.tsx` L80・L109 が検査している。
- **Finding**: `action` (label, onClick) exists, verified by `Toast.test.tsx` L80 and L109.

### フォーカス管理 / Focus management — △ 一部 / Partial

- **日本語**: トーストにアクションがある場合は、キーボードでフォーカスして実行できるようにする。トーストのコンテナー内にフォーカスがある間は、タイムアウトを無効にする。
- **English**: When toasts have actions, they should be focusable from the keyboard to trigger them. While the focus is inside the toast container – timeout should get disabled.
- **調査結果**: 操作ボタンは Button なのでキーボードで押せる。しかしフォーカス中にタイマーを止める処理は `Toast.tsx` に無く、Sonner の挙動も未確認。
- **Finding**: The action button is a Button, so it can be pressed with the keyboard. However, `Toast.tsx` has no logic to pause the timer while focused, and Sonner's behavior has not been verified.

### モーションの軽減 / Reduced motion — ○ 満たす / Met

- **日本語**: モーションを減らすユーザー設定に合わせて、アニメーションを抑えるか、完全に取り除く。
- **English**: Reduce or altogether remove the animation for the reduced motion user preference.
- **調査結果**: `Toast/Toast.css` L14 のコメントによると Sonner が自身の reduced-motion ルールを持つ。`.st-toast` 側は不透明度と背景色のフェードだけ。専用テストは無い。
- **Finding**: According to the comment at `Toast/Toast.css` L14, Sonner has its own reduced-motion rule. The `.st-toast` side only fades opacity and background color. There is no dedicated test.

## Tooltip

### 配置 / Positioning — ○ 満たす / Met

- **日本語**: ツールチップの既定の位置ではビューポートに収まらないときは、位置を動的に別の値へ切り替える。
- **English**: When the tooltip default position doesn’t let it fit into the viewport – make sure to dynamically switch its position to another value.
- **調査結果**: `Tooltip/Tooltip.tsx` が Radix の衝突回避の既定（上書きなし）を使い、`side` で向きを指定できる。専用テストは無い（Radix 任せ）。
- **Finding**: `Tooltip/Tooltip.tsx` uses Radix's default collision avoidance (no override), and the direction can be set with `side`. There is no dedicated test (it relies on Radix's default behavior).

### 表示までの待ち時間 / Timeout — ○ 満たす / Met

- **日本語**: ツールチップを開く前に少し待つ。ユーザーが画面上でカーソルを動かしている間に、ツールチップが開かないようにするためである。
- **English**: Wait briefly before opening the Tooltip to ensure they don’t open while the user moves their cursor around the screen.
- **調査結果**: `TooltipProvider` と `Tooltip` に `delayDuration`・`skipDelayDuration` があり、`Tooltip.stories.tsx` L15 が使っている。
- **Finding**: `TooltipProvider` and `Tooltip` have `delayDuration` and `skipDelayDuration`, which `Tooltip.stories.tsx` L15 uses.

### キーボード対応 / Keyboard support — ○ 満たす / Met

- **日本語**: ツールチップは、マウスホバーだけでなく、トリガー要素へのフォーカスでも表示できるようにする。
- **English**: Tooltips should be accessible not only on mouse hover but also on the trigger element focus. 
- **調査結果**: `Tooltip.test.tsx` L50 と `Tooltip.vrt.spec.ts` L95 が、フォーカスでの表示を検査している。
- **Finding**: `Tooltip.test.tsx` L50 and `Tooltip.vrt.spec.ts` L95 verify that the tooltip appears on focus.

