

| Short | Long                    |
| ----- | ----------------------- |
| E     | Enum                    |
| CI    | Convenience Initializer |
| SV    | Static Variable         |
| CP    | Computed Property       |
| IM    | Instance Method         |
| SM    | Static Method           |

# Int + Extension 

## [ CP ] commaInsertedPerThousandString: String

v1.0.0

숫자의 천의 단위에 맞춰서 콤마가 삽입된 스트링 

[ Int , Float 에 구현됨 ]

# Float + Extension

## [ IM ] commaInsertedPerThousandString(until: UInt) -> String

v1.0.0

숫자의 천의 단위에 맞춰서 콤마가 삽입된 스트링

- Parameter decimalPointCount: 소수점 아래 나타내고 싶은 자리수
- Returns: 콤마가 삽인된 스트링

[ Int , Float 에 구현됨 ]

소수점 아래자리의 경우 until 로 지정한 자리수 중에 마지막이 0 으로 끝나는 수는 0이 자연스럽게 제거되어 자연스럽게 보이도록 하였다. 예를 들어서 1.0002 (until: 2) 인 경우 1.0 으로 변경된다.

만약 제대로 값이 도출되지 않는 경우는 빈 스트링이 리턴된다.

# UIView + Extension

## [ CP ] isVisible: String

v1.0.0 

뷰가 보이는 상태인지 확인하기 위한 property

isHidden의 반대값이며 조금 더 명시적인 코딩을 위해서 사용

## [ IM ] show()

v1.0.0

뷰를 보여지는 상태 ( isHidden = false ) 로 만든다.   

view.isHidden = false 대신에 조금 더 명시적이고 간단하게 사용하도록 한다.

## [ IM ] hide()

v1.0.0

뷰를 가려지는 상태 ( isHidden = true ) 로 만든다.

view.isHidden = true 대신에 조금 더 명시적이고 간단하게 사용하도록 한다.

## [ IM ] addSubviews(_:UIView...)

v1.0.0

여러개의 뷰를 쉽게 추가할 수 있도록 만든 함수

- Parameter views: 추가되는 여러개의 뷰

# UITextField + Extension

## [ IM ] setNeatKeyboard

v1.0.0

자동완성, 첫번째 문자 대문자 등등 Keyboard에 덧붙여지는 기능들을 제외한다.

[ UITextField , UITextView 에 구현됨 ]

# UITextView + Extension

## [ IM ] setNeatKeyboard

v1.0.0

자동완성, 첫번째 문자 대문자 등등 Keyboard에 덧붙여지는 기능들을 제외한다.

[ UITextField , UITextView 에 구현됨 ]

# UIStackView + Extension 

## [ IM ] addArrangedSuviews(_: UIView...)

v1.0.0

여러개의 뷰를 스택뷰의 arrangedSubview에 쉽게 추가할 수 있도록 만든 함수

- Parameter views: 추가할 뷰들

## [ IM ] hideAllArrnagedSubviews()

v1.0.0

스택뷰의 arrangedSubviews를 가린다.

## [ IM ] removeAllArrangedSubviews()

v1.0.0

스택뷰의 arrangedSubviews를 없앤다.

## [ IM ] setContentInset(_: UIEdgesInsets)

v1.0.0

스택뷰 컨텐츠의 edges를 조절할 때 사용한다.

- Parameter edges: content edges   

주의할 점은 edges를 조절하고 모든 arrangedSubview를 숨기는 경우 edges의 크기는 그대로 남아있다는 점이다.

예를들어 vertical stackView 에서 UIEdges(top: 0, left: 50, bottom: 10, right: 0) 를 지정한 경우 내부의 모든 뷰를 숨기더라도 하단의 10만큼의 inset 은 그대로 남아있는 것을 확인할 수 있다.

## [ IM ] setBackgroundColor(_: UIColor)

v1.0.0

스택뷰의 백그라운드 컬러를 지정한다.

- Parameter color: 백그라운드에 지정할 컬러

iOS 14 이후에서는 stackview의 레이어가 CATransformLayer에서 CALayer 로 변경되었기 때문에 이전과 다르게 직접 backgroundColor를 지정할 수 있게 되었다.

따라서 더 이상 백그라운드에 뷰를 채워서 넣지 않아도 상관 없어지므로 이런 분기처리를 한 메소드를 생성함

## [ IM ] addBackgroundColorView(color: UIColor)

v1.0.0

iOS 14 이전에서 스택뷰의 백그라운드 컬러를 직접 지정할 수 없기 때문에 View를 추가하여 컬러가 지정된 것 처럼 보이게 한다.

- Parameter color: 백그라운드에 지정할 컬러   
- Returns: 백그라운드 컬러가 지정된 View

Summary 의 말처럼 iOS 14 전에는 stackView.backgroundColor 가 적용되지 않는다. 따라서 백그라운드 컬러가 설정된 것 처럼 보이게 하기 위해서 backgroundcolor 가 지정된 뷰를 추가한다.

추가로 작업이 필요할 수 있기 때문에 추가된 뷰를 리턴한다.

# UIImage + Extension

## [ IM ] base64EncodedSourceString(compressionQuailty: CGFloat)

v1.0.0

이미지를 base64 encoding된 텍스트를 포함한 소스 텍스트로 변환한다.

- Parameter params: 이미지 압축 비율

- Returns: 소스텍스트가 포함된 스트링

