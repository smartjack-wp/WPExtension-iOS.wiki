|Short|Long|
|---|---|
|E|Enum|
|CI|Convenience Initializer|
|SV|Static Variable|
|CP|Computed Property|
|IM|Instance Method|
|SM|Static Method|

# Int + Extension 

### [ CP ] commaInsertedPerThousandString: String

( v1.0.0 ) 숫자의 천의 단위에 맞춰서 콤마가 삽입된 스트링 

# Float + Extension

### [ IM ] commaInsertedPerThousandString(until: UInt) -> String

( v1.0.0 ) 숫자의 천의 단위에 맞춰서 콤마가 삽입된 스트링

# UIView + Extension

### [ CP ] isVisible: String

( v1.0.0 ) 뷰가 보이는 상태인지 확인하기 위한 property 

### [ IM ] show()

( v1.0.0 ) 뷰를 보여지는 상태 ( isHidden = false ) 로 만든다. 

### [ IM ] hide()

( v1.0.0 ) 뷰를 가려지는 상태 ( isHidden = true ) 로 만든다. 

### [ IM ] addSubviews(_:UIView...)

( v1.0.0 ) 여러개의 뷰를 쉽게 추가할 수 있도록 만든 함수 

# UITextField + Extension

### [ IM ] setNeatKeyboard

( v1.0.0 ) 자동완성, 첫번째 문자 대문자 등등 Keyboard에 덧붙여지는 기능들을 제외한다. 

# UITextView + Extension

### [ IM ] setNeatKeyboard

( v1.0.0 ) 자동완성, 첫번째 문자 대문자 등등 Keyboard에 덧붙여지는 기능들을 제외한다. 

# UIStackView + Extension 

### [ IM ] addArrangedSuviews(_: UIView...)

( v1.0.0 ) 여러개의 뷰를 스택뷰의 arrangedSubview에 쉽게 추가할 수 있도록 만든 함수

### [ IM ] hideAllArrnagedSubviews()

( v1.0.0 ) 스택뷰의 arrangedSubviews를 가린다.

### [ IM ] removeAllArrangedSubviews()

( v1.0.0 ) 스택뷰의 arrangedSubviews를 없앤다.

### [ IM ] setContentInset(_: UIEdgesInsets)

( v1.0.0 ) 스택뷰 컨텐츠의 edges를 조절할 때 사용한다.

### [ IM ] addBackgroundColorView(color: UIColor)

( v1.0.0 ) iOS 14 이전에서 스택뷰의 백그라운드 컬러를 직접 지정할 수 없기 때문에 View를 추가하여 컬러가 지정된 것 처럼 보이게 한다.

# UIImage + Extension

### [ IM ] base64EncodedSourceString(compressionQuailty: CGFloat)

( v1.0.0 ) 이미지를 base64 encoding된 텍스트를 포함한 소스 텍스트로 변환한다.

# Array + Extension

### [ CP ] isNotEmpty: Bool

( v1.0.0 ) Array 의 element가 존재하는지 확인하기 위한 함수

# Date + Extension

### [ E ] WPDateFormat

( v1.0.0 ) 자주 사용되는 dateFormat을 정리

|case|dateformat|
|---|---|
|dotDate|yyyy.MM.dd|
|dotDateUntilMinute|yyyy.MM.dd HH:mm|
|dotDateUntilSecond|yyyy.MM.dd HH:mm:ss|
|dashDate|yyyy-MM-dd|
|dashDateUntilMinute|yyyy-MM-dd HH:mm|
|dashDateUntilSecond|yyyy-MM-dd HH:mm:ss|
|serverDate|yyyy-MM-dd'T'HH:mm:ss.SSZ|

### [ CI ] init?(_:String?, dateFormat: WPDateFormat)

( v1.0.0 ) Date 를 나타내는 스트링이 사용된 패턴으로 인식되면 Date 형식으로 생성된다.

### [ CI ] init?(_:String?, dateFormat: String)

( v1.0.0 ) Date 를 나타내는 스트링이 사용된 DateFormat으로 인식되면 Date 형식으로 생성된다.

### [ CI ] init?(year: Int, month: Int, day: Int, hour: Int = 0, minute: Int = 0, second: Int = 0)

( v1.0.0 ) 연 월 일 등등 dateComponent의 조합으로 원하는 날짜를 만드는 initializer

### [ IM ] formattedString(_: WPDateFormat)

( v1.0.0 ) Date 를 원하는 형식의 스트링으로 표현하기 위한 메서드

### [ IM ] formattedString(_: String)

( v1.0.0 ) Date 를 원하는 형식의 스트링으로 표현하기 위한 메서드