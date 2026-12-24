# ISSR data dictionary

All paths are relative to the extracted dataset root.

## Lookup and provenance

- CASE_INDEX.csv identifies each case by scenario, scale and case_id. Scales use underscores (1_2 means 1/2). CQS and MQS may share case IDs. Methods are pipe-separated. The API accepts MQS and the original SQS code. Stored keys, returned metadata and paths retain SQS.
- geometry_id, material_id, height_id and group_id are categorical. M01–M07 identify materials. geometry_type and section_family identify section properties. B, H, t, tw, tf and member_length use mm. E and fy use MPa. bs and height_factor are dimensionless. Empty fields indicate unavailable values.
- RELEASE_MANIFEST.csv adds method to the case key. Each COMPUTED record links to response_path and a zero-based row_index in case_ids. scalar_count describes one history. source_sha256 and normalized_input_sha256 identify source and processing inputs.
- computed_responses contains NPZ arrays. raw_locator uses archive#member for CQS and MQS. load_raw returns original solver CSV bytes for these scenarios and extracted arrays for HS. Individual HS solver MAT files are outside this distribution.
- prototype/INDEX.csv links prototype_id to raw CSV or MAT files and aligned arrays. load_prototype returns aligned arrays by default and source bytes with raw=True.

## Reconstructed responses

|Scenario|Arrays per history|Coordinates|
|---|---|---|
|CQS|force_N (630,) in N|prototype_disp_mm, branch_index, level, point_in_branch and s preserve 30 branches of 21 points|
|MQS|force_N (151,) in N|abs_displacement_mm from 0.25 to 72 mm|
|HS|floor_displacement in m and restoring_force_matrix in N, each (5, 1005)|time in seconds, one channel per row. Both substructures are simulated numerically.|

engineering_evaluation/EXISTING_ERRORS.csv compares reconstructed responses with prototype responses. E_core is the maximum of E_g and E_c. within_5pct indicates E_core ≤ 0.05. CQS uses the full force history and L7–L10 forces, MQS uses the full force history and the 72 mm endpoint, and HS uses displacement and restoring force. Engineering evaluation uses the original CQS trajectory and a 2,000-point interpolation over the common MQS displacement interval. The prediction grids serve a separate purpose.

## Incremental expansion

Under incremental_expansion, scenario, scale and method identify each of 19 tasks. The replay opens precomputed responses in stages from N=30 to 100 in steps of five. ACQUISITION_SEQUENCE.csv gives one-based position and added_at_N. EVALUATION_CASES.csv and budget_splits.json identify evaluation cases and stage-specific training membership. PREDICTION_MANIFEST.csv records paths and hashes for prediction snapshots.

- CQS snapshots contain reconstructed predictions. MQS uses the Clean Rerun protocol SQS_CLEAN_REP_V1 with D151 and common evaluation cases across methods at each scale.
- HS uses paired records. N30–N95 provide latent_Z, and N100 also provides physical response arrays. load_prediction accepts evaluation cases at the requested stage.
- evaluation contains case-level NRMSE for CQS and MQS and channel-level NRMSE by response family for HS. N100_MODEL_PROVENANCE.csv describes model origins. Model weights and continuous grid generation code are outside this archive.

metadata contains COMPOSITION.csv, VERSION.json and QA.json. CHECKSUMS.csv covers every delivered file except itself.
