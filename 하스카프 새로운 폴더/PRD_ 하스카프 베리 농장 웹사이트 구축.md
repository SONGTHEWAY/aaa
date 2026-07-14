# **제품 요구사항 정의서 (PRD)**

## **프로젝트명: 하스카프 베리 농장 웹사이트 구축 (Mobile-First SEO 및 터치 최적화)**

## **1\. 프로젝트 개요 (Project Overview)**

### **1.1 배경 및 목적**

* **모바일 사용자 중심 설계 (Mobile-First):** '하스카프베리' 관련 검색어의 약 93%가 모바일 기기에서 발생하므로, PC 기준의 설계를 축소하고 **모바일 화면(스마트폰)을 기준으로 모든 UI/UX 및 콘텐츠 레이아웃을 기획**합니다.  
* **신규 시장 선점:** 국내 인지도가 상승 중인 '하스카프 베리(허니베리)' 직재배 농장의 신뢰도 높은 모바일 브랜드 카드를 구축합니다.  
* **모바일 간편 문의 유도:** 현재 자체 스토어가 없으므로, 모바일 환경에서 가장 이탈률이 적은 **'카카오톡 오픈채팅 1:1 문의'** 및 '원클릭 전화 연결'을 핵심 CTA(Call to Action)로 배치하여 직거래 구매를 유도합니다.  
* **유연한 스토어 확장성:** 추후 스마트스토어 등 자사몰 링크가 개설되면 모바일 화면 내 버튼 링크만 쉽게 교체할 수 있도록 설계합니다.

### **1.2 핵심 타겟 고객 (Persona)**

* **건강식품을 모바일로 탐색하는 40\~60대 중장년층:**  
  * 항산화, 눈 건강, 피로 회복 목적으로 모바일 네이버/구글을 통해 검색 유입.  
  * 글씨 크기가 작거나 터치 영역이 좁으면 쉽게 이탈하는 특성이 있음.  
  * 복잡한 가입/결제 절차보다는 직관적인 '전화하기' 또는 '카카오톡 문의'를 선호.

## **2\. SEO 및 모바일 검색 최적화 전략 (Mobile SEO Strategy)**

*제공해주신 스크린샷 2026-07-14 124926.png의 키워드 검색량 데이터(하스카프베리 모바일 검색 61,000건 대 PC 4,560건)를 기준으로 수립한 기술 및 콘텐츠 가이드입니다.*

### **2.1 모바일 기술적 SEO (Technical SEO for Mobile)**

* **모바일 친화성 인증 (Mobile-Friendly):** Google Mobile-First Indexing에 완벽하게 부합하도록 시맨틱 마크업(H1, H2, H3)을 적용하고 모바일 화면 밖으로 콘텐츠가 넘치지 않도록 방지합니다.  
* **Core Web Vitals (모바일 성능 지표) 최적화:**  
  * **LCP (최대 콘텐츠풀 페인트):** 모바일 3G/LTE 환경에서도 메인 배너가 2.5초 이내에 로드되도록 고압축 차세대 이미지 포맷(WebP/AVIF) 사용.  
  * **CLS (누적 레이아웃 이동):** 모바일 로딩 시 텍스트나 이미지가 깜빡이며 밀리는 현상을 방지하기 위해 이미지 영역에 고정 비율(Aspect Ratio) 지정.  
* **구조화 데이터 (Structured Data):** 농장 주소, 대표 상품 목록 정보를 Google 스키마 마크업(LocalBusiness)으로 적용하여 모바일 검색 결과 스니펫 노출 극대화.  
* **Meta Tags:**  
  * *Title Tag:* 국산 하스카프베리 직송 농장 | 신선한 허니베리 생과/즙 구매  
  * *Meta Description:* 안토시아닌 C3G가 가득한 고품질 하스카프베리(허니베리). 모바일 간편 터치로 농장 산지 직송 오픈카톡/전화 문의하기.

### **2.2 모바일 검색량 기반 콘텐츠 배치**

* **하스카프베리 (모바일 61,000건):** 메인 헤드라인에 배치하여 유입 즉시 브랜드 정체성 인지.  
* **허니베리 (모바일 1,210건):** 본문 텍스트 내 자연스럽게 병기하여 '허니베리'로 검색한 사용자의 이탈 방지.  
* **하스카프베리C3G (모바일 450건):** 핵심 효능을 스크롤 한 번 분량의 직관적인 카드 뉴스나 인포그래픽(모바일 맞춤 종횡비)으로 구현하여 전문성 확보.

