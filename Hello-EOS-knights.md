# EOS Knights 플레이 (이오스 나이츠 시작하기)

> 높고 험난한 이오스 나이츠 플레이 도전기

> 사람들이 이오스 나이츠에 열광하는 이유는 EOS 코인을 통해 캐릭터가 성장하고 더 나은 아이템을 획득할 수 있으며, 이러한 아이템을 되팔아 EOS 코인을 다시 획득할 수 있기 때문이다. 이는 마치 게임 리니지를 연상하게 만드는데, 게임 내 재화 혹은 아이템이 곧 실물경제의 가치로 이어진다는 점에서 맥을 함께 한다고 본다. 온라인의 가치가 오프라인으로 연결되는 것이다.



이오스 나이츠는 꽤 성공적인 dApp 중 하나입니다. 이오스 나이츠는 게임 내에서 발생하는 대부분의 트랜잭션을 블록체인에 기록하고 있습니다. 이오스 나이츠를 플레이 해보는 것은 이오스에 대한 이해, 나아가 최근 블록체인 생태계와 코인 경제의 흐름을 이해하는데 많은 도움이 됩니다. 

그러나 이오스 나이츠에 입문하는 것은 결코 만만치 않은데요. 이 글을 읽는 분들이 저와 같은 좌절을 겪지 않길 바라는 마음에 이오스 나이츠를 플레이하기까지의 과정을 간단히 정리해보았습니다.

<p align="center"> <img width="300px" src="https://eosknights.io/img/demo-screen-1.jpg" /> </p>

## 이오스나이츠 최초실행 절차 (PC Chrome)
> 아래 가이드는 PC 환경을 기준으로 작성되었습니다.<br />
> 모바일 앱을 통해 게임을 플레이할 경우 내장지갑을 지원해 Scatter 설치를 생략할 수 있습니다.

1. EOS 계정 생성
2. 거래소를 통한 EOS 송금
3. Scatter 설치
4. Scatter에 계정연동
5. 이오스 나이츠 설치 및 실행
6. 친타이를 이용한 EOS 임대
7. 게임을 효과적으로 즐기기 위한 최소 가이드

## 1. EOS 계정 생성
> 이오스는 계정 생성 비용이 발생하고 거래 당 수수료가 발생하지 않습니다.<br />
> 이더리움은 계정 생성에 비용이 발생하지 않지만 매 거래당 GAS 수수료가 발생합니다.

이오스 나이츠를 플레이 하기 위해서는 이오스 계정이 필요합니다. 계정을 생성하기 위해서는 기 EOS 유저가 트랜잭션을 발생시켜 계정을 만들고 일정 EOS를 스테이킹해주어야 합니다. 따라서 간단히 계정을 생성하기 위해서는 아래와 같은 사이트를 이용해야 합니다.

* http://create-eos-account-for.me (이니시스, 페이팔 결제)
* https://zeos.co (비트코인, 이더리움, 비트코인 캐시로 결제)
* https://eoshub.io/ (비교적 최근에 생긴 이오스허브. 2000원 소요)

<br />

### 1.1 create-eos-account-for.me 사이트를 통한 계정 생성
> 본인이 해당 글을 작성할 때는 이오스허브가 없었습니다. <br />
> 이오스허브 이용 시 최소 비용으로 계정을 생성할 수 있으며 번거로운 과정이 상당히 생략되므로 추천드립니다.

여기서는 http://create-eos-account-for.me 을 통해 계정을 생성하겠습니다.

* 계정 명은 반드시 12자리. 영문 소문자와 숫자 1~5로만 구성 가능
* 공개키를 가지고 있지 않습니까? 를 눌러 EOS Key 생성
* **반드시 생성된 키를 어딘 가에 잘 저장해야 함**
* 생성된 **공개키**를 이오스 계정 생성 폼에 입력 (Owner와 Active 모두 동일하게)

