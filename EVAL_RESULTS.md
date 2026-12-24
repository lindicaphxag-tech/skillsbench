# eval-agent run 51490757652 (23ae37b13bc8e6b9e99ed52b2743b3d9ed0adc99)

## no-skill reward
jobs-no-skill/2026-12-24__02-22-30/contract-clause-diff__9536b3c6/verifier/reward.txt -> 0

## with-skill reward
jobs-with-skill/2026-12-24__02-24-07/contract-clause-diff__86b96d82/verifier/reward.txt -> 1

## no-skill summary.json
{
  "job_name": "2026-12-24__02-22-30",
  "agent": "goose",
  "model": "deepseek/deepseek-chat",
  "environment": "docker",
  "concurrency": 4,
  "agent_idle_timeout_sec": 600,
  "usage_tracking": {
    "requested": "auto"
  },
  "loop": {
    "strategy": "single-shot"
  },
  "total": 1,
  "passed": 0,
  "failed": 1,
  "errored": 0,
  "pass": 0,
  "fail": 1,
  "error": 0,
  "verifier_errored": 0,
  "idle_timeout": 0,
  "error_categories": null,
  "verifier_error_categories": null,
  "score": "0.0%",
  "score_ratio": 0.0,
  "score_excl_errors": "0.0%",
  "score_excl_errors_ratio": 0.0,
  "mean_reward": 0.0,
  "elapsed_sec": 95.35227632522583,
  "memory_score": null,
  "memory_score_coverage": 0.0,
  "memory": {
    "scored": 0,
    "avg_score": null,
    "score": null
  },
  "memory_scores": {},
  "total_skill_invocations": 0,
  "avg_skill_invocations": 0.0,
  "total_input_tokens": 62499,
  "total_output_tokens": 2331,
  "total_cache_read_tokens": 47360,
  "total_cache_creation_tokens": 0,
  "total_tokens": 64830,
  "total_cost_usd": 0.00654402,
  "avg_cost_per_trial_usd": 0.00654402,
  "telemetry_coverage": 1.0,
  "total_tool_calls": 9,
  "avg_tool_calls_per_task": 9.0,
  "max_tool_calls_per_task": 9,
  "total_trajectory_steps": 17,
  "avg_trajectory_steps_per_task": 17.0,
  "max_trajectory_steps_per_task": 17,
  "total_trajectory_tool_call_steps": 9,
  "avg_trajectory_tool_call_steps_per_task": 9.0,
  "max_trajectory_tool_call_steps_per_task": 9,
  "trajectory_summary_coverage": 1.0,
  "timing_coverage": 1.0,
  "environment_setup_time_sec": 14.8,
  "avg_environment_setup_time_sec": 14.8,
  "max_environment_setup_time_sec": 14.8,
  "agent_setup_time_sec": 20.8,
  "avg_agent_setup_time_sec": 20.8,
  "max_agent_setup_time_sec": 20.8,
  "agent_execution_time_sec": 30.0,
  "avg_agent_execution_time_sec": 30.0,
  "max_agent_execution_time_sec": 30.0,
  "verifier_time_sec": 4.1,
  "avg_verifier_time_sec": 4.1,
  "max_verifier_time_sec": 4.1,
  "total_time_sec": 94.4,
  "avg_total_time_sec": 94.4,
  "max_total_time_sec": 94.4
}

