# 학생 시간표작성 프로그램
## 함수별 기능 소개(CRUD기능, 시간표 출력, 저장, 조회, 검색기능 3가지)

### createSubject(subject *s)
과목명, 학점, 요일, 시간을 입력받아 timetable을 생성하는 함수

![C함수](https://user-images.githubusercontent.com/80476510/117563824-73b15b80-b0e3-11eb-8716-3e4ca565721c.PNG)

### readSubject(Subject s)
입력받은 과목들을 과목명, 학점, 요일, 시간순으로 출력하는 함수

![R함수](https://user-images.githubusercontent.com/80476510/117563816-64321280-b0e3-11eb-9432-e7859bc7b6f1.PNG)

### updateSubject(Subject *s)
입력한 과목들 중 원하는 과목을 수정하는 함수

![U함수](https://user-images.githubusercontent.com/80476510/117563831-8035b400-b0e3-11eb-8292-d4a2731436d2.PNG)

### deleteSubject(Subject *s)
입력한 과목들 중 원하는 과목을 삭제하는 함수

![D함수](https://user-images.githubusercontent.com/80476510/117563839-89268580-b0e3-11eb-9501-c27af75e80dd.PNG)

###  printTimetable(sub,count)
createSubject함수에서 입력받은 과목을 각각 요일, 시간 별로 구분하여 시간표의 형태로 출력하는 함수
![시간표 출력](https://user-images.githubusercontent.com/80476510/117563864-a78c8100-b0e3-11eb-9a19-b94ae6d82a49.PNG)

### [saveTimetable함수]
사용자입력한 과목을 텍스트파일로 저장하는 함수

![시간표 저장](https://user-images.githubusercontent.com/79990740/118388196-ed09fa80-b65d-11eb-8c30-7d487d32298c.png)
![저장된 text](https://user-images.githubusercontent.com/79990740/118388214-090d9c00-b65e-11eb-8ebf-f5fe6a3ee561.png)

### [loadTimetable함수]
텍스트파일에 저장된 과목 데이터를 불러오는 함수

![시간표 불러오기](https://user-images.githubusercontent.com/79990740/118388230-280c2e00-b65e-11eb-8078-6c03ff4e2cbf.png)

### [searchName함수]
과목명을 입력하여 찾고싶은 과목을 검색하는 함수

![과목명 검색](https://user-images.githubusercontent.com/79990740/118389133-5f310e00-b663-11eb-892f-5e5cd892df81.png)

### [searchCredit함수]
학점을 입력하여 해당 학점의 과목을 검색하는 함수

![학점 검색](https://user-images.githubusercontent.com/79990740/118389163-7ff96380-b663-11eb-82e5-b314182f3664.png)

### [searchDay함수]
요일을 입력하여 해당 요일의 과목을 검색하는 함수

![요일 검색](https://user-images.githubusercontent.com/79990740/118389176-93a4ca00-b663-11eb-97cf-b39aad11614b.png)

### [searchHour함수]
시간(교시)를 입력하여 해당 시간(교시)의 과목을 검색하는 함수

![교시 검색](https://user-images.githubusercontent.com/79990740/118389198-a7503080-b663-11eb-8665-60208a47b297.png)








