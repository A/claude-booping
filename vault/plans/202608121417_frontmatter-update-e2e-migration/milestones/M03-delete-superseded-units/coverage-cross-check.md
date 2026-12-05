# Coverage cross-check

| Unit test | Corpus case or recorded disposition |
| --- | --- |
| `TestParsePairs::test_valid_pairs` | `sets-multiple-keys-in-one-call.txtar` |
| `TestParsePairs::test_value_with_equals_sign` | `sets-multiple-keys-in-one-call.txtar` (the `goal='a = b'` pair) |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-pair-is-rejected.txtar` |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-is-rejected.txtar` |
| `TestInterpolate::test_datetime_macro` | `stubbed-macro-value-lands-typed.txtar` (the clock is pinned by a stub so the case is deterministic; the `core.macros.date` path with a format argument resolves through it) |
| `TestInterpolate::test_date_macro` | `macro-rendered-date-like-value-stays-a-string.txtar` (same resolution, asserted as the string it stays) |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-value-lands-typed.txtar` (the pinned literal, not a real date, lands in the file) |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-name-is-rejected.txtar` |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-in-a-value-is-rejected.txtar` |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | Dropped — live-git macro coverage consciously abandoned per plan decision; shell execution through the subprocess boundary is proven by `real-macro-execution-writes-command-output.txtar` (M02/2.3) |
| `TestInterpolate::test_retired_head_token_is_a_literal` | Dropped — the `@`-token system is retired; the only CLI behavior is literal pass-through, which every literal-value case asserts (a value carrying no Jinja marker lands verbatim) |
| `TestInterpolate::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `keeps-a-partly-numeric-string-plain.txtar` (the space-bearing value lands verbatim) |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | Dropped — retired `@`-token rationale: pass-through of a marker-free value is what every literal-value case asserts |
| `TestInterpolate::test_retired_now_token_is_a_literal` | Dropped — retired `@`-token rationale, as above |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | Dropped — exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; its intent is covered by `tests/commands/playbook_transition_test.py` (`test_file_target_hook_interpolates_instance`) |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | Dropped — exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; its intent is covered by `tests/commands/playbook_transition_test.py` (`test_file_target_hook_updates_sibling_file`) |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `coerces-int.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `coerces-float.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `coerces-null.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `coerces-bool.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `keeps-a-partly-numeric-string-plain.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `quotes-the-yaml-1-1-yes-word.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[@lead]` | `quotes-a-syntax-sensitive-string.txtar` (family representative `*star` asserted; the case description records that the family follows the same quoting rule) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[*star]` | `quotes-a-syntax-sensitive-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[&anchor]` | `quotes-a-syntax-sensitive-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[!bang]` | `quotes-a-syntax-sensitive-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[%pct]` | `quotes-a-syntax-sensitive-string.txtar` |
| ``TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[`tick]`` | `quotes-a-syntax-sensitive-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[a: b]` | `quotes-a-syntax-sensitive-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[ padded ]` | `quotes-a-syntax-sensitive-string.txtar` |
| `TestScalarTyping::test_macro_rendered_date_stays_a_string` | `macro-rendered-date-like-value-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | `stubbed-macro-value-lands-typed.txtar` (the `planned` key set through the date macro path) |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | Dropped — live-git macro coverage consciously abandoned per plan decision; replaced by `real-macro-execution-writes-command-output.txtar` (M02/2.3) |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | `macro-rendered-date-like-value-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-file-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `preserves-other-keys-and-body.txtar` |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-multiple-keys-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `sets-removes-and-appends-in-one-call.txtar` (removal combined with a set; the empty-value set it also exercises has its own gap case, `sets-a-key-to-an-empty-string.txtar`) |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-a-list-on-a-null-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-a-list-on-an-absent-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-a-scalar-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `sets-removes-and-appends-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `nothing-to-do-is-rejected.txtar` (the same bare invocation — no pairs, no appends, no removals — is the whole trigger) |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `stdout-is-a-unified-diff-of-the-change.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-an-existing-list.txtar` (its recorded stdout is the added-item diff) |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-drops-a-key.txtar` (its recorded stdout is the removed-line diff) |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `repeating-an-identical-set-is-a-no-op.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `success-summary-goes-to-stderr.txtar` |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` (the `[..]`-wildcarded `.booping.log` line) |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | Dropped — the corpus runner isolates `HOME`/`XDG_CONFIG_HOME` per sandbox (the conftest env mapping), so the real home is unreachable from any case by construction; where the log line lands is asserted by `logs-one-line-when-a-vault-is-attached.txtar` |