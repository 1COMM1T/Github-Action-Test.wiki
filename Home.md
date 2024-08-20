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
<summary>나의 리뷰 조회 5분 간격</summary>

### users 100 / 10
    
![image](https://github.com/user-attachments/assets/08f7294e-a658-4aba-8df4-86991c97d96e)
![image (1)](https://github.com/user-attachments/assets/aed0b078-73b0-4eca-bbc2-07e8fc4e27f7)

### users 200 / 10

![image (2)](https://github.com/user-attachments/assets/b8d23409-a1e9-4990-80af-af2948a88885)
![image (3)](https://github.com/user-attachments/assets/17cd2f4d-f058-4216-9967-7b6e2c8ea801)

### users 300 / 10

![image (4)](https://github.com/user-attachments/assets/6d1ee97c-87d8-47c5-bc0b-2a61ab025e9c)
![image (5)](https://github.com/user-attachments/assets/3c26c988-15a8-48cd-8d82-ceef940da390)

### users 400 / 10

![image (6)](https://github.com/user-attachments/assets/58f339db-6ebf-4404-af9b-f501f99fee9f)
![image (7)](https://github.com/user-attachments/assets/1a170cde-428b-4322-aaba-51f47993d7fd)
 
### backend ec2

![image (8)](https://github.com/user-attachments/assets/700139d6-2a33-4d31-95d0-51794008bd3d)
    
### lb 대상 응답 시간
  
![image (9)](https://github.com/user-attachments/assets/d6a2c30c-fdf3-4c0d-92f1-805ebbeb398d)
      
### db ec2

![image (10)](https://github.com/user-attachments/assets/9768142f-1f46-44f3-93de-9a9a0e52d708)
    
### lb 요청

![image (11)](https://github.com/user-attachments/assets/7ab355d4-73e6-49f3-8a17-bbdc2e0551f0)

- 이슈
    - 응답속도가 높아 rps가 저조함
    - 유저가 많아질수록 응답속도도 높아
    - cpu 모니터링 확인 결과 backend ec2의 cpu 점유율이 테스트 초반부터 100% 도달된 상태였음
- 분석
    - 사용자에게 3988개의 캠핑장 리뷰를 작성해놔서 3988개의 reviewId로 Review 테이블에서 모든 값을 조회하여 페이징 처리를 하는 게 오래걸리는 거 같음
    - cpu 점유율이 시작부터 100%에 도달해있었다는 것도 원인인 거 같음
- 개선 방안
    - cpu 점유율이 낮아진 거 확인 후 다시 테스트 해봐야 할듯
</details>

<details>
<summary>나의 리뷰 조회 5분 간격 (cpu 점유율 확인 후 다시 진행)</summary>

### users 100 / 10
    
![image](https://github.com/user-attachments/assets/353df8bf-ffa8-427d-b83c-65a9aaeef78b)
![image (1)](https://github.com/user-attachments/assets/65244600-3ea9-41b7-b817-8e2f0cbbdadc)

### backend ec2

![image (2)](https://github.com/user-attachments/assets/8a24d5cf-ba7b-4b20-9145-ea2d410b9317)
    
### lb 대상 응답 시간    
 
![image (3)](https://github.com/user-attachments/assets/a0254651-cd1e-495d-ab50-b43129d25d65)
   
### db ec2

![image (4)](https://github.com/user-attachments/assets/7663b6ec-4b96-4a2b-82e2-cf09a0849643)
  
### lb 요청

![image (5)](https://github.com/user-attachments/assets/980e07ac-b535-4625-8d6e-e6e871dd6ae5)

- 분석
    - 테스트 실행 시 user 100명에서도 서버와 db cpu 점유율이 높은 편임이 확인 됨
    - 이게 작성된 리뷰를 조회하는 과정에서 발생하는 것인지 확인하기 위해 리뷰가 적은 유저를 대상으로 다시 한 번 테스트 진행
</details>

<details>
<summary>나의 리뷰 조회 5분 간격 (작성 리뷰 1개인 유저 대상)</summary>

### users 100 / 10

![image](https://github.com/user-attachments/assets/fee818cb-c3af-44c1-9a09-ebfe1870b124)
![image (1)](https://github.com/user-attachments/assets/192f69b6-a22c-4a5c-9309-da2507e4bd48)

### users 200 / 10

![image (2)](https://github.com/user-attachments/assets/e2bef8ca-98dd-44d7-9a1d-10eb75a747cf)
![image (3)](https://github.com/user-attachments/assets/83c0e026-837e-4265-9ad3-ffe80a897622)
    
### users 300 / 10

![image (4)](https://github.com/user-attachments/assets/9c2db411-0701-43e4-ae46-a5628b0f1430)
![image (5)](https://github.com/user-attachments/assets/06390506-9be4-4842-8947-394b35c9802e)

### users 400 / 10

![image (6)](https://github.com/user-attachments/assets/d99b068c-cc77-45b1-8fe7-fc15074fc21e)
![image (7)](https://github.com/user-attachments/assets/3a08fa32-30c1-4d13-a14d-829e76155b70)

### users 500 / 10

![image (8)](https://github.com/user-attachments/assets/118e5d90-f8ec-440c-90a2-ee84727e8ff2)
![image (9)](https://github.com/user-attachments/assets/c2ba6098-ff85-43d6-99e0-eb28adc15a4f)

### backend ec2
 
![image (10)](https://github.com/user-attachments/assets/39c9ba05-ce0e-4d99-bbb3-42752e4dc7d9)
   
### lb 대상 응답 시간    
    
![image (11)](https://github.com/user-attachments/assets/a892e594-5677-4ee5-8126-f1ad2ff991c5)

### db ec2

![image (12)](https://github.com/user-attachments/assets/13e24cdb-c401-42b2-9423-9144fdfd5531)

### lb 요청

![image (13)](https://github.com/user-attachments/assets/9ae1a0cb-602b-4ebf-8775-37cbb1926f15)

- 이슈
    - rps 100이 넘어가면서 응답 속도가 불안정해지고 유저수가 늘어나도 200을 못넘음
    - rps가 200에 근접하면서 응답 속도가 크게 튀기 시작하고 유저수가 500명일 떄 응답속도가 현저히 느려짐
    - cpu 점유율은 작성된 리뷰가 많은 유저에 비해 안정적임
- 분석
    - 작성된 리뷰 수가 많을 때에 비해 cpu 점유율이 안정적인 걸로 보아 모든 리뷰를 페이징해 가져오는 현재 로직이 서버에 부하를 많이 주는 거 같음
    - 한 페이지에 필요한 것보다 훨씬 많은 데이터를 db에서 받아옴
    - 등록 리뷰가 많아지면 리뷰 테이블에서 조회 시 IN절에 사용하는 reviewId 리스트의 크기가 커짐
    - 리뷰가 하나 뿐인 유저의 리뷰를 불러오는 요청도 요청 수가 늘어나면서 응답 속도가 불안정해지는 건 보아 서버의 처리 용량이 문제인지 페이징 로직이 문제인지는 테스트를 더 진행해봐야 알 것 같음
- 개선 방안
    - 리뷰 등록할 때마다 리스트로 저장해서 리스트 자체로 조회하는 기존 로직 개선 고려
    - 캐시 적용 고려
</details>
