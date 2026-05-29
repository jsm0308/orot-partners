# OROT PARTNERS — 비서실 소개 사이트

한 사람의 판단을 위한 사설 자문단(비서 조직)을 소개하는 정적 웹사이트입니다.
컨설팅 회사 스타일의 메인 페이지 + 부서별 페이지로 구성됩니다.

## 구조

```
index.html               메인 (정체성 선언 + 비서실장 + 부서 진입)
decision-council.html    의사결정 부서 (전문가 5인)
report-review.html       보고서 검수부 (전문가 4인)
coaching.html            코치진 (전문가 4인)
css/style.css            디자인 시스템
css/site.js              내비게이션 · 스크롤 인터랙션
assets/illustrations/    인물 일러스트 14종 (통일된 스타일)
```

빌드 과정이 없는 순수 정적 사이트입니다.

## 로컬 미리보기

```bash
python -m http.server 8000
# http://localhost:8000 접속
```

## 배포 (GitHub Pages)

`main` 브랜치에 push하면 `.github/workflows/deploy.yml`이 자동으로 GitHub Pages에 배포합니다.

```bash
# 내용 수정 후
git add .
git commit -m "update site"
git push
```

push 후 1~2분 내 사이트가 갱신됩니다. 배포 상태는 GitHub repo의 **Actions** 탭에서 확인할 수 있습니다.
