---
title: "ZEST (ZEST Inc.): competitor profile"
date: 2026-10-09T00:00:00+07:00
lastmod: 2026-11-29T07:00:00+07:00
tags: ["japan", "competitors", "zest", "scheduling", "software"]
summary: "ZEST, a visit-scheduling and route-optimisation cloud for home-visit nursing and care that sits beside billing software rather than replacing it: its usage-based pricing, its links to Kaipoke, CAREKARTE and others, its AI plans and its subsidy route."
categories: ["Competitors"]
weight: 7
countries: ["Japan"]
---

*Last updated: 29 Nov 2026*

ZEST ({{< ja "ゼスト" "zesuto" "ZEST" >}}) is a cloud service that builds and manages schedules and routes for home visits. It serves home-visit nursing, home-visit care, home-visit medical care, and residential homes.[^1] It is not a claims system. ZEST imports users from electronic medical records and care-billing software, and sends the schedules it builds back to them.[^1] It is run by ZEST Inc. ({{< ja "株式会社ゼスト" "kabushiki-gaisha zesuto" "ZEST Inc." >}}), based in Shinjuku, Tokyo.[^2]

## At a glance

| Item | What the sources say |
|---|---|
| Vendor | ZEST Inc., Shinjuku, Tokyo; 54 employees at 1 July 2025[^2] |
| Product type | Visit scheduling and route optimisation, with sales-activity and management dashboards[^1][^3] |
| Pricing model | Usage-based by office size. ¥0 initial fee, ¥0 base fee, ¥0 renewal fee.[^4] |
| Published price | None. Estimates are given on request.[^4] |
| Customer count | No office count found in the sources we opened |
| Share claims | "No.1 in number of users in medical and care", citing a February 2024 survey of a "designated field" by the Japan Marketing Research Organization. This is ZEST's own advertising claim.[^1] |
| LIFE | Not applicable: ZEST is not a records-and-claims system |
| Claims to kokuho-ren | Not applicable: claims stay in the linked billing software[^1] |
| Care Plan Data Exchange | Not on Kokuho Chūōkai's V4 vendor-test list[^5] |

## Pricing

ZEST charges by usage according to the size of the office, with no initial, base or renewal fee. Prices differ by office, and ZEST gives estimates on request.[^4] ZEST says it is a registered tool under METI's Digital and AI Adoption Subsidy 2026, which can cover up to 50% of the cost.[^6] For how this differs from the care-technology subsidy, see our [subsidy guide]({{< relref "guides/subsidies-and-software-buying" >}}).

## Main features

- **Automatic schedules.** Builds visit schedules from conditions set for each service type. ZEST says it reduces long travel and waiting time.[^1] ZEST launched the service in October 2019 and says it optimises across staff skills and time constraints, using patented technology.[^7]
- **Home-visit care tools.** ZEST lists three uses:[^3]
  - suggesting cover staff for sudden absences, taking qualifications, compatibility and travel distance into account
  - optimising routes
  - showing the slots still free for new users
- **Sales support ("ZEST RRM").** Recommends regional partners to visit, drawing on about **300,000** partner records. It also records sales visits on a smartphone.[^3][^1]
- **Management dashboards ("ZEST BOARD").** Visits, occupancy, travel time, cancellations and workload per staff member, across several sites.[^3]
- **AI assistant (July 2026).** On 8 July 2026, ZEST launched the "ZEST AI Assistant" as the first step of what it calls an "AI agent" plan. It has two functions:[^8]
  - answering questions about the system
  - suggesting visit slots for new users, taking travel time into account

  ZEST says the assistant is built on Google Cloud using Gemini and that input data is not used for model training. It is free during a trial period.[^8]
