# Classic Fence Designer

A copy of the older "Fence Designer Pro" build (the one that was served from
GitLab Pages), kept here so it can be hosted and changed from this repo.
It talks to the same SecureSuite backend as the main tool.

Added on top of the GitLab build:

- 8b. Component Cost Breakdown: every unit cost (panel kits, plinths,
  concrete, screws, gates, removal, delivery, labour per metre, plinth
  install, gate install) is an editable box. The change applies to this job
  only, is saved with the job (`job.costOverrides`), and flows into the
  margin and the saved quote costs. The shared price table is not changed.
  A changed cost shows the standard figure with a reset link, and there is a
  "Reset all costs to standard" button.
- Your own material and labour items can be added, edited and removed from
  the same table (they are the same custom line items as the Quote section).
