# 컴프리헨션 예제

```python
# 컴프리헨션 코드스니펫

print( [i["bloggername"] for i in data_json["items"]] )
```

## 4. 컴프리헨션 — 반복문 한 줄로 작성하기
"리스트를 돌면서 조건에 맞는 것만 모아 새 리스트 만들기"는 너무 자주 하는 일이라 한 줄 문법이 있다.

## 4-1. 같은 일을 두 방식으로

### for 문 방식

```python
questions = []                      # ①  결과 담을 빈 리스트
for m in conversation:              # ②  하나씩 꺼내기
    if m["role"] == "user":         # ③  조건 검사
        questions.append(m["content"])   # ④  뽑아서 담을 값
```

### 컴프리헨션 방식

```python
questions = [ m["content"]  for m in conversation  if m["role"] == "user" ]
#               ④ 뽑을 값        ② 하나씩 꺼내기        ③ 조건
questions = [
    m["content"]
    for m in conversation
    if m["role"] == "user"
]
```

### 강사님 컴프리헨션 설명

잘 이해가 안되니 for문을 가운데에 두고 날개를 펼치는데, 양쪽 왼쪽 날개와 오른쪽 날개를 펼쳐서

왼쪽에는 실제 리스트에 들어갈 값 오른쪽에서는 조건 오른쪽 날개는 있을수도 있고 없을수도 있다

```python
(왼쪽 날개)리스트에 들어갈 값 (가운데 for문)** if or None **(오른쪽 날개)
```