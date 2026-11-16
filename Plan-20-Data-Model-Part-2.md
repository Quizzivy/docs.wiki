_Part 2 of 3 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-1) · [Next](Plan-20-Data-Model-Part-3)_

## 13. Migration inventory

goose, SQL, forward-only, one concern per file (§13.7). Every phase task names
the file it adds.

| File | Creates | Phase |
|---|---|---|
| `00001_create_schema_and_extensions.sql` | schema `app`, `pg_trgm`, `unaccent`, `app.immutable_unaccent()`, public revoke | 0 |
| `00002_create_enums.sql` | seven enum types | 0 |
| `00003_create_updated_at_trigger.sql` | `app.set_updated_at()` | 0 |
| `00004_create_users.sql` | `users`, `user_identities` | 1 |
| `00005_create_refresh_tokens.sql` | `refresh_tokens` | 1 |
| `00006_create_classes.sql` | `classes`, `class_join_codes` | 1 |
| `00007_create_class_members.sql` | `class_members` | 1 |
| `00008_create_audit_log.sql` | `audit_log` | 1 |
| `00009_grant_app_role.sql` | grants + default privileges for `quizzivy_app` | **1** |
| `00010_create_media_assets.sql` | `media_assets` | 2 |
| `00011_create_questions.sql` | `questions` | 2 |
| `00012_create_question_options.sql` | `question_options` | 2 |
| `00013_create_question_blanks.sql` | `question_blanks`, `question_blank_answers` | 2 |
| `00014_restrict_audio_max_plays_to_audio.sql` | CHECK on `questions` [D-04] | 2 |
| `00015_create_tests.sql` | `tests`, `test_sections`, `test_section_questions` | 2 |
| `00016_create_test_versions.sql` | `test_versions`, `test_version_sections` | 2 |
| `00017_create_test_version_content.sql` | `test_version_questions`, `_options`, `_blanks`, `_blank_answers` | 2 |
| `00018_create_assignments.sql` | `assignments` | 3 |
| `00019_create_assignment_targets.sql` | `assignment_classes`, `assignment_students` | 3 |
| `00020_create_attempts.sql` | `attempts` | 3 |
| `00021_create_attempt_answers.sql` | `attempt_answers` | 3 |
| `00022_add_assignment_draft_state.sql` | assignment publication state | 3 |
| `00023_create_attempt_events.sql` | `attempt_events` | 3 |
| `00024_create_attempt_audio_plays.sql` | `attempt_audio_plays` | 3 |
| `00025_widen_grading_queue_to_timed_out.sql` | grading queue index | 4 |
| `00026_add_classes_archived_at.sql` | class archive state | 4 |
| `00027_let_a_draft_be_archived.sql` | archive unpublished tests | 4 |
| `00028_add_attempts_teacher_note.sql` | attempt review notes | 4 |
| `00029_index_integrity_retention.sql` | integrity retention index | 5 |
| `00030_test_version_sequence.sql` | monotonic publication counter | Admin change request |
| `00031_allow_no_focus_loss.sql` | no-departure integrity policy | Admin change request |
| `00032_add_option_content.sql` | bounded inline documents on normalized bank/snapshot options | Word W-05a |
| `00033_add_question_content.sql` | bounded prompt/explanation documents on bank/snapshot questions | Word W-05b |
| `00034_add_question_gap_bindings.sql` | stable gap bindings on bank/snapshot blanks | Word W-06b |
| `00035_add_question_group_ownership.sql` | Independent bank/test group ownership and ordered member columns | Word W-07 |
| `00036_index_question_group_members.sql` | Concurrent group-member identity and ordinal indexes | Word W-07 |
| `00037_create_question_group_graph.sql` | Ordered units, materials, cloze targets, protected media/recording bindings | Word W-07 |
| `00038_index_version_question_sections.sql` | Concurrent section identity index for frozen questions | Word W-08 |
| `00039_create_version_group_graph.sql` | Independent immutable group/unit/material/recording snapshots | Word W-08 |
| `00040_create_group_audio_plays.sql` | Shared recording counters and append-only gesture receipts | Word W-09 |
| `00041_version_test_delivery.sql` | Immutable delivery algorithm marker | Word W-09d |
| `00042_create_word_import_sources.sql` | Private source intake, upload journal and immutable source sets | Word W-10a |
| `00043_create_word_import_runs.sql` | Fenced processing runs and append-only run events | Word W-11a |
| `00044_create_word_import_artifacts.sql` | Private stage artifact sets and object journal | Word W-13b |
| `00045_create_word_import_drafts.sql` | One revisioned review draft per import, plus a kept-aside reprocessed candidate | Word W-18 |
| `00046_create_word_import_commits.sql` | One append-only commit record per import linking the approved revision to its test | Word W-20 |
| `00047_add_word_import_run_profile.sql` | Recognition profile a run was scheduled with | Word W-14 |
| `00048_allow_legacy_word_sources.sql` | Legacy `.doc` sources | Word W-13 |
| `00049_index_question_group_bank_recency.sql` | Bank group listing ordered by recency | Word W-07 |
| `00050_add_word_import_files_removed_at.sql` | When retention removed an import's files, and the index its sweep reads | Word D-08 |
| `00051_grant_word_import_draft_delete.sql` | Lets the retention sweep delete a review draft when it removes an import's files | Word D-08 |
| `00052_allow_pdf_import_sources.sql` | PDF sources | Word D-10 |
| `00053_create_maintenance_windows.sql` | `maintenance_windows`, read-only for the app role | R1 (T-R1.12) |
| `00054_create_roles_and_permissions.sql` | `permissions`, `roles`, `role_permissions`, the built-in rows and their guard triggers; read-only for the app role | R2 (T-R2.1), D-21 |
| `00055_create_student_like_roles_view.sql` | `student_like_roles`, the strict student predicate | R2 (T-R2.1), D-24 |
| `00056_add_users_role_id.sql` | `users.role_id`, backfilled, `NOT NULL NOT VALID`, with the legacy-role sync trigger | R2 (T-R2.2), D-25 |
| `00057_index_users_role_id.sql` | `users_role_id_active_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.2) |
| `00058_add_users_session_epoch.sql` | `users.session_epoch` | R2 (T-R2.2) |
| `00059_add_users_last_admin_guard.sql` | the `users_last_admin` trigger, the schema's first `SECURITY DEFINER` function | R2 (T-R2.2), D-26 |
| `00060_add_tests_owner.sql` | `tests.owner_id`, backfilled from `created_by`, `NOT NULL NOT VALID`, with `app.fill_owner_from_created_by()` and its fill trigger | R2 (T-R2.9), D-22 |
| `00061_add_questions_owner.sql` | `questions.owner_id`, the same way | R2 (T-R2.9), D-22 |
| `00062_add_question_groups_owner.sql` | `question_groups.owner_id`, the same way | R2 (T-R2.9), D-22 |
| `00063_add_media_assets_owner.sql` | `media_assets.owner_id` from `uploaded_by`, with `app.fill_owner_from_uploaded_by()` | R2 (T-R2.9), D-22 |
| `00064_add_users_created_by.sql` | `users.created_by`, nullable, `ON DELETE SET NULL` | R2 (T-R2.9), D-22 |
| `00065_add_classes_teacher.sql` | `classes.teacher_id` from the oldest active Admin, `NOT NULL NOT VALID`, with `classes_fill_teacher` | R2 (T-R2.9), D-23 |
| `00066_add_tests_owner_fkey.sql` | `tests_owner_id_fkey`, `ON DELETE RESTRICT`, apart from its column | R2 (T-R2.9) |
| `00067_add_questions_owner_fkey.sql` | `questions_owner_id_fkey`, `ON DELETE RESTRICT`, apart from its column | R2 (T-R2.9) |
| `00068_add_question_groups_owner_fkey.sql` | `question_groups_owner_id_fkey`, `ON DELETE RESTRICT`, apart from its column | R2 (T-R2.9) |
| `00069_add_media_assets_owner_fkey.sql` | `media_assets_owner_id_fkey`, `ON DELETE RESTRICT`, apart from its column | R2 (T-R2.9) |
| `00070_add_classes_teacher_fkey.sql` | `classes_teacher_id_fkey`, `ON DELETE RESTRICT`, apart from its column | R2 (T-R2.9) |
| `00071_index_classes_teacher.sql` | `classes_teacher_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00072_index_tests_owner.sql` | `tests_owner_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00073_index_questions_owner.sql` | `questions_owner_bank_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00074_index_question_groups_owner.sql` | `question_groups_owner_bank_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00075_index_media_assets_owner.sql` | `media_assets_owner_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00076_index_users_created_by.sql` | `users_created_by_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00077_index_assignments_creator.sql` | `assignments_creator_idx`, built `CONCURRENTLY` (no transaction) | R2 (T-R2.10) |
| `00078_add_join_code_encryption.sql` | `class_join_codes.code_ciphertext`, `key_id`, `lookup_scheme` and their four checks; Down refuses a live scheme-2 code | R2 (T-R2.14a), D5, D-27 |
| `00079_revoke_temporary_from_public.sql` | revokes `TEMPORARY` on the database from `PUBLIC`; a no-op with a notice where the migration role does not own the database | fix for #194 |
| `00080_create_notifications.sql` | `notifications`, its four checks, `UNIQUE (user_id, dedupe_key)`, three indexes and the `updated_at` trigger | R4 (T-R4.10a), D-28 |
| `00081_create_notification_preferences.sql` | `notification_preferences`, `notification_preferences_event_check` and the `updated_at` trigger | R4 (T-R4.10a), D-28 |
| `00082_add_media_assets_library_fields.sql` | `media_assets.display_name`, `default_max_plays`, `replaced_by` and their four constraints | R4 (T-R4.17a), D-29 |
| `00083_add_media_assets_dimensions.sql` | `media_assets.width`, `height` and their three checks | R4 (T-R4.17a), D-29 |
| `00084_widen_media_assets_audio_bytes.sql` | `media_assets_bytes_by_kind` in place of `media_assets_bytes_check`; Down re-adds the old rule `NOT VALID` | R4 (T-R4.17a), D-29, DG-63 |
| `00085_add_users_profile_fields.sql` | `users.display_name`, `phone`, `avatar_key`, `locale`, `time_zone` and four checks | R4 (T-R4.7), D-30 |
| `00086_add_users_preferences.sql` | `users.preferences` and object/8192-byte checks | R4 (T-R4.7), D-30 |
| `00087_add_questions_level_skill.sql` | Nullable bank `level` and `skill`, with closed CHECK sets | R4 (T-R4.15), D-31 |
| `00088_add_test_version_questions_level_skill.sql` | Nullable frozen `level` and `skill`, with closed CHECK sets | R4 (T-R4.15), D-31 |
| `00089_add_word_import_draft_counts.sql` | `word_import_drafts.open_action_count` and `open_confirm_count`, each nullable and checked not negative, no default | R4 (T-R4.21), D-40 |
| `00090_allow_text_import_sources.sql` | `word_import_sources_format_check` admits `text`; Down restores the file-only check `NOT VALID` | R4 (T-R4.55), D-41 |
| `00091_add_word_import_sources_characters.sql` | `word_import_sources.characters`, `word_import_sources_characters_range` (1 to 100000) and `word_import_sources_characters_format` (non-null exactly when `format = 'text'`) | R4 (T-R4.55), D-41 |
| `00092_add_test_versions_change_note.sql` | `test_versions.change_note` and `test_versions_change_note_check` (1 to 200 characters), added with the column | R4 (T-R4.16a), D-32 |
| `00097_add_questions_media_alt.sql` | `questions.media_alt` and `questions_media_alt_check` (1 to 1000 characters), added with the column | R4 (T-R4.62a), D-33 |
| `00098_add_test_version_questions_media_alt.sql` | `test_version_questions.media_alt` and `test_version_questions_media_alt_check` (1 to 1000 characters), added with the column | R4 (T-R4.62a), D-33 |
| `00099_add_assignment_review_options.sql` | `assignments.review_release`, `assignments_review_release_check` and `review_show_class_average`, constant defaults | R4 (T-R4.11), D-34 |
| `00100_add_assignments_student_note.sql` | `assignments.student_note` and `assignments_student_note_check` (1 to 500 characters once trimmed of the `shared/answered` whitespace set), added with the column | R4 (T-R4.11), D-35 |
| `00101_create_assignment_student_overrides.sql` | `assignment_student_overrides`, its four checks, `assignment_student_overrides_student_idx` and the `updated_at` trigger | R4 (T-R4.12), D-36 |
| `00102_add_refresh_tokens_geo_label.sql` | `refresh_tokens.geo_label` and `refresh_tokens_geo_label_check` (1 to 80 characters), added with the column | R4 (T-R4.9), D-37 |
| `00103_compose_text_nfc.sql` | Data only: composes to NFC the plain columns a person types, deletes a decomposed accepted answer whose composed twin exists, and keeps `updated_at` by disabling the eight named `set_updated_at` triggers for the transaction. The Down does nothing | R4 (F-37), D-38 |
| `00104_add_classes_schedule_room.sql` | `classes.schedule_label` and `classes.room`, each with its check (1 to 120 and 1 to 60 characters), added with the column; 00103 is reserved for F-37, which merges first, and the second of the two renumbers if the order inverts | R4 (T-R4.18), D-39 |
| `00105_drop_users_legacy_role.sql` | Validates `users_role_id_not_null`; drops `users_sync_legacy_role`, `users_role_active_idx`, `users.role` and `app.user_role`; `lock_timeout` 5 s | R4 (T-R4.49, T-R3.1), D-25, §42 |
| `00106_validate_ownership.sql` | Validates the five owner constraints; drops the five fill triggers and their three functions; `lock_timeout` 5 s | R4 (T-R4.49, T-R3.2), D-22, D-23, §43 |
| `00111_add_media_assets_retention.sql` | `media_assets.unreferenced_at`, `media_assets.purged_at` and `media_assets_purged_check` (a purged file was unreferenced first), nullable with no default | R4 (F-68), D-43, §45 |
| `00112_index_media_assets_retired.sql` | `media_assets_retired_idx (owner_id) WHERE purged_at IS NULL AND (deleted_at IS NOT NULL OR replaced_by IS NOT NULL)`, `CONCURRENTLY` | R4 (F-68), D-43, §45 |
| `00113_guard_purged_media_bindings.sql` | `app.media_asset_binding_guard()` and its `BEFORE INSERT OR UPDATE OF media_asset_id` trigger on `questions`, `group_recordings`, `group_stimulus_assets`, `test_version_questions`, `test_version_group_recordings` and `test_version_group_assets` | R4 (F-68), D-43, §45 |
| `00114_add_questions_audio_allow_pause.sql` | `questions.audio_allow_pause` (nullable, no default) and `questions_allow_pause_only_with_audio`, added with the column | D4 (T-D4.13), D-42 |
| `00115_add_test_version_questions_audio_allow_pause.sql` | `test_version_questions.audio_allow_pause` (nullable, no default) and `tvq_allow_pause_only_with_audio`, added with the column | D4 (T-D4.13), D-42 |
| `00116_add_group_recordings_allow_pause.sql` | `group_recordings.allow_pause boolean NOT NULL DEFAULT true` | D4 (T-D4.13), D-42 |
| `00117_add_test_version_group_recordings_allow_pause.sql` | `test_version_group_recordings.allow_pause boolean NOT NULL DEFAULT true` | D4 (T-D4.13), D-42 |
| `00118_create_ai_settings.sql` | `ai_settings`, its five checks and the `updated_at` trigger, and the one row the plan sets | D4 (T-D4.31), D-44, §46 |
| `00119_create_ai_credit_periods.sql` | `ai_credit_periods` with `ai_credit_periods_within_pool` | D4 (T-D4.31), D-45, §46 |
| `00120_create_ai_teacher_credits.sql` | `ai_teacher_credits` with `ai_teacher_credits_within_allowance`, `ai_teacher_credits_user_idx` and the `updated_at` trigger | D4 (T-D4.31), D-46, §46 |
| `00121_create_ai_reservations.sql` | `ai_reservations`, its composite foreign key and its two indexes | D4 (T-D4.31), D-47, §46 |
| `00122_create_ai_usage_ledger.sql` | `ai_usage_ledger`, its indexes, and `REVOKE UPDATE, DELETE` from the app role | D4 (T-D4.31), D-48, §46 |
| `00123_create_ai_credit_requests.sql` | `ai_credit_requests`, `ai_credit_requests_one_pending_idx` and two more indexes | D4 (T-D4.31), D-49, §46 |
| `00124_add_ai_permissions.sql` | `ai.use` (Content, ordinal 6) and `ai.credits.manage` (System, ordinal 4) in `app.permissions`, both `in_matrix`; the System group's four hidden ordinals move up one, in two statements because `(group_key, ordinal)` is unique and not deferrable; `ai.use` granted to the built-in Teacher role | D4 (T-D4.32), DG-199, §46 |
| `00125_add_word_imports_read_with_ai.sql` | `word_imports.read_with_ai boolean NOT NULL DEFAULT false`; a constant default, so the v0.10.x binary keeps inserting | D4 (T-D4.33), §47 |
| `00126_add_questions_copied_from.sql` | `questions.copied_from_id` and `questions_copied_from_id_fkey` (`REFERENCES questions (id) ON DELETE SET NULL`), added with the column, nullable with no default | E1 hotfix v0.11.7, D-50, §48 |
| `00127_index_questions_copied_from.sql` | `questions_copied_from_idx (copied_from_id) WHERE copied_from_id IS NOT NULL`, `CONCURRENTLY` | E1 hotfix v0.11.7, D-50, §48 |
| `00128_create_email_outbox.sql` | `email_outbox`, its checks, `email_outbox_dedupe_key`, the pending index `email_outbox_pending_idx`, `email_outbox_sent_idx` and the `to_user_id` index | R5 (T-R5.2), D-51, §49 |
| `00129_grant_role_writes.sql` | `INSERT` and `UPDATE (name, description, icon, color, revision, updated_at)` on `roles`, `INSERT` and `DELETE` on `role_permissions`, for the app role; `DELETE` on `roles` and any write on `permissions` stay revoked | R5 (T-R5.8), DG-52, §29 |
| `00130_create_organization_settings.sql` | `organization_settings`, the singleton, its checks and `updated_at` trigger, the one row the migration writes, and `REVOKE INSERT, DELETE` from the app role | R5 (T-R5.5), D-53, §51 |
| `00131_add_users_activity.sql` | `users.last_active_at`, `last_sign_in_at`, `last_sign_in_method` (`users_last_sign_in_method_check`), `password_changed_at`, all nullable; backfills the first two | R5 (T-R5.4), D-52, §50 |
| `00132_create_user_activity_days.sql` | `user_activity_days (user_id REFERENCES users ON DELETE CASCADE, day date, PRIMARY KEY (user_id, day))` and `user_activity_days_day_idx (day)` | R5 (T-R5.4), D-52, §50 |
| `00133_index_audit_log_recency.sql` | `audit_log_recent_idx (occurred_at DESC, id DESC)`, `CONCURRENTLY` (no transaction), dropping an invalid leftover first; grants unchanged | R5 (T-R5.12), §5 |
| `00134_create_data_exports.sql` | `data_exports`, its checks (`data_exports_ready_has_file`, `data_exports_failed_has_code`), the active index `data_exports_active_idx` and `data_exports_requested_by_idx` | R5 (T-R5.15), D-54, §52 |
| `00135_create_set_password_tokens.sql` | `set_password_tokens`, its checks (`token_hash` length, `purpose`, the 24-hour bound), `set_password_tokens_token_hash_key` and `set_password_tokens_user_idx` | R5 (T-R5.3), D-55, §53 |
| `00136_create_user_import_jobs.sql` | `user_import_jobs`, its checks (counts, `attempts`, `user_import_jobs_done_settled`, `user_import_jobs_failed_has_code`, `user_import_jobs_completed_has_end`, `user_import_jobs_started_once_claimed`, `user_import_jobs_sheet_only_by_sheet`), `user_import_jobs_request_key` and the open-jobs index `user_import_jobs_open_idx` | R5 (T-R5.14), D-56, §54 |
| `00137_create_user_import_rows.sql` | `user_import_rows`, its checks (`user_import_rows_outcome_check`, `user_import_rows_secret_only_when_created`) and the `user_id` and `class_id` partial indexes | R5 (T-R5.14), D-57, §54 |
| `00138_index_users_search.sql` | `users_search_trgm_idx`, built `CONCURRENTLY` (no transaction) | R5 (T-R5.9a), D-58 |
| `00139_grant_maintenance_role.sql` | the grants of `quizzivy_maintenance`, column by column; fails when the role is missing; `app.users_maintenance_guard()` and its trigger `users_maintenance_guard` on `app.users` | R5 (T-R5.17a), D-60, §55 |
| `00140_create_avatar_sweeps.sql` | `avatar_sweeps` and the `REVOKE UPDATE, DELETE` from the app role | R5 (T-R5.16), D-59, §56 |
| `00141_require_encrypted_join_codes.sql` | refuses a live code without a ciphertext, revokes each expired unrevoked legacy code at its `expires_at`, and adds and validates `class_join_codes_live_encrypted`; Down drops the constraint and keeps the revocations | R5 (T-R5.1), §33 |
| `00145_add_question_types.sql` | `tfng`, `matching` and `essay` on `app.question_type`; Down refuses while a row uses one and leaves the values | R6 (T-R6.1a), D-62 |
| `00146_add_question_select_count.sql` | `select_count` on `questions` and `test_version_questions`, CHECK added `NOT VALID` and validated; Down refuses while a value exists | R6 (T-R6.1a), D-63 |
| `00147_add_question_max_words.sql` | `max_words` on `questions` and `test_version_questions`, the same pattern and Down | R6 (T-R6.1a), D-63 |
| `00148_allow_essay_sample_answer.sql` | `questions_sample_answer_only_written` replaces `questions_sample_answer_only_short_answer`; Down refuses while an essay has a sample answer; `lock_timeout` 5 s | R6 (T-R6.1a), D-64 |
| `00149_allow_fixed_order_for_tfng_and_matching.sql` | `questions_context_option_order` admits `fixed` on `tfng` and `matching`; Down refuses while such a member keeps it; `lock_timeout` 5 s | R6 (T-R6.1a), D-64 |
| `00150_create_question_rubric_criteria.sql` | `question_rubric_criteria`, `test_version_rubric_criteria` (`UPDATE` revoked); Down refuses while a criterion exists; `lock_timeout` 5 s | R6 (T-R6.1b), D-65 |
| `00151_index_question_options_identity.sql` | `NO TRANSACTION`: unique indexes `question_options (question_id, id)` and `test_version_options (test_version_question_id, id)`, `CONCURRENTLY` | R6 (T-R6.1b), D-66 |
| `00152_create_question_match_items.sql` | `question_match_items`, `test_version_match_items` (`UPDATE` revoked), `match_allow_reuse` on both question tables, backfilled on matching rows; Down refuses while a matching question exists; `lock_timeout` 5 s | R6 (T-R6.1b), D-66 |
| `00153_add_attempt_answer_bands.sql` | `attempt_answers.band`, `attempt_answer_criteria`; Down refuses while a band or a criterion grade exists; `lock_timeout` 5 s | R6 (T-R6.1b), D-67 |
| `00154_create_question_media_references.sql` | `question_media_references`, `test_version_question_media_references` (`UPDATE` revoked), both with `media_asset_binding_guard`; Down refuses while either holds a row | R6 (T-R6.2b), D-69, §60 |
| `00155_add_refresh_tokens_audience.sql` | `refresh_tokens.audience` (`any`, `student`, `staff`), default `any` | web#51 (two web hosts), D-70 |
| `00156_create_leads.sql` | `leads`, its checks, four indexes and `updated_at` trigger; `SELECT (id, created_at), DELETE` to `quizzivy_maintenance` | T-R11.6, D-71 |
| `00157_add_organization_lead_recipients.sql` | `organization_settings.lead_recipients text[]`, default empty, at most five | T-R11.6 |

Notes on migration mechanics (§13.7):

- **D4's four files were built as `00107`–`00110` and are `00114`–`00117`.** Production holds
  `00111`–`00113` (F-68) before D4 ships, and goose refuses a migration numbered below the
  database's version, so the develop sync of 2026-10-12 renumbered them after `00113`, in order.
  The next D4 migration (T-D4.31) takes `00118`.

- Every file has a `-- +goose Down` that is actually correct. CI runs `up` then
  `down` then `up` against a clean `postgres:18` (T-0.17), so an unreversible
  migration is a red build on the day it is written.
- **No `CREATE INDEX CONCURRENTLY` in `00001`–`00022`.** They create empty
  tables, where a plain `CREATE INDEX` is instant and transactional.
  `CONCURRENTLY` becomes mandatory once an index is added to a populated table
  (`00029`, `00036`, `00038`, `00057`, `00071`–`00077`, `00112`, `00127`, `00133`,
  `00138`, `00151`), and each such file
  gets `-- +goose NO TRANSACTION`, because
  [CREATE INDEX CONCURRENTLY cannot run inside a transaction block](https://www.postgresql.org/docs/18/sql-createindex.html)
  and leaves an `INVALID` index if it fails.
- **`NOT NULL … NOT VALID` only where a populated table gains a column.**
  Every column of a new table says `NOT NULL` inline at `CREATE TABLE`, where
  it is free. R2 is the first to need the PG18 construct (§13.6): `00056`,
  `00060`–`00063` and `00065` backfill a new column, add `NOT NULL … NOT
  VALID`, and leave validation to v0.9.1 (§30, §31). T-0.16 proved it before it
  was needed.
- **`00009` runs in Phase 1, not last.** It was originally scheduled for Phase 3
  on the reasoning that `GRANT … ON ALL TABLES` must follow the tables. That is
  backwards: it left `quizzivy_app` unable to read anything from the first table
  until the end of Phase 3, and the first integration test to connect as the app
  role failed with `permission denied for schema app`.
  `ALTER DEFAULT PRIVILEGES` resolves it — applying to objects created *after*
  it, so one early migration covers every table Phases 2–5 add. Custom types
  need their own `USAGE`; schema `USAGE` is not enough to reference
  `app.user_role` in a query.
- Seed data lives in `seed/`, never in a migration (§13.7). The exception is
  reference data the app cannot run without (D-21).

## 14. Query discipline (§13.8)

- No `SELECT *` anywhere. Enforced by review and by the separate student/admin
  Go types described in §11.
- `ORDER BY id DESC` on every list endpoint, paged by OFFSET since O-20 (the
  keyset rule §13.8 states was overridden for the admin lists on 2026-09-03;
  the indexes below serve the order either way). Because PKs are `uuidv7()`,
  `id DESC` is a valid recency order and most lists need no `created_at` index at all. The
  three that filter first — `questions` (by type), `tests` (by status),
  `media_assets` (by kind) — have `(filter, id DESC)` composite indexes above.
- `EXPLAIN (ANALYZE, BUFFERS)` before merging, on the three screens where N+1 is
  the default failure mode: the assignment monitor, attempt grading, and the
  integrity timeline. Each has one query for the parent and one for the children,
  never one per row.
- **A sequential scan on a small table is the correct plan.** At ~50 students and
  a few thousand attempts, most of these tables fit in a page or two and the
  planner will rightly ignore the indexes. The indexes above exist for the shapes
  that stay selective as data grows, not to force index scans today.
  [`15-phase-5.md`](Plan-15-Phase-5) measures latency at seeded volume rather than asserting plan
  shapes.

## 15. Approved retention maintenance (2026-09-22)

`00029_index_integrity_retention.sql` adds `(received_at, id)` concurrently to
support bounded deletion strictly before the UTC thirteen-month
cutoff, with assignment closure also older than that cutoff; since R5 the months are the organization's setting
and the role is `quizzivy_maintenance` (§55). Down drops the index concurrently. No application privileges change.
`audit_log` remains append-only and retained. Manual anonymization keeps user
IDs and historical relationships while removing structured identity and login
credentials. See [`../setup/operations.md`](Setup-Operations) for execution and privacy limits.


## 14. Approved admin lifecycle changes (spec v0.6)

`00030_test_version_sequence.sql` adds `tests.last_published_version`. Existing
rows are backfilled from both the default and the greatest historical version.
A before-insert/update trigger keeps the counter at least the default and never
allows it to decrease; `tests_version_sequence_check` pins that relationship.
Publication increments this counter; choosing an older default or deleting an
unused version never reuses its number. Down removes the trigger, function and
column without deleting snapshots.

`00031_allow_no_focus_loss.sql` expands the assignment CHECK to accept `-1`
(no departures allowed), preserving `0` as unlimited and positive counts.
Down maps `-1` to one allowed departure because the old schema cannot express
none, then reinstates the original constraint. This rollback changes that policy
and must be coordinated with the old application.

Permanent deletion locks the parent and relies on real foreign keys to serialize
against new references. Archived tests may remove only unused versions; archived
classes may remove owned membership/join-code rows but not referenced assignments.
Draft/closed assignments require no attempts. Disabled student accounts require
no assigned work, attempts or audit actor references. Audit entries are appended
in the same transaction; existing audit and attempt events are never updated or
deleted by the application. Restoring a version creates independent bank rows,
including frozen grading keys, and takes the draft-use question locks before
inserting the replacement outline.


## 16. Inline option content (W-05a, spec v0.10)

`00032_add_option_content.sql` adds nullable `content jsonb` to
`app.question_options` and `app.test_version_options`. Each stores one bounded
`OptionContent` document alongside the existing literal/plain-projection `text`.
The CHECK accepts SQL NULL or an object with explicit `semantic_v1` format;
the shared domain validator checks closed shape, marked text/break vocabulary,
Unicode/budgets and exact text projection before a write and again at publish.
There are no asset or gap nodes, so this slice adds no media bindings or FK locks.
Options, ordinals and correctness stay normalized; there is no whole-question or
whole-version JSON blob. No index is needed: content is loaded with its existing
parent/ordinal queries and existing search behavior is unchanged.

Question UPDATE takes the parent row lock before replacing children. Under that
lock, a legacy write omitting content retains it only for a matching current
option ID and unchanged text; a mismatch aborts the entire write. Explicit JSON
null removes formatting and is stored as SQL NULL. Bank duplication copies the
validated document; publication freezes it, restoration copies the snapshot into
fresh bank option identities. Student/teacher reads use the snapshot document,
never a live bank join. Existing rows remain SQL NULL without backfill.

Down drops the two columns and preserves relational text/keys but loses rich
formatting. Do not use it after rollout; retain this schema and compatible readers
when disabling the pilot authoring flag. App-role privileges and append-only
logs are unchanged. Up/down/up is tested only on a disposable database.


## 17. Question prose (W-05b, spec v0.11)

`00033_add_question_content.sql` adds nullable `prompt_content` and
`explanation_content` JSONB to `app.questions` and `app.test_version_questions`.
CHECK constraints accept SQL NULL or an object with explicit semantic_v1 format;
rich prompts cannot be attached to fill_blank questions before gap binding exists.
The domain checks raw JSON, the reference-free prose profile, aggregate budgets
and exact text projection at write and publication. Relational media, options,
blanks and grading keys remain on their current tables. No references, new
privileges or indexes are introduced. Existing prompt indexes search the exact
plain projection for new prose and the historical Markdown for legacy rows.

Question updates lock the parent before comparing omitted content's companion
text. If a legacy write changes a rich field's text without supplying a document
or explicit null, the whole update rolls back. This prevents formatting loss; it
is not a replacement for the later authoring revision protocol. Student paper
and preview queries select only prompt content. Result extras select explanation
content inside the same review-policy CASE as explanation text.

Down removes the four columns and loses formatting; use it only for disposable
or pre-rollout data. After rich writes, retain this migration and capable readers
when disabling new authoring. No historical snapshots are backfilled.


## 18. Stable gap bindings (W-06b, spec v0.13)

`00034_add_question_gap_bindings.sql` adds nullable `gap_id text` on
`app.question_blanks` and `app.test_version_blanks`. Each CHECK uses the content
identity alphabet (ASCII alphanumeric then alphanumeric/underscore/hyphen, 1–64).
UNIQUE `(question_id, gap_id)` and `(test_version_question_id, gap_id)` protect
non-null bindings while permitting existing null legacy rows. The leading parent
key also supports per-question graph reads; no global gap lookup/index is needed.
The parent prompt CHECK retains object/semantic format validation and permits
fill-blank; exact AST/metadata bijections are checked by the shared domain validator.

No new grants, roles, background job or historical backfill. The parent question
lock still serializes updates; snapshot writes and graph copies are transactional.
Copies allocate fresh gap IDs and remap AST and blank metadata together. Down
restores the old parent restriction before dropping the columns, so rich fill-blank
rows block rollback atomically. After these writes, keep readers and migration 34.


## 19. Independent group ownership and graph storage (W-07b)

This additive storage foundation remains unavailable through application writes
until group lifecycle commands and W-08/09 readers/snapshots are integrated.
Existing sections and bank questions retain their interpretation; no backfill
changes old versions or attempts.

`00035_add_question_group_ownership.sql` introduces `question_groups`. A null
`owner_section_id` identifies an independent bank group; otherwise the group
belongs exclusively to that draft section. The section FK uses RESTRICT so old
section deletion cannot strand its owned questions. Bank groups can be archived;
test-owned groups follow their enclosing draft lifecycle. Revision and updated
at are held on the aggregate. New nullable question columns carry group ownership,
member ordinal and option order as one complete tuple; owned questions cannot be
soft-deleted separately. The group FK is RESTRICT: lifecycle commands must remove
the complete graph explicitly, never orphan children into the standalone bank.

`00036_index_question_group_members.sql` builds two unique indexes CONCURRENTLY
outside a transaction on the existing questions table. The identity pair supports
same-group foreign keys; the ordinal index supports ordered group reads and later
becomes a deferrable uniqueness constraint. Legacy null ownership is not unique.
`00037_create_question_group_graph.sql` attaches these indexes as constraints and
adds the owned graph. Failed concurrent index creation must be inspected for an
invalid index and repaired before retry; migration re-runs must not silently
accept an invalid existing index with IF NOT EXISTS. See PostgreSQL 18
[CREATE INDEX](https://www.postgresql.org/docs/18/sql-createindex.html) and
[ALTER TABLE](https://www.postgresql.org/docs/18/sql-altertable.html).

| Table | Ownership, references and indexes |
| --- | --- |
| `question_groups` | Section RESTRICT; creator RESTRICT; section lookup and active bank recency indexes; `(id, owner_section_id)` prevents mounting bank/foreign groups into a section |
| `test_section_units` | Ordered standalone-question/group union, exclusive via CHECK; section CASCADE; referenced question/group RESTRICT; deferrable section ordinal; unique group mounting and no repeated standalone question in a section |
| `group_stimuli` | Group CASCADE; bounded ordered materials; JSONB content with explicit known format; `(id, group_id)` supports same-group links |
| `group_gap_bindings` | Material CASCADE; member composite FK prevents cross-group targets; stable `(question_id, gap_id)` blank FK; choice/blank shape CHECK; scoped material-gap primary key; unique response targets; reverse question/blank index |
| `group_recordings` | Group CASCADE; composite media kind FK RESTRICT; one audio asset binding per group; immutable binding identity and playback/transcript policy; reverse media index |
| `group_stimulus_assets` | Material CASCADE; media kind FK RESTRICT; audio iff explicit recording; composite recording FK prevents using another group's allowance or another file; reverse media/recording indexes |

Gap-to-member/blank and material-to-recording foreign keys are deferred NO ACTION:
an atomic replacement may replace normalized answer rows while preserving stable
gap identities, but commit cannot leave dangling bindings. AST/mirror equality,
question interaction compatibility, complete member/material/recording coverage,
aggregate budgets and media authorization still require the domain validator and
repository checks; JSONB format checks alone do not validate semantic content.

A group update must lock the containing test when present, then the group and
owned questions, before its media reference locks; lists of question/media IDs
are locked in stable order. Creation/copy/deletion and bank insertion must use the
same locks on both sides. Existing bank and outline paths must explicitly reject
or hide owned children until they can carry complete context. No partial group
insert is allowed. Legacy flat section membership remains readable; new ordered
units are enabled only with group-aware draft/snapshot readers.

Down refuses to remove group storage after any group/unit write. With no such
writes, the graph Down restores the pre-attachment indexes before returning to
migration 36, so down-one/up works as well as a full reset. That rollback rebuild
holds the ordinary DDL lock inside the transaction; it is a pre-enablement path,
not a supported downgrade after group content exists. After enabling writes, keep
a reader-capable binary and schema floor; disable new writes instead of dropping
context. The guarded rollback and fresh up/down/up are tested in isolated Docker
databases. No privilege changes touch append-only audit or attempt events.

The W-07c internal repository materializes graphs atomically and resolves owned
questions through a transaction-bound adapter. Legacy standalone APIs scope reads
and writes to null ownership. First group mounting locks the test revision, locks
legacy standalone members by ID, preserves their section ordinals and appends the
group. Creation then locks all media IDs in stable order before writing members
and bindings. Readback holds the group shared lock and verifies AST/relational
asset equality. Group-aware update/delete must take its exclusive counterpart.

Media soft deletion includes material, recording and owned-member references,
including archived bank groups, under the existing asset row lock. The race tests
observe actual PostgreSQL blocking and exercise both winner orders. These internal
operations remain unexposed until complete draft/snapshot readers and lifecycle
commands are present; new-unit readers must not fall back to legacy flat membership.

W-07d extends the internal repository with revision-checked updates and lifecycle
operations. Update locks the enclosing test first, the group FOR UPDATE, then
owned questions by ID and incoming media by ID. It clears old material bindings,
replaces members under deferred ordinal uniqueness, reconstructs validated
bindings and increments the group revision in the same audited transaction.
Question type and fixed/shuffle policy change in one statement so neither
intermediate state violates the compatibility CHECK. Readback revalidates the
complete graph before commit; any failure rolls everything back.

Bank archival/restoration advances the same revision. Permanent deletion requires
an archived bank group and removes materials, recordings and owned questions
before the root; audit rows remain. Section removal instead requires both current
revisions, removes its unit and compacts remaining unit ordinals under their
deferrable constraint. Copies resolve one coherent source revision, remap all
editable identities and create a new graph; no editable source FK is retained.


## 20. Frozen group graph (W-08)

Migrations 38–39 add snapshot-owned group context without altering historical
question content or assigning old versions a group interpretation. The existing
frozen question table retains grading keys, response identities and section-wide
ordinals. A separate membership table binds those frozen questions to a group,
with member order and option-order policy. This avoids nullable group ownership
columns on the populated snapshot table and keeps the legacy read path intact.

Migration 38 builds `(id,test_version_section_id)` uniquely and concurrently on
`test_version_questions`. Migration 39 attaches that index and creates the graph.
Composite foreign keys require every group member and ordered unit to belong to
the same frozen section; material gap targets must be members of the same frozen
group. Stable blank-gap targets reference the existing frozen blank identity pair.
Question-type compatibility, complete unit/member coverage and AST binding
bijections remain domain/repository invariants checked before freezing.

| Table | Contract and reverse-reference access |
| --- | --- |
| `test_version_groups` | Snapshot section owns the root; title and semantic instructions; section index; no live source-group FK |
| `test_version_group_members` | Same-section group/question links; unique question membership and ordered members; option-order policy |
| `test_version_units` | Ordered standalone/group union; same-section links; unique unit position, question and group |
| `test_version_group_stimuli` | Immutable ordered material content; group identity pair for scoped child links |
| `test_version_group_gap_bindings` | Scoped stable gaps, same-group question targets and frozen blank-gap targets; unique response targets and reverse question index |
| `test_version_group_recordings` | Independent recording identity, immutable policy/transcript and protected audio kind; reverse asset index |
| `test_version_group_assets` | AST reference mirror, same-group recording and asset linkage; reverse media and recording indexes |

Deleting an unused version cascades through its owned graph. Frozen blank targets
use deferred NO ACTION to permit that whole-version cleanup while rejecting
partial dangling targets. Physical media deletion is restricted by frozen graph
references; soft deletion and the media library must include them under the same
asset locks as publication. New snapshot graph tables revoke UPDATE from the app
role; correcting published content creates another version. Audit and attempt
event grants remain untouched.

Down is for disposable/pre-enablement data only and refuses any frozen group or
ordered-unit rows. The graph Down restores the index owned by migration 38 so
an intermediate down/up has identical schema. Once group snapshots exist, keep
these migrations and compatible readers even when authoring is disabled. No old
version, attempt or shuffle seed is backfilled.

Publication holds the parent test lock, then shared locks on all context roots
and referenced question rows in stable ID order before loading prompts and child
keys. This prevents a concurrent bank edit from mixing parent text from one
revision with options/blanks from another. Group writes already require that
parent lock. After validation, every member/material asset is locked once in
stable ID order across the full test; section-local lock ordering is insufficient
when tests share assets in different authored orders.

The flattened frozen question ordinals remain the response/grading order, while
`test_version_units` preserves grouping and `test_version_group_members` preserves
member policy/order. Material and recording rows receive fresh UUIDv7 identities;
gap targets are remapped to the frozen questions, with their stable prompt gap IDs
retained. Version listening counts count each question once if it has own audio
or any shared recording in its group. Frozen group references participate in
media soft deletion and batched library usage lookups. W-09b extends student
reachability only through protected material bindings on a version they have an
attempt on; preview/attempt safe readers never select keys or transcripts.

W-08b reads the frozen graph under its parent version lock and validates content,
member ordering, grading inputs and AST/relational asset mirrors. Restoration
locks the target test/version, clears its old owned draft graph, locks all snapshot
assets in stable order and creates independent copies in one transaction. New
gap identities are remapped through material and question documents together.
Standalone snapshot questions remain ordinary independent bank copies, matching
the previous restore behavior. Repeated restores delete replaced owned children;
failed restores roll back that cleanup as well as every new row.

Duplication holds the source test lock and takes referenced question locks in
stable order before copying; it invokes the existing draft-use guard before every
standalone reference insertion. These locks are exclusive from the start to avoid
shared-to-exclusive lock upgrades between concurrent copies. All copied group
assets are locked together before insertion. Source group graphs receive new
editable IDs; standalone bank references keep their original duplication meaning.
Whole-test deletion clears owned context only after version reference checks,
with audit history preserved. Grouped draft/preview and learner read paths must
still be integrated before authoring is enabled.

## 21. Shared recording accounting (W-09c)

`00040_create_group_audio_plays.sql` keeps the counter identity separate from the
immutable asset. `attempt_group_audio_plays` has primary key `(attempt_id,
recording_id)`, a positive integer count and last-play timestamp. The attempt owns
the count through a cascading FK; the frozen recording is protected by RESTRICT.
A recording-first index supports reverse references and teacher aggregation.

`attempt_group_audio_receipts` has primary key `(attempt_id,play_id)`, the recording,
reporting session and received timestamp. Its composite FK names the corresponding
counter and cascades with that owned counter. An `(attempt_id,recording_id)` index
supports that reverse reference. The application can insert/read receipts but
cannot update/delete them; existing audit/event privileges are untouched.

The shared-play transaction first takes the same attempt lock as autosave, resume
and submission, checking owner, writable session, status and deadline. A relational
join verifies the requested recording is bound to a material on that attempt's
version. It then looks up the gesture receipt. A matching retry reads the current
counter without another event; a different recording is refused. A new gesture
increments via UPSERT, inserts its receipt and appends one `audio_play` event with
group/recording/gesture identity and count/limit metadata. Server events retain a
NULL client sequence, so they never collide with browser event sequences.

READ COMMITTED is sufficient: the attempt row serializes shared-play writers with
each other and with session/closure changes. The whole transaction rolls back if
any of its three writes fails. Counters may exceed the frozen policy; monitoring
reports that excess and never changes grading. No historical ledger is backfilled.
Down restores the prior schema only while the new ledger is empty; populated
listening evidence must survive disabling the feature.

## 22. Frozen delivery algorithm (W-09d)

`00041_version_test_delivery.sql` adds `test_versions.delivery_version`: non-null
text defaulting to `section_v1`, checked against `section_v1` and `group_v1`.
An enum would make future algorithm expansion/rollback harder; no index is needed
because readers resolve by the existing version primary key. Legacy snapshots
keep their marker, IDs and seeds. Prerelease snapshots with frozen group rows are
classified by an indexed section/group existence join. This is metadata only;
no questions, content, options, attempts or answers are rewritten.

The publisher explicitly writes `group_v1` for new versions. Its standalone
ordering is identical to the historical section algorithm. Attempt and result
readers use `attempts.test_version_id`, never the test's selected default. The
marker remains immutable through the same API boundary as all snapshot fields.
Down refuses while any group-aware snapshot exists; otherwise it drops only the
new column. Tests exercise both reversible empty schema and refusal with data.


## 23. Private import sources (W-10a)

Migration: `00042_create_word_import_sources.sql`. The only PG18-specific construct
introduced is built-in [`uuidv7()`](https://www.postgresql.org/docs/18/functions-uuid.html).
The `postgres-best-practices` schema/isolation guidance was applied: text checks for evolving states,
`bigint` revisions/byte counts, `timestamptz`, indexed foreign keys and explicit
`ON DELETE RESTRICT`. No partitioning, learner-media link or audit privilege change.

- `word_imports` holds actor-scoped create idempotency, title, lifecycle, optimistic
  revision and nullable current source revision (wire zero before the first upload).
  Its composite head FK points to a set owned by that same import. Recency/status
  indexes serve history; immutable-unaccent trigram indexes serve Vietnamese title
  and source-filename search. The creator/request unique also indexes the user FK.
- `word_import_sources` is the durable upload journal and immutable original metadata.
  Its import/upload unique pins replay identity; SHA-256 is not globally unique.
  Every storage key has a row before Put. Readiness and completion revision agree via
  CHECK, and the completion FK cannot name another import's set. Actor/import/revision
  and pending-age indexes support quota, history and future cleanup inventory.
- `word_import_source_sets` and `word_import_source_set_items` preserve every completed
  source revision. The role primary key allows at most one exam and one answer key;
  a composite source FK pins import, role and `ready=true`, rejecting pending bytes
  and cross-import sources even if application validation is bypassed. The app role
  cannot UPDATE/DELETE these histories, rewrite original metadata, or delete originals;
  only source readiness/completion columns receive UPDATE. Reference-safe retention
  will need its own explicitly reviewed maintenance operation.

Create/reserve acquire advisory transaction lock `(73819,10)` before any parent row
lock. This serializes global and actor quota reservations across API processes.
Completion locks the import row and checks status/revision before atomically attaching
one new source set and auditing the actor. Exact completed replay succeeds without
advancing the head. A stale upload retains its tracked object reservation and quota.
No storage call or package inspection runs inside a transaction. History/get reads
use short repeatable-read transactions so a head and its source list agree.

Local Docker verification uses the migration owner for fixture setup and the
`quizzivy_app` role for intake, plus a separate private MinIO bucket. Up/down/up is
verified on a disposable database. Automatic source retention remains undecided;
this migration does not infer it from the integrity-event retention policy.

### R4 pasted-text source extension (T-R4.55)

`00090_allow_text_import_sources.sql` extends the existing format CHECK to
`docx`, `doc`, `pdf` and `text`. Its Down restores the file-only CHECK `NOT VALID`,
so existing text rows remain retained while new text writes are refused.
`00091_add_word_import_sources_characters.sql` adds nullable integer `characters`
with named range 1–100000 and format constraints: it is non-null exactly for text
sources and null for files. Existing file inserts using the old column list remain
valid. No owner, grant, index, source-set or append-only audit policy changes.

Intake writes the NFC Unicode code-point count; bytes, hash and private-original
metadata keep their existing meaning. Migration 91 Down drops the character
column. Empty-purpose 90/91 up/down/up is reversible. After retained text loses
its counts through 91 Down, 91 Up must refuse atomically: bytes and hash cannot
reconstruct truthful character counts. There is no invented count, backfill or
retained-row repair. A separate disposable purpose verifies this refusal and is
ordinarily disposed only under its exact lifecycle authorization.


## 24. Durable import runs (W-11a)

Migration: `00043_create_word_import_runs.sql`. PG18
[`SELECT … FOR UPDATE … SKIP LOCKED`](https://www.postgresql.org/docs/18/sql-select.html)
is used only for queue allocation. [Transaction advisory locks](https://www.postgresql.org/docs/18/explicit-locking.html)
serialize capacity accounting; durable state is in tables, never the lock itself.

`word_import_runs` references an immutable source set belonging to its import.
Request identity pins the source revision, expected import revision, pipeline and
attempt budget. A partial unique index permits one active run per import; queue
and expiry indexes support allocation/recovery, and actor/source indexes cover FKs.
CHECKs couple lease/worker presence, terminal completion, ready stage and private
result presence to lifecycle state. Results are bounded JSON objects, not arbitrary
SQL or learner payloads. Application column grants protect request/source identity;
a terminal-state trigger prevents later result/history mutation.

`word_import_run_events` references the run and its same import through a composite
FK. It contains ordered operational identifiers/codes only. The app role can insert
and read but cannot update or delete events. Actor and run indexes cover lookups and
references. Existing `audit_log`/`attempt_events` grants are unchanged.

Lock order is advisory `(73819,11)` when allocating/renewing capacity, then parent
import, then run. Other transitions start at the parent and never acquire the queue
advisory lock later. Eligibility is re-read after locking the parent; snapshots from
joined candidate selection do not authorize a stale lease. Processing and storage
calls run after commit. Cancellation increments the fence and competes with success
on the same parent, preventing a cancelled worker from completing the import.

There are at most 50 requests per import and ten attempts per request. Stage writes
are monotonic within an attempt and repeated stages are no-ops, bounding run-event
history without truncating it. Down removes events before runs and their guard
function. Docker up/down/up checks run on a disposable database.


## 25. Private stage artifacts (W-13b)

Migration: `00044_create_word_import_artifacts.sql`. `word_import_artifact_sets`
pins one bounded output manifest to its producing run/claim and immutable source
set item. Composite FKs enforce same-import run/source revision, source role and
source identity. Component identity includes processor configuration and upstream
artifact lineage; reuse additionally requires the same pipeline version.

`word_import_artifacts` journals each private object before storage. Generated
keys include import/set/file identity, and every takeover receives new writable
keys. Unique ordinal/name constraints prevent ambiguous manifests. The manifest
has at most 512 files, 64 MiB per file and 256 MiB total; compact application
metadata is limited to 60 KiB (128 KiB JSONB allowance for representation spacing).
These are internal development bounds, not the approved production envelope.

Reservations take quota advisory lock `(73819,10)`, then parent import and run.
Pending and ready set bytes count towards separate actor/global artifact limits;
sets per import are also bounded. Storage and checksum IO happen after commit.
Every acknowledgement/completion requires the live source/worker/fencing claim.
Completed set reads need no mutable snapshot because completed files and metadata
cannot change. Only complete sets are reusable, including across explicit retries;
old incomplete sets remain tracked and charged. No retention decision is inferred.

Column grants prevent metadata rewrites and deletion. Triggers reject completed
row mutation, file additions to completed sets, out-of-plan ordinals and incomplete
set completion. Parent/run/source and lookup indexes support reverse references,
reuse and pending inventory. Existing append-only audit/event permissions remain
unchanged. Down drops owned files before sets and removes the new FK target keys.

Object persistence uses [conditional S3 creation](https://docs.aws.amazon.com/AmazonS3/latest/API/API_PutObject.html)
with a SHA-256 checksum. Exact lost-response replay verifies the stored checksum,
size and MIME type using [HeadObject](https://docs.aws.amazon.com/AmazonS3/latest/API/API_HeadObject.html).
Incompatible storage implementations fail closed; production provider compatibility
is a W-21 gate. Trusted processor reads stage on disk and verify size/digest before
parsing. A stage manifest grants no learner media authorization.


## 26. Review drafts and commits (W-18, W-20)

Migrations: `00045_create_word_import_drafts.sql`, `00046_create_word_import_commits.sql`,
`00047_add_word_import_run_profile.sql`, `00048_allow_legacy_word_sources.sql`,
`00089_add_word_import_draft_counts.sql`.

`word_import_drafts` holds exactly one review copy per import (the primary key is the
import). `revision` is the optimistic-concurrency token for teacher saves: an update
names the revision it read and matches zero rows otherwise. `run_id` is the run whose
extraction the draft's source references point into, so the source view and the draft
always describe the same evidence. A run that completes while `edited_by` is null
replaces the body and bumps the revision; once a teacher has saved, a newer machine
draft is kept in `candidate`/`candidate_run_id` and never overwrites the edits. The
body is bounded to 8 MiB as JSONB. The application role may update drafts but not
delete them; draft saves are not audited individually because autosave would flood
the log.

`00089` adds nullable `open_action_count integer` and
`open_confirm_count integer`, each checked nonnegative, without a default or
backfill. They store `domain.Assess(current body).Summary` (`Blocking` and
`NeedsDecision`) in the same write as the body. A pending candidate preserves
the current counters; adoption computes them from the locked candidate. NULL
means a historical current draft has not been assessed by this binary, not zero.
Valid existing draft shapes can exceed32767 findings, so SMALLINT would impose
an unrelated new authoring limit; the existing8MiB body limit remains unchanged.
History reads these counters with its facets and rows in one repeatable-read
snapshot. Down drops only the two reporting columns.

`word_import_commits` is append-only (no UPDATE or DELETE for the application role)
and has one row per import. It records the request identity, the committed draft
revision and its SHA-256 digest. The commit runs in one transaction with the test,
section, bank question and group writes it describes, after locking the import row
`FOR UPDATE`; a second concurrent commit waits on that lock, finds the import already
committed and rolls back its own writes, and a replay with the same request identity
returns the recorded test. `test_id` is `ON DELETE SET NULL` so deleting the created
test later is not blocked by import history.

`word_import_runs.profile` stores the recognition profile (for example the paper to
read from a multi-paper answer key) so a replayed schedule request must match it.
Adding the column with a constant default is metadata-only on PG18. The source
`format` check now admits `doc`; its Down restores the `docx`-only check `NOT VALID`
so rows written meanwhile do not block the rollback.

`00049` replaces the bank group index on `id DESC` with `(updated_at DESC, id DESC)`
under the same predicate, which is the order the listing actually uses.

Retention (D-08), in `00050` and `00051`, works in three steps. The API runs
the sweep daily with the application role, so nothing waits for a manual job:

- **Close idle imports.** An import left in `awaiting_sources`, `failed` or
  `needs_review` with `updated_at` older than 60 days becomes `cancelled` with
  `closed_idle`. Reservations, draft saves, adoptions and commits all touch
  `updated_at` under the row lock, so the idle test needs no join.
- **Remove the files.** A terminal import's objects are removed 30 days after
  `word_import_commits.committed_at`, 7 days after cancellation (`updated_at`),
  or at once when `closed_idle` is set. That covers every source and artifact
  `storage_key` the import owns.
- **Delete the draft, which holds the exam content, and set `files_removed_at`.**
  This happens only after the objects are gone.

What stays:
- The source and artifact rows stay. They hold no content, and the history shows
  their filenames.
- `runs`, `run_events`, `commits` and `audit_log` stay untouched and append-only.

Enforcement:
- `word_imports_files_removed_terminal` allows `files_removed_at` only on
  committed or cancelled imports, which can never be processed again, so stage
  reuse never meets a missing object.
- `word_imports_closed_idle_cancelled` allows `closed_idle` only on cancelled
  imports. The column has a constant default, so adding it is metadata-only on
  PG18.
- The partial index `word_imports_retention (status, updated_at, id) WHERE
  files_removed_at IS NULL` serves both queries. Both name the predicate and
  filter by status, and the removal sweep's keyset order is `(updated_at, id)`.
- `00051` grants DELETE on `word_import_drafts` only. No other table gains a
  delete grant.

`00052` widens the source `format` check to `docx`, `doc` and `pdf`. Like
`00048`, its Down restores the narrower check `NOT VALID`, so PDF rows written
meanwhile do not block the rollback.

## 27. Maintenance windows (T-R1.12)

`00053_create_maintenance_windows.sql` adds `app.maintenance_windows (id uuid PK
DEFAULT uuidv7(), starts_at, ends_at, created_at, created_by text DEFAULT
current_user, cancelled_at)`.

- `ends_at > starts_at` and `ends_at - starts_at <= interval '12 hours'` are
  CHECKs.
- `EXCLUDE USING gist (tstzrange(starts_at, ends_at) WITH &&) WHERE
  (cancelled_at IS NULL)` keeps live windows from overlapping. It excludes on the
  range alone, so `btree_gist` is not needed; `[)` bounds let one window start as
  another ends. The same gist index serves the start guard's overlap query.
- `created_by` is the database role that scheduled the window. No app user does.
- The file revokes INSERT, UPDATE and DELETE from `quizzivy_app`, narrowing
  `00009`'s default privileges: the API reads windows (T-R1.13), and only the
  operator's role writes them (D-20). `privileges_test.go` pins it.

`window-schedule` writes in one statement of data-modifying CTEs, under the
advisory lock below: the window, the moved `attempts.deadline_at` and
`assignments.closes_at` (PG18 `RETURNING old.…, new.…`, so each audit row
carries only the column that moved), and their audit rows with a NULL actor.

## 28. Advisory-lock registry

Every transaction advisory lock this codebase takes is in one of three
namespaces. `pg_advisory_xact_lock(73819, <key>)` holds the fixed keys of the
table below: add a key here before it is used. `73820` holds one lock per
media owner and `73821` one per phone number of a consultation request, both
described under the table.

| Key | Holder | Serialises |
|---|---|---|
| 10 | Word imports (W-10a, W-13b) | Upload quota reservation |
| 11 | Word imports (W-11a) | Run capacity allocation and renewal |
| 40 | Maintenance windows (T-R1.12, T-R1.13, T-R4.12b) | `window-schedule`, `window-cancel` and `window-end` take it exclusively; the attempt start guard takes it shared, so no attempt starts between a window's scheduling and its extensions. `extendAssignment`, `updateAssignment`, `reopenAssignment`, `setStudentOverrides` and `deleteStudentOverride` take it shared too, before they lock the assignment row (`schedule.LockWindows`), so none of them runs between a window's scheduling and its extensions, and none can wait on a row that `window-schedule` holds while it waits on theirs |
| 41 | Retired: the legacy join-code rotation (T-R4.22), removed in R5 (T-R5.1). Not reused | Each class's rotation across API machines, v0.10.0 to v0.11.x |
| 42 | Reserved: R7's notification scheduler | Confirmed by R7 |
| 43 | Email dispatch (T-R5.2) | `pg_try_advisory_xact_lock(73819, 43)` in the API's and the worker's dispatcher: one batch is claimed and sent at a time across both processes, so the daily budget and the provider's request rate hold. A dispatcher that does not get it waits and tries again |
| 44 | Role creation (T-R5.8) | `pg_advisory_xact_lock(73819, 44)` in `createRole`'s insert, then a count of `app.roles`: two creations cannot both take the last of the 200 roles the contract's lists hold (`ROLE_LIMIT_REACHED`). Nothing else takes it, and it is taken after the copy source's `FOR SHARE`, never before a role row lock. |
| 45 | Seat and teacher limits (CR-002, D-060) | `pg_advisory_xact_lock(73819, 45)` in `shared/limits.Admit`, on the writing transaction, before it counts: two creations, enables or role changes cannot both take the last seat or teacher place. Taken only while a seat or teacher limit is set. |
| 46 | Total file storage (CR-002, D-060) | `pg_advisory_xact_lock(73819, 46)` in the storage guard of a media upload and an import source before it sums media, import and export bytes: two uploads cannot both take the last of the space. The limit always resolves, so every upload takes it. |

**Namespace 73820: one media library's quota (T-R4.17a).**
`pg_advisory_xact_lock(73820, hashtext(<owner id>::uuid::text))` serialises
the writers of one owner's media library. `media/repositories.RequireQuota`
takes it first, then sums the owner's library bytes (§6: not deleted, not
replaced), and the insert follows in the same transaction, so two uploads
that each fit alone cannot both land. The second key is a hash of the owner,
which is why it has a namespace of its own: in 73819 a hash could land on
one of the fixed keys. Two owners whose hashes collide wait for
each other and nothing else. The uuid is cast before it is hashed, so the
same owner written in another letter case takes the same lock. T-R4.17b's
replace takes this lock for the old file's owner, with the old file left out
of the sum. An upload holds no other lock when it takes this one, and its
only row is the one it inserts.

**Namespace 73821: one phone number's consultation requests (T-R11.6).**
`pg_advisory_xact_lock(73821, hashtext(<phone digits>))` serialises the
requests the landing site's form sends for one number (§61). Every request
takes it, then counts that number's stored requests of the last 24 hours, and
a request under the cap of two is inserted in the same transaction, so
requests sent together cannot all be stored. The key is a hash of what a
visitor typed, which is why it has a namespace of its own. Two numbers whose
hashes collide wait for each other and nothing else.

## 29. Roles and permissions (T-R2.1)

`00054_create_roles_and_permissions.sql` stores the access model of plan 70 §4.1
as data. Its rows are reference data the app cannot run without, so the file
writes them (D-21).

- `app.permissions (key text PK, group_key, ordinal, in_matrix)` holds the
  catalogue: the deck's eighteen matrix rows in the matrix's order, with
  "Create student accounts" second in People (DG-03), then the four hidden keys
  (`scope.all`, `system.api_reference`, `system.data_export`, `system.leads`)
  with `in_matrix = false`, ordinals 4–7 of `system`. `key` is checked against
  `^[a-z]+(\.[a-z_]+)+$`, and `(group_key, ordinal)` is unique.
  `core/tests/catalogue_test.go` asserts that the table, `access.All()` and the
  contract's `PermissionKey` enum are the same list in the same order.
- `app.roles (id uuid PK DEFAULT uuidv7(), builtin_key UNIQUE, name, description,
  icon, color, copied_from, revision, created_by, created_at, updated_at)`.
  `builtin_key` is one of `admin`, `teacher`, `assistant`, `student`, or NULL for
  a custom role, and `roles_builtin_key_immutable` refuses any change to it.
  `icon` and `color` are checked against the Edit role dialog's twelve icons and
  seven colours. Names are unique case-insensitively (`roles_name_lower_key`).
  `revision` starts at 1 and moves with every grant change, so a cache keyed by
  `(id, revision)` is never stale. `copied_from` and `created_by` are not
  indexed: the table holds a handful of rows.
- `app.role_permissions (role_id, permission_key)` is the grant table, PK on the
  pair, with `role_permissions_permission_key_idx` for the foreign key to
  `permissions` (`ON DELETE RESTRICT`). A role's grants go with it
  (`ON DELETE CASCADE`), although nothing may delete a role (DG-52).
- The built-in rows: Quản trị viên (shield, dark), Giáo viên (graduation-cap,
  lime), Trợ giảng (hand-helping, blue), Học viên (user, gray), with the deck's
  descriptions in Vietnamese (D2, D11). The Teacher holds 13 keys, the Assistant
  6 and the Student `learning.take_tests`. The Admin stores nothing: it is the
  wildcard, with "Take tests" off (DG-51).
- Triggers on `role_permissions`, all row-level:
  - `role_permissions_guard` (BEFORE INSERT OR UPDATE) refuses a hidden key for
    any role, and any key but `learning.take_tests` for the Admin.
  - `role_permissions_keep_student_take_tests` (BEFORE DELETE OR UPDATE) keeps
    `learning.take_tests` on the built-in Student.
  - `role_permissions_bump_revision` (AFTER INSERT OR UPDATE OR DELETE) moves
    `roles.revision` for every role a grant leaves or joins. It runs as the
    invoker; R5's role commands get UPDATE on `revision` with their writes.
  UPDATE is covered although no role may update a grant: an update is a delete
  and an insert in one statement.
- All three tables are read-only for `quizzivy_app`, narrowing `00009`'s
  default privileges; `00129_grant_role_writes.sql` (R5, T-R5.8) grants the role
  commands' writes: `INSERT` and `UPDATE (name, description, icon, color,
  revision, updated_at)` on `roles`, `INSERT` and `DELETE` on `role_permissions`.
  Never `DELETE` on `roles` and never any write on `permissions`.

`00055_create_student_like_roles_view.sql` adds `app.student_like_roles (id)`,
the one definition of a strict student target (plan 70 §4.3, D-24): the built-in
Student, or a custom role holding nothing but `learning.take_tests`. Built-in
roles other than Student are excluded by key, because the Admin stores only its
"Take tests" cell and would otherwise match. A single-table view is
automatically updatable, so the file revokes INSERT, UPDATE and DELETE on it
from `quizzivy_app`. `access.IsStudentLike` is the same predicate in Go.

## 30. A role per user, the session epoch and the last Admin (T-R2.2)

The expand half of moving users from `users.role` to `users.role_id` (plan 70
§3, D-25). 00105 (73-r3.md T-R3.1, §42) validated the constraint and dropped the
sync trigger, `users.role`, `users_role_active_idx` and `app.user_role`.

- `00056_add_users_role_id.sql` adds `role_id uuid REFERENCES app.roles ON
  DELETE RESTRICT`, nullable, and backfills it: `admin` → the Admin role,
  `student` → the Student role. `users_set_updated_at` is disabled for the
  backfill, so `updated_at` keeps meaning "the user changed". The file raises if
  a row is still NULL, then adds `users_role_id_not_null NOT NULL role_id NOT
  VALID` (PG18), which holds for every new and updated row.
- `users_sync_legacy_role` (BEFORE INSERT OR UPDATE OF `role`, `role_id`) keeps
  the two columns in step while v0.7.0 and v0.8.0 machines overlap:
  - an insert without `role_id` is the old binary's and takes it from `role`;
  - an insert or update with `role_id` derives `role`: `student` for a role in
    `student_like_roles`, `admin` for any other, over the column default;
  - an update of `role` alone re-derives `role_id`.
  The new binary inserts `role_id` (the built-in Student, found by
  `builtin_key` in the statement) and reads the legacy value through
  `student_like_roles`.
- `00057_index_users_role_id.sql` builds `users_role_id_active_idx ON app.users
  (role_id) WHERE disabled_at IS NULL` `CONCURRENTLY`, in a `NO TRANSACTION`
  file, because the table is populated.
- `00058_add_users_session_epoch.sql` adds `session_epoch integer NOT NULL
  DEFAULT 0` with `users_session_epoch_check (session_epoch >= 0)`. The
  constant default is metadata-only. A command that ends a user's access bumps
  it; in R2, a disable and a staff password reset.
- `00059_add_users_last_admin_guard.sql` adds `users_last_admin`, AFTER UPDATE
  OR DELETE, row-level, with no column list. When the old row was an active
  Admin and the new one is not, it takes `FOR NO KEY UPDATE` on the Admin row of
  `app.roles`, then raises `check_violation` with constraint `users_last_admin`
  if no active Admin remains. The count is its own statement, so under READ
  COMMITTED it sees a concurrent departure the lock waited for: of two
  transactions disabling the only two Admins, exactly one commits. Any other
  change returns before locking, so disabling a student takes no lock on
  `roles`.
  - The guarantee holds under READ COMMITTED, which every writer in the app
    uses, and under SERIALIZABLE. Two REPEATABLE READ transactions count on
    their own snapshots and could both pass; only a hand-written transaction
    runs that way. Locking the remaining Admins `FOR SHARE` would close it, but
    two departures that leave a third Admin would then deadlock, and that is
    the likelier case.
  - `FOR NO KEY UPDATE`, not `FOR UPDATE`: it serialises the guard against
    itself without conflicting with the `FOR KEY SHARE` a foreign-key check on
    `users.role_id` takes, so promoting one user to Admin does not hold up
    another Admin's departure (and two transfers cannot deadlock).
  - No column list: the v0.7.0 binary demotes by writing `role`, and a column
    list matches the columns an UPDATE names, not those a BEFORE trigger sets.
    Naming `role` would also have made 00105's `DROP COLUMN role` depend on the trigger.
- **The schema's first `SECURITY DEFINER` function (D-26).** The row lock
  needs UPDATE privilege on `app.roles`, which `00054` revokes from
  `quizzivy_app`. Running as the invoker, R5's demote and disable would fail
  with 42501 instead of the guard. It is owned by `quizzivy_migrate` and
  hardened as the PostgreSQL docs require for definer functions:
  - `search_path = pg_catalog, app, pg_temp`. An unlisted `pg_temp` is searched
    first for relations and types, so a session that can create temporary
    objects could otherwise plant a `pg_temp.uuid` domain whose CHECK runs as
    the owner.
  - Every type and relation inside is schema-qualified.
  - EXECUTE is revoked from PUBLIC, so no role can attach it to a table of its
    own. A trigger fires regardless of EXECUTE.

`platform/db/tests/last_admin_test.go` (`TestTheLastActiveAdminCannotLeave`) proves
the guard on a scratch database migrated to head. As the app role it checks that
each way out is refused and maps to `ErrLastAdmin`, that a student change takes no
lock on the Admin role, the two-transaction race, that a foreign-key check on the
Admin role does not hold the guard up, and the definer's attributes. It carries
the `integration` tag and runs where `TEST_DESTRUCTIVE=1` is set, as CI does. It
needs a database of its own because the guard counts every active Admin in the
database, so "the last one" is not a state a shared database can hold while other
packages create Admins.

The v0.7.0 expand test that first held these checks (`expand_r2_test.go`) also
checked the backfill and both insert paths on the way up from v0.7.0's schema. It
was retired after v0.10.0 shipped 00105 and 00106: nothing it ran against exists any
more.

## 31. Ownership (T-R2.9)

The expand half of per-teacher ownership (plan 70 §3, D-22, D-23). 00106
(73-r3.md T-R3.2, §43) validated every constraint below and dropped the fill
triggers and their functions.

- `00060`–`00063` add `owner_id uuid` to `tests`, `questions`,
  `question_groups` and `media_assets`, beside the provenance column each
  already has. Each file:
  - backfills `owner_id` from `created_by` (`uploaded_by` for media) with the
    table's `*_set_updated_at` trigger disabled, so no `updated_at` moves. An
    open builder tab sends a test's `updated_at` back as `expectedUpdatedAt`,
    and a moved value would fail its next autosave with `STALE_WRITE` during
    the deploy. `media_assets` has no `updated_at`;
  - raises if a row is still NULL;
  - adds `<table>_owner_id_not_null NOT NULL owner_id NOT VALID` (PG18);
  - adds a BEFORE INSERT trigger, `<table>_fill_owner`, that sets `owner_id`
    from the provenance column when the v0.7.0 binary inserts without it.
    `00060` creates `app.fill_owner_from_created_by()`, which `00061` and
    `00062` reuse; `00063` creates `app.fill_owner_from_uploaded_by()`.
- `00064` adds `users.created_by uuid REFERENCES app.users ON DELETE SET NULL`,
  nullable and not backfilled. NULL means the creator is unknown: every account
  that predates R2, and a Google self-join, which has none. Deleting the
  creator clears it rather than taking the account with it.
- `00065` adds `classes.teacher_id uuid`. `app.classes` has never had a
  `created_by`, so the backfill takes
  the oldest active Admin (by `created_at`, then `id`), the teacher v0.7.0
  shows for every class. It raises if no active Admin exists and a class does.
  `classes_fill_teacher` (BEFORE INSERT) applies the same rule to the old
  binary's inserts; it and its function `app.classes_fill_teacher()` share the
  name. It reads `users.role_id`, not the legacy `role`, so 00105's `DROP COLUMN
  role` could not break it.
- `00066`–`00070` add the foreign keys, `<table>_owner_id_fkey` and
  `classes_teacher_id_fkey`, each `REFERENCES app.users ON DELETE RESTRICT`
  and each in its own file after the columns. A column file holds ACCESS
  EXCLUSIVE on its table until it commits; a reference inline would then ask
  for SHARE ROW EXCLUSIVE on `users` while holding it. A v0.7.0 transaction
  that has written `users` and next needs a lock on that table would then wait
  on the migration while the migration waits on it: the student creation that
  enrols into classes through `class_members`' foreign key, or a user delete
  whose foreign-key checks read the referencing rows. The deadlock detector
  would abort one side, most likely the release. Apart, a column file never
  locks `users` beyond ACCESS SHARE, and a foreign-key file takes SHARE ROW
  EXCLUSIVE on the referencing table, which reads and foreign-key checks do
  not conflict with, so it simply waits for such a transaction to commit.
  `00064` keeps its inline reference: it references its own table.
- The new binary names every owner itself; the triggers existed only for the
  deploy overlap and 00106 dropped them:

  | Row | Owner written |
  |---|---|
  | a class | `teacher_id` = the acting user |
  | a new test, a bank question, a bank group | the acting user |
  | a duplicated test | the source test's owner; `created_by` stays the actor |
  | a committed Word import's test, its section groups and bank questions | the import's creator; `created_by` stays the committer (T-R2.12f) |
  | a section-owned group, a restored draft's question | the test's owner |
  | a group member | the group's owner |
  | a media asset | the uploader |
  | a student created by staff | `created_by` = the actor |
  | a Google self-join | `created_by` = NULL |

- Test fixtures and `seed/01-dev.sql` that insert a class name `teacher_id`.
  The class fill is the one that reads other rows: a fixture relying on it
  would take whichever fixture Admin is oldest at that moment, and a parallel
  package's delete of that user would then fail one side on the foreign key.
  The shared fixture in `constraints_test.go` also runs on scratch databases
  migrated to versions before `00065`, so it names `teacher_id` only when the
  column exists. Since 00106 every fixture and seed insert into `tests`,
  `questions`, `question_groups` and `media_assets` names `owner_id` too: a
  fixture that omits it fails with `23502`.

The expand half was proved in `expand_r2_test.go`: a legacy dataset at v0.7.0's
schema by two authors, migrated to the version before 00106, checked for the owner
backfill, the filled inserts and the `NOT VALID` constraints, with
`TestAddingTheClassTeacherWaitsForTheOldStudentCreateInsteadOfDeadlocking` holding
a v0.7.0-style student insert open across `00065`. Both windows closed with
v0.10.0, and the file was retired. What outlives them is in
`platform/db/tests/contract_state_test.go`: the owner foreign keys are validated
and RESTRICT, and an account's creator is optional and cleared when the creator
goes (`TestAnAccountsCreatorIsOptionalAndSurvivesItsCreator`).

## 32. Ownership indexes (T-R2.10)

`00071`–`00077` each hold one `CREATE INDEX CONCURRENTLY` in a `NO
TRANSACTION` file, because every table is populated and in use; Down is `DROP
INDEX CONCURRENTLY IF EXISTS`. `docs/setup/deploy.md` lists the drops to run
after an interrupted build.

| Index | Definition | Serves |
|---|---|---|
| `classes_teacher_idx` | `(teacher_id)` | a teacher's classes; the RESTRICT check on a user delete |
| `tests_owner_idx` | `(owner_id, id DESC) WHERE deleted_at IS NULL` | a teacher's tests list |
| `questions_owner_bank_idx` | `(owner_id, id DESC) WHERE deleted_at IS NULL AND context_group_id IS NULL` | a teacher's bank, without group members |
| `question_groups_owner_bank_idx` | `(owner_id, updated_at DESC, id DESC) WHERE owner_section_id IS NULL AND archived_at IS NULL` | a teacher's bank groups, in `00049`'s order |
| `media_assets_owner_idx` | `(owner_id, kind, created_at DESC) WHERE deleted_at IS NULL` | a teacher's media library, as `media_assets_kind_created_idx` serves everyone's |
| `users_created_by_idx` | `(created_by) WHERE created_by IS NOT NULL` | the accounts a staff member made; the SET NULL scan when they go |
| `assignments_creator_idx` | `(created_by, id DESC)` | a teacher's assignments |

The four partial indexes (tests, questions, question groups, media) cannot
serve the `owner_id` RESTRICT checks from `00066`–`00069`, which run on every
user delete (today only a student's) and do not filter on the partial
predicate. Each check scans its table, as the unindexed `created_by` and
`uploaded_by` checks already did, which is cheap at today's sizes. Only
`classes_teacher_idx` covers its check.

No plan is forced. At today's volumes a sequential scan is often the right
plan (§14), and the indexes earn their place as teachers and rows grow.

## 33. Encrypted join codes (T-R2.14a)

`00078` lets a join code be read back (D5, D-27) without letting a database dump
redeem one. Three columns join `app.class_join_codes`:

| Column | Type | Meaning |
|---|---|---|
| `code_ciphertext` | `bytea`, 36 bytes when set | a 12-byte nonce, the 8-byte code and a 16-byte AES-256-GCM tag; the additional data is the class id's 16 bytes, then the code id's |
| `key_id` | `smallint`, never 0 | the 16-bit HKDF fingerprint of the key that sealed the code and keyed its hash |
| `lookup_scheme` | `smallint NOT NULL DEFAULT 1`, 1 or 2 | 1: `code_hash` is the SHA-256 of the code (v0.7.0); 2: it is the HMAC-SHA256 under `key_id`'s lookup key |

- **`class_join_codes_scheme_consistent`** makes a row either legacy (scheme
  1, no ciphertext, no key) or fully sealed (scheme 2 with both). The v0.7.0
  binary's insert names none of the columns and is a legacy row.
- **`code_hash` keeps its `UNIQUE` index**, and it is still the only lookup
  path: a typed code is searched as `code_hash = ANY(candidates)`, the keyed
  hash under the current and the previous key. The newest matching row is
  taken, and it counts only against the candidate of its own key. From R5
  (T-R5.1) the legacy SHA-256 is not a candidate, and a scheme-1 row never
  matches: a revoked or expired legacy code answers as an unknown one.
- **`class_join_codes_live_encrypted`** (`00141`, T-R5.1):
  `CHECK (revoked_at IS NOT NULL OR code_ciphertext IS NOT NULL)`. A code that
  is not revoked is a sealed one, so no binary can issue or keep a code that
  only the legacy lookup would find. Expiry does not count: an unrevoked
  legacy code past its expiry was revoked at its `expires_at` by `00141`
  before the constraint was validated, and a sealed code that expires keeps
  its ciphertext. The file first raises if any unrevoked, unexpired code lacks
  a ciphertext; on production that count was 0 before the merge (T-R5.1's
  pull request). `ADD … NOT VALID` then `VALIDATE` in the same file, which
  runs in one transaction, so the `ADD`'s `ACCESS EXCLUSIVE` lock is held
  through the scan and joins wait for it; the table is small, so the wait is
  brief.
- **The keys never reach the database.** A dump yields ciphertexts and keyed
  hashes; without `JOIN_CODE_KEY` neither opens nor can be hashed through the
  code space. A legacy row's SHA-256 still can, and quickly: beside the
  stored four-character hint only 2^20 codes remain. That is why R4 replaced the
  live legacy codes at start-up (D5, below); since `00141` every legacy row is
  revoked, and since R5 none is looked up (T-R5.1).
- **Down refuses** while an unrevoked, unexpired scheme-2 code exists,
  because the previous binary looks codes up by SHA-256 alone.
- **The API replaced the legacy rows at start-up in v0.10.0 to v0.11.x
  (T-R4.22); R5 removed the job with the lookup it served (T-R5.1), since
  `class_join_codes_live_encrypted` leaves it nothing to find:**
  each unrevoked, unexpired scheme-1 row is revoked and a scheme-2 row is
  inserted for its class with the same `expires_at`, `max_uses` and
  `created_by` and `uses_count` (F-67), in one transaction per class under
  advisory key 41 (§28), audited with a NULL actor; a revoked or expired
  scheme-1 row is left as it is.
- **Lock order for a class and its join codes (F-23).** The transactions that
  lock a class row and one of its code rows take them in these modes and orders:
  - Until R5, the start-up rotation took advisory `(73819, 41)` (§28), then the
    class row `FOR NO KEY UPDATE`, then the class's active scheme-1 code row
    `FOR UPDATE`. `Rotate` and `Revoke` take the class row `FOR NO KEY UPDATE`, then update the
    code row, and take no advisory key.
  - `Rotate` reads `archived_at` in that same locking `SELECT` (F-64), so the read
    and the lock are one statement: an `Archive`, which holds the same row lock for
    its plain `UPDATE`, either committed first, and the locked read returns the
    archived row (READ COMMITTED re-reads the latest version after the wait), or
    waits for the `Rotate`. An archived class answers `ErrClassArchived` before any
    code row is touched, after the scope predicate has already answered
    `ErrClassNotFound` for a class the caller does not reach. `Revoke` does not read
    `archived_at` and stays allowed on an archived class.
  - A redemption (`EnrolNewMember`, `EnrolExisting`) takes the code row `FOR UPDATE`
    first, found by its lookup hash, and its member insert then takes `KEY SHARE`
    on the class row through the foreign key.
  - `NO KEY UPDATE` conflicts with itself, with `SHARE` and with `UPDATE`, and not
    with `KEY SHARE`. A redemption and the three writers above therefore never wait
    for each other in a cycle: the writer waits for the code row and goes on when the
    redemption commits. `Update` and `Archive` (a plain `UPDATE` of the class) and
    `AddMember` (`FOR SHARE`) still wait for those writers, and the writers for them.
  - `Delete` takes the class row `FOR UPDATE`, as every `DELETE` does, and removes the
    code rows by the cascade: the inverse of a redemption's order. It meets one only
    when the class was archived and deleted between the redemption's claim and its
    member insert, because a redemption of an archived class is refused before it
    takes a class lock. That window exists because the claim reads `archived_at` and
    `self_join_enabled` from the class row without a lock (`repositories/enrol.go`,
    `claimCode`), so an `Archive` can commit between a claim and its insert; this
    predates F-23 and is unchanged. `Delete` stays as it is: taking the code rows first
    would invert it against `Rotate` and `Revoke`.
  - Until R5, a contender outside this list could abort the rotation as a
    deadlock or serialization victim; the command tried that class once more
    (T-R4.22).

## 34. Notifications (T-R4.10a)

Two tables, both new and empty at release, so every column is `NOT NULL`
inline where it must be and no index is built `CONCURRENTLY`. The app role
gets SELECT, INSERT, UPDATE and DELETE on both through `00009`'s default
privileges; neither file writes a grant.

```sql
CREATE TABLE app.notifications (
  id         uuid PRIMARY KEY DEFAULT uuidv7(),
  user_id    uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  kind       text NOT NULL,                       -- dotted key, at most 64 characters
  params     jsonb NOT NULL DEFAULT '{}'::jsonb,  -- an object, at most 4096 bytes as text
  target     jsonb,                               -- NULL, or an object of at most 1024 bytes
  dedupe_key text NOT NULL,                       -- 1 to 200 characters
  created_at timestamptz NOT NULL DEFAULT now(),
  updated_at timestamptz NOT NULL DEFAULT now(),
  read_at    timestamptz,
  CONSTRAINT notifications_user_dedupe_key UNIQUE (user_id, dedupe_key)
);

