Welcome to the ARvocaDo_Server wiki!

API 명세서

### BASE URL : http://arvocado-edu.tk

* [`완료된 API` - 완료된 API](완료된API)

## user
* [`/auth/signin` - 로그인](로그인)
* [`/auth/signup` - 회원가입](회원가입)
* [`/auth/signup/check?email={email}` - 이메일 중복확인](이메일중복확인)
* [`/auth/token` - 토큰 확인](토큰확인)

## category
* [`/category` - 카테고리 등록(서버 등록용)](카테고리등록-서버등록용)
* [`/category` - 카테고리 조회](카테고리조회)
* [`/category/progress` - 학습진도 저장](학습진도저장)

## word
* [`/word` - 단어 등록(서버 등록용)](단어등록-서버등록용)
* [`/word?category={categoryIdx}` - 카테고리별 단어목록조회](카테고리별단어목록조회)

## scrap
* [`/scrap` - 단어 스크랩](단어스크랩)
* [`/scrap` - 단어 스크랩 변경](단어스크랩변경)
* [`/scrap` - 스크랩 단어 조회](스크랩단어조회)
* [`/scrap` - 스크랩 단어 삭제](스크랩단어삭제)
