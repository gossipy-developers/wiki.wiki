# 필수 설정
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

# 유용한 툴
* [gitkraken](https://www.gitkraken.com): 매우 강력한 git client tool
* [sourcetree](https://ko.atlassian.com/software/sourcetree): atlassian 에서 만든 강력한 git client tool

# OS 별 설정
git이 line ending 을 구분하는 방법이 OS별로 차이가 나므로 conflict를 줄이기 위해 통일시겨야 한다.

### Windows
windows는 line ending을 CRLF를 사용함. 아래 설정을 하면 로컬에서 저장소로 파일 보낼때 자동으로 CRLF -> LF 변환함
``` bash
git config --global core.autocrlf true
```
### Linux, Mac
Linux, Mac은 line ending을 LF를 사용함.
``` bash
git config --global core.autocrlf input
```