CREATE TABLE app.notification_preferences (
  user_id    uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  event      text NOT NULL,
  in_app     boolean NOT NULL,
  email      boolean NOT NULL DEFAULT false,
  updated_at timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (user_id, event),
  CONSTRAINT notification_preferences_event_check CHECK (event IN (
    'attempt.submitted', 'attempt.flagged', 'assignment.closing', 'assignment.due_soon', 'result.ready'))
);
```

- **No sentence is stored.** The reader's console words a row from `kind` and
  `params` in the reader's language. `kind` is checked for its shape only
  (`notifications_kind_check`), so a release adds a kind in the contract and
  the domain without a migration.
- **`params` and `target` are bounded objects** (D-28): `notifications_params_shape`
  and `notifications_target_shape` require `jsonb_typeof(…) = 'object'` and
  bound `octet_length(…::text)`, as `00047` does. The text length is what
  the constraint measures because it is the same for a value whatever its
  storage: `pg_column_size` moves with compression and TOAST. A NULL
  `target` passes its check; the JSON value `null` does not.
- **`UNIQUE (user_id, dedupe_key)` is what a merge conflicts on.** `Notify`
  is one `INSERT … ON CONFLICT (user_id, dedupe_key) DO UPDATE`: a second
  notice about the same thing updates the row, makes it unread again
  (`read_at = NULL`) and, when asked to add, sums `count` and `toGrade` with
  the stored values inside the statement. Nothing reads the row first, so a
  class handing in within the same seconds loses no increment. The same key
  for two users is two rows.
- **A switch that is off stops the write.** The same statement inserts only
  when no `notification_preferences` row for the user and the kind's event has
  `in_app = false`; a missing row means the default, which is on. `email` is
  stored and read by nothing until R7.
- **`updated_at` moves by the trigger** on both tables (§13.2), on a merge
  and on a mark-read alike. `created_at` never moves: a merged row keeps its
  id, its place in the list and its retention.
- **Retention is 180 days from `created_at`.** `PruneNotifications` runs at
  API start-up and then daily and deletes `WHERE created_at < now − 180
  days`; it is idempotent and takes no lock beyond its rows.
- **`ON DELETE CASCADE` from `users`** on both tables: a deleted account
  takes its notifications and switches with it. Names inside another user's
  `params` stay, which is the hand-off in D-28.
- **Later releases replace `notification_preferences_event_check` by name** to
  add switches (R7, R10). The constraint name is part of the interface.

Indexes, and the statement each exists for:

| Index | Serves |
|---|---|
| `notifications_user_recent_idx (user_id, id DESC)` | The reader's list: `WHERE user_id = $1 AND id < $2 ORDER BY id DESC LIMIT n`, a keyset on the time-ordered uuidv7 id. The statement orders by the column, not by the `id::text` it returns, or the index cannot give the order. Its leading column also serves the cascade from `users` |
| `notifications_unread_idx (user_id) WHERE read_at IS NULL` | The unread count the shell polls (`GET /me/summary`) and "mark all read". Partial, so it holds unread rows only |
| `notifications_created_at_idx (created_at)` | The daily prune |
| `notifications_user_dedupe_key (user_id, dedupe_key)`, unique | The merge's conflict target |
| `notification_preferences_pkey (user_id, event)` | The five switches of one user, and the switch lookup inside `Notify` |

`repositories/tests/plan_test.go` seeds 50,000 rows for 200 users inside a
transaction it rolls back and asserts that the list reads
`notifications_user_recent_idx` alone, with the cursor as an index condition
and no sort, and that the count uses `notifications_unread_idx`.

A bell that names an audience (DG-170, spec v0.80) adds `kind = ANY($n::text[])` to the list, the count
and both markings, where the array holds that console's kinds (`notifications/domain/audience.go`). It
adds no column, index or migration: the list reads the same index in the same order and applies the kind
as a filter, and the count finds the user's unread rows through `notifications_unread_idx` and reads
their kind from the few rows it returns. The markings add the same filter to statements that already
select by `user_id`. The plan test asserts the audience list and count as it asserts the others.

## 35. Caller profile and preferences (T-R4.7)

`00085_add_users_profile_fields.sql` adds five nullable text columns to
`app.users`. The display-name check accepts 1–80 characters after `btrim`;
the application stores the trimmed value. Phone accepts 6–20 digits, spaces
and plus signs. Locale is `vi` or `en`. A non-null time zone has 1–64
characters; the application additionally validates it with `time.LoadLocation`.
`avatar_key` holds the storage key of the photo (`avatars/{userId}/{uuid}.png`),
written and cleared by T-R4.8 (`PUT` and `DELETE /me/avatar`) with an audit row each;
this migration adds no photo operation and T-R4.8 adds no column. Down drops the five columns and their checks.

`00086_add_users_preferences.sql` adds `preferences jsonb NOT NULL DEFAULT
'{}'`. Named checks require an object and at most 8192 bytes of normalized
`preferences::text`, measured by `octet_length`. This is the stored UTF8
representation limit, separate from the HTTP body limit. Down drops the
column and both checks. No new index or privilege is needed. Existing inserts
that omit these columns retain nullable fields and an empty object.

The contract restricts preference keys and nested assignment-default fields.
A PATCH merges top-level keys; a supplied nested object replaces that key's
previous object. An empty object is a no-op. Read defaults do not materialize
locale, zone or preference keys in the row. The effective display zone is
`Asia/Ho_Chi_Minh` until the caller explicitly stores another valid zone.

Both profile and preference writes lock and read the current row before
merging. Mutation and audit insertion use one data-modifying CTE. Only actual
changed fields are audited, with sorted private field names; no-op writes
produce no audit. Invalid audit metadata rolls back the mutation as well.
Concurrent disjoint writes therefore retain both changes, while the same key
follows lock acquisition order. Disabled callers are rechecked against the
locked row. The legacy full-name rename audit remains compatible.

Private fields appear only in the caller's `CurrentUser`. Public `User`
projections exclude phone, locale, zone and preferences. Student class, intro
and join-preview teacher names use `coalesce(display_name, full_name)` and
add no private field. `/join/preview` still exposes only the teacher's chosen
student-facing name through its existing field. Contract and hosted API/isolation
checks cover these public/private projection boundaries.

The independently verified fixture helpers register cleanup before insert,
use only newly allocated ordinary Student IDs, drain repository writers before
releasing locks, and check exact removal. Audit rows are retained; deleting
the owned user leaves the audit actor null through the existing foreign key.
Failure coverage requires real reached-stage markers and canceled-Commit
proof; successful cleanup cannot stand in for an intended failure branch.
No legacy user, role, owner trigger or compatibility alias is removed here.

## 36. Question level, skill and legacy choice compatibility (T-R4.15)

Migrations `00087_add_questions_level_skill.sql` and
`00088_add_test_version_questions_level_skill.sql` add nullable text columns
`level` and `skill` to the bank and frozen question tables. Named CHECK sets
accept the seven CEFR levels and six skills recorded in spec §7.1; null remains
valid. There is no backfill, index, new privilege or trigger. Each Down removes
only its two columns and matching checks.

New teacher authoring rejects a choice array above eight. Storage and frozen
read contracts remain uncapped so historical nine-option content can be read,
bodylessly copied, published and restored. Included import questions undergo
the same authoring refusal; a late refusal rolls back earlier writes in the
commit transaction. These restrictions do not delete or rewrite old content.

Bank writes, standalone and grouped snapshots, structural copies and restored
drafts carry both fields. Snapshot values are independent of subsequent bank
edits; existing question/media row-lock ordering is unchanged. Draft list skills
combine both standalone and group-member arms, drop nulls and return a distinct
sorted array. Metadata facets retain the other dimensions and owner scope while
omitting their own dimension. The existing accent-folded search expression is
unchanged. No representative query-plan or runtime performance claim is made.

The combined candidate contains the full migration inventory 00001–00091.
Its purpose-database app/migrate tests, the isolated 87/88 down/up rehearsal and
the separate historical oversized-choice inventory on the previous database remain acceptance gates.
A synthetic nine-option fixture is compatibility evidence, not a count of real
historical rows.

## 37. Alt text for a question's image (T-R4.62a)

Migrations `00097_add_questions_media_alt.sql` and
`00098_add_test_version_questions_media_alt.sql` add one nullable `text` column,
`media_alt`, to the bank and frozen question tables. Each carries a named CHECK,
`questions_media_alt_check` and `test_version_questions_media_alt_check`, of
`char_length(media_alt) BETWEEN 1 AND 1000`, added with the column. There is no
default, backfill, index, trigger or new privilege, and each Down drops its
constraint and column. 00093 to 00096 were reserved for other R4 tasks and are
unused: those tasks took the next number above the integration branch's highest when
their pull requests opened (T-R4.11 took 00099 and 00100, T-R4.12 00101, T-R4.9
00102), so the inventory skips from 00092 to 00097 and goose applies 00097 across
the gap.

Only an image has alt text. `Input.Validate` refuses a value unless the
resolved media kind is `image`, with a field error on `mediaAlt` (400
`VALIDATION_FAILED`, `details.mediaAlt`), and also refuses a blank one and one
over 1000 characters; publish validates again. The bank store writes the value
only beside an image, so clearing the media, or changing it to audio, leaves
NULL. A write replaces the stored value, as it does for `level` and `skill`, so
an update that leaves `mediaAlt` out clears it. A file replacement keeps the
question's alt text, because it never changes the kind.

Publish copies the bank value into `test_version_questions.media_alt` in the
statement that freezes the question; the draft read, the lock order and the
`media.LockForVersionUse` and `questions.LockForDraftUse` calls are unchanged.
Restore as draft copies it back from the version, a duplicated group copies the
draft's, and the version preview, the student's paper and the result read the
frozen value. The version diff puts it in the `media` part of a question, so a
changed alt text is one `changed` entry and raises `unpublishedChanges`.

### Contract step for the image rule (R5, after v0.10.0)

R4 enforces "alt text only beside an image" in the write path and nowhere in the
schema, because an R3 binary can still change an image to audio without touching
`media_alt`, and a check would turn that write into an error during the rolling
deploy. Once v0.10.0 is the only binary, the rule moves into the schema, in three
files that follow expand then contract:

1. **Clear what the rule would refuse, on `questions` only.**
   `UPDATE app.questions SET media_alt = NULL WHERE media_alt IS NOT NULL AND
   media_asset_kind IS DISTINCT FROM 'image'::app.media_kind`. A bank row is
   editable, and the only rows it can touch are ones an R3 binary left behind. On
   `test_version_questions` there is no UPDATE: a published version does not change,
   and none can hold the pair, because publish validation refuses alt text beside
   other media and an R3 publish writes NULL. The step runs `SELECT count(*) FROM
   app.test_version_questions WHERE media_alt IS NOT NULL AND media_asset_kind IS
   DISTINCT FROM 'image'::app.media_kind` first and stops for a decision on any
   other answer than 0, instead of rewriting a version.
2. **Add the checks without validating them.**
   `ALTER TABLE app.questions ADD CONSTRAINT questions_media_alt_image_check CHECK
   (media_alt IS NULL OR media_asset_kind IS NOT DISTINCT FROM 'image'::app.media_kind)
   NOT VALID`, and the same on `app.test_version_questions` as
   `test_version_questions_media_alt_image_check`. New and changed rows are checked
   from here on.
3. **Validate.** `ALTER TABLE ... VALIDATE CONSTRAINT` for each, which scans the table
   under a `SHARE UPDATE EXCLUSIVE` lock and blocks no write.

The kind needs no trigger and no join: both tables already hold it as
`media_asset_kind`, tied to the asset by the composite foreign key
`(media_asset_id, media_asset_kind)` to `media_assets(id, kind)` and to
`media_asset_id` by `questions_media_pair_complete` and `tvq_media_pair_complete`.
The predicate must say `IS NOT DISTINCT FROM`, as `00011` does for audio: with a plain
`= 'image'` a NULL kind makes the whole check NULL, and a CHECK passes on NULL, so alt
text with no media at all would be accepted. Each Down drops its constraint, and the
three files are numbered when R5 plans them.

## 38. Per-student overrides (T-R4.12)

`00101_create_assignment_student_overrides.sql` adds one table. Down drops it.

```sql
CREATE TABLE app.assignment_student_overrides (
  assignment_id    uuid NOT NULL REFERENCES app.assignments(id) ON DELETE CASCADE,
  student_id       uuid NOT NULL REFERENCES app.users(id) ON DELETE CASCADE,
  closes_at        timestamptz,
  duration_minutes integer,
  extra_attempts   smallint NOT NULL DEFAULT 0,
  reason           text NOT NULL,
  created_by       uuid REFERENCES app.users(id) ON DELETE SET NULL,
  created_at       timestamptz NOT NULL DEFAULT now(),
  updated_at       timestamptz NOT NULL DEFAULT now(),
  PRIMARY KEY (assignment_id, student_id)
  -- and the four named checks in the table below
);
```

| Constraint or index | What it holds |
|---|---|
| `assignment_student_overrides_pkey (assignment_id, student_id)` | One override per student and assignment; its leading column serves the cascade from `app.assignments` and every read of one assignment's overrides |
| `assignment_student_overrides_student_idx (student_id)` | The cascade from `app.users` |
| `..._duration_check` | `duration_minutes BETWEEN 1 AND 600`, the assignment's own bound |
| `..._extra_attempts_check` | `extra_attempts BETWEEN 0 AND 10` |
| `..._reason_check` | `char_length(reason) BETWEEN 1 AND 500`; the command stores the trimmed reason, so a reason of only whitespace never reaches the check |
| `..._changes_check` | `closes_at IS NOT NULL OR duration_minutes IS NOT NULL OR extra_attempts > 0`: a row that changes nothing is a DELETE |

`created_by` is `ON DELETE SET NULL`, so removing a teacher's account keeps the
accommodation they gave. The previous release neither reads nor writes the table, so
the table needs no expand step, and a rolled-back binary leaves its rows alone. The
app role holds the usual `SELECT, INSERT, UPDATE, DELETE` through the default
privileges. `00139_grant_maintenance_role.sql` grants `quizzivy_maintenance` `SELECT` of
`assignment_id, student_id, closes_at` and `UPDATE (closes_at)` on it for the maintenance extension
(T-R4.12b, §55).

**The merge.** `setStudentOverrides` computes the merged row in its `wanted`
CTE, from the existing override, and inserts that row: PostgreSQL checks the
CHECKs on the proposed row before it looks for the conflict, so a candidate
that carried only the request's fields would fail `..._changes_check` on a
student whose stored row holds the rest. `ON CONFLICT DO UPDATE` then takes the
merged values from `EXCLUDED`. The assignment row is held `FOR NO KEY UPDATE`
for the transaction, which serialises writers of one assignment's window and
overrides and does not block an attempt's insert (its foreign-key check takes
`FOR KEY SHARE`).

**Reading the student's window.** `schedule.OverrideJoin` is the `LEFT JOIN` on the
student, `schedule.CloseOf("o")` the close it yields, and `schedule.Window.WithOverride`
its Go twin; `attempts.Rules`, `attempts.RulesFor`, `LoadResult` and the student's card
and intro all read through them. An override's `closes_at` never closes a student
sooner: the close is `greatest(least(closed_at, closes_at), o.closes_at)`.

**Moving the deadlines in progress (12b).** `extendAssignment`, `updateAssignment`,
`reopenAssignment` and `setStudentOverrides` end by calling `schedule.RecomputeDeadlines` in the
transaction that changed the window; `deleteStudentOverride` takes the same two locks and
recomputes nothing, because removing an override can only shorten a student's window and a
deadline never moves earlier. An update or a reopening recomputes the whole assignment
unconditionally, and a shorter close or a Close now moves nothing for the same reason. An
attempt whose `deadline_at` is not after the database's `now()` is over, swept or not, and is
skipped, so no writer revives it. The recompute sets `deadline_at` of each `in_progress` attempt to `least(started_at +
coalesce(o.duration_minutes, a.duration_minutes), CloseOf("o"))` where that is later than the
deadline the attempt has, and writes one `attempt.extended` audit entry per attempt moved
(`deadline_at` old and new, the cause, the assignment) through a data-modifying CTE. A deadline
never moves earlier: removing an override, or a time limit shorter than the one an attempt
started under, leaves a running attempt alone, and a deadline that a maintenance window pushed
past the rule stays where it is. The recompute is limited to `studentIds` for an override and
runs over every attempt of the assignment for an extension.

*Lock order, always:* the maintenance-windows advisory lock `(73819, 40)` shared, then the
assignment row, then the attempt rows in id order. An attempt start takes the lock and the
assignment row `FOR SHARE` before it inserts; the five writers above take the assignment row
`FOR NO KEY UPDATE` (`updateAssignment` its long-standing `FOR UPDATE`), both of which conflict
with `FOR SHARE`, so a start waits for them; a plain `NO KEY` lock does not conflict with the
`FOR KEY SHARE` an attempt's foreign key takes. A start therefore either commits before the writer reads the
attempts, and the recompute moves the attempt it inserted, or reads the rules after the writer
committed, and computes its deadline from the new window. `window-schedule` takes the lock
exclusively and updates assignments and attempts in one statement, so it never runs among them.

*The start race (R12a-5).* `attempts.Store.Create` re-reads the rules inside its transaction,
after the maintenance guard, with `FOR SHARE OF a`, and stores the deadline it computes from
that read. The service's earlier read, outside the transaction, decides what the first
maintenance check covers and nothing else: the transaction checks again that the student is
targeted and that the committed window is open, and when the deadline it computes is later than
the one the first check covered, it runs the maintenance check a second time over the longer span. `FOR SHARE OF o` is not taken: an override is written under the assignment row
lock, so the assignment lock already orders a start against every override write, and a lock on
the override row would only add a second, unordered path. The override join is a `LEFT JOIN`,
and `FOR SHARE` on its nullable side is refused by PostgreSQL in any case.

## 39. Where a device last refreshed (T-R4.9)

`00102_add_refresh_tokens_geo_label.sql` adds one nullable column. Down drops the constraint,
then the column.

```sql
ALTER TABLE app.refresh_tokens
  ADD COLUMN geo_label text
    CONSTRAINT refresh_tokens_geo_label_check
    CHECK (char_length(geo_label) BETWEEN 1 AND 80);
