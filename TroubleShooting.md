### vagrant up 으로 가상머신 초기화 중 공유폴더 mount 에러
 hyper-v 는 windows호스트 와 linux게스트 의 파일공유 시 SMBv1 프로토콜 을 사용한다  
 vagrant 는 호스트와 게스트 간 파일공유 가 필요하므로, 호스트에서 SMBv1 프로토콜이 비활성화 상태라면 공유폴더를 mount 할 수 없어서 제대로 실행되지 않는다.  
 관리자권한으로 powershell 을 실행해서 아래 커맨드를 실행해본다.  
```
Get-WindowsOptionalFeature –Online –FeatureName SMB1Protocol  //SMBv1 프로토콜 활성화/비활성화 여부 확인
Disable-WindowsOptionalFeature –Online –FeatureName SMB1Protocol  //SMBv1 프로토콜 비활성화 여부 확인
Enable-WindowsOptionalFeature –Online –FeatureName SMB1Protocol  //SMBv1 프로토콜 활성화 여부 확인
```
활성화/비활성화 변경 시 재부팅이 필요하다.

### windows10 호스트 부팅 후, vagrant 로 실행중인 가상서버에 공유폴더 연결상태가 좋지 않을 경우

 vagrant 로 vm을 실행중인 상태에서 컴퓨터 종료 후 시작하게 되면 vm이 여전히 실행중인 상태로 남아있게 된다.  
 이 경우 실행중이던 vm에 mount 된 smb공유폴더 가 원활히 작동하지 않는 경우가 종종 발생한다. ( 예: mount된 공유폴더 에 접근하려는 경우 )  
 일반적인 해결책은 `vagrant reload` 로 vm을 다시 실행하면 해결되는 경우가 많다.  
 만약 공유폴더가 불필요한 경우라면, 기본 공유폴더로 지정되어있는 vagrant 설정파일이 있는 폴더와 chef cookbooks 폴더에 대한 공유를 비활성화 처리하면 위와같은 귀찮은 경우를 피할 수 있다.  
 비활성화를 하고 싶다면 Vagrantfile 내용에  다음 내용을 적용하고 vm 재시작을 한다.  
```
# vagrant 폴더공유 비활성화
config.vm.synced_folder ".", "/vagrant", disabled: tur
# chef 폴더공유 비활성화
# config.vm.provision "chef_solo" do |chef|
#  ...
#  ...
# end
```