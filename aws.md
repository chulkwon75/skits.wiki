aws skits ip: 51.20.132.164

EC2 > instance > 연결 > ssh 접속 방법 확인
ssh -i skits.pem ubuntu@51.20.132.164

sudo su - 
adduser kwcn02
vi /etc/sudoers.d/90-cloud-init-users

ssh -i skits.pem kwcn02@51.20.132.164