```

The server builds the label as "City, CC" from `CF-IPCity` and `CF-IPCountry`, only when
`CLIENT_IP_HEADER` names `CF-Connecting-IP` and the request carries it. A sign-in stores it, and a
rotation stores the label of its own request when it has one and copies the predecessor's when it
has none, so a family's head row says where the device last signed in or refreshed. The check
scans the table once while the column is added; `refresh_tokens` is pruned by expiry, so the scan is
cheap, and a nullable column with no default rewrites nothing. The label reaches no log and no
`audit_log` row, and leaves the server only in `GET /auth/sessions`, to the owner of the family.

A session is a family with an unrevoked, unexpired row. The list reads it through
`refresh_tokens_user_live_idx (user_id) WHERE revoked_at IS NULL`, and the current session's
lookup by `token_hash` and `refresh_tokens_family_idx`; neither needed a new index.

## 40. Composed text (F-37)

`00103_compose_text_nfc.sql` changes data and no schema. Be Vietnam Pro draws the precomposed
Vietnamese letters, so text a person typed in a decomposed form (Unikey's "Unicode tổ hợp", a file
name from a Mac, a paste from a PDF) fell back to another font in a title or a name. From this
release the server composes the text it stores (spec §12), and this file brings the rows written
before to the same form.

**What it rewrites.** Each plain column below is set to `normalize(col, NFC)` where it
`IS NOT NFC NORMALIZED`, one `UPDATE` per column from a single list in a `DO` block:
`tests` (`title`, `description`), `test_sections` (`title`, `instructions`), `questions`
(`sample_answer`, `transcript`, `media_alt`, `tags`, and `prompt` and `explanation` only where
`prompt_content` / `explanation_content` is null), `question_options.text` where `content` is null,
`question_blank_answers.answer`, `question_groups.title`, `group_stimuli.title`,
`group_recordings.transcript`, `classes` (`name`, `description`), `users` (`full_name`,
`display_name`), `media_assets` (`display_name`, `original_filename`), `word_imports.title`,
`word_import_sources.filename`, `assignments.student_note`, `assignment_student_overrides.reason`
and `attempts` (`teacher_note`, `void_reason`). A tag array is composed element by element, a
repeat that composing makes of two spellings is dropped, and the order of first appearance is kept.
A value is left as it is when composing would take it past the `CHECK` that bounds its column
(`tests.title` 200, `classes.name` 120, `attempts.teacher_note` 2000 and the rest of the list), which
only a few scripts can do (U+0958 grows to two characters): no row can stop the deploy.

**What it leaves, and why.** The published versions (`test_version_*`, `test_versions.change_note`)
are frozen. `attempt_answers` is a student's saved work, and the server composes new saves.
`attempt_events` and `audit_log` are append-only. Every prose document (`prompt_content`,
`explanation_content`, `question_options.content`, `question_groups.instructions`,
`group_stimuli.content`) and the plain text kept beside one are left together: a write checks that
the text equals the document's projection, SQL cannot derive that projection, and composing the two
apart breaks the equality where a combining mark opens a text node. The next save of such a row
composes the pair, and the web composes it where it draws. Emails, passwords, tokens, join codes, ids,
keys, kinds, statuses and URLs are never composed.

**The accepted answers.** `UNIQUE (blank_id, answer)` would refuse composing a decomposed answer
whose composed twin exists, so the file first deletes, per blank and per composed form, every row but
one, preferring the row that is already composed. The grader folds the two spellings into one
(`normalise` composes both sides), so the answer the deleted row gave is still accepted. The write
path de-duplicates the same way.

**`updated_at`.** `app.set_updated_at()` sets `updated_at := now()` on every `UPDATE`, unconditionally.
`tests.updated_at` is the token an open editor sends back with its autosave (a moved one is a 409),
the lists sort on it, and `word_imports.updated_at` is the clock idle retention reads. So for each of the eight
tables that has such a trigger (`tests`, `questions`, `question_groups`, `classes`, `assignments`,
`assignment_student_overrides`, `users`, `word_imports`) the file runs `ALTER TABLE … DISABLE TRIGGER
<name>` before the rewrite and `ENABLE TRIGGER <name>` after it, in the same transaction. It names the
trigger: never `ALL`, never `session_replication_role`. The other tables the file touches have no such
trigger.

**Lock and duration.** One transaction, no batching, no table rewrite, no index build. `DISABLE
TRIGGER` takes `SHARE ROW EXCLUSIVE` on its table until the transaction commits: a write to one of
those eight tables (the autosave of a test, a profile edit) waits, and a read does not. The
`UPDATE`s take `ROW EXCLUSIVE` and block no reader and no writer of another row. Production holds tens
of questions and a handful of accounts (T-R4.15), so the transaction lasts milliseconds to seconds.
`SET LOCAL lock_timeout = '5s'` makes it fail instead of wait: a transaction that holds a conflicting
lock for longer than five seconds makes the migration fail at its first `ALTER TABLE`, rather than queue
every writer behind it. A failure rolls the whole transaction back, the disabled triggers included
(`DISABLE TRIGGER` is transactional), so nothing is left half done or disabled, and the deploy is
retried; the file is idempotent, so a retry, or a second run after the old binary has written
decomposed text, changes only the rows that are not composed.

**The deploy log.** The `DO` block raises `NOTICE`s: how many decomposed duplicate accepted answers
were folded, the rows per column that the `CHECK` guard left (with the table and column, nonzero
counts only), or that every listed column is composed. `TestTheComposeMigration*` captures them
through pgx's `OnNotice`.

**Down.** A no-op with a comment, a deliberate deviation (D-38). The file is data only and
forward-safe.
## 41. When and where a class meets (T-R4.18)

`00104_add_classes_schedule_room.sql` adds two nullable columns. Down drops the two constraints,
then the two columns. The number follows 00102 because 00103 is reserved for F-37, and the order
of merging is the rule: F-37 (00103) merges before T-R4.18 (00104). If the order ever inverts, the
second pull request renumbers its migration before it merges. goose refuses a database that has
applied 00104 when 00103 is missing ("found 1 missing migrations"), and a deploy never passes
`-allow-missing` to get past it.

```sql
ALTER TABLE app.classes
  ADD COLUMN schedule_label text
    CONSTRAINT classes_schedule_label_check
    CHECK (char_length(schedule_label) BETWEEN 1 AND 120),
  ADD COLUMN room text
    CONSTRAINT classes_room_check
    CHECK (char_length(room) BETWEEN 1 AND 60);
