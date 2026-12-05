---
title: "Care Plan Data Exchange: Japan's care-plan pipe and the 2027 move to the Kaigo WEB Service"
date: 2026-10-09T00:00:00+07:00
lastmod: 2026-12-05T07:00:00+07:00
tags: ["japan", "long-term-care", "care-plan", "software", "guide"]
summary: "How care plans move between care managers and service providers as data, the fees and add-ons tied to it, and the January 2027 move into the Kaigo WEB Service."
categories: ["Guides"]
weight: 2
countries: ["Japan"]
---

*Last updated: 5 Dec 2026*

Every month, a care manager's office and the service providers it works with exchange care plans ({{< ja "ケアプラン" "kea puran" "care plan" >}}) and provision tables ({{< ja "サービス提供票" "sābisu teikyō-hyō" "service provision table" >}}). The Care Plan Data Exchange ({{< ja "ケアプランデータ連携システム" "kea puran dēta renkei shisutemu" "care plan data exchange system" >}}) lets them send these documents as data instead of on paper or by fax. The National Health Insurance Central Association ({{< ja "国保中央会" "kokuho chūō-kai" "Kokuho Chūōkai" >}}) runs it.[^1] This guide explains how it works, what money depends on it, and what changes when it moves into the Kaigo WEB Service in 2027.

## How it works

Care software exports the care plan and provision table as CSV files that follow MHLW's care-plan data standard ({{< ja "ケアプランデータ連携標準仕様" "kea puran dēta renkei hyōjun shiyō" "care plan data exchange standard specification" >}}). The office sends those files through the exchange, and the receiving office imports them into its own software.[^1][^2]

MHLW's overview gives two estimates of the benefit:[^1]

- Sharing provision tables takes about **one third** of the time it used to.
- An example office could save about **¥816,000 a year** in labour, printing, postage and travel costs.

These are the ministry's own estimates, not measured results.

**Fee.** The licence fee is **¥21,000 a year** per office.[^1] Under a "free pass" campaign that has since been extended, the fee is waived for all of fiscal 2026.[^3][^4] A flyer issued with the 25 November 2026 migration notice puts valid licences above **60 percent** of offices counted in the care database ({{< ja "介護DB" "kaigo DB" "care database" >}}) at the end of October 2026.[^21]

## The move into the Kaigo WEB Service (13 January 2027)

MHLW announced on 29 July 2026 that the exchange will be merged into the care information platform ({{< ja "介護情報基盤" "kaigo jōhō kiban" "care information platform" >}}). It will then become a function of the Kaigo WEB Service ({{< ja "介護保険資格確認等WEBサービス" "kaigo hoken shikaku kakunin tō webu sābisu" "care-insurance eligibility check web service" >}}), with the move planned for **January 2027**.[^3] The notice and the help-desk page set out the details:[^3][^5]

- **Web instead of client software.** After the move, offices use the web service in place of the current client software.
- **Registration needed.** Offices must register for the Kaigo WEB Service whether or not their municipality has started using the platform.
- **Preparation window.** Offices have from July to December 2026 to prepare. The help desk warns that offices which have not completed the move will lose access to the exchange function.
- **Old system retired.** The July 2026 notice said the current system would shut down some time after the move. The 25 November 2026 notice sets that close at around March 2027. See the update below.[^3][^22]
- **No fee.** The Kaigo WEB Service charges offices no direct fee, so the ¥21,000 annual licence ends.

**What this means for vendors.** After the merger, only care software that supports **version 4.1** (current) or **version 5.0** (new) of the standard can use the exchange function.[^6][^7] On 31 August 2026, MHLW announced the final API standard for linking care software to the Kaigo WEB Service, version 1.0. Kokuho Chūōkai wrote it, and it is published on WAM NET.[^7] Three further points from the ministry's notices:

- The care-plan data standard is now an annex to the API standard.
- Release of the care-plan standard into that environment is planned for **around late March 2027**.[^7]
- A vendor test for the API will be announced separately. The API link function itself will go live only after the merger.[^6][^7]

