# Coverage cross-check

| Unit test | Corpus case / rationale |
| --- | --- |
| `TestParsePairs::test_valid_pairs` | `sets-multiple-keys-in-one-call.txtar` |
| `TestParsePairs::test_value_with_equals_sign` | `keeps-a-value-with-equals-sign.txtar` |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-pair-exits-1.txtar` |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-exits-1.txtar` |
| `TestInterpolate::test_datetime_macro` | Dropped: real-clock macro; its shell-execution guarantee is proven by `real-macro-executes-and-lands-typed.txtar` and the deterministic form by `stubbed-date-macro-stays-a-string.txtar`. |
| `TestInterpolate::test_date_macro` | Dropped: same clock rationale as `test_datetime_macro`. |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-lands-typed.txtar` |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-exits-2.txtar` |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-exits-2.txtar` |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | Dropped per plan decision (live-git coverage abandoned); replaced by `real-macro-executes-and-lands-typed.txtar` (M02/2.3), which proves the same subprocess-boundary execution with a deterministic `echo` macro. |
| `TestInterpolate::test_retired_head_token_is_a_literal` | `sets-a-key-with-a-literal-value.txtar` — non-Jinja values pass through untouched. |
| `TestInterpolate::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `keeps-a-value-with-equals-sign.txtar` — the value carries spaces through untouched. |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | `keeps-syntax-sensitive-strings-as-strings.txtar` (`at=@lead`). |
| `TestInterpolate::test_retired_now_token_is_a_literal` | `sets-a-key-with-a-literal-value.txtar` |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | Dropped per plan decision: exercises `playbook_transition.dispatch_frontmatter_update`, covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_updates_sibling_file`. |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | Dropped per plan decision: same dispatch path, covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_interpolates_instance`. |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `coerces-int-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `coerces-float-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `coerces-null-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `coerces-bool-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `keeps-partly-numeric-value-a-string.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `quotes-string-that-would-reload-as-another-type.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes` (all 8 params) | `keeps-syntax-sensitive-strings-as-strings.txtar` — every param value (`@lead`, `*star`, `&anchor`, `!bang`, `%pct`, `` `tick ``, `a: b`, `" padded "`) is set in the one call and asserted to reload as itself. |
| `TestScalarTyping::test_macro_rendered_date_stays_a_string` | `stubbed-date-macro-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | Dropped: real-clock macro; deterministic replacement `stubbed-date-macro-stays-a-string.txtar`. |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | Dropped per plan decision (live-git abandoned); replaced by `real-macro-executes-and-lands-typed.txtar`. |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | Dropped: same clock rationale as `test_sets_planned_with_date_macro`. |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `preserves-other-keys-and-body.txtar` |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-multiple-keys-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `remove-and-set-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-list-on-null-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-list-on-absent-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-scalar-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `combined-pairs-removals-and-appends.txtar` |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `nothing-to-do-exits-1.txtar` — the CLI form of an empty append set is the same no-argument call the case asserts. |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `sets-a-key-with-a-literal-value.txtar` — stdout asserts the `--- `/`+++ `/`@@` headers and the `-`/`+` lines. |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `second-identical-call-is-a-silent-no-op.txtar` — the second identical set prints no diff. |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `success-summary-goes-to-stderr.txtar` — stdout carries only the diff, stderr the `updated …` line. |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` — the corpus form attaches the vault via a `.booping` marker and asserts the one `[..]`-wildcarded `[frontmatter-update]` log line. |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | Dropped: HOME/`XDG_CONFIG_HOME` sandboxing is structural to the txtar runner (the conftest spec maps both onto the sandbox for every case), so no CLI-observable behavior remains beyond the vault-scoped write already asserted by `logs-one-line-when-a-vault-is-attached.txtar`. |