- **Smart Allocation engine rebuilt (November 2026).** On 10 November 2026 ZEST said it had rebuilt the optimisation engine behind Smart Allocation ({{< ja "スマート割当" "sumāto wariate" "Smart Allocation" >}}), its automatic visit-allocation feature, using AI coding agents, and that it took part in the early access programme for Google Cloud's AlphaEvolve.[^12] New conditions: visits that only a few qualified staff can take are secured first; main-carer priority ({{< ja "主担当優先" "shutantō yūsen" "main-carer priority" >}}); and, for home-visit nursing, same-nurse priority for users visited several times a day.[^12] ZEST says calculation is about 20 times faster than before, based on its own benchmark in a development environment. The new engine is in beta.[^12]
- **Security.** ISO/IEC 27001:2022 certification, and compliance with the government guidelines for medical information systems.[^1]

> **Update, 29 Nov 2026:** On 26 November 2026 ZEST launched a daily visit-schedule backup as a paid option: visit plans are saved automatically every day, so an office can still see them if it cannot reach ZEST. From January 2027 ZEST also plans to send every customer a free backup of visit schedules if it has to stop the service in an emergency, for example to fix a security flaw. ZEST ties the feature to the business-continuity plan (BCP) that offices must have to avoid the BCP-not-drawn-up fee reduction ({{< ja "業務継続計画未策定減算" "gyōmu keizoku keikaku misakutei gensan" "reduction for not having a business-continuity plan" >}}).[^13]

## Links to care software

ZEST's site shows six linked systems as examples:[^1]

- [Kaipoke]({{< relref "kaipoke" >}}) Home-Visit Nursing and Kaipoke Home-Visit Care
- [Wiseman]({{< relref "wiseman" >}})
- [Care-wing]({{< relref "care-wing" >}})
- the home-medical EHR "Movacal.net"
- [CAREKARTE]({{< relref "carekarte" >}})

Three of these links are described in detail:

- **Kaipoke.** ZEST announced a two-way link with Kaipoke on 7 April 2022, following a business partnership that began in January 2021. ZEST imports users, staff and provision tables from Kaipoke and writes its optimised schedules back to Kaipoke as planned visits.[^7]
- **CAREKARTE.** Care Connect Japan's link page says users no longer need to be registered twice, and that schedules assigned in ZEST flow into CAREKARTE. The link covers home-visit nursing, home-visit care (including disability welfare), 24-hour visiting services and visiting rehabilitation.[^9]
- **Care-wing.** On 18 November 2026 ZEST said meetings, training and other non-visit bookings made in ZEST also appear as [Care-wing]({{< relref "care-wing" >}}) work bookings, and that care instructions already written in Care-wing stay attached when ZEST reassigns the visit. This is ZEST's description of the link.[^14]

ZEST also announced a link with the shift-planning tool "Synchro Shift" in March 2026.[^10] The sources we opened do not say whether each link uses an API, file exchange or another method.

## Target customers

ZEST's service menus cover four groups:[^1]

- home-visit nursing
- home-visit care
- home-visit medical care
- paid homes, hospices and serviced housing for older people

The case studies on its site include a Japanese Red Cross nursing station, the Shizuoka Nursing Association, Saiseikai Shiga, and private home-visit care companies.[^1]

## Evidence: what ZEST reports

On 28 May 2026, ZEST published results from an MHLW-promoted study measuring the effect of care technology at participating offices. According to ZEST, time spent creating and adjusting schedules fell by up to about **46%**, from 85.1 to 45.5 minutes a day.[^11] These are ZEST's own figures as published in its press release. We did not open the underlying study report.

{{< analysis title="Tako-San's take" >}}
Tako-San's view: ZEST is the clearest sign that rostering and routing, the job the service coordinator still does largely by hand, is a separate product category in Japan. ZEST does not compete with Kaipoke, CAREKARTE or Wiseman. It plugs into them, and CAREKARTE lists it as a link partner. That makes it both a model and a warning for a new entrant. The model is to win the coordinator with scheduling and leave billing to the incumbent. The warning is that ZEST has already built links with Kaipoke, Wiseman and CAREKARTE. Its "No.1" claim rests on a survey of a "designated field" and should not be repeated as a market share.
{{< /analysis >}}

## Changelog

