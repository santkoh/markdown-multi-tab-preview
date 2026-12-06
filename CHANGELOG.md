# Changelog

All notable changes to the **Markdown Multi Tab Preview** extension will be
documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.10.3] - 2026-12-06

### Security

- 通常プレビューと Rich Diff に使う DOMPurify を 3.5.0 に更新。VSIX 作成に使う minimatch も 11.0.10 に更新 (#134, #135)。

### Changed

- VS Code 1.118.0 のサポートを維持し、Dependabot が VS Code API の型定義を対応範囲外へ更新しないように設定。

## [0.10.2] - 2026-11-05

### Changed

- CodeQLとScorecardのSARIFアップロード用Actionを更新し、CodeQL関連Actionのバージョン不一致を防ぐためDependabotの更新をグループ化

## [0.10.1] - 2026-11-02

### Fixed

- 通常プレビューと Rich Diff の検索に「現在位置 / 総ヒット数」を表示し、現在の一致箇所を強調表示と下線で区別できるように改善
- 前後移動ボタン、0 件表示、文書更新時の再集計に対応し、プレビューのタイトルバーに検索アイコンを追加

## [0.10.0] - 2026-11-02

### Added

- 通常プレビューと Rich Diff でプレビュー内検索に対応。`Ctrl+F`（Mac: `Cmd+F`）で VS Code 標準の検索ウィジェットを開き、表示中のテキストを検索できるようにした (#118, #119)

### Security

- DOMPurify を 3.4.17、Mermaid を 11.17.2 へ更新し、推移的依存の KaTeX も修正版へ更新。開発依存を含めて既知の脆弱性を解消 (#76, #119)

### Changed

- highlight.js を 11.12.0 へ更新
- 開発用ファイルと未使用の旧 JavaScript バンドルを VSIX の同梱対象から除外
- 英語・日本語 README の必要 VS Code バージョンを、実際の最低対応バージョンである 1.118.0 に修正

## [0.9.0] - 2026-06-27

### Added

- プレビュー各ブロックの左端に Git 変更マーカー（追加: 緑 / 変更: 青の帯）を表示する gutter を追加。設定 `mdMultiTabPreview.gitDecorations` でトグル可能
- コードブロックに CJK 等幅フォント **Sarasa Mono**（OFL-1.1）を同梱し、既定で適用。全角・半角を混ぜた ASCII アートや罫線表が、エディタだけでなく Preview でも桁揃えされるようになった（従来はエディタのモノスペースフォントに CJK グリフが無く、システムフォントへフォールバックして送り幅が 2:1 にならず桁ズレしていた）
- 設定 `mdMultiTabPreview.codeFontFamily` を追加。コードブロックのフォントを任意の `font-family` で上書きできる（空のときは同梱フォントを使用）。通常プレビュー・Rich Diff の両方に適用
- プレビューの最大コンテンツ幅を拡張し、広い画面で本文をより広く表示できるように改善
- 横に長いテーブルを横スクロールできるように対応

### Fixed

- テーブルの zebra（交互背景）行でホバー時に背景色が正しく表示されない不具合を修正

### Security

- 依存パッケージの既知脆弱性を解消（`dompurify` を 3.4.11 へ更新、`@vscode/vsce` 配下の `undici` / `form-data` / `linkify-it` / `js-yaml` / `markdown-it` を overrides で一括対応）。`pnpm audit --audit-level moderate` を 0 件に維持

## [0.8.2] - 2026-05-04

### Changed

- README に「VS Code 標準プレビューとの違い」セクションを追加。Issue #65 で指摘いただいた `runCommands` ベースの純正マルチタブ動作を紹介した上で、本拡張がオン・トップで提供する機能（Auto-Preview / Mermaid Pan/Zoom / Outline / Color Swatch / Rich Diff / GFM Alerts / Frontmatter / Copy ボタン / Soft・Classic preset / 見出しプレフィックス styling）を比較表で整理 (#71)
- CI 依存を更新: pnpm/action-setup 6.0.4 → 6.0.5 (#70)

## [0.8.1] - 2026-05-02

### Fixed

- ドキュメント内 fragment リンク (`[xxx](#yyy)`) で対応する見出しに飛べない不具合を修正、smooth scroll でアニメーションするように改善 (#68)

### Security

- 推移的依存に含まれる `uuid <14.0.0` の moderate 脆弱性 (GHSA-w5hq-g745-h8pq) を `pnpm.overrides` で解消 (#66)

### Changed

- 最低サポート VS Code バージョンを 1.118.0 に更新 (#66, #67)
- ランタイム依存を更新: marked 17.0.5 → 17.0.6 / dompurify 3.4.0 → 3.4.1 / @panzoom/panzoom 4.6.1 → 4.6.2 (#64)
- 開発依存と CI 依存をまとめて最新化 (#53, #60, #62, #63)

## [0.8.0] - 2026-04-19

### Added

- **Rich Diff Preview** (#57) — 新コマンド `mdMultiTabPreview.showDiffPreview` (エディタタイトルの `git-compare` アイコン) を追加。Side-by-side で HEAD 版と Working Tree 版のレンダリング済み Markdown を比較。変更ブロックを theme-adaptive な色（`--vscode-diffEditor-insertedTextBackground` / `--vscode-gitDecoration-addedResourceForeground` 等）でハイライト、両パネルを比率でスクロール同期。
- `mdMultiTabPreview.theme.preset` 設定 (`"soft"` | `"classic"`)
- **GFM Alerts サポート** — `> [!NOTE]`, `> [!TIP]`, `> [!IMPORTANT]`, `> [!WARNING]`, `> [!CAUTION]` の 5 種類のアラートを色付きでレンダリング
  - 背景色とアクセント帯が種類ごとに切り替わる (青 / 緑 / 紫 / 黄 / 赤)
  - Light / Dark / High Contrast の各テーマに対応した配色

### Changed

- **デフォルトテーマが Soft (角丸 + 柔らかい枠線) に変更**
  - 従来の直線的なデザインに戻すには VS Code 設定で `mdMultiTabPreview.theme.preset` を `"classic"` に変更してください
  - 角丸: テーブル・Mermaid・コードブロック・引用・frontmatter
  - line-height / padding を微調整し可読性向上
- **Blockquote の左側アクセント帯を背景カードと一体化** (Soft テーマ)
  - 従来は浮いた `::before` 要素で描画していた帯を削除し、カードの `border-left` として統合。違和感を解消
  - 通常の Blockquote にも Note と同じ配色（青アクセント + うっすら水色背景）を適用し視覚的統一
  - Classic テーマは従来の挙動を維持
- **テーブルにゼブラストライプとホバーハイライト** (Soft テーマ)
  - 偶数行の背景色が交互に表示され、行数の多いテーブルでも行の追跡が容易に
  - ホバーで行全体が強調される
  - ヘッダーは small-caps タイポグラフィ + 強 tint background + 2px bottom border で本文と明確に分離
- **Mermaid Pan/Zoom UX を Figma ライクに変更** (#54)
  - Pan/Zoom モード ON 時でも素の wheel はページ縦スクロールを通過させる
  - ズームは Cmd (Mac) / Ctrl + wheel に限定
  - ドラッグでの pan は従来どおり

### Fixed

- **Color swatch の GitHub Issue/PR 誤検出を修正** (#55)
  - `Issue #123` / `PR #456` / `fix #789` など GitHub 参照キーワード直後の `#xxx` を swatch 対象外に
  - 3/4 桁 hex は a-f を最低 1 文字含むものに限定（純数字 `#123` を除外）
  - Markdown リンクのアンカー内テキストを swatch 対象外に

### Security

- プレビューの DOMPurify サニタイズ設定で `<style>` タグと `style` 属性を明示的に禁止 (`FORBID_TAGS` / `FORBID_ATTR`)。インライン CSS による挙動改変やフィンガープリンティングを抑止。

## [0.7.5] - 2026-04-04

### Security

- Fixed 5 high/moderate vulnerabilities in transitive dependencies (`brace-expansion`, `lodash`, `lodash-es`, `picomatch`) via pnpm overrides.
- Updated Mermaid from 11.13.0 to 11.14.0.

## [0.7.4] - 2026-03-26

### Security

- Updated marked from 17.0.4 to 17.0.5 to fix ReDoS vulnerability (catastrophic backtracking in link/reflink label regex).

## [0.7.3] - 2026-03-16

### Added

- Published to [Open VSX Registry](https://open-vsx.org/) in addition to VS Code Marketplace, expanding availability to VS Code-compatible editors.

## [0.7.2] - 2026-03-16

### Changed

- Updated Mermaid from 11.12.3 to 11.13.0 (new diagram types, bug fixes).
- Updated DOMPurify from 3.3.2 to 3.3.3 (Node.js engine compatibility fix).

## [0.7.1] - 2026-03-16

### Security

- Fixed high-severity vulnerabilities in transitive dependencies (`undici`
  7.22.0 → ≥7.24.0, `yauzl` 2.10.0 → ≥3.2.1) via pnpm overrides.

## [0.7.0] - 2026-03-13

### Added

- **Outline sidebar** — collapsible sidebar showing document headings for quick
  navigation. Click a heading to smooth-scroll to it. Configurable via
  `mdMultiTabPreview.toc.enabled` and `mdMultiTabPreview.toc.maxDepth`.
  Visibility state is persisted per workspace.

### Fixed

- Fixed Mermaid error SVG (bomb icon) rendering at the top-right corner of the
  page instead of being hidden when a diagram has a syntax error.

## [0.6.1] - 2026-03-09

### Fixed

- Fixed Mermaid diagram border becoming invisible behind SVG elements when
  zoomed in (switched from CSS `outline` to a `::after` pseudo-element with
  proper z-index).
- Fixed cursor changing to move icon when hovering over Mermaid diagrams
  without entering pan/zoom mode.

## [0.6.0] - 2026-03-08

### Added

- **Color swatch decorator** — inline color swatches are now displayed next to
  color codes (Hex, RGB/RGBA, HSL/HSLA) in both code blocks and body text.
  Configurable via `mdMultiTabPreview.colorDecorator` (default: true).

### Security

- Updated DOMPurify from 3.3.1 to 3.3.2 to fix XSS vulnerability
  (GHSA-v2wj-7wpq-c8vv).

## [0.5.0] - 2026-03-03

### Added

- **CHANGELOG.md** — full version history now available on the Marketplace
  "Changelog" tab and linked from README.

### Fixed

- Preview now opens for `.md` files even when another extension overrides the
  language ID (e.g. skill files in `.claude/skills/`). Detection falls back to
  file extension when `languageId` is not `markdown`.

## [0.4.2] - 2026-03-02

### Security

- Internal CI security hardening (pinned Actions to commit SHAs, added
  OpenSSF Scorecard, least-privilege permissions).

## [0.4.0] - 2026-03-01

### Fixed

- Fixed Mermaid diagrams breaking when they contained Japanese text
  (Base64 encoding applied to diagram source).
- Improved editor ↔ preview scroll sync accuracy.

## [0.3.0] - 2026-03-01

### Added

- **Mermaid pan/zoom mode** — toggle button on Mermaid diagrams enables
  drag-to-pan and scroll-to-zoom via [@panzoom/panzoom](https://github.com/timmywil/panzoom).

## [0.2.1] - 2026-03-01

### Changed

- Excluded sourcemaps from the VSIX package, reducing download size.

## [0.2.0] - 2026-03-01

### Added

- **Checkbox / Task list support** — `- [x]` and `- [ ]` items now render
  as styled checkboxes in the preview.

### Fixed

- Restored Mermaid diagram rendering that had been broken by the DOMPurify
  integration.
- Sanitized Mermaid SVG output with DOMPurify to prevent XSS.

## [0.1.1] - 2026-03-01

### Fixed

- Regenerated extension icon at 256 × 256 px with transparent background
  to meet Marketplace requirements.

## [0.1.0] - 2026-03-01

### Added

- **Independent preview panels** — each Markdown file gets its own preview
  tab that persists when you switch between documents.
- **Auto preview** — preview panel opens automatically when a `.md` file is
  opened (configurable via `mdMultiTabPreview.autoPreview`).
- **Real-time update** — preview re-renders on every edit with 300 ms
  debounce.
- **Editor → Preview scroll sync** — scrolling the editor scrolls the
  preview to the matching position.
- **Mermaid diagram rendering** — fenced code blocks with `mermaid` language
  are rendered as SVG diagrams.
- **Syntax highlighting** — code blocks are highlighted with
  [highlight.js](https://highlightjs.org/) with language auto-detection.
- **Heading prefix display** — `#` / `##` / `###` markers shown in a
  subtle gray style.
- **Relative image resolution** — images referenced by relative paths are
  resolved correctly inside the webview.
- **Theme integration** — follows VS Code Light, Dark, and High Contrast
  themes.
- **Toggle shortcut** — `Ctrl+Shift+V` / `Cmd+Shift+V` toggles between
  editor and preview.

### Security

- Sanitized all HTML output with DOMPurify to prevent XSS.

[Unreleased]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.10.2...HEAD
[0.10.3]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.10.2...v0.10.3
[0.10.2]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.10.1...v0.10.2
[0.10.1]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.10.0...v0.10.1
[0.10.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.9.0...v0.10.0
[0.9.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.8.2...v0.9.0
[0.8.2]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.8.1...v0.8.2
[0.8.1]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.7.5...v0.8.0
[0.7.5]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.7.4...v0.7.5
[0.7.4]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.7.3...v0.7.4
[0.7.3]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.7.2...v0.7.3
[0.7.2]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.7.1...v0.7.2
[0.7.1]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.7.0...v0.7.1
[0.7.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.6.1...v0.7.0
[0.6.1]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.6.0...v0.6.1
[0.6.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.4.2...v0.5.0
[0.4.2]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.4.0...v0.4.2
[0.4.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/santkoh/markdown-multi-tab-preview/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/santkoh/markdown-multi-tab-preview/releases/tag/v0.1.0
