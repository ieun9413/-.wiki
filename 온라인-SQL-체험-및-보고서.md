# 📘 온라인 SQL 체험 및 보고서
>

---

## A1
![image](https://github.com/user-attachments/assets/9848d975-5008-4392-915d-1c7f041b4e14)
![image](https://github.com/user-attachments/assets/87826bea-cd86-49b4-a363-1679a2f3eeb7)


## A2
![image](https://github.com/user-attachments/assets/d07d543c-e52d-487d-a7dd-1c839f3c7e3a)
![image](https://github.com/user-attachments/assets/cb98a425-49a9-41b6-8903-36ce0adf0aeb)


## B1
![image](https://github.com/user-attachments/assets/b0bf065a-c7ea-44f1-9021-ef7734f84514)
![image](https://github.com/user-attachments/assets/68064a8a-349e-44d8-8597-778b72cf7bab)


## B2
![image](https://github.com/user-attachments/assets/3d7f7bcb-8fb2-4ea0-bc19-1b82519de0fe)
![image](https://github.com/user-attachments/assets/821b6972-b26d-4e75-ad39-222c7cdc570f)


## B3
![image](https://github.com/user-attachments/assets/c5e7f98e-d5af-4070-ab4e-1c671dba0280)
![image](https://github.com/user-attachments/assets/47184ea7-d257-4fbc-bd4d-cb29052104db)



## B4
![image](https://github.com/user-attachments/assets/dff40ebd-8d0b-4144-8d9c-8f1464cc84e4)
![image](https://github.com/user-attachments/assets/b016028d-6a46-494c-b898-6ee5f26e70d3)


# 📘 개념 정리
1. 관계 스키마 vs. 속성
✔ 관계 스키마(Relation Schema)
* 테이블의 설계도 역할을 한다.
* 어떤 속성이 있는지, 각 속성이 어떤 데이터 타입을 가지는지 등 테이블의 전체 구조를 정의한다.
* 쉽게 말해, “이 테이블은 이런 칼럼을 이런 형식으로 가진다”라는 틀을 설명하는 것이다.
✔ 속성(Attribute)
* 테이블을 구성하는 열(Column) 하나하나를 의미한다.
* 실제 데이터가 저장되는 칸의 이름이다.
* 예를 들어 id, firstname, email 같은 것이 속성이다.
✔ 요약
* 관계 스키마 = 테이블 전체 구조(설계도)
* 속성 = 그 구조를 구성하는 개별 컬럼

2. DROP vs. DELETE
✔ DELETE
* 테이블 **내부의 데이터(튜플, 레코드)**만 삭제한다.
* 테이블 구조(컬럼, 스키마)는 그대로 남아 있다.
* DML(Data Manipulation Language) 명령어이다.
* 예:

DELETE FROM table_name WHERE 조건;
✔ DROP
* 테이블 자체를 삭제하는 명령어이다.
* 테이블 안의 데이터뿐 아니라 **테이블 구조(스키마)**까지 완전히 제거된다.
* 한 번 삭제하면 복구가 어려운 매우 강력한 DDL(Data Definition Language) 명령어이다.
* 예:

DROP TABLE table_name;

