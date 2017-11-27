# 트랜잭션 & 잠금
* `SELECT ... LOCK IN SHARE MODE`
  - 해당 트랜잭션이 종료될때까지 , 다른 트랜잭션의 데이터변경 (delete, update 등.. ) 락걸림. 
* `SELECT ... FOR UPDATE`
  - 해당 트랜잭션이 종료될때까지 , 다른 트랜잭션의 데이터변경 (delete, update 등.. ) 락걸림. 
  - 다른트랜잭션의 SELECT 도 락걸림. 
    * 이때, 일반 SELECT 문까지 락걸리는 것은 아님. 
      - `SELECT * FROM TABLE WHERE ID=1` : 조회 성공
      - `SELECT * FROM TABLE WHERE ID=1 FOR UPDATE` : 조회 실패
      - `SELECT * FROM TABLE WHERE ID=1 LOCK IN SHARE MODE` : 조회 실패
