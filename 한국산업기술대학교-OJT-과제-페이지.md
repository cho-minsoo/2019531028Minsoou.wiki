*데이터베이스 트리거(Database Trigger)
- 테이블에 대한 이벤트에 반응해 자동으로 실행되는 작업을 의미함
- 트리거는 데이터 조작 언어(DML)의 데이터 상태의 관리를 자동화하는 데 사용됨
- 트리거를 사용하여 데이터 작업 제한, 작업 기록, 변경 작업 감사 등을 할 수 있음


- 트리거에는 크게 나누어 행 트리거와 문장 트리거의 두 종류가 있음
행 트리거: 테이블 안의 영향을 받은 행 각각에 대해 실행됨
- 변경 전 또는 변경 후의 행은 OLD, NEW라는 가상 줄 변수를 사용하여 읽을 수 있음
문장 트리거:INSERT, UPDATE, DELETE 문에 대해 한번만 실행됨
또한 트리거는 다음과 같은 속성을 갖음

- BEFORE 또는 AFTER
트리거가 실행되는 시기를 지정함
- INSTEAD OF
트리거를 원래 문장 대신 수행함
- WHEN
트리거를 시작하는 조건식을 지정함
일반적으로 트리거는 다음의 3 가지 경우에 시작됨
- 트리거는 SELECT 문에 의한 데이터 검색에 영향을 미칠 수 없음

- INSERT (새로운 행 삽입)
- UPDATE (기존 행의 변경) / UPDATE OF (기존 행의 특정 열 변경)
- DELETE (기존 행 삭제)

---
DML 트리거 (Trigger)

테이블에 어떤 데이타가 삽입, 삭제 혹은 갱신되었을 때, 미리 지정한 일련의 SQL 문장들을 수행하게 할 수 있는데, 이를 DML 트리거라 한다. DML 트리거는 테이블에 수행되는 작업에 따라 INSERT TRIGGER, DELETE TRIGGER, UPDATE TRIGGER가 있다. 예를 들어, 아래 예제는 테이블 ABC에 데이타가 추가될 때마다, LogTable에 해당 키값과 날짜를 자동으로 기록하는 INSERT TRIGGER의 예이다.

예제
-- 예제를 위해 ABC / LogTable 생성
CREATE TABLE [ABC](
    [A] [int] NOT NULL PRIMARY KEY,
    [B] [int] NULL,
    [C] [int] NULL,
)
GO

CREATE TABLE LogTable(
    [createdate] datetime,
    [A] int
)

-- INSERT 트리거 생성
CREATE TRIGGER abc_ins ON ABC
FOR INSERT
AS
   insert LogTable
   select GETDATE(), A from inserted
GO

-- 테스트
INSERT ABC VALUES (101,1,1)   
GO





트리거의 논리적 테이블 : INSERTED, DELETED

트리거는 새로 추가되는 레코드와 기존 레코드를 논리적인 테이블 INSERTED, DELETED에 각각 갖게 되는데, INSERT TRIGGER의 경우 INSERTED를, DELETE TRIGGE의 경우 DELETED를 각각 트리거 안에서 사용할 수 있다. UPDATE TRIGGER의 경우는 이전 값을 저장하고 있는 DELETED 테이블과 새로운 값을 저장하는 INSERTED 테이블을 함께 사용할 수 있다. 아래 예는, UPDATE TRIGGER의 경우 이전 값과 새로운 값들을 논리적 테이블들을 이용해 보여주는 예제이다.

예제
-- 예제 테이블 생성
CREATE TABLE [ABC](
    [A] [int] NOT NULL PRIMARY KEY,
    [B] [int] NULL,
    [C] [int] NULL,
)
GO

-- UPDATE 트리거 생성
CREATE TRIGGER abc_trg ON ABC
FOR UPDATE
AS
   -- Before
   select * from deleted
   -- After
   select * from inserted   
GO

-- 테스트: 데이타 갱신
INSERT ABC VALUES (1,1,1)   
UPDATE ABC SET B=100 WHERE A = 1


--주말 오전10시에서 오후 6시 사이 EMP 테이블에 DML 사용못하게 하는 트리거

--아래는 명령문 트리거, 여러건이 DML의 영향을 받더라도 한번만 실행

SQL> create or replace trigger chk_emp_dml

  2     before insert or update or delete on emp

  3     begin

  4      if ((to_char(sysdate,'DY') in ('토','일')) AND

  5      (to_number(to_char(sysdate,'HH24'))) >= 10 AND

  6           (to_number(to_char(sysdate,'HH24'))) <= 18) THEN

  7       raise_application_error(-20001,'주말변경불가합니다.');

  8      end if;

  9     end;

 10     /

 

트리거가 생성되었습니다.

 

SQL> update emp set sal = 0;

update emp set sal = 0

       *

1행에 오류:

ORA-20001: 주말변경불가합니다.

ORA-06512: "SCOTT.CHK_EMP_DML",  5행

ORA-04088: 트리거 'SCOTT.CHK_EMP_DML'의 수행시 오류

 

-- 명령문 트리거 예제

SQL> CREATE OR REPLACE TRIGGER CHK_EMP

  2    BEFORE INSERT OR  UPDATE OF ename, sal OR DELETE ON emp

  3  BEGIN

  4    CASE

  5      WHEN INSERTING THEN

  6        DBMS_OUTPUT.PUT_LINE('Inserting...');

  7      WHEN UPDATING('sal') THEN

  8        DBMS_OUTPUT.PUT_LINE('Updating sal...');

  9      WHEN UPDATING('ename') THEN

 10        DBMS_OUTPUT.PUT_LINE('Updating ename...');

 11      WHEN DELETING THEN

 12        DBMS_OUTPUT.PUT_LINE('Deleting...');

 13    END CASE;

 14  END;

 15  /

 

트리거가 생성되었습니다.

 

SQL> set serveroutput on

SQL> insert into emp (empno, ename) values (88, '88길동');

Inserting...

 

1 개의 행이 만들어졌습니다.

 

SQL> delete from emp where empno = 88;

Deleting...

 

1 행이 삭제되었습니다.

 

SQL> update emp set sal = sal + 10 where empno = 7369;

Updating sal...

 

1 행이 갱신되었습니다.

 

SQL> update emp set ename = '오자바커' where empno = 7369;

Updating ename...

 

1 행이 갱신되었습니다.

 

-- 행트리거 예제

SQL>  create table emp_bak (

  2   old_sal number,

  3   new_sal number,

  4   u_date date,

  5   action varchar2(20));

 

테이블이 생성되었습니다.

 

SQL> create or replace trigger tr_emp_update

  2    after update of sal on emp

  3    for each row

  4  begin

  5    insert into emp_bak values (:old.sal, :new.sal, sysdate,'UPDATE');

  6  end;

  7  /

 

트리거가 생성되었습니다.

 

-- EMP테이블의 전체 레코드 24건에 대해 트리거가 발행된다.

SQL> update emp set sal = sal + 500;

Updating sal...

 

24 행이 갱신되었습니다.

 

SQL> select * from emp_bak;

 

   OLD_SAL    NEW_SAL U_DATE   ACTION

---------- ---------- -------- --------------------

800       1300 15/02/28 UPDATE

      1600       2100 15/02/28 UPDATE

……

      7777       8277 15/02/28 UPDATE

      9998      10498 15/02/28 UPDATE

