## ❓고민했던 것들
### Map과 관련된 로직 분리하기

약속 멤버들의 위치를 마커로 표시하고, 해당 위치로 이동하려면 지도의 카메라도 이동해야 했다.

구현해야했던 기능들과 필요한 값을 몇 개 적어보았다.

- 목적지나 멤버 선택 → 위치 좌표 및 카메라 이동, 카메라 줌 레벨, 애니메이션 지정 등
- 멤버들 위치 한 눈에 보기 → 왼쪽 아래 좌표와 오른쪽 좌표
- 마커 표시 → 위치 좌표, 이름을 표시할 텍스트, 마커 이미지 등

카메라를 이동하고 줌 레벨을 조정하고, 애니메이션을 지정하는 코드는 반복되서 사용되고 있었고, 

왼쪽 아래 좌표와 오른쪽 좌표를 계산해서 직사각형을 그리는 작업도 복잡해서 분리할 필요가 있었다.

마커를 표시하는 경우 역시 위치나 이름을 제외하면 함수가 반복되는 작업을 수행하고 있었다. 

이런 함수들을 Activity에 넣고 나니, Activity내 코드의 양이 많아서 Merge하는데 어려움이 있었다.
   
그리고 반복되는 코드도 많이 보였다. 예를 들면 다음과 같다.

<img width="659" alt="스크린샷 2024-03-17 오후 10 01 55" src="https://github.com/boostcampwm-2022/android03-Promise/assets/61190129/16fc2f73-8b13-4d24-83ec-b1656a3e8913"><br>
Activity 내에서 목적지와 멤버 마커를 표시하는 코드인데, 똑같은 코드가 반복되고 있다.<br><br>

그래서 MapManager 클래스를 하나 만들어서 역할을 분리하기로 결정했다.

```kotlin
class MapManager(val map: NaverMap) {
	// 카메라 이동
	// 마커 표시
	// 위치 업데이트
	// ...
}
```

<img width="823" alt="스크린샷 2024-03-17 오후 10 09 17" src="https://github.com/boostcampwm-2022/android03-Promise/assets/61190129/62924cbc-341c-4a86-89b1-54259a403906"><br>

추가적으로, map 관련 기능을 사용하기 위해서는 NaverMap 객체가 필요한데, 이를 Activity 코드 내에서 일일히 대입해주는 과정을 생략할 수 있었다.<br>

생성자에 들어가는 NaverMap 객체는, Activity의 onMapReady 콜백이 실행될 때 넣어준다.

```kotlin
class PromiseDetailActivity : AppCompatActivity(), OnMapReadyCallback {
	private lateinit var mapManager: MapManager
	// ...

	override fun onMapReady() {
		mapManager = MapManager(map)
	}

	// ...
}
```

MapManager 클래스를 만들면서, 단일 책임 원칙, 결합도와 응집도에 대해서도 고민해보게된 계기가 되었다.

더 자세한 내용은 다음의 Commit들을 참고해주세요.  
- DetailActivity에 지도 관련 기능을 모두 넣었을 때의 코드: [467472d](https://github.com/boostcampwm-2022/android03-Promise/commit/ea03897ffeb02feb5096105c1d6a769501cee701#diff-39963da2a95f17ba0bac566360551af9cabea6a851b2d892bccd78770776080b)   
- DetailActivity에서 각자 만든 코드를 합치는 과정: [ea03897](https://github.com/boostcampwm-2022/android03-Promise/commit/ea03897ffeb02feb5096105c1d6a769501cee701), [c22b52e](https://github.com/boostcampwm-2022/android03-Promise/commit/c22b52ef5c5113869e8c799ed4c5ad4522166e6a)
- MapManager 클래스를 분리한 코드: [c4a2279](https://github.com/boostcampwm-2022/android03-Promise/commit/c4a2279155c434bbb5109933172a41ac724a0d7a)

---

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