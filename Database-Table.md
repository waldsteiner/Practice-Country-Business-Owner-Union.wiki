[Practice-Country-Business-Owner-Union] Database Table

<img width="913" alt="스크린샷 2022-08-17 오후 11 51 15" src="https://user-images.githubusercontent.com/100819119/185171232-f89f2cf1-f5f6-45c2-b8bb-505686920d13.png">




***

MEMBER
Field | Data Type | Default Value | Explanation | Extra
-- | -- | -- | -- | --
id | int | notnull | 회원 식별자 | auto_increment
userId | varchar | NotNull | 회원 ID |  
password | varchar | NotNull | 회원 비밀번호 |  
name | varchar | NotNull | 회원 이름 |  
gender | char | NotNull | 회원 성별 |  
email | varchar | NotNull | 회원 이메일 |  
phone | varchar | NotNull | 회원 전화번호 |  
ownCompanyId | int | NotNull | 소유 회사의 아이디 |  
memberStatus | varchar | NotNull | 회원 상태 |

***

COMPANY
Field | Data Type | Default Value | Explanation | Extra
-- | -- | -- | -- | --
id | int | notnull | 회사 식별자 | auto_increment
companyName | varchar | NotNull | 회사 이름 |  
companyRegistrationNumber | varchar | NotNull | 사업자 등록 번호 |  
companyTypeId | int | NotNull | 회사 업종 분류 코드 |  
companyLocationId | int | NotNull | 회사 지역 분류 코드 |  

***

INDUSTRY
Field | Data Type | Default Value | Explanation | Extra
-- | -- | -- | -- | --
id | int | notnull | 업종 식별자 | auto_increment
industryName | varchar | NotNull | 업종 이름 |  
industryId | int | NotNull | 업종 ID |  

***

LOCATION
Field | Data Type | Default Value | Explanation | Extra
-- | -- | -- | -- | --
id | int | notnull | 지역 식별자 | auto_increment
locationName | varchar | NotNull | 지역 이름 |  
locationId | int | NotNull | 지역 ID |   

***