이미지 압축 비율은 0부터 1까지 가능하며 낮을수록 화질이 안좋아진다.

결과값은 아래와 같이 도출된다.

```swift
"data:image/png;base64, ...(image)..."
```

# Array + Extension

## [ CP ] isNotEmpty: Bool

v1.0.0

Array 의 element가 존재하는지 확인하기 위한 함수

isEmpty의 반대값이며 조금 더 명시적인 코딩을 위해서 사용

# Date + Extension

## [ E ] WPDateFormat: String

v1.0.0

자주 사용되는 dateFormat을 정리

| case                | dateformat                |
| ------------------- | ------------------------- |
| dotDate             | yyyy.MM.dd                |
| dotDateUntilMinute  | yyyy.MM.dd HH:mm          |
| dotDateUntilSecond  | yyyy.MM.dd HH:mm:ss       |
| dashDate            | yyyy-MM-dd                |
| dashDateUntilMinute | yyyy-MM-dd HH:mm          |
| dashDateUntilSecond | yyyy-MM-dd HH:mm:ss       |
| serverDate          | yyyy-MM-dd'T'HH:mm:ss.SSZ |

## [ CP ] isToday: Bool

v1.0.0

date 가 오늘 날짜를 지칭하는지 확인한다.

## [ CP ] year: Int

v1.0.0

date의 년도를 나타낸다.

## [ CP ] month: Int

v1.0.0

date의 월을 나타낸다.

## [ CP ] day: Int

v1.0.0

date의 일을 나타낸다.

## [ CP ] lastDayOfMonth: Int?

v1.0.1

date의 월의 마지막 날을 나타낸다.
     
마지막 날을 나타낼 수 없을 경우 nil

## [ CI ] init?(_:String?, dateFormat: WPDateFormat)

v1.0.0
Date 를 나타내는 스트링이 사용된 패턴으로 인식되면 Date 형식으로 생성된다.

- Parameter dateString: Date 를 나타내는 스트링
- Parameter dateFormat: DateFormat이 정의된 enum으로 WPExtension 에 정의됨
- Returns: dateString이 변환된 Date

## [ CI ] init?(_:String?, dateFormat: String)

v1.0.0

Date 를 나타내는 스트링이 사용된 DateFormat으로 인식되면 Date 형식으로 생성된다.

- Parameter dateString: Date 를 나타내는 스트링
- Parameter dateFormat: 스트링을 변환하기 위한 패턴
- Returns: dateString이 변환된 Date

## [ CI ] init?(year: Int, month: Int, day: Int, hour: Int = 0, minute: Int = 0, second: Int = 0)

v1.0.0

연 월 일 등등 dateComponent의 조합으로 원하는 날짜를 만드는 initializer

- Parameter yaer: 날짜의 년도
- Parameter month: 날짜의 월
- Parameter day: 날짜의 일
- Parameter hour: 날짜의 시, 기본값은 0이다.
- Parameter minute: 날짜의 분, 기본값은 0이다.
- Parameter second: 날짜의 초, 기본값은 0이다.
- Returns: components들이 조합된 Date

   숫자를 직접 만들때 사용이 되며 기본적인 Timezone 은 "UTC"이기 때문에 formattedString 등에서 표현할 때 다른 Timzone 을 사용하지 않도록 유의하자

## [ IM ] formattedString(_: WPDateFormat)

v1.0.0

Date 를 원하는 형식의 스트링으로 표현하기 위한 메서드

- Parameter dateFormat: DateFormat이 정의된 enum으로 WPExtension 에 정의됨
- Returns: Date가 포맷화된 스트링

## [ IM ] formattedString(_: String)

v1.0.0

Date 를 원하는 형식의 스트링으로 표현하기 위한 메서드

- Parameter dateFormat: dateFormat 에 맞는 패턴
- Returns: Date가 포맷화된 스트링

# UIColor + Extension

## [ CI ] init?(hexString: String)

v1.0.1

hexValue 로 표현된 string 값을 UIColor 로 변환한다.
     
- Parameter hexString: #rrggbb 혹은 #rrggbbaa로 표현되는 hexValue String
- Returns: hex값을 변환한 UIColor

## [ CI ] init?(red: UInt, green: UInt, blue: UInt, alphaPercent: UInt = 100)

red green blue 값을 255 이내의 자연수로 표현하며, alpha는 100 이내의 자연수로 percent를 표현한 이니셜라이저
     
- Parameter red: 빨간색 값
- Parameter green: 초록색 값
- Parameter blue: 파란색 값
- Parameter alphaPercent: 알파 퍼센트 값
- Returns: 값이 변환된 UIColor
     
red green blue 값은 255 이내이며 256 이상이 되는 경우 nil이 리턴된다.
alphaPercent의 경우 100이내이며 101 이상이 되는 경우 nil이 리턴된다.
alphaPercent 는 defaultValue를 100을 가지고 있으며 생성시 생략이 가능하다.

## [ IM ] hexString(withAlpha: Bool = false, uppercase: Bool = false) -> String

v1.0.1

UIColor의 hexValue가 표현된 String을 얻기 위한 함수
     
- Parameter withAlpha: 알파값을 포함한 8자리 값으로 표현할 것인지 판단하는 값
- Parameter uppercase: 대/소문자를 표현하는 값
- Returns: #과 hexValue 가 표현된 값