- 29 Nov 2026: daily visit-schedule backup (paid option) and free emergency backup from January 2027
- 27 Nov 2026: ZEST's 18 Nov 2026 claim that meetings and training now sync into Care-wing, and that care instructions stay attached if the visit is reassigned.
- 11 Nov 2026: Smart Allocation engine rebuild (beta), new allocation conditions, ZEST-reported ~20x speed-up.
- 9 Oct 2026: linked the listed systems to our Kaipoke, Wiseman, Care-wing and CAREKARTE profiles
- 9 Oct 2026: first published

---

## References

[^1]: ZEST Inc. "ZEST: Cloud Service for Automatic Creation and Management of Visit Schedules and Routes (ZEST | 訪問スケジュールや訪問ルートの自動作成・管理クラウドサービス)." Home page. Accessed 9 October 2026. https://zest.jp/

[^2]: ZEST Inc. "Company Overview (会社概要)." Accessed 9 October 2026. https://zest.jp/corporate/aboutus

[^3]: ZEST Inc. "Home-Visit Care (訪問介護)." Service page. Accessed 9 October 2026. https://zest.jp/service/schedule/care

[^4]: ZEST Inc. "Pricing Plans (料金プラン)." Accessed 9 October 2026. https://zest.jp/price

[^5]: National Health Insurance Central Association. "Care Plan Data Exchange System Vendor Test (V4) Completion Results (「ケアプランデータ連携システム」ベンダ試験（Ｖ４対応版）の完了結果について)." List file 261006_5113, accessed 9 October 2026. https://www.kokuho.or.jp/system/care/careplan/lib/261006_5113_cp-vender_4.pdf

[^6]: ZEST Inc. "Introduce ZEST with the Digital and AI Adoption Subsidy 2026 (デジタル化・AI導入補助金2026)." Accessed 9 October 2026. https://zest.jp/lp/digital-ai-hojokin2026-zest

[^7]: ZEST Inc. "ZEST Visit Schedules Now Linked with Kaipoke (ZESTの訪問スケジュールと、カイポケとのデータ連携が実現)." Press release, 7 April 2022. https://zest.jp/corporate/news/20220407

[^8]: ZEST Inc. "ZEST Launches 'ZEST AI Assistant', the First Step of Its AI Agent Plan (「AIエージェント」構想の第一弾「ZEST AIアシスタント」を提供開始)." Press release, 8 July 2026. https://zest.jp/corporate/news/20260708

[^9]: Care Connect Japan Co., Ltd. "CAREKARTE Link: ZEST Inc., ZEST (株式会社ゼスト：ZEST)." Accessed 9 October 2026. https://www.carekarte.jp/carekartelink/visit-system/zest/

[^10]: ZEST Inc. "News (ニュース)." List of press releases, including "ZEST × Synchro Shift link begins" (25 March 2026). Accessed 9 October 2026. https://zest.jp/corporate/news

[^11]: ZEST Inc. "Results of the MHLW-Promoted Effect Measurement Project on Productivity through Care Technology (厚生労働省推進「介護テクノロジー等による生産性向上」効果測定事業結果を発表)." Press release, 28 May 2026. https://zest.jp/corporate/news/20260528

[^12]: ZEST Inc. "ZEST rebuilds its core automatic schedule-allocation engine (株式会社ゼスト、中核技術の予定自動割り当てエンジンを刷新し、現場のこだわりと従来比約20倍の計算速度を両立)." Press release, PR TIMES, 10 November 2026. https://prtimes.jp/main/html/rd/p/000000085.000056654.html

[^13]: ZEST, Inc. "ZEST launches a daily visit-schedule backup feature for business continuity (収益改善プラットフォーム「ZEST」、BCP対策を支援する「訪問予定デイリーバックアップ機能」を提供開始)." Press release, 26 November 2026. https://zest.jp/corporate/news/20261126

[^14]: ZEST Inc. "ZEST strengthens its link with Care-wing (ZEST×Care-wing連携を強化。よりシームレスな連携で現場の業務効率化を実現、在宅医療・介護業界の人手不足解消へ)." Press release, 18 November 2026. https://zest.jp/corporate/news/20261118