What the API requires of care software is covered in our separate guide, [Kaigo WEB Service and its API]({{< relref "kaigo-web-service-api" >}}). It explains standard 5.0, certificates and login, the enhanced and API vendor tests, and the open questions.

On 16 October 2026 the Care Plan Data Exchange Help Desk posted the archive video of that day's seminar, where provider users shared tips on making the system stick after adoption; the seminar also explained the January 2027 move to the Kaigo WEB Service. A Q&A extract PDF was posted with the video.[^16]

On 2 November 2026 the same help desk said its enquiry desk is moving to the Kaigo Kiban Portal. From January 2027, care-plan questions go to the Kaigo Kiban call centre (0120-697-312); the current help-desk number stops then, with the exact cut-over date still to be announced. Through November 2026 the existing desk widens hours (weekdays 8:00–18:00, Saturdays 8:00–16:00) and the web form moves to the portal. The help-desk site itself is due to close after the January 2027 move.[^17]

From about 09:00 JST on 2 November 2026 users had trouble connecting to the Care Plan Data Exchange; the help desk's 6 November 17:00 update said it was fixed, with no cause given.[^18]

> **Update, 26 Nov 2026:** On 25 November 2026 MHLW confirmed **13 January 2027** as the start date for care-plan sending on the Kaigo WEB Service, with use scheduled from **08:00**.[^23] Offices are asked to try one send and one receive with a usual partner between 13 and 19 January.[^23] A plan can be received only on the system it was sent from. The old exchange and the web service cannot exchange with each other.[^22] Once the web service is steady, the old exchange is due to close around March 2027. Login, history and downloads then stop.[^22] A YouTube briefing, with no signup, is on 7 December 2026 at 14:00.[^24] {{< ja "国保中央会" "kokuho chūō-kai" "Kokuho Chūōkai" >}} has added servers for the month-end rush.[^25] A 24 November notice on the Kaigo Kiban Portal posts a registration-guide video for offices already using the exchange. That notice still calls the move "planned for January 2027".[^26] See [Kaigo WEB Service and its API]({{< relref "kaigo-web-service-api" >}}).

## Vendor tests: what "compatible" means

Kokuho Chūōkai publishes the names of software that has passed its vendor test. For version 4 of the standard there are seven data-exchange patterns:[^8]

| Patterns | Office type | Documents tested |
|---|---|---|
| D1–D3 | Home-care support ({{< ja "居宅介護支援" "kyotaku kaigo shien" "home-care support (care management)" >}}) | D1: care plan<br>D2: planned use table<br>D3: actual use table |
| D4–D7 | Preventive care support ({{< ja "介護予防支援" "kaigo yobō shien" "preventive care support" >}}) | D4: user basic information<br>D5: preventive plan<br>D6: planned use table<br>D7: actual use table |

The list says only that a vendor completed the test patterns in Kokuho Chūōkai's demo environment. Kokuho Chūōkai states that it does not guarantee the software or its data.[^8] Kokuho Chūōkai's vendor page shows two further developments:[^9]

- Kokuho Chūōkai is now accepting applications for an "enhanced vendor test" ({{< ja "強化ベンダ試験" "kyōka benda shiken" "enhanced vendor test" >}}) against standard 4.1. Results will be published as tests are completed.
- On 1 September 2026, MHLW asked vendors to help reduce import errors in the exchange.

All five products profiled in our [Competitors]({{< relref "competitors" >}}) section completed all seven V4 patterns:[^8]

- Kaipoke
- Honobono NEXT
- the Kanamic cloud service
- Wiseman SP System
- Rehab Cloud

## The money tied to the exchange

### 1. The higher care-management fee tier

Since the fiscal 2024 revision, care-management fee type II ({{< ja "居宅介護支援費（Ⅱ）" "kyotaku kaigo shien-hi (II)" "care-management fee type II" >}}) requires the office to use the exchange.[^10] MHLW then opened an equivalence route. A review panel examines systems that claim the same functions and security, and an approved system counts as using the exchange.[^10][^11] As of 9 October 2026, MHLW's page lists four approved systems:[^10]

