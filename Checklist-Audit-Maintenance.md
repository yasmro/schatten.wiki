# 運用 / Maintenance

[[Checklist-Audit|← 概要 / Overview]]

判定の件数 / Verdict counts: ○ 8 · △ 11 · × 9 · 対象外 0 · 該当なし 0（28 項目 / items）

## Documentation

### デザインシステムの原則 / Design system principles — △ 一部 / Partial

- **日本語**: デザインシステムを構築するときの中核となる原則を挙げる。デザイナーと開発者に、価値観と、チームの意思決定で重視する主な要因を伝えるためである。
- **English**: List your core principles when building a design system to let designers and developers know your values and which are the main factors for the decision-making in your team.
- **調査結果**: `docs/brand-concept.md`（ブランドの色の原則）と `docs/decisions/ADR-0001〜0010` はあるが、意思決定の価値観を並べた原則の文書はない。
- **Finding**: `docs/brand-concept.md` (principles for brand colors) and `docs/decisions/ADR-0001` to `ADR-0010` exist, but there is no principles document that lists decision-making values.

### はじめに / Getting started — ○ 満たす / Met

- **日本語**: デザインシステムの設定と使い始めの手順を案内する。直接問い合わせなくても、最初の機能やプロダクトを作れるようにするためである。
- **English**: Guide others through the first steps of setting up and using your design system, which can help them build their first feature or product without contacting you directly.
- **調査結果**: `README.md` の Quick start（Vanilla HTML / React / Astro・Vue・Svelte）と Installation、`examples/` に最初の手順がある。
- **Finding**: The first steps are in the Quick start of `README.md` (Vanilla HTML / React / Astro, Vue, Svelte), its Installation section, and `examples/`.

### デザインのベストプラクティス / Design best practices — △ 一部 / Partial

- **日本語**: デザインシステムを使って、拡張しやすい形でプロダクトをデザインするためのヒントを共有する。よくある落とし穴を避け、デザインツールの機能を最大限に活用する方法も示す。
- **English**: Share tips on how to design products using the design system in a scalable way, avoid common pitfalls and use your design tool to its max potential.
- **調査結果**: Storybook の `Patterns/Layout`・`Patterns/Form Composition`（`src/docs/`）はあるが、デザインツール（Figma 等）の使い方や避ける点を書いた文書は見つからなかった。
- **Finding**: Storybook has `Patterns/Layout` and `Patterns/Form Composition` (`src/docs/`), but no document was found on how to use design tools (such as Figma) or what to avoid.

### 開発のベストプラクティス / Development best practices — ○ 満たす / Met

- **日本語**: デザインシステムを使ってプロダクトを開発するためのヒントを共有する。推奨する技術的な依存関係と、よくある落とし穴を避ける方法も示す。
- **English**: Share tips on developing products using the design system, the recommended technical dependencies, and avoiding common pitfalls.
- **調査結果**: `README.md` の SSR / Next.js・FOUC・CSP・Usage・Performance 節、`src/docs/Testing.stories.tsx`、`AGENTS.md` に推奨手順と落とし穴が書いてある。
- **Finding**: Recommended steps and pitfalls are written in the SSR / Next.js, FOUC, CSP, Usage, and Performance sections of `README.md`, in `src/docs/Testing.stories.tsx`, and in `AGENTS.md`.

### コンポーネントの構造 / Component anatomy — △ 一部 / Partial

- **日本語**: コンポーネントのデザイン上の構造を概観できるようにする。コンポーネントのレイアウトにある制約と、カスタマイズできる部分を、誰もが理解できるようにするためである。
- **English**: Provide an overview of the components' design anatomy to help everyone understand the limitations of the component layout and which parts of it are customizable.
- **調査結果**: `.st-*` のブロックと要素の構造は `src/docs/CSSApi.stories.tsx` と `.claude/rules/css-api.md` にあるが、部位を図示したアナトミーの文書は見つからなかった。
- **Finding**: The block and element structure of `.st-*` is in `src/docs/CSSApi.stories.tsx` and `.claude/rules/css-api.md`, but no anatomy document illustrating the parts was found.

### コンポーネントのプロパティ / Component properties — △ 一部 / Partial

- **日本語**: コンポーネントが対応するプロパティを、デザインとコードの両方で文書化する。デザインの受け渡しを円滑にするため、プロパティの多くをプラットフォーム間でそろえることを推奨する。
- **English**: Document properties your components support in both design and code. We recommend aligning most of them across platforms for a smoother design handoff process.
- **調査結果**: コードの props は「全公開 props に TSDoc」（`CONTRIBUTING.md` Code style）で Storybook の args 表に出る。デザインツール側の props 定義は存在しない。
- **Finding**: Code props follow "TSDoc on all public props" (`CONTRIBUTING.md`, Code style) and appear in Storybook's args table. There is no props definition on the design tool side.

