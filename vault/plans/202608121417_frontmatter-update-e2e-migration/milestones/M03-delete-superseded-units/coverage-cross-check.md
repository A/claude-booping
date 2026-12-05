# Coverage cross-check

| Unit test (`frontmatter_update_test.py`) | Corpus case | Drop rationale / notes |
| --- | --- | --- |
| `TestParsePairs::test_valid_pairs` | `sets-multiple-keys-in-one-call.txtar` | |
| `TestParsePairs::test_value_with_equals_sign` | `equals-sign-in-value-stays-whole.txtar` | |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-pair-exits-1.txtar` | |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-exits-1.txtar` | |
| `TestInterpolate::test_datetime_macro` | `stubbed-macro-date-stays-a-string.txtar` | The real `date` clock is not deterministic in a corpus; the stub pins the same `%Y-%m-%d %H:%M` call shape. |
| `TestInterpolate::test_date_macro` | `stubbed-macro-date-stays-a-string.txtar` | As above. |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-value-lands-typed.txtar` | The stub lands with no macro declared anywhere, so the value can only come from the stub short-circuit. |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-exits-2.txtar` | |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-exits-2.txtar` | |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | — | Dropped per plan decision: live-git macro coverage consciously abandoned; `real-macro-execution-writes-command-output.txtar` replaces it, proving shell execution through the CLI subprocess boundary with a deterministic `echo 1`. |
| `TestInterpolate::test_retired_head_token_is_a_literal` | `retired-at-tokens-stay-literal.txtar` | |
| `TestInterpolate::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` | |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `keeps-partly-numeric-values-as-strings.txtar` | A value carrying spaces lands untouched. |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | `retired-at-tokens-stay-literal.txtar` | |
| `TestInterpolate::test_retired_now_token_is_a_literal` | `retired-at-tokens-stay-literal.txtar` | |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | — | Dropped per plan decision: exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; intent already covered by `playbook_transition_test.py` (`test_file_target_hook_updates_sibling_file`, `test_file_target_hook_interpolates_instance`). |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | — | Dropped for the same reason: `playbook_transition`'s hook dispatch, covered by the two named tests above. |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `coerces-integer-values.txtar` | |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `coerces-float-values.txtar` | |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `coerces-null-values.txtar` | |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `coerces-boolean-values.txtar` | |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `keeps-partly-numeric-values-as-strings.txtar` | |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `quotes-yaml-1-1-boolean-words.txtar` | |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes` (all 8 parametrized values: `@lead`, `*star`, `&anchor`, `!bang`, `%pct`, `` `tick ``, `a: b`, ` padded `) | `quotes-syntax-sensitive-strings.txtar` | All eight values set in one call; the expected file bytes assert each quoted literal. |
| `TestScalarTyping::test_macro_rendered_date_stays_a_string` | `stubbed-macro-date-stays-a-string.txtar` | |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | `stubbed-macro-date-stays-a-string.txtar` | The unit's `NOW_EXPR` (`%Y-%m-%d %H:%M`) against the real clock; the corpus pins the same call through a stub. |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | — | Dropped per plan decision: live-git macro coverage consciously abandoned; `real-macro-execution-writes-command-output.txtar` replaces it. |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | `stubbed-macro-date-stays-a-string.txtar` | As `test_sets_planned_with_date_macro`. |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` | |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-file-exits-1.txtar` | |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-exits-1.txtar` | |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `preserves-other-keys-and-body.txtar` | |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-multiple-keys-in-one-call.txtar` | |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `remove-and-set-empty-value.txtar` | |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-drops-a-key.txtar` | |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-exits-1.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-list-on-null-key.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-list-on-absent-key.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-existing-list.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `identical-append-twice-is-idempotent.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-scalar-exits-1.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `combined-set-remove-append.txtar` | |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `nothing-to-do-exits-1.txtar` | Same code path: a call carrying no pairs, removals or appends. |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `diff-headers-on-stdout.txtar` | |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-existing-list.txtar` | Its stdout section records the `+- def-456` hunk. |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-drops-a-key.txtar` | Its stdout section records the `-business_goal: x` hunk. |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `identical-second-call-is-a-silent-no-op.txtar` | |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `identical-append-twice-is-idempotent.txtar` | |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `summary-line-goes-to-stderr.txtar` | |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` | |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | `logs-one-line-when-a-vault-is-attached.txtar` | The e2e harness itself maps `HOME`/`XDG_CONFIG_HOME` to sandbox roots (`e2e/conftest.py`), so every case runs away from the developer's real home; the log case asserts the write lands in the sandbox vault and nothing outside it. |
