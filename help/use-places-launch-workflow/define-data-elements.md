---
title: 데이터 요소 정의
description: 이 섹션에서는 Experience Platform Launch for Places에서 데이터 요소를 만들고, 사용하고, 게시하는 방법에 대해 설명합니다.
exl-id: 57e88a37-0b0b-4064-ab72-382a36a0d01d
TQID: 'https://experienceleague.adobe.com/NQ83uUZJtNglAcxD6HNl4Gw1Y8-0-uqfu-hH8H0EITg'
product_v2:
  - id: a829a185-511f-4bf8-8dcf-9e684f8011cf
    internal-label: Advertising
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: e43347a8-f2c5-4aa4-8623-6f13875d7e3a
    internal-label: Target
  - id: edbd1a0e-46c8-49da-8c10-dba9ec80bba9
    internal-label: Experience Platform
feature_v2:
  - id: e08599ea-8888-4294-ba74-3ba0a7762a46
    internal-label: Data collection tags
  - id: d2a6cbf4-df32-480f-909e-b42f66dcb9f0
    internal-label: Places
subfeature_v2:
  - id: f9a2105e-7a47-4e85-9193-31a519a2cb83
    internal-label: Data collection tags data elements
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
source-git-commit: 1b8be32cf474f0f65c484158870ece14f7c75ecd
workflow-type: tm+mt
source-wordcount: '488'
ht-degree: 1%
---
# 데이터 요소 정의 {#define-data-elements}

다음 정보는 데이터 요소와 이러한 요소를 만들고 게시하는 방법을 이해하는 데 도움이 됩니다.

## 데이터 요소 정보

데이터 요소는 애플리케이션의 데이터 사전의 빌딩 블록이며 마케팅 및 광고 기술 전반에 걸쳐 데이터를 수집, 구성 및 전달하는 데 사용됩니다.

데이터 요소는 값을 방문자 ID, 통신사 이름, Advertising ID, 푸시 ID 등에 매핑할 수 있는 변수입니다. Experience Platform Launch에서 변수 이름으로 이 값을 참조할 수 있습니다. 이 데이터 요소 컬렉션은 규칙(이벤트, 조건 및 작업)을 작성하는 데 사용할 수 있는 정의된 데이터 사전이 되며, 이 사전은 Experience Platform Launch에서 공유되며 속성의 확장과 함께 사용할 수 있습니다.

위치 확장을 사용하면 다음 대상의 값을 참조할 수 있습니다.

* 현재 POI: 고객이 현재 위치한 POI를 가리킵니다.

  사용자가 여러 POI에 있는 경우, 순위가 더 높은 라이브러리에 속하는 POI가 선택됩니다. 여러 POI가 가장 높은 순위 라이브러리에 속하는 경우 반경이 가장 작은 POI가 선택됩니다.
* 마지막으로 종료한 POI: 사용자가 종료한 가장 최근 POI를 가리킵니다.
* 마지막으로 입력한 POI. 사용자가 입력한 POI 중 가장 최근 POI를 참조합니다.

각 POI에는 다음 데이터 참조가 포함되어 있습니다.

* **[!UICONTROL 범주]**: POI의 범주
* **[!UICONTROL 구/군/시]**: POI의 구/군/시
* **[!UICONTROL 국가]**: POI의 국가
* **[!UICONTROL 위도]**: POI의 위도
* **[!UICONTROL 경도]**: POI의 경도
* **[!UICONTROL 메타데이터]**: POI의 사용자 지정 메타데이터
* **[!UICONTROL 이름]**: POI의 이름
* **[!UICONTROL 반경]**: POI의 반경
* **[!UICONTROL 지역 ID]**: POI의 ID
* **[!UICONTROL 지역/주]**: POI의 지역, 시/도 또는 주

### 데이터 요소 만들기

1. 앱의 속성 페이지에서 **[!UICONTROL 데이터 요소]** 탭을 클릭합니다.

1. **[!UICONTROL 새 데이터 요소 만들기]**&#x200B;를 클릭합니다.

1. 설치된 확장 목록에서 **[!UICONTROL 위치]**&#x200B;를 찾습니다.

1. **[!UICONTROL 데이터 요소 유형]** 드롭다운 목록에서 이 데이터 요소에 대한 데이터 참조를 선택합니다.

1. POI 대상을 선택합니다.

1. 이 데이터 요소가 사용자 지정 메타데이터 참조인 경우 메타데이터 키를 선택합니다.

1. 데이터 요소의 이름을 입력하고 **[!UICONTROL 저장]**&#x200B;을 클릭합니다.

   ![데이터 요소 만들기](/help/assets/create-de-7-v3.png)


## 데이터 요소 사용

데이터 요소가 만들어진 후 데이터 요소 선택기가 있으면 모든 규칙 구성 요소의 데이터 요소를 사용할 수 있습니다.

![데이터 요소 사용](/help/assets/use-de-v2.png)

데이터 요소 선택기가 규칙 구성 요소에 없으면 데이터 요소 이름을 **[!UICONTROL %%]** 토큰으로 래핑하여 데이터 요소를 사용할 수 있습니다.
예를 들어 데이터 요소 이름이 **[!UICONTROL 마지막 POI 도시]**&#x200B;인 경우 **[!UICONTROL 마지막 POI 도시]**&#x200B;를 텍스트 입력에 추가할 수 있습니다.


## 데이터 요소 게시

데이터 요소가 규칙 구성 요소에서 사용되는 경우 이러한 데이터 요소도 라이브러리에 포함되고 게시되어야 합니다.