### コンポーネントの組み合わせ例 / Component composition examples — ○ 満たす / Met

- **日本語**: ほかのコンテンツを挿入するスロットに対応した低レベルのコンポーネントを作るときは、それらを使ってより高度な構成を作る例を示す。
- **English**: When building low-level components supporting slots for inserting other content – provide examples of how to use them to create more advanced compositions.
- **調査結果**: `src/docs/FormComposition.stories.tsx`、`CompositionWithAsChild.stories.tsx`、各 lv1 の `*.stories.tsx`、`docs/decisions/ADR-0007-lv1-lv2-layering.md` がある。
- **Finding**: There are `src/docs/FormComposition.stories.tsx`, `CompositionWithAsChild.stories.tsx`, the `*.stories.tsx` of each lv1 component, and `docs/decisions/ADR-0007-lv1-lv2-layering.md`.

### サンドボックスのプロダクト例 / Sandbox product example — △ 一部 / Partial

- **日本語**: 自分でコンポーネントを実際のプロダクトで試せない場合は、実際のプロダクトのレイアウトを再現する簡単なアプリケーションを作る。実環境でのコンポーネントの挙動を確かめられる。リリース前に、デザインシステムの新機能を試すこともできる。
- **English**: If you don’t have a way to test your components in the product yourself, you can build a simple application that simulates actual product layouts to test how your components behave in the wild and try out new design system features before releasing them.
- **調査結果**: `examples/`（vanilla-html・astro・vue・lighthouse-100/nextjs）と `docs/verification/framework-agnostic.md` はあるが、実際の製品画面を模した検証用アプリではなく、検証用の最小ハーネスである。
- **Finding**: `examples/` (vanilla-html, astro, vue, lighthouse-100/nextjs) and `docs/verification/framework-agnostic.md` exist, but they are minimal harnesses for verification, not a test app that mimics real product screens.

### ブラウザーと OS の対応 / Browser / OS support — △ 一部 / Partial

- **日本語**: 各種のオペレーティングシステムとブラウザーに対する対応の水準を定める。この点について、プロダクトの側と認識をそろえる。
- **English**: Define the level of support you provide for various operating systems and browsers, and make sure you align with the product on this topic.
- **調査結果**: `package.json` の `engines.node >=18`、`README.md` の対応コンシューマー（Vite・Next.js 13+・Remix・Astro）、`.claude/rules/css-api.md` の `:has()` 対応ブラウザはある。ブラウザと OS の対応表と `browserslist` は見つからなかった。
- **Finding**: There are `engines.node >=18` in `package.json`, the supported consumers in `README.md` (Vite, Next.js 13+, Remix, Astro), and the browsers that support `:has()` in `.claude/rules/css-api.md`. No browser and OS support table or `browserslist` was found.

### リリースサイクル / Release cycle — △ 一部 / Partial

- **日本語**: 破壊的変更を含むメジャーバージョンについて、予測できるリリースサイクルを定め、文書化する。プロダクトチームが、移行の計画を立てられるようになる。
- **English**: Establish and document a predictable release cycle for the major versions that include breaking changes. This way, product teams can plan the migrations on their side.
- **調査結果**: `.claude/rules/api-stability.md` に semver・非推奨を1 minor 以上置いてから major で削除する方針がある。major の周期や予定は書かれていない（実績は v1.0.0 → v1.3.0 の minor が約1か月間隔、GitHub Releases）。
- **Finding**: `.claude/rules/api-stability.md` sets a policy of semver, and of keeping deprecated APIs for at least one minor release before removing them in a major. The cycle or schedule of majors is not written down (in practice, minors from v1.0.0 to v1.3.0 came about one month apart, per GitHub Releases).

## Local libraries

### 構築すべき場合 / When to build — × 不足 / Missing

- **日本語**: プロダクトチームが、デザインシステムへの新機能の要望や既存コンポーネントの利用ではなく、独自のコンポーネントを作るべき場合について、期待を共有する。
- **English**: Share your expectations on when product teams should build custom components instead of requesting a new feature in the design system or using an existing component.
- **調査結果**: 製品側が独自コンポーネントを作る基準を書いた文書は見つからなかった。`.claude/rules/lv2-composition-guideline.md` の昇格基準と ADR-0010（レイアウト部品を持たない）は、システム側の持ち方の話である。
- **Finding**: No document was found that sets criteria for when a product team builds its own components. The promotion criteria in `.claude/rules/lv2-composition-guideline.md` and ADR-0010 (no layout components) concern how the system itself holds components.