## with-skill summary.json
{
  "job_name": "2026-12-24__02-24-07",
  "agent": "goose",
  "model": "deepseek/deepseek-chat",
  "environment": "docker",
  "concurrency": 4,
  "agent_idle_timeout_sec": 600,
  "usage_tracking": {
    "requested": "auto"
  },
  "loop": {
    "strategy": "single-shot"
  },
  "total": 1,
  "passed": 1,
  "failed": 0,
  "errored": 0,
  "pass": 1,
  "fail": 0,
  "error": 0,
  "verifier_errored": 0,
  "idle_timeout": 0,
  "error_categories": null,
  "verifier_error_categories": null,
  "score": "100.0%",
  "score_ratio": 1.0,
  "score_excl_errors": "100.0%",
  "score_excl_errors_ratio": 1.0,
  "mean_reward": 1.0,
  "elapsed_sec": 82.35030794143677,
  "memory_score": null,
  "memory_score_coverage": 0.0,
  "memory": {
    "scored": 0,
    "avg_score": null,
    "score": null
  },
  "memory_scores": {},
  "total_skill_invocations": 0,
  "avg_skill_invocations": 0.0,
  "total_input_tokens": 36255,
  "total_output_tokens": 1691,
  "total_cache_read_tokens": 28032,
  "total_cache_creation_tokens": 0,
  "total_tokens": 37946,
  "total_cost_usd": 0.003797556,
  "avg_cost_per_trial_usd": 0.003797556,
  "telemetry_coverage": 1.0,
  "total_tool_calls": 5,
  "avg_tool_calls_per_task": 5.0,
  "max_tool_calls_per_task": 5,
  "total_trajectory_steps": 9,
  "avg_trajectory_steps_per_task": 9.0,
  "max_trajectory_steps_per_task": 9,
  "total_trajectory_tool_call_steps": 5,
  "avg_trajectory_tool_call_steps_per_task": 5.0,
  "max_trajectory_tool_call_steps_per_task": 5,
  "trajectory_summary_coverage": 1.0,
  "timing_coverage": 1.0,
  "environment_setup_time_sec": 2.9,
  "avg_environment_setup_time_sec": 2.9,
  "max_environment_setup_time_sec": 2.9,
  "agent_setup_time_sec": 20.8,
  "avg_agent_setup_time_sec": 20.8,
  "max_agent_setup_time_sec": 20.8,
  "agent_execution_time_sec": 30.0,
  "avg_agent_execution_time_sec": 30.0,
  "max_agent_execution_time_sec": 30.0,
  "verifier_time_sec": 4.0,
  "avg_verifier_time_sec": 4.0,
  "max_verifier_time_sec": 4.0,
  "total_time_sec": 82.2,
  "avg_total_time_sec": 82.2,
  "max_total_time_sec": 82.2
}

## with-skill verifier files
### jobs-with-skill/2026-12-24__02-24-07/contract-clause-diff__86b96d82/verifier/output.txt
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.1, pluggy-1.7.0 -- /usr/local/bin/python3
rootdir: /root
configfile: ../dev/null
collecting ... collected 7 items

::test_shape PASSED                                                      [ 14%]
::test_clause_ids_and_types PASSED                                       [ 28%]
::test_risk_levels PASSED                                                [ 42%]
::test_counts_consistent PASSED                                          [ 57%]
::test_sorting_and_highest PASSED                                        [ 71%]
::test_summaries_short_and_unique PASSED                                 [ 85%]
::test_exact_structure PASSED                                            [100%]

==================================== PASSES ====================================
=========================== short test summary info ============================
PASSED ::test_shape
PASSED ::test_clause_ids_and_types
PASSED ::test_risk_levels
PASSED ::test_counts_consistent
PASSED ::test_sorting_and_highest
PASSED ::test_summaries_short_and_unique
PASSED ::test_exact_structure
============================== 7 passed in 0.02s ===============================
### jobs-with-skill/2026-12-24__02-24-07/contract-clause-diff__86b96d82/verifier/test-stdout.txt
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-8.4.1, pluggy-1.7.0 -- /usr/local/bin/python3
rootdir: /root
configfile: ../dev/null
collecting ... collected 7 items

::test_shape PASSED                                                      [ 14%]
::test_clause_ids_and_types PASSED                                       [ 28%]
::test_risk_levels PASSED                                                [ 42%]
::test_counts_consistent PASSED                                          [ 57%]
::test_sorting_and_highest PASSED                                        [ 71%]
::test_summaries_short_and_unique PASSED                                 [ 85%]
::test_exact_structure PASSED                                            [100%]

==================================== PASSES ====================================
=========================== short test summary info ============================
PASSED ::test_shape
PASSED ::test_clause_ids_and_types
PASSED ::test_risk_levels
PASSED ::test_counts_consistent
PASSED ::test_sorting_and_highest
PASSED ::test_summaries_short_and_unique
PASSED ::test_exact_structure
============================== 7 passed in 0.02s ===============================
### jobs-with-skill/2026-12-24__02-24-07/contract-clause-diff__86b96d82/verifier/reward.txt
1