| 이오스 계정 생성 |
| --- |
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4_%EA%B3%84%EC%A0%95%EC%83%9D%EC%84%B1.PNG" width="500px" /> |

| 이오스 키 생성 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4_%ED%82%A4%EC%83%9D%EC%84%B1.PNG" width="500px" /> |

<br />

### 1.2 내 EOS 계정 확인
이오스 계정이 잘 생성되고 나면 아래 사이트를 통해 내 계정의 상태를 확인할 수 있습니다.

* https://eosflare.io
* 처음 계정 시 Total balance가 0.2 EOS
* 전액 Staked EOS 로 할당되어 있어(이오스 자원 사용을 위한) 가용 EOS 코인이 없는 상태

| 이오스 계정조회 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%ED%94%8C%EB%A0%88%EC%96%B4_%EA%B3%84%EC%A0%95%EC%A1%B0%ED%9A%8C1.PNG" width="500px" /><br /><img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%ED%94%8C%EB%A0%88%EC%96%B4_%EA%B3%84%EC%A0%95%EC%A1%B0%ED%9A%8C2.PNG" width="500px" /> |

<br />

## 2. 업비트를 통해 EOS 구매
이오스 나이츠를 플레이 하기 위해서는 이오스 코인이 필요합니다. <br />
코인을 사려면 거래소로 가야죠

<br />

### 2.1 업비트에서 코인 송금
거래소에서 적당히 구매해서 내 계정(지갑)으로 송금합니다.

| 업비트 코인 송금 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%97%85%EB%B9%84%ED%8A%B8_%EC%B6%9C%EA%B8%88.PNG" /> |

<br />

### 2.2 송금 확인
약간의 시간이 소요된 뒤 위에서 들어갔던 이오스플레어를 통해 내 계정에 EOS가 들어왔는지 확인해봅니다.

* https://eosflare.io

<br />

## 3. Scatter 설치
> Scatter란 EOS 지갑 + 신원확인 어플리케이션 입니다. 자세한 내용은 아래 링크를 참조하세요. <br />
> https://get-scatter.com/

이오스 나이츠를 크롬 브라우저에서 플레이하기 위해서는 스캐터라는 플러그인이 필요합니다.

* 크롬 웹스토어 https://chrome.google.com/webstore/category/extensions?hl=ko
* scatter 검색 후 설치

| 스캐터 설치 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%ED%81%AC%EB%A1%AC%EC%9B%B9%EC%8A%A4%ED%86%A0%EC%96%B4_%EC%8A%A4%EC%BA%90%ED%84%B0.PNG" width="600px" /> |

<br />

## 4. Scatter에 EOS 계정 연동
설치된 스캐터 플러그인에 이오스 계정을 연동합니다. 아래 영상을 보시는 것도 좋습니다.
* https://www.youtube.com/watch?v=3mnOMV6hwwo

<br />

### 4.1 스캐터 패스워드 입력
크롬 플러그인에서 스캐터를 실행합니다. 스캐터 화면이 뜨면 패스워드를 새롭게 입력합니다.

| 스캐터 패스워드 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%8A%A4%EC%BA%90%ED%84%B0_%EC%83%9D%EC%84%B1.PNG" /> |

<br />

### 4.2 패스워드 분실에 대비한 단어 사전 저장
패스워드 분실에 대비해 단어 사전을 저장합니다.

| 스캐터 패스워드 분실대비 단어사전 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%8A%A4%EC%BA%90%ED%84%B0_%ED%8C%A8%EC%8A%A4%EC%9B%8C%EB%93%9C%EB%B6%84%EC%8B%A4_%EB%8B%A8%EC%96%B4%EC%82%AC%EC%A0%84.PNG" /> |

<br />

### 4.3 키 페어 저장
계정명과 계정 생성에 사용된 private key를 입력합니다. private key를 입력하면 public key는 자동 완성됩니다.

