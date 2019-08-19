Welcome to the lwrpa-uip-study wiki!

This repository is for RPA study using UiPath.

# Introduce UiPath

* https://www.youtube.com/watch?v=lgiChrgzzoU

UiPath는 Microsoft의 Workflow foundation에서 제공하는 기능들을 이용하여 만든 rpa툴입니다.

* https://docs.microsoft.com/ja-jp/dotnet/framework/windows-workflow-foundation/state-machine-workflows
* https://docs.uipath.com/studio/lang-ja/v2018.3/docs/state-machines

아이콘까지 완전히 똑같죠?
때문에 특정 문제가 생기면 .NetFramework의 문제일 가능성도 있어서 UiPath의 서포트만으로는 불가능할 수도 있습니다. 이럴 때는 MSDN의 workflow foundation의 문서들을 참고하시면 도움이 많이 됩니다.

그리고 위의 내용을 보시면 직감하셨듯이, 
UiPath는 MS에 완전 의존을 했기 때문에 Mac또는 linux버전을 만들 수 없습니다. 구조부터 바꾸어야 하는데 엔진 자체는 MS것을 쓰기 때문에 아마 영영 안되겠지요? 

그렇지만 Windows만으로 특화를 하였음에도 불구하고 대부분의 RPA가 필요한 업무는 Windows에서 하고 있기 때문에(대부분의 대기업의 업무 PC는 윈도우즈이기 때문) 큰 문제는 없으리라 봅니다. 
지금까지도 고객이 맥이기 때문에 안되요 한 곳은 없네요. (맥을 사용하는 정도의 규모는 작은 규모라 UiPath를 도입하기에는 예산 문제가 있음)

Mac을 사용하시는 유저라면 가상화를 하여 윈도우즈를 설치한 뒤에 UiPath를 설치하시면 됩니다.

UiPath는 MS의 .NetFramework위에서 돌아가기 때문에 아주 무겁고 엄청난 리소스를 필요로 합니다. 
때문에 웬만한 스펙이 아니면 Robot 서비스가 기동조차 하지 않아서 실행이 안될 수 있으니 Robot서비스가 기동하지 않는다면 스펙을 올리실 필요가 있습니다.


### 사용언어

사용할 언어 선택은 프로젝트를 처음 만들 때 선택이 가능합니다. 자신이 있는 언어를 이용하여 만들면 되는데, 대부분 개발을 하지 않은 사람들을 대상으로 만들려 하다보니 VB로 예제를 많이 올려놓았습니다.

* VB
  * Visual Basic을 이용하여 코드를 짤 수 있습니다.
* C#
  * C#이 익숙하신 분들은 이걸 선택하면 되는데, 의외로 문서가 없어서 고생을 많이 할 것 같습니다. MSDN에 의지할 수 밖에..

# Download

* https://www.uipath.com/platform-trial
  * Choose free trial, and register, then you can download on left menu