```

The commands trim both and store NULL for a value that is blank once trimmed, so a check never
meets an empty string. The checks scan `classes` once while the columns are added; a nullable column
with no default rewrites nothing. Both columns are read by the teacher's class reads, by the class a
student joins and by the student's own classes; neither reaches an index, a log or an audit row.

The class average (`Class.averageScore`) is derived, not stored. It reads the best graded attempt of
each live member on each assignment that targets the class, through
`attempts_student_started_idx (student_id, started_at DESC)`, `assignment_classes_class_idx` and
`attempt_answers_pending_idx`; on 25 classes with 3,000 attempts each (75,000 attempts) the plan is an
index scan of `attempts` with no sequential scan and takes 173 ms for the page and 6.8 ms for one class,
so no index was added.

## 42. The legacy role goes (T-R4.49, T-R3.1)

The contract half of §30 (D-25). `00105_drop_users_legacy_role.sql` takes the legacy role out
once nothing older than v0.8.0 can still be serving. v0.8.0 and the previous binary, v0.9.0,
never name `users.role`, insert `role_id` themselves, derive what they need from
`student_like_roles`, and accept a token with or without a `role` claim.

One transaction, `SET LOCAL lock_timeout = '5s'`, in this order:

1. `VALIDATE CONSTRAINT users_role_id_not_null` under SHARE UPDATE EXCLUSIVE, so reads and writes
   continue. A row without a role stops the migration here with `23502`, before anything is
   dropped. The constraint has refused every new and updated row since 00056, so a row inserted
   meanwhile cannot make the validation fail.
2. `DROP TRIGGER users_sync_legacy_role` and its function. The trigger goes first: its
   `UPDATE OF role` list depends on the column, and dropping the column first fails.
3. `DROP INDEX users_role_active_idx`, `DROP COLUMN role`, `DROP TYPE app.user_role`. There is no
   `IF EXISTS` anywhere, so a wrong name fails the migration rather than leaving an object.

Steps 2 and 3 hold ACCESS EXCLUSIVE on `app.users` to commit. Nothing is rewritten, because a
dropped column is only marked, so the window is milliseconds at any size. What waits is a read or
write of `app.users` in those milliseconds. A query already running on the table delays the lock
request, and every later query queues behind the request, so `lock_timeout` turns a lock that does
not arrive within five seconds into a failed migration: the release stops with the schema as it
was (`55P03`), instead of a sign-in queue. The app role's grants on `app.users` are table level, so
a column added back by Down inherits them.

A deploy that fails after the migration leaves v0.9.0 serving the contracted schema, which it
reads. A rollback as far as v0.8.0 works for this migration too; v0.7.0 names the column
([`docs/setup/deploy.md`](Setup-Deploy) says roll forward).

Down restores the enum (and `USAGE` for the app role, granted explicitly rather than left to default
privileges), the column, backfilled with `users_set_updated_at` disabled so no `updated_at` moves,
then `NOT NULL DEFAULT 'student'`, the index, the function and the trigger. The backfill reads
`app.student_like_roles`: a rule over grants alone would call an Admin with "Take tests" on a
student. The constraint stays validated, because Down never weakens a valid `NOT NULL`. Nothing
runs it in production.

Tests: `platform/db/tests/contract_state_test.go` (what is gone and what is kept, and the refusal of
a user without `role_id`) and `core/tests/legacy_role_test.go`, which fails on the legacy role
anywhere in `server/`, `seed/` and `docker/` except the directory of migration tests. The stop at a
user without a role, the give-up under a held lock and the Down were proved in `contract_r3_test.go`
and the old-binary window in `expand_r2_test.go`; both were retired after v0.10.0 shipped this
migration. `TestMigrationsAreReversible` still runs this Down, and no longer checks what it restores.

_Part 2 of 3 of [20 — Data Model](Plan-20-Data-Model) · [Previous](Plan-20-Data-Model-Part-1) · [Next](Plan-20-Data-Model-Part-3)_


---
<sub>Generated from [`docs/plan/20-data-model.md`](https://github.com/Quizzivy/docs/blob/develop/docs/plan/20-data-model.md) in Quizzivy/docs. Edit that file in its repository; changes made on this page are overwritten.</sub>
<!-- generated by scripts/wiki/build.py; edit the source file in the repository -->