| 스캐터 키페어 저장 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%8A%A4%EC%BA%90%ED%84%B0_%ED%82%A4%ED%8E%98%EC%96%B4.PNG" /> |

<br />

### 4.4 언어설정 > 한국어
한국어 만한게 없습니다. 스캐터는 한국어를 지원합니다.

* 톱니바퀴 설정 버튼 > Language > 한국어

<br />

### 4.5 EOS 잔액확인
이제 이오스 플레어가 아니라 스캐터에서도 잔액을 확인할 수 있습니다.

* 신원인증 ID > 좌측 하단 동그라미 버튼 클릭

| 스캐터 키페어 저장 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%8A%A4%EC%BA%90%ED%84%B0_%EC%9E%94%EC%95%A1%ED%99%95%EC%9D%B8.PNG" /> |

<br />

## 5. 이오스 나이츠 플레이
준비가 끝났습니다. 드디어 이오스 나이츠를 플레이할 수 있습니다.

* https://game.eosknights.io/
* 크롬 브라우저를 통해 접근하여야 함
* 스캐터를 통해 로그인 실행

| 스캐터 키페어 저장 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%EC%8A%A4%EC%BA%90%ED%84%B0%EC%84%A0%ED%83%9D.PNG" /> |

> 미처 스크린샷을 찍지 못했는데, 중간에 인증관련 부분이 뜰 수 있습니다. 

<br />

### 5.1 직업 선택
기사, 아처, 마법사가 있으며 고용 비용은 최초 0.1 EOS, 이후 0.2, 0.4 EOS가 소모됩니다.

<br />

### 5.2 Hello Stake?!
이오스 게임을 플레이 하는 과정에서 이오스 체인의 자원을 사용하게 됩니다.<br />
이오스 계정 생성과정에서 CPU와 NET에 각각 0.1 EOS가 stake 되어있으나 체인이 바쁘면 캐릭터 생성부터 실패합니다.

* 혼잡하지 않을때 시도하면 캐릭터 생성이 될 수도 있음
* 본인의 경우 계속 실패하다가 캐릭터 하나를 생성하는 것은 성공

| 캐릭터 생성을 위해 좀 더 스테이킹 하세요 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%EC%BA%90%EB%A6%AD%ED%84%B0%EC%83%9D%EC%84%B1_%EC%A2%80%EB%8D%94%EC%8A%A4%ED%85%8C%EC%9D%B4%ED%81%AC.PNG" /> |

| 무시하고 진행할 경우 가용 자원 부족 오류 발생 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%EC%BA%90%EB%A6%AD%ED%84%B0%EC%83%9D%EC%84%B1_%EC%8B%A4%ED%8C%A8.PNG" /> |

<br />

### 5.3 좀 더 스테이킹 해보자
아이템 장착, 구매, 판매, 부활 등 게임 내 대부분의 행위가 트랜잭션입니다.<br />
넉넉한 스테이킹만이 원할한 게임 플레이를 보장합니다.

* 게임 개발사 가이드 스테이킹 15 EOS
* 스테이킹된 EOS를 언스테이킹 하는데에는 3일 소요
* 인 게임 메뉴를 통해 간단히 스테이킹 가능

> 본인의 경우 최초 0.5 EOS를 스테이킹하였으나 점점 답답해져서 현재는 13 EOS 가량을 스테이킹 중입니다.<br />
> 부활을 해야 재료를 획득하고 캐릭터가 레벨업을 하는데... CPU 모자라서 아무것도 못하면 매우 답답합니다.

| 캐릭터 생성을 위해 좀 더 스테이킹 하세요 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%EC%8A%A4%ED%85%8C%EC%9D%B4%ED%81%AC%ED%95%98%EA%B8%B0.PNG" /> |

| 스테이킹 | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%EC%BA%90%EB%A6%AD%ED%84%B0%EC%83%9D%EC%84%B1_%EC%A2%80%EB%8D%94%EC%8A%A4%ED%85%8C%EC%9D%B4%ED%81%AC2.PNG" /> |