- Kanamic Cloud Service (Kanamic Network Co., Ltd.)
- Care Plan Data Linkage Service (Fujitsu Shikoku Infotech Ltd.)
- "Dendenmushi" ({{< ja "でん伝虫" "dendenmushi" "Dendenmushi" >}}) data linkage service (Conduct Co., Ltd.)
- Mame-net Care Plan Exchange Service (Shimane Medical Information Network Association, a non-profit organisation)

The functional requirements for approval include two commitments:[^12]

- exchanging CSV files that follow the MHLW standard
- a pledge to help develop, and later connect to, the API for the web-based exchange function on the care information platform

### 2. The fiscal 2026 wage add-on tier

The fiscal 2026 changes to the care-worker pay add-on ({{< ja "介護職員等処遇改善加算" "kaigo shokuin-tō shogū kaizen kasan" "care worker treatment improvement add-on" >}}) created new upper tiers, Ⅰロ and Ⅱロ. To reach them, an office must meet a fiscal 2026 special requirement, and there are three ways to do so:[^13]

| Who | Route to the upper tier |
|---|---|
| Visit and day services | Join the exchange and report results |
| Facility services | Hold the productivity add-on ({{< ja "生産性向上推進体制加算" "seisansei kōjō suishin taisei kasan" "productivity improvement add-on" >}}) type I or II and report results |
| Any office | Belong to a social-welfare collaboration corporation ({{< ja "社会福祉連携推進法人" "shakai fukushi renkei suishin hōjin" "social-welfare collaboration promotion corporation" >}}) |

At the time of application, a pledge is enough for the first two routes.[^13]

Home-visit care is an example of what the upper tier is worth:[^13]

- tier Ⅰイ: **27.0%**; tier Ⅰロ: **28.7%**
- tier Ⅱイ: **24.9%**; tier Ⅱロ: **26.6%**

MHLW's fiscal 2026 survey of care workers' pay, released on 16 November 2026, asked offices such as home nursing, home rehabilitation and care management why they had not applied for the fiscal 2025 wage and workplace subsidy. Among the top three answers, 20.2% said they had not joined the exchange, or did not know that a pledge to join was enough to apply (multiple answers).[^19] For fiscal 2027, MHLW proposed (a proposal, not a decision) to list the exchange among the tools that would earn a new reward for home, day and care-management offices, alongside care-record software, AI document tools and tablets for visiting staff. It also proposed to spread the exchange further and to study AI support for writing care plans.[^20]

The 25 November 2026 migration notice tells offices to keep screenshots of send and receive history. That screenshot is what an office shows, if asked, for the fiscal 2026 special requirement of the pay add-on.[^27] On 4 December 2026, Q&A volume 2 (Care Insurance Latest Information Vol.1558) set the rules for the period after the move:[^30]

- A screenshot of a send or a receive on the web service's care-plan function is acceptable evidence. Use of the old exchange, until it closes, also counts as use for the add-on.
- One screenshot covers the whole fiscal 2026 special-requirement period. A monthly set is not required. If the office already has a screenshot from the old exchange, it does not also need one from the web service.
- A send with no receive, or a receive with no send, is enough.
- An office that pledged, when it applied, to join and use the old exchange is treated as having met the requirement from the application date if, by 31 March 2027, it uses the care-plan function on the web service and reports that use in the results report.
- The four approved equivalent systems listed above still count after January 2027. Vol.1558 names the same four as of 4 December 2026. How they are treated after the fiscal 2027 fee revision is not decided. The move does not change the approval requirements.
- Whether the special requirement runs through the March 2027 service month or the May 2027 service month will be announced separately.

