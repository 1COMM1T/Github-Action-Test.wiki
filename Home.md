## 리뷰
<details>
<summary>캠핑장 리뷰 조회 5분 간격</summary>

### users 100
    

![image](https://github.com/user-attachments/assets/e3097c5b-4225-4ed4-b1eb-006f1479b472)
![image (1)](https://github.com/user-attachments/assets/5b9a89f1-6181-42cc-a7ef-60b8dbd336d3)

### users 200
    
![image (2)](https://github.com/user-attachments/assets/82a94ee3-b6b2-493d-b31a-60cd9f75c092)
![image (3)](https://github.com/user-attachments/assets/ddfb3399-7ac0-4bcf-875c-2a5ac0f05603)

    
### users 300
    
![image (4)](https://github.com/user-attachments/assets/724c9dd0-5b77-4207-b179-447064c988bc)
![image (5)](https://github.com/user-attachments/assets/d31212b1-5dea-4bc6-b6bb-ede826278567)

### users 400
    
![image (6)](https://github.com/user-attachments/assets/9886f510-bd98-4cd6-9daf-5fd3955aeb40)
![image (7)](https://github.com/user-attachments/assets/1615aab2-6193-4218-b532-f438082cbdd3)
    
### users 500
    
![image (8)](https://github.com/user-attachments/assets/2b9ab9fd-14c8-4c16-a813-563511a2d908)
![image (9)](https://github.com/user-attachments/assets/5bb7ecaa-ab02-4456-a152-32419095c74d)

    
### backend ec2
    
<img width="1350" alt="스크린샷 2024-08-16 오후 6 10 48" src="https://github.com/user-attachments/assets/d5dca8b0-bfd2-43a4-895a-132d6ab21f2c">

    
### lb 대상 응답 시간
    
    
![image (10)](https://github.com/user-attachments/assets/7a98e401-3707-476c-aa1e-23fb7b67baad)

    
### db ec2
    
<img width="1349" alt="스크린샷 2024-08-16 오후 6 11 38" src="https://github.com/user-attachments/assets/73b294d4-5c4a-4d48-8a00-e4a84656360d">
    
### lb 요청
    
![image (11)](https://github.com/user-attachments/assets/1636c3c3-3211-47ed-8c8b-5c370ff6e657)
</details>

<details>
<summary>리뷰 수정 5분 간격</summary>

### users 100 / 1
    
![image](https://github.com/user-attachments/assets/4d9ac316-19f4-4065-857c-8e96a6faae22)
![image (1)](https://github.com/user-attachments/assets/4bb819d7-9ca0-4995-b01a-edd82a0565a9)

### users 100 / 10
    
![image (2)](https://github.com/user-attachments/assets/5e36df97-a44f-4880-a9e6-4935aa5a9bb6)
![image (3)](https://github.com/user-attachments/assets/d22c7731-8d30-4822-873b-b71c6a6db217)
    
### users 200 /10
    
![image (4)](https://github.com/user-attachments/assets/7b8f2c22-225c-4f15-ab79-1c7b52047888)
![image (10)](https://github.com/user-attachments/assets/d565e0b1-c72c-4f1a-9e98-236ca561c4f7)

### users 300 /10

![image (5)](https://github.com/user-attachments/assets/6e1bcdbb-af8b-46b6-9401-ae763bfc39f1)    
![image (6)](https://github.com/user-attachments/assets/a159cbcd-ef21-4a15-8ce9-b7c4b5bce20e)

    
### backend ec2
    
![image (7)](https://github.com/user-attachments/assets/89b64cf5-46e2-416c-8ed4-40b28ad9b386)
   
### lb 대상 응답 시간

![image (8)](https://github.com/user-attachments/assets/d0e4d557-68f7-475a-98c8-73acf250e7f6)

### db ec2
    
![image (9)](https://github.com/user-attachments/assets/645eff3b-90ae-48dd-a98b-82be8f717e27)

### FAILURE

![image (12)](https://github.com/user-attachments/assets/6f83250f-a9e1-47ac-b2c6-71db7b0d7e90)
![image (13)](https://github.com/user-attachments/assets/889fca13-7c0c-46fb-b26a-7b47d0ed7e6a)

- 이슈
    - RPS가 저조함
    - USER 200부터 실패율이 크게 증가 ( 501, 504 에러 )
    - DynamoDB 처리에 문제 발생
    - 응답 시간이 들쭉날쭉 함
- 분석
    - 트랜잭션 어노테이션이 dynamoDB에서 온전하게 작동하지 않은 거 같음
    - 한 번의 요청에 리뷰, 마이리뷰, 별점평균 총 3개의 테이블 연산이 포함된 것도 부하의 원인인 거 같음
    - 조회 시 생성일로 정렬하는데, 생성일은 인덱스 설정이 되지 않아 조회 성능이 떨어지는 거 같음
- 개선 방안
    - DynamoDB의 TransactWriteItems 또는 TransactGetItems 작업 등을 시도
    - `existsByUserIdAndCampId` 메서드 성능 개선을 위한 userId, campId 복합 인덱스 고려
    - 캐시 도입해서 캐시에서 값 변동 후 db 업데이트는 나중
    - 리뷰 수정 과정에서 실행되는 각 과정의 실행 시간을 측정하여 병목 지점 파악
    - 업데이트 요청 시 요청된 값들이 db나 캐시에 저장된 값과 일치하다면 리턴시키기
    - 리뷰 아이디와 생성일 복합 인덱스 설정
</details>

<details>
<summary>캠핑장 리뷰 조회 5분 간격</summary>

### users 100
    

![image](https://github.com/user-attachments/assets/e3097c5b-4225-4ed4-b1eb-006f1479b472)
![image (1)](https://github.com/user-attachments/assets/5b9a89f1-6181-42cc-a7ef-60b8dbd336d3)

### users 200
    
![image (2)](https://github.com/user-attachments/assets/82a94ee3-b6b2-493d-b31a-60cd9f75c092)
![image (3)](https://github.com/user-attachments/assets/ddfb3399-7ac0-4bcf-875c-2a5ac0f05603)

    
### users 300
    
![image (4)](https://github.com/user-attachments/assets/724c9dd0-5b77-4207-b179-447064c988bc)
![image (5)](https://github.com/user-attachments/assets/d31212b1-5dea-4bc6-b6bb-ede826278567)

### users 400
    
![image (6)](https://github.com/user-attachments/assets/9886f510-bd98-4cd6-9daf-5fd3955aeb40)
![image (7)](https://github.com/user-attachments/assets/1615aab2-6193-4218-b532-f438082cbdd3)
    
### users 500
    
![image (8)](https://github.com/user-attachments/assets/2b9ab9fd-14c8-4c16-a813-563511a2d908)
![image (9)](https://github.com/user-attachments/assets/5bb7ecaa-ab02-4456-a152-32419095c74d)

    
### backend ec2
    
<img width="1350" alt="스크린샷 2024-08-16 오후 6 10 48" src="https://github.com/user-attachments/assets/d5dca8b0-bfd2-43a4-895a-132d6ab21f2c">

    
### lb 대상 응답 시간
    
    
![image (10)](https://github.com/user-attachments/assets/7a98e401-3707-476c-aa1e-23fb7b67baad)

    
### db ec2
    
<img width="1349" alt="스크린샷 2024-08-16 오후 6 11 38" src="https://github.com/user-attachments/assets/73b294d4-5c4a-4d48-8a00-e4a84656360d">
    
### lb 요청
    
![image (11)](https://github.com/user-attachments/assets/1636c3c3-3211-47ed-8c8b-5c370ff6e657)
</details>
