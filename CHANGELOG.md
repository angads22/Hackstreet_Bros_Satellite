# Changelog

What each version of the game holds, newest first. `SPEC.md` ("Versions and changelog") has the rules: every merge to `main` that changes what a player sees, or what a back-end function returns, adds a line under "Unreleased".

## Unreleased

### Added

- **A phone layout for Build.** Up to 760px wide the parts bins are one strip you swipe, and it stays on screen with the four bars and (Part 2) the three gauges, so you see what a tap did without scrolling. The part cards are two columns, and a first tap leads with what the part changes. This finishes the layout saved on `modes/v21-phone-wip`. (`css/phone.css`)
- **Room for a notch and a home bar,** no zoom on a double tap, buttons of at least 44px, and no [M] and [E] key hints on a phone. Held sideways, Build's preview no longer covers the part cards.
- **`tools/phone-preview.html`:** the game in a phone-sized frame on a computer, played by taps, with every screen measured.
- **An app mode for the iPhone app** (or `?app=1` in the address): with no server set, the online entries are left out instead of shown switched off, and the title screen links to `about.html` (credits, data sources, privacy).

A screen wider than 760px looks and works as before.

## 2.3 (November 16, 2026)

Version 2.3 is a hardening release for the team's host. Touring the game under the host's strict content policy found that the map and the portraits would break there; that is fixed, and so are the two buttons that did nothing in its sandboxed frame.

### Fixed

- **The game works under the host's strict policy.** Found by touring it under the policy the host sets (styles, images, fonts and fetch only from the site itself): the map markers were unreachable (their positions were inline styles) and portraits and the minimap picture would not draw (`data:` images). Inline styles now go through the CSSOM, portraits and the minimap are canvases, the textures are files in `css/img/`, and `handoff/browser-tests/v22-csp.js` keeps it that way. The live NASA and NOAA calls are still blocked there and answered with the snapshot.
- **RESET EVERYTHING and NEW COMEBACK work in the host's sandbox.** They used `window.confirm`, which a sandboxed frame answers "no" silently, so they did nothing there. The first press now asks ("SURE? ..."), the second does it.
- **Sound fixes:** a win no longer plays the fail sound (the debrief layout changed in 2.1); SKIP and the SOUNDS switch stop the lift-off roar.
- **Reload keeps your place for twenty minutes** (was three hours where the host has no tab storage), so a visit later opens the title screen.
- **A duel room lives ten minutes from its last activity,** not from its creation.

### Not in this version yet

- **Accessibility audit on every screen and a phone layout for Build** (a phone is still about three screens tall on Build) were started and not finished; the work is saved on branches.
- The host's Lighthouse score (63 on its play page) was measured: the game's own page scores 99 here with the host's rules, so the rest sits in the host's play page around it.
- A full two-browser duel on the host has not been tested; a duel between two guests ends if either reloads. A quick flight does not come back after a reload.
- Pushing the git tags (`v1.0` to `v2.3`) from a computer; cloud sessions cannot.

## 2.2 (November 16, 2026)

Version 2.2 is the polish and safety release for the submission: you can borrow from every Part 2 screen, Normal and Hard give a sensible player a fair chance (measured with a new simulator), a few screens read better on a laptop and a phone, and the opening scene can no longer get stuck for a guest with no storage. The slides and the words for the project form are updated for the current game. Everything players already have is kept.

### Added

- **Borrow from anywhere.** The CASH tile at the top of every Part 2 screen is a button: it opens a small BORROW panel (amount, fee, rate, credit score), and the screen you are on follows the new cash with your design kept. The flight waits while it is open.
- **Submission pack and slides.** `docs/submission/FORM.md` has the words for each field of the project form and `docs/submission/CHECKLIST.md` what a person must do before pressing submit; the slides in `deck/` are rebuilt for 2.2 (fresh screenshots, one point per slide, a judging criterion on each) with a claims table (`deck/claims.md`) and speaker briefs. `tests/sim.js` is a seeded simulator that measures win rates.

### Changed

