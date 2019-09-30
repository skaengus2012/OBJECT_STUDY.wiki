Android studio 와 달리, intelliJ 의 경우 바로 Annotation Processor 가 작동하지 않음. 
setting 에서 다음과 같은 설정을 해줘야함. 
  
#### Preference > Build Execution, Deployment > Gradle 에서 다음의 설정이 default 인지 확인
<img width="736" alt="스크린샷 2019-09-28 오전 7 42 39" src="https://user-images.githubusercontent.com/8651334/65843587-62339980-e36d-11e9-874e-63b621819798.png">
  
  
#### Preference > Build Execution, Deployment > Compiler > Annotation Processors 아래 내용 확인

<img width="765" alt="스크린샷 2019-09-28 오전 7 42 53" src="https://user-images.githubusercontent.com/8651334/65843632-a161ea80-e36d-11e9-8ef2-3c9a3b68b0c9.png">


