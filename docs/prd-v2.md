# Product Requirements: Maternal Wellness App (v2)

| | |
|---|---|
| **Status** | Draft for founder review |
| **Date** | 27 December 2026 |
| **Replaces** | [`product-requirements.md`](product-requirements.md) for scope and priorities |
| **Evidence** | [`competitor-review.md`](competitor-review.md) |
| **App name** | To be decided |

**Working assumptions, until you change them**
1. India is the first market.
2. Spiritual content is optional and chosen during onboarding.
3. The medical reviewer is still to be appointed. Nothing health-related ships without one.
4. Android launches first and iPhone follows in Phase 2. *This is a change: the original plan launched both together.*

Prices, targets and dates marked **(test)** are starting guesses, not findings.

---

## 1. Vision

**A calm daily companion from pregnancy to the first year of parenthood: a few meaningful minutes a day, content a doctor has approved, and no pressure.**

- **For:** expectant mothers in India, and the partners who want to take part.
- **Promise:** open the app, see what suits you today, and finish in 5-10 minutes.
- **Long term:** cover planning a pregnancy, pregnancy, birth and the baby's first year in one app.

### Principles
1. **Today first.** Show the next good thing to do, not a library.
2. **Reassure, never scare or guilt.** Missed days are normal.
3. **Honest claims.** We offer bonding, calm and routine. We don't promise a smarter baby.
4. **Private by default.** Collect little, share none of it for advertising, and delete it on request.
5. **Only promise what we can staff.**

## 2. The problem

Pregnant women get advice from many places and still have to work out what to do today. The two large Garbh Sanskar apps we reviewed answer this in ways that leave gaps:

- **Garbh Sanskar Guru** gives a full routine, but 12 activities take about 30 minutes a day.
- **iMumz** sells expert care, but reviewers report classes that won't open and questions left unanswered. It is rated 3.9.
- **BumpBrain** is light and pleasant, but it is new, and its listing mentions no live or expert support.

**What we don't know:** this comes from store pages and reviews, not from talking to mothers. Interview 10-15 pregnant women before building the Today plan.

## 3. Who it is for

| Person | Needs | Served in |
|---|---|---|
| **First-time mother** (main user) | To know what to do and what is normal | Release 1 |
| **Working or tired mother** | Something short that works offline or with the screen off | Release 1 |
| **Partner** | Simple ways to take part | Release 1 |
| **New mother, 0-12 months** | Feeding, sleep, recovery | Phase 2 |
| **Expert** (yoga teacher, dietitian, doctor) | A clear schedule and simple tools | Phase 2-3 |
| **Couple planning a pregnancy** | Preparation and tracking | Good to have |

## 4. Goals

| Goal | Measure | Target (test) | Stretch (test) |
|---|---|---|---|
| Useful on day one | New users who finish one activity within 24 hours | 50% | 65% |
| Becomes a habit | Weekly users active on 3 or more days | 35% | 50% |
| She stays | New users still active in week 4 | 25% | 35% |
| People pay | New users who buy within 30 days | 3% | 5% |
| Trusted | Play Store rating after 100 ratings | 4.4 | 4.6 |

For comparison, about 5% of iMumz downloads were paying around 2023, by press reports. Check these at 30 and 90 days after launch, then replace the guesses with our own numbers.

**Never trade these away:** crash-free sessions above 99.5%, every health item medically approved, and refunds answered within 2 working days.

## 5. What we are not building in Release 1

| Not now | Why |
|---|---|
| Community forums | Need daily moderation; unsafe advice spreads quickly |
| One-to-one consultations | Need reliable experts, scheduling and medical liability cover |
| Custom video calling | Zoom is enough to test demand |
| Diagnosis or medical advice | We record and signpost; doctors diagnose |
| Online shop | Stock and delivery distract from the core app |
| Baby gender prediction | **Never.** Indian law restricts it, and it breaks trust |

## 6. Phases at a glance

| Phase | Contains | Proposed timing (test) |
|---|---|---|
| **Release 1: Daily companion** | Onboarding, Today plan, week tracker, health tools, partner, diary, one paid plan | Weeks 1-17 |
| **Phase 2: Live support and baby** | iPhone, live yoga, weekly expert session, baby trackers, recovery, more languages | About 12 weeks after launch |
| **Phase 3: Experts and community** | Consultations, live Q&A, moderated groups | After Phase 2 is stable |
| **Good to have** | Ideas to pull in when users ask | No date |

## 7. Release 1: must have

### 7.1 Onboarding and account

*As a first-time mother, I want to be set up quickly so that I see something relevant straight away.*