On 20 November 2026 the {{< ja "財政制度等審議会" "zaisei seido-tō shingikai" "Fiscal System Council" >}}, comparing the fiscal 2023 and fiscal 2025 surveys on the general condition of care businesses, found no statistically significant link between adopting care technology and either productivity (users per care worker) or wages. It said the fiscal 2027 revision should look again at making actual use of the exchange a condition of the add-on.[^28] This is a recommendation to the finance minister. The health ministry has not adopted it.

### 3. Software subsidies

Under the fiscal 2026 care-technology adoption subsidy, home-care software qualifies only if both Kokuho Chūōkai's vendor test results and MHLW's care-software function survey show two things: CSV input and output under the care-plan standard, and a support system for using the exchange.[^14] MHLW publishes the survey results on its care-technology page. The current edition is dated 24 August 2026.[^15]

The subsidy pays **four fifths** of eligible costs, up to a base amount.[^14] For care software priced by headcount, the base amount depends on staff numbers:[^14]

| Staff | Base amount | With pre/post-adoption support |
|---|---|---|
| 1–10 | ¥1.0 million | ¥1.15 million |
| 11–20 | ¥1.5 million | ¥1.65 million |
| 21–30 | ¥2.0 million | ¥2.15 million |
| 31 or more | ¥2.5 million | ¥2.65 million |

Other contract types have a flat ¥2.5 million base amount, or ¥2.65 million with support.[^14] The base amount rises by **¥50,000** for two kinds of office that exchange data with five or more offices through the exchange during fiscal 2026:[^14]

- home-care service offices
- care-management offices

**Update, 20 Nov 2026: one grant, two connections.** A separate fiscal 2026 subsidy, for building infrastructure to use care-related data ({{< ja "介護関連データ利活用に係る基盤構築事業の助成金" "kaigo kanren dēta rikatsuyō ni kakaru kiban kōchiku jigyō no joseikin" "subsidy for building infrastructure to use care-related data" >}}), can cover platform connection support and Care Plan Data Exchange connection support when they are bought together. Exchange connection support on its own does not qualify. The deadline is **12 March 2027**, and the budget may close sooner.[^29] See [subsidies and software buying]({{< relref "subsidies-and-software-buying" >}}).

{{< analysis title="Tako-San's take" >}}
Tako-San's view: the exchange has turned from an optional fax replacement into a requirement that several payments now depend on: a higher fee tier for care managers, a higher pay add-on for visit and day services, and access to subsidies. The January 2027 move removes the fee and the client software, so the main remaining barrier to using it is the care software itself. For a new vendor, passing the V4 vendor test (and the enhanced test once results are published) looks like a basic requirement for selling to home-care offices, not a selling point. The API v1.0 is the more interesting opening. Software that reads eligibility and care information directly from the platform would compete on an equal footing with the incumbents, because they have to build the same API connection too.
{{< /analysis >}}

## Changelog

- 5 Dec 2026: Vol.1558 (4 December) Q&A on the fiscal 2026 pay-add-on special requirement after the January 2027 move. One send-or-receive screenshot covers the period; an old-system screenshot is enough on its own; use of the old exchange counts until it closes; a pledge still counts if the web-service function is used and reported by 31 March 2027; the same four equivalent systems still count, with post-revision treatment undecided; the end month (March or May 2027) is still to be announced.
- 27 Nov 2026: care-plan sending confirmed for 13 January 2027 from 08:00; old exchange not interoperable and due to close around March 2027; screenshot rule for the fiscal 2026 pay-add-on special requirement; valid licences above 60 percent of care-database offices at end of October 2026; 7 December briefing; registration video that still says "planned for January 2027". Fiscal System Council recommendation to make actual use of the exchange an add-on condition. Fiscal 2026 care-data grant only when platform and exchange connection support are bought together (deadline 12 March 2027).
- 17 Nov 2026: added the 16 Nov 2026 pay-survey finding on offices that had not joined the exchange, and the FY2027 proposal listing the exchange among tools for a new home and day services reward.
- 8 Nov 2026: added the 2–6 Nov 2026 connection trouble and its reported fix.
- 5 Nov 2026: added 2 Nov 2026 help-desk move to the Kaigo Kiban Portal (call centre 0120-697-312 from January 2027; November hours and form change).
- 18 Oct 2026: added 16 Oct 2026 seminar archive video and Q&A.
- 9 Oct 2026: added a link to the new guide on the Kaigo WEB Service API
- 9 Oct 2026: first published

