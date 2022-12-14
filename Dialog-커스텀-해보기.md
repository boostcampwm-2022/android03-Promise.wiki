# Dialog

**대화상자**

- 사용자에게 결정을 내리거나 추가 정보를 입력하라는 메세지를 표시하는 작은 창
- **화면을 가득 채우지 않으며** `모달 이벤트(Modal Events)`에 사용됨

### 모달 이벤트?


- **Modal Event**란 어플리케이션 상호작용(interaction)이 막히고 사용자의 입력을 기다리는 이벤트
- 즉, **사용자가 다음으로 계속 진행하기 전에 입력을 강제하는 이벤트**이다!

**Dialog Subclass**

- `AlertDialog`
    - 한 **레이아웃 안에 추가할 수 있는 항목들**을 표시할 수 있는 대화상자
    
    ```kotlin
    //AlertDialog
    AlertDialog.Builder(context)
    	.setTitle("제목")
    	.setMessage("본문 내용")
    	.setPositiveButton(R.string.ok,
    		DialogInterface.OnClickListener { dialog, id ->
    		    // 확인 버튼 눌렀을 때
    	})
    	.setNegativeButton(R.string.cancel,
    		DialogInterface.OnClickListener { dialog, id ->
    		    // 취소 버튼 눌렀을 때
    	})
    	.create()
    
    //MaterialAlertDialog
    MaterialAlertDialogBuilder(context)
    	.setTitle("제목")
    	.setMessage("본문 내용")
    	.setPositiveButton(R.string.ok) { dialog, which ->
    	   // 확인 버튼 눌렀을 때
    	}
    	.setNegativeButton(R.string.cancel) { dialog, which ->
    	   // 취소 버튼 눌렀을 때
    	}
        .show()
    ```
    
- `DatePickerDialog`
    - **날짜 선택**이 가능한 UI가 정의된 대화상자
    
    ```kotlin
    //DatePickerDialog
    DatePickerDialog(
    	context, 
    	DatePickerDialog.OnDateSetListener { datePicker, year, month, day ->
            //날짜 선택되었을 때
        }, year, month, day
    ).show()
    
    //MaterialDatePicker
    MaterialDatePicker.Builder.datePicker()
        .setTitleText("제목")
        .setSelection(cal.timeInMillis)
        .setInputMode(MaterialDatePicker.INPUT_MODE_CALENDAR)
        .build()
    ```
    
- `TimePickerDialog`
    - **시간 선택**이 가능한 UI가 정의된 대화상자
    
    ```kotlin
    //TimePickerDialog
    TimePickerDialog(
        this,
        TimePickerDialog.OnTimeSetListener { timePicker, hour, minute -> 
            //시간 선택되었을 때
        }, hourOfDay, minute, isSystem24Hour
    ).show()
    
    //MaterialTimePicker
    MaterialTimePicker.Builder()
    	.setTitleText("제목")
        .setTimeFormat(TimeFormat.CLOCK_24H)
        .setHour(cal.get(Calendar.HOUR_OF_DAY))
        .setMinute(cal.get(Calendar.MINUTE))
        .setInputMode(MaterialTimePicker.INPUT_MODE_CLOCK)
        .build()
    ```
    
- ~~`ProgressDialog`~~
    - **진행률 표시줄**이 있는 UI가 정의된 대화상자
    
    - 현재는 사용자 상호작용이 되지 않는다는 문제로 **지원이 중단된 상태**이다.
        - 기존 다이얼로그에 `ProgressBar`를 추가하는 방식으로 대체 가능하다.

---

# DialogFragment

- Android 3.0(API 11)부터 추가된 지원 라이브러리 클래스
- **다양한 디자인 요소와 추가적인 사용자 상호작용**을 구현하기 위해 등장
<img src="https://user-images.githubusercontent.com/78994323/207690821-c4717cc2-e1bb-4a52-8469-474a1c227d52.png" width="25%" />
<img src="https://user-images.githubusercontent.com/78994323/207690862-cbca4400-6574-4196-8921-d4fbc8bb42ef.png" width="25%" />