| ID | Requirement | Done when |
|---|---|---|
| O1 | Sign in by phone code or Google | A wrong or expired code gives a clear message and a resend option |
| O2 | Due date, or first day of last period | Week and day are correct, and she can edit the date after a scan |
| O3 | Choose language, interests and spiritual content on or off | Choices change the Today plan at once and can be edited later |
| O4 | Clear consent for health data | She can refuse optional data and still use the app |
| O5 | Export and delete my data | Both work inside the app, without contacting support |

**Target:** setup in under 2 minutes.

### 7.2 Today plan (the heart of the app)

*As a tired mother, I want a few short activities for today so that I can do something good without planning.*

| ID | Requirement | Done when |
|---|---|---|
| T1 | Home shows week, day and 3-4 activities | They match her trimester, language and interests |
| T2 | Each activity shows its length | Total for the day is 5-10 minutes |
| T3 | "Low energy today" option | It swaps in resting activities such as music or breathing |
| T4 | Swap an activity | One tap gives another of similar length |
| T5 | No repeats too soon | The same item doesn't return within 14 days unless she saves it |
| T6 | No guilt | Missed days show no broken streaks or warnings |
| T7 | Works offline | Today's plan and downloaded audio open without internet |

### 7.3 Activity types

| Type | Example | Length |
|---|---|---|
| Talk to baby | A prompt card, with a partner version | 1-3 min |
| Story | Read or listen | 3-7 min |
| Music | Ragas, instrumental, nature sounds | 5-15 min |
| Breathing and meditation | Guided audio | 3-10 min |
| Gentle yoga | Recorded, by trimester | 5-15 min |
| Food tip | Regional, vegetarian and non-vegetarian | 1 min |

- **A1:** Audio plays with the screen off and can be downloaded.
- **A2:** Yoga shows who should avoid it and asks her to check with her doctor before starting.
- **A3:** Shlokas and prayers appear only if she chose spiritual content.
- **A4:** Longer items are optional extras, outside the 5-10 minute plan.

### 7.4 Tracking and tools (free)

| ID | Requirement | Done when |
|---|---|---|
| H1 | Week-by-week guide for baby and mother | Every week has approved content, with no empty weeks |
| H2 | Kick counter | A session can be started, stopped and reviewed |
| H3 | Weight and blood pressure log | Impossible values are rejected, and history shows as a simple chart |
| H4 | Contraction timer | Shows length and gap, and works offline |
| H5 | Hospital bag checklist | She can add her own items |

### 7.5 Safety

*As a worried mother, I want clear guidance on when to call a doctor so that I don't wait too long.*

| ID | Requirement | Done when |
|---|---|---|
| S1 | Warning-sign page, reachable from Home and every health tool | It opens within two taps and works offline |
| S2 | "Contact your doctor" message for worrying entries | The medical reviewer has set and signed off every trigger and wording |
| S3 | Pause or end the pregnancy journey | Baby updates and reminders stop immediately for her **and her partner**, with gentle wording |
| S4 | Not a medical device | Stated in onboarding and on every health tool |

### 7.6 Partner, diary and reminders

| ID | Requirement | Done when |
|---|---|---|
| P1 | Invite a partner by link | Partner uses their own login on the same plan |
| P2 | Mother controls sharing | Diary and health logs are private until she shares them |
| P3 | Diary with words and photos | Entries are private, can be exported and carry into the baby stage |
| P4 | Gentle reminder at her chosen time | One a day at most, off by default, no guilt wording |

### 7.7 Payment

| ID | Requirement | Done when |
|---|---|---|
| M1 | Free plan and one paid plan | Price, contents and end date are shown before paying |
| M2 | 3-day free trial | It ends without charging her automatically |
| M3 | Restore a purchase on a new phone | Works after signing in |
| M4 | Clear refund rule | Shown before payment, with a request button in the app |

### 7.8 Content and admin

| ID | Requirement | Done when |
|---|---|---|
| C1 | Add, tag and publish without an app update | Tags cover trimester, type, length, language and spiritual or not |
| C2 | Medical approval step | Health content can't be published without a reviewer's name and date |
| C3 | Pull unsafe content quickly | Hidden from online users within 1 hour, and from offline ones when they reconnect |
| C4 | English and Hindi | No screen mixes languages |

**How much content?** Showing 4 a day with no repeat for 14 days needs about 10 items for each of 6 types in each trimester: **about 180 items, or 360 with both languages.** Spiritual content adds to this. Content may take longer than the app, so it should start in week 1.

## 8. Release 1: should have

Build these if time allows. They don't delay launch.

