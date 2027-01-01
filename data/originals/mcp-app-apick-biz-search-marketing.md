# APICK MCP Servers — one server per feature

**APICK** (https://apick.app) is a Korean data and AI API platform. This repository publishes **1134 focused MCP servers** (70 by feature + 61 for top-selling single products), so an agent connects only to what it needs. Each feature also ships as an Agent Skill (`SKILL.md`) and a Claude Code plugin.

에이픽(APICK)의 1068개 도구를 **기능별 70개 + 인기 상품별 61개 MCP 서버**로 나눠 공개합니다. 사업자조회·신분증 진위확인·OCR·택배조회·등기·부동산·차량·세무·TTS·영상 생성까지, 필요한 기능 하나만 연결하세요.

- 원격 서버: `https://apick.app/mcp/<feature>` (Streamable HTTP, `Authorization: Bearer <APICK key>`)
- 공식 MCP Registry 이름: `app.apick/<feature>`
- 모든 도구가 필요하면 통합 서버 `https://apick.app/mcp/all` ([apick-mcp](https://github.com/lead788/apick-mcp))
- 인증키: https://apick.app 가입 시 1,000포인트 무료 · `tools/list` 는 키 없이 동작
- 연동 가이드: https://apick.app/dev_guide/mcp

## Install as skills / 스킬로 설치

```bash
npx skills add lead788/apick-mcp-servers            # 전체 스킬
npx skills add lead788/apick-mcp-servers --skill apick-business-lookup
```

## Install as Claude Code plugins / 플러그인으로 설치

```
/plugin marketplace add lead788/apick-mcp-servers
/plugin install apick-business-lookup@apick
```

## Developer kits / 개발 업무별 필수 도구

ERP·사내 인트라넷처럼 만들 것이 정해져 있다면, 필요한 도구만 담은 묶음 하나를 연결하세요. MCP 서버 + 에이전트 지시문 + 스킬 + Node·Python 연동 코드가 한 세트입니다.

| 만들 것 | MCP 서버 | 도구 수 | 안내·코드 |
| --- | --- | --- | --- |
| **ERP** — ERP·ERP개발·거래처관리 | `https://apick.app/mcp/erp-toolkit` | 27 | [solutions/erp-toolkit](solutions/erp-toolkit/README.md) |
| **Intranet** — 인트라넷·그룹웨어·전자결재 | `https://apick.app/mcp/intranet-toolkit` | 33 | [solutions/intranet-toolkit](solutions/intranet-toolkit/README.md) |
| **CRM** — CRM·영업관리·리드 | `https://apick.app/mcp/crm-toolkit` | 18 | [solutions/crm-toolkit](solutions/crm-toolkit/README.md) |
| **HR** — HR·인사관리·입사서류 | `https://apick.app/mcp/hr-toolkit` | 16 | [solutions/hr-toolkit](solutions/hr-toolkit/README.md) |
| **Commerce** — 쇼핑몰·커머스·주문관리 | `https://apick.app/mcp/commerce-toolkit` | 13 | [solutions/commerce-toolkit](solutions/commerce-toolkit/README.md) |

## Features / 기능 목록

| 기능 | Registry 이름 | 도구 수 | 설명 |
| --- | --- | --- | --- |
| [Bundle Lookup](features/bundle-lookup/README.md) | `app.apick/bundle-lookup` | 8 | 사업자·입찰·차량·주소·실거래가·증빙 진위·공시를 묶음 한 번 호출로 확인합니다. 구성원마다 성공·실패가 나뉘어 돌아옵니다. |
| [Business Lookup](features/business-lookup/README.md) | `app.apick/business-lookup` | 16 | 사업자등록번호로 사업자 상태·상세를 조회하고, 벤처·통신판매 신고, 세금 증빙 진위, 입찰 제재 업체를 확인합니다. |
| [Business Search](features/business-search/README.md) | `app.apick/business-search` | 32 | 업종·지역·반경·규모·재무·연락처 조건으로 사업자를 찾고, 영업 리드·기업 분석·상권 분석 패키지와 통계를 받습니다. |
| [Corporate Disclosure](features/corporate-disclosure/README.md) | `app.apick/corporate-disclosure` | 8 | 상장·외감 법인의 공시 목록, 공시 대상 기업 개요, 재무제표와 재무 추이, 주주·임원·자사주 현황, 기업 종합 리포트, 법인 개황을 조회합니다. |
| [Public Bidding](features/public-bidding/README.md) | `app.apick/public-bidding` | 3 | 공공 입찰 공고와 낙찰 결과를 검색합니다. |
| [Real Estate Price](features/real-estate-price/README.md) | `app.apick/real-estate-price` | 12 | 아파트·주택 실거래가와 전월세, 공시지가·공시가격 추이, 상가 기준시가, 건축물 지방세 시가표준액, 토지 정보를 조회합니다. |
| [Building Register](features/building-register/README.md) | `app.apick/building-register` | 21 | 주소·지번으로 건축물대장(표제부·층별·전유부 등)을 조회하고, 건물 용도·노후·전유면적·지역지구·내진설계·소유자 일치를 예/아니오로 판정합니다. 건축물대장 등본·초본, 토지(임야)대장 등본, 지적도·임야도 등본(PDF)도 이용자 인증 없이 발급합니다. |
| [Court Auction](features/court-auction/README.md) | `app.apick/court-auction` | 23 | 법원 경매 물건 상세·목록 검색, 주소 역조회, 예상 낙찰가·통계·시세·권리관계 요약, AI 분석·입찰가 계산·대량 분석·고객 브리핑·맞춤 추천·물건 비교·수익형 투자 분석·시장 리포트와 신규·변경 피드를 조회합니다. |
| [Property Registry](features/property-registry/README.md) | `app.apick/property-registry` | 25 | 부동산·법인 등기부등본을 검색·열람·발급하고 발급 문서의 진위를 확인합니다. |
| [Real Estate Report](features/real-estate-report/README.md) | `app.apick/real-estate-report` | 3 | 필지 단위 부동산종합보고서를 작업으로 접수하고 상태 확인·PDF 로 받습니다. |
| [Vehicle Data](features/vehicle-data/README.md) | `app.apick/vehicle-data` | 15 | 차종 제원·카탈로그, 부품 적합성, 차대번호 해석, 배출가스·리콜, 통행료·전기차 충전소를 조회합니다. |
| [Vehicle History](features/vehicle-history/README.md) | `app.apick/vehicle-history` | 30 | 차량 침수·폐차 이력과 하이패스 미납 내역, 자동차등록원부 발급, 차량 소유자 일치·말소·검사유효 여부 판정을 제공합니다. |
| [Customs Code](features/customs-code/README.md) | `app.apick/customs-code` | 2 | 개인통관고유부호 조회를 휴대폰 승인 방식으로 접수하고 결과를 받습니다. |
| [Parcel Tracking](features/parcel-tracking/README.md) | `app.apick/parcel-tracking` | 2 | 택배사 30여 곳의 배송을 조회하고, 택배사를 모를 때 송장번호로 자동 판별합니다. |
| [Contact Validation](features/contact-validation/README.md) | `app.apick/contact-validation` | 4 | 이메일 유효성·위험도(일괄 포함), 전화번호 유효성, 스팸 번호 여부를 검사합니다. |
| [Korea Geo](features/korea-geo/README.md) | `app.apick/korea-geo` | 53 | 주소 검색·좌표 변환·표준화·행정코드·경계·입지 분석을 제공합니다. |
| [Korea Utilities](features/korea-utilities/README.md) | `app.apick/korea-utilities` | 3 | 공휴일·대체공휴일, iOS 앱 정보와 리뷰, 내 에이픽 계정 잔액 확인. |
| [Cash Receipt Deduction](features/cash-receipt-deduction/README.md) | `app.apick/cash-receipt-deduction` | 20 | 현금영수증 소득공제 내역을 휴대폰 승인으로 접수하고 결과를 받습니다. |
| [Income Tax Records](features/income-tax-records/README.md) | `app.apick/income-tax-records` | 26 | 종합소득세 신고 이력, 근로·사업 소득, 고용 정보, 소득 증빙 묶음을 조회합니다. |
| [Tax Certificates](features/tax-certificates/README.md) | `app.apick/tax-certificates` | 34 | 개인·사업자 세무 증빙서류(사업자 증빙 묶음, 세무 서류 묶음)를 발급·조회합니다. |
| [Pension Records](features/pension-records/README.md) | `app.apick/pension-records` | 30 | 국민연금 가입·경력·납부·수령·공제 증명서와 가입 내역을 접수·조회합니다. |
| [Driving Records](features/driving-records/README.md) | `app.apick/driving-records` | 44 | 운전면허 정보와 교통 범칙금·과태료 통합 내역을 접수·조회합니다. |
| [Health Checkup](features/health-checkup/README.md) | `app.apick/health-checkup` | 2 | 건강검진 결과 내역을 휴대폰 승인으로 접수하고 조회합니다. |
| [ID Card Verify](features/id-card-verify/README.md) | `app.apick/id-card-verify` | 10 | 주민등록증·운전면허증·여권·외국인등록증 진위를 정보 입력 또는 신분증 이미지로 확인합니다. |
| [ID Masking](features/id-masking/README.md) | `app.apick/id-masking` | 6 | 신분증 이미지의 주민등록번호 뒷자리와 개인정보를 가려 주고 실명 대조(name_rrn_auth)를 제공합니다. |
| [ID Card OCR](features/id-card-ocr/README.md) | `app.apick/id-card-ocr` | 5 | 주민등록증·운전면허증·여권·외국인등록증 이미지에서 항목을 추출합니다. |
| [Document OCR](features/document-ocr/README.md) | `app.apick/document-ocr` | 6 | 이미지 문자 인식, 사업자 서류 판독, 결제카드 사진 판독(번호 일부 가림). |
| [Bank Account](features/bank-account/README.md) | `app.apick/bank-account` | 4 | 계좌 예금주 실명 조회, 1원 인증, 은행 코드 조회. |
| [Market Rates](features/market-rates/README.md) | `app.apick/market-rates` | 19 | 환율, 국내외 대출·기준 금리, 금융지표(펀드·대출·퇴직연금·보험·공시·통계·기업 재무제표). |
| [Domain and IP](features/domain-ip/README.md) | `app.apick/domain-ip` | 32 | 도메인 DNS·WHOIS, IP 위치·평판·위험도(Tor·VPN 여부), 역방향 IP·IP 이력. |
| [Web Page Tools](features/web-page-tools/README.md) | `app.apick/web-page-tools` | 6 | 웹페이지를 HTML·Markdown 으로 가져오고, 스크린샷·텍스트 좌표 추출, URL 유사도를 비교합니다. |
| [Web Data](features/web-data/README.md) | `app.apick/web-data` | 28 | 한국형 Firecrawl·Jina 대체. 페이지를 Markdown·JSON 으로 정리하고, 사이트맵·여러 URL 일괄 처리·변경 감지·가격 추적을 제공합니다. |
| [Google Search](features/google-search/README.md) | `app.apick/google-search` | 7 | 구글 웹·이미지·뉴스·쇼핑·지도 검색, 순위 확인, 이미지 역검색. |
| [YouTube Data](features/youtube-data/README.md) | `app.apick/youtube-data` | 10 | 유튜브 검색·채널·재생목록·해시태그·댓글·자막·영상 정보·썸네일. |
| [Social Profiles](features/social-profiles/README.md) | `app.apick/social-profiles` | 6 | 인스타그램·X(트위터) 공개 프로필·게시물, 링크드인 회사·채용공고. |
| [Ecommerce Products](features/ecommerce-products/README.md) | `app.apick/ecommerce-products` | 2 | 아마존·쿠팡 상품 상세(가격·옵션·평점)를 조회합니다. |
| [Speech to Text](features/speech-to-text/README.md) | `app.apick/speech-to-text` | 1 | 음성 파일을 한국어 텍스트로 변환합니다. |
| [TTS Narration](features/tts-narration/README.md) | `app.apick/tts-narration` | 12 | 한국어 TTS 내레이션 작업(견적·생성·상태·결과·자막), 목소리 목록, 음성 변환. |
| [PDF Convert](features/pdf-convert/README.md) | `app.apick/pdf-convert` | 10 | HWP→PDF, 문서·이미지 형식 변환, 파일→Markdown, PDF↔DOCX, PDF→이미지, HTML→PDF, JSON→엑셀, PDF 병합, Base64→이미지 변환. |
| [Watermark](features/watermark/README.md) | `app.apick/watermark` | 7 | PDF·이미지에 워터마크를 넣고 읽으며, 내 파일의 이미지·PDF·동영상 워터마크를 지웁니다. |
| [Korean Forms](features/korean-forms/README.md) | `app.apick/korean-forms` | 6 | 한국 서식(계약서·신청서 등) 목록·항목·미리보기, AI 자동 채우기, 문서 생성. |
| [Document Writer](features/document-writer/README.md) | `app.apick/document-writer` | 26 | 문서 작성·수정·AI 작성·검토·첨부·PDF 다운로드와 단계형 작성 워크플로. |
| [Face Analysis](features/face-analysis/README.md) | `app.apick/face-analysis` | 4 | 얼굴 검출·유사도 비교·블러 처리, 신분증+셀프 영상 본인 확인(eKYC). |
| [Image Analysis](features/image-analysis/README.md) | `app.apick/image-analysis` | 3 | 유해 이미지 판별, 이미지 유사도, 워드클라우드 생성. |
| [Video Tools](features/video-tools/README.md) | `app.apick/video-tools` | 2 | 영상에서 MP3 음성과 대표 썸네일을 추출합니다. |
| [Family Certificates](features/family-certificates/README.md) | `app.apick/family-certificates` | 22 | 본인 간편인증 승인 후 기본증명서·가족관계증명서·혼인관계증명서·입양관계증명서(일반·상세)를 발급합니다. |
| [E-Tax Invoice](features/etax-invoice/README.md) | `app.apick/etax-invoice` | 20 | 사업자 본인 인증 후 전자세금계산서 매출·매입 내역·합계표·통계·거래처·품목을 조회하고 발급·수정·전송 상태를 확인합니다. |
| [Housing Finance](features/housing-finance/README.md) | `app.apick/housing-finance` | 12 | 본인 인증 후 주택담보대출·주택자금 보증료 미환급금·주택연금 보증잔액·대출 진행단계·모기지론 신청결과를 조회합니다. |
| [Social Insurance](features/social-insurance/README.md) | `app.apick/social-insurance` | 42 | 본인 인증 후 건강보험료 납부확인서·4대 사회보험료·고용·산재보험 부과내역·기준보수이력과 경력·대출·폐업·개인회생 증빙 묶음을 조회합니다. |
| [Civil Documents](features/civil-documents/README.md) | `app.apick/civil-documents` | 24 | 본인 인증 후 주민등록표 등본·초본, 병적증명서, 출입국 사실증명, 여권 발급 상태, 주정차 과태료 대상, 자격·확인서 진위, 전기·상수도 요금 등 민원서류를 발급·조회합니다. |
| [LLM Text](features/llm-text/README.md) | `app.apick/llm-text` | 10 | LLM 대화, 텍스트 요약, 문장 다듬기와 사용 가능한 모델 목록. |
| [Image Generation](features/image-generation/README.md) | `app.apick/image-generation` | 6 | AI 이미지 생성·편집과 대량 이미지 작업. |
| [Video Generation](features/video-generation/README.md) | `app.apick/video-generation` | 22 | AI 영상 생성 작업(접수·상태 조회)을 여러 영상 모델로 제공합니다. |
| [KB Kookmin Bank Accounts](features/bank-kb/README.md) | `app.apick/bank-kb` | 24 | 국민은행 계좌목록·거래내역 등 본인 계좌 자료를 간편인증 동의를 받아 조회합니다. |
| [IBK Accounts](features/bank-ibk/README.md) | `app.apick/bank-ibk` | 24 | 기업은행 계좌목록·거래내역 등 본인 계좌 자료를 간편인증 동의를 받아 조회합니다. |
| [Hana Bank Accounts](features/bank-hana/README.md) | `app.apick/bank-hana` | 24 | 하나은행 계좌목록·거래내역 등 본인 계좌 자료를 간편인증 동의를 받아 조회합니다. |
| [NH Nonghyup Bank Accounts](features/bank-nh/README.md) | `app.apick/bank-nh` | 28 | 농협은행 계좌목록·거래내역 등 본인 계좌 자료를 간편인증 동의를 받아 조회합니다. |
| [Shinhan Bank Accounts](features/bank-shinhan/README.md) | `app.apick/bank-shinhan` | 12 | 신한은행 계좌목록·거래내역 등 본인 계좌 자료를 간편인증 동의를 받아 조회합니다. |
| [Woori Bank Accounts](features/bank-woori/README.md) | `app.apick/bank-woori` | 16 | 우리은행 계좌목록·거래내역 등 본인 계좌 자료를 간편인증 동의를 받아 조회합니다. |
| [KB Kookmin Card Corporate Cards](features/card-kbcard/README.md) | `app.apick/card-kbcard` | 20 | KB국민카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [IBK Corporate Cards](features/card-ibk/README.md) | `app.apick/card-ibk` | 20 | IBK기업은행 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [BC Card Corporate Cards](features/card-bccard/README.md) | `app.apick/card-bccard` | 8 | BC카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Shinhan Card Corporate Cards](features/card-shinhancard/README.md) | `app.apick/card-shinhancard` | 18 | 신한카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Hana Card Corporate Cards](features/card-hanacard/README.md) | `app.apick/card-hanacard` | 18 | 하나카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Hana Bank Corporate Cards](features/card-hana/README.md) | `app.apick/card-hana` | 6 | 하나은행 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Shinhan Bank Corporate Cards](features/card-shinhan/README.md) | `app.apick/card-shinhan` | 6 | 신한은행 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Woori Bank Corporate Cards](features/card-woori/README.md) | `app.apick/card-woori` | 4 | 우리은행 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Lotte Card Corporate Cards](features/card-lottecard/README.md) | `app.apick/card-lottecard` | 18 | 롯데카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [Woori Card Corporate Cards](features/card-wooricard/README.md) | `app.apick/card-wooricard` | 18 | 우리카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [NH Nonghyup Card Corporate Cards](features/card-nhcard/README.md) | `app.apick/card-nhcard` | 18 | NH농협카드 법인카드의 카드목록·이용내역 등 자료를 동의를 받아 조회합니다. |
| [부동산 등기 열람·발급](features/registry-realestate/README.md) | `app.apick/registry-realestate` | 1 | 검색 결과의 대상을 지정하면 결제와 PDF 확보를 같은 호출에서 끝내고 PDF 를 돌려줍니다. 주소(query)로 접수하면 입력 주소와 정확히 맞는 등기부 중 맨 위 대상을 발급하므로(같은 주소에 건물이 여러 개여도 맨 위), 특정 건물·호실은 pin(부동산고유번호) 접수를 권장합니다. 최대 180초까지 걸릴 수 있습니다. 열람(view) 1300P,... |
| [오디오 텍스트 변환(STT)](features/stt/README.md) | `app.apick/stt` | 1 | 음성 파일을 텍스트로 변환합니다. MP3, WAV, WMV 파일을 지원하며, 변환된 텍스트를 JSON으로 반환합니다. |
| [계좌 예금주 실명 조회](features/account-realname/README.md) | `app.apick/account-realname` | 1 | 대한민국 은행 계좌의 예금주명을 조회합니다. 송금 전 예금주 확인 등에 사용합니다. bank_code 또는 bank_name 중 하나는 입력해야 합니다. |
| [구글 렌즈 검색(이미지로 검색)](features/google-lens-search/README.md) | `app.apick/google-lens-search` | 1 | 이미지 파일을 업로드해 해당 이미지와 관련된 웹 페이지(링크·이미지·텍스트)와 라벨을 조회합니다. 이미지 형식 파일만 허용됩니다. |
| [사업자 정보 조회](features/biz-detail/README.md) | `app.apick/biz-detail` | 1 | 사업자등록번호로 해당 사업자의 일반 현황 정보(대표자, 주소, 직원수, 설립일, 업종, 업태, 종목, 연락처, 사업자상태, 과세유형 등)를 조회합니다. 법인은 financial_info=Y 로 기업재무정보(요약재무제표·재무상태표·손익계산서)를 추가 요금 없이 함께 받을 수 있습니다. |
| [1원 인증](features/transfer-1won/README.md) | `app.apick/transfer-1won` | 1 | 대한민국 은행 계좌로 1원을 입금해 적요에 표시되는 인증코드를 반환합니다. 계좌 실소유 확인(1원 인증) 절차에 사용합니다. bank_code 또는 bank_name 중 하나는 입력해야 합니다. 입금통장메모는 자동 생성되며 응답의 입금통장메모 값으로 인증합니다. 응답을 받지 못해 다시 호출할 때는 같은 idempotency_key 를 넣으면 1원을 다... |
| [TTS 예상 요금](features/tts-jobs/README.md) | `app.apick/tts-jobs` | 6 | TTS 예상 요금 |
| [성명/주민등록번호 실명확인](features/name-rrn-auth/README.md) | `app.apick/name-rrn-auth` | 1 | 성명과 주민등록번호의 일치 여부(실명 존재 여부)를 확인합니다. name, rrn1(앞 6자리), rrn2(뒤 7자리)를 모두 입력해야 합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [차종별 차량정보 조회](features/vehicle-model-info/README.md) | `app.apick/vehicle-model-info` | 1 | 브랜드·차명·연식·등급으로 해당 차종(승용차와 오토바이·스쿠터 같은 이륜차)의 제원(배기량·연비·치수·타이어·소모품 규격 등), 사양, 등급 후보를 조회합니다. 차명 없이 부르면 브랜드·차종 목록을 돌려줍니다. 차명·등급 표기가 달라도 가장 비슷한 차종을 찾아 주며, 확신이 높으면 그 차종의 제원과 함께 추천(추천.자동선택, 추천.대안)을 알려주고 확... |
| [운전면허증 개인정보 마스킹](features/identity-document-driver-license/README.md) | `app.apick/identity-document-driver-license` | 1 | 운전면허증(주민등록번호 표기형) 이미지에서 지정 정보를 추출하고 주민등록번호 뒷자리 6자리를 마스킹한 이미지를 함께 반환합니다. PNG 또는 JPEG 이미지 파일 하나만 전달하면 되며, 마스킹된 이미지는 JSON 응답의 masked_image 필드에 base64로 포함됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [법인 등기 열람·발급](features/registry-corporate/README.md) | `app.apick/registry-corporate` | 1 | 법인등록번호로 열람·발급을 끝내고 PDF 를 돌려줍니다. 최대 180초까지 걸릴 수 있습니다. 열람(view) 1300P, 발급(issue) 1700P(PDF 전송 포함). 발급이 실패하면 같은 job_id 로 결과 조회(POST /rest/registry_jobs/:job_id/download)를 호출할 때 접수 때 차감한 금액을 환급합니다. 결과 ... |
| [부동산 등기 검색](features/registry-realestate-search/README.md) | `app.apick/registry-realestate-search` | 1 | 주소 또는 부동산고유번호로 등기부등본 열람·발급 대상을 찾습니다. 특정 대상을 발급하려면 결과 targets의 pin(부동산고유번호)을 registry_realestate_jobs_create에 전달하세요. 결과가 없어도 검색이 정상으로 끝나면 40P가 차감되고, 실패하면 0P입니다. |
| [주민등록증 개인정보 마스킹](features/identity-document-id-card/README.md) | `app.apick/identity-document-id-card` | 1 | 주민등록증 이미지에서 지정 정보를 추출하고 주민등록번호 뒷자리 6자리를 마스킹한 이미지를 함께 반환합니다. PNG 또는 JPEG 이미지 파일 하나만 전달하면 되며, 마스킹된 이미지는 JSON 응답의 masked_image 필드에 base64로 포함됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [구글 이미지 검색(키워드로 검색)](features/google-image-search/README.md) | `app.apick/google-image-search` | 1 | 특정 키워드의 구글 이미지 검색 결과(이미지 URL·게시 페이지 링크·제목)를 조회합니다. page 로 결과 페이지를 넘겨 가며 조회할 수 있습니다. |
| [외국인등록증 개인정보 마스킹](features/identity-document-residence-card/README.md) | `app.apick/identity-document-residence-card` | 1 | 외국인등록증·영주증·외국국적동포 국내거소신고증 이미지에서 지정 정보를 추출하고 등록번호 또는 거소신고번호 뒷자리 6자리를 마스킹한 이미지를 함께 반환합니다. 한 번에 신분증 한 장이 포함된 PNG 또는 JPEG 이미지만 전달해야 하며, 마스킹된 이미지는 JSON 응답의 masked_image 필드에 base64로 포함됩니다. 정보주체의 동의 등 적법한... |
| [이미지 텍스트 추출(OCR)](features/ocr-api/README.md) | `app.apick/ocr-api` | 1 | 이미지 파일에서 텍스트를 추출해 전체 텍스트(full_text)를 반환합니다. 문서 사진, 스캔 이미지, 캡처 화면 등 범용 이미지에 사용합니다. doc_type 을 주면 명함·신분증·등기부등본·영수증·세금계산서·통장·자동차등록증 등 문서 종류를 자동으로 골라 항목별로 뽑아 주고, 주민등록번호·계좌번호·카드번호는 기본으로 가립니다. 주민등록등본·가족관... |
| [벤처기업 정보조회](features/venture-biz-info/README.md) | `app.apick/venture-biz-info` | 1 | 벤처기업을 대상으로 사업자 정보, 대차대조표, 손익계산서, 투자정보, 벤처기업확인정보를 조회합니다. |
| [구글 키워드 검색](features/google-search-api/README.md) | `app.apick/google-search-api` | 1 | 특정 키워드의 구글 검색 결과(링크·제목·요약)를 조회합니다. page 로 결과 페이지를 넘겨 가며 조회할 수 있습니다. |
| [[Text] 운전면허증 진위 확인](features/identi-card2/README.md) | `app.apick/identi-card2` | 1 | 운전면허번호와 인적사항을 조회합니다. birth_y, birth_m, birth_d, name과 licen_no0~licen_no3은 필수입니다. ghost_num(식별번호)은 생략·빈값·임의 문자열 모두 허용하며 전달값을 판정에 사용하지 않습니다. rrn1, rrn2도 선택 입력입니다. 암호일련번호 자체나 실물 면허증의 위·변조 여부는 검증하지 않습... |
| [전화번호 유효성 검사](features/check-phone-valid/README.md) | `app.apick/check-phone-valid` | 1 | 전화번호 형식 검사와 통신사·회선유형 확인을 함께 제공합니다. |
| [[Image/PDF] 운전면허증 진위 확인](features/identi-card-image2/README.md) | `app.apick/identi-card-image2` | 1 | 운전면허증 이미지 또는 PDF 파일을 업로드하면 기재 정보를 자동 인식해 진위 여부를 확인합니다. 텍스트 입력 없이 파일 하나만 전달하면 됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [유튜브 영상 정보 조회](features/youtube-metadata/README.md) | `app.apick/youtube-metadata` | 1 | 유튜브 공개 영상의 제목·채널·길이·조회수·좋아요·업로드일·설명·태그·챕터·썸네일 목록을 조회합니다. |
| [유튜브 자막 다운로드](features/youtube-subtitle/README.md) | `app.apick/youtube-subtitle` | 1 | 유튜브 공개 영상의 자막을 언어별로 VTT·SRT·텍스트 파일로 내려받습니다. 제공 언어는 youtube_subtitle_list로 확인합니다. |
| [선정적인 컨텐츠(NSFW) 탐지](features/nsfw-detection/README.md) | `app.apick/nsfw-detection` | 1 | 이미지가 NSFW(폭력적·선정적) 콘텐츠인지 탐지해 nsfw_score 를 반환합니다. detail=1 입력 시 세부 판정 결과를 함께 반환합니다. |
| [WHOIS 조회](features/whois/README.md) | `app.apick/whois` | 1 | 특정 도메인 또는 IP의 WHOIS(등록·소유) 정보를 조회합니다. .kr/.한국 도메인, 국내 IP, AS번호(예: AS9318)도 조회할 수 있습니다. |
| [IP 변경 이력 조회](features/ip-history/README.md) | `app.apick/ip-history` | 1 | 도메인에 대한 IP 주소 변경 이력 정보를 조회합니다. 최상위 도메인 기준으로 조회되며 하위 도메인은 추적되지 않습니다. |
| [[Image/PDF] 주민등록증 진위 확인](features/identi-card-image1/README.md) | `app.apick/identi-card-image1` | 1 | 주민등록증 이미지 또는 PDF 파일을 업로드하면 기재 정보를 자동 인식해 진위 여부를 확인합니다. 텍스트 입력 없이 파일 하나만 전달하면 됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [[Text] 주민등록증 진위 확인](features/identi-card1/README.md) | `app.apick/identi-card1` | 1 | 주민등록증의 기재 정보를 입력해 진위 여부를 확인합니다. name, rrn1, rrn2, date 네 항목을 모두 입력해야 하며, date는 숫자만 허용됩니다(예: 20230101). 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [[Text] 외국인등록증 진위 확인](features/identi-card5/README.md) | `app.apick/identi-card5` | 1 | 외국인등록증의 기재 정보를 입력해 진위 여부를 확인합니다. rrn(외국인등록번호 13자리)과 made_date(발급일자 10자리, 예: 2020-01-01)는 필수이며, card_sn(뒷면 일련번호)은 입력 시 11자리여야 하고 2011-01-01 이후 발급된 등록증은 필수입니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [유튜브 자막 목록 조회](features/youtube-subtitle-list/README.md) | `app.apick/youtube-subtitle-list` | 1 | 유튜브 공개 영상에서 제공하는 수동 자막과 자동 생성 자막의 언어 목록을 조회합니다. |
| [[Text] 주민등록등본 진위 확인](features/identi-card4/README.md) | `app.apick/identi-card4` | 1 | 주민등록등본·초본의 문서확인번호로 진위 여부를 확인합니다. 문서확인번호를 네 구획으로 나눈 doc_num1~doc_num4(마지막 구획은 4~5자리)와 발급 종류 type(1: 온라인 발급, 2: 기타 발급)을 보냅니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [[Text] 여권 진위 확인](features/identi-card3/README.md) | `app.apick/identi-card3` | 1 | 여권의 기재 정보를 입력해 진위 여부를 확인합니다. name, pass_num, made_date, exp_date, birth_date 다섯 항목을 모두 입력해야 하며, 일자 세 항목은 숫자만 허용됩니다(예: 20230101). 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [URL을 Markdown·JSON으로 변환](features/url-to-markdown/README.md) | `app.apick/url-to-markdown` | 1 | 임의의 웹페이지에서 메뉴·광고·각주를 걷어 낸 본문을 Markdown 또는 JSON 으로 정리합니다. 문서 정리·RAG 입력 만들기에 사용합니다. |
| [스팸/광고/범죄 전화번호 조회](features/check-spam-number/README.md) | `app.apick/check-spam-number` | 1 | 스팸/광고/범죄에 사용된 전화번호인지 조회합니다. 수신 전화 필터링, 이상 거래 탐지 등에 사용합니다. |
| [도메인/IP 위치 조회](features/location/README.md) | `app.apick/location` | 1 | 도메인 또는 IP의 위치(지리 정보)를 조회합니다. 도메인을 입력하면 해당 도메인의 IP를 찾아 위치를 반환합니다. |
| [유튜브 채널 조회](features/youtube-channel/README.md) | `app.apick/youtube-channel` | 1 | 유튜브 채널의 이름·핸들·구독자 수·소개와 영상·쇼츠·라이브·재생목록 탭의 목록을 조회합니다. |
| [운전면허증 텍스트 추출(OCR)](features/ocr-identi2/README.md) | `app.apick/ocr-identi2` | 1 | 운전면허증 사진에서 이름, 면허번호, 생년월일 등 주요 정보를 추출해 구조화된 결과와 원문 텍스트(raw_text)를 반환합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [개인통관고유부호 인증 요청](features/pccc/README.md) | `app.apick/pccc` | 2 | 이름, 생년월일, 휴대전화번호와 간편인증 방식을 입력하면 해당 휴대폰으로 인증 요청이 발송되고, 응답을 기다리지 않고 tx_id 를 즉시 반환합니다. 인증 요청이 실제 발송된 접수 시점에 과금되며, 이미 대기 중인 요청을 다시 보내면 재발송 없이 기존 tx_id 를 반환하고 과금되지 않습니다. 사용자가 휴대폰에서 승인한 뒤 get_pccc 에 tx_i... |
| [부동산종합보고서 접수](features/kras-report/README.md) | `app.apick/kras-report` | 3 | 부동산종합보고서) request for a land/building lot by legal district code (bjd_code) and lot number. 법정동코드와 지번으로 토지·건물의 대장 정보를 모은 PDF 보고서 접수를 하고 100P를 예약합니다. 처리(보통 1분 이내) 뒤 kras_report_jobs_status 로 JSON 결과... |
| [법인 등기 검색](features/registry-corporate-search/README.md) | `app.apick/registry-corporate-search` | 1 | 법인등록번호·사업자등록번호 또는 상호와 관할 등기소로 법인 등기 대상을 찾습니다. 법인 설립 전에 같은 상호가 이미 등기돼 있는지 확인할 수 있습니다. 개인사업자·미등록이면 결과가 없으며, 검색이 정상으로 끝났으면 결과가 없어도 40P가 차감됩니다. |
| [법원 경매 목록 검색](features/court-auction-search/README.md) | `app.apick/court-auction-search` | 1 | 법원·용도·지역·매각기일·최저매각가격 조건으로 전국 입찰 예정 경매 물건 목록을 찾습니다. 조건은 모두 선택이며 한 번에 최대 100건(page_size), 매각기일 순입니다. 조건에 맞는 물건이 없으면 total 0 으로 응답하며 정상 조회로 과금됩니다. 사건 상세는 court_auction 으로 사건번호와 법원(courtCode)을 보내 받습니다. |
| [법원 경매 주소 역조회](features/court-auction-address/README.md) | `app.apick/court-auction-address` | 1 | 주소(도로명·지번)로 전국 법원 경매 물건을 찾습니다. 사건번호를 몰라도 사건·물건·매각기일·감정가·최저가를 확인하며, 정확 일치가 없으면 일부가 겹치는 후보를 점수순으로 돌려줍니다. |
| [법원 경매 예상 낙찰가](features/court-auction-estimate/README.md) | `app.apick/court-auction-estimate` | 1 | 감정가·최저가·유찰 횟수가 같은 용도·지역의 과거 매각 표본으로 예상 낙찰가 범위와 낙찰 확률을 계산합니다. 표본이 10건 미만이면 값을 만들지 않고 무과금 오류로 응답합니다. |
| [법원 경매 지역·용도 통계](features/court-auction-stats/README.md) | `app.apick/court-auction-stats` | 1 | 기간·지역·용도별 매각·유찰 건수, 낙찰률, 낙찰가율, 평균 유찰 횟수를 집계합니다. 매각·유찰 결과가 있는 물건만 표본으로 씁니다. |
| [법원 경매 시세 비교](features/court-auction-market/README.md) | `app.apick/court-auction-market` | 1 | 같은 시군구·유형의 최근 실거래 중위 금액과 감정가·최저가를 비교합니다. 경매 색인에 면적이 없어 총 거래금액 기준이며 면적 보정은 하지 않습니다. |
| [법원 경매 권리관계 요약](features/court-auction-rights/README.md) | `app.apick/court-auction-rights` | 1 | 배당요구·이해관계인·관련사건·기일을 읽어 공유자·지분, 배당요구, 3회 이상 유찰, 임박한 매각기일을 위험 신호로 요약합니다. 이름·상세주소는 돌려주지 않습니다. |
| [법원 경매 종합 보고서](features/court-auction-report/README.md) | `app.apick/court-auction-report` | 1 | 한 물건의 예상 낙찰가·지역 통계·시세 비교·권리관계 요약을 한 번의 호출로 묶습니다. 느린 항목이 제한 시간을 넘기면 partial=true 와 source_status 로 실패 사유를 알려 줍니다. |
| [법원 경매 입찰가 계산](features/court-auction-bid-calc/README.md) | `app.apick/court-auction-bid-calc` | 1 | 희망 수익률과 취득·보유 비용 가정을 넣어 시나리오별 손익분기 입찰가와 예상 차익을 계산합니다. 물건을 찾지 못해도 입력 금액으로 바로 계산합니다. |
| [법원 경매 대량 일괄 분석](features/court-auction-batch/README.md) | `app.apick/court-auction-batch` | 1 | 주소·사건 목록을 한 번에 보내 물건별로 예상 낙찰가 구간과 권리 위험 플래그를 받습니다. CSV 원문을 함께 돌려줍니다. |
| [법원 경매 고객 브리핑](features/court-auction-brief/README.md) | `app.apick/court-auction-brief` | 1 | 종합 보고서를 고객에게 그대로 전달할 1장 요약으로 만듭니다. 원문 서류·사진 본문은 넣지 않습니다. |
| [법원 경매 조건 맞춤 추천](features/court-auction-recommend/README.md) | `app.apick/court-auction-recommend` | 1 | 지역·용도·가격대·매각기일 조건과 투자 성향을 넣으면 후보를 점수화해 추천하고, 상위 5건의 예상 낙찰가와 입찰가 수익성을 함께 계산합니다. AI 요약을 붙입니다. |
| [법원 경매 물건 비교 분석](features/court-auction-compare/README.md) | `app.apick/court-auction-compare` | 1 | 2~5건을 예상 낙찰가·시세·입찰가 계산으로 같은 기준에서 비교하고 순위·차이·CSV를 돌려줍니다. 권리관계와 AI 요약도 선택할 수 있습니다. |
| [법원 경매 수익형 투자 분석](features/court-auction-investment/README.md) | `app.apick/court-auction-investment` | 1 | 취득가·임대료·대출 조건으로 LTV, 월 원리금, NOI, Cap Rate, 현금수익률, DSCR, IRR, 손익분기와 금리·임대료 민감도, 출구 시나리오를 계산합니다. |
| [법원 경매 시장 리포트](features/court-auction-market-report/README.md) | `app.apick/court-auction-market-report` | 1 | 지역·용도·기간별 매각률·낙찰가율·유찰 추이를 직전 동일 기간과 비교해 JSON·텍스트·HTML 리포트로 만듭니다. 상위 지역·용도와 AI 요약을 포함합니다. |
| [상가·오피스텔 기준시가](features/std-price-commercial/README.md) | `app.apick/std-price-commercial` | 1 | 주소(지번·도로명) 또는 법정동코드+번지로 기준시가(㎡당 고시가격)·전용면적·호별 기준시가·고시일자를 조회합니다. unit_no(호실 번호)를 함께 보내면 해당 호실만, 없으면 최대 50건 목록을 돌려주며, 고시되지 않은 지역은 count 0으로 응답합니다. |
| [eKYC 본인확인](features/kyc-verify/README.md) | `app.apick/kyc-verify` | 1 | 신분증 사진과 좌우로 고개를 돌린 짧은 촬영 영상(또는 사진)으로 신분증 위조·화면 캡처, 실제 사람의 움직임, 신분증 얼굴과의 일치를 한 번에 판정합니다. 촬영 세션(/rest/kyc_session) 서명이 필요합니다. |
| [유튜브 썸네일 다운로드](features/youtube-thumbnail/README.md) | `app.apick/youtube-thumbnail` | 1 | 유튜브 공개 영상의 가장 큰 썸네일 이미지를 JPG 파일로 내려받습니다. |
| [유튜브 검색](features/youtube-search/README.md) | `app.apick/youtube-search` | 1 | 키워드로 유튜브 영상·쇼츠·채널·재생목록을 검색합니다. |
| [차량 적용부품 조회](features/vehicle-parts/README.md) | `app.apick/vehicle-parts` | 1 | 제조사·차명·연식(선택)으로 그 차량에 적용되는 부품 목록을 조회합니다. 부품 분류(휠·전조등·후미등·브레이크·필터·엔진·구동·현가·조향·차체·외장)로 좁힐 수 있고, 응답에 품번·부품명·제조사와 기준 시점 참고가(최소·최대·판매처 수)가 담깁니다. 품번을 vehicle_part 에 넣으면 같은 부품의 적용 차량을 확인할 수 있습니다. 결과가 0건이어도 정상 검색으로 과금됩니다(입력 오류만 무과금). |
| [부품 품번 조회](features/vehicle-part/README.md) | `app.apick/vehicle-part` | 1 | 품번으로 부품정보(분류·부품명·제조사·참고가·판매처)와 그 부품이 맞는 적용 차량 목록(최대 200건)을 조회합니다. 하이픈·공백 표기는 자동으로 정리하고, 정확히 같은 품번이 없으면 비슷한 품번 후보를 안내합니다. 찾지 못해도 정상 검색으로 과금됩니다(입력 오류만 무과금). |
| [전자세금계산서 발급사실 확인](features/tax-invoice-third-party-check/README.md) | `app.apick/tax-invoice-third-party-check` | 1 | 제3자 발급사실 조회). 공급자 사업자등록번호·공급받는자 등록번호·승인번호·작성일자·공급가액으로 전자세금계산서·전자계산서 발급 사실을 확인합니다. 확인 결과는 verified(true 발급 사실 확인, false 발급 이력 없음)로 응답하며 원문은 돌려주지 않습니다. |
| [은행코드 조회](features/bank-code/README.md) | `app.apick/bank-code` | 1 | 대한민국 은행 코드·은행명 전체 목록을 반환합니다. transfer_1won, account_realname Tool의 bank_code 입력값을 찾을 때 사용합니다. 무료입니다. |
| [환율 조회(월평균·연평균·일별)](features/exchange-rate/README.md) | `app.apick/exchange-rate` | 1 | 원화 기준 주요 통화의 월평균·연평균 환율(month)과 일별 매매기준율(date)을 조회합니다. month 를 생략하면 지난달, date 를 생략하면 오늘이며 둘은 함께 보낼 수 없습니다. 일별은 영업일 기준이고 비영업일이면 직전 영업일 고시를 돌려주며 as_of_date 로 실제 고시일을 알립니다. JPY·IDR·VND 는 100단위(unit=100) 값입니다. |
| [대출금리 조회](features/loan-interest-rate/README.md) | `app.apick/loan-interest-rate` | 1 | 대출기간별 고정기준금리와 유통수익률을 일자별로 조회합니다. date(YYYYMMDD)를 생략하면 오늘이고, 영업일 기준이며 비영업일이면 직전 영업일 고시를 돌려주고 as_of_date 로 실제 고시일을 알립니다. 응답은 date·as_of_date·count·rates(term·rate) 입니다. |
| [국제금리 조회](features/intl-interest-rate/README.md) | `app.apick/intl-interest-rate` | 1 | Daily international interest rates (overnight RFRs such as SOFR and ESTR, term rates and CIRR) by currency and term. SOFR·ESTR·TONA 등 국제금리와 통화별 중장기 고시 금리를 일자별로 조회합니다. date(YYYYMMDD)를 생략하면 오늘이고, 영업일 기준이며 비영업일이면 직전 영업일 고시를 돌려주고 as_of_date 로 실제 고시일을 알립니다. 응답은 date·as_of_date·count·rates(currency·term·rate) 입니다. |
| [서민금융상품 목록](features/seomin-loan-products/README.md) | `app.apick/seomin-loan-products` | 1 | 서민금융 대출상품의 한도·금리·기간·상환방식·대상·제공기관을 조회합니다. |
| [펀드상품 목록](features/fund-products/README.md) | `app.apick/fund-products` | 1 | 펀드상품의 기준일·단축코드·펀드명·분류·설정일·상품구분을 조회합니다. |
| [배당·증자 공시](features/disclosure-info/README.md) | `app.apick/disclosure-info` | 1 | 기업의 배당·증자 관련 공시 내역을 조회합니다. |
| [주식발행 공시](features/stock-issuance/README.md) | `app.apick/stock-issuance` | 1 | 주식 발행 관련 공시 내역을 조회합니다. |
| [기업지배구조 공시](features/governance-disclosure/README.md) | `app.apick/governance-disclosure` | 1 | 기업지배구조 공시(개인별 보수·주주총회·미등록 집행 내역)를 조회합니다. |
| [기타 공시](features/market-other-disclosure/README.md) | `app.apick/market-other-disclosure` | 1 | 외국증권 투자·파생결합증권 중도상환율 등 기타 공시를 조회합니다. |
| [퇴직연금 상품 목록](features/retirement-pension-products/README.md) | `app.apick/retirement-pension-products` | 1 | 퇴직연금 상품의 기준일·상품명·구성 정보를 조회합니다. |
| [변액보험 상품 목록](features/variable-insurance-products/README.md) | `app.apick/variable-insurance-products` | 1 | 변액보험 상품의 기준일·상품명·구성 정보를 조회합니다. |
| [금융투자 통계](features/market-statistics/README.md) | `app.apick/market-statistics` | 1 | 신탁규모·펀드 순자산·CMA·신용잔고·증권시장 시가총액·ELS/DLS·파생상품 거래 통계를 조회합니다. |
| [파생상품 통계](features/derivative-statistics/README.md) | `app.apick/derivative-statistics` | 1 | 파생상품 금융통계 표 목록과 건수를 조회합니다. |
| [관세환율](features/trade-fx-rate/README.md) | `app.apick/trade-fx-rate` | 1 | 적용 시작일 기준 주간 관세환율을 조회합니다. |
| [전세자금대출 금리](features/rent-loan-rate/README.md) | `app.apick/rent-loan-rate` | 1 | 전세자금대출의 기준일·기관·금리 구간·콜센터 정보를 조회합니다. |
| [전세자금대출 고객 특성별 금리](features/rent-loan-rate-by-segment/README.md) | `app.apick/rent-loan-rate-by-segment` | 1 | 대출연월·CB등급·직업·주택유형·연령·소득·부채 구간별 전세자금대출 금리를 조회합니다. |
| [u-보금자리론 금리](features/u-loan-rate/README.md) | `app.apick/u-loan-rate` | 1 | Look up u-Bogeumjari mortgage loan interest rates. u-보금자리론 대출 금리 정보를 조회합니다. |
| [보금자리론 지역별 판매실적](features/mortgage-sales-by-region/README.md) | `app.apick/mortgage-sales-by-region` | 1 | 기준연월의 지역별 보금자리론 판매실적을 조회합니다. |
| [기업 재무제표](features/corp-financial-statements/README.md) | `app.apick/corp-financial-statements` | 1 | 기업의 요약 재무·손익·재무상태표를 조회합니다. |
| [[Image/PDF] 여권 진위 확인](features/identi-card-image3/README.md) | `app.apick/identi-card-image3` | 1 | 여권 인적사항면 이미지 또는 PDF 파일을 업로드하면 기재 정보를 자동 인식해 진위 여부를 확인합니다. 텍스트 입력 없이 파일 하나만 전달하면 됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [[Image/PDF] 주민등록등본 진위 확인](features/identi-card-image4/README.md) | `app.apick/identi-card-image4` | 1 | 주민등록등본 이미지 또는 PDF 파일을 업로드하면 문서확인번호 등 기재 정보를 자동 인식해 진위 여부를 확인합니다. 텍스트 입력 없이 파일 하나만 전달하면 됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [[Image/PDF] 외국인등록증 진위 확인](features/identi-card-image5/README.md) | `app.apick/identi-card-image5` | 1 | 외국인등록증 이미지 또는 PDF 파일을 업로드하면 기재 정보를 자동 인식해 진위 여부를 확인합니다. card_sn(뒷면 일련번호 11자리)은 선택 입력이며, 2011-01-01 이후 발급된 등록증은 필수입니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [개인정보 마스킹(주민등록번호)](features/hide-rrn/README.md) | `app.apick/hide-rrn` | 1 | 이미지에서 주민등록번호를 인식해 지정한 방식으로 가린 이미지를 반환합니다. 이미지 파일과 type(1: 주민등록번호 전체 가림, 2: 뒷자리 전체 가림, 3: 뒷자리 첫 숫자 제외 가림, 4: 주민등록번호와 주소 가림)을 모두 입력해야 합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [여권 개인정보 마스킹](features/identity-document-passport/README.md) | `app.apick/identity-document-passport` | 1 | 여권 인적사항면 이미지에서 지정 정보를 추출하고 여권번호 및 MRZ 영역을 마스킹한 이미지를 함께 반환합니다. MRZ 2줄이 포함되도록 촬영한 PNG 또는 JPEG 이미지 파일 하나만 전달하면 되며, 마스킹된 이미지는 JSON 응답의 masked_image 필드에 base64로 포함됩니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [사업자 서류 판독(OCR)](features/business-doc-ocr/README.md) | `app.apick/business-doc-ocr` | 1 | 사업자등록증·통신판매업 신고증·법인 등기사항증명서·인감증명서 사진에서 등록번호·상호·대표자·주소·발급일·임원을 항목별로 읽고, 등록번호 검증과 현재 사업자 상태 확인(check_status)을 함께 돌려줍니다. include_sensitive=1 이면 인감·납세증명서의 주민등록번호 원문도 돌려줍니다. 주민등록번호는 뒤 6자리를 가립니다. |
| [결제카드 판독(OCR)](features/payment-card-ocr/README.md) | `app.apick/payment-card-ocr` | 1 | 신용·체크카드 사진에서 카드번호(첫 6자리·끝 4자리만 표시)·유효기간·소유자명을 읽습니다. 카드번호 원문은 응답하거나 저장하지 않습니다. 글자를 읽지 못했거나 카드번호를 찾지 못하면 차감하지 않습니다. |
| [주민등록증 텍스트 추출(OCR)](features/ocr-identi1/README.md) | `app.apick/ocr-identi1` | 1 | 주민등록증 사진에서 이름, 주민등록번호, 주소, 발급일자 등 주요 정보를 추출해 구조화된 결과와 원문 텍스트(raw_text)를 반환합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [여권 텍스트 추출(OCR)](features/ocr-identi3/README.md) | `app.apick/ocr-identi3` | 1 | 여권 사진에서 이름, 여권번호, 발급일자, 만료일자, 생년월일 등 주요 정보를 추출해 구조화된 결과와 원문 텍스트(raw_text)를 반환합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [주민등록등본 텍스트 추출(OCR)](features/ocr-identi4/README.md) | `app.apick/ocr-identi4` | 1 | 주민등록등본 사진에서 주요 정보를 추출해 구조화된 결과와 원문 텍스트(raw_text)를 반환합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [외국인등록증 텍스트 추출(OCR)](features/ocr-identi5/README.md) | `app.apick/ocr-identi5` | 1 | 외국인등록증 사진에서 이름, 외국인등록번호, 발급일자 등 주요 정보를 추출해 구조화된 결과와 원문 텍스트(raw_text)를 반환합니다. 정보주체의 동의 등 적법한 처리 근거를 확보한 경우에만 사용하십시오. |
| [통신판매업 신고 조회](features/ecommerce-registration/README.md) | `app.apick/ecommerce-registration` | 1 | 사업자등록번호로 통신판매업 신고 이력 전부(신고번호·상호·대표자·운영상태·신고일자·신고기관·소재지)를 조회합니다. 정상영업 신고가 앞에 오며, 이력이 없으면 count 0 이고 이때도 정상 조회로 과금됩니다. |
| [부동산 실거래가 조회](features/land-rt-price/README.md) | `app.apick/land-rt-price` | 1 | 시/도·시/군/구, 부동산 유형, 년도를 지정해 부동산 실거래 이력을 조회합니다. addr1 값이 잘못되면 응답의 options 필드로 선택 가능한 지역 목록을 안내합니다. |
| [개인통관고유부호 인증 요청](features/req-pccc/README.md) | `app.apick/req-pccc` | 1 | 이름, 생년월일, 휴대전화번호와 간편인증 방식을 입력하면 해당 휴대폰으로 인증 요청이 발송되고, 응답을 기다리지 않고 tx_id 를 즉시 반환합니다. 인증 요청이 실제 발송되면 결과까지 포함한 60P 가 결제되며, 이미 대기 중인 요청을 다시 보내면 재발송 없이 기존 tx_id 를 반환하고 과금되지 않습니다. 사용자가 휴대폰에서 승인한 뒤 get_pccc 에 tx_id 를 넣어 결과를 확인하세요. |
| [개인통관고유부호 조회](features/get-pccc/README.md) | `app.apick/get-pccc` | 1 | Retrieve a Korean Personal Customs Clearance Code (PCCC) by transaction ID. req_pccc 로 받은 tx_id 를 입력하면 처리 상태를 확인합니다. 아직 승인 전이면 status 는 pending, message 는 "인증 대기중입니다." 이며 과금되지 않습니다. 승인이 끝나면 개인통관고유부호·주소와 함께 조회 완료 시각 checked_at 을 반환합니다. 요금은 req_pccc 때 결제되며, 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없습니다. 발급된 부호가 없으면 message 는 "조회된 개인통관고유부호가 없습니다." 입니다. 받은 결과는 저장하고 반복 호출하지 마세요. |
| [차량 침수차 여부 조회](features/get-car-flooding/README.md) | `app.apick/get-car-flooding` | 1 | 차대번호(VIN) 또는 차량번호로 자동차의 침수 이력 여부를 조회합니다. 중고차 구매 전 확인 등에 사용합니다. |
| [차량 폐차사고처리 여부 조회](features/get-car-scrap/README.md) | `app.apick/get-car-scrap` | 1 | 차대번호(VIN) 또는 차량번호로 폐차사고처리 여부를 조회합니다. 중고차 구매 전 확인 등에 사용합니다. |
| [차량목록 조회](features/vehicle-catalog/README.md) | `app.apick/vehicle-catalog` | 1 | 차량을 제조사·차명·연식·등급 목록으로 조회합니다. 타이어 규격이 있으면 전륜·후륜 타이어와 휠 크기를 함께 돌려줍니다. 모든 조건을 비우면 전체 차량 목록을, maker만 넣으면 그 브랜드의 모든 차량을 돌려줍니다. 한 번에 최대 10,000건이며 다음오프셋으로 이어 조회합니다. 무료 상품이라 포인트가 차감되지 않습니다. |
| [차대번호(VIN) 해석](features/vehicle-vin/README.md) | `app.apick/vehicle-vin` | 1 | Decode a 17-character VIN into manufacturer, country, model year and candidate Korean-market vehicles. 17자리 차대번호(VIN)의 제조사·제조국·연식과 제원의 후보 차량을 로컬 규칙으로 해석합니다. 후보 차량의 model·maker·modelYear 를 vehicle_parts 나 vehicle_maintenance_kit 에 그대로 넣어 이어서 조회할 수 있습니다. 결과가 0건이어도 정상 검색으로 과금됩니다(입력 오류만 무과금). |
| [정비 소모품 키트 조회](features/vehicle-maintenance-kit/README.md) | `app.apick/vehicle-maintenance-kit` | 1 | 제조사·차명·연식(또는 차대번호)으로 오일·에어·에어컨·연료 필터, 점화, 브레이크 패드·디스크, 와이퍼, 벨트를 묶어 조회합니다. 세부분류마다 최대 5개, 전체는 limit 범위에서 돌려주며 결과가 0건이어도 정상 검색으로 과금됩니다(입력 오류만 무과금). |
| [차량 부품 적용성 확인](features/vehicle-part-fit/README.md) | `app.apick/vehicle-part-fit` | 1 | 품번과 차량(차명·연식, 선택 제조사·엔진·바디·트림)을 넣으면 적합·부적합·확인불가로 판정하고 근거가 된 적용성 원문(연식 범위·엔진·바디·트림)을 돌려줍니다. 판정 결과가 나오면(적합·부적합·확인불가) 정상 검색으로 과금됩니다(입력 오류만 무과금). |
| [배출가스 인증정보 조회](features/vehicle-emission/README.md) | `app.apick/vehicle-emission` | 1 | 배출가스인증번호로 인증일·차명·제조사·제작국가·연료·배출가스차종·배기량·엔진출력·변속기·공차중량·총중량과 인증 이력을 조회합니다. 입력은 차량번호가 아니라 배출가스인증번호이며, 배출가스 등급은 제공하지 않습니다. |
| [자동차 리콜 대상 조회](features/vehicle-recall/README.md) | `app.apick/vehicle-recall` | 1 | 차량번호 또는 차대번호(VIN) 중 하나로 리콜·무상점검수리 대상 여부와 건수, 리콜별 내용·시정 기간을 조회합니다. 리콜 대상이 아니어도(recall_target=false) 정상 조회로 과금됩니다. car_no 와 vin 은 둘 중 하나만 보냅니다. |
| [하이패스 미납 여부 조회](features/hipass-unpaid/README.md) | `app.apick/hipass-unpaid` | 1 | 차량번호로 고속도로 통행료 미납 대상 여부와 미납 건수를 조회합니다. 미납이 없어도(unpaid_target=false) 정상 조회로 과금됩니다. 미납 금액·통행 내역은 제공하지 않습니다. |
| [자동차세 계산](features/vehicle-tax-calc/README.md) | `app.apick/vehicle-tax-calc` | 1 | 승용·승합·화물·특수·3륜 이하의 연간 자동차세와 지방교육세를 계산합니다. 전기·수소 승용은 배기량 없이 정액(비영업 10만원), 영업용은 차령 경감·지방교육세가 없습니다. 연납 공제·감면은 계산하지 않습니다. |
| [택배 배송조회](features/tool-parcel-tracking/README.md) | `app.apick/tool-parcel-tracking` | 1 | 택배사 코드와 운송장번호를 지정해 실시간 배송현황을 조회합니다. carrier 코드 예: cj(CJ대한통운), hanjin(한진택배), lotte(롯데택배), logen(로젠택배), epost-domestic(우체국택배) 등 — 전체 목록은 /rest/parcel_tracking_carriers(무료)에서 확인할 수 있고, 택배사를 모르면 parcel_tracking_auto Tool로 자동판별 조회하세요. |
| [택배 배송조회(자동)](features/parcel-tracking-auto/README.md) | `app.apick/parcel-tracking-auto` | 1 | 택배사 지정 없이 운송장번호만으로 택배사를 자동 판별해 실시간 배송현황을 조회합니다. 택배사를 이미 아는 경우에는 parcel_tracking Tool이 더 정확합니다. |
| [이메일 유효성 검사](features/check-email-valid/README.md) | `app.apick/check-email-valid` | 1 | 이메일 형식, MX 수신 가능 여부, 무료·일회용 메일 여부를 검사합니다. |
| [이메일 위험도 일괄 검사](features/email-risk-batch/README.md) | `app.apick/email-risk-batch` | 1 | 이메일 주소 목록을 한 번에 100건까지 받아 형식·일회용 메일·무료 메일·공용 주소 여부와 위험 등급(high·medium·low)을 돌려줍니다. 도메인 목록으로 판정하며 메일 서버 조회는 하지 않습니다. |
| [공휴일 조회](features/holiday-info/README.md) | `app.apick/holiday-info` | 1 | 해당 년월의 대한민국 공휴일 정보를 조회합니다. 영업일 계산, 일정 관리 등에 사용합니다. |
| [도로명주소 조회](features/search-juso/README.md) | `app.apick/search-juso` | 1 | 지번 또는 도로명 키워드로 도로명 주소를 검색합니다. 페이지당 10건씩 반환되며 total_count 필드로 전체 검색결과 개수를 확인할 수 있습니다. |
| [계정 정보 조회](features/info/README.md) | `app.apick/info` | 1 | 현재 인증 키에 연결된 APICK 계정의 잔여 포인트와 계정 상태 정보를 조회합니다. 무료입니다. 유료 도구는 에이픽 사이트에서 충전한 포인트로만 실행됩니다. 잔여가 부족하면 https://apick.app/charge 에서 충전하세요. 카드 자동결제를 등록하면 잔여가 기준 포인트 아래로 내려갈 때 자동 충전됩니다. |
| [입찰 기회 분석](features/bid-notice/README.md) | `app.apick/bid-notice` | 1 | 공공기관 입찰공고를 모아 예산구간·발주기관·업종 분포, 마감 임박 공고, 규모 상위 공고를 분석합니다. 응답은 summary·distribution·deadlines·largest·insights 이며 공고 원문 목록은 제공하지 않습니다. bizType 을 생략하면 용역 공고를 분석합니다. |
| [낙찰 경쟁 분석](features/bid-award/README.md) | `app.apick/bid-award` | 1 | 공공기관 낙찰 결과를 모아 평균·중위 낙찰률, 낙찰률 분포, 업체별 낙찰 점유와 집중도(HHI), 저가 낙찰 공고를 분석합니다. 응답은 summary·distribution·competitors·low_rate·insights 이며 원문 목록은 제공하지 않습니다. |
| [부정당제재 업체 조회](features/debarred-company/README.md) | `app.apick/debarred-company` | 1 | 사업자등록번호로 조회 시점에 유효한 부정당제재 여부를 확인합니다. 만료·해제 이력은 제공하지 않으며, 제재가 없으면 no_active_sanctions 로 정상 응답합니다. 응답은 business_no·checked_at·status·count·sanctions(number·name·agency·start_date·end_date·basis) 입니다. |
| [공시 이벤트 분석](features/dart-disclosure/README.md) | `app.apick/dart-disclosure` | 1 | 기업 공시를 유형별(자본변동·인수합병·소송·실적·정기공시 등)로 분류하고, 기업별 공시 밀도와 위험 공시 타임라인을 분석합니다. 응답은 summary·distribution·timeline·high_risk·insights 이며 원문 목록은 제공하지 않습니다. |
| [기업 스냅샷](features/dart-company/README.md) | `app.apick/dart-company` | 1 | 기업 개황에 최근 90일 공시 이벤트 요약과 위험 신호를 결합해 상장구분·업력·위험공시를 한 장으로 정리합니다. 응답은 company·recent_events·risk_flags·insights 이며, 최근 공시 조회가 실패하면 recent_events 는 null 입니다. |
| [재무 건전성 분석](features/dart-financials/README.md) | `app.apick/dart-financials` | 1 | 재무제표 계정에서 영업이익률·순이익률·부채비율·유동비율·ROE·ROA와 전기 대비 성장률을 계산하고 적자·과다부채 신호를 표시합니다. 응답은 summary·metrics·distribution·flags·insights 이며 계정 원문 목록은 제공하지 않습니다. |
| [재무 추이 분석](features/dart-financial-trend/README.md) | `app.apick/dart-financial-trend` | 1 | 최근 3~5년 재무제표를 읽어 연도별 주요 계정과 비율, 매출 연평균성장률, 연속 적자·매출 감소 신호를 정리합니다. 응답은 corp·summary·years·trend·flags·insights·warnings 이며 계정 원문 목록은 제공하지 않습니다. |
| [주주·임원·자사주 현황](features/dart-ownership/README.md) | `app.apick/dart-ownership` | 1 | 최대주주·특수관계인 지분, 임원 구성(등기·사외이사 수), 주식 총수와 자사주 취득·처분 현황을 기준 연도 보고서에서 정리합니다. 임원은 성명·직위·등기 구분·상근 여부·임기 만료일만 제공합니다. |
| [기업 종합 리포트](features/dart-company-report/README.md) | `app.apick/dart-company-report` | 1 | 기업 개황, 최근 90일 공시, 재무 추이, 주주·임원·자사주를 한 번에 조회해 위험 신호·확인 항목·근거 자료로 정리합니다. 재무·지배구조 조회가 실패하면 warnings 와 함께 부분 결과를 돌려주며, 조회 시점 공시 기재 기준 참고 자료입니다. |
| [기업 재무정보](features/corp-finance/README.md) | `app.apick/corp-finance` | 1 | 요약재무제표·재무상태표·손익계산서를 한 번에 조회하고 부채비율·영업이익률·ROA·ROE·전년 대비 성장률을 계산해 돌려줍니다. |
| [매매 시장 분석](features/rtms-trade/README.md) | `app.apick/rtms-trade` | 1 | 지역·월별 매매 실거래를 단지·면적대·가격대·층별로 집계해 ㎡당 중위가, 거래량, 직거래·해제 비중, 시세 이탈 거래를 분석합니다. 응답은 summary·distribution·complexes·anomalies·insights 이며 거래 원문 목록은 제공하지 않습니다. |
| [전월세 시장 분석](features/rtms-rent/README.md) | `app.apick/rtms-rent` | 1 | 지역·월별 전월세 실거래를 집계해 전세 비중, 보증금·월세 분포, 보증금 대비 연월세 비율, 갱신 계약 비중을 분석하고 같은 단지 매매가로 전세가율을 계산합니다. 응답은 summary·distribution·complexes·jeonse_ratio·insights 입니다. |
| [공시가격 추이 분석](features/public-price/README.md) | `app.apick/public-price` | 1 | Analyze Korean official property price history: yearly change rates, CAGR, trend and range. PNU의 공시가격을 여러 연도로 모아 연도별 변동률·연평균 변동률(CAGR)·추세·최고/최저를 분석합니다. 응답은 summary·series·metrics·insights 이며 priceYears 로 조회 연수(1~5, 기본 3)를 정합니다. 공동주택(apart)은 한 PNU 에 세대가 수천 개라 dongNm·hoNm 으로 동·호를 지정해야 합니다. |
| [토지 종합 분석](features/land-info/README.md) | `app.apick/land-info` | 1 | 필지의 지목·면적·용도지역·공시지가 이력·토지이동이력을 모아 공시지가 변동률·연평균 변동률·추세·규제 저촉을 분석합니다. pnu(19자리) 또는 address 중 하나가 필요하며, 분석 블록에 변동률·추세가 담깁니다. |
| [건축물대장 조회](features/bldrgst/README.md) | `app.apick/bldrgst` | 1 | Look up a Korean building register by parcel number or lot address. PNU 또는 시군구·법정동·번지로 표제부·총괄표제부·기본개요·층별개요·전유부·전유공용면적·주택가격·오수정화시설·부속지번·지역지구구역을 조회합니다. PNU(19자리) 또는 sigunguCd·bjdongCd 중 하나가 필요합니다. |
| [법원 경매 사건 조회](features/tool-court-auction/README.md) | `app.apick/tool-court-auction` | 1 | 법원 경매 사건번호와 법원(이름·코드)으로 사건 기본정보·매각기일·감정평가액·최저매각가격·진행상태를 조회합니다. 사건이 없으면 오류가 아니라 result 0·count 0 으로 응답하며, 과금되지 않습니다. |
| [법원 사건 조회](features/scourt-case/README.md) | `app.apick/scourt-case` | 1 | 법원명·사건번호·당사자명으로 사건의 일반내용(재판부·접수일·종국결과·당사자), 기일, 제출서류 접수 내역, 송달 내역, 진행내역을 조회합니다. 민사 본안, 신청(가압류·가처분), 독촉·전자독촉, 집행, 기타 사건을 지원하며, 사건이 없으면 success 0 으로 응답하고 과금되지 않습니다. |
| [법원 경매 신규·변경 피드](features/court-auction-changes/README.md) | `app.apick/court-auction-changes` | 1 | 지정한 시각(since) 이후 새로 올라오거나 매각기일·최저매각가격·매각결과가 바뀐 법원 경매 물건을 변경 기록 순서로 받습니다. 다음 호출은 응답의 next_cursor 를 보내면 중복·누락이 없습니다. 한 번에 최대 500건(limit)이며 변경이 없으면 빈 목록으로 응답하고 정상 조회로 과금됩니다. 매각·유찰 결과는 매각기일 다음날부터 최대 7일 동안만 제공됩니다. |
| [법원 경매 AI 분석](features/court-auction-ai/README.md) | `app.apick/court-auction-ai` | 1 | 한 경매 물건의 요약·주목할 점·위험 요인·확인할 일을 구조화해 돌려줍니다. 참고 정보이며 투자 권유가 아닙니다. |
| [등기·증명서 발급확인](features/registry-doc-verify/README.md) | `app.apick/registry-doc-verify` | 1 | 증명서에 인쇄된 발급확인번호(12자리)로 발급 사실과 증명서 종류·발급일·등기소를 확인합니다. kind: realestate 부동산(기본), corporate 법인, movable 동산·채권담보. 증명서 원문은 돌려주지 않습니다. |
| [주소·필지 입지 분석](features/geocode/README.md) | `app.apick/geocode` | 1 | 주소를 필지로 확정하고 PNU를 행정구역·지번 구조로 분해해 법정동·지역코드·공시지가 단가·좌표·주소 정규화 여부를 함께 돌려줍니다. addrType: parcel 지번, road 도로명, auto 자동(기본). |
| [국세 증명서 원본 확인](features/tax-cert-verify/README.md) | `app.apick/tax-cert-verify` | 1 | 증명서에 인쇄된 발급번호(14자리)와 등록번호(주민 앞 6자리·사업자 10자리)로 납세증명서·소득금액증명·사업자등록증명 등 발급 사실을 확인합니다. 확인 결과는 verified(true 발급 사실 확인, false 발급 이력 없음)로 응답하며 증명서 원문은 돌려주지 않습니다. |
| [건축물 시가표준액 조회](features/building-std-value/README.md) | `app.apick/building-std-value` | 1 | 주소 또는 PNU(19자리)로 기준연도별 건축물 시가표준액과 연면적을 조회합니다. value_status가 confirmed이면 고시된 금액, calculated이면 빠진 줄을 같은 건물의 고시된 금액으로 계산한 것, provisional이면 고시 전 열람 금액, partial이면 둘이 섞인 것, unchecked이면 빠진 줄이 있는지 확인하지 못한 것, yearly_list이면 서울 지난 연도의 공개 금액입니다. 줄마다 original_std_value(원래 금액)와 calculated_std_value(계산된 금액, 없으면 null)를 나눠 돌려주고, 고시된 금액에는 가감산율이 이미 들어 있어 층별 감산을 다시 적용하면 안 됩니다. 한 호실이 여러 줄이면 줄별 금액과 합계를 돌려주며, 자료가... |
| [부동산 거래사례 조회](features/property-trade-cases/README.md) | `app.apick/property-trade-cases` | 1 | 주소 또는 PNU와 부동산 유형(아파트·연립다세대·단독다가구·오피스텔·분양권·상업업무·토지·공장·지식산업센터)으로 기준일자 주변의 매매 거래를 같은 필지와 같은 법정동으로 나눠 돌려줍니다. 거래가 없으면 found=false 이고 과금하지 않습니다. |
| [주택 시가인정액 조회](features/house-market-value/README.md) | `app.apick/house-market-value` | 1 | 주소 또는 PNU(19자리)와 기준일자(취득일자)로 시가인정액을 조회합니다. 취득물건(소재지·전용면적·공동주택가격·고시일자)과 평가기간 내 당해·유사물건, 평가기간 외 내역을 구분해 돌려주며, 공동주택은 시가인정액 대신 유사 요건에 맞는 매매 거래를 참고 자료로 돌려줄 수 있고 이때 basis=trade_cases 이며, 자료가 없으면 오류 대신 found=false와 "자료 없음"을 돌려주고 과금하지 않습니다. |
| [주소 표준화·코드 변환](features/geo-standardize/README.md) | `app.apick/geo-standardize` | 1 | 지번·도로명 주소를 표준 표기, 법정동·행정동·지역 코드, 좌표, 우편번호로 한 번에 분해합니다. 주소 대신 19자리 필지번호를 주면 좌표 조회 없이 코드만 만듭니다. |
| [대량 주소 좌표 변환](features/geo-batch-geocode/README.md) | `app.apick/geo-batch-geocode` | 1 | 주소 목록을 중복 제거해 최대 50건까지 한 번에 좌표·필지번호·행정코드로 바꾸고 성공·실패를 요약합니다. 엑셀·DB에 쌓인 주소를 한 번에 정리할 때 씁니다. |
| [좌표→주소·행정구역](features/geo-reverse/README.md) | `app.apick/geo-reverse` | 1 | 경위도 좌표를 지번·도로명 주소, 우편번호, 법정동·행정동 코드로 바꿉니다. 지도에서 고른 지점의 주소와 행정구역을 바로 확인할 때 씁니다. |
| [주소 검색·정규화](features/geo-address-search/README.md) | `app.apick/geo-address-search` | 1 | 도로명·지번 주소를 검색해 표준 주소, 필지번호, 지역코드, 좌표로 정리합니다. 도로명과 지번 결과를 합쳐 중복을 제거합니다. |
| [장소 검색·거리 정렬](features/geo-place-search/README.md) | `app.apick/geo-place-search` | 1 | 장소명으로 검색해 분류·주소·좌표를 정리하고, 기준점이 있으면 각 결과의 거리와 방위를 계산해 가까운 순으로 정렬합니다. radius 로 반경 밖 결과를 제외합니다. |
| [행정구역 코드 조회](features/geo-admin-code/README.md) | `app.apick/geo-admin-code` | 1 | 주소나 좌표에서 시도·시군구·읍면동·행정동 이름과 법정동코드·지역코드를 뽑습니다. lawdCd 는 실거래가 조회에 쓰는 지역코드입니다. |
| [주소 동일성 판정](features/geo-compare-address/README.md) | `app.apick/geo-compare-address` | 1 | 두 주소를 각각 좌표로 바꿔 같은 필지·같은 건물인지, 거리와 유사도는 얼마인지 판정합니다. 고객·거래처 주소 중복 정리에 씁니다. |
| [좌표 거리·면적 측량](features/geo-measure/README.md) | `app.apick/geo-measure` | 1 | 좌표 목록의 구간 거리·방위·총길이와 폐합 면적·중심점·경계 상자를 계산합니다. 지도에서 그린 경로나 필지 좌표를 바로 측량할 때 씁니다. |
| [GeoJSON 면적·포함 분석](features/geo-geojson-analyze/README.md) | `app.apick/geo-geojson-analyze` | 1 | Compute area, perimeter, centroid and bounding box of GeoJSON, check whether a point is inside, and return a simplified boundary. GeoJSON 의 면적·둘레·중심점·경계 상자를 계산하고, 지정점 포함 여부와 단순화 경계를 돌려줍니다. 면적은 m²·평·km² 로 함께 제공합니다. |
| [주소 품질 진단](features/geo-address-quality/README.md) | `app.apick/geo-address-quality` | 1 | 주소 목록의 유효성·완성도를 점수와 등급으로 진단하고, 찾지 못한 주소에는 대안 후보를 최대 3건 제시합니다. 고객 주소 데이터 정제에 씁니다. |
| [주소 자동완성](features/geo-address-autocomplete/README.md) | `app.apick/geo-address-autocomplete` | 1 | 입력 중인 주소의 도로명·지번 후보를 합쳐 일치도 순으로 제안합니다. 주소 입력 화면의 자동완성에 씁니다. |
| [행정구역 경계·면적 분석](features/geo-district-boundary/README.md) | `app.apick/geo-district-boundary` | 1 | 시도·시군구·읍면동 경계를 받아 면적·둘레·중심점·경계 상자를 계산하고 단순화한 GeoJSON 을 돌려줍니다. 정점이 3000개를 넘으면 자동으로 단순화합니다. |
| [주변 생활시설 분석](features/geo-neighborhood/README.md) | `app.apick/geo-neighborhood` | 1 | 기준 주소·좌표 반경 안의 편의점·지하철역·학교·병원·약국 등을 분류별로 찾아 가까운 순서와 평균 거리로 요약합니다. 상권·입지 분석에 씁니다. |
| [입지 종합 점수](features/geo-site-score/README.md) | `app.apick/geo-site-score` | 1 | 후보지 여러 곳을 같은 기준으로 비교할 때 씁니다. |
| [주소록 중복·권역 정비](features/geo-address-cleanup/README.md) | `app.apick/geo-address-cleanup` | 1 | 여러 표기의 주소록을 지점 단위로 정리할 때 씁니다. |
| [전세·임대차 안전 점검](features/lease-safety-check/README.md) | `app.apick/lease-safety-check` | 1 | 등기부등본 텍스트와 보증금으로 안전 등급을 냅니다. pnu(19자리)를 넣으면 공시가격·건축물대장, lawd_cd(5자리)를 넣으면 최근 3개월 실거래가도 함께 조회합니다. |
| [거래처 컴플라이언스 리포트](features/counterparty-compliance-report/README.md) | `app.apick/counterparty-compliance-report` | 1 | 사업자등록번호(bizno)·기업 고유번호(corp_code)·기업명(name) 중 하나로 사업자 상태, 제재 명단 대조, 기업 개황을 한 번에 조회해 위험 등급과 근거를 돌려줍니다. 확인하지 못한 항목은 warnings에 표시합니다. |
| [현금영수증 소득공제 내역 인증 요청](features/req-cash-receipt-deduction/README.md) | `app.apick/req-cash-receipt-deduction` | 1 | 현금영수증 소득공제 내역을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_cash_receipt_deduction에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [현금영수증 소득공제 내역 결과](features/get-cash-receipt-deduction/README.md) | `app.apick/get-cash-receipt-deduction` | 1 | req_cash_receipt_deduction의 transactionId로 승인 상태와 현금영수증 소득공제 내역 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.cashReceiptDeduction에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국세 신고내역 조회 인증 요청](features/req-tax-return-history/README.md) | `app.apick/req-tax-return-history` | 1 | 국세 신고내역 조회를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_tax_return_history에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국세 신고내역 조회 결과](features/get-tax-return-history/README.md) | `app.apick/get-tax-return-history` | 1 | req_tax_return_history의 transactionId로 승인 상태와 국세 신고내역 조회 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.taxReturnHistory에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [재직·보험료 확인 인증 요청](features/req-employment/README.md) | `app.apick/req-employment` | 1 | 재직·보험료 확인을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_employment에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [재직·보험료 확인 결과](features/get-employment/README.md) | `app.apick/get-employment` | 1 | req_employment의 transactionId로 승인 상태와 재직·보험료 확인 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.employment에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [금융소득(이자·배당) 조회 인증 요청](features/req-personal-income/README.md) | `app.apick/req-personal-income` | 1 | 금융소득(이자·배당) 조회를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_personal_income에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [금융소득(이자·배당) 조회 결과](features/get-personal-income/README.md) | `app.apick/get-personal-income` | 1 | req_personal_income의 transactionId로 승인 상태와 금융소득(이자·배당) 조회 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.personalIncome에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 가입내역 조회 인증 요청](features/req-nps-join-history/README.md) | `app.apick/req-nps-join-history` | 1 | 국민연금 가입내역 조회를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_join_history에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 가입내역 조회 결과](features/get-nps-join-history/README.md) | `app.apick/get-nps-join-history` | 1 | req_nps_join_history의 transactionId로 승인 상태와 국민연금 가입내역 조회 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsJoinHistory에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 소득공제용 납부확인서 인증 요청](features/req-nps-deduction-cert/README.md) | `app.apick/req-nps-deduction-cert` | 1 | 국민연금 소득공제용 납부확인서를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_deduction_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 소득공제용 납부확인서 결과](features/get-nps-deduction-cert/README.md) | `app.apick/get-nps-deduction-cert` | 1 | req_nps_deduction_cert의 transactionId로 승인 상태와 국민연금 소득공제용 납부확인서 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsDeductionCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 경력 이력 조회 인증 요청](features/req-nps-career-history/README.md) | `app.apick/req-nps-career-history` | 1 | 국민연금 경력 이력 조회를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_career_history에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 경력 이력 조회 결과](features/get-nps-career-history/README.md) | `app.apick/get-nps-career-history` | 1 | req_nps_career_history의 transactionId로 승인 상태와 국민연금 경력 이력 조회 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsCareerHistory에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 가입자 가입증명 발급 인증 요청](features/req-nps-join-cert/README.md) | `app.apick/req-nps-join-cert` | 1 | 국민연금 가입자 가입증명 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_join_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 가입자 가입증명 발급 결과](features/get-nps-join-cert/README.md) | `app.apick/get-nps-join-cert` | 1 | req_nps_join_cert의 transactionId로 승인 상태와 국민연금 가입자 가입증명 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsJoinCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 연금산정용 가입내역 확인서 발급 인증 요청](features/req-nps-career-cert/README.md) | `app.apick/req-nps-career-cert` | 1 | 국민연금 연금산정용 가입내역 확인서 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_career_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 연금산정용 가입내역 확인서 발급 결과](features/get-nps-career-cert/README.md) | `app.apick/get-nps-career-cert` | 1 | req_nps_career_cert의 transactionId로 승인 상태와 국민연금 연금산정용 가입내역 확인서 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsCareerCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 일시금 지급내역 발급 인증 요청](features/req-nps-lump-sum-cert/README.md) | `app.apick/req-nps-lump-sum-cert` | 1 | 국민연금 일시금 지급내역 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_lump_sum_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 일시금 지급내역 발급 결과](features/get-nps-lump-sum-cert/README.md) | `app.apick/get-nps-lump-sum-cert` | 1 | req_nps_lump_sum_cert의 transactionId로 승인 상태와 국민연금 일시금 지급내역 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsLumpSumCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 개인회생 신청용 확인서 발급 인증 요청](features/req-nps-rehabilitation-cert/README.md) | `app.apick/req-nps-rehabilitation-cert` | 1 | 국민연금 개인회생 신청용 확인서 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_rehabilitation_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 개인회생 신청용 확인서 발급 결과](features/get-nps-rehabilitation-cert/README.md) | `app.apick/get-nps-rehabilitation-cert` | 1 | req_nps_rehabilitation_cert의 transactionId로 승인 상태와 국민연금 개인회생 신청용 확인서 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsRehabilitationCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 연금소득 원천징수영수증 발급 인증 요청](features/req-nps-pension-tax-cert/README.md) | `app.apick/req-nps-pension-tax-cert` | 1 | 국민연금 연금소득 원천징수영수증 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_pension_tax_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 연금소득 원천징수영수증 발급 결과](features/get-nps-pension-tax-cert/README.md) | `app.apick/get-nps-pension-tax-cert` | 1 | req_nps_pension_tax_cert의 transactionId로 승인 상태와 국민연금 연금소득 원천징수영수증 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsPensionTaxCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 수급증명서 재발급 인증 요청](features/req-nps-pension-payment-cert/README.md) | `app.apick/req-nps-pension-payment-cert` | 1 | 국민연금 수급증명서 재발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_pension_payment_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 수급증명서 재발급 결과](features/get-nps-pension-payment-cert/README.md) | `app.apick/get-nps-pension-payment-cert` | 1 | req_nps_pension_payment_cert의 transactionId로 승인 상태와 국민연금 수급증명서 재발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsPensionPaymentCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금 가입자증명서 발급 인증 요청](features/req-nps-member-cert/README.md) | `app.apick/req-nps-member-cert` | 1 | 국민연금 가입자증명서 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_member_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금 가입자증명서 발급 결과](features/get-nps-member-cert/README.md) | `app.apick/get-nps-member-cert` | 1 | req_nps_member_cert의 transactionId로 승인 상태와 국민연금 가입자증명서 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsMemberCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금보험료 납부확인서 발급 인증 요청](features/req-nps-paid-cert/README.md) | `app.apick/req-nps-paid-cert` | 1 | 국민연금보험료 납부확인서 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_paid_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금보험료 납부확인서 발급 결과](features/get-nps-paid-cert/README.md) | `app.apick/get-nps-paid-cert` | 1 | req_nps_paid_cert의 transactionId로 승인 상태와 국민연금보험료 납부확인서 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsPaidCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국민연금보험료 미납증명 발급 인증 요청](features/req-nps-contribution-unpaid-cert/README.md) | `app.apick/req-nps-contribution-unpaid-cert` | 1 | 국민연금보험료 미납증명 발급을 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_nps_contribution_unpaid_cert에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국민연금보험료 미납증명 발급 결과](features/get-nps-contribution-unpaid-cert/README.md) | `app.apick/get-nps-contribution-unpaid-cert` | 1 | req_nps_contribution_unpaid_cert의 transactionId로 승인 상태와 국민연금보험료 미납증명 발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.npsContributionUnpaidCert에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [운전면허 조회 인증 요청](features/req-driving-license/README.md) | `app.apick/req-driving-license` | 1 | 운전면허 조회를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_driving_license에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [운전면허 조회 결과](features/get-driving-license/README.md) | `app.apick/get-driving-license` | 1 | req_driving_license의 transactionId로 승인 상태와 운전면허 조회 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.drivingLicense에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [국가 건강검진 결과 조회 인증 요청](features/req-health-checkup/README.md) | `app.apick/req-health-checkup` | 1 | 국가 건강검진 결과 조회를 위한 본인 간편인증을 요청합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_health_checkup에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [국가 건강검진 결과 조회 결과](features/get-health-checkup/README.md) | `app.apick/get-health-checkup` | 1 | req_health_checkup의 transactionId로 승인 상태와 국가 건강검진 결과 조회 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 result.healthCheckup에 있으며 결과를 받은 뒤 다시 조회하면 RESULT_EXPIRED가 반환되며 새 인증 접수가 필요합니다. |
| [소득 증빙서류 통합발급 인증 요청](features/req-income-cert-bundle/README.md) | `app.apick/req-income-cert-bundle` | 1 | 소득 증빙서류 통합발급을 위한 본인 간편인증을 요청합니다. 승인 한 번으로 담긴 증명 2종을 차례로 발급합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_income_cert_bundle에 transactionId를 전달하세요. 승인 대기 중 인증 요청을 반복하거나 자동 승인하지 마세요. |
| [소득 증빙서류 통합발급 결과](features/get-income-cert-bundle/README.md) | `app.apick/get-income-cert-bundle` | 1 | req_income_cert_bundle의 transactionId로 승인 상태와 소득 증빙서류 통합발급 결과를 조회합니다. AUTH_WAITING이면 휴대폰 승인을 기다리고 COLLECTING이면 잠시 후 같은 ID로 조회하세요. 요금은 접수 때 결제되었고 결과는 1회만 전달하고 바로 삭제해 재다운로드할 수 없으므로 받은 결과를 바로 저장하고 반복 호출하지 마세요. resultAvailable과 status, errorCode를 확인하세요. 결과는 증명마다 result.incomeAmountCert·result.pensionCreditCert에 따로 있습니다. 일부만 발급되면 status가 PARTIAL_SUCCESS이며 결과 단가는 그대로 청구되고, 결과를 받은 뒤 다시 조회하면... |
| [사업자 증빙서류 통합발급 인증 요청](features/req-business-cert-bundle/README.md) | `app.apick/req-business-cert-bundle` | 1 | 사업자 증빙서류 통합발급을 위한 본인 간편인증을 요청합니다. 승인 한 번으로 담긴 증명 3종을 차례로 발급합니다. 휴대폰 알림 발송과 접수 과금이 발생하므로 사용자 확인 후 호출하세요. transactionId와 status를 반환하면 휴대폰 승인을 안내하고, 승인 후 get_business_cert_