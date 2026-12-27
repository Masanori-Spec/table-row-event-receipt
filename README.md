# TableRowEventReceipt v1.0

[配布ZIPをダウンロード](./TableRowEventReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline migration and regression receipts for Swing **DefaultTableModel**. Moving an inclusive row interval to its final start index is different from inserting at an original-list gap. Equal row values can hide a change of actual row-vector identity; resizing, inserting, or removing has separate value and event consequences. Compare explicitly permitted operation sequences and preserve chosen evidence with a bounded minimal repair verified on the real JDK.

Example: rows [0,1,2,3,4] (synthetic row IDs). `moveRow(1,2,3)` moves IDs 1 and 2 to final positions 3 and 4, leaving [0,3,4,1,2]. Treating 3 as an original insertion gap leaves that block in place. The first example replaces the mistaken gap operation with the explicit final-index move. The notification range covers positions 1 through 4, not just the moved block.

## Run offline

Linux, Python 3.12 standard library and OpenJDK 21.0.13.1 source-file launcher; Swing headless, serial EDT. No packages, network, actual UI window, real input or external callbacks. Other runtime/platform returns HOLD.

From the extracted directory, use fresh output paths:

```sh
python3 -B table_row_event.py plan examples/01-final-index-vs-original-gap.json --out receipt.json --export replay
python3 -B table_row_event.py check examples/01-final-index-vs-original-gap.json receipt.json
python3 -B replay/replay.py replay/recipe.json --out-dir evidence
```

Compare resulting trace/evidence with replay/trace.json, Main.final and Main.evidence.json. The included walkthrough is this actual CLI result. Exit 0 match/repair or check success, 3 HOLD, 2 malformed input/output conflict.

## Contract

JSON version 1, 1–8 steps, 1–4 named fixtures, 1–60 unique observation views. Fixture: `{"columns":2,"rows":[[0,1],[2],[]]}`. 0–6 columns, 0–8 initial rows, up to 6 values per input row. Values -1 = null, 0..9 = synthetic integer. Initial and inserted vectors are sized to column count (short null-padded, long truncated). A stable per-epoch ID is assigned to each distinct actual row vector in native encounter order. Same values may have different IDs. Removed IDs are not reused even when row count grows again. Reset starts a new epoch; IDs across epochs do not mean same reference. Default header names A..F. No arbitrary vectors or alias mutation.

Every step has an `old` operation plus 1–5 distinct `choices`; first choice is proposed baseline. Operations `{"op":"...", "args":[...]}`:

- noop, reset (new model using fixture)
- move(start,end,to): inclusive source; final index to. move_gap(start,end,gap): gap in original rows, normalizes by counting moved rows before gap. Both explicitly guard invalid source/destination; inside or immediately after the block normalizes to same start, but still calls native moveRow and may notify.
- row_count(count 0..12), column_count(count 0..6)
- append(values...), insert(index, values...), remove(index)
- set(row,column,value), set_id(row-vector ID,column,value): latter resolves a current live row, guards absent IDs/invalid columns, then calls setValueAt.
- notify_data (fireTableDataChanged), notify_structure (fireTableStructureChanged)

Index operands -2..24, column index -2..8, max live 20 rows within 8 steps. Java actual invalid insert/remove/set are allowed only in this bounded range and their observed ArrayIndexOutOfBoundsException and post-state are compared as known_exception; the tool does not execute invalid raw moveRow. Guard is an explicit composed wrapper, not native moveRow error behavior. Known exceptions are observations, not endorsements; require status/result views to preserve or avoid them. No exception recovery or application-level behavior claimed.

View target old preserves an old observation, candidate preserves baseline, soft prefers fewer changed observations. Stage 0 initial, later stages post-operation. Metrics include full state, table_state, row_ids, data, headers, columns, allocated_rows, event_types, event_ranges, event_columns, event_row_ids, event_covered_positions, event_uncovered_positions, event_extra_positions, changed_addresses, moved_row_ids, normalized_to, shifted_row_ids, added_row_ids, removed_row_ids, changed_retained_cells, discarded_nonnull_cells, new_null_cells, event_only, and payload_truncated/padded. Actual event contains type/first/last/column, callback data, row IDs, column count, source and EDT. Output evidence is deterministic JSON bytes, not a visual table.

For an INSERT/DELETE event, event-covered positions refer to the inserted post-state/deleted pre-state interval. Other positions can shift due to an ordinary structural change. `event_uncovered_positions` is the positional state difference outside this interval, **not a missed-event diagnosis**. For UPDATE, coverage is based on declared row interval; a column-specific update has an additional column field. On a data-wide event [0,2147483647] and HEADER_ROW [-1,-1], coverage is bounded to actual rows; those raw sentinel values are retained. Compare observations at matching epoch.

The planner minimizes changed sites, then changed views relative to candidate, then lexicographic choice indices. It completes the entire earliest feasible change depth (including checking native agreement for every candidate examined at that depth). Cap 1..10000, default 10000; cap before completing proof, infeasible, unsupported runtime, or native mismatch returns HOLD with no selected recipe. No claim of optimum outside explicit choices.

## Useful boundaries observed on pinned runtime

- The moved source is inclusive, destination is final start. Multiple-row right move rotates the union of old/new intervals; a no-op same-position move still issues an UPDATE range. An original gap inside a block or right after it normalizes to this no-op.
- Identical cell values do not establish row-vector identity. After movement, an index edit may affect a different row; an explicitly selected live row ID resolves a new index.
- Shrinking row count removes old vectors; regrowth adds new null vectors. Shrinking columns truncates values; regrowth null-pads surviving row vectors. Zero columns may still have rows. Setting same row count emits no event; setting same column count emits HEADER_ROW update.
- Same-value setValueAt still emits a cell UPDATE. Data notification and structure notification can both occur with no value change, but raw range differs. Event interval from removal refers to removed pre-state positions even when listener observes only post-state.
- Insert/delete normally shift rows outside event interval; event range alone is not whole positional change. For valid moves all changed positions were covered in the tested matrix.

Official API documents inclusive movement, final start, row resizing and event coordinates. Exact row-vector identity persistence, event ordering/ranges and exception behavior are pinned observations, not universal guarantees for other model subclasses/JDK versions. Scope excludes JTable, sorter/filter, visual rendering, user data, Vector aliasing, custom TableModel/listeners, arbitrary callbacks, concurrency and raw invalid move tests.

## Evidence and difference

TableViewReceipt handles row sorter/filter view/model indices and stale updater behavior, explicitly excluding row insertion/deletion. ColumnMapReceipt diagnoses visible TableColumn identity and header/identifier mapping; ListSelectionReceipt tracks interval/anchor/lead selection. This tool operates only on DefaultTableModel inclusive move/gap semantics, per-epoch row vector identity, row/column resizing, cell mutation, and TableModelEvent evidence.

The JDK supplies operations but no bounded preservation planner or receipt. tests/oracle.py independently splices immutable row records (runtime model rotates a contiguous interval) and exhaustively compares candidates against actual JVM. tests/matrix.py (four shards) and separate tests/TableRowSweep.java broaden checks, tests/release.py exercises public CLI, standalone replay, invalid contracts and HOLD. See VALIDATION.md.

Official references (Java SE 21):
- [DefaultTableModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/table/DefaultTableModel.html)
- [TableModelEvent](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/event/TableModelEvent.html)
- [AbstractTableModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/table/AbstractTableModel.html)
- [TableModel](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/javax/swing/table/TableModel.html)

MIT, preserving inherited notices. Independent implementation and public native API observations, no JDK source copied.