- One simple puzzle type, such as word search
- Affirmation cards
- Baby name shortlist
- Water reminder
- Gift a plan to someone
- Biometric lock for the app

## 9. Phase 2 features

**Start Phase 2 only when** week-4 retention and paying users are near target, and the rating is 4.2 or higher.

| Feature | What it includes | Must be true before launch |
|---|---|---|
| **iPhone app** | Same features, with Apple sign-in | Android version is stable |
| **Live yoga** | Several slots a week on Zoom, opened from the app | Qualified teacher, a backup teacher, and a plan for failed classes |
| **Weekly expert session** | One topic, questions sent in advance, recording saved | An expert booked 4 weeks ahead |
| **Move from pregnancy to baby** | One tap after birth; diary and history stay | Gentle wording for difficult births |
| **Baby trackers** | Feeding (breast, bottle, pump), sleep, diapers | Usable one-handed at night |
| **Recovery and diet charts** | Dietitian-made trimester charts; food and gentle exercise after normal or C-section birth | Separate medical approval for each |
| **Milestones** | Month-by-month guide | No "your baby is behind" wording |
| **Mother's mood check** | Short check-in with places to get help | Clinician-approved questions and an urgent-help route |
| **More languages** | Gujarati and Marathi first, then Tamil and Telugu | Full translation, not only menus |
| **Live plan** | Paid tier with live classes | Classes run on schedule for 4 weeks |

## 10. Phase 3: experts and community

- **Consultations:** lactation expert first, then dietitian, then doctor. Includes profiles, booking, payment, reminders and refunds. Requires checked credentials and legal advice on telemedicine.
- **Live Q&A** with doctors.
- **Small groups by due month,** led by moderators, with reporting, blocking and a rule against prescribing medicine.
- **Expert dashboard** for schedules and payments.

**Service rule:** publish a reply time only after meeting it for 30 days in a row.

## 11. Good to have

| Idea | Why it may help | Why it waits |
|---|---|---|
| Planning-a-pregnancy programme | Reaches women earlier; both big competitors do it | Needs its own content and medical review |
| Diary as a printed or digital book | Emotional and easy to share | Needs months of diary entries first |
| Apple Health and Android health data | Less typing | Few users may own a device |
| More puzzles and levels | Liked in BumpBrain reviews | Not the main need |
| Grandparent or family access | Fits Indian families | Privacy needs care |
| Vaccination reminders | Useful every month | Must follow an official, current schedule |
| Hospital and clinic partnerships | Trusted way to find users | Needs proof the app works |
| Books and activity kits | Extra income | Stock and delivery |
| AI question helper | Fast answers | High medical risk; only with approved sources and human review |

## 12. Business model (test)

| Plan | Price | Includes |
|---|---|---|
| **Free** | ₹0 | Week guide, health tools, safety pages, one activity a day |
| **Complete, until delivery** | ₹999-1,499 once | Full Today plan, partner, diary, downloads |
| **Complete with live classes** (Phase 2) | ₹3,999-4,999 until delivery | Adds live yoga and the weekly expert session |

- **Safety and health tools are always free.**
- Garbh Sanskar Guru charges ₹5,600 until delivery with live classes; BumpBrain lists one ₹799 purchase.
- **Example only:** 10,000 installs with 3% buying at ₹1,299 is about ₹3.9 lakh before tax, store fees and marketing.
- **Payment method:** confirm Google Play's billing rules for digital plans in India before choosing a payment company.

**Finding users:** free workshop, doctor and yoga-teacher referrals, partner invites and gift plans. Track cost per paying user from the first campaign.

## 13. Technology

Keep the current choice of Flutter and Firebase. iMumz has said it used the same.

| Need | Release 1 | Later |
|---|---|---|
| App | Flutter, already scaffolded in `mobile/` | Same |
| Sign-in, data, files | Firebase | Same |
| Content admin | Low-code tool such as Retool | Custom admin site if needed |
| Live classes | None | Zoom, then Agora or Daily.co if needed |
| Reminders | Phone notifications | n8n for expert and booking workflows |
| Quality | Automated tests on every change, crash reports | Booking and payment journeys added |

**Changes the current app needs:** Home becomes Today; Community leaves the bottom menu until Phase 3; Baby Care stays hidden until Phase 2; the consultation button comes off Home. Suggested menu: **Today, Baby, Activities, Tools, Profile.** "Baby" holds the week-by-week guide.

**Performance:** Today opens in under 3 seconds on a low-cost Android phone.

## 14. Risks

