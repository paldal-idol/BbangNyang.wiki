### 커밋 메세지 룰
```
type : (#이슈번호) subject
body (option)
```

| Header | Contents |
| -------- | -------- |
| feat  | 새로운 기능 추가     | 
| fix   | 버그 수정     |
| docs  | 문서 수정     |
| style | 코드 포맷팅, 코드변경이 없는 경우 |
| refactor | 코드 리펙토링     |
| test     | 테스트 코드, 리펙토링 테스트 코드 추가   |
| chore    | 빌드 업무 수정, 패키지 매니저 수정     |

### 브렌치 룰
- main : 배포용
- developer : 개발 코드
- feat-(name) : 기능 개발