### 水平ライブラリーと垂直ライブラリー / Horizontal and vertical libraries — × 不足 / Missing

- **日本語**: 複数のプロダクトで使う水平ライブラリーと、作成したチームだけが使う垂直ライブラリーの違いを説明する。
- **English**: Outline the difference between the horizontal libraries used across multiple products and vertical libraries only used by the team building it.
- **調査結果**: 横断ライブラリと縦のライブラリの区別を書いた文書は見つからなかった。
- **Finding**: No document was found that distinguishes cross-cutting libraries from vertical libraries.

### ライブラリーへの期待 / Library expectations — × 不足 / Missing

- **日本語**: ローカルライブラリーを提供するための最低限の要件を文書化する。ライブラリーの品質、ドキュメント、保守に対する期待も記す。
- **English**: Document the minimum set of requirements for shipping a local library. Describe your expectations on the library quality, documentation, and maintenance.
- **調査結果**: ローカルライブラリを出すときの品質・文書・保守の最低条件は見つからなかった。`docs/quality-definition.md` は schatten 本体向けである。
- **Finding**: No minimum requirements for quality, documentation, or maintenance when releasing a local library were found. `docs/quality-definition.md` is for schatten itself.

### リリースサイクルの整合 / Release cycle alignment — × 不足 / Missing

- **日本語**: ローカルライブラリーを、デザインシステムのリリースサイクルに合わせる。新しく公開したシステムのメジャーリリースに対応させ、プロダクトの更新を妨げないようにする。
- **English**: Ensure that local libraries are in sync with the design system release cycle. They should support your newly published major releases of the system to avoid blocking the product from updating.
- **調査結果**: ローカルライブラリを schatten の major に合わせる決まりは見つからなかった。`docs/migrations/v0-to-v1.md` は利用側向けの移行手順である。
- **Finding**: No rule was found for aligning local libraries with schatten's major versions. `docs/migrations/v0-to-v1.md` is a migration guide for consumers.

## Team processes

### 意思決定のログ / Decision-making log — ○ 満たす / Met

- **日本語**: 繰り返し扱う議題について、どのように決めたかを記録する。文脈上の要件を見落とさず、認識合わせのための会議を追加で開かずに済む。
- **English**: For the topics you have to handle repeatedly – make logs on how you make those decisions. You won’t miss any contextual requirements and will avoid having additional alignment meetings.
- **調査結果**: `docs/decisions/README.md` が形式と書く基準を定め、ADR 10件と月次の記録 10件（`docs/decisions/2026-*.md`）がある。
- **Finding**: `docs/decisions/README.md` defines the format and the criteria for writing, and there are 10 ADRs and 10 monthly records (`docs/decisions/2026-*.md`).

### ロードマップ / Roadmap — △ 一部 / Partial

- **日本語**: 長期的な作業を計画し、コミュニティ支援に充てる時間は一部だけにする。小さなバグ修正や機能要望だけに注力せず、システムを継続的に発展させられる。
- **English**: Try planning your long-term work and allocating only a part of your time for community support. This will help you evolve the system over time instead of only focusing on smaller bug fixes and feature requests.
- **調査結果**: GitHub のマイルストーン（v1.4.0 が open で3件、`v1+` が open で25件）と `phase-1〜5` ラベルはあるが、ロードマップの文書はない。
- **Finding**: There are GitHub milestones (v1.4.0 is open with 3 items, `v1+` is open with 25 items) and `phase-1` to `phase-5` labels, but no roadmap document.

### ステークホルダーの洗い出し / Stakeholder mapping — × 不足 / Missing

- **日本語**: 支援しているすべてのプロダクトにわたって、主なステークホルダーを挙げる。開発やデザインの担当者に加えて、導入の拡大を後押ししてくれる経営層も忘れない。
- **English**: List out the main stakeholders across all products you’re supporting. Those could be people working in the development and design but also don’t miss the people leadership who can help you grow the adoption.
- **調査結果**: 利害関係者の一覧は見つからなかった。実際の関与者は、全 Issue の起票者と PR の作者が `yasmro` 1人（直近 8件の PR と最新 200件の Issue で確認）、`CODEOWNERS` なし。
- **Finding**: No list of stakeholders was found. The actual participants: one person, `yasmro`, is the author of all Issues and PRs (checked on the latest 8 PRs and the latest 200 Issues), and there is no `CODEOWNERS`.

