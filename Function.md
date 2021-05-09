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



