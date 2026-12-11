# ASCEND 3.3 test checklist

## First-run onboarding

- [ ] A clean browser profile opens the six-step tutorial.
- [ ] The tutorial cannot continue from the interests step until at least one interest is selected.
- [ ] Main Focus must be one of the selected interests.
- [ ] Dashboard sections can be configured.
- [ ] Completing the tutorial saves onboarding completion.
- [ ] Refreshing after completion does not automatically reopen onboarding.
- [ ] Settings → Replay tutorial opens the tour without clearing preferences or progress.

## Personalization

- [ ] Multiple categories can be selected.
- [ ] Categories can be removed.
- [ ] Removing the current Main Focus automatically selects another selected category, or clears focus if none remain.
- [ ] Exactly one selected category is the Main Focus when any categories are selected.
- [ ] Changing Main Focus updates dashboard priority and the suggested routine.
- [ ] Secondary interests remain available.
- [ ] Dashboard section switches persist after refresh.

## Guides

- [ ] All guide cards open a matching detailed guide.
- [ ] Guide search filters the library.
- [ ] Guide step checkboxes update progress.
- [ ] Progress survives page navigation and refresh.
- [ ] Save/unsave works and is reflected in the saved list.
- [ ] Completing all steps adds a guide to the completed list.
- [ ] Related guides open correctly.
- [ ] The skin guide page contains full skincare guides and no photo uploader.

## Existing features and data

- [ ] Existing routine tasks, goals, products, outfits, notes and theme preferences remain intact after loading a V3.2 backup.
- [ ] Export creates a JSON backup containing V3.3 state.
- [ ] Import accepts a prior ASCEND JSON backup and restores both legacy and V3.3 defaults.
- [ ] Reset removes local state only after confirmation and restarts first-run onboarding.
- [ ] Reduced motion disables V3.3 decorative animation.

## Responsive and technical checks

- [ ] Desktop navigation and pages remain usable.
- [ ] Mobile navigation and category/guide grids fit narrow screens.
- [ ] Keyboard users can reach checkboxes, radio controls and buttons.
- [ ] No uncaught JavaScript errors appear in the console.
- [ ] No active photo upload, external AI endpoint or photo persistence exists.
