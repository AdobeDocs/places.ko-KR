---
title: Places Service 속성에 대한 규칙 만들기
description: 위치 SDK은 현재 위치를 추적하고, 현재 위치 주변에 구성된 POI를 모니터링하고, 이러한 POI에 대한 시작 및 종료 이벤트를 추적합니다.
exl-id: dd5aa7ac-55f9-44dc-8632-e483ef3b91a0
TQID: 'https://experienceleague.adobe.com/jyGVmk-oKX6-5vxZBx6Mz-QF8SBYxAWssvAxJ0QLYWQ'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: e55547f1-a1ff-40c6-8978-026e40ab7fa4
    internal-label: Analytics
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
source-wordcount: '939'
ht-degree: 12%
---
# 시작 및 종료 규칙 만들기 {#create-entry-exit-rules}

모바일 애플리케이션에 설치된 위치 확장 및 지역 모니터링 솔루션을 사용하면 위치 시작 및 종료 이벤트를 포함하여 위치 데이터를 트리거하거나 조건화한 규칙을 Adobe Experience Platform Launch에서 만들 수 있습니다.

## 규칙

이벤트, 조건 및 작업으로 구성된 규칙을 구성할 수 있습니다. 각 규칙은 다음과 같이 구성됩니다.

* 하나 이상의 이벤트
* (선택 사항) 조건
* 하나 이상의 작업

### 위치 서비스 이벤트

위치 서비스는 규칙을 실행할 수 있는 다음 이벤트를 제공합니다.

* **POI를 입력하십시오**. 이 이벤트는 고객이 구성한 POI를 입력할 때 위치 SDK에 의해 트리거됩니다.
* **POI 종료**: 고객이 구성한 POI를 종료할 때 위치 SDK에 의해 트리거됩니다.

### Places 서비스 조건

조건은 작업을 수행하기 위해 이벤트와 연결된 데이터 또는 해당 인스턴스에서 확장의 공유 상태가 충족해야 하는 기준을 정의합니다. 예를 들어, 샌프란시스코 시에만 있는 커피숍 입구에서 작업을 트리거하는 조건을 설정할 수 있습니다.

위치 SDK은 다음 상태를 유지 관리합니다.

* 현재 POI: 고객이 현재 위치한 POI를 가리킵니다.
* 마지막으로 종료한 POI: 고객이 종료한 가장 최근 POI를 가리킵니다.
* 마지막으로 입력한 POI(고객이 입력한 POI 중 가장 최근 POI를 나타냄)

각 POI에는 다음 데이터 요소가 포함되어 있습니다.

* ID
* 이름
* 위도/경도
* 반경
* 도시, 국가, 주, 범주 등 메타데이터

### 작업

작업은 실행된 이벤트에 대한 규칙 조건이 충족되면 앱에서 응답하는 작업을 정의합니다. 예를 들어 고객이 POI를 입력할 때 모바일 장치에 표시할 시작 메시지를 구성할 수 있습니다.

## 규칙 만들기: 예

>[!CAUTION]
>
>이 예에서는 사용자가 미국의 모든 커피숍에 대한 POI 라이브러리를 생성한 것으로 가정합니다. POI 및 라이브러리 만들기에 대한 자세한 내용은 [여러 라이브러리 관리](https://experienceleague.adobe.com/docs/places/using/poi-mgmt-ui/manage-libraries-in-the-places-ui.html?lang=ko)에서 [POI 만들기](/help/poi-mgmt-ui/create-a-poi-ui.md) 및 *라이브러리 만들기*&#x200B;를 참조하십시오.

다음 절차는 San Francisco에서 커피숍에 들어갈 때 Slack으로 다시 게시물을 전송하는 규칙을 만드는 방법의 예입니다.

이벤트, 조건 및 작업은 다음 방법으로 정의됩니다.

* **이벤트**: 시작 이벤트 배치.
* **조건**: **현재 POI**&#x200B;를 위한 도시는 샌프란시스코임
* **작업**: 고객이 입력한 커피숍 이름을 Slack으로 포스트백을 보냅니다.

### 사전 요구 사항

규칙을 만들기 전에 Adobe Experience Platform Launch에서 데이터 요소를 만들어야 합니다. 데이터 요소는 포스트백 메시지에서 POI에 대해 필요한 정보를 자동으로 채웁니다.

Experience Platform Launch에서 데이터 요소를 만들려면 다음을 수행하십시오.

1. **데이터 요소** 탭을 클릭합니다.
1. **데이터 요소 추가**&#x200B;를 클릭합니다.
1. 이름을 입력하십시오(예: **현재 커피숍 이름**).
1. **확장** 드롭다운 목록에서 **위치 - Beta**&#x200B;을(를) 선택합니다.
1. **데이터 요소**&#x200B;에서 **구/군/시**&#x200B;를 선택합니다.
1. 오른쪽 창에서 **현재 POI**&#x200B;를 선택합니다.
1. **저장**&#x200B;을 클릭합니다.

### Experience Platform Launch for Places Service에서 규칙 만들기

![규칙 만들기](/help/assets/placesrule.png)

1. Experience Platform Launch에서 **[!UICONTROL 규칙]**&#x200B;탭을 클릭합니다.
1. **[!UICONTROL 규칙 추가]**&#x200B;를 클릭합니다.
1. 규칙의 이름을 입력합니다(예: **[!UICONTROL SF의 커피숍 항목 추적]**).

### 이벤트 만들기

1. 이벤트 섹션에서 **[!UICONTROL + 추가]**&#x200B;를 클릭합니다. 이벤트는 규칙을 언제 실행할지 결정합니다.
1. **[!UICONTROL 확장]** 드롭다운 목록에서 **[!UICONTROL 위치 - Beta]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL 이벤트 유형]** 드롭다운 목록에서 **[!UICONTROL POI 입력]**&#x200B;을 선택합니다.
1. **[!UICONTROL 이름]**&#x200B;에 이벤트의 이름을 입력합니다(예: **[!UICONTROL 커피숍 입력]**).
1. **[!UICONTROL 변경 내용 유지]**&#x200B;를 클릭합니다.

