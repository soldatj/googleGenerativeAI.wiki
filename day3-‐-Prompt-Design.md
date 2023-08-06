
1. 프롬프트 엔지니어링 모범 사례

- 프롬프트 엔지니어링은 응답이 실제로 보고 싶었던 응답이 되도록 프롬프트를 디자인하는 방법에 관한 것입니다.
"엉뚱한" 프롬프트를 사용하는 아이디어는 프롬프트의 노이즈를 최소화하여 LLM이 프롬프트의 의도를 잘못 해석할 가능성을 줄이는 것입니다. 다음은 "멋지지 않은" 프롬프트를 조작하는 방법에 대한 몇 가지 지침입니다.
이 섹션에서는 엔지니어링 프롬프트에 대한 다음 모범 사례를 다룹니다.

```
간결하게
구체적이고 잘 정의
한 번에 하나의 작업을 요청
예시를 포함하여 응답 품질 개선
안전성 향상을 위해 생성 작업을 분류 작업으로 전환
```

a. 간결하게

- 불필요하게 장황함
```
prompt = "What do you think could be a good name for a flower shop that specializes in selling bouquets of dried flowers more than fresh flowers? Thank you!"

print(generation_model.predict(prompt=prompt, max_output_tokens=256).text)
```

- 간결
```
prompt = "Suggest a name for a flower shop that sells bouquets of dried flowers"

print(generation_model.predict(prompt=prompt, max_output_tokens=256).text)
```



b. 구체적이고 잘 정의

- 너무 일반적입니다.
```
prompt = "Tell me about Earth"

print(generation_model.predict(prompt=prompt, max_output_tokens=256).text)
```


```
prompt = "Generate a list of ways that makes Earth unique compared to other planets"

print(generation_model.predict(prompt=prompt, max_output_tokens=256).text)
```


c. 한 번에 하나의 작업을 요청

d. 예시를 포함하여 응답 품질 개선

e.안전성 향상을 위해 생성 작업을 분류 작업으로 전환





