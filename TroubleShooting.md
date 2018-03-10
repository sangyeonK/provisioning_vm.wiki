### vagrant 실행중 공유폴더 mount 에러
hyper-v 는 windows호스트 와 linux게스트 의 파일공유 시 SMBv1 프로토콜 을 사용한다  
vagrant 는 호스트와 게스트 간 파일공유 가 필요하므로, 호스트에서 SMBv1 프로토콜이 비활성화 상태라면 공유폴더를 mount 할 수 없어서 제대로 실행되지 않는다.  
관리자권한으로 powershell 을 실행해서 아래 커맨드를 실행해본다.  
```
Get-WindowsOptionalFeature –Online –FeatureName SMB1Protocol  //SMBv1 프로토콜 활성화/비활성화 여부 확인
Disable-WindowsOptionalFeature –Online –FeatureName SMB1Protocol  //SMBv1 프로토콜 비활성화 여부 확인
Enable-WindowsOptionalFeature –Online –FeatureName SMB1Protocol  //SMBv1 프로토콜 활성화 여부 확인
```
활성화/비활성화 변경 시 재부팅이 필요하다.