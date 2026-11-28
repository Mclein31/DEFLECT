---
type: draft
title: "DRAFT - Chapter 2.4 Synthesis and 2.6 Research Gap"
tags: [thesis, chapter-2, draft]
status: draft
last_updated: 2026-11-28
---

# DRAFT: Synthesis and Research Gap

> **DRAFT for team and adviser review. Not final text.** Built from [[Research_Gaps]] and [[Gap_Analysis_and_Positioning]]. Check each citation's status in [[RRL_Matrix]]. "Our search" must be re-run in Google Scholar, IEEE Xplore, ACM DL, Scopus and Philippine E-Journals / HERDIN before submission. The scope depends on ADR-003 to ADR-006, which are still Proposed.

## 2.4 Synthesis

Record linkage has an established base: probabilistic matching (Fellegi & Sunter, 1969), string comparators (Winkler, 1990), blocking (Papadakis et al., 2020) and learned matchers (Mudgal et al., 2018; Li et al., 2020). Fake-account research adds the idea of judging groups of accounts: Xiao et al. (2015) classify clusters of accounts at LinkedIn. Other work relies on social graphs (Cao et al., 2012), which a delivery platform lacks, and Yang et al. (2011) found that fake accounts do not necessarily form tight communities.

In delivery and e-commerce, reported systems combine behavioural features with links between accounts (Mathew et al., 2021; Wen et al., 2023; Li et al., 2025; Fathony et al., 2023). For COD return-to-origin, Y et al. (2026) report a graph and sequence model, and Jangra et al. (2023) report gains from social-profile enrichment, which raises privacy concerns. For modelling, Tang et al. (2023) found that tree ensembles with graph-derived features can outperform specialised graph neural networks. On fairness, Shahbazi et al. (2023) show that groups with similar names can face more false positives.

Existing platforms provide parts of a solution, such as entity resolution libraries, fraud guides and scoring services, but not a finished system for COD fake bookings (see 2.3).

## 2.6 Research Gap

To the best of our search:

1. **Filipino-aware identity matching.** We found no published matching method or evaluation for Filipino naming conventions, such as the mother's maiden surname used as middle name, "Ma.", suffixes and nicknames.
2. **From linked accounts to abusive accounts.** The work we retrieved does not separate accounts that are legitimately linked (family, roommates, personal and work accounts) from accounts used for fake bookings in COD delivery.
3. **Open, COD-focused, Philippine evidence.** The industry systems we found are proprietary. We found no peer-reviewed Philippine study that measures fake bookings; the local evidence we have is mainly journalistic.
4. **Cost of deflection.** We found no academic evaluation of the trade-off between losses prevented and friction for legitimate customers when risky COD orders are challenged, sent to prepayment or blocked.
5. **Privacy and fairness.** Linking accounts is a form of profiling. We found little work in delivery that treats privacy and fairness together with linkage, including obligations under the Data Privacy Act of 2012.

## Synthesis statement

Prior work provides mature techniques for record linkage and for graph- and boosting-based fraud detection, and large platforms report deployed systems against COD return-to-origin and promotion abuse. The systems we found are proprietary or not Philippine, and our search found no matching method for Filipino naming conventions. Few studies connect linked duplicate accounts to abuse intent, measure the customer cost of deflection, or address privacy and fairness under Philippine law. **This study proposes** a Filipino-aware, privacy-conscious approach that links duplicate customer accounts and scores order risk for COD food delivery, so that risky orders can be handled proportionately. *(Proposed wording: confirm the scope with the team and adviser.)*

## Before this leaves draft

- Reference years and author forms follow [[RRL_Matrix]]; several were checked from abstracts or metadata only.
- The legitimate-interest basis for fraud prevention is not yet confirmed from an NPC advisory opinion (see [[Legal_and_Ethical_PH]]).
