<div align="center">

![Header](https://capsule-render.vercel.app/api?type=rect&color=0:0d1117,100:0a2540&height=10&section=header)

```
 ███████╗ ██████╗  ██████╗     ██████╗ ███╗   ██╗██╗     ██╗███╗   ██╗███████╗
 ██╔════╝██╔═══██╗██╔════╝    ██╔═══██╗████╗  ██║██║     ██║████╗  ██║██╔════╝
 ███████╗██║   ██║██║         ██║   ██║██╔██╗ ██║██║     ██║██╔██╗ ██║█████╗
 ╚════██║██║   ██║██║         ██║   ██║██║╚██╗██║██║     ██║██║╚██╗██║██╔══╝
 ███████║╚██████╔╝╚██████╗    ╚██████╔╝██║ ╚████║███████╗██║██║ ╚████║███████╗
 ╚══════╝ ╚═════╝  ╚═════╝     ╚═════╝ ╚═╝  ╚═══╝╚══════╝╚═╝╚═╝  ╚═══╝╚══════╝
```

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=16&duration=2500&pause=800&color=71C5E8&center=true&vCenter=true&width=720&lines=%5BMONITOR%5D+Collecting+events+from+SIEM+%2F+TMS+%2F+IPS...;%5BTRIAGE%5D+Correlating+alerts+......+DONE;%5BANALYZE%5D+Packet+%26+payload+inspection+......+DONE;%5BDETECT%5D+Custom+rule+deployed+......+ACTIVE;%5BREPORT%5D+Incident+report+generated+......+OK;%5BREADY%5D+Kim+TaeHyun+%40+SOC+%E2%80%94+On+Duty+24%2F7" alt="Typing SVG" />

<br/>

![](https://img.shields.io/badge/ROLE-SOC_ANALYST-71C5E8?style=flat-square&logo=datadog&logoColor=0d1117)
![](https://img.shields.io/badge/STATUS-ON_DUTY_24%2F7-71C5E8?style=flat-square&logo=statuspage&logoColor=0d1117)
![](https://img.shields.io/badge/TEAM-SECURITY_MONITORING-0a2540?style=flat-square&logo=shield&logoColor=71C5E8)
![](https://img.shields.io/badge/NEXT-INCIDENT_RESPONSE-0a2540?style=flat-square&logo=target&logoColor=71C5E8)
![Visitors](https://komarev.com/ghpvc/?username=bird8696&label=PROFILE+ACCESS&color=71C5E8&style=flat-square)

</div>

---

```bash
$ whoami
┌─────────────────────────────────────────────────────────────┐
│  NAME     : Kim TaeHyun (김태현)                             │
│  ROLE     : SOC Analyst · 보안관제                           │
│  TEAM     : 관제 사업팀                                       │
│  FOCUS    : Event Triage · Detection Rule · Packet Analysis │
│  STACK    : Python · Wireshark · Linux · AWS · Claude API   │
│  NEXT     : Incident Response / DFIR                        │
└─────────────────────────────────────────────────────────────┘
```

---

## `[01]` SOC WORKFLOW — What I Do

```
  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐
  │ MONITOR  │ ─▶ │  TRIAGE  │ ─▶ │ ANALYZE  │ ─▶ │  DETECT  │ ─▶ │  REPORT  │
  └──────────┘    └──────────┘    └──────────┘    └──────────┘    └──────────┘
   SIEM · TMS      오탐/정탐 판별    패킷·로그·       탐지 정책·       관제 보고서
   IPS · DLP       이벤트 상관분석   악성코드 분석     룰 개발·튜닝     자동화
```

| 영역 | 내용 |
|------|------|
| 🛰️ **실시간 관제** | SIEM · TMS · IPS · DLP 이벤트 모니터링 및 1차 분석 |
| 🔍 **이벤트 분석** | 오탐/정탐 판별, 접속기록·프로그램 실행기록 등 로그 분석 |
| 📦 **패킷 분석** | pcap/pcapng 기반 트래픽 상세 분석 (EASM 점검 트래픽 등) |
| 🧬 **악성코드 분석** | 가상환경 기반 네트워크 악성코드 행위 분석 |
| 🛡️ **탐지 룰 개발** | 벤더 기본 룰과 겹치지 않는 커스텀 탐지 패턴 설계 |
| 📊 **보고 자동화** | 월간 관제 / 인프라 / 보안운영 보고서 자동화 |

---

## `[02]` ARSENAL — Tech Stack

<div align="center">

<img src="https://skillicons.dev/icons?i=py,fastapi,sklearn,aws,linux,bash,git&theme=dark" />

<br/><br/>

**`[ SECURITY OPS ]`**

![Wireshark](https://img.shields.io/badge/Wireshark-0a2540?style=for-the-badge&logo=wireshark&logoColor=71C5E8)
![SIEM](https://img.shields.io/badge/SIEM-0a2540?style=for-the-badge&logo=splunk&logoColor=71C5E8)
![IDS/IPS](https://img.shields.io/badge/IDS%2FIPS-0a2540?style=for-the-badge&logo=snort&logoColor=71C5E8)
![VirusTotal](https://img.shields.io/badge/VirusTotal-0a2540?style=for-the-badge&logo=virustotal&logoColor=71C5E8)
![Linux](https://img.shields.io/badge/Linux-0a2540?style=for-the-badge&logo=linux&logoColor=71C5E8)

**`[ AUTOMATION & AI ]`**

![Python](https://img.shields.io/badge/Python-0a2540?style=for-the-badge&logo=python&logoColor=71C5E8)
![pandas](https://img.shields.io/badge/pandas-0a2540?style=for-the-badge&logo=pandas&logoColor=71C5E8)
![FastAPI](https://img.shields.io/badge/FastAPI-0a2540?style=for-the-badge&logo=fastapi&logoColor=71C5E8)
![Claude API](https://img.shields.io/badge/Claude_API-0a2540?style=for-the-badge&logo=anthropic&logoColor=71C5E8)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0a2540?style=for-the-badge&logo=scikitlearn&logoColor=71C5E8)
![Streamlit](https://img.shields.io/badge/Streamlit-0a2540?style=for-the-badge&logo=streamlit&logoColor=71C5E8)
![AWS](https://img.shields.io/badge/AWS-0a2540?style=for-the-badge&logo=amazonaws&logoColor=71C5E8)

</div>

---

## `[03]` CASE FILES — Projects

```
[ DEPLOYED ASSETS ]
```

<table>
<tr>
<td width="50%" valign="top">

**`▶ CASE: AUTOGUARD`** `🛡️ Threat Analysis`
> 팀 프로젝트 · BE Lead

멀티 에이전트 기반 보안 위협 자동 분석 플랫폼.
VirusTotal · SafeBrowsing API · GPT-4o-mini RAG 통합.
실시간 위협 탐지 및 자동 분류 파이프라인 구축.

![Python](https://img.shields.io/badge/Python-0a2540?style=flat-square&logo=python&logoColor=71C5E8)
![FastAPI](https://img.shields.io/badge/FastAPI-0a2540?style=flat-square&logo=fastapi&logoColor=71C5E8)
![Claude API](https://img.shields.io/badge/Claude_API-0a2540?style=flat-square&logo=anthropic&logoColor=71C5E8)

</td>
<td width="50%" valign="top">

**`▶ CASE: THREAT-DASHBOARD`** `📡 Detection`
> [`bird8696/ai-security-dashboard`](https://github.com/bird8696/ai-security-dashboard)

KDD Cup 99 + RandomForest + Claude API 기반
네트워크 침입 탐지 및 관제 시각화 대시보드.

![Python](https://img.shields.io/badge/Python-0a2540?style=flat-square&logo=python&logoColor=71C5E8)
![Streamlit](https://img.shields.io/badge/Streamlit-0a2540?style=flat-square&logo=streamlit&logoColor=71C5E8)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**`▶ CASE: PHISH-DETECTOR`** `🎣 Email Threat`
> Zero-Shot 피싱 이메일 탐지

Claude AI 기반 피싱 탐지 API.
위험도 3단계 자동 분류 `LOW` `MEDIUM` `HIGH`
Swagger UI 제공.

![Python](https://img.shields.io/badge/Python-0a2540?style=flat-square&logo=python&logoColor=71C5E8)
![FastAPI](https://img.shields.io/badge/FastAPI-0a2540?style=flat-square&logo=fastapi&logoColor=71C5E8)

</td>
<td width="50%" valign="top">

**`▶ CASE: RAILTRACK`** `🚄 ML`
> [`ktx-delay-predictor.streamlit.app`](https://ktx-delay-predictor.streamlit.app)

Korail API + scikit-learn 기반 KTX 연착 예측.
GitHub Actions 자동 배포.

![Python](https://img.shields.io/badge/Python-0a2540?style=flat-square&logo=python&logoColor=71C5E8)
![scikit-learn](https://img.shields.io/badge/scikit--learn-0a2540?style=flat-square&logo=scikitlearn&logoColor=71C5E8)

</td>
</tr>
<tr>
<td width="50%" valign="top">

**`▶ CASE: INTERVIEW-AI`** `🎓 졸업 캡스톤`
> AI 면접 시뮬레이터

GPT-4 · LangChain · Web Speech API · MediaPipe
실시간 AI 면접 평가 시스템.
(담당: API 연동 및 AI 기능 구현)

![JavaScript](https://img.shields.io/badge/JavaScript-0a2540?style=flat-square&logo=javascript&logoColor=71C5E8)
![Python](https://img.shields.io/badge/Python-0a2540?style=flat-square&logo=python&logoColor=71C5E8)

</td>
<td width="50%" valign="top"></td>
</tr>
</table>

---

## `[04]` CLEARANCE — Education & Certs

```
[ ACCESS GRANTED ]
```

| 기관 | 과정 | 상태 |
|------|------|------|
| 우송대학교 | IT융합학부 · 컴퓨터정보보안 전공 | 🎓 졸업 |
| SK쉴더스 루키즈 31기 | 생성형 AI 활용 사이버보안 전문인력 양성과정 | ✅ 수료 |
| 2025 기업멤버쉽 아카데미 | SW / 콘텐츠 분야 | ✅ 수료 |
| 2024 벤처스타트업 아카데미 | SW / 콘텐츠 분야 | ✅ 수료 |

```
[ CERTIFICATIONS ]
```

![AWS](https://img.shields.io/badge/AWS_CLF--C02-CERTIFIED-71C5E8?style=flat-square&logo=amazonaws&logoColor=0d1117)
![정보처리기사](https://img.shields.io/badge/%EC%A0%95%EB%B3%B4%EC%B2%98%EB%A6%AC%EA%B8%B0%EC%82%AC-%ED%95%84%EA%B8%B0_%ED%95%A9%EA%B2%A9-0a2540?style=flat-square&logo=readdotcv&logoColor=71C5E8)
![리눅스마스터](https://img.shields.io/badge/%EB%A6%AC%EB%88%85%EC%8A%A4%EB%A7%88%EC%8A%A4%ED%84%B0_2%EA%B8%89-%ED%95%84%EA%B8%B0_%ED%95%A9%EA%B2%A9-0a2540?style=flat-square&logo=linux&logoColor=71C5E8)

<details>
<summary><b>📂 SK쉴더스 루키즈 31기 — 커리큘럼 (13/13 COMPLETE)</b></summary>

<br/>

![Progress](https://img.shields.io/badge/PROGRESS-13%2F13_MODULES_100%25-71C5E8?style=for-the-badge&logo=checkmarx&logoColor=0d1117)

- [x] `M01` Git / Notion 활용법
- [x] `M02` 생성형 AI 활용 파이썬
- [x] `M03` 머신러닝 & 딥러닝
- [x] `M04` 모듈 프로젝트 (1)
- [x] `M05` 네트워크 보안
- [x] `M06` 클라우드 보안
- [x] `M07` 애플리케이션 보안
- [x] `M08` 개인정보보호
- [x] `M09` 모듈 프로젝트 (2)
- [x] `M10` 생성형 AI를 활용한 악성코드 분석 및 대응
- [x] **`M11` 생성형 AI를 활용한 AI 보안관제 및 통합 로그 분석**
- [x] `M12` 생성형 AI를 활용한 취약점 진단 및 모의해킹
- [x] **`M13` 최종 실무 프로젝트 — SOC 보안관제**

</details>

---

## `[05]` NEXT OBJECTIVE

```
[ TRAINING QUEUE ]
 ▸ Incident Response  — 침해사고 분석 및 대응 절차
 ▸ Digital Forensics  — 윈도우/리눅스 아티팩트 분석
 ▸ Detection Eng.     — 탐지 룰 고도화 · 오탐 튜닝
 ▸ Threat Hunting     — MITRE ATT&CK 기반 위협 헌팅
```

---

## `[06]` SYSTEM METRICS

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=bird8696&show_icons=true&hide_border=true&bg_color=0d1117&title_color=71C5E8&icon_color=71C5E8&text_color=c9d1d9&ring_color=71C5E8" width="49%" />
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=bird8696&layout=compact&hide_border=true&bg_color=0d1117&title_color=71C5E8&text_color=c9d1d9" width="38%" />

<br/>

<img src="https://streak-stats.demolab.com?user=bird8696&theme=dark&background=0d1117&ring=71C5E8&fire=71C5E8&currStreakNum=71C5E8&sideNums=71C5E8&currStreakLabel=71C5E8&sideLabels=c9d1d9&dates=8b949e&border=0a2540" width="49%" />

</div>

---

## `[07]` ACTIVITY — Contribution Grid

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/bird8696/bird8696/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/bird8696/bird8696/output/github-contribution-grid-snake.svg" />
  <img alt="snake" src="https://raw.githubusercontent.com/bird8696/bird8696/output/github-contribution-grid-snake.svg" />
</picture>

</div>

---

<div align="center">

```
[ SHIFT HANDOVER ]
────────────────────────────────────────────────
  all alerts triaged · no open incidents
  analyst: bird8696 · status: standing by
────────────────────────────────────────────────
```

![Footer](https://capsule-render.vercel.app/api?type=rect&color=0:0a2540,100:0d1117&height=10&section=footer)

</div>
