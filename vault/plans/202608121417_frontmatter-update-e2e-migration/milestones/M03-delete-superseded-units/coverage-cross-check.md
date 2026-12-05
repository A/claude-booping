# Coverage cross-check

| Unit test (`tests/commands/frontmatter_update_test.py`) | Corpus case or disposition |
|---|---|
| `TestParsePairs::test_valid_pairs` | `sets-a-key-with-a-literal-value.txtar`; `sets-multiple-keys-in-one-call.txtar` |
| `TestParsePairs::test_value_with_equals_sign` | `value-carrying-an-equals-sign.txtar` |
| `TestParsePairs::test_empty_key_exits_1` | `empty-key-pair-exits-1.txtar` |
| `TestParsePairs::test_no_equals_exits_1` | `malformed-pair-exits-1.txtar` |
| `TestInterpolate::test_datetime_macro` | `real-macro-runs-as-a-shell-command.txtar` (live execution) + `macro-rendered-date-stays-a-string.txtar` (date-shaped value lands); a live clock output is not byte-assertable, so the plan decision pins resolution with stubs |
| `TestInterpolate::test_date_macro` | `real-macro-runs-as-a-shell-command.txtar` + `macro-rendered-date-stays-a-string.txtar`; same clock rationale |
| `TestInterpolate::test_stubbed_macro_is_not_executed` | `stubbed-macro-value-lands-typed.txtar` (fixture `macro_stubs:` short-circuits execution) |
| `TestInterpolate::test_unknown_macro_path_exits_non_zero` | `unknown-macro-exits-2.txtar` (exit 2, path named on stderr, no traceback) |
| `TestInterpolate::test_malformed_jinja_exits_non_zero` | `malformed-jinja-exits-2.txtar` (exit 2, template error on stderr) |
| `TestInterpolate::test_git_commit_macro_runs_against_the_repo_dir` | Dropped per plan decision — live-git macro coverage consciously abandoned; real shell execution across the subprocess boundary is replaced by `real-macro-runs-as-a-shell-command.txtar` (M02/2.3) |
| `TestInterpolate::test_retired_head_token_is_a_literal` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` — a retired `@` token is just a literal value; the case's `lead=@lead` pair asserts an `@`-prefixed value lands unmangled |
| `TestInterpolate::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestInterpolate::test_literal_value_with_spaces_untouched` | `coercion-partly-numeric-stays-a-string.txtar` — a space-bearing value lands unmangled |
| `TestInterpolate::test_at_sign_prefix_not_interpolated` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` (`lead=@lead`) |
| `TestInterpolate::test_retired_now_token_is_a_literal` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` (`lead=@lead` — an `@` token is a literal) |
| `TestHookTokenising::test_quoted_macro_expression_survives_shlex` | Dropped — exercises `playbook_transition.dispatch_frontmatter_update`, not this CLI; covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_updates_sibling_file` |
| `TestHookTokenising::test_file_target_with_quoted_macro_expression` | Dropped — same dispatch path; covered by `tests/commands/playbook_transition_test.py::test_file_target_hook_interpolates_instance` |
| `TestScalarTyping::test_scalar_lands_typed[integer]` | `coercion-integer-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[float]` | `coercion-float-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[null]` | `coercion-null-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[boolean]` | `coercion-boolean-value.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[partly-numeric]` | `coercion-partly-numeric-stays-a-string.txtar` |
| `TestScalarTyping::test_scalar_lands_typed[yaml-1-1-boolean-word]` | `coercion-yaml-1-1-yes-stays-a-string.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[@lead]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` — all eight parametrizations (values `@lead`, `*star`, `&anchor`, `!bang`, `%pct`, `` `tick``, `a: b`, ` padded `) are one case |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[*star]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[&anchor]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[!bang]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[%pct]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| ``TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[`tick]`` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[a: b]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestScalarTyping::test_syntax_sensitive_string_keeps_its_quotes[ padded ]` | `coercion-syntax-sensitive-strings-keep-their-quotes.txtar` |
| `TestScalarTyping::test_macro_rendered_date_stays_a_string` | `macro-rendered-date-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_sets_planned_with_date_macro` | `macro-rendered-date-stays-a-string.txtar` — a date-shaped value lands in the frontmatter; the live clock is pinned with a stub per plan decision |
| `TestFrontmatterUpdateCLI::test_sets_commit_with_the_git_macro` | Dropped per plan decision — live-git macro coverage consciously abandoned; replaced by `real-macro-runs-as-a-shell-command.txtar` (M02/2.3) |
| `TestFrontmatterUpdateCLI::test_sets_created_with_date_macro` | `macro-rendered-date-stays-a-string.txtar` |
| `TestFrontmatterUpdateCLI::test_literal_value` | `sets-a-key-with-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_missing_plan_exits_1` | `missing-plan-file-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_malformed_pair_exits_1` | `malformed-pair-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_preserves_other_keys_and_body` | `preserves-other-keys-and-body.txtar` |
| `TestFrontmatterUpdateCLI::test_multiple_keys_at_once` | `sets-multiple-keys-in-one-call.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_key_and_add_empty` | `remove-drops-a-key.txtar` |
| `TestFrontmatterUpdateCLI::test_remove_only_no_pairs` | `remove-only-without-pairs.txtar` |
| `TestFrontmatterUpdateCLI::test_nothing_to_do_exits_1` | `nothing-to-do-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_null_key` | `append-creates-a-list-on-a-null-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_creates_list_on_absent_key` | `append-creates-a-list-on-an-absent-key.txtar` |
| `TestFrontmatterUpdateCLI::test_append_extends_existing_list` | `append-extends-an-existing-list.txtar` |
| `TestFrontmatterUpdateCLI::test_append_is_idempotent` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_append_onto_scalar_exits_1` | `append-onto-a-scalar-exits-1.txtar` |
| `TestFrontmatterUpdateCLI::test_append_alongside_pairs_and_removals` | `combined-pairs-removals-and-appends.txtar` |
| `TestFrontmatterUpdateCLI::test_append_only_still_reports_nothing_to_do_when_empty` | `nothing-to-do-exits-1.txtar` — a call carrying no values at all is the same CLI shape: no pairs, no removals, no append values |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[changed-value]` | `unified-diff-headers-on-stdout.txtar`; `sets-a-key-with-a-literal-value.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[append]` | `append-extends-an-existing-list.txtar` — the stdout diff is recorded |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[removal]` | `remove-only-without-pairs.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[unchanged-value-prints-nothing]` | `identical-second-call-is-a-silent-no-op.txtar` |
| `TestFrontmatterUpdateCLI::test_prints_a_unified_diff_of_the_change[idempotent-append-prints-nothing]` | `append-is-idempotent.txtar` |
| `TestFrontmatterUpdateCLI::test_summary_stays_on_stderr` | `success-summary-goes-to-stderr.txtar` |
| `TestFrontmatterUpdateCLI::test_logs_to_booping_log` | `logs-one-line-when-a-vault-is-attached.txtar` |
| `TestFrontmatterUpdateCLI::test_does_not_write_to_real_home` | `logs-under-the-home-dir-when-the-marker-carries-no-vault-path.txtar` — vault resolution through `home_dir` under the run's HOME; the "real home untouched" half is structural: the e2e runner sandboxes HOME per case |