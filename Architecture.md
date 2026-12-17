# Architecture

- [Bootstrap sequence, first frame and routing](Bootstrap-and-Routing) - The ordered startup that runs before runApp, the staged-restore swap with its confirmation, rollback and in-process restart, the work scheduled after the first frame, the synchronous splash redirect bridge and the full go_router route table.
- [Drift database, tables and migrations](Data-Model-and-Schema) - Ledgerly's single Drift database at schema version 8 — the ten tables and their foreign-key relationships, DAO responsibilities including the TransactionDao query surface, and the committed-snapshot migration workflow.
- [Enforced layer boundaries and import rules](Layer-Boundaries) - How Ledgerly polices import-level layering — the regex rules in import_analysis_options.yaml, the hand-written directive scanner in test/unit/architecture/layer_boundaries_test.dart, the shrink-only baseline, and the practical rules plus escape hatches for where a new file may import from.
- [Architecture overview and layer seams](Architecture-Overview)
- [Riverpod providers, controllers and codegen conventions](State-and-Providers) - How Ledgerly builds app-layer providers, writes stream-notifier controllers over immutable Freezed state, chooses keepAlive versus autoDispose (including the undo-window keepAlive-link pattern), satisfies the @Dependencies scoping contract riverpod_lint enforces, disables Riverpod 3 retry, and regenerates .g.dart after every provider edit.
- [UI system: theme, adaptive primitives and text scale](UI-System)