## **3\. 모바일 특화 핵심 기능 및 요구사항 (Mobile-First Features)**

### **3.1 모바일 전용 기능 요약**

| 구분 | 모바일 특화 요구사항 | 우선순위 | 비고 |
| :---- | :---- | :---- | :---- |
| **UX** | Sticky Bottom 바 (하단 고정형 문의 영역) | P0 | 엄지손가락 범위 내 상시 노출 (전화 / 카톡 문의) |
| **UX** | 탭(Tap) 타겟 크기 최적화 | P0 | 터치 실수 방지를 위해 모든 버튼 ![][image1] 이상 확보 |
| **기능** | 모바일 원클릭 전화걸기 (tel:) 링크 | P0 | 모바일 전용, 터치 시 즉시 다이얼러 연동 |
| **기능** | 카카오톡 앱 다이렉트 실행 링크 | P0 | 인앱 브라우저 및 외부 브라우저 이탈 방지 |
| **성능** | 모바일 이미지 용량 다이어트 | P0 | 이미지 리사이징 및 지연 로딩(Lazy Loading) 적용 |
| **디자인** | 뷰포트 맞춤 1열 세로형 레이아웃 | P0 | 좌우 스크롤 배제, 직관적인 위아래 스크롤 구조 |
| **설계** | 쇼핑몰 아웃링크 교체 간소화 | P1 | 추후 스토어 주소 교체 시 모바일 UI 깨짐이 없도록 설계 |

## **4\. 모바일 전용 페이지 구조 및 스크롤 플로우 (Mobile IA)**

모바일 유저는 이탈이 매우 빠르기 때문에, 스크롤을 내리면서 자연스럽게 신뢰감을 얻고 최종 문의로 이어지도록 스토리라인을 수직 배치합니다.

### **\[모바일 원페이지 수직 구조\]**

1. **Mobile Hero Banner (상단 첫 화면)**  
   * **비주얼:** 텍스트가 잘 보이는 어두운 톤의 농장 배경 \+ 신선한 하스카프베리 클로즈업 컷.  
   * **타이틀:** "자연이 준 선물, 국산 하스카프베리" (모바일 화면 기준 2줄 이하 레이아웃).  
   * **메인 행동유도:** \[모바일 간편 문의 (카카오톡)\] 터치 영역 중심 설계.  
2. **Story Section (농장 및 재배 방식)**  
   * 모바일 가독성을 저해하는 긴 줄글 배제.  
   * "생산자 사진" \-\> "친환경 재배 인증 마크" \-\> "3줄 요약 스토리" 순의 카드 형태로 세로 배치.  
3. **Visual Benefits (C3G 효능 직관적 제시)**  
   * **인포그래픽 최적화:** 좌우가 넓은 PC용 그래프 대신, 모바일 세로 화면에 맞는 막대형 성분 비교 인포그래픽 적용 (안토시아닌 핵심 성분 'C3G' 함량 부각).  
4. **Product Card Section (상품 라인업)**  
   * 생과, 냉동과, 즙 등 상품군을 한 화면에 1개씩 카드 슬라이드(Swipe) 형식으로 배치하거나 직관적으로 수직 나열하여 모바일에서의 시선 분산을 최소화.  
5. **Mobile FAQ (자주 묻는 질문)**  
   * 초기 화면 크기를 절약하기 위해 '아코디언(Accordion) 탭 방식'을 적용. 터치 시에만 답변이 아래로 슬라이딩 노출되도록 디자인.  
6. **Mobile Footer (하단 정보)**  
   * 상호명, 대표자명, 농장 주소, 연락처 등 필수 정보 표기. 터치 시 즉시 지도 앱으로 이동할 수 있는 링크 연동 고려.

## **5\. 디자인 및 UI/UX 가이드라인 (Mobile UX Guideline)**

* **한 손 조작 영역(Thumb Zone) 최적화:**  
  * 가장 누르기 편한 하단 영역에 \[전화 문의\]와 \[카카오톡 문의\]로 구성된 2분할 Sticky 하단 바(고정 바)를 배치합니다.  