---

## References

[^1]: Ministry of Health, Labour and Welfare. "Overview of the Care Plan Data Exchange System (Ver.2) (「ケアプランデータ連携システム」の概要等の周知について（Ver.2）)." Care Insurance Latest Information Vol.1109, 26 October 2022. https://www.mhlw.go.jp/content/001005677.pdf

[^2]: Ministry of Health, Labour and Welfare. "Promoting the Use of Care Technology (介護テクノロジーの利用促進)." Section on the care plan data exchange standard. Accessed 9 October 2026. https://www.mhlw.go.jp/stf/kaigo-ict.html

[^3]: Ministry of Health, Labour and Welfare, Health and Welfare Bureau for the Elderly. "Migration of the Care Plan Data Exchange System to the Kaigo WEB Service (ケアプランデータ連携システムの介護保険資格確認等WEBサービスへの移行について)." Care Insurance Latest Information Vol.1529, 29 July 2026. https://www.mhlw.go.jp/content/001730882.pdf

[^4]: Care Plan Data Exchange Help Desk. "Free Pass Campaign (フリーパスキャンペーン)." Accessed 9 October 2026. https://www.careplan-renkei-support.jp/freepass/

[^5]: Care Plan Data Exchange Help Desk. "Moving Special Page (引っ越し特設ページ)." Accessed 9 October 2026. https://www.careplan-renkei-support.jp/migration/index.html

[^6]: Ministry of Health, Labour and Welfare, Health and Welfare Bureau for the Elderly. "Publication of the API Specification (Provisional) for Linking with the Kaigo WEB Service, and Future Handling of the Care Plan Data Exchange Standard (「介護保険資格確認等 WEB サービスとの連携における API 仕様書（暫定版）」の公開及び「ケアプランデータ連携標準仕様」の今後の取扱いについて)." Administrative notice, 27 May 2026 (Vol.1505). https://www.mhlw.go.jp/content/001705072.pdf

[^7]: Ministry of Health, Labour and Welfare, Health and Welfare Bureau for the Elderly. "Publication of the API Standard Specification (Version 1.0) for Linking with the Kaigo WEB Service (「介護保険資格確認等 WEB サービスとの連携における API 標準仕様書（第 1.0 版）」の公開について)." Administrative notice, 31 August 2026 (Vol.1539). https://www.mhlw.go.jp/content/001744369.pdf

[^8]: National Health Insurance Central Association. "Care Plan Data Exchange System Vendor Test (V4) Completion Results (「ケアプランデータ連携システム」ベンダ試験（Ｖ４対応版）の完了結果について)." List file 261006_5113, accessed 9 October 2026. https://www.kokuho.or.jp/system/care/careplan/lib/261006_5113_cp-vender_4.pdf

[^9]: National Health Insurance Central Association. "Care Plan Data Exchange System (ケアプランデータ連携システム)." Vendor test page. Accessed 9 October 2026. https://www.kokuho.or.jp/system/care/careplan/

[^10]: Ministry of Health, Labour and Welfare. "Public Call for Systems Relating to the Care-Management Fee (居宅介護支援費に係るシステムの公募について)." Including the review results list. Accessed 9 October 2026. https://www.mhlw.go.jp/stf/newpage_44833.html

[^11]: Ministry of Health, Labour and Welfare. "FY2024 Fee Revision Q&A (Vol.13) (令和６年度介護報酬改定に関するＱ＆Ａ（Vol.13）)." Care Insurance Latest Information Vol.1372, 7 April 2025. https://www.mhlw.go.jp/content/001473305.pdf

