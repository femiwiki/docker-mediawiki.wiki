본 문서에서는 docker 기반으로 이전하기 전에 임시적으로 사용하는 배포 방법을 설명합니다.

## 배포 절차

### rsync로 복사

```bash
$ cd femiwiki.com
$ git pull --recurse-submodules 
...
$ rsync -avz --rsync-path="sudo rsync" -e "ssh -i fw.pem" * [USER]@[WWW_HOST]:/vagrant
```

### 서버 접속

```bash
$ ssh -i fw.pem [USER]@[WWW_HOST]
```

### provision.sh 스크립트 실행

```bash
$ cd /vagrant
$ sudo ADMIN_PW=[ADMIN_PW] ./www/provision.sh https femiwiki.com parsoid.femiwiki.com [ADMIN_PW]
```
이 때 `if [ ! -f /opt/femiwiki-provisioned ]; then ... fi` 블록에 들어있는 내용은 실행되지 않으니 주의.

## 롤백

롤백할 git 커밋 id를 확인 후에 git checkout을 실행한다. 이후 배포 과정을 동일하게 진행한다.

```bash
$ git checkout [COMMIT_ID]
```
