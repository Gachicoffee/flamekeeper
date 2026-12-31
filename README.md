<a href="https://buymeacoffee.com/gachicoffee"><img src="assets/support-en.png" width="84" align="right" alt="Support on Buy Me a Coffee"></a><a href="https://www.gachicoffee.com/shop_view/?idx=297"><img src="assets/support-ko.png" width="84" align="right" alt="후원하기 (가치커피 자사몰)"></a><img src="docs/img/icon.svg" width="72" alt="">

# FLAMEKEEPER

[한국어](#한국어) · [English](#english) · [日本語](README.ja.md) · [中文](README.zh-CN.md)

![로스팅 도우미, RoR 예상 곡선, 로스팅 분석, 재고, 납품처·주문, AI 도우미 화면 / Roasting assistant, RoR forecast, roast analysis, stock, orders, and AI chat](assets/cover.png)

## 한국어

로스팅을 기록하고 재고, 납품처와 주문, 원가, 품질까지 한곳에서 관리하는 무료 Windows 프로그램입니다. 여수에서 커피를 볶는 가치커피가 만들고 직접 씁니다.

**[설치 파일 받기](https://github.com/Gachicoffee/flamekeeper/releases/latest)** · **[사용 설명서](https://gachicoffee.github.io/flamekeeper/)** · **[업데이트 내역](https://github.com/Gachicoffee/flamekeeper/releases)** · **[후원하기](https://www.gachicoffee.com/shop_view/?idx=297)**

### 하는 일

[볶기](#볶기) · [기록과 분석](#기록과-분석) · [생두와 재고](#생두와-재고) · [주문과 입금](#주문과-입금) · [원가와 가격표](#원가와-가격표) · [품질과 위생](#품질과-위생) · [AI와 연결](#ai와-연결) · [쓰기 편하게](#쓰기-편하게)

#### 볶기

<img src="docs/img/t1.png" width="760" alt="볶는 중인 화면. 왼쪽에 온도 그래프, 오른쪽에 가스 값과 기록이 있다">

| | |
|---|---|
| **온도 기록** | BT, ET, RoR을 실시간으로 그립니다. 투입, TP, 드라이엔드, 배출은 온도를 보고 자동으로 찍습니다. 1차 크랙은 들릴 때 누르거나, 정한 온도에서 자동으로 찍습니다. |
| **레퍼런스** | 잘 나온 배치를 점선으로 깔고, 지금 몇 도 낮고 몇 초 늦은지 숫자로 알려 줍니다. 점을 끌어 곡선을 고치고 V2, V3으로 따로 저장합니다. |
| **RoR 예상 곡선** | 지금 화력을 유지하면 온도와 RoR이 어디로 갈지 점선으로 보여 줍니다. 참고용입니다. |
| **로스팅 도우미** | 드라이엔드, 1차 크랙, 배출이 올 때를 미리 알려 줍니다. 정한 온도나 시각에 소리로도 알립니다. 알림음은 20개입니다. |
| **배치 사이 안내** | 배출하면 냉각, 유지, 재가열 순서로 다음 투입까지 맞출 가스를 알려 줍니다. |
| **예열과 체프통** | 예열 시간이 다 되면 알리고, 정한 배치 수마다 체프통을 비우라고 알립니다. |
| **시뮬레이션** | 지난 배치를 골라 투입량, 온도, 화력을 바꾸면 곡선이 어떻게 달라질지 미리 그립니다. 그 계획으로 바로 로스팅을 준비합니다. 결과는 어림값입니다. |
| **꺼졌을 때** | 볶는 중에 PC가 꺼져도, 다시 켜면 그때까지 읽은 기록을 되살립니다. |

#### 기록과 분석

<img src="docs/img/g1.png" width="760" alt="배치 목록. 위에 요약이 있고 배치마다 감량률이 점으로 나온다. 지어낸 예시 자료">

| | |
|---|---|
| **배치 기록** | 총 시간, 구간별 시간, DTR, 감량률, 가스를 바꾼 시각이 배치마다 남습니다. 별점과 메모를 적습니다. |
| **보통과 다른 배치** | 감량률, 총 시간, DTR이 평소와 다른 배치만 골라 봅니다. 왜 그랬는지 적어 두면 같은 생두가 다음에 또 벗어날 때 같이 나옵니다. |
| **비교** | 배치를 20개까지 겹쳐 봅니다. |
| **통계** | 며칠에 몇 배치, 몇 kg을 볶았는지 달력으로 보고 엑셀로 받습니다. |
| **라벨 인쇄** | 생두 이름, 로스팅일, 곡선이 라벨에 자동으로 들어갑니다. 용지 크기와 넣을 항목은 직접 정합니다. |
| **내보내기** | 배치를 이미지, PDF, CSV, 엑셀로 받습니다. |

#### 생두와 재고

<img src="docs/img/j1.png" width="760" alt="재고 현황. 생두마다 며칠 남았는지 막대로 나온다. 지어낸 예시 자료">

| | |
|---|---|
| **남은 날** | 최근 60일 동안 쓴 속도로 생두마다 며칠 뒤 바닥나는지 보여 줍니다. 석 달 안에 바닥날 것은 급한 순서로 나옵니다. |
| **자동으로 줄어드는 재고** | 볶으면 생두가 줄고, 납품하면 원두가 줄어듭니다. 저울로 잰 무게와 다르면 실측값으로 맞춥니다. |
| **입고와 선주문** | 입고한 양과 단가를 적고 검수합니다. 오는 중인 선주문도 같이 봅니다. |
| **원료수불부** | 기간을 정하면 처음 재고에서 무엇이 들고 나갔는지 정리합니다. |
| **블렌드** | 섞어서 볶는 블렌드와 따로 볶아 섞는 블렌드를 나눠 적습니다. 재고는 들어간 생두에서 줄어듭니다. |
| **재고 금액과 부족 표시** | 평균 단가와 재고 금액을 봅니다. 정한 양보다 적게 남으면 '재고 부족'으로 표시합니다. |
| **빠른 입력** | 품종, 지역, 가공은 'ㄱㅇㅅ' 같은 초성이나 영어로 찾습니다. |

#### 주문과 입금

아래 세 묶음은 필요할 때만 켜는 메뉴입니다.

<img src="docs/img/o7.png" width="760" alt="주문과 납품. 챙길 주문과 날마다 납품한 금액이 나온다. 지어낸 예시 자료">

| | |
|---|---|
| **주문 가져오기** | 스마트스토어, 아임웹, 카페24, 쿠팡에서 받은 엑셀이나 거래처 발주서를 끌어다 놓습니다. 한 번 고른 거래처와 제품은 다음 파일부터 자동으로 맞춥니다. |
| **납품** | 나갈 양과 남을 양을 먼저 보여 줍니다. 볶아 둔 원두가 모자라면 바로 로스팅을 준비합니다. |
| **거래명세서** | 납품할 때 PDF로 같이 만듭니다. |
| **입금과 미수** | 은행 거래내역 파일을 넣으면 거래처에 맞춰 입금으로 적습니다. 못 받은 돈은 밀린 기간별로 나옵니다. |
| **거래처** | 산 금액이 늘어난 곳, 줄어든 곳, 멈춘 곳을 골라 봅니다. 메모와 서류, 거래처마다 다른 가격도 여기에 둡니다. |
| **판매 통계** | 월, 거래처, 제품별로 매출과 마진을 봅니다. 월별 리포트는 엑셀로 만듭니다. |

#### 원가와 가격표

<img src="docs/img/o10.png" width="760" alt="원가 계산. 한 개 만드는 값이 생두, 손실, 인건비로 나뉜다. 지어낸 예시 자료">

| | |
|---|---|
| **원가 계산** | 한 개 만드는 값을 생두, 로스팅 손실, 포장, 인건비, 고정비, 장비값으로 나눠 봅니다. 빠진 비용이 있으면 알려 줍니다. |
| **판매가와 마진** | 소매, 도매처럼 등급별 판매가를 적으면 마진이 나옵니다. 목표보다 낮은 제품만 골라 봅니다. |
| **가격표** | 등급이나 거래처 한 곳에 맞춘 가격표 파일을 만듭니다. 원가와 마진은 들어가지 않습니다. |

#### 품질과 위생

<img src="docs/img/q5.png" width="760" alt="품질·위생 첫 화면. 오늘 적을 기록과 빠진 날이 나온다. 지어낸 예시 자료">

| | |
|---|---|
| **오늘 할 기록** | 온도·습도와 점검표를 첫 화면에서 적습니다. 빠진 날은 달력에서 찾아 채웁니다. |
| **기록부와 서류** | 온도·습도, 세척·소독, 교육훈련 기록부를 PDF나 엑셀로 뽑습니다. 보건증, 영업등록증은 기한이 가까운 것부터 보여 줍니다. |
| **위생 평가** | 한국, 미국, 일본 공문서로 만든 기준으로 스스로 점검합니다. 복사해서 내 기준을 만들기도 합니다. 공식 인증을 대신하지 않습니다. |
| **커핑** | SCA 2004, SCA CVA, COE 방식으로 적고, 여러 배치를 한 표에서 같이 커핑합니다. |

#### AI와 연결

| | |
|---|---|
| **AI 도우미** | 쓰고 있는 AI를 연결하면 내 로스팅 기록을 두고 묻고 답을 받습니다. 이 PC에 설치된 AI 프로그램이나 API 키로 연결합니다. |
| **여러 PC** | 같은 구글 계정으로 로그인하면 로스터 PC와 사무 PC의 기록, 재고, 주문, 설정이 같아집니다. |
| **기록 가져오기** | 쓰던 Artisan 기록과 CSV를 가져옵니다. |
| **회계 파일** | 판매, 입금, 매입을 회계 프로그램에 올릴 CSV로 만듭니다. |

#### 쓰기 편하게

| | |
|---|---|
| **홈** | 최근 배치, 오늘 볶을 것, 할 일, 부족한 생두 가운데 볼 카드를 고릅니다. 할 일은 정한 시각에 알립니다. |
| **기능 찾기** | Ctrl+K를 누르고 이름을 적으면 그 화면으로 갑니다. |
| **화면** | 한국어, 영어, 일본어, 중국어(간체)와 어두운 화면이 있습니다. g·kg·lb, °C·°F를 고르고 그래프 색과 단축키도 바꿉니다. |
| **백업과 업데이트** | 기록을 날마다 자동으로 백업합니다. 새 버전은 프로그램 안에서 설치합니다. |
| **의견 보내기** | 불편한 점을 화면 사진과 함께 프로그램 안에서 보냅니다. |

#### 장치를 더 달면

| | |
|---|---|
| **가스 압력계** | 압력 값을 프로그램에 연결하면 가스 압력이 실시간으로 보이고, 화력을 바꾼 때와 값이 자동으로 기록됩니다. 가치커피의 장비로 확인했습니다. 다른 압력계는 먼저 문의해 주세요. |
| **자동 화력 조절 (준비 중)** | 조절 손잡이를 돌리는 모터 장치를 연결하면, 정해 둔 화력 계획에 맞춰 프로그램이 화력을 조절하는 기능입니다. 가치커피의 이지스터 1.8kg에서 시험하고 있고, 아직 쓸 수 없습니다. |

### 연결되는 로스터

| 로스터 | 지금 상태 |
|---|---|
| 이지스터 | 실제 기계로 확인했습니다 |
| 이지스터 스마트, 프로스타, 기센, 로링, 토퍼, 밀시티, 프로밧, 에일리오 불렛 R1, 지멘스 S7 PLC | 연결은 들어 있지만 실제 기계로는 아직 확인하지 못했습니다 |
| 디드릭 IR, 에일리오 불렛 R2, 칼레이도, 핫탑, 산토커, 이카와, 프레시로스트 SR900, TC4, Phidget | 값을 읽기만 합니다. 실제 기계로는 아직 확인하지 못했습니다 |

목록에 없는 로스터는 온도조절기 설명서의 통신값을 직접 넣습니다. 로스터가 없어도 데모로 연습 배치를 볶아 볼 수 있습니다.

### 시작하기

1. Windows 10 또는 11 PC와, 로스터를 PC에 잇는 USB 케이블(USB-RS485 변환기)을 준비합니다.
2. [설치 파일](https://github.com/Gachicoffee/flamekeeper/releases/latest)을 받아 실행합니다. 파란 창이 뜨면 **추가 정보**를 누르고 **실행**을 누릅니다.
3. 처음 설정 여덟 가지를 고르면 바로 볶습니다. 화면마다 [사용 설명서](https://gachicoffee.github.io/flamekeeper/)에 그림으로 적어 두었습니다.

새 버전이 나오면 프로그램을 켤 때 알려 줍니다.

### 기록이 저장되는 곳

기록은 내 PC에 저장됩니다. 구글로 로그인하면 내 구글 드라이브에도 저장됩니다. 직접 보낸 의견 말고는 가치커피로 오지 않습니다.

[의견 보내기]에서 [보내기]를 누르면 적은 글과 사진, 메일 주소, 보던 화면 이름, 버전, Windows 버전, 화면 언어, 최근 오류 기록이 가치커피 메일로 옵니다. 버전, 화면 언어, 오류 기록은 보내기 전에 뺄 수 있습니다. 프로그램을 고치고 답장하는 데만 씁니다.

### 개발 후원

도움이 됐다면 [가치커피 자사몰](https://www.gachicoffee.com/shop_view/?idx=297)에서 개발을 후원해 주세요. 후원하지 않아도 모든 기능을 똑같이 씁니다.

### 이용 조건과 문의

지금은 무료입니다. 나중에 유료 기능이 생기면 미리 알립니다. 자기 로스터리에서는 PC 수에 상관없이 씁니다. 설치 파일을 다시 나눠 주거나 팔지 않습니다.

**저작권:** FLAMEKEEPER의 프로그램, 화면 디자인, 아이콘, 설명서의 저작권은 가치커피에 있습니다. 무료로 드리는 것은 쓸 권리이고, 저작권을 넘기는 것은 아닙니다. 프로그램에 든 오픈소스의 저작권은 각 저작자에게 있습니다. 사용자가 넣은 로스팅 기록과 자료는 사용자의 것입니다.

**역설계 금지:** 프로그램을 역설계, 디컴파일, 디스어셈블하거나 소스 코드를 뽑아내지 않습니다. 사람이 직접 하든 AI나 자동화 도구를 쓰든 같습니다. 프로그램 파일, 코드, 화면을 AI에 넣어 비슷한 프로그램을 만들거나 AI를 학습시키지 않습니다. 법에서 허용하는 경우는 예외입니다. 내 로스팅 기록을 AI로 분석하는 것은 괜찮습니다.

예상 곡선과 안내는 참고용입니다. 로스터를 돌리는 동안에는 기계 옆에서 화력, 배기, 온도를 직접 봅니다.

문의: [info@gachicoffee.com](mailto:info@gachicoffee.com) · [가치커피](https://www.gachicoffee.com)

---

## English

FLAMEKEEPER is a free Windows program for coffee roasteries. Log your roasts and manage stock, customers and orders, costs, and quality in one place. It is made and used by GACHI COFFEE, a roastery in Yeosu, South Korea.

**[Download](https://github.com/Gachicoffee/flamekeeper/releases/latest)** · **[User guide](https://gachicoffee.github.io/flamekeeper/en/)** · **[Release notes (Korean)](https://github.com/Gachicoffee/flamekeeper/releases)** · **[Support](https://buymeacoffee.com/gachicoffee)**

### What it does

[Roasting](#roasting) · [Records](#records-and-analysis) · [Stock](#green-coffee-and-stock) · [Orders](#orders-and-payments) · [Costs](#costs-and-price-lists) · [Quality](#quality-and-hygiene) · [AI and data](#ai-and-data) · [Everyday use](#everyday-use)

#### Roasting

| | |
|---|---|
| **Temperature logging** | Draws BT, ET, and RoR in real time. Charge, TP, dry end, and drop are marked automatically from the temperature. Mark first crack when you hear it, or have it marked at a set temperature. |
| **Reference curves** | Shows a good past batch as a dotted line and tells you how many degrees and seconds apart you are. Drag points to edit the curve and save it as V2, V3, and so on. |
| **RoR forecast** | Draws where the temperature and RoR are heading if you keep the current heat. For reference only. |
| **Roasting assistant** | Tells you ahead of time when dry end, first crack, and drop are coming. It can also play a sound at a set temperature or time, with 20 sounds to choose from. |
| **Between batches** | After drop, suggests the gas setting for cooling, holding, and reheating until the next charge. |
| **Preheat and chaff** | Alerts you when preheating time is up and when it is time to empty the chaff collector. |
| **Simulation** | Pick a past batch and change the charge weight, temperature, or heat to preview the curve, then set up a roast from that plan. Results are estimates. |
| **Recovery** | If the PC shuts down during a roast, the data read so far is restored when you reopen the program. |

#### Records and analysis

| | |
|---|---|
| **Batch records** | Keeps total time, phase times, DTR, weight loss, and gas changes for every batch, with ratings and notes. |
| **Unusual batches** | Finds batches whose weight loss, total time, or DTR differs from usual. Write down why, and the note comes back the next time that coffee drifts. |
| **Compare** | Overlays up to 20 batches. |
| **Stats** | Shows batches and weight per day on a calendar and exports to Excel. |
| **Label printing** | Fills in the bean name, roast date, and curve. You choose the label size and what goes on it. |
| **Export** | Saves a batch as an image, PDF, CSV, or Excel file. |

#### Green coffee and stock

| | |
|---|---|
| **Days left** | Estimates when each green coffee will run out from the last 60 days of use, and lists what to order first. |
| **Automatic stock** | Roasting reduces green stock and deliveries reduce roasted stock. Correct it with a weighed value when needed. |
| **Receiving and pre-orders** | Record quantity and price, check goods in, and see what is on the way. |
| **Material ledger** | Lists what came in and went out over any period. |
| **Blends** | Handles both pre-roast and post-roast blends. Stock is taken from the component coffees. |
| **Stock value and low stock** | Shows average cost and stock value, and marks items that fall below the level you set. |
| **Quick entry** | Suggests varieties, regions, and processes as you type. |

#### Orders and payments

Turn on the next three menus only if you need them.

| | |
|---|---|
| **Order import** | Drop in Excel files from Korean shop platforms (Smartstore, Imweb, Cafe24, Coupang) or a customer's purchase order. Customers and products you match once are matched automatically next time. |
| **Delivery** | Shows what will go out and what will be left before you confirm. If roasted stock is short, set up the roast right away. |
| **Statements** | Makes a PDF statement with each delivery. |
| **Payments** | Drop in a bank transaction file to match deposits to customers. Unpaid amounts are grouped by how late they are. |
| **Customers** | Shows who is buying more, buying less, or has stopped. Keep notes, documents, and special prices for each customer. |
| **Sales stats** | Shows sales and margin by month, customer, or product, and makes a monthly Excel report. |

#### Costs and price lists

| | |
|---|---|
| **Cost per item** | Breaks the cost into green coffee, roasting loss, packaging, labor, fixed costs, and equipment, and tells you what is missing. |
| **Prices and margin** | Enter prices by tier, such as retail and wholesale, to see the margin and find products below your target. |
| **Price lists** | Makes a price list file for a tier or a single customer. Costs and margins are left out. |

#### Quality and hygiene

| | |
|---|---|
| **Today's checks** | Record temperature, humidity, and checklists on one screen, and fill in missed days from the calendar. |
| **Logs and documents** | Prints temperature, cleaning, and training logs to PDF or Excel, and shows which documents expire soonest. |
| **Self-assessment** | Check yourself against standards based on Korean, US, and Japanese public documents, or make your own copy. It does not replace official certification. |
| **Cupping** | Score with SCA 2004, SCA CVA, or COE forms, and cup several batches in one table. |

#### AI and data

| | |
|---|---|
| **AI chat** | Connect your own AI and ask it about your roast records. It works with an AI program installed on your PC or an API key. |
| **Several PCs** | Sign in with the same Google account to share records, stock, orders, and settings between the roaster PC and the office PC. |
| **Import** | Brings in Artisan logs and CSV files. |
| **Accounting files** | Exports sales, payments, and purchases as CSV for accounting software. |

#### Everyday use

| | |
|---|---|
| **Home** | Choose cards such as recent batches, what to roast today, to-dos, and low stock. To-dos can alert you at a set time. |
| **Find a feature** | Press Ctrl+K and type a name to jump to that screen. |
| **Display** | Korean, English, Japanese, and Simplified Chinese, with a dark mode. Choose g, kg, or lb and °C or °F, and change graph colors and shortcuts. |
| **Backup and updates** | Backs up your records every day. New versions install from inside the program. |
| **Send feedback** | Report a problem with a screenshot from inside the program. |

#### With extra hardware

| | |
|---|---|
| **Gas pressure gauge** | Feed the gauge reading into the program to see gas pressure live. Heat changes are logged automatically. Tested with our own equipment only, so please contact us about other gauges. |
| **Automatic heat control (coming soon)** | A motor turns the gas knob and the program adjusts the heat to follow your plan. We are testing this on our own Easyster 1.8 kg. It is not available yet. |

### Supported roasters

| Roaster | Status |
|---|---|
| Easyster | Tested on a real machine |
| Easyster Smart, Proaster, Giesen, Loring, Toper, Mill City, Probat, Aillio Bullet R1, Siemens S7 PLC | Included, but not yet tested on a real machine |
| Diedrich IR, Aillio Bullet R2, Kaleido, Hottop, Santoker, IKAWA, Fresh Roast SR900, TC4, Phidget | Reads values only. Not yet tested on a real machine |

If your roaster is not listed, enter the communication settings from your temperature controller's manual. No roaster yet? Try a practice batch in demo mode.

### Getting started

1. You need a Windows 10 or 11 PC and a USB cable (USB-RS485 converter) that connects the roaster to the PC.
2. Download the [installer](https://github.com/Gachicoffee/flamekeeper/releases/latest) and run it. If Windows shows a blue window, choose **More info**, then **Run anyway**.
3. Answer the eight setup questions and start roasting.

The program tells you at startup when a new version is available.

### Where your data is stored

Your records are saved on your PC. If you sign in with Google, they are also saved to your own Google Drive. Nothing reaches GACHI COFFEE except the feedback you choose to send.

When you press Send in **Send feedback**, your message, pictures, email address, the name of the screen you were on, the program and Windows versions, the display language, and recent errors are emailed to us. You can leave out the versions, language, and error details before sending. We use them only to fix the program and to reply.

### Support development

If FLAMEKEEPER helps you, please consider supporting its development on [Buy Me a Coffee](https://buymeacoffee.com/gachicoffee). Every feature works the same whether or not you do.

### Terms and contact

Free for now. If we add paid features later, we will tell you in advance. Use it on as many PCs as you like within your own roastery. Please do not redistribute or sell the installer.

**Copyright:** GACHI COFFEE owns the copyright in the FLAMEKEEPER program, its screen design, icons, and manual. You receive the right to use it for free; the copyright is not transferred. Open source components remain the copyright of their respective authors. The roast records and other data you enter belong to you.

**No reverse engineering:** Do not reverse engineer, decompile, or disassemble the program, or extract its source code, whether by hand or with AI or automated tools. Do not feed the program files, code, or screens into AI to build a similar program or to train AI. Exceptions apply where the law allows. Analyzing your own roast records with AI is fine.

Predictions and guidance are for reference only. Stay beside the machine while roasting and watch the heat, airflow, and temperature yourself.

Contact: [info@gachicoffee.com](mailto:info@gachicoffee.com) · [GACHI COFFEE](https://www.gachicoffee.com)
