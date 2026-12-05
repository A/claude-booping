# Coverage cross-check

| Unit test | Corpus case or drop rationale |
| --- | --- |
| `TestParsePairs::test_valid_pairs` | `sets-several-keys-in-one-call.txtar` |
| `TestParsePairs::test_value_with_equals_sign` | `value-keeps-every-equals-sign-after-the-first.txtar` |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-is-rejected.txtar` |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-is-rejected.txtar`, `malformed-append-pair-is-rejected.txtar` |
| `TestInterpolate::test_datetime_macro` | `stubbed-macro-is-interpolated-and-typed.txtar` (macro call with a format argument, pinned by stub); live execution in `real-macro-runs-its-command.txtar` |
| `TestInterpolate::test_date_macro` | `macro-rendered-date-stays-a-string.txtar` |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-is-interpolated-and-typed.txtar` (stubbed path has no `core.macros` declaration, so it cannot run); `stub-keyed-with-arguments-wins-over-the-bare-path.txtar` |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-is-rejected.txtar` |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-is-rejected.txtar` |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | Dropped: live-git macro coverage abandoned by plan decision; live macro execution through the CLI is `real-macro-runs-its-command.txtar` (M02/2.3) |
| `TestInterpolate::test_retired_head_token_is_a_literal` | `retired-at-tokens-are-literal-strings.txtar` |
| `TestInterpolate::test_literal_value` | `sets-a-key-to-a-literal-value.txtar` |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `literal-value-with-spaces-is-untouched.txtar` |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | `retired-at-tokens-are-literal-strings.txtar` |
| `TestInterpolate::test_retired_now_token_is_a_literal` | `retired-at-tokens-are-literal-strings.txtar` |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | Dropped: exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; covered by `playbook_transition_test.py::test_file_target_hook_updates_sibling_file` and `::test_file_target_hook_interpolates_instance` |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | Dropped: exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; covered by `playbook_transition_test.py::test_file_target_hook_updates_sibling_file` and `::test_file_target_hook_interpolates_instance` |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `coerces-an-integer.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `coerces-a-float.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `coerces-null.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `coerces-a-boolean.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `partly-numeric-string-stays-plain.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `yaml-1-1-boolean-word-is-quoted.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[@lead]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `a`) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[*star]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `b`) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[&anchor]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `c`) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[!bang]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `d`) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[%pct]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `e`) |
| ``TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[`tick]`` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `f`) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[a: b]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `g`) |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[ padded ]` | `syntax-sensitive-strings-keep-their-quotes.txtar` (key `h`) |
| `TestScalarTyping::test_macro_rendered_date_stays_a_string` | `macro-rendered-date-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | `stubbed-macro-is-interpolated-and-typed.txtar` (`planned`) |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | Dropped: live-git macro coverage abandoned by plan decision; live macro execution through the CLI is `real-macro-runs-its-command.txtar` (M02/2.3) |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | `macro-rendered-date-stays-a-string.txtar` (`created`) |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-to-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `preserves-other-keys-comments-and-body.txtar` |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-several-keys-in-one-call.txtar`; with a macro value, `stubbed-macro-is-interpolated-and-typed.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `remove-and-set-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-a-list-on-a-null-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-a-list-on-an-absent-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `append-twice-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-a-scalar-is-rejected.txtar` |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `pairs-removals-and-appends-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `nothing-to-do-is-rejected.txtar` (the CLI cannot tell an empty `--append` list from none) |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `prints-a-unified-diff-of-the-change.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `identical-second-call-prints-no-diff.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `append-twice-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `summary-goes-to-stderr-not-stdout.txtar` |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | `logs-under-home-when-the-marker-names-no-vault-path.txtar` (the log lands under the sandboxed `HOME`) |
