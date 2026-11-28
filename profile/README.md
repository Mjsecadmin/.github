<div align="center">

# 🛡️ MJSEC

**명지대학교 자연캠퍼스 해킹·보안 동아리**

CTF · 워게임 · 웹/시스템 보안 스터디 · 직접 만든 플랫폼

</div>

---

## 👋 소개

**MJSEC**은 명지대학교 자연캠퍼스의 정보보안 동아리입니다.
CTF 대회 출제·운영, 신입부원 입부문제, 보안 스터디, 그리고 동아리 운영에 쓰는 서비스(LMS, CTF 플랫폼 등)를 직접 개발합니다.

이 organization에는 레포지토리가 많아서, 아래에 **분야별 / 시간순**으로 정리해 두었습니다.

> 🔗 공식 링크
> - 신입 모집 사이트 : https://recruit.mjsec.kr/
> - LMS : <!-- TODO: LMS 접속 URL --> _(추가 예정)_
> <!-- TODO: 홈페이지 / 인스타그램 / 디스코드 초대 등 -->

## 🧭 한눈에 보기

| 분야 | 한 줄 설명 | 바로가기 |
| --- | --- | --- |
| 🏫 **LMS** | 동아리 학습·운영 관리 시스템 (백엔드 + 프론트) | [아래 ↓](#-lms--동아리-학습관리-시스템) |
| 🚩 **CTF 플랫폼** | CTFd 대신 직접 개발한 대회 웹사이트 | [아래 ↓](#-ctf--대회-플랫폼) |
| 🧩 **CTF / 워게임 문제** | 대회·워게임 출제 문제 모음 | [아래 ↓](#-ctf--출제-문제) |
| 🆕 **신입 모집** | 신입부원 모집 문제 소스코드 | [아래 ↓](#-신입부원-모집) |
| 🧮 **BOJ 대회** | 백준 기반 프로그래밍 대회 사이트 | [아래 ↓](#-boj--알고리즘-대회) |
| 🔬 **스터디 / 프로젝트** | 랜섬웨어, 캡차 우회, K8s 방어 등 | [아래 ↓](#-스터디--프로젝트) |

---

## 🏫 LMS — 동아리 학습관리 시스템

명지대 해킹동아리 LMS. **백엔드 1개 + 프론트 2개** 레포로 구성됩니다.

```text
          ┌────────────────────────┐
 사용자 ─▶│  프론트엔드 (React/Vite) │
          │  MJSEC_LMS_FRONT_LMS   │  ← 현재 배포용 프론트 (Docker + Nginx)
          │  MJSEC_LMS_FRONT       │  ← 초기 모노레포 (디자인/분석 자료 + mjsec-frontend, lms-web)
          └───────────┬────────────┘
                      │ REST API
          ┌───────────▼────────────┐
          │  MJSEC_LMS_BACK        │  Spring Boot 3.3 · JPA · Security · Redis · Mail
          └────────────────────────┘
```

| 레포 | 역할 | 스택 |
| --- | --- | --- |
| [MJSEC_LMS_BACK](https://github.com/MJSEC-MJU/MJSEC_LMS_BACK) | LMS 백엔드 API 서버 | Java, Spring Boot, JPA, Spring Security, Redis |
| [MJSEC_LMS_FRONT_LMS](https://github.com/MJSEC-MJU/MJSEC_LMS_FRONT_LMS) | LMS 웹 프론트엔드 (배포용, Dockerfile/Nginx 포함) | React, Vite, TipTap/TinyMCE |
| [MJSEC_LMS_FRONT](https://github.com/MJSEC-MJU/MJSEC_LMS_FRONT) | 프론트 초기 작업 모노레포 (디자인·분석 자료 포함) | JavaScript |

<!-- TODO: 어떤 프론트 레포가 현재 운영 중인지 확인 후 "(현재 운영)" 표기 정리 -->

---

## 🚩 CTF — 대회 플랫폼

CTFd를 쓰지 않고 **직접 개발한** CTF 웹사이트들입니다. (세대별로 스택이 다릅니다)

| 세대 | 레포 | 설명 | 스택 |
| --- | --- | --- | --- |
| 1세대 | [MJSEC_CTF_CHALLENGE](https://github.com/MJSEC-MJU/MJSEC_CTF_CHALLENGE) | 다이나믹 스코어링, 실시간 리더보드, 팀 관리 | Django, SQLite, Docker, Nginx |
| 2세대 | [MSG_CTF_WEB](https://github.com/MJSEC-MJU/MSG_CTF_WEB) | MSG CTF 프론트엔드 | React |
| 2세대 | [MSG_CTF_BACK](https://github.com/MJSEC-MJU/MSG_CTF_BACK) | MSG CTF 백엔드 | Spring Boot, MySQL, Redis |
| 2세대 | [MSG_DISCORDBOT](https://github.com/MJSEC-MJU/MSG_DISCORDBOT) | 대회 연동 디스코드 봇 | Python |

---

## 🧩 CTF — 출제 문제

| 레포 | 설명 |
| --- | --- |
| [MJSEC_CTF](https://github.com/MJSEC-MJU/MJSEC_CTF) | CTF 실습 저장소 (초창기) |
| [CTF_XSS](https://github.com/MJSEC-MJU/CTF_XSS) | XSS 실습/문제 서버 |
| [MSG_CTF_PROBLEM](https://github.com/MJSEC-MJU/MSG_CTF_PROBLEM) | MSG CTF 출제 문제 (WEB / Crypto / Reversing) |
| [MJSEC_CTF_2025](https://github.com/MJSEC-MJU/MJSEC_CTF_2025) | 2025 CTF 관련 저장소 |
| [MSG_CTF_WARGAME](https://github.com/MJSEC-MJU/MSG_CTF_WARGAME) | 2025-11-09 워게임 출제 문제 (MISC / FOR / WEB / REV / SIG) |
| [MJSEC-WARGAME-Forge](https://github.com/MJSEC-MJU/MJSEC-WARGAME-Forge) | 워게임 관련 저장소 _(준비 중, 현재 비어 있음)_ |

---

## 🆕 신입부원 모집

| 레포 | 설명 | 링크 |
| --- | --- | --- |
| [welcome_mjsec](https://github.com/MJSEC-MJU/welcome_mjsec) | 신입 모집 문제 모음 (WEB / Reversing / Forensic / PWN) + 멤버십 사이트 | |
| [Welcome_MJSEC-3rd](https://github.com/MJSEC-MJU/Welcome_MJSEC-3rd) | **3기** 신입부원 모집 문제 소스코드 (Flask) | |
| [MJSEC-Recruit-4](https://github.com/MJSEC-MJU/MJSEC-Recruit-4) | **4기** 입부문제 (수박게임 10,000점 도전) | [recruit.mjsec.kr](https://recruit.mjsec.kr/) |

---

## 🧮 BOJ — 알고리즘 대회

| 레포 | 설명 |
| --- | --- |
| [MJSEC_BOJ](https://github.com/MJSEC-MJU/MJSEC_BOJ) | 백준(solved.ac API) 기반 프로그래밍 대회 웹사이트 (Django) |
| [MJSEC-BOJ-Contest-3rd](https://github.com/MJSEC-MJU/MJSEC-BOJ-Contest-3rd) | 제3회 MJSEC BOJ Contest |

---

## 🔬 스터디 / 프로젝트

| 레포 | 설명 | 링크 |
| --- | --- | --- |
| [MJSEC-Ransomware](https://github.com/MJSEC-MJU/MJSEC-Ransomware) | 랜섬웨어 스터디 | |
| [breakrecapcha_v2](https://github.com/MJSEC-MJU/breakrecapcha_v2) | Selenium + YOLOv8 기반 캡차 자동 해결 도구 | |
| [Reagan](https://github.com/MJSEC-MJU/Reagan) | breakrecapcha_v2 연계 서비스 | [Reagan.mjsec.kr](https://Reagan.mjsec.kr) |
| [ELDEN_RING](https://github.com/MJSEC-MJU/ELDEN_RING) | Kubernetes 기반 AI 대 AI 능동 방어·시큐어코딩 시스템 (K8s · Istio · Falco · Grafana) | |

---

## 🗓️ 타임라인

> 레포 생성일 기준입니다. 분기·행사명은 확인 후 보완해 주세요.

### 2024
| 시기 | 레포 | 내용 |
| --- | --- | --- |
| 2024.07 | MJSEC_CTF, MJSEC_CTF_CHALLENGE | 자체 CTF 실습 저장소 / 자체 CTF 사이트(Django) |
| 2024.08 | MJSEC_BOJ | 백준 대회 사이트 |
| 2024.09 | CTF_XSS | XSS 실습 |

### 2025
| 시기 | 레포 | 내용 |
| --- | --- | --- |
| 2025.01 | MSG_CTF_WEB / BACK / PROBLEM / DISCORDBOT | **MSG CTF** 플랫폼(React+Spring)·문제·디스코드 봇 |
| 2025.03 | Reagan | |
| 2025.05 | welcome_mjsec | 신입 모집 문제 |
| 2025.06 | breakrecapcha_v2, MJSEC_CTF_2025 | 캡차 우회 도구 / 2025 CTF |
| 2025.07 | MJSEC_LMS_BACK, MJSEC_LMS_FRONT, MJSEC-Ransomware | **LMS 개발 시작** / 랜섬웨어 스터디 |
| 2025.08 | Welcome_MJSEC-3rd, MJSEC_LMS_FRONT_LMS | 3기 신입 모집 / LMS 프론트 분리 |
| 2025.11 | MJSEC-BOJ-Contest-3rd, MSG_CTF_WARGAME | BOJ 대회 / 11/09 워게임 |

### 2026
| 시기 | 레포 | 내용 |
| --- | --- | --- |
| 2026.01 | MJSEC-Recruit-4 | 4기 입부문제 |
| 2026.03 | ELDEN_RING | K8s 기반 능동 방어 프로젝트 |
| 2026.05 | MJSEC-WARGAME-Forge | 워게임 (준비 중) |

---

## 🤝 참여하기

- 신입부원 모집: https://recruit.mjsec.kr/
- 문의: <!-- TODO: 이메일 / 오픈채팅 / 인스타 -->

<div align="center">
<sub>© MJSEC — Myongji University Hacking Club</sub>
</div>