[^12]: Ministry of Health, Labour and Welfare. "Requirements for Eligible Systems (対象となるシステムの要件)." Attachment to the public call for care-management fee type II systems. https://www.mhlw.go.jp/content/12300000/001579117.pdf

[^13]: Ministry of Health, Labour and Welfare. "Expansion of the Care Worker Treatment Improvement Add-on (介護職員等処遇改善加算の拡充)." FY2026 fee revision explainer. https://www.mhlw.go.jp/shogu-kaizen/download/5_R8_houshuu_kaitei.pdf

[^14]: Ministry of Health, Labour and Welfare, Director-General of the Health and Welfare Bureau for the Elderly. "Implementation of the FY2026 (carried over from FY2025) Care Technology Adoption, Collaboration and Management Improvement Support Programme (「令和８年度（令和７年度からの繰越分）介護テクノロジー導入・協働化・経営改善等支援事業」の実施について)." Notice 老発0407第3号, 7 April 2026, as republished by Iwate Prefecture. https://www.pref.iwate.jp/_res/projects/default_project/_page_/001/099/125/kuniyoukou_zenbun.pdf

[^15]: Ministry of Health, Labour and Welfare. "Promoting the Use of Care Technology (介護テクノロジーの利用促進)." Care record software function survey results, 24 August 2026 edition (介護記録ソフト機能調査結果（令和８年８月24日版）). Accessed 9 October 2026. https://www.mhlw.go.jp/stf/kaigo-ict.html

[^16]: Care Plan Data Exchange Help Desk. Notice of seminar archive video and materials, 16 October 2026. https://www.careplan-renkei-support.jp/  Archive video: https://www.youtube.com/watch?v=7qq2dWWiq6w  Q&A extract: https://www.careplan-renkei-support.jp/wp-content/uploads/sites/2/2026/10/%E3%82%B1%E3%82%A2%E3%83%97%E3%83%BC%E6%B4%BB%E7%94%A8%E3%82%BB%E3%83%9F%E3%83%8A%E3%83%BCQ%26A.pdf

[^17]: Care Plan Data Exchange Help Desk. "Notice of a change to the Care Plan Data Exchange Help Desk enquiry window (ケアプランデータ連携システム ヘルプデスクお問い合わせ窓口変更のお知らせ)," 2 November 2026. https://www.careplan-renkei-support.jp/

[^18]: Care Plan Data Exchange Help Desk. 「ケアプランデータ連携システムに接続しづらい事象について」, posted 2 November 2026 10:20, updated 6 November 2026 17:00 (JST). https://www.careplan-renkei-support.jp/

