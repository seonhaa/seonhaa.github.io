# Trend Croll

Google Trends의 한국(KR) 급상승 검색어 RSS를 주기적으로 조회하고, 관련 뉴스 정보를 가져와 검색량 상위 항목을 출력·저장하는 Node.js 프로젝트입니다.

## 프로젝트 구조

```text
Trend_Croll/
├── trendWatcher.js          # 실행 진입점: 최초 실행 후 5초 간격으로 감시
├── package.json             # 패키지 메타데이터와 의존성
├── package-lock.json        # 의존성 잠금 파일
├── module/
│   ├── fetchRss.js          # Google Trends RSS 요청
│   ├── parseRss.js          # RSS XML 파싱, 검색어 및 관련 뉴스 추출
│   ├── newsBody.js          # Puppeteer와 Cheerio로 뉴스 본문 수집
│   ├── runWatcher.js        # 조회, 정렬, 변경 감지, 출력 및 저장 처리
│   ├── oldData.js           # 이전 결과 읽기/쓰기
│   └── top5.json            # 마지막으로 저장한 상위 결과
└── testCroll/
    ├── testCroll.js         # 별도 RSS/뉴스 크롤링 실험 스크립트
    └── top5.json            # 실험용으로 보관된 결과 데이터
```

## 동작 방식

1. `trendWatcher.js`가 `module/runWatcher.js`를 즉시 실행한 다음 5초 간격으로 다시 실행합니다.
2. `fetchRss.js`가 `https://trends.google.com/trending/rss?geo=KR`에서 한국 트렌드 RSS를 가져옵니다.
3. `parseRss.js`가 RSS 항목을 파싱하고 항목별 관련 뉴스 제목, 요약, URL을 추출합니다.
4. `newsBody.js`가 관련 뉴스 페이지를 열어 길이가 30자를 넘는 문단 중 최대 3개를 수집합니다.
5. `runWatcher.js`가 검색량을 기준으로 정렬하고 최대 5개를 골라 이전 저장 결과와 비교합니다. 내용이 달라졌을 때 콘솔에 결과를 출력하고 `module/top5.json`에 저장합니다.

## 실행 방법

Node.js와 npm이 설치된 환경에서 프로젝트 폴더로 이동해 의존성을 설치합니다.

```bash
npm install
```

감시 프로그램을 실행합니다.

```bash
node trendWatcher.js
```

`testCroll`의 독립 크롤링 스크립트를 실행하려면 다음 명령을 사용합니다.

```bash
node testCroll/testCroll.js
```

## Chrome 설정

뉴스 본문 수집은 Puppeteer가 실행하는 Chrome 브라우저에 의존합니다. 실행 중 `Could not find Chrome` 오류가 나면 프로젝트 디렉터리에서 Puppeteer 브라우저를 설치한 뒤 다시 실행하세요.

```bash
npx puppeteer browsers install chrome
```

## 참고 사항

- `package.json`에는 `start` 스크립트가 없으므로 `npm start` 대신 `node trendWatcher.js`로 실행합니다.
- 현재 `npm test` 스크립트는 테스트를 실행하지 않고 `Error: no test specified` 오류로 종료하도록 되어 있습니다.
- 감시 간격은 `trendWatcher.js`의 `setInterval(runWatcher, 5000)`에서 5초로 지정되어 있습니다.
- 결과 파일은 `module/oldData.js` 기준으로 `module/top5.json`에 저장됩니다. `testCroll/top5.json`은 별도의 실험용 데이터입니다.
- 각 뉴스 본문 요청은 최대 10초까지 기다리며, 사이트의 접근 제한이나 페이지 구조에 따라 본문을 가져오지 못할 수 있습니다.
