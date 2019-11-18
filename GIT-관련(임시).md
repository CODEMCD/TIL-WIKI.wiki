570fc2e
1515d1a
git rebase --onto merged 570fc2e 1515d1a

merged 브랜치에서 수행했고, 수행후 헤드가 디태치되어 새로운 브랜치를 만들어주므로서 해결하였다.

https://gist.github.com/gnarf/5406589
~/.gitconfig 에 alias 내용 복붙하시고
git pr [PR 번호] [remote 저장소] 이런식으로 브랜치 checkout까지 해서 가져올 수 있네요
