<img src="docs/img/icon.svg" width="72" alt="">

# FLAMEKEEPER

[한국어](#한국어) · [English](#english)

![로스팅 도우미, RoR 예상 곡선, 재고, 납품처·주문, AI 도우미 화면 / Roasting assistant, RoR forecast, stock, orders, and AI chat](assets/cover.png)

## 한국어

로스팅을 기록하고 재고, 납품처와 주문, 원가, 품질까지 한곳에서 관리하는 무료 Windows 프로그램입니다. 여수에서 커피를 볶는 가치커피가 만들고 직접 씁니다.

**[설치 파일 받기](https://github.com/Gachicoffee/flamekeeper/releases/latest)** · **[사용 설명서](https://gachicoffee.github.io/flamekeeper/)** · **[업데이트 내역](https://github.com/Gachicoffee/flamekeeper/releases)**

### 하는 일

| | |
|---|---|
| **온도 기록** | BT, ET, RoR을 실시간으로 그립니다. 투입, TP, 드라이엔드, 배출은 온도를 보고 자동으로 찍습니다. |
| **레퍼런스** | 잘 나온 배치를 점선으로 깔고, 지금 배치와 몇 도 차이인지 알려 줍니다. |
| **RoR 예상 곡선** | 지금 화력을 유지하면 온도와 RoR이 어디로 갈지 점선으로 보여 줍니다. 참고용입니다. |
| **로스팅 도우미** | 드라이엔드와 1차 크랙이 올 때를 미리 알려 줍니다. |
| **기록과 통계** | 총 시간, DTR, 감량률이 배치마다 남습니다. 한 달 치를 달력으로 보고 엑셀로 받습니다. |
| **시뮬레이션** | 지난 기록을 깔고, 화력을 바꾸면 곡선이 어떻게 될지 미리 봅니다. |
| **재고 관리** | 생두와 원두의 재고, 평균 단가, 재고 금액을 봅니다. 정한 양보다 적게 남으면 '재고 부족'으로 표시합니다. |
| **라벨 인쇄** | 생두 이름, 로스팅일, 곡선이 라벨에 자동으로 들어갑니다. |

아래 메뉴는 필요할 때만 켭니다.

| | |
|---|---|
| **제품·원가** | 제품, 포장, 부자재의 원가를 계산합니다. |
| **납품처·주문** | 거래처별 가격, 주문, 납품, 입금을 관리하고 거래명세서를 만듭니다. |
| **품질·위생** | 위생 점검과 기록부, 서류, 커핑 품질을 관리합니다. |
| **AI 도우미** | 쓰고 있는 AI를 연결하면 내 로스팅 기록을 두고 묻고 답을 받습니다. |

로스터에 장치를 더 연결해서 쓰는 기능입니다.

| | |
|---|---|
| **가스 압력계** | 압력 값을 프로그램에 연결하면 가스 압력이 실시간으로 보이고, 화력을 바꾼 때와 값이 자동으로 기록됩니다. 가치커피의 장비로 확인했습니다. 다른 압력계는 먼저 문의해 주세요. |
| **자동 화력 조절 (준비 중)** | 조절 손잡이를 돌리는 모터 장치를 연결하면, 정해 둔 화력 계획에 맞춰 프로그램이 화력을 조절하는 기능입니다. 가치커피의 이지스터 1.8kg에서 시험하고 있고, 아직 쓸 수 없습니다. |

쓰던 Artisan 기록과 CSV를 가져올 수 있고, 화면은 한국어, 영어, 일본어로 봅니다.

### 연결되는 로스터

| 로스터 | 지금 상태 |
|---|---|
| 이지스터 | 실제 기계로 확인했습니다 |
| 이지스터 스마트, 프로밧 | 연결은 들어 있지만 실제 기계로는 아직 확인하지 못했습니다 |
| 디드릭 IR, 에일리오 불렛 R1, 지멘스 S7 PLC, Phidget | 지금 설치 파일로는 아직 연결할 수 없습니다 |

목록에 없는 로스터는 온도조절기 설명서의 통신값을 직접 넣습니다. 로스터가 없어도 데모로 연습 배치를 볶아 볼 수 있습니다.

### 시작하기

1. Windows 10 또는 11 PC와, 로스터를 PC에 잇는 USB 케이블(USB-RS485 변환기)을 준비합니다.
2. [설치 파일](https://github.com/Gachicoffee/flamekeeper/releases/latest)을 받아 실행합니다. 파란 창이 뜨면 **추가 정보**를 누르고 **실행**을 누릅니다.
3. 처음 설정 일곱 가지를 고르면 바로 볶습니다. 화면마다 [사용 설명서](https://gachicoffee.github.io/flamekeeper/)에 그림으로 적어 두었습니다.

새 버전이 나오면 프로그램을 켤 때 알려 줍니다.

### 기록이 저장되는 곳

기록은 내 PC에 저장됩니다. 구글로 로그인하면 내 구글 드라이브에도 저장됩니다. 가치커피로는 보내지 않습니다.

### 이용 조건과 문의

무료이고 기간 제한이 없습니다. 자기 로스터리에서는 PC 수에 상관없이 씁니다. 설치 파일을 다시 나눠 주거나 팔지 않습니다.

**저작권:** FLAMEKEEPER의 프로그램, 화면 디자인, 아이콘, 설명서의 저작권은 가치커피에 있습니다. 무료로 드리는 것은 쓸 권리이고, 저작권을 넘기는 것은 아닙니다. 프로그램에 든 오픈소스의 저작권은 각 저작자에게 있습니다. 사용자가 넣은 로스팅 기록과 자료는 사용자의 것입니다.

**역설계 금지:** 프로그램을 역설계, 디컴파일, 디스어셈블하거나 소스 코드를 뽑아내지 않습니다. 사람이 직접 하든 AI나 자동화 도구를 쓰든 같습니다. 프로그램 파일, 코드, 화면을 AI에 넣어 비슷한 프로그램을 만들거나 AI를 학습시키지 않습니다. 법에서 허용하는 경우는 예외입니다. 내 로스팅 기록을 AI로 분석하는 것은 괜찮습니다.

예상 곡선과 안내는 참고용입니다. 로스터를 돌리는 동안에는 기계 옆에서 화력, 배기, 온도를 직접 봅니다.

문의: [info@gachicoffee.com](mailto:info@gachicoffee.com) · [가치커피](https://www.gachicoffee.com)

---

## English

FLAMEKEEPER is a free Windows program for coffee roasteries. Log your roasts and manage stock, customers and orders, costs, and quality in one place. It is made and used by GACHI COFFEE, a roastery in Yeosu, South Korea.

**[Download](https://github.com/Gachicoffee/flamekeeper/releases/latest)** · **[User guide (Korean)](https://gachicoffee.github.io/flamekeeper/)** · **[Release notes (Korean)](https://github.com/Gachicoffee/flamekeeper/releases)**

### What it does

| | |
|---|---|
| **Temperature logging** | Draws BT, ET, and RoR in real time. Charge, TP, dry end, and drop are marked automatically from the temperature. |
| **Reference curves** | Shows a good past batch as a dotted line and tells you how many degrees apart you are. |
| **RoR forecast** | Draws where the temperature and RoR are heading if you keep the current heat. For reference only. |
| **Roasting assistant** | Tells you ahead of time when dry end and first crack are coming. |
| **History and stats** | Keeps total time, DTR, and weight loss for every batch. See a month on a calendar and export it to Excel. |
| **Simulation** | Lays out a past roast and previews how the curve would change with different heat settings. |
| **Stock** | Shows green and roasted stock, average cost, and stock value, and marks items that fall below the level you set. |
| **Label printing** | Fills in the bean name, roast date, and curve on your label. |

Turn these menus on only if you need them.

| | |
|---|---|
| **Products & cost** | Calculates the cost of products, packaging, and supplies. |
| **Customers & orders** | Manages prices, orders, deliveries, and payments for each customer, and makes statements. |
| **Quality & hygiene** | Manages hygiene checks, logs, documents, and cupping results. |
| **AI chat** | Connect your own AI and ask it about your roast records. |

These features need extra hardware.

| | |
|---|---|
| **Gas pressure gauge** | Feed the gauge reading into the program to see gas pressure live. Heat changes are logged automatically. Tested with our own equipment only, so please contact us about other gauges. |
| **Automatic heat control (coming soon)** | A motor turns the gas knob and the program adjusts the heat to follow your plan. We are testing this on our own Easyster 1.8 kg. It is not available yet. |

You can import Artisan logs and CSV files. The program runs in Korean, English, and Japanese.

### Supported roasters

| Roaster | Status |
|---|---|
| Easyster | Tested on a real machine |
| Easyster Smart, Probat | Included, but not yet tested on a real machine |
| Diedrich IR, Aillio Bullet R1, Siemens S7 PLC, Phidget | Not available in the current installer |

If your roaster is not listed, enter the communication settings from your temperature controller's manual. No roaster yet? Try a practice batch in demo mode.

### Getting started

1. You need a Windows 10 or 11 PC and a USB cable (USB-RS485 converter) that connects the roaster to the PC.
2. Download the [installer](https://github.com/Gachicoffee/flamekeeper/releases/latest) and run it. If Windows shows a blue window, choose **More info**, then **Run anyway**.
3. Answer the seven setup questions and start roasting.

The program tells you at startup when a new version is available.

### Where your data is stored

Your records are saved on your PC. If you sign in with Google, they are also saved to your own Google Drive. Nothing is sent to GACHI COFFEE.

### Terms and contact

Free, with no time limit. Use it on as many PCs as you like within your own roastery. Please do not redistribute or sell the installer.

**Copyright:** GACHI COFFEE owns the copyright in the FLAMEKEEPER program, its screen design, icons, and manual. You receive the right to use it for free; the copyright is not transferred. Open source components remain the copyright of their respective authors. The roast records and other data you enter belong to you.

**No reverse engineering:** Do not reverse engineer, decompile, or disassemble the program, or extract its source code, whether by hand or with AI or automated tools. Do not feed the program files, code, or screens into AI to build a similar program or to train AI. Exceptions apply where the law allows. Analyzing your own roast records with AI is fine.

Predictions and guidance are for reference only. Stay beside the machine while roasting and watch the heat, airflow, and temperature yourself.

Contact: [info@gachicoffee.com](mailto:info@gachicoffee.com) · [GACHI COFFEE](https://www.gachicoffee.com)