### 分析 / Analytics — × 不足 / Missing

- **日本語**: 提供するライブラリーとツールについて、利用状況と価値を追跡する方法を定める。設定が簡単な指標から始められる。たとえば、ドキュメントサイトの分析、フィードバックのアンケート、デザインツールでのコンポーネント利用の分析がある。
- **English**: Define a way to track the usage and the value of the libraries and tooling you provide. You can start with easy-to-set-up metrics, like analytics for your documentation website, feedback surveys, or components usage analytics in your design tool.
- **調査結果**: 利用状況の計測は見つからなかった。ドキュメントサイト（`.github/pages-root/index.html`）に計測タグはなく、`size-limit` と Lighthouse（`README.md` Performance）は品質計測であり利用計測ではない。Storybook の配信側の設定は未確認。
- **Finding**: No usage measurement was found. The documentation site (`.github/pages-root/index.html`) has no analytics tag, and `size-limit` and Lighthouse (`README.md`, Performance) measure quality, not usage. The settings on the Storybook hosting side have not been checked.

### 継続的なサポートの「シフト」 / Ongoing support "shifts" — × 不足 / Missing

- **日本語**: 同じプラットフォームで複数の人が作業する場合は、コミュニティ支援の作業を分担して計画する。依頼や質問に気を取られず、計画した作業に集中できる。
- **English**: If multiple people work on the same platform, distribute and plan the community support work for them. That will let team members focus on the planned work instead of being distracted by the requests and questions.
- **調査結果**: 当番制の記述は見つからなかった。保守者が1人（上記）で、当番を分ける相手がいない。
- **Finding**: No description of an on-call rotation was found. There is one maintainer (see above), so there is nobody to share a rotation with.

### SLA / SLA — × 不足 / Missing

- **日本語**: 受け付けた依頼やバグ報告の対応にかかる期間を定める。プロダクトチームが、リリースを待つべきか、一時的な回避策を探すべきかを判断しやすくなる。
- **English**: Define the timelines for how long it takes you to handle incoming requests and bug reports to help product teams understand if they should wait for your release or find a temporary workaround.
- **調査結果**: 応答期間の取り決めは見つからなかった。参考値として、直近の Issue は起票から数時間〜1日でクローズされているものが多いが、約束ではない。
- **Finding**: No agreement on response times was found. For reference, many recent Issues were closed within hours to a day of being opened, but this is not a commitment.

## Community support

### サポートチャンネル / Support channels — △ 一部 / Partial

- **日本語**: 普段使っているコミュニケーションツールに、サポートチャンネルを作る。プラットフォームごとに分けると、各自がプラットフォーム固有の問題の詳細を共有しやすい。
- **English**: Create support channels in the tools you use for communication. It’s a good idea to separate them by the platform to make it comfortable for everyone to share platform-specific details of their issues.
- **調査結果**: GitHub Issues と `area: *` ラベル（a11y・ssr・build・theme など）で分類している。GitHub Discussions は無効（`has_discussions=false`）なのに、`.github/ISSUE_TEMPLATE/bug_report.yml` は「使い方の質問は Discussions へ」と案内していて食い違う。
- **Finding**: Issues are classified with GitHub Issues and `area: *` labels (a11y, ssr, build, theme, and others). GitHub Discussions is disabled (`has_discussions=false`), yet `.github/ISSUE_TEMPLATE/bug_report.yml` says "Send usage questions to Discussions", which is inconsistent.

### テンプレート / Templates — ○ 満たす / Met

- **日本語**: 機能要望とバグ報告を作成するためのテンプレートを用意する。再現用のリンク、デザインの提案など、意思決定に必要な情報を、手作業で探さずに集められる。
- **English**: Prepare templates for creating feature requests and bug reports. Use them to ask for reproduction links, design proposals, and other contextual information you need to make decisions instead of manually looking for that information.
- **調査結果**: `.github/ISSUE_TEMPLATE/bug_report.yml`（再現手順・バージョン・環境が必須）、`feature_request.yml`、`.github/PULL_REQUEST_TEMPLATE.md` がある。
- **Finding**: There are `.github/ISSUE_TEMPLATE/bug_report.yml` (reproduction steps, version, and environment are required), `feature_request.yml`, and `.github/PULL_REQUEST_TEMPLATE.md`.

### 定期的な更新情報 / Regular updates — △ 一部 / Partial

