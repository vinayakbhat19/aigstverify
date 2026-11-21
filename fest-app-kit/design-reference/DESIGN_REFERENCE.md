# Signals Design Reference (source of truth)

Antigravity: the screens in this folder are the approved design. **Rebuild them exactly. Do not invent a new look.** If the app you produce does not look like these images, it is wrong.

## How to use
1. Open `index.html` in a browser to see every screen.
2. Each screen has a PNG (`png/Name.png` dark, `png/Name.light.png` light, 2x) and a standalone HTML file (`html/Name.html`). **The HTML/CSS is the exact source**: copy sizes, radii, colours, font weights, spacing and animations from it into React and React Native components.
3. Build one screen at a time. Compare your result to the PNG side by side before moving on.
4. Phone screens are 390 x 844. Laptop screens (DeskLaptop and similar) are 1280 wide.

## Non-negotiable look
- Black ground in dark mode, warm paper `#F4F1EA` in light mode.
- Colours: yellow `#FFD60A`, pink `#FF8AB8`, purple `#9B6CFF`, cyan `#22D3EE`, light blue `#8CCBFF` (signals and messages).
- Inter font, weight 800 for titles with tight tracking (-0.035em). Bungee for fest wordmarks.
- Capsule buttons, card radius 26 to 30, floating bottom nav with the active tab lifted 12 px and tilted, centre Signal coin with ping rings.
- Fest mode uses the Fiesta purple theme (`#0E0818` ground, hard offset shadows, yellow ticker).
- Skeleton shimmer for loading, never spinners.
- The Signals logo and the Splash screen are fixed. Copy them as they are.

## Screen index (in canvas order)

| Screen file | Title on canvas | Size |
|---|---|---|
| Main | Design language: Signal colours, 3D nav, motion | 1280x900 |
| Home | 1 Home: main page | 390x844 |
| EventDetail | 2 Event | 390x844 |
| SelfRegister | 3 Register by QR | 390x900 |
| MyQr | 4 QR ticket (from profile) | 390x844 |
| FestMap | 5 Map (opens from an event) | 390x844 |
| MyEvents | 6 Events tab | 390x844 |
| Account | 7 Profile | 390x844 |
| HostHub | H0 Host tab: 7 steps | 390x844 |
| HostPublish | H7 Host: publish | 390x844 |
| SignalChoose | S1 Signal button: raise or search | 390x844 |
| SignalPermission | S2 Allow location | 390x844 |
| SignalSearch | S3 Searching: signals near you | 390x844 |
| RaiseSignal | S4 Raise your signal | 390x844 |
| HomeCampus | S5 Home: SDMCET feed | 390x844 |
| Splash | A1 Splash (unchanged) | 390x844 |
| Welcome | A2 Intro page | 390x844 |
| Login | A3 Log in | 390x844 |
| About | A4 About Signals (from Home, bottom) | 390x844 |
| SignUp | B1 Sign up | 390x844 |
| Otp | B2 Enter 6-digit code | 390x844 |
| CampusVerify | B3 Join the SDMCET feed | 390x844 |
| Forgot | B4 Forgot password | 390x844 |
| ForgotSent | B5 Check your email | 390x844 |
| EditProfile | P1 Edit details | 390x844 |
| AppSettings | P2 App settings | 390x844 |
| Notifications | P3 Notifications | 390x844 |
| SignOut | P4 Sign out | 390x844 |
| DeleteAccount | P5 Delete account | 390x844 |
| HostAbout | H1 About you, the host | 390x844 |
| HostStart | H2 Let's get started | 390x844 |
| HostBasics | Step 1 Name, logo, theme | 390x844 |
| HostSchedule | Step 2 Schedule | 390x844 |
| HostTeam | Step 3 Sponsors and management | 390x844 |
| HostMember | Step 3 Add a team member | 390x844 |
| HostProgramme | Step 4 All events and attractions | 390x844 |
| HostItem | Step 4 Add a competition | 390x844 |
| HostItemShow | Step 4 Add the main concert | 390x844 |
| HostSponsor | Step 3 Add a sponsor and stall | 390x844 |
| HostMap | Step 5 Map venues and stalls | 390x844 |
| HostLook | Step 6 Look and intro | 390x844 |
| HostLive | After publish: your event is live | 390x844 |
| Chat | Private chat (from a signal) | 390x844 |
| NearbyEvents | Fests and events near you (from Home) | 390x844 |
| HostType | H1b What are you hosting? | 390x844 |
| FestQr | F0 Scan the fest QR | 390x844 |
| FestHome | M1 Fest mode: home | 390x844 |
| FestCompetitions | M2 Fest mode: events | 390x844 |
| FestShows | M3 Fest mode: stalls and shows, shows | 390x844 |
| FestStalls | M3b Fest mode: stalls and shows, stalls | 390x844 |
| CoordHome | C1 Coordinator phone: home | 390x844 |
| CoordScan | C2 Scan: in this event | 390x844 |
| CoordScanNot | C3 Scan: not in this event list | 390x844 |
| CoordList | C4 Registered list, mark present | 390x844 |
| CoordWinners | C5 Winners and end event | 390x844 |
| CoordEnded | C6 Event ended, results live | 390x844 |
| DeskLaptop | D1 Main desk (laptop): scan or search, mark paid | 1280x800 |
| DeskLedger | D2 Main desk (laptop): today's payments | 1280x800 |
| FestEnter | M0 Entering fest mode | 390x844 |
| FestMore | M1b Fest home, scrolled: concert, expo, sponsors | 390x844 |
| FestLeaderboard | M4 Fest leaderboard: all winners | 390x844 |
| FestHunt | M5 Fest treasure hunt | 390x844 |
| FestProfile | M6 Fest profile: QR and back to Signals | 390x844 |
| FestEvent | M7 Fest event: map, help, rules | 390x844 |
| FestManage | M8 Manage: host and coordinator | 390x844 |
| SignalRaised | S6 Your signal is live | 390x844 |
| SignalDetail | S7 Someone's signal | 390x844 |
| SignalMine | S8 My signals | 390x844 |
| Inbox | S9 Messages | 390x844 |
| NotifsPage | S10 Notifications | 390x844 |
| Search | S11 Search | 390x844 |
| Communities | S12 Communities (SDMCET only) | 390x844 |
| CommunityPage | S13 A community | 390x844 |
| Interests | S14 Pick interests | 390x844 |
| Permissions | S15 Allow alerts and location | 390x844 |
| Offline | S16 Offline | 390x844 |
| UpdateApp | S17 Update available | 390x844 |
| SkelHome | L1 Loading: home skeleton | 390x844 |
| SkelEvents | L2 Loading: events skeleton | 390x844 |
| SkelSignals | L3 Loading: signals near you | 390x844 |
| SlowNetwork | L4 Slow network: partly loaded | 390x844 |

## Where to find the full list of rules
See `SIGNALS_BUILD_SPEC.md` in the same kit for routes, data and backend. This file is only about how things must look.