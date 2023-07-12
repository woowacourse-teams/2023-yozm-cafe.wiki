# 요즘카페 팀 ***Git Branch 전략***
<img width="780" alt="image" src="https://github.com/woowacourse-teams/2023-yozm-cafe/assets/86547109/e0981fc6-0083-4f80-81ca-50e96d570710">

## Main

- 배포 되어 최신상태로 유지되는 branch

## Feature

- 프론트/백엔드 기능을 구현하는 branch

## BugFix

- 발생한 버그를 해결하는 branch

## 공통

- 모든 분기는 main에서 한다
- 브랜치 명 예시
    - feat/{이슈번호}-{작업내용}
    - fix/{이슈번호}-{작업내용}
    - `{작업내용}`은 **kebab-case**로 작성
        
<img width="157" alt="image" src="https://github.com/woowacourse-teams/2023-yozm-cafe/assets/86547109/971b1c15-06fc-40da-842a-fd424fcbc01d">
        
- 모든 브랜치는 merge 이후 삭제한다.
- merge commit을 생성하여 merge한다.
    
<img width="476" alt="image" src="https://github.com/woowacourse-teams/2023-yozm-cafe/assets/86547109/59d05153-4106-470d-a3f9-25ffea685da5">
    
