# Findings & Recommendations

**Question:** Which LinkedIn prospects book and attend a meeting, and which outreach characteristics (prospect profile, message content, timing) are associated with progress at each funnel stage?

**Approach:** descriptive analytics. Python for cleaning/merging/sentiment/keywords; Power BI (Power Query, DAX) for the model and dashboard.

## Funnel (from the dashboard)
| Stage | Prospects |
|---|---:|
| First invitation sent | 1,979 |
| Connected | 1,018 |
| First message sent | 671 |
| Prospect replied | 327 |
| Meeting booked | 45 |
| Attended meeting | 43 |
| Proposal sent | 12 |
| Deal won | 2 |

Acceptance rate 51.39% · Proposal-to-win rate 16.67% · 14 qualified leads.

## Key findings
1. **Largest drop-offs:** invitation → connection (~51% progress), message → reply (~49%), and **reply → meeting (~13%)**. Replies are not turning into meetings.
2. **Invitation notes:** as personal notes were used more, average time to connect fell.
3. **Commercial / revenue-generating firms** responded fastest and booked first meetings soonest, but have not yet converted to wins; established organizations had the strongest win outcome (1 of 4).
4. **Role signal:** among revenue-generating firms, growth/strategy leaders produced the most positive message exchanges.
5. **Message length:** first messages sent to prospects who later became **won** deals were longer on average.

## Recommendations
- Add clearer calls to action, structured follow-ups and direct meeting requests for prospects who reply
- Keep personalised invitation notes and A/B-test their content
- Prioritise commercial/revenue-generating companies and growth-focused decision makers
- Review first messages tied to won deals for patterns worth reusing
- Monitor stage-to-stage conversion regularly; enrich company data to cut `Unknown` classifications

## Limitations
Only 2 won deals, so deal-level patterns are **directional, not statistically conclusive**. Some prospects were matched manually; connection dates lack timestamps; company enrichment was limited; proposal/qualification dates were unavailable.

## Next step
A centralized SQL database to support ongoing tracking (out of scope for this project).
