# デザインシステムチェックリスト調査 / Design System Checklist Audit

> **対象 / Target**: `@yasmro/schatten` develop（2026-12-13 時点 / as of 2026-12-13）
> **基準 / Reference**: [Design System Checklist](https://www.designsystemchecklist.com/)（全 232 項目 / 232 items）
> **方法 / Method**: リポジトリを読んで判定した。実行して確かめたものではない。 / Each item was judged by reading the repository; nothing was executed to verify.

## 概要 / Summary

| カテゴリ / Category | 項目 / Items | ○ | △ | × | 対象外 | 該当なし |
|---|---|---|---|---|---|---|
| デザイン言語 / Design language | 10 | 1 | 6 | 3 | 0 | 0 |
| 基礎 / Foundations | 26 | 13 | 8 | 4 | 1 | 0 |
| コンポーネント / Components | 168 | 100 | 19 | 18 | 0 | 31 |
| 運用 / Maintenance | 28 | 8 | 11 | 9 | 0 | 0 |
| 合計 / Total | 232 | 122 | 44 | 34 | 1 | 31 |

判定の基準 / Verdicts:

- ○ 満たす / Met
- △ 一部だけ満たす / Partially met
- × 見つからない、またはコンポーネントはあるが機能がない / Not found, or the component exists but lacks the feature
- 対象外 / Out of scope: 方針として持たないと決めたもの / deliberately not provided, with a recorded decision
- 該当なし / No such component: コンポーネント自体がないもの / the component itself does not exist

## 直す価値が高い順 / Priorities

1. **公開物の不備 / Gaps in published materials**
   - `LICENSE` と `CODE_OF_CONDUCT.md` のファイルがない。README は MIT と書いている。 / `LICENSE` and `CODE_OF_CONDUCT.md` are missing, although the README states MIT.
   - `bug_report.yml` が Discussions を案内しているが、Discussions は無効。 / `bug_report.yml` points to Discussions, which is disabled.
2. **アクセシビリティの不足 / Accessibility gaps**
   - Spinner に `prefers-reduced-motion` の対策がない。 / Spinner has no `prefers-reduced-motion` handling.
   - コントラスト比は axe を使う VRT が検査している。ただし Callout と Badge の VRT は、一部のストーリーで `color-contrast` のルールを個別に外している（外した範囲の棚卸しは別件）。 / Contrast is checked by the axe-based VRT, but the Callout and Badge VRTs disable the `color-contrast` rule for some stories (auditing that scope is a separate matter).
   - Toast の閉じるボタンの `aria-label="Close"` が直書き。フォーカス中にタイマーを止める処理も `Toast.tsx` にない。 / Toast hard-codes `aria-label="Close"`, and `Toast.tsx` does not pause the timer on focus.
   - Radio・Switch・Tabs・Dialog・Tooltip のキーボード操作は Radix 任せで、専用テストがない。 / Keyboard behavior of Radio, Switch, Tabs, Dialog and Tooltip relies on Radix defaults, with no dedicated tests.
3. **コンポーネントの機能不足 / Missing component features**
   - Link の色の継承と複数行の折り返し、Button の `:active` と `aria-pressed`、Dialog のサイズ指定と配置、Select のアイコンと prefix、Tabs のバリアントと均等幅、Badge の閉じる操作、Avatar のグループ表示。 / Link color inheritance and multiline wrapping, Button `:active` and `aria-pressed`, Dialog sizes and placement, Select icon and prefix, Tabs variants and equal width, Badge dismiss action, Avatar groups.
4. **不足している文書 / Missing documents**
   - 文言の指針（Tone of voice・Writing guidelines・Microcopy guidelines）、ブラウザと OS の対応表、ロードマップ、デザイン原則の一覧。 / Voice and writing guidelines, a browser and OS support table, a roadmap, and a list of design principles.

## 対応しない候補 / Candidates to leave out

- Accordion・Breadcrumbs・Carousel・Image・List・Pagination・Progress bar はコンポーネント自体がない。持たないと決めた ADR は見つからなかった。足すかどうかは方針の判断。 / These seven components do not exist, and no ADR rules them out. Adding them is a policy decision.
- シフト・SLA・Open hours・Stakeholder mapping・Analytics は、保守者が1人の間は必要性が低いと考える。 / Support shifts, SLA, open hours, stakeholder mapping and analytics are low priority while there is a single maintainer.


## 項目別の結果 / Results by item

- [[デザイン言語と基礎 / Design language and Foundations|Checklist-Audit-Design-Language-and-Foundations]]（36）
- [[コンポーネント / Components|Checklist-Audit-Components]]（168）
- [[運用 / Maintenance|Checklist-Audit-Maintenance]]（28）
