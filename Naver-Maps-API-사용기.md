# Naver Maps API 사용기

## 🎯 선정한 이유

- 국내에서 가장 점유율이 높고, 제공하는 데이터가 가장 많다.
- 많은 사람들에게 친숙한 디자인이다.
- 최대 월 1억건까지 무료이며, 다른 지도 API보다 이용 한도가 높다.

## 🚧 사전에 해야할 일

### Application 등록

1. Naver Cloud Platform 접속 후 Services → AI·Naver API - Application 등록을 선택한다.

2. Android 앱을 개발할 것이므로 Moblid Dynamic Map을 선택하고, 나머지는 필요에 따라 적절히 추가해준다.

<img width="593" alt="스크린샷 2022-12-06 오후 2 18 24" src="https://user-images.githubusercontent.com/61190129/206241751-cdaa2b39-fdf8-4a03-899e-f428ce032a26.png">   

3. 만드려고 하는 앱의 Package 이름을 입력한다.

<img width="1067" alt="스크린샷 2022-12-06 오후 2 21 31" src="https://user-images.githubusercontent.com/61190129/206241771-0db86795-cda5-419e-8f34-d4c5b2f54d05.png">   

4. 발급받은 Cliend ID를 Project에 지정한다.

### 의존성 추가

1. 프로젝트 build.gradle에 다음 저장소 설정을 추가한다.

```groovy
allprojects {
    repositories {
        google()
        mavenCentral()
        maven {
            url 'https://naver.jfrog.io/artifactory/maven/'
        }
    }
}
```

2. 앱 모듈의 build.gradle에 다음 의존성을 추가한다.

```groovy
dependencies {
    // 네이버 지도 SDK
    implementation 'com.naver.maps:map-sdk:3.16.0'
}
```

3. 클라이언트 ID를 저장한다. 

## ✏️ 사용한 기능들

[API 문서](https://navermaps.github.io/android-map-sdk/guide-ko/1.html)

### 카메라 조작

- 카메라를 이동할 위치, 방법 등을 정의하는 클래스인 `CameraUpdate`객체가 필요하다.
- 주로 사용한 `CameraUpdate` 객체의 팩토리 메소드는 다음과 같다.

`scrollTo`

```kotlin
val cameraUpdate = CameraUpdate.scrollTo(LatLng(37.5666102, 126.9783881))
naverMap.moveCamera(cameraUpdate)
```

카메라의 대상 지점을 지정한 좌표로 변경한다.

목적지나 멤버를 선택했을 때 해당 위치로 이동하기 위해 사용했다.

`zoomTo`

```kotlin
val cameraUpdate = CameraUpdate.zoomTo(15.0)
naverMap.moveCamera(cameraUpdate)
```

카메라의 줌 레벨을 지정한 값으로 변경한다.

목적지나 멤버의 위치를 적절한 크기로 보여주기 위해 사용했다.

`fitBounds`

```kotlin
val cameraUpdate = CameraUpdate.fitBounds(LatLngBounds(southWest, NorthEast))
naverMap.moveCamera(cameraUpdate)
```

왼쪽 아래 좌표와 오른쪽 위의 좌표 그려지는 직사각형 영역이 온전히 보이게 카메라의 좌표와 줌이 조절된다.

멤버들의 위치를 한 눈에 볼 수 있는 버튼을 구현하기 위해 사용했다.

### 애니메이션

`animate`

```kotlin
val cameraUpdate = CameraUpdate
			.scrollTo(LatLng(37.5666102, 126.9783881))
			.animate(
				CameraAnimation.Easing, 1000
			)
```

애니메이션 유형, 지속 시간을 인자로 받고 있다.

`CameraAnimation.Easing`은 카메라를 부드럽게 가감속하며 이동하기 위해 사용한다.

### 마커

- 목적지와 멤버 위치를 표시하기 위해 사용했다.
- position 속성에 좌표를 지정한 후 map 속성에 지도 객체를 지정하면 된다.
- `Marker`에서 사용한 몇가지 속성은 다음과 같다.

```kotlin
marker.apply {
            position = LatLng(37.5666102, 126.9783881)
            map = naverMap
            icon = OverlayImage.fromResource(R.drawable.ic_member_marker)
            captionText = userName
            captionTextSize = 15.0f
            setCaptionAligns(Align.Top)
						globalZIndex = 15000
        }
```

`position`: 마커를 생성할 좌표

`map`: 표시할 지도 객체

`icon`: 마커 이미지

`captionText`: 마커에 표시할 텍스트

`captionTextSize`: 마커에 표시할 텍스트 크기

`setCaptionAligns`: 마커에 표시할 텍스트의 위치

`globalZIndex`: 마커가 다른 요소와 겹칠 때 어떤 마커가 상위에 노출되어야 하는지를 의미하는 값

---

## ❓고민했던 것들

### Member 클래스가 Marker 클래스를 가져도 될까?

약속 상세 화면에서 UI에 표시할 Member 데이터를 가지고 있는 MemberUiModel 클래스가 있다.

```kotlin
data class MemberUiModel(
    val userCode: String,
    val userName: String,
    val isArrived: Boolean = false
)
```

`isArrived` 변수의 경우, 유저가 목적지에 도착했는지 여부를 UI에 표시해야 하기 때문에 가지게 되었다.

그렇다면 Member마다 Marker를 찍어줘야 하니 Marker타입 변수도 하나씩 가지게 하면 되지 않을까??

이 부분에 대해서 토의를 진행했다.

<img width="744" alt="스크린샷 2022-12-07 오전 2 54 24" src="https://user-images.githubusercontent.com/61190129/206242197-3dc4fb67-d8e6-4255-8e54-46bcf0c10bfa.png">

위 코드는 `Marker` 클래스 내부 코드 중 일부이다.

클래스가 View에 대한 정보를 여럿 가지고 있기 때문에, UiModel 안에서 들고 있는건 적합하지 않다고 판단했다.

따라서, `MapManager` 클래스 안에서 `userCode`를 key로 가지고, `Marker`를 value로 가지는 HashMap을 가지는 방식으로 구현하게 되었다.