- **日本語**: 実装だけに注力し、コミュニティに向けて発信しないと、新機能の導入が進まない危険がある。更新情報を出す頻度を決めると、プロダクトチームに、システムの新着情報と活用方法を確認しに来る習慣が付く。
- **English**: You’re risking the adoption of the new features if you’re only focusing on the implementation but never talking about it with the community. Defining a cadence for your updates helps build a habit for product teams to come and check what’s new in the system and how they can leverage it.
- **調査結果**: GitHub Releases に Highlights 付きの更新内容があり、`CHANGELOG.md` もある。更新の周期や告知先（Slack 等）は決まっていない。
- **Finding**: GitHub Releases has release notes with Highlights, and `CHANGELOG.md` also exists. The update cycle and where to announce (Slack, etc.) are not decided.

### オープンアワー / Open hours — × 不足 / Missing

- **日本語**: 1件のチケットやチャットでは解決できない質問も出てくる。ほかのチームが、相談したり、機能の実装についてチームと話したりできるよう、予約できるカレンダーの枠をいくつか確保しておく。
- **English**: There will be questions that can’t be resolved in a single ticket or chat. Keep a few bookable calendar slots for other teams to receive a consultation or discuss their feature implementation with your team.
- **調査結果**: 相談枠の記述は見つからなかった。保守者が1人で、利用チームの存在も確認できていない。
- **Finding**: No description of consultation slots was found. There is one maintainer, and the existence of consuming teams has not been confirmed.

## Contribution

### システムの運用ルール / House rules for the system — ○ 満たす / Met

- **日本語**: デザインと開発のプロセスの進め方を、プロダクトチームに説明する。製品全体に影響するコンポーネントで拡張しやすい判断を下す責任が重いため、デザインシステムチームは通常、プロダクトチームより動きが遅い。
- **English**: Explain how your design and development process works to the product teams. Design system teams usually move slower than product teams since there is more responsibility on making scalable decisions in the components affecting the whole product.
- **調査結果**: `CONTRIBUTING.md`（develop → main の流れ、ブランチ名、Conventional Commits、品質ゲート）と `docs/quality-definition.md` がある。
- **Finding**: `CONTRIBUTING.md` (develop to main flow, branch names, Conventional Commits, quality gates) and `docs/quality-definition.md` exist.

### コントリビューションのガイドライン / Contribution guidelines — ○ 満たす / Met

- **日本語**: 新機能の追加とテストに向けて、コントリビューターがデザインと開発の環境を整えるために必要な設定を説明する。
- **English**: Explain what contributors need to set up to prepare their design and development environment for adding and testing new features.
- **調査結果**: `CONTRIBUTING.md` の Getting started（pnpm install・pnpm dev）、lv1 の7ファイル構成、テストと VRT の手順がある。デザイン側の環境の説明はない。
- **Finding**: The Getting started section of `CONTRIBUTING.md` (pnpm install, pnpm dev), the 7-file structure of lv1, and the procedures for tests and VRT exist. There is no explanation of the design-side environment.

### 機能提案のテンプレート / Feature proposal template — ○ 満たす / Met

- **日本語**: 新機能の作業を始めるための標準のテンプレートを用意する。提案された変更が全プラットフォームに適用され、プロダクトでの既存のコンポーネントの使い方を損なわないことを、このテンプレートで確かめられるようにする。
- **English**: Prepare a standard template for initiating the work on a new feature. This template should ensure that proposed changes will be applied across all platforms and won’t break the existing component usage in the product.
- **調査結果**: `.github/ISSUE_TEMPLATE/feature_request.yml`（概要・動機・API 案・代替案・Definition of Done）がある。複数プラットフォームへの影響を問う欄はない。
- **Finding**: `.github/ISSUE_TEMPLATE/feature_request.yml` exists (summary, motivation, API proposal, alternatives, Definition of Done). It has no field asking about the impact on multiple platforms.

### コントリビューターの参加促進 / Engagement — △ 一部 / Partial

- **日本語**: 新機能を発表するときは、コントリビューターの仕事を取り上げて称える。また、コントリビューターが貢献するときに、上司から支援を得られるよう手助けする。
- **English**: Make sure to highlight and reward contributors' work when making announcements about the new features and help them get support from their managers when they contribute. 
- **調査結果**: Changesets が `CHANGELOG.md` に作者を自動で記載する。貢献者を目立たせる告知や表彰の決まりはなく、貢献者は実質 1人。`good first issue` と `help wanted` のラベルは GitHub の初期値のまま存在する。
- **Finding**: Changesets automatically credits authors in `CHANGELOG.md`. There are no rules for announcements or recognition that highlight contributors, and in practice there is one contributor. The `good first issue` and `help wanted` labels exist as GitHub defaults.

