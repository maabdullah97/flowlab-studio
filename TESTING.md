# Release checks

## Automated suite

`npm test` uses Node's built-in test runner and does not require external packages. The engine tests validate calculations independently of the UI. Controller smoke tests simulate DOM and Canvas calls; they do **not** verify actual rendering or browser behaviour.

## Manual acceptance checklist (not yet completed)

- [ ] Open `index.html` in Edge and Chrome. Confirm the dashboard loads without console errors.
- [ ] Try each preset and change each input; run the simulation and check output updates.
- [ ] Play, pause, restart, scrub time and switch playback scenario.
- [ ] Compare results; check CSV download and PDF print output.
- [ ] Run Capacity Lab at 85% and 12 workers; apply the chosen recommendation.
- [ ] Run Capacity Lab at 100% and 1 worker; verify the no-feasible-case message.
- [ ] Save a scenario, change inputs, then reopen the saved file. Check all inputs and outputs match.
- [ ] Open a malformed JSON scenario; verify an error is displayed without corrupting the current scenario.
- [ ] Check narrow and wide window sizes; check keyboard navigation and visible focus.
- [ ] Check that no personal or organisational data is embedded before public sharing.
