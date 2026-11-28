# .github (MJSEC-MJU)

organization 프로필 소개 페이지용 레포입니다.

- `profile/README.md` → https://github.com/MJSEC-MJU 첫 화면에 표시됩니다.

## 올리는 방법 (권한 받은 뒤)

1. `MJSEC-MJU` 에서 **public** 레포 `.github` 생성 (이름이 정확히 `.github` 여야 함)
2. 이 폴더 내용을 push
   ```bash
   cd .github
   git init -b main
   git remote add origin https://github.com/MJSEC-MJU/.github.git
   git add . && git commit -m "Add organization profile" && git push -u origin main
   ```
3. Organization 첫 화면에서 확인

## 올리기 전 채울 것 (`TODO` 검색)

- LMS 접속 URL, 운영 중인 프론트 레포 확인
- 공식 링크(홈페이지/인스타/디스코드), 문의처
- 타임라인의 행사명/기수 보완 (Reagan, MJSEC_CTF_2025 등 설명 미정 항목)
