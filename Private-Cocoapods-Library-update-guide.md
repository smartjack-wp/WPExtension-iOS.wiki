# guide

1. PR 을 통해서 코드를 업데이트 한다.
    - 버전을 유의해서 올리도록 하자
2. .podspec , project file 의 버전을 업데이트 한다.
3. pod spec lint 진행
    - 이때 버전을 확인하도록 하자 
    - 만약 알 수 없는 에러가 뜨는 경우는 github에 먼저 푸시를 하고 진행해보자
4. lint가 통과된 경우 해당 버전에 맞는 태그를 걸고 master에 푸시한다.
4. 통과가 되면 ~/.cocoapods/repos 로 이동한다.
    - 만약 pod repo list 를 했을 때 업데이트하고자 하는 라이브러리가 없다면 pod repo add [Name] [Spec URL] 로 추가하자
    - 모르는 경우 pod spec -h 로 살펴보자
5. pod repo push [Library Name] [.podspec]
    - 이때 이미 경로가 .../repos 이므로 라이브러리 네임은 그대로 써도 된다.
    - .podspec은 프로젝트 폴더를 포함한 경로를 입력해야 한다.
6. 터미널에 업데이트 완료를 확인한다.