- 간단한 목록 선택의 경우 ListAdapter를 지정하여 출력해줄 수 있다. ([링크](https://developer.android.com/guide/topics/ui/dialogs#AddingAList))

**Custom Layout**

```kotlin
class StartGameDialogFragment : DialogFragment() {
     override fun onCreateDialog(savedInstanceState: Bundle?): Dialog {
         return activity?.let {
              val builder = AlertDialog.Builder(it)
              // LayoutInflater 가져오기
              val inflater = requireActivity().layoutInflater;

              // Layout을 가져와 view를 전달
              builder.setView(inflater.inflate(R.layout.dialog_signin, null))
                  // Add action buttons
                  .setPositiveButton(R.string.signin,
                     DialogInterface.OnClickListener { dialog, id ->
                        // OK 버튼을 눌렀을 때
                     })
                  .setNegativeButton(R.string.cancel,
                     DialogInterface.OnClickListener { dialog, id ->
                        getDialog().cancel()
                     })
              builder.create()
         } ?: throw IllegalStateException("Activity cannot be null")
     }  
}
```

- 기존에 간단한 텍스트 입력이나 목록 선택과는 다르게 **복잡한 레이아웃이나 별도의 상호작용을 구현**하기 위해 다이얼로그를 커스텀할 수 있음

```kotlin
 val newFragment = StartGameDialogFragment()
 newFragment.show(supportFragmentManager, "TAG")
```

- 이후 `DialogFragment.show()` 를 호출하여 다이얼로그를 보여준다.

---

# **DialogFragment = Fragment ??**

<img src="https://user-images.githubusercontent.com/78994323/207691785-9a3e5370-35c3-45ba-b939-4179b96afa93.png" height="80%" />

- **부분적으로 나타난 화면(다이얼로그) → 전체화면이나 프래그먼트**로 추가하는 경우
- 다이얼로그 이외에 사용할 목적으로 생성
    - Fragment를 상속받고 있기 때문에 가능하지 않을까?
    
- **다이얼로그로만 사용할 목적이라면 주의할 점**
    
<img src="https://user-images.githubusercontent.com/78994323/207691990-45badd6d-4837-4c93-8b95-05b0dddd1a17.png" height="80%" />
    

- `onCreateView()`와 `onViewCreated()`같은 콜백을 구현하지 않아야 한다.
    
    **생각해보자..**
    
    1. 내부적으로 `onCreateDialog()` 호출되면 `onViewCreated()`가 불리지 않는다.
    2. `onViewCreated()`를 불리게 하면 되지 않을까?
    3. `onCreateView()`을 구현하면 불리겠지?
    - `override onCreateView()`을 **구현해야** `Fragment`로써 동작될 수 있다.
    
    [(진짜인지 확인해야지)](https://developer.android.com/guide/topics/ui/dialogs#FullscreenDialog)
    
    **DialogFragment as Fragment**
    
    ```kotlin
    class CustomDialogFragment : DialogFragment() {
        override fun onCreateView(
            inflater: LayoutInflater,
            container: ViewGroup?,
            savedInstanceState: Bundle?
        ): View {
            // 다이얼로그에 사용되는 Layout으로 뷰 반환
            return inflater.inflate(R.layout.purchase_items, container, false)
        }
    
            /* Dialog로 동작될 때만 호출된다! */
        override fun onCreateDialog(savedInstanceState: Bundle): Dialog {
            val dialog = super.onCreateDialog(savedInstanceState)
            dialog.requestWindowFeature(Window.FEATURE_NO_TITLE)
            return dialog
        }
    }
    ```
    
    - `Dialog`로써 생성될 때 → `onCreateDialog()` 호출
    - `Fragment`로써 생성될 때 → `onCreateView()` 호출 / `onCreateDialog()`호출 안함
    
    ```kotlin
    fun showDialog() {
        val fragmentManager = supportFragmentManager
        val newFragment = CustomDialogFragment()
    
        if (isFragment) {  // Fragment 일 경우
            val transaction = fragmentManager.beginTransaction()
            transaction.setTransition(FragmentTransaction.TRANSIT_FRAGMENT_OPEN)
            transaction
                    .add(android.R.id.content, newFragment)
                    .addToBackStack(null)
                    .commit()
        } else {           // Dialog 일 경우
            newFragment.show(fragmentManager, "dialog")
        }
    }
    ```
    

### DialogFragment Lifecycle

- 기본적으로 `DialogFragment`는 `Fragment`를 상속받고 있기 때문에 동일한 라이프사이클을 지닌다.
- 하지만 내부적으로 `Dialog`와 `Fragment`생명주기를 함께 정리한 **별도의 생명주기를 가지고 있다!**
    
    
    | 콜백 | 설명 |
    | --- | --- |
    | onCreateDialog()* | Dialog가 생성될 때
    (Dialog를 관리하고 보여주기 위해Fragment에게 제공한다.) |
    | onDismiss() | Dialog 가 사라지거나dismiss()가 호출되었을 때 |
    | onCancel() | Dialog가 취소되거나 cancel()이 호출되었을 때 |
    - **Dismiss VS Cancel**
        - **`dismiss()`**
            - **UI 화면에서 Dialog가 사라졌을때 호출된다.**
            - UI 스레드가 `WindowManager`를 사용하여 다이얼로그를 제거하는 것을 말한다.
            - 예시로 아래와 같은 경우에 호출될 수 있다.
                - 목록 다이얼로그에서 항목을 선택할 때
                - 다이얼로그를 화면에서 사라지게 하는 동작을 수행했을 때
        - **`cancel()`**
            - 다이얼로그가 취소되었다는 것을 의미한다.
            - `cancelMessage`가 있으면 호출 대상에게 메세지를 전달한다. 이후 `dismiss()`를 호출한다.
            - 예시로 아래와 같은 경우에 호출될 수 있다.
                - `onBackPressed()` 뒤로가기
                - 다이얼로그 영역밖을 터치했을 때
                - `CANCEL`버튼을 터치했을 때

---

### 📂Reference


[What is meant by modal events in Android?](https://stackoverflow.com/questions/42269762/what-is-meant-by-modal-events-in-android)

[Dialogs | Android Developers](https://developer.android.com/guide/topics/ui/dialogs)

[Displaying dialogs with DialogFragment | Android Developers](https://developer.android.com/guide/fragments/dialogs)































































































































































