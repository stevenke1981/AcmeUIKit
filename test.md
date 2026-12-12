# test.md

## 自動檢查

```bash
cargo fmt --all -- --check
cargo check --workspace --all-targets
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

## Headless logic regression tests

```bash
cargo test -p acme-ui --test pure_logic
```

These integration tests cover HSL conversion, theme token invariants, compatibility
between Size and ControlSizes, typography/spacing/radius/motion scales, and string
helpers. Additional public API tests cover Scale mapping/inversion (including negative
and degenerate domains, reversed ranges, bands and tick count clamping), ScaleType
variants, and the required/min_length/max_length/pattern/email form validators
(`min_length`/`max_length` count `char`s, not UTF-8 bytes). Pagination,
masked/pin/number inputs, rating and slider calculations are private or only observable
through rendering; FormMessage has no public validation query, and
validation_border_color needs `App`; none of these are covered by the headless tests.
They do not initialize GPUI or open a window. Full workspace checks also build
Gallery's GPUI platform backend, which requires the native development packages
listed in README. Passing these
tests does not validate rendering, assistive technology, or OS preference detection.

## Gallery Smoke Test

1. 啟動 `cargo run -p acme-gallery`。
2. 視窗可正常開啟，沒有 panic。
3. 點選 Theme 按鈕，Light/Dark 背景、文字、Card 與 border 同步改變。
4. 點選 Counter 按鈕，數字遞增。
5. 點選 Reset，數字歸零。
6. 點選 Switch，thumb 位置與文字狀態改變。
7. 點選進度 +/-，值限制在 0–100。
8. 點選 Tabs 按鈕，選取狀態改變。
9. Disabled button 不觸發 callback。
10. 1280×800 與 1024×700 下內容不重疊。

## Theme 邊界

- 主文字對 background 有足夠可讀性。
- muted text 仍可辨識。
- Primary/Danger button 的文字清楚。
- Focus/selected ring 不被 border 吃掉。

## 平台

- Windows 10/11 + MSVC：必測。
- Ubuntu Wayland/X11：CI 或人工抽測。
- macOS：至少能完成 `cargo check`。

## 失敗分類

- Dependency：GPUI/Zed revision 無法下載或 API 改變。
- Compile：trait import、builder API 或 callback signature 不相容。
- Render：視窗可開但 layout/顏色錯誤。
- Interaction：callback 未更新 entity 或未 `cx.notify()`。
- Platform：只在特定 OS 編譯失敗。

## Roving focus regression and Gallery smoke

`CARGO_NET_OFFLINE=true cargo test -p acme-ui --test roving_focus` runs headless
navigation regressions without a GPUI window. This does not test event dispatch
or rendering.

In the live Gallery's SegmentedControl demo, click a segment and use Left/Right
and Home/End. Check that selection updates immediately, clamps at either end,
and that clicking the selected segment or pressing a boundary key does not
change selection. Tab to and away from the control and check its focus border
in both Light and Dark themes. Up/Down should not change selection. Screen-reader
semantics are not implemented; this smoke check makes no accessibility claim.
