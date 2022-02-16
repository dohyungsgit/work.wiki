Welcome to the work wiki!
# 테스트 글 작성


```
 

--휴면 해제
declare 
  -- Local variables here
  ret_code VARCHAR2(200);
  ret_msg VARCHAR2(200);
  --ret_ord_no VARCHAR2(200);
begin
  -- Test statements here
for F_ORD IN ( 
  SELECT mbr_no FROM MB_MBR_MGMT
  where mbr_no = '160518002626155'
--   and entry_site_no = '1000000001'
 
        --and good_no = '1504497080'
       ) LOOP
       
       PKG_MBR_MGMT.SP_RESTORE_DORMANCY_PROC(F_ORD.mbr_no,ret_code,ret_msg);       
                
       DBMS_OUTPUT.PUT_LINE('ret_code = ' || ret_code);
        DBMS_OUTPUT.PUT_LINE('ret_msg = ' || ret_msg);
  END LOOP;
 end ;


***

ㅁㄴㅇㄻㄴㅇㄹ

***

>>> 
ㅁㄴㄻㄴㅇㄻㄴㄹㅇ
ㅁㄴㅇㄻㄴㅇㄻㄴㅇㄹ
>>>* 

```