<br />

## 6. ~~사채시장~~ 친타이를 통한 EOS 임대
> 친타이는 개인간 EOS 임대를 지원하는 Dapp입니다.<br />
> 대부분의  사용자는 50 ~ 100 EOS (약 30~60만원) 정도만 스테이킹하면 원할히 게임을 할 수 있습니다.<br />
> 하지만 게임을 플레이 하기 위해 이정도의 EOS를 산다는 것은 꽤나 부담스러운 일입니다.<br />
> EOS의 떡락을 걱정하며 대량의 EOS를 Staking하는 것보다 임대를 하는게 더 나은 선택이 될 수 있습니다.<br />
> EOS 생태계에 따른 새로운 서비스 친타이를 만나보시죠.

| 친타이 사용법 간단 요약| 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%EC%BA%90%EB%A6%AD%ED%84%B0%EC%83%9D%EC%84%B1_%EC%A2%80%EB%8D%94%EC%8A%A4%ED%85%8C%EC%9D%B4%ED%81%AC2.PNG" /> |

### 6.0 친타이 접속
* https://eos.chintai.io
* 우측 상단에 언어설정 한국어로 변경

### 6.1 Scatter를 통한 로그인
* EOS Knights와 동일한 방식으로 로그인
* 인증이 잘 되지 않고 오류가 발생할 경우 사이트를 새로고침 후 재시도

### 6.2 임차버튼 선택
* 우리는 EOS를 빌릴 것이다.

### 6.3 임대기간 선택
* 일반적으로 28일 임대가 이자비용이 저렴함
* 한달 이상 게임을 할지 확신이 없다면 그보다 적은 기간을 선택

### 6.4 오더북을 통한 매물확인
주식 트레이딩 시스템과 유사합니다.

* 붉은 글씨가 실제로 등록되어있는 임대 매물 (해당 이자율을 지급하면 바로 구매가능)
* 붉은 글씨 매물을 선택할 경우 우측의 주문서 란에 이자율이 자동 기입됨
* 초록 글씨는 임차(희망) 매물

### 6.5 임차 수량입력 및 이자율 확인
* 임차 수량 입력 (예: 100)
* 임차한 EOS는 즉시 스테이킹 되므로 CPU 스테이킹, NET 스테이킹 수량조절 (보통 CPU만 함)

### 6.6 거래하기 클릭
* Scatter를 통한 트랜잭션 수락
* 임대매물이 있는 물량에 대해 거래를 수행한 경우 즉시 체결됨
* 임대매물이 없는 경우 미체결 주문내역에 추가 됨



## 7. 게임 최소가이드
캐릭터들을 구매하면 화면 상단에서 자동 전투를 하고 있는 모습을 볼 수 있습니다.<br />

모든 캐릭터를 구매하고, 상점을 통해 아이템을 사고, 매직워터를 이용해 펫을 구매해보세요.

강해진 캐릭터는 더 높은 층 까지 도달할 수 있게 되고 더 비싼 아이템을 습득할 수 있습니다.

게임에 대한 자세한 공략은 구글링 통해 습득하세요. 그럼, 즐기세요~

* 간단한 이오스 나이츠 공략 http://sandp-family.tistory.com/60

| 부자되세요! | 
| --- | 
| <img src="https://github.com/gtpark/blockchain/blob/master/images/%EC%9D%B4%EC%98%A4%EC%8A%A4%EB%82%98%EC%9D%B4%EC%B8%A0_%ED%94%8C%EB%A0%88%EC%9D%B4.PNG" /> |

<br />


## 번외. 개발진 수익모델

* 캐릭터 생성 시 비용 지불 (0.1, 0.2, 0.4 EOS)
* 인게임 머니 '매직 워터' 구매 시 비용 지불 (0.2 ~ 3.2 EOS)
* 아이템 거래 수수료 지불 (거래 대금의 3% 판매자 부담)