## 🔖 요약

- 객체의 속성을 가변이었기 때문에 어느 시점에 변경되는지 추적하기 어려웠다.
- RecyclerView가 업데이트 되지 않았던 이유는 원래 객체의 속성이 어느순간 변경되어 있었기 때문이었다.
- 문제를 해결하고나서 RecyclerView의 업데이트 방식과 DiffUtil에 대해서도 학습해보았다.

## ❗문제 상황

![스크린샷 2022-12-14 오후 10 09 36](https://user-images.githubusercontent.com/61190129/207664717-264bfda4-fc9e-4c6d-8c68-84c1701bf06d.png)

- 친구 목록에서 친구를 선택하면 초대할 멤버 목록에 추가
- 중복 선택 방지를 위해 이미 선택한 친구를 비활성화 표시
- data class 내부에 Boolean 변수를 추가해서 해결하려고 시도

→ 원하는 대로 리스트가 업데이트 되지 않았다.

## 💡 해결 과정

- 인자로 들어오는 user는 복사되어 들어온다고 생각했다.
- 멤버 목록에 추가하기 위해 대입받은 변수의 isSelected 변수를 true로 바꾸고 넣어주려고 시도했다.
- 디버깅 해본 결과 원본 객체의 isSelected 변수도 true로 바뀌어있었다!

```kotlin
fun addMemberItems(user: User) {
    if (members.value?.contains(user) == false) {
	//친구를 선택할 때 isSelected를 true로 변경한다.
	//이 시점에서, 이미 원본 객체의 속성 값도 바뀌었다.
        user.isSelected = true

        members.value = members.value?.plus(user)

        friends.value = friends.value?.map {
            if(it.userCode == user.userCode) {
		//원본 객체 속성이 이미 변경되어 있었기 때문에, 업데이트 되지 않음!
                it.isSelected = true
            }
            it
        }
    }
}
```

- 이 문제를 해결하기 위해, copy() 함수를 이용해서 새 객체를 반환하도록 수정해주었다.

```kotlin
friends.value = friends.value?.map {
            if(it.userCode == user.userCode) it.copy(isSelected = true) else it
        }
```

## ❓ 고민했던 것들

### DiffUtil의 callback에서는 어떤 기준으로 객체를 비교할까?

```kotlin
class UserDiffItemCallback : DiffUtil.ItemCallback<User>() {
    override fun areItemsTheSame(oldItem: User, newItem: User): Boolean {
        return oldItem.userCode == newItem.userCode
    }

    override fun areContentsTheSame(oldItem: User, newItem: User): Boolean {
        return oldItem == newItem
    }
}
```

- areContentsTheSame에서 객체 비교를 위해 사용한 == 연산자는 Kotlin의 경우 내부적으로 equals() 함수를 호출하므로, 내부의 값이 같으면 true를 반환한다. 참고로 주소 값까지 비교하려면 ===을 사용해야한다.
- areItemsTheSame이 true이고 areContentsTheSame이 false, 즉 같은 항목인데 내용이 바뀌었다면 DiffUtil은 getChangePayload 함수를 실행해 변경 사항에 대한 “payload”를 가져온다.

### 그렇다면 payload는 무엇일까?

![스크린샷 2022-12-15 오전 1 07 59](https://user-images.githubusercontent.com/61190129/207665318-9d51015d-7100-4413-b358-8cd794e39492.png)

- notifyItemChanged 함수를 실행할 때 payload를 지정할수 있다.
- payload가 null이라면 기존의 모든 payload를 지우고, onBindViewHolder가 호출될 때까지 향후 페이로드를 방지한다.

![스크린샷 2022-12-15 오전 1 13 13](https://user-images.githubusercontent.com/61190129/207665436-a19f3e9d-1c2a-46a8-b820-02749f861ca2.png)

- 이렇게 설정한 payload는 onBindViewHolder가 실행될 때 개발자가 적절한 처리를 해줄 수 있다.
- payload가 null이 아니라면 원래 데이터가 부분적으로 수정되고, null이라면 데이터 전체가 다시 업데이트된다.
- notify로 전달된 payload를 onBindViewHolder에서 항상 수신한다고는 할 수 없다. 만약 view가 화면에 attach되지 않았다면, notify의 payload는 삭제된다.

간단히 코드로 나타내면 다음과 같다.

```kotlin
//ViewHolder
itemView.setOnClickListener {
	//payload로 값을 전달
	notifyItemChanged(adapterPosition, "onClick")
}

//Adapter
override fun onBindViewHolder(holder: ViewHolder, position: Int, payloads: List<Any>) {
    if(payloads.isNotEmpty()) {
	//payload 타입, 값에 따라 적절한 처리
    } else {
	super.onBindViewHolder(holder, position, payloads)
    }
}
```

### 그런데 왜 payload는 List 타입이지?

- 공식문서에는 “병합 목록” 이라는 용어를 사용하고 있는데 잘 이해되지는 않았고, 정보도 많지는 않았다.
- 같은 position의 holder에 여러 가지 종류의 payload로 업데이트 할 수 있기 때문이라고 이해했다. 이를테면, 한 항목에 대해 아이콘 변경, 텍스트 변경 등 여러 업데이트를 위해 List로 받는다고 할 수 있다.
- 그래서인지 List의 타입 파라미터도 Any로 받고 있다.

### 그래서 결론은?

- DiffUtil의 ItemCallback을 이용해 객체를 비교하고 바뀌었다면 getChangePayload함수가 실행된다.
- getChangePayload 함수는 따로 override해서 구현하지 않는다면 null을 반환한다. 필자는 따로 구현해주지 않았기 때문에 바뀐 객체로 새로 업데이트가 될 것이다.
- 위에서 설명한 문제에 payload를 사용해서, 새 객체로 바꿔주는 것이 아니라 항목의 텍스트 색상만 바꿀 수도 있지 않을까 하는 생각이 들었다.

### 학습하고 발표했던 자료
[노션 링크](https://teal-mouth-6a3.notion.site/11-25-0ba109ea1d9c4428847fe6e8b005a31f?pvs=4)