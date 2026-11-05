VERIFY: RESOLVED
P1-1 RESOLVED bids/participants.tsv columns participant_id, original_id, age, sex, handedness; 30 rows, sex 9 F / 21 M (matches census); config configs/zenodo_22314784.json (snapshot 911207ec88) participants_csv path participants.csv, id_regex sub-0*(\d+)$.
P1-2 RESOLVED bids/README has no "Candidate paper" line (grep candidate/orgasm: none); README line 58 known_gaps states the title-only census link doi:10.31219/osf.io/6y2ze is unrelated. Cosmetic: line 58 ends with a double period "..", and line 57 "no associated paper identified." duplicates it (P3, not blocking).
Gate: STATE gated_ok, snapshot 911207ec88; subjects 30, roundtrip 90/90 data_exact, MNE 90/90, events 139/139, validator 0 errors, privacy 0 findings, GATE_OK.
