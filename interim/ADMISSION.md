# Sim Hours Admission Results (`interim/ADMISSION.md`)

> Run `project_scenario_check` and `project_scenario_check_status` in `agy` for each scenario below, then paste the admitted check results here before committing.

| Scenario ID | World | Check Status | Admitted | Notes |
|---|---|---|---|---|
| `warm-cache-switch-spike` | `software/copperline-routed-harness@1.0.0` | Pending | Pending | Plugin-caused (`cache-invalidation-dropped`) |
| `shared-quota-429-storm` | `software/copperline-routed-harness@1.0.0` | Pending | Pending | Provider/adapter-caused (`rate-limit-per-process`) |
| `policy-floor-bypass` | `software/copperline-routed-harness@1.0.0` | Pending | Pending | Policy/engine-caused (`gate-bypassed-by-mislabelled-source`) |
