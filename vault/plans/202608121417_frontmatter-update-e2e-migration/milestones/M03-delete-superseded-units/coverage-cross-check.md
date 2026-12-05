# Coverage cross-check

| Unit test (`tests/commands/frontmatter_update_test.py`) | Corpus case or drop rationale |
| --- | --- |
| `TestParsePairs::test_valid_pairs` | `sets-a-key-with-a-literal-value.txtar` |
| `TestParsePairs::test_value_with_equals_sign` | `a-value-carrying-an-equals-sign.txtar` |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-pair-is-an-error.txtar` |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-is-an-error.txtar` |
| `TestInterpolate::test_datetime_macro` | `macro-rendered-date-like-value-stays-a-string.txtar` — stubbed stand-in; a live clock is nondeterministic, the rendered date-like string is the contract |
| `TestInterpolate::test_date_macro` | `macro-rendered-date-like-value-stays-a-string.txtar` — stubbed stand-in, as above |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-value-lands-typed.txtar` — the fixture config declares no real macro at the stubbed path, so the value lands only if the stub short-circuits resolution |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-name-is-an-error.txtar` |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-is-an-error.txtar` |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | Dropped — live-git macro coverage consciously abandoned per the plan decision; `real-macro-execution-lands-the-command-output.txtar` proves live execution through the subprocess boundary with a deterministic `echo` macro |
| `TestInterpolate::test_retired_head_token_is_a_literal` | `ambiguous-string-is-quoted.txtar` — the `@lead` family: an `@`-prefixed value is a literal, never interpolated |
| `TestInterpolate::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `numeric-looking-string-stays-a-string.txtar` |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | `ambiguous-string-is-quoted.txtar` |
| `TestInterpolate::test_retired_now_token_is_a_literal` | `ambiguous-string-is-quoted.txtar` |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | Dropped — exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_updates_sibling_file` per the plan decision |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | Dropped — same surface as above; covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_interpolates_instance` per the plan decision |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `integer-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `float-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `null-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `boolean-value-lands-typed.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `numeric-looking-string-stays-a-string.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `yaml-1-1-yes-stays-a-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes` (all 8 parametrizations: `@lead`, `*star`, `&anchor`, `!bang`, `%pct`, `` `tick ``, `a: b`, ` padded `) | `ambiguous-string-is-quoted.txtar` — all 8 values set in one call, each asserted quoted in the resulting bytes |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | `macro-rendered-date-like-value-stays-a-string.txtar` — stubbed stand-in, as above |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | Dropped — live-git macro coverage consciously abandoned per the plan decision; replaced by `real-macro-execution-lands-the-command-output.txtar` |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | `macro-rendered-date-like-value-stays-a-string.txtar` — stubbed stand-in, as above |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-file-is-an-error.txtar` |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-is-an-error.txtar` |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `preserves-other-keys-and-body.txtar` |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-multiple-keys-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `pairs-removals-and-appends-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-is-an-error.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-a-list-on-a-null-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-a-list-on-an-absent-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-a-scalar-is-an-error.txtar` |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `pairs-removals-and-appends-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `append-only-call-with-nothing-to-append-is-an-error.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `sets-a-key-with-a-literal-value.txtar` — stdout carries the `---`/`+++`/`@@` diff |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `setting-an-unchanged-value-prints-no-diff.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `success-summary-goes-to-stderr.txtar` |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | `logs-to-the-home-resolved-vault.txtar` — the write lands under the fixture home's resolved vault; every corpus case pins `HOME` to a fixture root, so no case can reach a machine's real home |