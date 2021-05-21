1. 도시조회 
- [GET] /cities
```
Response Body

city : 
{ 
    {id: 1,
     cityName: "서울"
     },
     {id: 2,
     cityName: "경기"
     },
     {id: 3,
     cityName: "대구"
     },
     {id: 4,
     cityName: "대전"
     },
     {id: 5,
     cityName: "울산"
     },
     {id: 6,
     cityName: "부산"
     },
     {id: 7,
     cityName: "광주"
     },
     {id: 8,
     cityName: "제주"
     }
	
}
```

2. 도시별 요금 조회
- [GET] /cities/{cityId}/prices
```
Response Body

{
    "lowest": 30000,
    "highest": 500000,
    "average": 250000,
    "prices": [
        30000,
        50000,
        70000,
        100000,
        200000,
        500000
    ],
}
```

3. 방 예약 
- [POST] /reservation
```
Request Body

{
    "checkInDate": "2021-05-15",
    "checkOutDate": "2021-05-20",
    "room_id": 1,
    "adult": 1,
    "children": 0,
    "baby" : 0
}
```


4. 예약 조회
- [GET] /reservation
```
Response Body

"reservation": {
  {
    "id": 1,
    "checkInDate": "2020-06-01",
    "checkOutDate": "2020-06-03",
    "room_id": 1,
    "adult": 1,
    "children": 0,
    "baby" : 0 
  },
  {
  "id": 2,
  "checkInDate": "2020-06-01",
  "checkOutDate": "2020-06-03",
  "room_id": 2,
  "adult": 2,
  "children": 0,
  "baby" : 0 
  }
}
```

5. 도시 별 방 조회
- [GET] /cities/{cityId}/rooms
```
Request Body

{
    "checkInDate": "2021-05-15",
    "checkOutDate": "2021-05-20",
    "minPrice": 40000,
    "maxPrice": 100000,
    "adult": 2,
    "children": 0,
    "baby" : 0 
    "cityId" : 1
}
```

```
Response Body

"reservation": {
  {
    "id": 1,
    "checkInDate": "2020-06-01",
    "checkOutDate": "2020-06-03",
    "room_id": 1,
    "adult": 1,
    "children": 0,
    "baby" : 0 
  },
  {
  "id": 2,
  "checkInDate": "2020-06-01",
  "checkOutDate": "2020-06-03",
  "room_id": 2,
  "adult": 2,
  "children": 0,
  "baby" : 0 
  }
}
```

6. 방 상세 조회
- [GET] /rooms/{roomId}/detail
```
Response Body

```

======================================

2021-05-20 수정사항

http://52.78.158.138:8080/swagger-ui.html#

1. 도시 조회
[GET] /cities

```
{
  "mainImage": "https://a0.muscache.com/im/pictures/ddc7f01f-3fb3-483c-87e6-701dad52c930.jpg?im_w=960",
  "cities": [
    {
      "id": 1,
      "cityName": "서울",
      "cityImage": "https://a0.muscache.com/im/pictures/71e23854-a3c7-491c-b715-6e86233a293f.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 2,
      "cityName": "경기",
      "cityImage": "https://a0.muscache.com/im/pictures/558a403a-aeed-4829-83a6-c9b0ccf21866.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 3,
      "cityName": "인천",
      "cityImage": "https://a0.muscache.com/im/pictures/31e445ed-8b69-477b-aefd-d04dae6d0bb1.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 4,
      "cityName": "대구",
      "cityImage": "https://a0.muscache.com/im/pictures/f7736f4a-f8b9-4527-b46c-d0d8df856984.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 5,
      "cityName": "울산",
      "cityImage": "https://a0.muscache.com/im/pictures/926d56aa-8b36-4138-8eae-ad991868b858.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 6,
      "cityName": "광주",
      "cityImage": "https://a0.muscache.com/im/pictures/087a8dff-a609-4084-86db-f45051c6f23a.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 7,
      "cityName": "부산",
      "cityImage": "https://a0.muscache.com/im/pictures/f7736f4a-f8b9-4527-b46c-d0d8df856984.jpg?im_q=medq&im_w=240"
    },
    {
      "id": 8,
      "cityName": "제주",
      "cityImage": "https://a0.muscache.com/im/pictures/85bd76fe-3c73-4e79-b581-36b9676892f7.jpg?im_q=medq&im_w=240"
    }
  ]
"extraImages": [
    "https://a0.muscache.com/im/pictures/2f13349d-879d-43c6-83e3-8e5679291d53.jpg?im_w=480",
    "https://a0.muscache.com/im/pictures/36f53e61-db8d-403c-9122-5b761c0e4264.jpg?im_w=480",
    "https://a0.muscache.com/im/pictures/7d82ca14-56e5-4465-8218-dcfa7d69b6ac.jpg?im_w=480",
    "https://a0.muscache.com/im/pictures/10a638e1-6aff-4313-8033-1275cec83987.jpg?im_w=480"
  ]
}

```
2. 방 상세 조회
[GET] /rooms/{roomId}
```
{
  "room": {
    "id": 1,
    "title": "인천공항과 가까운 송림동, 인천숙소입니다.",
    "description": "침실과 주방이 분리되어 있는 1.5룸 숙소로 도보로 3분거리에 전통시장과 대형 마트가 가까이 있고, 교통도 편리합니다. 여러분도 이곳에서 즐거운 행복 만들어가시길 바랍니다.",
    "pricePerDay": 60000,
    "roomType": "아파트",
    "bed": 1,
    "maxGuest": 2,
    "bathroom": 1
  },
  "location": {
    "latitude": 37.47965,
    "longitude": 126.64642
  },
  "thumbImage": "https://a0.muscache.com/im/pictures/33f486e0-d180-48c1-81e9-7aed9fbfeb4a.jpg?im_w=720",
  "detailImages": [
    "https://a0.muscache.com/im/pictures/3bea6518-9d84-4427-8553-622189e5aca1.jpg?im_w=720",
    "https://a0.muscache.com/im/pictures/b401b1f4-40e0-43e6-b871-cb0141e6dc70.jpg?im_w=720",
    "https://a0.muscache.com/im/pictures/2600e790-68ef-4726-83aa-d8e49077c7c6.jpg?im_w=720"
  ]
}
```

3. 도시, 날짜 설정 후 예약 가능한 방들의 가격보기 

[GET] /rooms/prices
```
Request Body

http://52.78.158.138:8080/rooms/prices?checkIn=2021-05-20&checkOut=2021-05-25&cityName=인천

Response Body

{
  "averagePrice": 70000,
  "allPrices": [
    70000
  ]
}
```