- **Normal and Hard get more time.** A new comeback has 66 months on Normal and 72 on Hard (was 54 on both): measured with the new simulator (`tests/sim.js`, 10 seeds), a sensible player now wins Normal 60% of the time (20% before) and an expert 100%; on Hard an expert wins 40% and a sensible player none; a careless player never wins on any level. Easy is unchanged (a sensible player wins every time). A comeback already saved keeps its own deadline.
- **The header says the money once.** In Part 2 the cash and the debt show in the ledger strip only; the header keeps the month and fits one line.
- **Build's parts on the first screen.** On a laptop (1366x768) Part 2's ledger strip is one line above the design screens and the bench satellite is smaller, so the first part cards show without scrolling.
- **A quick flight's header says QUICK MODE,** not the sandbox's name.
- **Part 1's debrief says the step result once,** in the big line; the banner under it shows only when it adds something.
- **The "Third star: ..." line under TRY THIS is readable** (it had the paper's ink on a dark box).
- **All the bars in view on a laptop.** On a short wide screen the IF YOU CLICK box is shorter and drops its picture, so the DATA HOME and CARRIES bars sit above the bottom row and a fitted body's CARRIES chip shows again.

### Fixed

- **The opening scene no longer replays forever** when storage keeps nothing (a guest on the host). A debt-free loss with no name shows its own ending text instead of the out-of-cash one.

### Not in this version yet

- **Accessibility audit on every screen and a phone layout for Build** were started and not finished (a phone is still about three screens tall on Build). The host's Lighthouse score (63 on its play page) was not reproduced and is not fixed here.
- **The online features need the server.** The team's host runs it; run the game yourself (a file, localhost, a private network) and the leaderboard and duel are off while QUICK FLIGHT still plays. A full two-browser duel on the host has not been tested; a duel between two guests ends if either reloads.
- A quick flight does not come back after a reload (the Quick menu does).
- **Steps 3 to 6 of the real-world plan** (counting back from the launch slot, paying to expedite, test blocks, heritage).
- Pushing the git tags (`v1.0`, `v2.0`, `v2.1`, `v2.2`) from a computer; cloud sessions cannot.

## 2.1 (November 15, 2026)

Version 2.1 makes the game quicker to pick up and harder to lose your place in. A third mode, QUICK MODE, sits on the home page; Part 2 shows your cash, debt and months on every screen, scores your credit the way a real lender does and sorts the contracts by pay; Build shows what a click did and whether the design meets the contract; a reload brings you back to where you were. Ajay's story now opens with what he has lost. Everything players already have is kept (an in-place upgrade, tested against real saves), and the game follows the rules of the team's host (relative addresses, nothing loaded from other websites, a sandboxed frame with no tab storage).

### Added

- **Credit is a real credit score** (300 to 850, POOR to EXCEPTIONAL): worked out from payments, debt, history, new loans and mix; the band sets the interest and the loan limit; a 2.0 save keeps its credit.
- **Quick mode.** The home page has a third card, QUICK MODE · 1V1 DUEL, that opens a menu: QUICK FLIGHT (solo, works offline: one flight from a seeded job, a new one each time, never touching your stars, Part 1 or a comeback), 1V1 DUEL and LEADERBOARD (shown disabled with the reason when online is off). The debrief shows a QUICK SCORE, `getQuickScore(result)` = round(100 × science ÷ cost in $M, cost counted as at least 1), best kept in `gravitron-quick-v1`; the small LEADERBOARD and DUEL row on the home page is gone.
- Adding a part has a moment of its own on Build: a tile flies from the card to the satellite (and back on a removal), the satellite thumps, the bars that changed flash and show a chip like +45 KG, and fitting a body makes CARRIES jump. Quick, never in the way, still under reduced motion.
- Build (Easy and Normal): the satellite's stage carries the state: a red edge when there is too little power, a cross on a part that does not fit the body, broken waves when no data can reach the ground.
- Build (Part 2): three gauges under the satellite, DATA against the contract's points, COST against the cash, TIME against the months left. Red with a cross only when the flight cannot work, amber with a triangle when thin. Easy adds the numbers, Hard gets the contract's terms and the design's amounts with no verdict.
- **Contracts sorted by pay (Part 2).** The workshop lists contracts by net (the price less the cheapest cost to fly it); Easy marks the first BEST PAY, Normal sorts without a label, Hard keeps the order the offers came in. Back end: `getContractOrder()`.
- **Ledger strip (Part 2).** CASH, DEBT and MONTHS LEFT sit at the top of every Part 2 screen; a tile flashes for 0.6 s when an action moves it (never counts up). Part 1 shows none. Back end: `getLedger()`.
- **Interest tick.** The debt tile shows the interest the next month adds at today's rate (for example "+$0.15M INTEREST A MONTH"), real state only.
- **Deadline cue.** With a quarter of the months left or less, the months tile turns to the warning colour with a warning icon and DEADLINE NEAR (no sound, no animation).
- **Pace line on the mission's science bar.** A tick marks the contract's minimum; Easy and Normal also get a faint line at the expected finish (Hard only the tick). Back end: `getPaceLine()`.

### Changed

- **Ajay's story starts with a loss.** His girlfriend Mara leaves and both parents disown him; their letter after flight one is about the house and the deed.
- **Debrief leads with the verdict and the money.** One big line ("PAID IN PART: +$7.4M, debt $33M"; in Part 1 the step's verdict and the stars), then what limited the flight, then TRY THIS and the way on; the report, the ledgers and the rest fold under DETAILS (open after a win).
- **A shorter workshop.** The loans and credit tiles and the contract cards are tighter, so the first FLY THIS is on screen at 1366x768 (1.5 screens tall instead of 1.86).
- **A launch you can feel.** The lift-off sound is rebuilt: an ignition thump, a roaring, crackling engine, a sub-bass you feel and a rising whine as the rocket climbs, much louder than any other sound (the music steps back). Off with the SOUNDS switch.
- **A satellite the right size.** On the mission screen and in the launch finale your satellite is small next to the Earth, as it would be.
- Build: one count beside the satellite ("4 of 6 needed", only the bins a design must fill) instead of "Needed" on every empty bin.
- Build: the problem list puts every NO GO first and big (a cross, the name, an action word on Easy and Normal), then the warnings; no problems says "No problems".
- Build (Part 2): a bin shows its first six parts and SHOW LATER PARTS opens the rest; parts that have been replaced are gone, not greyed. Part 1 keeps all its cards.
- Build: a line beside the next button says how many NO GO are left ("2 NO GO to fix"); the button still works.

### Fixed

- **Reloading keeps your place.** F5 no longer sends you back to the title: the map, Build, Rocket Yard, Readiness, the workshop or the Quick menu come back with the same design. A flight in the air returns to Readiness (its launch cost comes back once); a debrief returns to the map or the workshop. A new tab, or HOME, opens on the title.
- **Music no longer drops out.** If the browser suspended or interrupted the audio (a hidden tab, a phone call, power saving), the music stayed silent until you toggled it. It now resumes by itself, at the next click or key at the latest, and recovers from a failed schedule or a stuck launch ducking.
- **Ready for the team's host.** Reload keeps your place there too (the host's frame has no tab storage, so the place is kept with the saves and forgotten after three hours); the online screens say what the host means (link expired, multiplayer off, server down). A browser check serves the game from a token path inside a sandboxed frame.

### Not in this version yet

- **Borrowing from every screen** (the CASH tile opening a borrow panel) is specified and being built; in 2.1 you borrow in the workshop.
- **The online features need the server.** The team's host runs it; when you run the game yourself (a file, localhost, a private address) the leaderboard and the duel are off and QUICK FLIGHT still plays. A full two-browser duel on the host has not been tested yet, and a duel between two guests ends if either reloads.
- **A phone layout for Build** (it is about three screens tall on a phone) and the host's Lighthouse score (63 on its play page) are being worked on.
- **Steps 3 to 6 of the real-world plan** (counting back from the launch slot, paying to expedite, test blocks, heritage). Lead time is shown, not yet a rule.
- **Balance was not re-measured** with loans, the credit score, launch failures and the engineers' fees together (a simulator is being written).
- A quick flight does not come back after a reload (the Quick menu does).
- Pushing the git tags (`v1.0`, `v2.0`, `v2.1`) from a computer; cloud sessions cannot.

## 2.0 (November 15, 2026)

Version 2 turns the game into something you can play against other people, makes Normal and Hard cost real money to learn about, brings in what the two satellite engineers asked for, and adds music. The home page now opens as the home layout at once (desktop performance 94 to 99, from about 60). Everything players already have is kept: stars, Part 1 steps and a comeback in progress (an in-place upgrade, tested against real saves).

### Added

- **Music and sound effects.** A chill, slow ambient bed (a warm tape-worn one in 1958, a clean modern one in Part 2) and short effects for button presses, adding and removing a part, the launch countdown, lift-off and orbit, each star, the PAID stamp, a win or a loss, and events. All synthesised in the browser by `js/audio.js` (no recording or sample, nothing to license). MUSIC and SOUNDS switches in the footer, kept between visits; silent until the first click; pauses when the tab is hidden.
- **STORY SO FAR, a journal.** A JOURNAL button on the base map, in the Part 2 workshop and on a home card (once something in that part is unlocked) opens a short list of what you have learned: Part 1's 1957 setup, the notebook's three rules as the steps are reached, the discovery, Voss and the box; Part 2's lenders, Mum's house, Iron Eclipse, the offer and what you answered (SELL or REFUSE), and Austin's last page. Each entry has a face and one or two short lines; what you have not found yet is a dim "???". Part 2 adds the debt and the months left from the back end, and what to do next in a few words. BACK or Esc return to where you were. It only reads (nothing is saved by opening it), and a comeback saved by 0.9 shows what it has already passed without replaying a scene.
- Part 2 (the comeback): a rocket can fail at launch. Every rocket has a failure chance (the 1950s rockets most, a modern Falcon 9 hardly ever); the dice are seeded, so the same run, design and flight always end the same way. A failed launch ends the flight at once: no data, the launch money gone, the contract still open, and a debrief that says "The rocket failed at launch". Part 1 stays safe. Each rocket card and the readiness review show a RISK LOW, MEDIUM or HIGH tag (the back end's `getLaunchRisk`), in the good, warn and bad colours.
- Part 2: more in the way. Five new short mission events (solar, weather, wildfire, sea ice), and small complications between flights in the workshop (a client drops a contract, a price moves, a month is lost), one colour-tagged line each, drawn from the run's seed. Old saves keep everything and get an empty list of complications.
- **Paying engineers (Part 2).** On Normal a part's science and dossier, on Hard everything about a part, show "?" until you ASK THE ENGINEERS for a small fee (once per run); the debrief ledger gets an ENGINEERS line. Easy and Part 1 are unchanged.
- **Global leaderboard.** The best Part 2 runs, top 20, your own rank, a SUBMIT SCORE button on the ending; scores are self-reported (`getRunScore`).
- **Quick 1v1 duel.** Create a room, share the four-letter code, both fly one flight with the same job and cash; the higher science wins, ties go to the lower cost. It never touches your saves.
- **Online is off when you host it yourself.** The leaderboard and duel buttons are disabled, with the reason, when the game is opened from a file, localhost, a private address or with `?offline=1`, or when no server is set; nothing is sent. The optional server is in `server/`.
- **The long pole.** The Build bars and the readiness review name the slowest part ("Longest part: synthetic aperture radar, 18 months. Without it: 12 months."), from the new `getSchedule(design)`; no timing changes.
- **Lead time for every part.** Each of the 41 parts has `lead_months` (about how long it takes to arrive, rounded from the engineers' quote; sources in `SOURCES.md` are not yet opened) and the part preview shows "Lead time: ~N months to arrive". It changes no rule.

### Changed

- **Fewer words.** Events are a short title, one line and one-to-three-word choices; the debrief, hints, briefings, launch checks and client reasons say the same in about half the words.
- **Clearer Build.** A part that adds nothing to the job gets a WHY box (what the job wants against what the part is); Part 2 shows PROFIT (green or red) on Build and first on the debrief; selecting a part shows one line of what it does with its animation; a body leads with what it CARRIES and says what it WEIGHS.
- **Higher levels give less help before a problem.** Normal drops the hover preview's "Fixes" and "Causes" lines and the FIX links; Hard also drops the science forecast and the pay forecast (the contract's terms stay) and shows event risks as bands. Facts, blockers and the debrief's TRY THIS stay on every level. The Part 2 picker says what each level removes.
- **No more walking from the second flight.** In Part 2 the walk across the base map is instant once a flight is done (the first one keeps it). From `docs/ui-review.md`, problem 9.
- **Faster to open.** Desktop Lighthouse performance went from 64 to 75 (about 60 on the hosted game) to 94 to 99: the home page no longer jumps when the scripts run, the fonts are in the game instead of fetched from Google (the pixel type now works offline), and the scripts load without blocking. Same look.

### Not in this version yet

- **The online features need a server.** `server/` is written and tested but not hosted: until someone hosts it and sets `ONLINE.endpoint` in `data/online.js`, the leaderboard and duel buttons show ONLINE OFF.
- **The rest of the UI review** (`docs/ui-review.md`): the ledger strip, the verdict gauges, the satellite's warning states, a reordered debrief and a phone layout for Build. The part-adding animation is built but not merged.
- **Steps 3 to 6 of the real-world plan** (counting back from the launch slot, paying to expedite, test blocks, heritage). Lead time is shown, not yet a rule.
- **Balance was not re-measured** with loans, launch failures and the engineers' fees together.
- Pushing the git tags (`v1.0`, `v2.0`) from a computer; cloud sessions cannot.

## 1.0 (November 15, 2026)

The submission build. Two game modes with a dramatic story, a choice and seven endings; runs short enough to replay; every screen animated; an animated explainer for each of the 41 parts; a rustic 1958 look for Part 1 against a modern Part 2; a longer launch. Players who already have progress keep all of it.

### Added

- **A dramatic story.** Part 1 opens in October 1957: a workshop listens to Sputnik beep over the radio and there is one launch window. Austin's notebook gives the rules (power, data, orbit), the third step's launch is the discovery (the counter went silent because the radiation was too strong), and the epilogue closes the box that Ajay opens. In Part 2 Ajay's motives are revealed as the run goes on: the lenders and the workshop, his mum's house, Iron Eclipse, and Austin's last notebook page.
- **A choice and seven endings.** After the second flight, Iron Eclipse offers to clear the debt for the workshop, the patents and Austin's notebook: SELL or REFUSE. The seven endings (THE BOX, HIS NAME RESTORED, BACK IN BUSINESS, BY A HAIR, SOLD OUT, THE KEYS ARE TAKEN, NOTHING LEFT TO LAUNCH) are counted on the home page and on each ending screen ("ENDINGS n / 7"), and each offers PLAY AGAIN at once.
- **Short, replayable runs.** A sensible player wins in about 2 flights on Easy, 3 on Normal and 4 on Hard. Every new comeback has its own seed, so the contracts, clients and reasons differ each run.
- **Existing players keep their saves.** A comeback saved by 0.9 is upgraded in place (cash, debt, months, contracts and flights unchanged); the stars and the Part 1 steps are untouched; a save from a newer game or a corrupt one is ignored and never deleted. Tested against real saves written by 0.9. The page's scripts and styles carry the version, so a returning player's browser never mixes old and new files.
- **A rustic look for Part 1.** Typewriter and stencil type, kraft, rust and olive colours, paper-tape panels, stamp tags and grain, with a faded warm palette on the 3D art. Part 2 stays clean and modern.
- **Animated text.** Story lines type in word by word (with a typewriter cursor in Part 1); screens enter in a stagger; stars land one by one and a PAID or PASSED stamp slams in; changed numbers flash and bars grow. All of it is off under reduced motion, the text is always in the page, and nothing replays on a click.
- **An animated explainer for every part.** Hover, focus or tap any of the 41 parts on Build: a short looping drawing of what it does, a hook line, what it does for your mission, and its catch.
- **A longer launch that ends in orbit.** About fifteen seconds: a 5-to-0 countdown with a status line, ignition, a climb with the camera following and a spent stage falling away, then your own satellite (the one you built) is deployed and flies its orbit round the Earth, with IN ORBIT and the orbit's name. The small Earth on the mission screen keeps the same satellite orbiting for the whole flight, faster in fast-forward and still when paused. SKIP stays on screen and any key skips it.
- **The debrief is a result moment.** A win (3 stars, a Part 1 step passed, a contract PAID) lands its stars one by one, shows the discovery open, and points to what is next; under 3 stars it says what the next star needs; REDESIGN opens the screen where the fix belongs.

### Changed

- **RESET EVERYTHING** (was RESET PROGRESS) clears the stars, Part 1 and a comeback in progress, and says so first.
- **Advice you can follow.** TRY THIS only suggests parts, rockets and orbits the design can use. The scintillation counter's card shows the science it will really deliver. The debrief and chronicle read cleanly ("Goal met, then lost after 34 months", "under 1%", capitals kept on names).
- **The readiness review** says READY or HOLD, and a flight that ends the run says "That was the last flight: see how it ends." Icons share one spacing rule and the Rocket Yard has its own icon (Codex's polish pass).
- The docs say SI, not AI (the submission form's field is Use of Super Intelligence).

### Fixed

- A flight lost early gave its launch money back more than once while it was being recorded.

### Not in this version yet

- The laptop and desktop layout pass (Build, the Readiness review, the map, the Mission and Debrief screens laid out for 1366x768) is built and saved but not merged: it arrives after 4 pm.
- **Launch failures** are planned and not built.
- **Suppliers, countries and travel costs** are a proposal in `SPEC.md`, not agreed.
- **Loans, credit and a name (back end).** Ajay can `borrow()` more cash: the loan and a 5% fee go on the debt and credit drops. Credit also falls for each month behind and each lost satellite, rises with stars and real payments, and sets the interest: the lower the credit, the dearer the debt. At credit 30 the lenders seize everything and the comeback is lost. Paying the debt to 0 no longer wins by itself: Ajay also needs a name (reputation from stars: 12, 20 or 28 on Easy, Normal and Hard). Two new endings, "The lenders take everything" and "Debt-free, but nobody knows the name". The workshop screen has no BORROW button or credit meter yet. All numbers are game values in `data/campaign.js`; tests in `tests/comeback.js` (16).
- **Readable numbers.** Digits are drawn in VT323, a pixel terminal font with clear digits (kept in `css/fonts/`, SIL Open Font License, so it works offline), scaled to match the pixel headings, while letters keep Pixelify Sans. A 5 no longer reads as an S in "NO GO. 5 TO FIX" or "$5M".
- Icons use one spacing rule, part-card separators stay with their values, and the Rocket Yard has its own rocket icon. Instrument-card science says "up to" to distinguish its potential from the flight forecast.
- Readiness says READY or HOLD instead of showing a countdown that never moves. The debrief explains the science requirement for a third star; full stars get a success banner and an expanded real-mission comparison.

## 0.9 beta (November 15, 2026)

Two game modes and the whole game in low-poly 3D. Part 1 is Austin's guided 1958 walkthrough; Part 2 is Ajay's comeback, a race to pay back a debt by flying satellites for paying customers. The home page is a console-style title screen, every screen is drawn in faceted low poly, and the bugs a full playtest sweep confirmed are fixed.

### Added

- **A console-style home page.** The low-poly Earth and a satellite fill the first screen behind a drawn GRAVITRON logo; the two modes are a two-item menu, each showing its state (Part 1's step stars, Part 2's CONTINUE). Without the 3D art it falls back to a pixel sky.
- **Part 1, Austin's first satellite (1958).** Three short steps with story beats, stars and an epilogue that leads into Part 2. Tiny power and data values now read in watts and kB a day.
- **Part 2, Ajay's comeback.** Austin's grandson owes the lenders for a company that never flew. Pick Easy, Normal or Hard (the three tiers set the cash, the debt and the deadline), then run the workshop: a debt meter, the cash, and the months left counting down; three contracts on a job board, each from a client with a reason, a price, a 3-star bonus, a minimum of data and sometimes an orbit; PAY BACK in a few safe amounts, or PAY ALL once the cash covers the debt. FLY THIS opens the usual screens with the topic (and the orbit, when the client names one) set by the contract; Build shows what the contract pays and what the flight costs with the cheapest rocket; the Readiness review warns in large type when a flight would land after the deadline. The debrief tells the money story so it adds up (cash before, launch, what the client paid and why, the bonus, event costs, cash now; debt before, interest, debt now) with a PAID stamp and the months left. A win (debt paid) or a loss (out of time, out of cash) ends on a short chronicle with TRY AGAIN. Ajay's story is rewritten for it. `js/ui-comeback.js`; `newComeback`, `getComeback`, `newComebackDesign`, `payDebt`, `getComebackEnding`.
- **The rest of the low-poly art is in the game.** The satellite on the Build bench is a 3D model of the parts on board (it turns slowly, a part you add flies in and a part you remove slides out, and a design with no body sits on an assembly cradle); the speakers are faceted busts; the Readiness review shows your rocket on the pad, and LAUNCH shows its lift-off for a moment (a click or a key skips it); the mission screen shows Earth with your orbit; the base map and the minimap are a low-poly space centre. With reduced motion nothing moves and there is no lift-off; if the 3D art cannot load, the pixel art is used.
- **Eleven new events,** so every topic has its own stories, and some are chances rather than dangers.
- **Every satellite needs a body and an attitude part** (the switch-over, `NEW_CATEGORIES_REQUIRED`, is on).

### Changed

- **Only two modes on the home page.** The era grid, the three levels as a separate choice, the 1957 campaign and its lab leave the page (their code stays). The three levels live on as Part 2's Easy, Normal and Hard.
- **Build:** the IF YOU CLICK preview shows its Fixes and Causes lines and can be scrolled; on a phone the parts sit right under the bins, a bin tap brings them into view and the first tap says TAP AGAIN TO ADD; Build opens on the first empty bin and FIX opens the bin it names.
- **Readiness review:** the science forecast against the target is shown before LAUNCH, and LAUNCH comes before the warnings when nothing blocks.
- **Advice you can follow:** TRY THIS only suggests parts, rockets and orbits the design can actually use (its era, its body's room, rockets that reach the orbit, the contract's orbit).
- **Events** show what each choice costs, and no choice is styled as the answer.
- **Fewer words:** the base map says its instruction once; the bins say "1 / 1 slot".
- **A better opening:** Explorer-sized mercury batteries last about 50 days, as Explorer 1's did.

### Fixed

- A battery-only satellite now flies until its battery is spent instead of ending at the first event.
- A flight lost to a reload or a closed tab gives its launch money back.
- A save code is checked field by field before it is accepted.
- The mission log and the debrief agree with the verdict; the pause button's name follows RESUME; fast-forward looks pressed when on; the limiting-factor icon fits the cause.
- The battery-only POWER bar is amber with how long the battery lasts; small values no longer read 0; the MASS bar says why there is no limit.

### Not in this version yet

- **Launch failures** are planned and not built.
- **Suppliers, countries and travel costs** are a proposal in `SPEC.md`, not agreed.
- The calibration event's 80% science is a game value still to agree with the Simulation owner.

## 0.8 beta (November 15, 2026)

The home page opens on low-poly art: a faceted Earth with a satellite above it, drawn by the game's own small renderer. The home page and the design screens use fewer words and more flat icons, and the Readiness review assembles the satellite part by part.

### Added

- **A low-poly home page.** The title screen opens on a faceted low-poly Earth with a satellite above it, drawn by the game's own small renderer (`js/lowpoly.js`, `js/lp-earth.js`). If the art cannot load or draw, the page works without it.
- **More screen icons and an assembly preview.** Place headers, the map legend, minimap, part statistics and debrief use the shared flat icons. The Readiness satellite assembles part by part; reduced-motion settings show it immediately.
- **Flat icons beside the words.** The parts bins, the four resource bars (mass, power, budget, data) and the problem lists now carry a simple one-colour icon; a blocker shows a cross, a warning a triangle. The words stay next to every icon.

### Changed

- **A simpler home page.** Locked eras are one short card that says LOCKED, locked levels say LOCKED instead of repeating "Earn 2 stars on..." (the rule is the one hint at the top and each card's spoken name), the stars line, the subtitle and the "Choose an era and a level" heading are gone, the campaign buttons show only the treasury, and Reset progress is a quiet link. The visible words on the title fell from 167 to 97.

### Not in this version yet

- **The rest of the low-poly art** (part models, rockets, people, base map, and the satellite on the Build bench) is built but not in the game yet.
- **Launch failures** are planned and not built.
- **Suppliers, countries and travel costs** are a proposal in `SPEC.md`, not agreed.
- The calibration event's 80% science is a game value still to agree with the Simulation owner.

## 0.7 beta (November 15, 2026)

The game is GRAVITRON now: Austin's tutorial and Ajay's chapters tell one story across the levels, and the Build bench draws the satellite from the parts on board. Science points became a second currency, spent in the lab on research and upgrades, and the archive keeps old data paying. The ionosphere arrives as a topic from Canada's Alouette 1 data, each mission type now has a data cap with rewards for new data only, and the design screens use far fewer words.

### Added

- **The Gravitron story.** The game is now GRAVITRON: The Gravitronical Odyssey. The first level is the tutorial, told by Austin Albert (a NASA engineer in the first satellite programme); every later level is told by his grandson Ajay, who runs a small aerospace business on loans and a conditional contract and wants to restore his grandfather's name. Each chapter opens with a few short beats, one at a time (NEXT or SKIP), then one short spoken line on each screen from your team, your partner, the customer or Austin's notebook, and a closing line that depends on the result. The map, briefing, orbit, build, launch, mission and debrief screens all use it. A new event, "Instrument calibration problem" (pause and recalibrate: one month; continue: 80% science), gets a notebook reply in Ajay's chapter. The 80% is a GAME VALUE to agree with the Simulation owner.
- **A drawing for each part on the satellite.** The Build bench draws the satellite from what is on board (body, instruments, solar panels, antennas, thrusters, attitude control) and shows the part you just added dropping in, with its name. The Readiness review shows the same satellite, small.
- **The lab: research adds, upgrades replace.** Science returned is now a currency (`science_pts`). Research costs money *and* science. Six real successor parts can be bought as upgrades, each replacing its predecessor for the rest of the campaign: Explorer 4's scintillation counter (shrugs off the swamped-counter event), OSO 1's X-ray spectrometer, radiation-hard n-on-p solar cells (after Starfish Prime, 1962), Nimbus 1's camera system, PCM digital telemetry and Alouette 2's sounder. `getLab()`, `buyUpgrade(id)`.
- **The archive.** Each campaign year, 10% of all the science banked comes back as science points: old data keeps paying.
- **A Canadian topic: the ionosphere from above,** driven by the CSA's 699,369 digitised Alouette 1 soundings. A low orbit reaches only the stations that heard 42% of them; Alouette flew polar to reach Resolute Bay and College, Alaska. New research "Topside sounding (Alouette)", 1962.
- **The lab screen.** Reached from the Campaign hub, with two tabs. Research (adds): the tree, where each box now costs money and science points ("$2M · 5 science") and says how much science is missing. Upgrades (replace): each upgrade is drawn as the part you have next to its real successor (Explorer 1's Geiger counter to Explorer 4's scintillation counter, and five more), with what gets better and worse in green and red, and a Buy button. The old part then reads "replaced" in the lab and "Replaced by ..." on the Build screen.
- **Science on screen.** The hub and the lab show the science balance next to the treasury, the hub shows the archive's "+N science a year", and the debrief shows the science points a flight earned.
- **The ionosphere topic on screen.** Alouette 1 (1962): the orbit cards show the share of its soundings in view, each month of the mission shows how many soundings Alouette heard, and the debrief compares the flight with the real record and ground stations.

### Changed

- **The core loop: each mission type has a data cap, and rewards are for new data only.** A flight that brings back nothing new earns no money and no science points, and the debrief says to try another type. The hub's topics carry `data_collected`, `data_cap` and `complete`; `previewPayout` and the debrief carry `new_data`.
- **Far fewer words on the design screens** (the team lead's "too many words"). Visible words fell about 40% overall: the briefing 73%, the rocket yard 57%, the debrief 52%, Build 46%. Cards now show a name and the numbers; what a job, an era or a part is about waits behind "About this job" or in the hover preview; each check shows a short label ("TOO HEAVY") with the full sentence behind "Why"; the debrief folds the four segments and the real missions into one line each; the map's controls are key caps; the one-line hint shows only the first time a screen is visited, and the "?" button brings it back.
- **Polar orbits before 1995 need no disposal fuel,** as in history (Alouette 1 and Nimbus 1 reached them on a Thor-Agena); the debris rule dates from 1995.
- **Less hand-holding.** On Trade Space and Point Design, research shows a hint instead of the exact lesson to earn.
- **Saves:** campaign save version 3; older campaign saves start over.

### Not in this version yet

- Structure and attitude are still optional (`NEW_CATEGORIES_REQUIRED` is off in `js/game.js`).
- **Launch failures** are planned and not built.
- **Low-poly 3D art.** The engine and the models (satellite parts, rockets, Earth, people, base map) are built but not in the game yet.
- **Suppliers, countries and travel costs** are a proposal in `SPEC.md`, not agreed.
- The calibration event's 80% science is a game value still to agree with the Simulation owner.

## 0.6 beta (November 14, 2026)

The campaign can be played from the title screen, and a standalone mission can be set in any of four eras. The satellite now has a body and a way of pointing, and the debrief names the discipline that limited the mission. The Gravitron story, part-by-part satellite art and launch failures are not built yet.

### Added

- **Live open data.** When the internet is there, the game calls NOAA's sunspot record, NASA EONET and Canada's CWFIS fire hotspots (`js/live-data.js`), and the debrief adds a "right now" line (`real_world.now`). `getLiveData()` gives the LIVE DATA / SNAPSHOT status for a badge. Offline, everything plays from the snapshot as before. The built-in sunspot table now runs 1957-2025, so the 1999 and 2026 eras fly under the real Sun.
- **LIVE DATA / SNAPSHOT badge.** The header says which data the game is using: LIVE DATA when all the live calls worked, PARTLY LIVE when some did, SNAPSHOT when none did (hover for the sources and when they were fetched). When live data arrives, the debrief adds a "RIGHT NOW" line under the comparison with the real Earth.
- **Time as a resource.** Every part has a build time, and a satellite's development time (the longest part plus integration) comes back from `getTotals` as `dev_months`. In a campaign, long builds cost years on the calendar, and a satellite that could not be ready before the programme ends is blocked.
- **Structure and attitude control** as part categories: an Explorer-style cylinder, a TIROS-style drum and a modern smallsat bus; spin stabilisation and reaction wheels. A spinning satellite smears cameras, thermal imagers and radar (60% of their science), so the debrief can now say "Attitude control limited this mission". A new 1964 research node, three-axis control (Nimbus 1), unlocks reaction wheels.
- **`getCategories()`** returns the Build screen's part bins in order, with display names and which are required.
- **Debrief:** `limiting_name` (the NASA Mission Design Lab discipline) and `segments` (one line each for the launch, space, ground and user segments).
- **Tier names** from JPL's Concept Maturity Levels: Initial Feasibility, Trade Space, Point Design.
- **Eras for standalone play** (back end; the screen is the era grid on tier select, below): 1958 International Geophysical Year, 1964 Nimbus, 1999 Earth Observing System, 2026 New Space. A mission set in an era offers only the parts, rockets and topics that existed by then; two stars in an era opens the next. `getEras()`, `setEra(design, eraId)`, `getAvailability(design)`; `recordResult` returns `era_unlocked`. The solar topic uses the real sunspot count for the era's year.
- **Satellite bodies** with a payload limit and slots per part type: Explorer-style cylinder, TIROS-style drum, Nimbus-class bus, modern smallsat bus, 12U CubeSat frame. Readiness checks for too heavy, too many parts of a kind, and more than one body. `getTotals` returns `body`.
- **`getResearchTree()`**: nodes and edges for a research-tree screen.
- **Build screen.** Seven parts bins, in the back end's order: the satellite's body (structure) and how it points (attitude) join the five that were there. With a body fitted, each bin shows how many of its slots are used ("2 / 3 slots"), and a body card shows the payload carried against what the body can hold. The two new bins stay optional until the switch-over.
- **Tier select: eras.** A grid with the four eras across (1958, 1964, 1999, 2026) and the three levels down. The first era is open; two stars in an era opens the next. A mission is set in its era: topics, parts and rockets that did not exist yet are greyed out with when they arrive ("Arrives in 1964"), the header shows the year, and the debrief announces a newly opened era.
- **Campaign.** The campaign can now be played. The title screen starts or continues one; the Campaign hub shows the year, the treasury, how much is known about each topic and what its next mission would pay, the lessons shown in flight, the missions flown, and save codes to export and import. In a campaign the Briefing lists only open topics with their payout, Build and Launch vehicle show the expected payout against the cost, locked parts say which research they need, and the debrief shows the payout, the knowledge gained, new lessons and the way back to the hub.
- **Research tree.** The hub draws the research tree: boxes in columns by depth joined by their prerequisites, filled when owned and bright when they can be bought. Picking a box shows what it unlocks and what it still needs, with a Buy button. The drawing is a separate, reusable piece (`js/ui-tree.js`) that only needs nodes and edges.

### Changed

- **Wording.** The Mission screen and the orbit cards say "fire detections", not "fires": a satellite detection is one hot pixel on one pass, not one fire.
- **Debrief.** The heading names the NASA Mission Design Lab discipline that limited the mission ("Communications limited this mission"), and four short lines sum up the launch, space, ground and user segments.
- **Readiness review.** Shows how many months the satellite takes to build.

### Fixed

- **Base map.** The GO TO button now follows the gold route in both directions, so it never points past a NO GO that is fixed at an earlier place.
- **Base map.** Holding an arrow key no longer scrolls the page at a dead end or carries the arrow one road too far.
- **Phones held sideways.** The header no longer sticks to the top and covers the map.
- **Build.** Part prices no longer spill out of their cards when the web fonts fail to load.
- **Orbit.** The NASA line now reads "In view: 92% of the world's fire detections", so it no longer seems to contradict the "partial view" badge, which is about how often the orbit looks.

### Not in this version yet

- Structure and attitude are still optional. The Build screen now has their two bins, but turning on `NEW_CATEGORIES_REQUIRED` in `js/game.js` makes the tests that load the game without the option fail (their sample satellites have no body), so the switch waits for `tests/load.js` to set the flag from its option.
- **Story, art and risk.** The Gravitron story, a drawing for each part on the satellite, fewer words per screen and launch failures are planned and not built.

## 0.5 beta (November 14, 2026)

The first playable build. One mission plays from start to finish in a browser: pick a topic, pick an orbit, build the satellite, pick a rocket, pass the readiness review, fly, and read the debrief. The campaign is built in the back end but has no screens yet, so it cannot be played.

### Added

**Playing a mission**

- **Tier select.** Three tiers (Initial Feasibility, Trade Space, Point Design). Two stars on one unlocks the next, and progress is saved in the browser.
- **Base map.** A pixel map of a space centre is the way between screens. Walk with the arrow keys or WASD and press E to go in, or click a place. A gold route and an objective line point to the next place with work left, and a minimap sits in the header inside each place.
- **Briefing, Orbit, Build, Launch vehicle and Readiness review.**
  - Orbit cards show how well each orbit sees the target, with the share of real fires in view for wildfire.
  - Build has parts bins, a satellite drawing that fills in as systems are added, four resource bars, a live problem list, a science preview, and a preview of what a part would change before you click it.
  - The Readiness review lists every NO GO and warning with a link to the screen that fixes it.
- **Mission.** Runs month by month with pause and fast-forward. Each month shows the real Earth that month (NASA FIRMS fires or NSIDC sea ice). Events stop the clock, and each choice shows its odds.
- **Debrief.** A five-part score and stars, the one thing that limited the mission, one change to try, the comparison with NASA's real data, and the closest real mission to your design. Redesign returns to Build with the same design.
- **Hints.** A short tutorial line and a tip on each screen, following the tier's hint setting.
- **Look.** A 1960s space-race colour scheme and pixel art. Works from phone to desktop, with keyboard and touch.

**Under the screens**

- **Rules.** Eight real formulas (rocket equation, orbital period, solar power, eclipse, battery size, image resolution, data budget, margins) and the readiness checks.
- **Simulation.** The same design always flies the same mission. Scoring is out of 100 with a science target needed for three stars.
- **Content.** 27 parts, 7 rockets, 3 orbits, 5 topics, 10 events and 13 real missions to compare against.
- **Real data.** NASA FIRMS active fires (2025) and the NSIDC Sea Ice Index drive the wildfire and sea-ice missions month by month. SILSO sunspot numbers drive the solar topic.
- **Campaign back end.** Treasury, knowledge per topic, a research tree and save codes exist as functions and pass their tests.
- **Tests.** Formula, simulation, campaign, balance, function-contract and speed tests, plus a red-team sweep, all run with Node.

### Not in this version yet

- **Campaign screens.** No hub, no research screen and no campaign versions of the Briefing and Debrief, so the campaign cannot be played from the browser.
- **Eras.** A single mission offers every part, rocket and topic at once, so 1957 hardware sits beside modern hardware.
- **Hint text.** The hints are a first draft for Story to rewrite.
- **Save codes on screen.** Export and import exist in the back end only.
- **Sources.** The two web fonts are not yet listed in `SOURCES.md`, and most numbers there are not yet marked as checked.
- **Submission pieces.** The demo and the project page.