* **모바일 가독성 극대화:**  
  * 기본 글꼴 크기 ![][image2] 이상 유지 (아이폰 등의 브라우저에서 입력 폼 선택 시 자동 줌인 현상 방지).  
  * 줄간격(Line-height)은 최소 ![][image3] 이상 확보하여 좁은 화면에서도 텍스트가 뭉치지 않도록 디자인.  
* **컬러 스키마:**  
  * 하스카프의 진한 보라색(**Deep Purple**)과 자연의 유기농 이미지를 주는 연초록색(**Soft Green**)을 강조색으로 사용하되, 야외 햇빛 아래 모바일 화면에서도 잘 보이도록 명도 대비를 확실히 줍니다.

## **6\. 향후 모바일 스토어 연동 확장성 (Scalability)**

* **스토어 전환 모듈화:**  
  * 모바일 하단 고정 바 및 본문 영역에 있는 모든 \[오픈카톡 문의\] 링크를 네이버 스마트스토어 혹은 쿠팡 등의 \[구매하러 가기\] 아웃링크로 간편하게 교체할 수 있도록, 소스코드 최상단 변수(Constant Variable) 영역에서 URL 주소 한 번의 수정만으로 일괄 변경되도록 구현합니다.

eof

### **변경 및 추가된 주요 내용 요약**

* **모바일 전용 지표 추가:** 모바일 환경에서의 3G/LTE 로딩 성능(LCP, CLS 등)에 특화된 기술적 SEO 요구사항을 수립했습니다.  
* **한 손 조작(Thumb Zone) 설계:** 모바일 하단부에 상시 고정되는 Sticky Bottom Bar를 통해 '전화걸기'와 '카카오톡 오픈채팅'을 엄지손가락으로 쉽게 누를 수 있게 설계했습니다.  
* **세로형 콘텐츠 배치:** 모바일 화면 특성을 고려하여 가로형 그래프나 긴 본문을 배제하고, 아코디언 FAQ 및 세로형 인포그래픽, 카드식 레이아웃으로 개편했습니다.

