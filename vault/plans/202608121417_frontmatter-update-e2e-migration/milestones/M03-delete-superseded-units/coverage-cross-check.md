# Coverage cross-check

Every test in the deleted `booping-python/tests/commands/frontmatter_update_test.py`, mapped to its corpus case under `booping-python/e2e/cases/frontmatter-update/` or to a recorded drop rationale.

| Unit test | Corpus case / drop rationale |
| --- | --- |
| `TestParsePairs::test_valid_pairs` | `sets-multiple-keys-in-one-call.txtar` |
| `TestParsePairs::test_value_with_equals_sign` | `pair-value-with-equals-sign-is-split-on-first.txtar` |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-pair-is-rejected.txtar` |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-is-rejected.txtar` |
| `TestInterpolate::test_datetime_macro` | `macro-rendered-date-stays-a-string.txtar` — the `date` command's clock is nondeterministic, so the corpus pins the value via a stub; the live-execution boundary is proven by `real-macro-execution-writes-command-output.txtar` |
| `TestInterpolate::test_date_macro` | `macro-rendered-date-stays-a-string.txtar` — same rationale as `test_datetime_macro` |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-value-lands-typed.txtar` — the stub short-circuits execution; the value lands typed |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-name-is-rejected.txtar` — exit 2, stderr names the path, no traceback |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-is-rejected.txtar` — exit 2, stderr names the error, no traceback |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | Dropped per plan decision: live-git macro coverage consciously abandoned; `real-macro-execution-writes-command-output.txtar` (M02/2.3) replaces it with a deterministic real-command macro |
| `TestInterpolate::test_retired_head_token_is_a_literal` | `sets-a-key-with-a-literal-value.txtar` — a value carrying no Jinja passes through `interpolate` untouched |
| `TestInterpolate::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` — same pass-through rationale |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `sets-a-key-with-a-literal-value.txtar` — same pass-through rationale |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | `sets-a-key-with-a-literal-value.txtar` — `@`-prefixed values carry no Jinja and pass through; the `@lead` form additionally appears in `syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestInterpolate::test_retired_now_token_is_a_literal` | `sets-a-key-with-a-literal-value.txtar` — same pass-through rationale |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | Dropped per plan decision: exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_updates_sibling_file` |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | Dropped per plan decision: same rationale; covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_interpolates_instance` |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `integer-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `float-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `null-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `boolean-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `numeric-prefix-string-stays-plain.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `yaml-1-1-yes-stays-a-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes` (all 8 params) | `syntax-sensitive-strings-keep-their-quotes.txtar` — all 8 values set as separate keys, each recorded quoted in the expected bytes |
| `TestScalarTyping::test_macro_rendered_date_stays_a_string` | `macro-rendered-date-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | `macro-rendered-date-stays-a-string.txtar` — stubbed date macro; live clock nondeterministic, as for the `TestInterpolate` date rows |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | Dropped per plan decision: replaced by `real-macro-execution-writes-command-output.txtar` (M02/2.3), as for `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | `macro-rendered-date-stays-a-string.txtar` — stubbed date macro, same rationale |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-file-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `sets-a-key-with-a-literal-value.txtar` — the expected file bytes assert the full resulting frontmatter and untouched body |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-multiple-keys-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `remove-key-with-empty-value-set.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-a-list-on-a-null-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-a-list-on-an-absent-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `identical-append-twice-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-a-scalar-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `pairs-removals-and-appends-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `append-only-call-with-no-operations-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `stdout-carries-a-unified-diff.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-an-existing-list.txtar` — stdout asserts the appended-item hunk |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-drops-a-key.txtar` — stdout asserts the removed-line hunk |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `identical-second-call-is-a-silent-no-op.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `identical-append-twice-is-idempotent.txtar` — the second run's stdout carries no diff |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `summary-line-goes-to-stderr.txtar` |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | Dropped: the txtar runner isolates `HOME`/`XDG_CONFIG_HOME` to sandbox roots for every case, so a real-home write is structurally impossible in the corpus; all 34 cases run under that isolation |