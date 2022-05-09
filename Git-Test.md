## 이미 push 해서 원격 저장소에 저장된 파일 .gitignore에 포함시키기

리모트 저장소에 필요 없는 캐시나 설정 파일/폴더 등은 .gitignore 파일에 포함시켜주면 push 할 때 올라가지 않는다.

그러나, 이미 한번 push 해서 리모트 저장소에 올라간 파일을 프로젝트에서 제거해야 할 때가 있다.

일단 .gitignore 에 추가해 주면 해당 파일들은 변경사항이 있어도 새로 push가 되지는 않지만, 이미 push 해버린 버전이 원격 저장소에서 지워지지 않는 문제가 있다.



이럴 때 아래의 명령으로 리모트 저장소에 저장된 파일을 다 지워주고, 변경사항을 push 해 줘야 깔끔하게 제거된다.

```shell
## 파일이라면
git rm --cached [파일명]

## 전체파일이라면
git rm --cached [*.txt]

## 폴더라면
git rm --cached [폴더명]/ -r

## commit후 push를 해줘야 리모트 저장소에서 제거됨
git commit -m "Apply changes in .gitignore"
git push
```



`git rm --cached` 명령어는 Staging Area(Add를 하고 나서의 영역)에서 파일을 제거하고, working directory(Local)에서는 파일을 유지하는 명령어이다.

위의 명령어를 실행한 후 꼭 commit을 해줘야 한다!



## 로컬 디렉토리를 리모트 저장소의 내용으로 덮어쓰기

개발하다보면 너무 오래 커밋하지 않고 이것저것 파일을 건드리다가 손을 쓸 수 없을 지경이 되는 경우가 있다. 이러한 경우 잘 동작하는 원격 저장소의 버전으로 로컬 환경을 덮어 씌우고 싶다면 아래 명령어를 이용한다.

```shell
git fetch --all
git reset --hard origin/[브랜치명]
```

이렇게 하면 로컬에서의 변화는 전부 무시되고, 원격 저장소에 올라가있는 버전이 덮어 씌워진다.