### 조건 만들기

1. 조건 섹션에서 **[!UICONTROL +추가]**&#x200B;를 클릭합니다. 조건은 수행할 작업에 대해 어떤 기준을 충족해야 하는지 결정합니다.
1. **[!UICONTROL 논리 유형]**&#x200B;에서 일반을 선택합니다. 그러면 조건이 충족되는 경우 작업을 실행할 수 있습니다.
1. **[!UICONTROL 확장]** 드롭다운 목록에서 **[!UICONTROL 위치 - Beta]**&#x200B;을(를) 선택합니다.
1. **[!UICONTROL 조건 유형]**&#x200B;에서 **[!UICONTROL 구/군/시]**&#x200B;를 선택합니다.
1. 조건 이름을 입력하십시오(예: **[!UICONTROL SF의 커피숍]**).
1. 오른쪽 창에서 **[!UICONTROL 현재 POI]**&#x200B;를 클릭하고 드롭다운 목록에서 **[!UICONTROL 샌프란시스코]**&#x200B;를 도시 중 하나로 선택합니다.
1. **[!UICONTROL 변경 내용 유지]**&#x200B;를 클릭합니다.

### 동작 만들기

1. **[!UICONTROL 작업]** 섹션에서 **[!UICONTROL + 추가]**&#x200B;를 클릭합니다.
1. **[!UICONTROL 확장]** 드롭다운 목록에서 기본 **[!UICONTROL Mobile Core]** 옵션을 선택한 상태로 둡니다.
1. 작업 유형을 선택합니다(예: **[!UICONTROL 포스트백 보내기]**).

   a. **[!UICONTROL URL]**&#x200B;에 Slack의 포스트백 URL(예: `https://hooks.slack.com/services/`)을 입력하십시오.

   b. 게시물 본문을 보내려면 **[!UICONTROL 게시물 본문 추가]** 확인란을 선택하십시오.

   c. **[!UICONTROL 게시물 본문]**&#x200B;에서 게시물 본문을 추가하십시오. 예: `{ "text": "A customer has entered" }`

   c. **[!UICONTROL application/json]**&#x200B;과 같은 콘텐츠 형식을 입력하십시오.

   d. 시간 제한 값(예: **[!UICONTROL 5]**)을 선택하십시오.

1. **[!UICONTROL 변경 내용 유지]**&#x200B;를 클릭합니다.

### 규칙 게시

1. 규칙을 활성화하려면 게시해야 합니다. Experience Platform Launch에서 규칙을 게시하는 방법에 대한 자세한 내용은 [게시](https://experienceleague.adobe.com/docs/experience-platform/tags/publish/overview.html?lang=ko)를 참조하십시오.

### 시작 및 종료 이상의 사고

Places Service 지오펜스 항목 및 종료를 사용하여 Experience Platform Launch에서 규칙을 트리거하는 방법은 매우 강력하지만, 위치 데이터를 다른 이벤트가 실행되는 조건으로 사용할 수도 있습니다. 예를 들어 앱 내의 특정 trackAction 호출 이벤트를 기반으로 Mobile Core Track Action 이벤트 트리거를 실행할 준비가 되도록 할 수 있습니다. 이 이벤트를 기반으로 작업을 수행하기 전에 이벤트에 추가 위치 조건을 배치할 수 있습니다. 예를 들어 구매 `trackAction` 이벤트가 발생하면 인앱 설문 조사를 열고 사용자의 현재 위치에 특정 위치 서비스 메타데이터가 포함된 경우 **만**&#x200B;합니다.

![조건 만들기](/help/assets/places-condition.png)