수정된 모바일 중심 PRD를 확인해 보시고, 이를 토대로 실제 모바일 웹사이트의 목업(디자인 프로토타입)을 먼저 그려보는 단계로 넘어갈까요?

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAGIAAAAWCAYAAAA7FknZAAAC7UlEQVR4Xu1YPWhTURROsIKCKKjRNn83fwiiW0CpODmIizooCOrkUofiqNRJcFKX4iKEihQXySS4OhQHKbq2i9Ch4mSR4NClUOP3teemx+N7qSYl9IX7weHlfufcm/fOd8+5L0mlAgICAgICApKHarV6zDm3YHnBHviewxqVSuUExmkbELBDKJVK00h02/K5XC4P/iPsJYWA/SoWi29sXMAOQKqhHSUEuKV8Pp8z3CRsXHMB/SONpD6GzccJUS6Xj2sOFXGZprmAPkEBkNTbuM7FCLFRKbVa7SDHOCMOoY194JXjTCZzAP4xiHWRlQPfvkKhcBprnqrX63v/XK0/YO1RrPsial36eF9RviSA1dDkzXcRoiVi/MSD3sD1NWxF+Ve9WPBP4LoG+ybc95Qc7EjgAx8nsbMyv8PBlv26cUDMZ1jD8hQhit/14I7Gjc/5MT8zGSqkA/DnVLKY+JvGP0YfkvFE0SPgZmArrA4Vew22jgo6I+NF+O9vTdsemItprsENlPRK4A6awsO882MXIwS4C0wm7Knb3O1tmn5wJ0Jw15u54+TxXY8UPcL2wuSh3WXw+VUvScS6CxQjsZVASJ+/q7koIfg2hbhPeIU9ouLuiCDz/pyIE0LOjzZsSfOEk5Zn+X+FVAXFmMHZtN/6EwEkrC4JirNVxuHQvWKTS0CcS4j5ATvJsetBCKzxReZ02tb/wA1DRUQBD7PMxBjuFh50QnMC9v/FbDZ7lIM4ITA+L0JMKjrNM4E/FGVXs3VNKX9X+ErQ7QzzRylGLy1u1yFKCO5W7jjfgjzQCmrgp1PyRuSFKKnDWt7EmkwaW5zn3eZh3VLjdZofbwc3bG9NHniAWSbR2EZrIiDGPYzXcH3LBxX/e72GEyFgz2AtxH6VcdPH2O9h25K5HY62terfwBpnu+16bJDDrDTLDw3kVTf2Tz+nWhMTzB90PtEBA4QWwvoCBgj5h5at5aH1BQwI6NtXUQnXvbGP25iAaPwGuT0MSJVFd0EAAAAASUVORK5CYII=>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACsAAAAZCAYAAACo79dmAAACY0lEQVR4Xu2VvWtUQRTFd1EL0UZ0XbIf7+0XgmgRWIyIYqOFKdQiAQv/AC2CrWAhsbBQwcLCQmySRgw2tiKSPyKVaBFJrQQ0EDTG39nMxevoPBRJ2GIPXN675565c2fmznul0ggjjDBCCuV2u302Jj2yLOvneX6/1WrdaTQavTi+rWDih9hHbAPbpJibsUaguHFiH9Aclc9zElut1WqHYu22gSJOUsR0p9PJmHw5VSyxJWzd+YtaHOOOeN2OgInHUsVy3HUVxsKuObqM9oDzdw5FxTabzUvEvhM7j7urXq8fjDWVSmW/chBraHHiGHdcp9bv9/fE+v9CQbG74V9ga9gbCtkLV+b9Ezv91kQqkLE38p+9fzuEpBW3YVotKGg3sXlx+KfND5tRNv1vSBUbdmzQn3oaz/uMOMUdN8jBIu6V3GRwT6Ul9zHjFBdnC9Yp4E+5eBp/U6zvWXRn4L7CXTAulQPuFLaOdtbz+K+Ut9frVXi+LhXtpkdqIoGkc8S+EOsbp3dxmqRare4Tl8rhFvye73jVx+CmsG+MOef5QqQmCrG7BcUuWiukchQViz+Rb7XYkucLkZooxNoh4aRx9NgJ/DXfGqkc1jLYjOfxn6gVQsG6sFd8PInURAF2GWaNwL8qTjfbcakLtiBtt9s9bJzicCv2y2bMdRWswp3mV6g4JfqDLWNjpiPZOP47ni+x57yv5m6nBenDuAfYs2zr9/wZW7BFhZawObQBc9EXZ2CMvehz/zP0cSfRI+yxXSqPPDodfY5ksW4oEBc71NBRU+wKdiuODRXovcvs6LS3WDPCMOIH6CbXM7HpBWQAAAAASUVORK5CYII=>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAADUAAAAZCAYAAACRiGY9AAACXUlEQVR4Xu1VPUtjQRR9QawURCUGycfLh1josk1EG122WAULrRR/guAfEDtFbCwsZLFIt8UWgq2NhVgIKtguC8sKq2glKBYKIlHP8c0NN4PmmbjGZg5cMve8MzP3vDdz43kODg4ODgEimUzmi02+AhHf95cRhUQi0WU/rDtQyAriAlFEPKRSqVlbUwnQn2DekeQYXyF+aU3dkU6nB1DYRDabTaGY42pM5XK5Dsy5TSaTQ8yj0WgzXwzi3NZ+CFBIZzWmcMzi0P/DS5nWPOa34qdBcx+Gak3h64yb4/qNeTweb/cqmOFz6NcQM0gjwufz+Ubujbvcb6gI1hzDy/qqNdivD3wvx8KHolpT0G6Yo7aNAha8oJhBjP+gQF/pCtSBnzMUmwrnFTg2Zo/MCzrA3M8U8UiDu0Qs4lS0keMa1OGqtMj6FVGDqR1T3A7vkuJpYEvniN8oNqa4U8St5ND/MKaGheMxNnNLTQhcHvk1f4WrCL9GU/adAneHuOdYNY6fnjpyyDfJS65M8T4+Qc1dFe7dTalCyjbgpuRjsViTKYKFHfrBMSwLey3OEU5M6Xre3RS0S2bTZ02xKDEVtqaY0lyIqUGtfRFhprgQLmi35NBm/OBujGod8htVoDSFfftys3vKuAZTY1r7IkJMSXFFi/uOguYVV2oMKmcHu4duSjjT8XYlF1O64bzJFCeZQuw4RnSKzg++QKlYxf9FFFHYutGUfTkCe/SA36MOcYZY5f0xhT81HBXcl1HiaJpGLF3Zl/2v4J8h2vUINlnDxpP2cw0cuU8Mm3dwcHCoKx4Bd0bwsoILkxQAAAAASUVORK5CYII=>