| Risk | Chance | Harm | What we do | Owner |
|---|---|---|---|---|
| **Unsafe health advice** | Medium | Very high | Named reviewer, approval step, quick removal, warning-sign pages | Medical reviewer |
| **She relies on the app instead of a doctor** | Medium | Very high | Clear wording, signposting, no diagnosis | Medical reviewer |
| **Updates continue after a loss** | Medium | Very high | Pause feature in Release 1, tested before every release | Product |
| **Health data leak** | Low | Very high | Strict access rules, encryption, small data collection, security review | Engineering |
| **Content isn't ready** | High | High | Start week 1, track weekly, cut types before cutting review | Content lead |
| **Misleading claims** | Medium | High | Approve every advert and store line against evidence | Founder |
| **Few people pay** | Medium | High | Interviews and price test before Phase 2 spending | Founder |
| **Users leave after a week** | High | High | Short plan, reminders, partner; review weekly | Product |
| **Privacy or billing rules missed** | Medium | High | Legal check before beta | Founder, lawyer |
| **Experts don't turn up** | Medium | High | Live services only in Phase 2, with backups | Operations |
| **Spiritual content alienates some families** | Medium | Medium | Opt-in, respectful review | Content lead |
| **Bigger competitors copy us** | Medium | Medium | Win on reliability, trust and simplicity | Founder |
| **Music, story or image rights** | Medium | Medium | Keep a licence record for every item | Content lead |
| **Too much scope** | High | Medium | Anything added to Release 1 replaces something | Founder |

## 15. Privacy and legal checklist

- [ ] Privacy lawyer confirms duties under India's data protection law. Rules were notified in November 2025, with main duties due in May 2027.
- [ ] Consent wording, export and deletion tested.
- [ ] Partner sharing and baby data (a child's data) reviewed.
- [ ] Rules on revealing or predicting a baby's sex confirmed, and content checked against them.
- [ ] Store health-app, billing and account-deletion rules confirmed.
- [ ] Terms, refund policy and medical disclaimer approved.

## 16. Timeline for Release 1 (proposed)

| Weeks | Work | You can see |
|---|---|---|
| 1-2 | Foundations, user interviews, medical reviewer appointed, content starts | App opens on a test phone |
| 3-5 | Onboarding, consent, content admin | Sign up and see your week and day |
| 6-10 | Today plan, activities, week guide, health tools, safety | A full day in the app |
| 11-13 | Partner, diary, reminders, payment | Two people sharing a plan |
| 14-16 | Test group, fixes, security and legal checks | 30-50 real mothers using it |
| 17 | Android launch | Live on Google Play |

This depends on content, the medical reviewer and legal checks being on time. Those are the likeliest causes of delay.

**Launch only if:** all health content is approved, S1-S4 pass, no serious bugs are open, payment and refund both work, and deletion works.

## 17. How we measure it

Record only these events: setup finished, activity started and finished, plan swapped, reminder turned on, partner joined, trial started, purchase, refund. **Never send diary text, health readings or pregnancy loss to analytics.**

## 18. Decisions needed

| # | Question | Who | Needed by |
|---|---|---|---|
| 1 | Is India first correct? | Founder | Before work starts |
| 2 | Who is the medical reviewer? | Founder | Week 2 |
| 3 | Who creates content, and what is the budget? | Founder | Week 1 |
| 4 | Is Android first acceptable? | Founder | Week 2 |
| 5 | Is optional spiritual content right for the brand? | Founder | Week 3 |
| 6 | FlutterFlow, or continue with the existing Flutter code? Recommendation: continue | Founder | Week 1 |
| 7 | Which price should we test first? | Founder | Week 10 |
| 8 | Which payment methods are allowed? | Lawyer, engineering | Week 8 |
| 9 | App name and trademark check | Founder | Week 10 |

## 19. Where the original features went

| Original feature | Now in |
|---|---|
| Phone and Google sign-in, profiling | Release 1 |
| Apple sign-in | Phase 2, with iPhone |
| Biometrics | Release 1, should have |
| Week tracker, blood pressure, weight, kicks | Release 1 |
| Garbh Sanskar, meditation, music, reading | Release 1, inside Today |
| Yoga videos | Release 1 |
| Trimester diet charts | Release 1 as food tips; full charts in Phase 2 with the dietitian |
| Sleep guidance | Release 1 as calming audio; fuller guidance later |
| Baby trackers, recovery, milestones | Phase 2 |
| Live doctor sessions | Weekly session in Phase 2; live Q&A in Phase 3 |
| Consultations and forums | Phase 3 |
| Apple Health and Google Fit | Good to have |
| Preconception (vision only) | Good to have |