[^19]: Ministry of Health, Labour and Welfare. Material 3, 令和８年度介護従事者処遇状況等調査結果のポイント（案） (FY2026 survey on care workers' pay: key points, draft), 45th meeting of the Survey Committee on Care Business Management, 16 November 2026, PDF p.5. https://www.mhlw.go.jp/content/12300000/001769458.pdf Meeting materials page: https://www.mhlw.go.jp/stf/newpage_77357.html

[^20]: Ministry of Health, Labour and Welfare. Material 2, 介護現場における生産性向上等の推進 (promoting productivity in care settings), Social Security Council Long-Term Care Benefit Costs Subcommittee (275th meeting), 16 November 2026, PDF pp.37–38. https://www.mhlw.go.jp/content/12300000/001769518.pdf Meeting materials page: https://www.mhlw.go.jp/stf/newpage_77279.html

[^21]: Ministry of Health, Labour and Welfare. Care Insurance Latest Information Vol.1552, Annex 1 (flyer), PDF pp.6–7. The 60 percent figure is the share of offices with a valid licence among offices counted in the care database (介護DB), as of the end of October 2026 (令和8年10月末). https://www.mhlw.go.jp/content/001772420.pdf

[^22]: Ministry of Health, Labour and Welfare, Health and Welfare Bureau for the Elderly (高齢者支援課, 介護保険計画課, 認知症施策・地域介護推進課 and 老人保健課). Care Insurance Latest Information Vol.1552, ケアプランデータ連携システムの介護保険資格確認等WEBサービスへの移行について（その２） (migration of the Care Plan Data Exchange to the care-insurance eligibility web service, part 2), administrative notice, 25 November 2026, PDF pp.3–4. https://www.mhlw.go.jp/content/001772420.pdf Listing: https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/hukushi_kaigo/kaigo_koureisha/index_00010.html

[^23]: Ministry of Health, Labour and Welfare. Vol.1552 (as above), PDF pp.2–3. https://www.mhlw.go.jp/content/001772420.pdf

[^24]: Ministry of Health, Labour and Welfare. Vol.1552, PDF p.4 and Annex 3, PDF p.9. YouTube: https://youtube.com/live/n8tpLAXNlXk

[^25]: Ministry of Health, Labour and Welfare. Vol.1552, PDF p.4. https://www.mhlw.go.jp/content/001772420.pdf

[^26]: National Health Insurance Central Association. Kaigo Kiban Portal notice, "A registration-guide video for the Kaigo WEB Service, for care offices already using the Care Plan Data Exchange (介護WEBサービス登録ガイド動画（ケアプランデータ連携システムをご利用中の介護事業所向け）公開のお知らせ)," 24 November 2026. https://www.kaigo-kiban-portal.jp/notice/detail/uob7ovijc4b33yvvj3aq1xh4 Video: https://www.youtube.com/watch?v=VrqRDeMG7pI

[^27]: Ministry of Health, Labour and Welfare. Vol.1552, PDF p.4 (add-on treatment to follow) and PDF p.8 (screenshots of send/receive history as proof of the fiscal 2026 special requirement, 令和８年度特例要件). https://www.mhlw.go.jp/content/001772420.pdf

[^28]: Ministry of Finance, Fiscal System Council. 令和９年度予算の編成等に関する建議 (Recommendations on the compilation of the FY2027 budget and related matters), 20 November 2026, p.40. Productivity is defined there as 介護職員１人当たり延べ利用者数 (users per care worker). The surveys are the FY2023 and FY2025 介護事業経営概況調査 (survey on the general condition of care businesses). https://www.mof.go.jp/about_mof/councils/fiscal_system_council/sub-of_fiscal_system/report/zaiseia20261120/01.pdf Index page: https://www.mof.go.jp/about_mof/councils/fiscal_system_council/sub-of_fiscal_system/report/zaiseia20261120/index.html

[^29]: National Health Insurance Central Association. Kaigo Kiban Portal notice, 「令和8年度 介護関連データ利活用に係る基盤構築事業の助成金」の活用について (using the FY2026 subsidy for building infrastructure to use care-related data), 19 November 2026. https://www.kaigo-kiban-portal.jp/notice/detail/qneasut2kio2jwlvixjaby2a

[^30]: Ministry of Health, Labour and Welfare, Health and Welfare Bureau for the Elderly, Elderly Health Division. Care Insurance Latest Information Vol.1558, 「介護職員等処遇改善加算に関するＱ＆Ａ（第２版）」について (Q&A on the care-worker pay improvement add-on, volume 2), administrative notice, 4 December 2026. New and updated items are 問２－５－５, 問８－５ to 問８－10, and updates to 問１－７, 問２－５－３, 問７－６ and 問８－２ (cover note). 問８－１ names the four equivalent systems as of 4 December 2026. 問８－２ (pledge, then use on the web service by 31 March 2027). 問８－５ (web-service screenshot; old-system use counts until it ends). 問８－６ (one screenshot; an old-system screenshot is enough). 問８－７ (March or May 2027 service month still to be announced). 問８－８ (send-only or receive-only). 問８－９ and 問８－10 (equivalent systems still count; treatment after the fiscal 2027 revision is undecided). https://www.mhlw.go.jp/content/001776729.pdf Listing: https://www.mhlw.go.jp/stf/seisakunitsuite/bunya/hukushi_kaigo/kaigo_koureisha/index_00010.html
