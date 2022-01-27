1.
apt로 docker를 설치한 경우에는 다음을 따르면 됩니다.

reference : https://yona.linewalks.com/Tech-Team/Tech-Common/post/119
```
$ sudo usermod -a -G docker $USER
$ sudo service docker restart
```

2.
snap으로 docker를 설치한 경우에는 다음을 따르면 됩니다.

reference : https://snapcraft.io/docker
```
$ sudo addgroup --system docker
$ sudo adduser $USER docker
$ newgrp docker
$ sudo snap disable docker
$ sudo snap enable docker
```